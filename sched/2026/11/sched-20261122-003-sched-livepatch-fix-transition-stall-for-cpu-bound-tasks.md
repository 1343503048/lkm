# sched, livepatch: Fix transition stall for CPU-bound tasks

## TL;DR

Dylan Hatch 的两补丁系列修复 livepatch 转换在 CPU 密集任务上的卡死：commit 676e8cf70cb0 把 `klp_sched_try_switch()` 从 `cond_resched()` 挪进 `__schedule()` 并加 `TASK_FREEZABLE` 门控后，CPU 密集 kthread / PF_USER_WORKER 线程（如 vhost）在内核循环里打转时无法完成 livepatch 转换。livepatch 维护者 Josh Poimboeuf 今日回帖，确认 Peter 的 commit 在非 ORC 架构上确实破坏了该场景，并担忧「每个 tick 对未打补丁任务强制全量抢占+栈回溯」的开销，给出改用 `klp_send_signals()` 踢线程的替代方案。方案仍在讨论中。

## 背景与问题

commit 676e8cf70cb0（"sched,livepatch: Untangle cond_resched() and live-patching"，Peter 的改动）把 `klp_sched_try_switch()` 从 `cond_resched()` 移入 `__schedule()`，并以 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控。这使 CPU 密集 kthread 或 PF_USER_WORKER 线程（如 `vhost-<pid>`）在内核循环中带 `cond_resched()` 打转时，livepatch 转换会卡死，两个原因：

1. CPU 上唯一可运行任务（cfs_rq->nr_queued == 1）在 `sched_tick()` 里不会被置 `TIF_NEED_RESCHED`，而 `klp_send_signals()` 里 `wake_up_state(task, TASK_INTERRUPTIBLE)` 对 TASK_RUNNING kthread 是 no-op；`_cond_resched()` 在 CONFIG_PREEMPTION=y 下也是 no-op，任务只在 `irqentry_exit_cond_resched()` 经 `TIF_NEED_RESCHED` 时才进入 `__schedule(SM_PREEMPT)`。
2. 即便经抢占或不可冻结睡眠进入 `__schedule()`，`curr->__state` 没有 `TASK_FREEZABLE`，`klp_sched_try_switch()` 跳过该任务。

## 技术方案

原补丁（patch 1/2，`Fixes: 676e8cf70cb0`）：移除 `TASK_FREEZABLE` 检查，改为内联检查 `TIF_PATCH_PENDING`（新增 `klp_sched_need_resched()`），并在 `sched_tick()` 里当 `klp_sched_need_resched(curr)` 为真时调 `resched_curr(rq)`，确保有 pending livepatch 的 CPU 密集任务在下一个 tick 进入 `__schedule()`。

作者注明局限：CPU 密集任务是 CPU 上唯一可运行任务时，从 `preempt_schedule_irq()` 进入 `__schedule(SM_PREEMPT)` 会在栈上留下 in-kernel 中断 pt_regs 帧，转换需 `arch_stack_walk_reliable()` 支持跨内核异常帧回溯（x86_64 上 CONFIG_UNWINDER_ORC=y 支持）；不支持的配置/架构（x86 FRAME_POINTER、arm64、powerpc、s390）仍需另一可运行任务把该任务切出去，直到异常边界可靠回溯（如 SFrame）可用。

Josh 今日回复（未测试的替代 diff）：承认「Peter 的 patch 把这个场景的非 ORC 都破坏了」，除 SFrame/EH_FRAME 外暂无他法；质疑 sched_tick 方案「对未打补丁任务是否每个 tick 都强制全量抢占+栈回溯」，提议改为在既有 `klp_send_signals()` escalation 路径里踢线程：去掉 `TASK_FREEZABLE` 门控，对 `PF_KTHREAD | PF_USER_WORKER` 任务在 `wake_up_state(TASK_INTERRUPTIBLE)` 无效时，若 `task_curr(task)` 则 `set_tsk_need_resched(task)` + `kick_process(task)` 强制其过 `__schedule()`。

## 版本演进与当前进展

*current_version: v1（2026-11-17，`<20261117045254.1048298-2-dylanbhatch@google.com>`）*。当日无新版本；进展为 livepatch 维护者 Josh Poimboeuf 给出 review 与替代方案。

## Maintainer 意见与讨论焦点

- **Josh Poimboeuf**（livepatch 维护者）：确认问题真实存在（「Peter's patch broke all non-ORC for this case」）；核心分歧在实现位置——不希望 sched_tick 对未打补丁任务每个 tick 强制全量抢占+栈回溯，主张复用 `klp_send_signals()` 的踢线程机制。
- 无 NAK；非 ORC 架构的异常边界可靠回溯（SFrame/EH_FRAME）是长期未决依赖，双方均认可。

## 合入评估

*likelihood=medium*。方向（修转换卡死）无异议，但 Josh 提出不同机制（踢线程 vs 每 tick resched），且非 ORC 架构的可靠回溯依赖 SFrame 等尚未落地。*blocking_issues*：Josh 建议改用 `klp_send_signals()` 踢线程，作者需评估或论证 sched_tick 路径的开销；非 ORC 架构仍缺异常边界可靠回溯。*next_action*：作者回应用 Josh 的方案或说明每 tick resched 的可接受性，并明确非 ORC 架构的边界处理。

## 效果评估

无量化数据；属正确性修复（消除 livepatch 转换卡死）。Josh 的方案标注为「untested」。

## 我可以参与的点

- **review**：评估两种机制的取舍——每 tick `resched_curr()` 对未打补丁任务的开销 vs `klp_send_signals()` 踢线程的收敛性；并核对 `task_curr()` + `set_tsk_need_resched()` + `kick_process()` 方案在 CPU 密集场景下是否覆盖原作者列出的两条卡死路径。

## 参考链接

- lore thread (patch 1/2): https://lore.kernel.org/all/20261117045254.1048298-2-dylanbhatch@google.com/
- Josh 今日回复: https://lore.kernel.org/all/awIMltMpXzhXiDpU@jpoimboe/

---
id: sched-20261122-003
date: '2026-11-22'
subject: "sched, livepatch: Fix transition stall for CPU-bound tasks"
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: "<20261117045254.1048298-1-dylanbhatch@google.com>"
lore_url: "https://lore.kernel.org/all/awIMltMpXzhXiDpU@jpoimboe/"
authors: [Dylan Hatch]
maintainers_involved: [Josh Poimboeuf]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261117045254.1048298-2-dylanbhatch@google.com>"
    date: '2026-11-17'
    summary: "移除 TASK_FREEZABLE 门控，sched_tick 里 klp_sched_need_resched 时 resched_curr"
    review_outcome: "Josh 确认问题、质疑每 tick 全量抢占开销，提议改 klp_send_signals() 踢线程"
upstream_commit: null
fixes_commit: "676e8cf70cb0"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "Josh 建议改用 klp_send_signals() 踢线程，作者需评估或论证 sched_tick 路径开销"
    - "非 ORC 架构缺异常边界可靠回溯（依赖 SFrame/EH_FRAME）"
  next_action: "作者回应用 Josh 的方案或论证每 tick resched 可接受，并明确非 ORC 架构边界处理"
contribution_opportunities:
  - kind: review
    description: "评估每 tick resched_curr vs klp_send_signals 踢线程的取舍与覆盖性"
generated_at: "2026-11-23T01:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [preempt]
---