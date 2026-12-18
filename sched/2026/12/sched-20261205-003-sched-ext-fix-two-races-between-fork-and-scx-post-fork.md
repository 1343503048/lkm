# sched_ext: Fix two races between fork and scx_post_fork()

## TL;DR
Hang Zhengyang 的 2 补丁系列修新任务 fork 期间（PID 已可见但 `scx_post_fork()` 尚未运行、任务停在 `SCX_TASK_INIT`）被 `sched_setscheduler()` 切类或被 `cgroup.procs` 迁移到另一 sub-scheduler 导致的竞态：`ops.enable()` 被调用两次、或对从未 enable 的任务调用 `ops.disable()`，并触发 `sched_ext: Invalid task state transition 0x4000000 -> 0x8000000` 告警。Tejun Heo 对 v1 提了注释与状态读取风格意见，v2 仅做非功能修改后被 **合入 `sched_ext/for-7.4-fixes`**（2/2 追加 `Cc: stable@vger.kernel.org # v7.3+`）。

## 背景与问题
新任务在 `scx_post_fork()` 之前就已按 PID 可见，并在其间停留在 `SCX_TASK_INIT`。有两条路径会在这个窗口里动它：

1. **类切换（patch 1/2，自 v6.12 起）**：另一任务通过 `sched_setscheduler()` 把它移入或移出 ext 类；`switching_to_scx()` 会 enable 它、`switched_from_scx()` 会 disable 它，随后 `scx_post_fork()` 又做一次自己的状态转移，于是 `ops.enable()` 跑两遍，或对从未 enable 的任务调用 `ops.disable()`，状态机检查告警：

```
[    8.241338] sched_ext: Invalid task state transition 0x4000000 -> 0x8000000 for scxfk[266]
```

2. **cgroup 迁移（patch 2/2）**：在 `cgroup_post_fork()` 与 `scx_post_fork()` 之间写 `cgroup.procs`，把仍处于 `SCX_TASK_INIT` 的新任务迁到另一调度器；若新 cgroup 属于另一个 scheduler，`scx_rehome_task()` 会在那里把任务置 `READY` 并在 ext 类上 enable 它，`scx_post_fork()` 随后再做一次，同样 enable 两次或触发 `READY -> READY` 校验失败。

补丁标签：1/2 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")`、`Cc: stable@kernel.org # v6.12+`；2/2 `Fixes: bf9dee58ab56 ("sched_ext: Re-home tasks on cgroup migration")`（Tejun 合入时追加 `Cc: stable@kernel.org # v7.3+`）。

## 技术方案
v2 两补丁（`kernel/sched/ext/ext.c` 与 `kernel/sched/ext/sub.c`，合计 +53/-22；v2 与 v1 无功能差异）：

- **1/2 `sched_ext: Don't enable or disable a task being forked on class changes`**：
  - `scx_post_fork()`：把 `scx_set_task_state(p, SCX_TASK_READY)` 移入 `task_rq_lock(p, &rf)` 内，并在同一 rq lock 下检查 `p->sched_class == &ext_sched_class` 后才 `scx_enable_task()`，防止类在这两步之间切换导致 enable 两次或漏 enable。
  - `switching_to_scx()`：若 `scx_get_task_state(p) == SCX_TASK_INIT` 则跳过 `scx_enable_task()`，把 fork 中的任务留给 `scx_post_fork()`。注释说明 root enable 与 re-home 带任务走 `%INIT` 时不释放 rq lock，因此此处除 fork 中的任务外不会看到 `%INIT`。
  - `switched_from_scx()`：先读一次 `state = scx_get_task_state(p)`，仅当 `state != SCX_TASK_NONE && state != SCX_TASK_INIT` 时才 `scx_disable_task()`；`%INIT` 表示任务正在 fork、尚未 enable，`scx_post_fork()` 会看到它已不在 ext 类并让它保持 `%READY`。
- **2/2 `sched_ext: Don't enable a task twice when it migrates during fork`**：
  - `scx_rehome_task()`：在 `scx_prepare_task_sched_change()` 之前先保存原 `state`（后续 exit/re-init 会覆盖它）；若原状态为 `SCX_TASK_INIT`，则把任务留在 `%INIT` 不置 `%READY`、不 enable，由 `scx_post_fork()` 在 rq lock 下完成；否则维持原逻辑（置 `%READY` 并在 ext 类上 enable）。
  - 同步更新 `scx_post_fork()` 与 `scx_rehome_task()` 的注释，说明「只有 `scx_post_fork()` 负责把 `%INIT` 推到 `%READY`，类切换/re-home 都把 enable 留给它」。

## 版本演进与当前进展
*current_version: v2（2026-12-05，`<20261205030427.933980-1-hang.zhengyang1010@gmail.com>`，2 补丁）*。

- **v1**（2026-12-04，`<20261204012744.195571-1-hang.zhengyang1010@gmail.com>`，2 补丁，base `b2b011d3d9cd7e01308ba8fa5775dcd1f2f11f70`）：发出；Tejun 审阅认为两处改动正确，但要求注释解释 why 而非 what（尤其 `switching_to_scx()` 那条难读）、`switched_from_scx()` 一次读状态再测、`scx_rehome_task()` 与 1/2 用同一风格测试状态。
- **v2**（今天 11:04）：按 Tejun 意见更新注释（重写 `switching_to_scx()` 注释并把 `scx_post_fork()` 旧注释并入新注释）、`switched_from_scx()` 单次读状态、`scx_rehome_task()` 测试风格统一；无功能变化；rebase 到 `for-7.4-fixes 82cd5232be43` 并重测；作者注明 Andrea Righi 在途系列会让 `switching_to_scx()` 返回 bool，届时 patch 1 需补返回值适配。
- **今天 15:01**：Tejun 回复「Applied 1-2 to sched_ext/for-7.4-fixes」，并在 2/2 上追加 `Cc: stable@vger.kernel.org # v7.3+`。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：v1 评审认可功能（「Both changes look correct to me」），只提风格与文档要求——注释要写为什么而不是描述代码在做什么；`switching_to_scx()` 的注释难以跟随；1/2 让 `switched_from_scx()` 一次读状态；2/2 的 `scx_rehome_task()` 与 1/2 用相同测试方式。v2 全部照改后直接合入 for-7.4-fixes，并给 2/2 补 stable tag。
- **Hang Zhengyang（作者）**：接受全部意见，说明 v2 无功能变化、已按 for-7.4-fixes 重测；主动披露与 Andrea Righi 在途的 proxy donor 系列的接口冲突（`switching_to_scx()` 将返回 bool）。
- 无 NAK、无未决技术分歧。

## 合入评估
*likelihood=merged*。*merged_branch=sched_ext/for-7.4-fixes*。Tejun 已在 v2 当日合入两补丁（1-2），并给 2/2 加了 `Cc: stable@kernel.org # v7.3+`；没有遗留 blocking issue。*blocking_issues*：无。*next_action*：关注 1/2 带 `Cc: stable # v6.12+` 与 2/2 带 `# v7.3+` 的 stable 回合；Andrea Righi 的在途系列合入时需为 `switching_to_scx()` 的 bool 返回值做适配 rebase。

## 效果评估
正确性修复，无性能数据。v1 cover 给出复现/验证数据（v2 仅改注释与风格并 re-tested as v2 未重复列数）：在 for-7.4-fixes 上带 KASAN 与 lockdep 测试；加 debug-only 延迟到 `scx_post_fork()` 前时，7 个类切换与迁移 case 在修复前全部 warn 或 enable 两次、修复后干净；不加延迟连续迁移 700 秒，修复前 46133 个任务中有 38 个被 enable 两次，修复后 44149 个中为 0；sched_ext selftests 全部通过。

## 我可以参与的点
- **testing**：在 v7.4-rc 与带 KASAN+lockdep 的内核上复跑作者的「`scx_post_fork()` 前 debug 延迟」7 个 case 以及长时间 `cgroup.procs` 迁移压测，确认零状态告警、零双重 `ops.enable()`。
- **review**：核对 1/2 与 Andrea Righi 在途「sched: Let switching_to() decide whether to keep a retained proxy donor」（`switching_to_scx()` 返回 bool）合并时的返回值适配，确保 `%INIT` 跳过路径返回语义正确。
- **testing**：在 6.12+/7.3+ stable 候选内核上回归两补丁（2/2 为 v7.3+，1/2 为 v6.12+）并回帖结果。

## 参考链接
- v1 cover（含复现数据与接口冲突说明）: https://lore.kernel.org/all/20261204012744.195571-1-hang.zhengyang1010@gmail.com/
- Tejun 对 v1 的评审: https://lore.kernel.org/all/96906389c03ade50969027c149e5ca32@kernel.org/
- v2 cover: https://lore.kernel.org/all/20261205030427.933980-1-hang.zhengyang1010@gmail.com/
- v2 patch 1/2: https://lore.kernel.org/all/20261205030427.933980-2-hang.zhengyang1010@gmail.com/
- v2 patch 2/2: https://lore.kernel.org/all/20261205030427.933980-3-hang.zhengyang1010@gmail.com/
- Tejun 合入确认（for-7.4-fixes）: https://lore.kernel.org/all/b3b830f49083984bb14defdb8e0c343b@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到合入确认（2/2 已带 Cc stable # v7.3+，1/2 带 # v6.12+）

---
id: sched-20261205-003
date: '2026-12-05'
subject: "sched_ext: Fix two races between fork and scx_post_fork()"
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: "<20261204012744.195571-1-hang.zhengyang1010@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261204012744.195571-1-hang.zhengyang1010@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: [Tejun Heo]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261204012744.195571-1-hang.zhengyang1010@gmail.com>"
    date: '2026-12-04'
    summary: "2 补丁：scx_post_fork() 在 rq lock 下置 READY 并判类；switching_to_scx/switched_from_scx 跳过 INIT 任务；scx_rehome_task 保留 INIT"
    review_outcome: "Tejun 认可功能，要求注释解释 why、单次读状态、统一测试风格"
  - version: v2
    msgid: "<20261205030427.933980-1-hang.zhengyang1010@gmail.com>"
    date: '2026-12-05'
    summary: "按 Tejun 意见改注释与状态读取风格，无功能变化，rebase 到 for-7.4-fixes 82cd5232be43"
    review_outcome: "Tejun 当日合入 sched_ext/for-7.4-fixes，并给 2/2 追加 Cc stable # v7.3+"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: "sched_ext/for-7.4-fixes"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "跟踪 1/2（v6.12+）与 2/2（v7.3+）的 stable 回合，以及与 Andrea proxy donor 系列合并时 switching_to_scx() 返回 bool 的适配"
contribution_opportunities:
  - kind: testing
    description: "在 v7.4-rc + KASAN/lockdep 上复跑 debug 延迟 7 case 与长时间 cgroup 迁移压测"
  - kind: review
    description: "核对与 switching_to_scx() 返回 bool 的在途系列合并时的适配"
  - kind: testing
    description: "在 6.12+/7.3+ stable 候选内核回归两补丁"
generated_at: "2026-12-05T23:59:00+08:00"
source_email_count: 5
related_articles: []
tags: [sched_ext, cgroup]
---
