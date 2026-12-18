---
id: sched-20261217-012
date: '2026-12-17'
subject: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261217032833.1541166-1-dylanbhatch@google.com>
lore_url: https://lore.kernel.org/all/20261217032833.1541166-1-dylanbhatch@google.com/
authors:
- Dylan Hatch
maintainers_involved: []
current_version: v3
patch_series:
- version: v1
  msgid: <20261117045254.1048298-1-dylanbhatch@google.com>
  date: '2026-11-22'
  summary: sched_tick() hook + 内联 TIF_PATCH_PENDING 检查修 CPU-bound 任务 livepatch 转换卡死
  review_outcome: Josh Poimboeuf 建议改用 klp_send_signals()
- version: v2
  msgid: <20261125041900.3243569-1-dylanbhatch@google.com>
  date: '2026-11-25'
  summary: 按 Josh 方案重做：去掉 per-tick 抢占，klp_send_signals() 对仍运行任务调用 resched_cpu()，新增
    test-cond-resched.sh
  review_outcome: Peter Zijlstra 追问 freezer 交互并给出 klp_try_to_freeze() 示意 diff
- version: v3
  msgid: <20261217032833.1541166-1-dylanbhatch@google.com>
  date: '2026-12-17'
  summary: 5 补丁：修栈检查竞态、同步模块 load/unload、用 TIF_PATCH_PENDING+SM_NONE/SM_PREEMPT 替换
    TASK_FREEZABLE 并 resched_cpu()、在 freezer 入口调用 klp_try_to_freeze()、新增完整 livepatch
    kselftest
  review_outcome: sashiko 报 1 项 Medium（非可抢占栈展开），今日无人类维护者回复
upstream_commit: null
fixes_commit: 676e8cf70cb0
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 今日无人类维护者 review（Peter/Josh 尚未对 v3 表态）
  - sashiko 报非可抢占栈展开/transitions 期间 __schedule() 栈回溯 Medium 问题
  - patch 4 在 freezer 入口的开销与 PF_NOFREEZE/PREEMPT_RT 语义需评估
  - 部分架构（arm64/powerpc/s390/x86 FRAME_POINTER）可靠栈不支持 in-kernel pt_regs 帧
  next_action: 等待 Peter/Josh 评审并回应 sashiko Medium 问题；确认各架构下 patch 3 的转换覆盖
contribution_opportunities:
- kind: testing
  description: 在 x86_64 ORC、arm64、powerpc、s390、x86 FRAME_POINTER 上跑 test-cond-resched.sh
    记录转换成功/失败
- kind: review
  description: 审 patch 1/2 竞态修复与 patch 4 的 freezer 入口开销/PF_NOFREEZE/PREEMPT_RT 保护
- kind: testing
  description: 构造 freezer+livepatch 并发场景比较 v3 与 Peter 示意方案行为
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261122-003
- sched-20261125-013
- sched-20261126-021
tags:
- preempt
- hang
title: 'sched, livepatch: Fix transition stall for CPU-bound tasks'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>：Dylan Hatch 的两补丁系列修复 livepatch 转换在 CPU 密集任务上的卡死：commit `676e8cf70cb0` 把 `klp_sched_try_switch()` 从 `cond_resched()` 挪进 `__schedule()` 并加 `TASK_FREEZABLE` 门控后，CPU 密集 kthread / `PF_USER_WORKER` 线程（如 vhost）在内核循环中打转时无法完成 livepatch 转换；livepatch 维护者 Josh Poimboeuf 当日回帖确认问题，担忧「每 tick 强制抢占+栈回溯」的开销，给出改用 `klp_send_signals()` 踢线程的替代方案。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>：**v2 发出（2 补丁）**——完全采纳 Josh 的方向，去掉 `sched_tick()` hook 与 `TASK_FREEZABLE` 门控，改为在 `klp_send_signals()` 里对所有仍在运行的任务调用 `resched_cpu()`（含用户态长时间内核循环），并唤醒可中断睡眠的 `PF_USER_WORKER`；新增 `test-cond-resched.sh` 等 selftest。Peter Zijlstra 评审追问 freezer 如何处理此类任务。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>：**Peter Zijlstra 连续追问并把问题指向 freezer**——否定用 TIF 位判断抢占状态的思路；在 v2 线程追问「how isn't any of this a problem for the freezer?」；提出应先让 `try_to_freeze()` / `kthread_freezable_should_stop()` 也做 livepatch 切换，并贴出 `klp_try_to_freeze()` 示意 diff。作者当日未回复。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-012-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261217-012</a>（今天）：**v3 发出（5 补丁）**——相对 v2 大量扩展：① 新增 patch 1 修 `klp_check_stack_func()` 的栈竞态（任务在 `klp_ftrace_handler()`/`ftrace_caller` 内被抢占时栈上仍是 `func->old_func`）；② 新增 patch 2 同步 lockless `__klp_sched_try_switch()` 读者与模块 load/unload；③ patch 3 用 `TIF_PATCH_PENDING` + `SM_NONE`/`SM_PREEMPT` 门控替换 `TASK_FREEZABLE`、在 `klp_send_signals()` 用 `resched_cpu()`、跳过 exiting 任务并加 `klp_synchronize_transition()` 屏障与 PREEMPT_RT 抢占保护；④ 新增 patch 4 在 `try_to_freeze()` 与 `kthread_freezable_should_stop()` 中调用 `klp_try_to_freeze()`（采纳 Peter 的 freezer 方向）；⑤ 新增 patch 5 livepatch kselftest（`test-cond-resched.sh`，387 行 + 235 行测试模块）。sashiko-bot 对 patch 3 报 1 项 Medium（livepatch: non-preemptible stack unwinds in `__schedule()` during transitions）；今日缓存无人类维护者回复。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>）commit `676e8cf70cb0`（"sched,livepatch: Untangle cond_resched() and live-patching"）把 `klp_sched_try_switch()` 从 `cond_resched()` 移入 `__schedule()` 并以 `READ_ONCE(curr->__state) & TASK_FREEZABLE` 门控。这使 CPU 密集 kthread 或 `PF_USER_WORKER` 线程（如 `vhost-<pid>`、io_uring SQPOLL）在内核循环中带 `cond_resched()` 打转时 livepatch 转换卡死：

1. CPU 上唯一可运行任务不会在 `sched_tick()` 被置 `TIF_NEED_RESCHED`；`klp_send_signals()` 的 `wake_up_state(TASK_INTERRUPTIBLE)` 对 TASK_RUNNING 是 no-op，`set_notify_signal()` 只置 `TIF_NOTIFY_SIGNAL` 而非 `TIF_NEED_RESCHED`，reschedule IPI 返回内核态后不进入 `__schedule()`。
2. 即便进入 `__schedule()`，`curr->__state` 无 `TASK_FREEZABLE` 也会跳过 `klp_sched_try_switch()`。

v2 之后 Peter 把焦点指向 freezer：CPU 密集循环能否被打断依赖 `cond_resched()`（PREEMPTION=y 时也是 no-op）或 `try_to_freeze()`/`kthread_freezable_should_stop()`；冻结与 livepatch 切换面临同源「循环内无检查点」问题。v3 采纳了 freezer 检查点思路（patch 4），同时补上了 v2 未覆盖的栈竞态与模块 load/unload 竞态。

## 技术方案
v3 为 5 补丁（12 文件 +816/−37，base `0c2bc7e77f8a`）：

- **1/5 `livepatch: Check old_func in klp_check_stack_func()`**：修 `klp_check_stack_func()` 竞态（任务被 off-CPU 抢占时已存在，`klp_sched_try_switch()` 在内核抢占运行时放大）——任务在 `klp_ftrace_handler()`/`ftrace_caller` 内被抢占，`ftrace_regs` 已重定向到 `func->new_func`/`prev->new_func`，但栈上仍是 `func->old_func`，需同时检查 `old_func`。
- **2/5 `livepatch: Synchronize klp_sched_try_switch() with module load/unload`**：修 lockless `__klp_sched_try_switch()` 读者与 `klp_module_coming()`/`klp_module_going()` 竞态——在 `klp_patch_func()` 中先把 `ops->func_stack` 初始化完再挂到 `klp_ops`；模块 load/unload 时在 `klp_mutex` 下 lazily 暂停/同步 `klp_sched_try_switch()`；`!CONFIG_JUMP_LABEL` 下 `klp_resched_enable()` 用 `smp_wmb()` 排序。
- **3/5 `sched, livepatch: Fix transition stall for CPU-bound tasks`**（本线程补丁）：
  - `__schedule()` 调用 `klp_sched_try_switch(prev, sched_mode == SM_NONE || sched_mode == SM_PREEMPT)`；`klp_sched_try_switch()` 去掉 `TASK_FREEZABLE` 检查，改为内联检查 `TIF_PATCH_PENDING` 且仅限 `SM_NONE`/`SM_PREEMPT`（跳过 `SM_IDLE` 与 `SM_RTLOCK_WAIT`）；livepatch 安全性由 `klp_check_stack()` 的 `stack_trace_save_tsk_reliable()` 保证。
  - `klp_resched_enable()` 仅在 `klp_have_reliable_stack()` 时启用 static key。
  - `klp_send_signals()` 中对仍运行的任务用 `resched_cpu()` 强制经过 `__schedule()`（非 kthread 任务含 `PF_USER_WORKER` 仍 `set_notify_signal()` + `wake_up_state()` 唤醒可中断睡眠，运行中任务走 `resched_cpu()`；`resched_cpu()` 不放进 `<linux/sched.h>`，在 `transition.h` 私有声明）。
  - `__klp_sched_try_switch()` 跳过 exiting 任务（`current->exit_state != 0`）；`klp_try_complete_transition()` 在 unpatch/replace 时于 `klp_resched_disable()` 后调用 `klp_synchronize_transition()`。
  - `klp_copy_process()` 与 `klp_try_switch_task(current)` 当前任务路径加 `guard(preempt)()`，防止 CONFIG_PREEMPT_RT 下 `tasklist_lock` 可抢占导致 `TIF_PATCH_PENDING`/`patch_state` 撕裂或栈遍历期间 per-CPU `klp_stack_entries` 被覆盖。
  - 作者说明限制：当 CPU 密集任务是 CPU 上唯一可运行任务时，从 `preempt_schedule_irq()` 进入 `__schedule(SM_PREEMPT)` 会在栈上留有内核中断 `pt_regs` 帧，完成转换需要 `arch_stack_walk_reliable()` 支持跨 in-kernel exception frame 展开（x86_64 ORC 可；x86 FRAME_POINTER、arm64、powerpc、s390 仍需要其它路径）。
- **4/5 `freezer, livepatch: Try livepatch switch in freezer entry points`**：新增 `klp_try_to_freeze()`（`include/linux/livepatch_sched.h`），在 `include/linux/freezer.h` 的 `try_to_freeze()`（含 `!CONFIG_FREEZER` 版本）与 `kernel/kthread.c` 的 `kthread_freezable_should_stop()` 中调用，对 `PF_NOFREEZE` 豁免并用 `guard(preempt)` 保护——采纳 Peter 此前示意 diff 的思路，为可冻结 kthread 与 kthread workers 提供正常进程上下文的同步切换点。
- **5/5 `selftests/livepatch: Add cond_resched() and freezer transition tests`**：新增 `test-cond-resched.sh`（387 行）与测试模块 `test_klp_cond_resched.c`（235 行），覆盖 `try_to_freeze()` 的 `klp_try_to_freeze()` 路径与 `klp_send_signals()` 的 reschedule 路径（kthread 与用户态内核循环），并包含 O_APPEND 清理、`klp_patch_pending()` 与 patch_state/deadline 循环退出等测试。

## 版本演进与当前进展
*current_version: v3（2026-12-17，`<20261217032833.1541166-1-dylanbhatch@google.com>`，5 补丁）*。

- v1（11-22，`<20261117045254.1048298-1-dylanbhatch@google.com>`，2 补丁）：`sched_tick()` hook + 内联 `TIF_PATCH_PENDING` 检查；Josh 建议改用 `klp_send_signals()`（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-003-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261122-003</a>）。
- v2（11-25，`<20261125041900.3243569-1-dylanbhatch@google.com>`，2 补丁）：按 Josh 方案重做，去掉 per-tick 抢占；Peter 追问 freezer（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-013-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261125-013</a>）。
- 11-26：Peter 否定 TIF 位判断并给出 `klp_try_to_freeze()` 示意 diff，作者当日未回复（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-021-sched-livepatch-fix-transition-stall-for-cpu-bound-tasks.html">sched-20261126-021</a>）。
- **12-17（今天）**：v3（5 补丁）发出，新增栈检查、模块 load/unload 同步、freezer 入口 hook 与完整 kselftest；sashiko-bot 对 patch 3 报 1 项 Medium；今日缓存无人类维护者回复。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：此前强烈主张统一处理 freezer 与 livepatch 检查点，否定用 TIF 位代表抢占状态；今日缓存未见对 v3 的回复（其 v2 意见已被 patch 3/4 部分吸收）。
- **Josh Poimboeuf（livepatch 维护者）**：此前提出用 `klp_send_signals()` 踢线程的方向（v2/v3 已采纳）；今日缓存未见回复。
- **sashiko-bot（自动 review）**：今日对 v3 patch 3 报 1 项 Medium——「livepatch: non-preemptible stack unwinds in `__schedule()` during transitions」，与 patch 3 自己在 changelog 提到的 in-kernel interrupt pt_regs 帧下可靠栈展开问题相关。
- **作者 Dylan Hatch**：v3 主动回应了 Peter 的 freezer 方向并补充 4 个补丁；今日未再发言。
- 无 NAK；焦点是 patch 3 的栈展开限制（无可靠栈架构/非 ORC）与 patch 4 在 freezer 入口调用 `klp_try_to_freeze()` 的开销与正确性。

## 合入评估
*likelihood=medium*。v3 显著回应了 Peter 的 freezer 质疑（patch 4）并补齐 v2 暴露的竞态与 selftest，方向更完整；但今日零人类 review、sashiko 的 Medium 问题（transition 期间在 `__schedule()` 内非可抢占栈展开）仍需处理，且作者自己列出的架构限制（arm64/powerpc/s390/x86 FRAME_POINTER）意味着部分配置仍不能靠该路径完成转换。*blocking_issues*：① 等 Peter/Josh 对 v3 的 review；② sashiko 所指非可抢占栈展开/可靠栈限制需确认或修；③ patch 4 在 `try_to_freeze()`/`kthread_freezable_should_stop()` 路径的开销与 `PF_NOFREEZE` 语义需评估；④ patch 1/2 的新竞态修复需评审。*next_action*：等待维护者评审并回应 sashiko Medium 问题；确认各架构下 patch 3 的转换覆盖。

## 效果评估
正确性修复，无性能数据。作者 v3 新增 kselftest（`test-cond-resched.sh` + 测试模块）覆盖 `try_to_freeze()` 与 `klp_send_signals()` reschedule 路径；v3 是否已在作者机器上跑通与具体结果今日缓存未给出（昨日 v2 也无具体通过数据）。sashiko 的 Medium 发现指出在特定上下文（non-preemptible stack unwinds）行为风险，需作者回复。

## 我可以参与的点
- **testing**：在 x86_64 ORC 与 arm64/powerpc/s390（或 x86 FRAME_POINTER）上跑 v3 的 `test-cond-resched.sh`，记录哪些架构/配置能完成转换、哪些在 in-kernel interrupt pt_regs 帧下失败，回帖给作者与维护者。
- **review**：审阅 patch 1/2 的栈检查与模块 load/unload 同步逻辑、patch 4 在 `try_to_freeze()` 中调用 `klp_try_to_freeze()` 的开销及 `PF_NOFREEZE`/PREEMPT_RT 保护。
- **testing**：构造 freezer + livepatch 并发场景（kthread 自旋、`PF_USER_WORKER`、io_uring SQPOLL、用户态长内核循环），比较 v3 与 Peter 的示意方案在 suspend/hibernate 与 livepatch 转换下的行为。

## 参考链接
- v3 cover（今天）: https://lore.kernel.org/all/20261217032833.1541166-1-dylanbhatch@google.com/
- v3 patch 3/5（今天）: https://lore.kernel.org/all/20261217032833.1541166-4-dylanbhatch@google.com/
- sashiko-bot 对 patch 3 的回复（今天）: https://lore.kernel.org/all/sashiko-outbox-274416@kernel.org/
- v2 cover: https://lore.kernel.org/all/20261125041900.3243569-1-dylanbhatch@google.com/
- v1 cover: https://lore.kernel.org/all/20261117045254.1048298-1-dylanbhatch@google.com/
- Peter 此前回复（TIF 批评）: https://lore.kernel.org/all/20261126140558.GF49833@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
