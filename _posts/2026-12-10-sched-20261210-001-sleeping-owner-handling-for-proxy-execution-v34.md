---
id: sched-20261210-001
date: '2026-12-10'
subject: Sleeping Owner Handling for Proxy Execution (v34)
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261202035248.1210026-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
authors:
- John Stultz
maintainers_involved:
- Peter Zijlstra
- Andrea Righi
current_version: v34
patch_series:
- version: v33
  msgid: <20261023220431.1106611-8-jstultz@google.com>
  date: '2026-10-23'
  summary: 7 补丁：find_proxy_task() 处理 sleeping owner，作者 11-26 预告 migrate_task_rq()
    调用与 migrate_task_rq_dl() 放宽
  review_outcome: K Prateek/Tejun 多轮 review；1/7 获 Tejun Tested-by
- version: v34
  msgid: <20261202035248.1210026-1-jstultz@google.com>
  date: '2026-12-02'
  summary: 14 补丁：Sleeping Owner Handling + PSI/RT-DL/blocked_donor/migrate_task_rq/core-sched/DEQUEUE_SPECIAL/RCU
    修复与 cycle 检测；12-10 Peter 否决 patch 10，给出 patch 08 简化与 patch 05 mask/class-change
    改法
  review_outcome: Peter 否定 patch 10、patch 09 逻辑可行但 changelog 不清、patch 08 改直接调 migrate_task_rq；Mathieu
    实测验证 patch 05 两个 hunk；Andrea 指出 patch 14 与 sched_ext 的 task_woken_scx 不配对
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 10 被 Peter 明确否定（应由 futex 保证无环），需撤回或重做
  - patch 08 需改为 proxy_set_task_cpu() 内直接调用 migrate_task_rq()
  - patch 05 mask 检查与 class-change resched_curr 尚未形成 v35
  - patch 09 changelog 需重写
  - patch 14 sched_ext ENQUEUE_WAKEUP/task_woken_scx 不配对、wakelist 竞态与 owner 生命周期待最终补丁
  - PELT、nr_iowait、性能回归复评、chain migration 等未决
  next_action: John 按 Peter 意见重做 patch 10、更新 patch 08/05/09 并回应 Andrea 后发 v35；Andrea
    respin 其补丁；跟踪 patch 14 与 sched_ext 交互
contribution_opportunities:
- kind: testing
  description: 在 v34 + Mathieu/Peter hunk 上跑 FIFO/SCHED_OTHER/sched_ext class-change
    mutex 压测与 Zhan wakelist 复现，验证 stale donor 计数归零
- kind: review
  description: 审阅 patch 08 改直接调 migrate_task_rq() 对 trace/DL 带宽/PELT 的影响，以及 patch
    10 撤回后 futex 侧无环保证
- kind: discussion
  description: 协助梳理 patch 14 的 ENQUEUE_WAKEUP/task_woken_scx 交互应落 sched_ext 侧还是核心侧
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 7
related_articles:
- sched-20261125-005
- sched-20261126-011
- sched-20261202-002
- sched-20261203-002
- sched-20261209-010
tags:
- proxy_execution
- core_sched
- deadline
- rt
title: Sleeping Owner Handling for Proxy Execution (v34)
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（以 donor 调度上下文运行）unlock 唤醒 donor 时，`ttwu_runnable()` 的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较而不重调度，owner 继续占用 FIFO 99 等高优先级上下文；Ramin Moussavi 给出单 CPU 硬件复现（FIFO 任务延迟 51ms 级）与三处 6.18.y 原型，实测降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁（不再因 `p->is_blocked && !task_on_rq_migrating(p)` 提前退出），部分回应 Andrea 与 Juri/K Prateek 的关切。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」，聚合 K Prateek/Shubhang Kaushik/Mathieu/Yu-Ting Tseng 等人的一批正确性修复（PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、TASK_DEAD 不重新激活、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等）并加入初版 chain cycle 检测；K Prateek 对 patch 03/04/05/07/08 给出 review（patch 04 给 `Reviewed-by`）；Zhan Xusheng 报 patch 14 wakelist 竞态，K Prateek 指出同一路径还有 owner UAF 窗口并建议 `guard(irqsave)`。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：patch 08 与 patch 14 推进但均未闭环。John 同意 K Prateek 改用 `set_task_cpu()` 的建议但担心 proxy migration 的 `sched_migrating` trace 语义，随后报改用完整 `set_task_cpu()` 会命中 `WARN_ON_ONCE(state != TASK_RUNNING && state != TASK_WAKING && !p->on_rq)`；K Prateek 建议末尾加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan 论证 patch 14 的 owner 在 `guard(preempt)()` + `call_rcu()` 下无需关中断即安全。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-010-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261209-010</a>：**三条线的新讨论，均未收敛**——① Kayra Cizmeci 对 patch 01/14（PSI 保留 sleep-persistent flags）给出 `Reviewed-by`（仅 stale comment nit）；② Peter Zijlstra 质疑 patch 05/14（Clear blocked_donor）与 patch 07/14（Avoid transient blocked_donor cycles）：`owner->blocked_donor` 必然是 blocked task，按 patch 3 其唤醒必触发 reschedule，改变 blocked task 的亲和性在唤醒前不应生效（「What am I missing?」），并强调 futex 必须先做完整死锁分析从构造上避免循环；Mathieu 回复承认 wake-up 场景已被 patch 3 覆盖，但给出 SCHED_EXT 切换（`scx_prepare_setscheduler()` → `sched_proxy_block_task()` 只对 `rq->donor` 重调度）与 `affine_move_task()`（移动非 running queued task，链中中间任务正是）两条路径，并推演三任务链 UAF（随后更正需第四个排队 waiter，「O 携带指向另一 rq 任务的 blocked_donor 继续运行」部分已复现）；Peter 指出 `scx_prepare_setschedule()` 已损坏并将被移除，批评「fight symptoms not address root cause」，并亲自给出 `task_in_donor_chain(rq, p)` helper 及在 `affine_move_task()`/`proxy_needs_return()` 替换的 diff 方向（12-09 讨论的延续在 12-10 由 Peter 对 patch 05 给出最终整理与 Mathieu 实测验证）。
- sched-20261210（今天）：**维护者 Peter Zijlstra 首次对 v34 多个补丁逐条表态，Mathieu 与 Andrea 给出实测与 sched_ext 侧意见**。Peter 对 patch 10（cycle 检测/打断）明确否定——「Yeah, lets not do this. Futex gets to ensure it never introduces a cycle; then we don't have to deal with them.」；对 patch 08 认为 proxy 移动不是真正迁移，不建议记录为 migration，并给出在 `proxy_set_task_cpu()` 中调用 `p->sched_class->migrate_task_rq(p, new_cpu)` 的简化改法（另回复 K Prateek 可用 `proxy_set_task_cpu()` 探测/`trace_printk()`）；对 patch 09 认为 changelog「As is, this is unintelligible. Not enough context」但「The patch seems fine」；对 patch 05 认可 Mathieu 指出的 `proxy_needs_return()` 未检查 CPU mask 问题（带 `cpumask_test_cpu(task_cpu(p), p->cpus_ptr)` 修法）以及 class change 路径遗漏，并给出在 `sched_change_block_task()` 对 `task_in_donor_chain(rq, p)` 调 `resched_curr(rq)` 的代码。Mathieu 用自建 mutex/FIFO 测试验证：无 patch 5 时 stale `blocked_donor` 检查在 30 轮中 27 轮触发；加 Peter 的 mask hunk 后 SCHED_OTHER 与 FIFO 均在 30/30 轮运行于 CPU1；加 class-change hunk 后 scx 切换场景不再触发。Andrea Righi 则在 patch 14 线程指出 `ENQUEUE_WAKEUP` 让 sched_ext 期待 `task_woken_scx()` 却从未调用，导致 `ddsp_deferred_locals` 无人 drain，认为可在 sched_ext 侧用 `(p->is_blocked && __state != TASK_WAKING)` 报告 `SCX_ENQ_BLOCKED` 并跳过 `SCX_RQ_IN_WAKEUP`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a> / <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-010-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261209-010</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。该逻辑复杂：waiter 可形成树、中间节点可被唤醒，级联唤醒需额外的列表管理而避免真递归。

此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）确认的唤醒缺陷：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 调用 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。

此前（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的开放问题：`migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 时提前退出，影响 proxy 迁移时 DL 带宽记账；作者预告下一版会在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 并加一枚放宽检查的补丁。

v34（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>）说明期间发现并修了大量实际 proxy 相关问题；完整系列仍处于第 5 阶段，后续还有 core-sched、chain level balancing、proxy rwsems/futexes 等阶段，且 PELT 处理、nr_iowait 归属、性能回归复评、chain migration 验证等尚未打磨完。<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a> 聚焦 patch 08 的 `set_task_cpu()`/trace 语义、`WARN_ON_ONCE` 处置，以及 patch 14 wakelist 竞态与 owner UAF 的生命周期论证。

<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-010-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261209-010</a> 进一步引发三项进展：Kayra Cizmeci 对 patch 01/14 PSI 给 `Reviewed-by`；Peter Zijlstra 质疑 patch 05/07 是否在「打症状」而非根治，要求 futex 先完成死锁分析以避免循环，并指出 `scx_prepare_setschedule()` 本身损坏将移除；Mathieu 则坚持 SCHED_EXT 切换与 `affine_move_task()` 两条「blocked task 在 wake-up 前离开 owner rq」路径存在，并推演（后自我更正的）UAF 情形。Peter 给出 `task_in_donor_chain(rq, p)` helper 与在 `affine_move_task()`/`proxy_needs_return()` 中替换的建议，这构成今天 patch 05 讨论的直接前序。

今天的讨论进一步暴露三处问题：① patch 05 的 `proxy_needs_return()` 仍会让 SCHED_OTHER donor 跑出 `cpus_ptr` mask（Mathieu 实测 26/30 轮在 CPU0 运行，尽管已被改亲和到 CPU1），且 class change（如 `sched_setscheduler` 到 SCHED_EXT）把链中任务移出 rq 却不 reschedule，导致 stale donor 仍被交给 unlock；② patch 08 把 proxy move 记为 migration 的语义被 Peter 否定，需要改为直接调用 `sched_class->migrate_task_rq()`；③ patch 10 的 cycle 检测/打断被 Peter 直接拒绝，主张应由 futex 保证不引入循环。patch 14 在 sched_ext 侧还存在 `ENQUEUE_WAKEUP` 与 `task_woken_scx()` 不配对导致的 deferred dispatch 悬挂问题（Andrea）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>）

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner：owner 唤醒时重新激活 waiter 树；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。

v34 为 14 补丁系列（`1/14`…`14/14`）：

- **核心睡眠 owner 处理（patch 14）**：`sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`。waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活；增加 `blocked_lock`、处理 waiter 树、避免递归的列表与链循环检测。
- **正确性修复（patch 1–13）**：`sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`；`sched/core: Use the scheduling context for remote ticks`；`sched/proxy: Reschedule when a blocked task is woken under a proxy`；`sched/proxy: Wake blocked RT and deadline tasks through the full path`；`sched/proxy: Clear blocked_donor when the donor stops donating`；`sched/mutex: Use READ_ONCE/WRITE_ONCE for concurrent blocked_donor accesses`；`sched/proxy: Avoid transient blocked_donor cycles`；`sched/proxy: Invoke migrate_task_rq() on proxy-migration`；`sched/core: Activate blocked donor when no owner is found`；`sched/proxy: Break cyclic proxy chains by deactivating blocked tasks`；`sched/proxy: Detect cycles in proxy walks earlier`；`sched/deadline: Try to handle dl bandwidth properly with proxy blocked-waiter activations`；以及 patch 14。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a> 讨论的改法：John 同意尝试 patch 08 改用 `set_task_cpu()`（对 trace 有顾虑）；报告完整 `set_task_cpu()` 在 sleeping owner 激活路径命中 `WARN_ON_ONCE`；K Prateek 建议 warning 条件加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan 论证 owner 生命周期受 `guard(preempt)()` 与 `call_rcu()` 保护。

**<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-010-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261209-010</a> 的技术方案讨论（今天讨论的前序）**：

- patch 01/14 PSI：Kayra 确认两个独立问题（flag 需在某处处理；无 `TSK_ONCPU` 但未迁移时清空所有 flag 是错误的），给 `Reviewed-by`，仅提「Above comment is stale」nit。
- patch 05/07：Mathieu 给出 SCHED_EXT 切换与 `affine_move_task()` 路径与三任务链推演；Peter 提出 `task_in_donor_chain()` helper（遍历 `rq->curr->blocked_donor` 链、`lockdep_assert_rq_held`、`CONFIG_SCHED_PROXY_EXEC` 守卫）并建议 `affine_move_task()` 将 `(task_current_donor(rq, p) && !task_current(rq, p))` 换成 `task_in_donor_chain(rq, p)`、`proxy_needs_return()` 将 `if (rq->donor != rq->curr)` 换成 `if (task_in_donor_chain(rq, p))`；对 patch 07 坚持 futex block 必须先从构造上禁止环。
- 另：Peter 指出 `scx_prepare_setschedule()` 已损坏并将移除（引用 Andrea `20261126111649.208476-2-arighi@nvidia.com` 补丁），相应逻辑应在该处修改而非「somewhere random」。

**今天（sched-20261210）邮件中的具体改法**：

- **patch 05 / `proxy_needs_return()`（Mathieu + Peter）**：Mathieu 指出 `proxy_needs_return()` 在 `task_cpu(p) == p->wake_cpu` 时把 SCHED_OTHER 任务留在原地而不检查 mask，给出补丁方向：

  ```c
  -	if (task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p))
  +	if (task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p) &&
  +	    cpumask_test_cpu(task_cpu(p), p->cpus_ptr))
  		return false;
  ```

  以及 class change（任务在 donor chain 中却被 `sched_setscheduler`/cgroup 移到 SCHED_EXT）路径：在 `sched_proxy_block_task()` 对 `task_in_donor_chain(rq, p)` 调 `resched_curr(rq)`；Peter 将该 hunk 落到 Andrea 的 `sched_change_block_task()`（在 `__block_task(rq, p); ctx->queued = false;` 之后判断 `task_in_donor_chain(rq, p)` 并 `resched_curr(rq)`）。Mathieu 还提到一个备选：在 `dequeue_task()` 中对「从运行 proxy 的 rq 上 dequeue 阻塞任务」统一 reschedule，可覆盖所有移出路径。
- **patch 08（Peter 改法）**：Peter 认为 proxy 移动不是真正的 migration（「the task isn't actually running there, just donating some of its time」），改为在 `proxy_set_task_cpu()` 中直接调用类的 `migrate_task_rq`：

  ```c
  	wake_cpu = p->wake_cpu;
  +	if (p->sched_class->migrate_task_rq)
  +		p->sched_class->migrate_task_rq(p, new_cpu);
  	__set_task_cpu(p, cpu);
  	p->wake_cpu = wake_cpu;
  ```

  对探测路径问题，Peter 补充可 probe `proxy_set_task_cpu()` 或加 `trace_printk()`。
- **patch 10（Peter 否定）**：Peter 明确「Yeah, lets not do this. Futex gets to ensure it never introduces a cycle; then we don't have to deal with them.」即不由调度器做 cycle break/deactivation，要求 futex 侧保证不引入循环。
- **patch 09（Peter 意见）**：认为 patch 激活 blocked donor（`blocked_on == NULL || __mutex_owner() == NULL` 时 wake 而非 block，避免等待不尊重优先级的 FIFO wakeup）逻辑本身「The patch seems fine」，但 changelog 难以理解，要求补足上下文。
- **patch 14 / sched_ext 交互（Andrea）**：`ENQUEUE_WAKEUP` 抑制 `SCX_ENQ_BLOCKED` 并使 sched_ext 期待 `task_woken_scx()`，而 `do_activate_blocked_waiter()` 路径从不调用它，`ops.enqueue()` dispatch 到远端 `SCX_DSQ_LOCAL_ON` 时 `direct_dispatch()` 加入 `ddsp_deferred_locals` 却无 work 去 drain。Andrea 认为可在 sched_ext 侧用 `(p->is_blocked && __state != TASK_WAKING)` 报告 `SCX_ENQ_BLOCKED` 并跳过 `SCX_RQ_IN_WAKEUP`；备选是调用 `->task_woken()`，但 RT/DL 的 `task_woken_rt()/dl()` 可能把 donor 从 owner rq 推走，counterproductive。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）*。

- v33（2026-10-23，`<20261023220431.1106611-1-jstultz@google.com>`，7 补丁）：经历 Peter/Andrea/Kayra/K Prateek/Tejun 多轮 review；1/7 PSI 获 Tejun `Tested-by`；11-26 作者预告下一版。
- v34（2026-12-02）：14 补丁发出；K Prateek review patch 03/04/05/07/08（patch 04 `Reviewed-by`）；Zhan 报 patch 14 竞态；K Prateek 补 owner UAF 分析。
- 2026-12-03：John 讨论 patch 08 改用 `set_task_cpu()` 的 trace 顾虑与 `WARN_ON_ONCE`，K Prateek 给条件/锁区建议，Zhan 论证 owner 生命周期安全；无 v35。
- 2026-12-09：Kayra 给 patch 01/14 `Reviewed-by`；Peter 质疑 patch 05/07 并从根因给出 `task_in_donor_chain()` 方向；Mathieu 给出 SCHED_EXT/affinity 路径与（更正后的）UAF 推演；无 v35（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-010-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261209-010</a>）。
- **2026-12-10（今天）**：Peter Zijlstra 首次实质评审 v34 多个补丁（05/08/09/10），否定 patch 10 方案、简化 patch 08、认可 patch 09 并指出 changelog 问题、采纳/整理 patch 05 的 mask 与 class-change 修法；Mathieu 给出 mutex/FIFO 实测与两个 hunk 的验证；Andrea 指出 patch 14 与 sched_ext 的 `ENQUEUE_WAKEUP`/`task_woken_scx()` 不配对问题。本日无 v35 发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：12-09 已质疑 patch 05/07 方向、要求 futex 死锁分析并给出 `task_in_donor_chain()`；今天继续：
  - patch 10（Break cyclic proxy chains by deactivating blocked tasks）：明确否决，「lets not do this. Futex gets to ensure it never introduces a cycle; then we don't have to deal with them.」
  - patch 08（Invoke migrate_task_rq on proxy-migration）：认为「I'm not sure we want to record these proxy moves as migrations. They really are not」，给出在 `proxy_set_task_cpu()` 内直接调用 `migrate_task_rq(p, new_cpu)` 的简化改法。
  - patch 09（Activate blocked donor when no owner is found）：认为 changelog「unintelligible. Not enough context and all that」，但「The patch seems fine」。
  - patch 05（Clear blocked_donor when the donor stops donating）：确认 Mathieu 的 `cpumask_test_cpu` hunk 正确（「Ah indeed, thanks!」），并整理 class-change 的 `resched_curr(rq)` 到 `sched_change_block_task()`；表示「Let me go grab Andrea's patches and see what all that ends up looking like」并询问 Andrea 是否要 respin。
  - 对 patch 08 的测试探测问题：建议 probe `proxy_set_task_cpu()` 或 `trace_printk()`。
- **Kayra Cizmeci（reviewer，非维护者）**：12-09 对 patch 01/14 PSI 给 `Reviewed-by`，仅指 stale comment nit。
- **Mathieu Desnoyers（reviewer/测试者，非维护者）**：12-09 给出 SCHED_EXT 切换/affinity 路径与 UAF 推演（后更正）；今天在 PREEMPT_LAZY 上实测无 patch 5 时 `__mutex_unlock_slowpath()` 的 debug check 在 27/30 轮触发（O FIFO5 持 mutex B 忙等、D FIFO10 持 A 阻塞 B、X FIFO50 阻塞 A、T FIFO90 占 CPU1）；应用 Peter 的 wake-up hunk 后 D 留在 CPU0，check 不再触发（0/30）。发现 SCHED_OTHER 场景 patch 仍让 D 在 CPU0 跑出 mask（26/30 轮），加 `cpumask_test_cpu` hunk 后 FIFO 与 OTHER 均 30/30 在 CPU1 运行；发现 class change 到 sched_ext 时仍触发（27/30 轮），加 `task_in_donor_chain` resched hunk 后 0/30。
- **Andrea Righi（sched_ext 维护者）**：指出 patch 14 激活路径使用 `ENQUEUE_WAKEUP` 但未调用 `task_woken_scx()`，会使 sched_ext 的 deferred local dispatch 无人 drain；建议 sched_ext 侧用 `(p->is_blocked && __state != TASK_WAKING)` 识别 `SCX_ENQ_BLOCKED` 并跳过 `SCX_RQ_IN_WAKEUP`，或调 `->task_woken()`（对 RT/DL 可能把 donor 推走）。
- 无新的 NAK 之外的共识分歧：与 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a> 相比，方向已明显收敛（Peter 给出具体可采纳 diff），但 patch 10 需要作者撤回/重做，patch 14 的 sched_ext 交互需作者回应，patch 09 changelog 需重写。

## 合入评估

*likelihood=medium*。v34 已把多位评审者的 fixup 聚合且获 Peter 的具体代码意见（这是 v34 首次得到 sched 核心维护者的实质性 review），方向在 patch 05/08/09 上明显收敛；但 Peter 直接否决 patch 10、patch 14 的 sched_ext 交互与 wakelist 竞态仍未在邮件中形成最终补丁、仍为 RFC 且无 v35。

*blocking_issues*：
- patch 10 被 Peter 明确否定（「lets not do this」），作者需撤回或按 futex 保证无环的方向重做；
- patch 08 需按 Peter 的 `proxy_set_task_cpu()` 直接调用 `migrate_task_rq()` 改法更新，且需解决此前 full `set_task_cpu()` 的 `WARN_ON_ONCE` 路线已被替代；
- patch 05 新增的 mask 检查与 class-change `resched_curr()` 尚未形成 v35；
- patch 09 changelog 需重写以讲清 blocked donor 激活动机；
- patch 14 的 sched_ext `ENQUEUE_WAKEUP`/`task_woken_scx()` 不配对、wakelist 竞态与 owner 生命周期仍需作者最终确认并落补丁；
- 系列仍为 RFC，cover 自列 PELT、nr_iowait、性能回归复评、chain migration 等多项未决。

*blocking_issues*：以上 1–6。*next_action*：John 按 Peter 意见重做 patch 10、更新 patch 08/05/09（并回应 Andrea 的 sched_ext 问题）后发出 v35；Andrea respin 其补丁以便 Peter 合并查看。

## 效果评估

正确性/功能开发，无统一 benchmark。cover 提到完整系列此前发现性能回归（K Prateek 在全系列上发现），仍列为待复评项，未给数字。

本日新增实测（Mathieu Desnoyers，PREEMPT_LAZY，单 CPU 测试）：
- 无 patch 5：debug check（`__mutex_unlock_slowpath()` 统计 hand-off 给未在本 CPU 排队任务）在 30 轮中 27 轮触发；加 Peter 的 wake-up hunk 后 0/30。
- SCHED_OTHER：加 patch 5 后 D 仍在 CPU0 跑出 mask（26/30 轮）；加 `cpumask_test_cpu` hunk 后 FIFO 与 SCHED_OTHER 均在 30/30 轮跑到 CPU1。
- class change（scx_simple 加载、`sched_setscheduler(D, SCHED_EXT)` 替代亲和性）：加 mask hunk 后 check 仍 27/30 触发；再加 `task_in_donor_chain` resched hunk 后 0/30。
- Zhan 的 QEMU wakelist 计数（4 CPU 221/229/216、2 CPU 141/140/154；test-only 跳过降到 3/0/0 与 0/0/0）与此前 Ramin 的 51ms→5.6ms 数据仍是历史参考，本日未复测。

## 我可以参与的点

- **testing**：在当前 v34 + Mathieu/Peter hunk 基础上跑 FIFO/SCHED_OTHER/sched_ext class-change 三组 mutex 压测，量化是否仍存在 stale donor；在 PREEMPT_LAZY 与普通内核、2/4 CPU 下复跑 Zhan 的 wakelist 计数测试验证 patch 14 最终修法。
- **review**：审阅 patch 10 撤回后 futex 侧如何保证不引入 proxy 循环的方案，以及 patch 08 改用 `proxy_set_task_cpu()` 直接调 `migrate_task_rq()` 后对 sched_migrating trace、DL 带宽记账与 sched_ext/PELT 的影响。
- **review**：核对 Andrea 提出的 sched_ext `(p->is_blocked && __state != TASK_WAKING)` 判定在 `do_activate_blocked_waiter()`、`proxy_enqueue_on_owner()` 与真正 wakeup 路径上的状态取值是否完备，特别是 `SCX_RQ_IN_WAKEUP` 与 deferred dispatch drain 的配对。
- **discussion**：在列表上帮助梳理 patch 14 的 `ENQUEUE_WAKEUP`/`task_woken_scx()` 交互应落在 sched_ext 侧还是调度核心侧，并补充实测数据。

## 参考链接

- v34 cover（历史）: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- Kayra Cizmeci patch 01/14 Reviewed-by（12-09）: https://lore.kernel.org/all/axgk9Kpmc__wX_fp@scheduler.schedules/
- Peter 12-09 质疑 patch 05/14: https://lore.kernel.org/all/20261209131253.GA2668804@noisy.programming.kicks-ass.net/
- Mathieu 12-09 回复（SCHED_EXT/affinity 路径）: https://lore.kernel.org/all/c738f803-ba97-413c-8e2c-3a80bb8c6ca8@efficios.com/
- Peter 12-09 提出 task_in_donor_chain diff: https://lore.kernel.org/all/20261209153922.GG83911@noisy.programming.kicks-ass.net/
- v34 patch 05（今天线程）: https://lore.kernel.org/all/20261202035248.1210026-6-jstultz@google.com/
- v34 patch 08（今天线程）: https://lore.kernel.org/all/20261202035248.1210026-9-jstultz@google.com/
- v34 patch 09（今天线程）: https://lore.kernel.org/all/20261202035248.1210026-10-jstultz@google.com/
- v34 patch 10（今天线程）: https://lore.kernel.org/all/20261202035248.1210026-11-jstultz@google.com/
- v34 patch 14（今天线程）: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- Mathieu Desnoyers 今天回复 patch 05（含实测）: https://lore.kernel.org/all/64b7c757-8e76-412a-abda-9caacbdcb994@efficios.com/
- Andrea Righi 今天回复 patch 14（sched_ext 交互）: https://lore.kernel.org/all/axmmOsVZ4fse0wGd@gpd4/
- Peter Zijlstra 回复 patch 10: https://lore.kernel.org/all/20261210090450.GH2668564@noisy.programming.kicks-ass.net/
- Peter Zijlstra 回复 patch 05: https://lore.kernel.org/all/20261210093939.GC2668804@noisy.programming.kicks-ass.net/
- Peter Zijlstra 回复 patch 08（改法）: https://lore.kernel.org/all/20261210095528.GD2668804@noisy.programming.kicks-ass.net/
- Peter Zijlstra 回复 patch 08（探测建议）: https://lore.kernel.org/all/20261210100637.GI2668564@noisy.programming.kicks-ass.net/
- Peter Zijlstra 回复 patch 09: https://lore.kernel.org/all/20261210115416.GJ2668564@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
