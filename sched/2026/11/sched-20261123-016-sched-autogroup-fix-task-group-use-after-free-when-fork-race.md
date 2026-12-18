# sched/autogroup: Fix task_group use-after-free when fork races autogroup_move_group()

## TL;DR

Henry Martin 发单补丁修复 autogroup 的 task_group use-after-free：`sched_cgroup_fork()` 在未持 `->siglock`、且新线程尚未链入 `signal->thread_head` 前读取 `signal->autogroup->tg`；并发的 `autogroup_move_group()` 在 `for_each_thread()` 扫不到该线程，drop 掉旧 autogroup 最后一个 kref 并释放其 task_group，新线程随后仍往已释放的 task_group 入队，触发 KASAN slab-use-after-free（`enqueue_task_fair+0x1075/0x33b0`）。修复是在新线程链入 `thread_head` 后、仍持 `->siglock` 时调用新增的 `sched_cgroup_fork_sync()` 重新同步：只比较指针（`p->sched_task_group` 可能已释放，不可解引用），若指向被销毁的 tg 则 `sched_move_task(p, true)`。带 `Fixes:`（`4ef0c5c6b5ba`）与 `Cc: stable`，发现者署名 Tencent CodeBuddy Security；刚发出暂无 review。

## 背景与问题

`Fixes: 4ef0c5c6b5ba ("kernel/sched: Fix sched_fork() access an invalid sched_task_group")`，`Cc: stable@vger.kernel.org`。竞态描述（来自提交正文）：

- `sched_cgroup_fork()` 在 `copy_process()` 早期读取 `signal->autogroup->tg` 并设置新线程的 `sched_task_group`，此时未取 `->siglock`，且新线程还没被链入 `signal->thread_head`。
- 并发的 `autogroup_move_group()` 用 `for_each_thread()` 遍历线程组时看不到这个新线程，drop 旧 autogroup 的最后一个 kref，释放其 task_group（经 RCU）。
- 新线程被唤醒/入队时仍向该已释放 task_group 入队，产生 UAF。

作者给出的 KASAN 报告（触发/调用栈）：

```
BUG: KASAN: slab-use-after-free in enqueue_task_fair+0x1075/0x33b0
Write of size 8 at addr ffff888101007940 by task poc/20125
CPU: 2 UID: 1000 PID: 20125 Comm: poc
Call Trace:
 kasan_check_range+0x100/0x1b0
 enqueue_task_fair+0x1075/0x33b0
 enqueue_task+0x70/0x170
 ttwu_do_activate+0xe9/0x590
 try_to_wake_up+0x69e/0x1110
 hrtimer_wakeup+0x39/0x50
Allocated by task 20119:
 sched_create_group+0x1a/0x90
 sched_autogroup_create_attach+0x5e/0x310
 ksys_setsid+0x2f6/0x410
Freed by task 0:
 kmem_cache_free+0x1dc/0x3c0
 rcu_core+0x570/0x1850
Second to last potentially related work creation:
 autogroup_move_group+0x2ac/0x3d0
 sched_autogroup_create_attach+0x167/0x310
```

说明：这与 2026-10/11 讨论过的另一条 autogroup thread-creation UAF 路线（Daehyeon Ko 的 `sched/autogroup: Fix task_group UAF during thread creation`，维护者曾建议把赋值挪到 fork 更晚）不是同一补丁；本补丁针对 fork 与 `autogroup_move_group()` 的竞态给出「链入 thread_head 后在 siglock 下 re-sync」的收口。

## 技术方案

补丁（`include/linux/sched/autogroup.h`、`kernel/fork.c`、`kernel/sched/core.c`，3 文件 +34）：

- 新增导出（非 CONFIG_SCHED_AUTOGROUP 时为空 inline）：`void sched_cgroup_fork_sync(struct task_struct *p, struct kernel_clone_args *kargs)`；在 `autogroup.h` 前置声明 `struct kernel_clone_args`。
- `kernel/fork.c` 的 `copy_process()` 中，在 `list_add_tail_rcu(&p->thread_node, &p->signal->thread_head)` 之后、仍持 `->siglock` 时调用 `sched_cgroup_fork_sync(p, args)`。
- `kernel/sched/core.c`（`#ifdef CONFIG_SCHED_AUTOGROUP`）实现 `sched_cgroup_fork_sync()`：取 `tg = p->sched_task_group`；若 `kargs->cset->subsys[cpu_cgrp_id] != &root_task_group.css` 直接返回（只有 autogroup 路径可能留下已销毁 tg）；若 `tg == &root_task_group || tg == p->signal->autogroup->tg` 也返回；否则调用 `sched_move_task(p, true)`。
- 关键语义（注释与正文）：现在线程已可见，并发 `autogroup_move_group()` 要么已经跑过（并漏掉了 `p`，此时 `p` 仍绑在已销毁 tg 上，需要 re-sync），要么被 `->siglock` 串行在 sweep 之后（会看到该线程）；re-sync 只比较指针、绝不访问 `*p->sched_task_group`，因为它可能已被释放。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123081352.3570164-1-bsdhenrymartin@gmail.com>`，单补丁）*。首版刚发出，当日暂无 review 回复。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。需要维护者关注的潜在争议点：① 新增 `sched_cgroup_fork_sync()` 放在 `copy_process()` 的 `->siglock` 临界区内，是否会加长持锁时间或与 cgroup/autogroup 现有同步规则冲突；② 作者只比较 `p->sched_task_group` 指针而不解引用的前提是否在 KASAN/KCSAN 下完全成立；③ 此前另一条 autogroup UAF 方案曾引发 Peter Zijlstra/Tejun Heo 关于「autogroup 使用率低、是否值得为它增加 fork 回调与复杂度」的争论，本补丁新增了 fork 侧调用点，可能被同一标准审视。

## 合入评估

*likelihood=medium*。缺陷严重（KASAN 实证 UAF）、修法解释完整、带 Fixes 与 Cc stable；但作者为社区提交者、暂无任何 review，且触及 fork/autogroup/cgroup 同步与维护者对 autogroup 复杂度的历史敏感点。*blocking_issues*：① 等待 Peter Zijlstra/Tejun Heo 或 cgroup 维护者 review；② 需确认 `sched_cgroup_fork_sync()` 在 `->siglock` 下的开销与与 `sched_cgroup_fork()` 的职责边界；③ 可能需更简洁的替代方案（例如把 autogroup 绑定延后到 thread_head 可见之后）。*next_action*：维护者 review 并确认是否接受 fork 侧新增 sync 回调；若接受，收进 tip/sched/urgent 并回合 stable。

## 效果评估

无性能数据。缺陷效果为 KASAN slab-use-after-free（写 8 字节，任务 `poc/20125` 在 `enqueue_task_fair` 中触发），分配栈来自 `ksys_setsid()` → `sched_autogroup_create_attach()`，释放来自 `rcu_core`；修复后预期新线程在链入 `thread_head` 后重新对齐到当前 autogroup，不再向已释放 tg 入队。邮件未给出修复后的压测/回归数据。

## 我可以参与的点

- **testing**：编写/运行 fork + `setsid()` + `autogroup_move_group()` 并发压测（含 KASAN、cgroup v2），验证修复后不再命中 `enqueue_task_fair` UAF；测 `CONFIG_SCHED_AUTOGROUP=n` 与 cgroup v1/v2 配置。
- **review**：核对 `sched_cgroup_fork_sync()` 在 `->siglock` 下仅做指针比较与 `sched_move_task(p, true)` 是否安全，尤其是 `p->sched_task_group` 已释放时的读取与 `kargs->cset` 判空/root cgroup 判定。
- **discussion**：就维护者此前「autogroup 是否值得额外 fork 回调」的疑虑，评估是否有更简单的晚绑定方案。

## 参考链接

- lore thread（补丁）: https://lore.kernel.org/all/20261123081352.3570164-1-bsdhenrymartin@gmail.com/

---
id: sched-20261123-016
date: '2026-11-23'
subject: "sched/autogroup: Fix task_group use-after-free when fork races autogroup_move_group()"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261123081352.3570164-1-bsdhenrymartin@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261123081352.3570164-1-bsdhenrymartin@gmail.com/"
authors: [Henry Martin]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123081352.3570164-1-bsdhenrymartin@gmail.com>"
    date: '2026-11-23'
    summary: "线程链入 thread_head 后在 siglock 下 sched_cgroup_fork_sync 重新对齐 autogroup"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "4ef0c5c6b5ba"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["等待 Peter/Tejun 或 cgroup 维护者 review", "需确认 siglock 内 sync 的开销与职责边界", "可能被要求改用更简洁的晚绑定方案"]
  next_action: "维护者 review 并确认是否接受 fork 侧新增 sync 回调；接受后收进 tip/sched/urgent 并回合 stable"
contribution_opportunities:
  - kind: testing
    description: "用 fork + setsid + autogroup_move_group 并发压测（KASAN/cgroup v2）验证 UAF 消除"
  - kind: review
    description: "核对 sched_cgroup_fork_sync 指针比较与 sched_move_task 在 siglock 下的安全性"
  - kind: discussion
    description: "评估是否有更简单的晚绑定替代方案，回应维护者对 fork 回调复杂度的疑虑"
generated_at: "2026-11-24T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [autogroup, cgroup, crash]
---
