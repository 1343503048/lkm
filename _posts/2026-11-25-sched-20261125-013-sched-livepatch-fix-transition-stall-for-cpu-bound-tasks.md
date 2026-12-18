---
id: sched-20261125-013
date: '2026-11-25'
subject: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261117045254.1048298-1-dylanbhatch@google.com>
lore_url: https://lore.kernel.org/all/20261125041900.3243569-1-dylanbhatch@google.com/
authors:
- Dylan Hatch
maintainers_involved:
- Josh Poimboeuf
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: <20261117045254.1048298-2-dylanbhatch@google.com>
  date: '2026-11-17'
  summary: 移除 TASK_FREEZABLE 门控，sched_tick 里 klp_sched_need_resched 时 resched_curr
  review_outcome: Josh 确认问题、质疑每 tick 全量抢占开销，提议改 klp_send_signals() 踢线程
- version: v2
  msgid: <20261125041900.3243569-1-dylanbhatch@google.com>
  date: '2026-11-25'
  summary: klp_send_signals() 对所有未迁移运行任务 resched_cpu，唤醒 PF_USER_WORKER，新增 cond_resched
    selftest
  review_outcome: Peter 追问 freezer 交互；Josh 方向已采纳
upstream_commit: null
fixes_commit: 676e8cf70cb0
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 追问去掉 TASK_FREEZABLE 门控后 freezer/suspend 如何处理，待作者回答
  - arm64/powerpc/s390/FRAME_POINTER 等缺异常边界可靠回溯，selftest 会失败
  next_action: 作者解释 freezer 处理并补测试；推进异常边界可靠回溯依赖
contribution_opportunities:
- kind: testing
  description: 在 arm64（SFrame/eh_frame）与 x86 FRAME_POINTER 上跑 test-cond-resched.sh
    并回帖数据
- kind: review
  description: 分析去掉 TASK_FREEZABLE 门控对 freezer/suspend 与 klp_sched_try_switch 的影响
- kind: testing
  description: 开启 rv opid monitor 验证 resched_cpu 路径不触发 monitor 违规
generated_at: '2026-11-26T00:18:00+08:00'
source_email_count: 4
related_articles:
- sched-20261122-003
tags:
- preempt
title: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>：Dylan Hatch 的两补丁系列修复 livepatch 转换在 CPU 密集任务上的卡死：commit 676e8cf70cb0 把 `klp_sched_try_switch()` 从 `cond_resched()` 挪进 `__schedule()` 并加 `TASK_FREEZABLE` 门控后，CPU 密集 kthread / PF_USER_WORKER 线程（如 vhost）在内核循环里打转时无法完成 livepatch 转换。livepatch 维护者 Josh Poimboeuf 当日回帖，确认 Peter 的 commit 在非 ORC 架构上确实破坏了该场景，并担忧「每个 tick 对未打补丁任务强制全量抢占+栈回溯」的开销，给出改用 `klp_send_signals()` 踢线程的替代方案。方案仍在讨论中。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>（今天）：**v2 系列发出**（2 补丁）——完全采纳 Josh 的方向，去掉 `sched_tick()` hook 与 `TASK_FREEZABLE` 门控，改为在 `klp_send_signals()` 里对所有仍在运行的任务调用 `resched_cpu()`（含用户态长时间内核循环），并同时唤醒可中断睡眠的 `PF_USER_WORKER`；新增 `test-cond-resched.sh` 等 livepatch kselftest 验证 kthread 与用户任务两条路径。作者说明因 rv `opid` 监控不允许 `sched_need_resched`（`irq_off=0,preempt_off=1`）故用 `resched_cpu()`。Peter Zijlstra 评审追问 freezer 如何处理此类任务。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>）commit 676e8cf70cb0（"sched,livepatch: Untangle cond_resched() and live-patching"，Peter 的改动）把 `klp_sched_try_switch()` 从 `cond_resched()` 移入 `__schedule()`，并以 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控。这使 CPU 密集 kthread 或 PF_USER_WORKER 线程（如 `vhost-<pid>`）在内核循环中带 `cond_resched()` 打转时，livepatch 转换会卡死，两个原因：

1. CPU 上唯一可运行任务（cfs_rq->nr_queued == 1）在 `sched_tick()` 里不会被置 `TIF_NEED_RESCHED`，而 `klp_send_signals()` 里 `wake_up_state(task, TASK_INTERRUPTIBLE)` 对 TASK_RUNNING kthread 是 no-op；`_cond_resched()` 在 CONFIG_PREEMPTION=y 下也是 no-op，任务只在 `irqentry_exit_cond_resched()` 经 `TIF_NEED_RESCHED` 时才进入 `__schedule(SM_PREEMPT)`。
2. 即便经抢占或不可冻结睡眠进入 `__schedule()`，`curr->__state` 没有 `TASK_FREEZABLE`，`klp_sched_try_switch()` 跳过该任务。

v2 背景补充：问题还发生在 `PF_USER_WORKER` 线程以 `TASK_INTERRUPTIBLE` 睡眠时（`curr->__state` 无 `TASK_FREEZABLE`），以及用户态任务在长内核循环中（`cond_resched()` 在 PREEMPTION=y 下为 no-op）无法被 `klp_send_signals()` 的 `set_notify_signal()`（只置 `TIF_NOTIFY_SIGNAL`、不置 `TIF_NEED_RESCHED`）拉进 `__schedule()`。

## 技术方案

原 v1（patch 1/2，`Fixes: 676e8cf70cb0`）：移除 `TASK_FREEZABLE` 检查，改为内联检查 `TIF_PATCH_PENDING`（新增 `klp_sched_need_resched()`），并在 `sched_tick()` 里当 `klp_sched_need_resched(curr)` 为真时调 `resched_curr(rq)`，确保有 pending livepatch 的 CPU 密集任务在下一个 tick 进入 `__schedule()`。

v2（今天，2 补丁）按 Josh Poimboeuf 的方案重做：

- **1/2 `sched, livepatch: Fix transition stall for CPU-bound tasks`**（`Fixes: 676e8cf70cb0`，Suggested-by: Josh Poimboeuf）：
  - `klp_sched_try_switch()` 去掉 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控，改为 `unlikely(test_tsk_thread_flag(curr, TIF_PATCH_PENDING))` 内联判断后调 `__klp_sched_try_switch()`（`include/linux/livepatch_sched.h`）；并导出 `resched_cpu()` 声明（`include/linux/sched.h`）。
  - `klp_send_signals()` 中把 `PF_USER_WORKER` 与 `PF_KTHREAD` 同等处理：`wake_up_state(task, TASK_INTERRUPTIBLE)` 若成功唤醒则 `continue`；否则对仍在运行的任务调用 `resched_cpu()` 强制其经过 `__schedule()`（不再局限在 `PF_KTHREAD | PF_USER_WORKER` 分支内，故也覆盖用户任务在内核长循环的场景），从而在 `klp_sched_try_switch()` 完成切换。
  - 说明：因 `rv/monitors/opid/opid.c` 的 monitor 规则不允许 `sched_need_resched` 事件在 `irq_off=0,preempt_off=1` 状态出现，Josh 原建议的 `set_tsk_need_resched()` 不可用，改用作者 AI 工具建议的 `resched_cpu()`。
- **2/2 `selftests/livepatch: Add cond_resched() transition tests`**：新增 `test-cond-resched.sh`（204 行）与 `test_modules/test_klp_cond_resched.c`（141 行），确定性演练 `klp_send_signals()` 的 reschedule 路径，覆盖 CPU 密集 kthread 与内核态用户任务两种场景；Sashiko 指出的 `target_cpu` 越界检查也已补上（`test_klp_cond_resched` 调 `cpu_online()` 前做 bounds check）。
- 可靠栈回溯边界：唯一可运行任务从 `preempt_schedule_irq()` 进入 `__schedule(SM_PREEMPT)` 时栈上有内核中断 `pt_regs` 帧，切换需 `arch_stack_walk_reliable()` 支持跨内核异常帧回溯；x86_64 的 `CONFIG_UNWINDER_ORC=y` 已支持且测试通过，arm64/powerpc/s390 或 x86 `CONFIG_FRAME_POINTER=y` 仍会失败，需等异常边界可靠回溯（如 arm64 的 SFrame 系列或 `.eh_frame` 派生 unwind 表）。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125041900.3243569-1-dylanbhatch@google.com>`）*。

- v1（2026-11-17，`<20261117045254.1048298-2-dylanbhatch@google.com>`）：`sched_tick` 里 resched_curr + 去掉 TASK_FREEZABLE 门控；Josh 确认问题、质疑每 tick 全量抢占开销，提议改 `klp_send_signals()` 踢线程。
- v2（今天）：按 Josh 意见改为 `klp_send_signals()` + `resched_cpu()`，覆盖用户任务，新增 selftest；Peter Zijlstra 当日回复询问 freezer 如何应对。

## Maintainer 意见与讨论焦点

- **Josh Poimboeuf（livepatch 维护者）**：此前（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>）确认问题真实存在（「Peter's patch broke all non-ORC for this case」），反对 `sched_tick` 每 tick 全量抢占，主张复用 `klp_send_signals()` 踢线程；v2 已采纳其方向与 Suggested-by。
- **Peter Zijlstra（sched 维护者）**：今日对 v2 0/2 提问「How does the freezer handle this? I mean, systems doing this must also still suspend, right?」——即质疑去掉 `TASK_FREEZABLE` 门控后，系统 suspend/freezer 与 livepatch 转换如何共存。尚未给出明确反对或 NAK。
- 未决点：非 ORC/非 x86_64 架构（arm64、powerpc、s390、FRAME_POINTER）仍需异常边界可靠回溯才能通过 selftest；Peter 的 freezer 交互问题待作者回答。

## 合入评估

*likelihood=medium*。v2 完整回应了 Josh 的机制意见，补齐 selftest 与边界检查，方向更易被接受；但 Peter 新提出 freezer 交互问题尚未答复，且多架构可靠回溯依赖仍存。*blocking_issues*：① Peter 的 freezer 交互疑问需作者解释/验证（去掉 `TASK_FREEZABLE` 对 suspend 的影响）；② arm64/powerpc/s390 等非 ORC 架构需 SFrame/eh_frame 等异常边界可靠回溯才能完成 sole-runnable CPU-bound 任务切换；③ 等待 livepatch/sched 维护者确认。*next_action*：作者回帖解释 freezer 处理路径并可能补测试；推进多架构可靠回溯依赖。

## 效果评估

暂无性能数据；v2 说明在 x86_64 + `CONFIG_UNWINDER_ORC=y` 下 `test-cond-resched.sh` 通过；arm64 结合 SFrame unwinder 系列或等效 unwind 表时测试也通过；其他配置会暴露限制并失败。邮件未给出 stall 的量化改进数据。

## 我可以参与的点

- **testing**：在 arm64（配合 SFrame/eh_frame unwind 表）与 x86 `CONFIG_FRAME_POINTER=y` 上跑 v2 的 `test-cond-resched.sh`，记录各架构通过/失败情况并回帖补充数据。
- **review**：分析 Peter 的 freezer 问题——去掉 `TASK_FREEZABLE` 门控后，`__schedule()` 中 `klp_sched_try_switch()` 对可冻结任务/冻结中的任务是否有影响，以及 `resched_cpu()` 在 freezer 阶段的安全性。
- **testing**：在启用 `rv` `opid` monitor 的内核上验证 `resched_cpu()` 路径不会触发 monitor 违规（作者已指出 `set_tsk_need_resched()` 会报错）。

## 参考链接

- v2 0/2: https://lore.kernel.org/all/20261125041900.3243569-1-dylanbhatch@google.com/
- v2 1/2: https://lore.kernel.org/all/20261125041900.3243569-2-dylanbhatch@google.com/
- v1 1/2: https://lore.kernel.org/all/20261117045254.1048298-2-dylanbhatch@google.com/
- Dylan 回复 Josh: https://lore.kernel.org/all/CADBMgpzifnY=3wF2vt01UTaqPE68N2e9oe5WoSMDUrdgBSWgvA@mail.gmail.com/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261125095056.GZ2668804@noisy.programming.kicks-ass.net/
- 旧文 Josh 回复: https://lore.kernel.org/all/awIMltMpXzhXiDpU@jpoimboe/
