# sched_ext: Fix two races between fork and scx_post_fork()

## TL;DR

Hang Zhengyang 发 2 补丁系列（sched_ext/for-7.4-fixes，基于 7.4 的 `b2b011d3d9cd`）：新任务在 `scx_post_fork()` 运行前已按 PID 可见且处于 `SCX_TASK_INIT`，此时若被 `sched_setscheduler()` 切 class（patch 1，自 v6.12 起）或被 `cgroup.procs` 迁移到另一个 sub-scheduler（patch 2），`ops.enable()` 会跑两次或触发状态检查告警。补丁把这类 `INIT` 任务一律留给 `scx_post_fork()` 在 `task_rq_lock()` 下完成 READY/enable。作者给出 KASAN+lockdep 复现数据（700 秒迁移压力下 38/46133 次重复 enable → 0/44149）。刚发出，暂无维护者回复。

## 背景与问题

新任务在 `cgroup_post_fork()` 之后、`scx_post_fork()` 之前就已经可以被其它任务通过 PID 找到，但 `scx_post_fork()` 尚未把它置为 `SCX_TASK_READY`——它仍停在 `SCX_TASK_INIT`。这个窗口里有两个可从用户态触达的入口会提前改变它的 sched_ext 状态：

1. **class 切换（patch 1，自 v6.12 起）**：另一任务在窗口里对 `scxfk` 线程做 `sched_setscheduler()` 把它切入或切出 ext class。切入时 `switching_to_scx()` 会 `scx_enable_task()`，切出时 `switched_from_scx()` 会 `scx_disable_task()`，随后 `scx_post_fork()` 又做一次自己的转换——`ops.enable()` 跑两次，或对从未 enable 的任务调 `ops.disable()`，并打印状态检查告警：

```
[    8.241338] sched_ext: Invalid task state transition 0x4000000 -> 0x8000000 for scxfk[266]
```

2. **cgroup 迁移（patch 2）**：`cgroup.procs` 写入可在 `cgroup_post_fork()` 与 `scx_post_fork()` 之间把新任务迁到另一个 cgroup；若目标 cgroup 属于另一个 sub-scheduler，`scx_rehome_task()` 会把它置为 `SCX_TASK_READY` 并在 ext class 上调 `scx_enable_task()`，`scx_post_fork()` 再做同样的事——`ops.enable()` 两次，或对 `READY -> READY` 报状态告警。

作者说明这两条路径都在 `scx_post_fork()` 拿 rq lock 之前可达，因此修复的核心是把「INIT 状态的任务」的统一完成点收敛到 `scx_post_fork()`（它已在 rq lock 下，可同步所有相关回调）。

引入提交：patch 1 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")`（`Cc: stable@vger.kernel.org # v6.12+`）；patch 2 `Fixes: bf9dee58ab56 ("sched_ext: Re-home tasks on cgroup migration")`。

## 技术方案

2 个补丁，共 40 插入 / 18 删除，落在 `kernel/sched/ext/ext.c` 与 `kernel/sched/ext/sub.c`：

- **patch 1/2 `sched_ext: Don't enable or disable a task being forked on class changes`**（ext.c +21/-11）：
  - `scx_post_fork()`：把 `task_rq_lock(p, &rf)` 提前到 `scx_set_task_state(p, SCX_TASK_READY)` 之前（注释「synchronize against switching_to_scx() and switched_from_scx()」），并在同一把 rq lock 内检查 `p->sched_class == &ext_sched_class` 后 `scx_enable_task()`；
  - `switching_to_scx()`：`if (scx_get_task_state(p) != SCX_TASK_INIT) scx_enable_task(sch, p);`（只有正在 fork 的任务可能是 `INIT`，root enable 与 re-home 都在 rq lock 下把 `INIT` 变 `READY`）；
  - `switched_from_scx()`：把 `scx_disable_task()` 的条件从 `!= SCX_TASK_NONE` 扩展为 `!= SCX_TASK_NONE && != SCX_TASK_INIT`（`INIT` 表示正在 fork、尚未 enable，由 `scx_post_fork()` 在不再属于 ext class 时把它留为 `READY`）。
- **patch 2/2 `sched_ext: Don't enable a task twice when it migrates during fork`**（ext.c +1/-1，sub.c +20/-8）：
  - `scx_rehome_task()`（sub.c）：记录 `bool forking = scx_get_task_state(p) == SCX_TASK_INIT;`，在 `sched_change` 守卫内切换 `scx_sched` 后，仅当 `!forking` 才置 `SCX_TASK_READY` 并（在 ext class 上）调 `scx_enable_task()`；forking 的任务保持 `INIT`，交给 `scx_post_fork()` 在同一把 rq lock 下完成；
  - 更新 `scx_post_fork()` 的注释为「synchronize against the class switches and scx_rehome_task()」，并在 `scx_rehome_task()` 的 kernel-doc 中说明该 cgroup 迁移窗口。
- **已知交互**：作者提醒 Andrea Righi 待处理的「sched: Let switching_to() decide whether to keep a retained proxy donor」会让 `switching_to_scx()` 返回 `bool`，patch 1 届时需要把该返回值一并处理。
- 设计取舍：不在两个入口里各加一次「是否为 INIT」的就地修补，而是统一把 INIT 任务的状态推进与 `ops.enable()` 收敛到 `scx_post_fork()` 的 rq lock 临界区，因此两个补丁共享同一机制（patch 2 依赖 patch 1 把 `scx_post_fork()` 挪进 rq lock）。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204012744.195571-1-hang.zhengyang1010@gmail.com>`，2 补丁）*。v1 刚发出：当日缓存中未见 Tejun Heo、Andrea Righi 或其他人对该系列的回复，也无 v2。

## Maintainer 意见与讨论焦点

暂无维护者/资深成员表态（本日缓存仅含 cover 与两封补丁邮件）。作者在 cover 中主动披露了三点需要 reviewer 注意的信息：① 测试均在 `for-7.4-fixes` + KASAN + lockdep 下完成；② 与 Andrea Righi 待合入的 proxy donor 补丁存在 `switching_to_scx()` 返回 `bool` 的冲突，需要 rebase；③「I used Claude Code to find the issues, write the patches and run the tests. I reviewed the patches.」（AI 辅助 + 人工复核）。无 NAK，暂无争议点。

## 合入评估

*likelihood=unknown*。两个补丁定位清晰、有状态机告警栈与量化复现数据（见「效果评估」），带 `Fixes:` 且 patch 1 带 `Cc: stable # v6.12+`，方向与既有 sched_ext 状态机约定一致（INIT 归 fork 路径所有）；但目前尚无任何维护者 review，且与 Andrea Righi 待合入的「Let switching_to() decide whether to keep a retained proxy donor」有已知冲突需 rebase。*blocking_issues*：① 尚无 review；② 需与 Andrea 的 `switching_to_scx()` 返回值改动协调；③ cover 中未说明为何 patch 2 未加 `Cc: stable`（其 `Fixes: bf9dee58ab56` 同样是回归修复，需确认范围）。*next_action*：等待 Tejun/Andrea 评审，作者按 Andrea 的 proxy donor 补丁调整 patch 1 并重新提交；若确认 cgroup 迁移路径自 bf9dee58ab56 起存在，考虑为 patch 2 也补 stable 标签。

## 效果评估

- **调试延迟（debug-only delay）场景**：在 `scx_post_fork()` 前插入 delay 后，全部七个 class 变更与迁移用例在打补丁前 100% warn 或重复 enable，打补丁后全部干净。
- **自然窗口压力**：不打补丁时 700 秒的迁移压力下，**38 / 46133** 个任务被重复 enable；打补丁后 **0 / 44149**。
- **回归验证**：作者自述 sched_ext selftests 全部通过（未见具体用例数）。
- 未给出性能/延迟数字；属正确性修复。

## 我可以参与的点

- **testing**：在 `for-7.4-fixes`（以及带 Andrea Righi proxy donor 补丁的树上）复跑作者的 700 秒迁移压力与「fork 窗口内 `sched_setscheduler()`」用例，验证 0 重复 enable 且无 `Invalid task state transition` 告警。
- **review**：审阅 `scx_rehome_task()` 在 `forking` 分支下改 `scx_sched` 却保持 `INIT` 的语义——确认 `scx_post_fork()` 随后一定会在同一批 rq lock 下完成 READY/enable，且 `ops.init_task()` 对 `@to` 的完成状态（`@p's init on it already complete`）在该路径上仍成立。
- **new_patch**：把 patch 2 的 `Cc: stable` 判断补全（审视 `bf9dee58ab56` 引入的窗口是否也应回退），或为「fork 窗口内父进程/邻居线程操作子任务」补一个 selftest。

## 参考链接

- cover (0/2): https://lore.kernel.org/all/20261204012744.195571-1-hang.zhengyang1010@gmail.com/
- patch 1/2: https://lore.kernel.org/all/20261204012744.195571-2-hang.zhengyang1010@gmail.com/
- patch 2/2: https://lore.kernel.org/all/20261204012744.195571-3-hang.zhengyang1010@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-006
date: '2026-12-04'
subject: "sched_ext: Fix two races between fork and scx_post_fork()"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261204012744.195571-1-hang.zhengyang1010@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261204012744.195571-1-hang.zhengyang1010@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204012744.195571-1-hang.zhengyang1010@gmail.com>"
    date: '2026-12-04'
    summary: "2 补丁：switching_to_scx()/switched_from_scx() 与 scx_rehome_task() 放过 SCX_TASK_INIT 任务，统一由 scx_post_fork() 在 rq lock 下完成 READY/enable"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "尚无 review"
    - "与 Andrea Righi 待合入的 switching_to_scx() 返回值改动（proxy donor 补丁）存在冲突"
    - "patch 2 的 stable 回退范围未说明"
  next_action: "等 Tejun/Andrea 评审，作者按 proxy donor 补丁调整 patch 1 后重发"
contribution_opportunities:
  - kind: testing
    description: "复跑 700 秒迁移压力与 fork 窗口内 sched_setscheduler() 用例，验证 0 重复 enable 且无状态告警"
  - kind: review
    description: "审阅 scx_rehome_task() forking 分支保持 INIT 后由 scx_post_fork() 完成 READY/enable 的语义完整性"
  - kind: new_patch
    description: "补全 patch 2 的 stable 回退判断，或为 fork 窗口操作新任务补 selftest"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, cgroup]
---
