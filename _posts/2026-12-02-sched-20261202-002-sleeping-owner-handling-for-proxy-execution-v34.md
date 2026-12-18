---
id: sched-20261202-002
date: '2026-12-02'
subject: Sleeping Owner Handling for Proxy Execution (v34)
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261202035248.1210026-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
authors:
- John Stultz
maintainers_involved: []
current_version: v34
patch_series:
- version: v33
  msgid: <20261023220431.1106611-8-jstultz@google.com>
  date: '2026-10-23'
  summary: 7 补丁：find_proxy_task() 处理 sleeping owner，作者 11-26 预告 migrate_task_rq()
    调用与 migrate_task_rq_dl() 放宽
  review_outcome: K Prateek/Nayak/Tejun 多轮 review；1/7 获 Tejun Tested-by
- version: v34
  msgid: <20261202035248.1210026-1-jstultz@google.com>
  date: '2026-12-02'
  summary: 14 补丁：Sleeping Owner Handling + PSI/RT-DL/blocked_donor/migrate_task_rq/core-sched/DEQUEUE_SPECIAL/RCU
    修复与 cycle 检测；今日 review 暴露 patch 14 wakelist 竞态与 owner UAF
  review_outcome: K Prateek 给 patch 04 Reviewed-by、patch 03/05/07/08 review；Zhan Xusheng
    报 patch 14 竞态；John 采纳多数意见
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 14 wakelist 竞态与 activate_blocked_waiters() owner UAF 未修
  - Peter/Ingo 对 v34 的 review 未获取到
  - PELT、nr_iowait、性能回归复评、chain migration 等多项未决
  - patch 03 重排与 patch 08 set_task_cpu 改动未形成新版本
  next_action: John 修复 patch 14 竞态/UAF 并整理 v35；Peter 给出早期 fixup 是否可先收取的意见；继续等待其余补丁评审
contribution_opportunities:
- kind: review
  description: 审阅 patch 14 wakelist 竞态修法与 owner UAF 的 guard(irqsave) RCU 保护
- kind: testing
  description: 复跑 Zhan Xusheng 的 mutex/FIFO 压测与 Ramin 的 proxy-exec 延迟复现器
- kind: review
  description: 跟进 patch 05/07 blocked_donor 清理范围与 patch 03 重排
- kind: discussion
  description: 协助回答 nr_iowait 归属与 chain migration 不变量验证问题
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 29
related_articles:
- sched-20261125-005
- sched-20261126-011
tags:
- proxy_execution
- psi
- core_sched
- deadline
- rt
title: Sleeping Owner Handling for Proxy Execution (v34)
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（以 donor 调度上下文运行）unlock 唤醒 donor 时，`ttwu_runnable()` 的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较而不重调度，owner 继续占用 FIFO 99 等高优先级上下文；Ramin Moussavi 给出单 CPU 硬件复现（FIFO 任务延迟 51ms 级）与三处 6.18.y 原型，实测降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁（不再因 `p->is_blocked && !task_on_rq_migrating(p)` 提前 bail out），部分回应 Andrea 与 Juri/K Prateek 的关切。
- sched-20261202（今天）：**John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」**。主功能仍是 sleeping owner 处理，同时聚合了 K Prateek/Shubhang Kaushik/Mathieu Desnoyers/Yu-Ting Tseng 等人的一批正确性修复（PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、TASK_DEAD 不重新激活、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等）并加入初版 chain cycle 检测。当日 K Prateek Nayak 对 patch 03/04/05/07/08 给出 review（patch 04 给 `Reviewed-by`），John 多条回复采纳；Zhan Xusheng 报 patch 14 的 wakelist 竞态（带 QEMU 实测计数），K Prateek 指出同一路径还有 owner 的 UAF 窗口并建议 `guard(irqsave)()`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 与 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。该逻辑复杂：waiter 可形成树、中间节点可被唤醒，级联唤醒需额外的列表管理而避免真递归。

此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 调用 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。

此前（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的开放问题：`migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 时提前退出，影响 proxy 迁移时 DL 带宽记账；作者预告下一版会在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 并加一枚放宽检查的补丁。

v34 还说明：期间发现并修了大量实际 proxy 相关问题；当前完整系列仍处于第 5 阶段，后续还有 K Prateek 的 core-sched 修复、chain level balancing、Suleiman 的 proxy rwsems/futexes 等阶段；完整系列还有许多待打磨项（PELT 处理、nr_iowait 归属、性能回归复评、chain migration 验证等）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 与 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner：owner 唤醒时重新激活 waiter 树；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。

v34 为 14 补丁系列（`1/14`…`14/14`）：

- **核心睡眠 owner 处理（patch 14）**：`sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`。waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活；增加 `blocked_lock`、处理 waiter 树、避免递归的列表与链循环检测。
- **正确性修复（patch 1–13）**：`sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`（按 K Prateek 建议改进）；`sched/core: Use the scheduling context for remote ticks`；`sched/proxy: Reschedule when a blocked task is woken under a proxy`（Mathieu 的唤醒修复，今日 review）；`sched/proxy: Wake blocked RT and deadline tasks through the full path`（Mathieu 的 DL/RT 修复）；`sched/proxy: Clear blocked_donor when the donor stops donating`（Mathieu 的 blocked_donor 指针修复）；`sched/mutex: Use READ_ONCE/WRITE_ONCE for concurrent blocked_donor accesses`；`sched/proxy: Avoid transient blocked_donor cycles`；`sched/proxy: Invoke migrate_task_rq() on proxy-migration`（Yu-Ting Tseng 发现）；`sched/core: Activate blocked donor when no owner is found`；`sched/proxy: Break cyclic proxy chains by deactivating blocked tasks`；`sched/proxy: Detect cycles in proxy walks earlier`；`sched/deadline: Try to handle dl bandwidth properly with proxy blocked-waiter activations`；以及 `sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`。
- **其他 v34 改动（cover 列表）**：find_proxy_task() 的 task_current() shortcut 不再跳过 core scheduling wakeup 路径的必要逻辑（Andrea 提出）；lock-cycle deactivation 避免 deactivate current；sleeping owner 处理不再重新激活 TASK_DEAD 任务（Jichao Zou 建议）；`do_activate_blocked_waiter()` 提前取 `blocked_lock` 修 K Prateek 指出的竞态；`proxy_enqueue_on_owner()` 向 `block_task()` 传 `DEQUEUE_SPECIAL` 修 `sched_delayed` 问题（Andrea/Kayla 提出）；仅在任务确实被唤醒时调用 `activate_blocked_tasks()`（Andrea/Kaya 建议）；`migrate_task_rq_dl()` 新修复（Andrea 提出，K Prateek/Juri 建议）；修 Yu-Che Cheng 发现的 RCU/proxy-exec 死锁；以及大量 K Prateek/Andrea/Kaya 的 polish。
- **今日讨论的改法**：K Prateek 建议把 patch 03 中 `proxy_needs_return()` 的检查重排（先 `task_current()` 早退、`task_current_donor()` 时 `proxy_reset_donor()`、再 `task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p)` 早退，然后 `clear_task_blocked_on(p, NULL); block_task(rq, p, TASK_WAKING, 0)`），John 接受并把重排与 Mathieu 的 `resched_curr()` 改动分成独立 patch。patch 08 上 K Prateek 建议把 `set_task_cpu()` 移出 CONFIG_SMP 块以统一 sched_migrating trace。patch 14 上 Zhan Xusheng 给出 `ttwu_queue_wakelist()` 与 `find_proxy_task()` 竞态：owner 在 wakelist 尚未被 `sched_ttwu_pending()` 激活前，donor 可能被挂到 owner 的 `blocked_head`，而 `activate_task()` 只把 owner 从其睡眠 owner 摘下，donor 留在 `blocked_head` 直到 owner 再次睡眠并被唤醒；他给 test-only 的 `TASK_WAKING` 判断后计数从 ~220/140 降到 0。K Prateek 进一步指出同一路径存在 owner 在 `activate_blocked_waiters()` 前已死亡并被 `put_task_struct_rcu_user()` 释放的 UAF：`try_to_wake_up()` 走 `ttwu_queue_wakelist()` 后停顿，owner 被另一 CPU 运行、unlock、唤醒 donor、退出，RCU grace period 完成后再用 owner；建议在取 `p->pi_lock` 前加 `guard(irqsave)()` 以持有 RCU 保护，并认为该分支不含 `p->is_blocked`、可能不需要 sleeping owner handling。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）*。

- v33（2026-10-23，`<20261023220431.1106611-1-jstultz@google.com>`，7 补丁）：经历 Peter/Andrea/Kayra/K Prateek/Tejun 多轮 review；1/7 PSI 获 Tejun `Tested-by`；11-26 作者预告下一版。
- v34（今天）：14 补丁发出；patch 1–14 全部在当日缓存中（另有 review 线程）。K Prateek 当日评价：patch 04 直接给 `Reviewed-by`；patch 03 讨论后接受 John 的解释并 Ack；patch 05/07 给建议；patch 08 建议改用 `set_task_cpu()`；patch 14 指出 UAF。John 回复采纳 patch 03 重排并拆补丁、说明 patch 07 的清 `blocked_donor` 是为了防 proxy-futex 用户态可制造循环及清理 stale 指针。Zhan Xusheng 报 patch 14 wakelist 竞态并给测数；尚无 v35 发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra、Ingo Molnar**：cover 直接 @ Peter（希望即使整集未排队也先收部分早期 fixup，并询问 fix vs feature 的提交方式），并 Cc Ingo/Thomas/Juri/Vincent/Valentin 等；本日缓存未见 Peter/Ingo 对 v34 的回复。
- **K Prateek Nayak（AMD，资深 reviewer，非 maintainer）**：
  - patch 04（`Wake blocked RT and deadline tasks through the full path`）给 `Reviewed-by`。
  - patch 03：质疑 `proxy_needs_return()` 是否还需碰 `p->blocked_on`，后确认 `enqueue_task_rt()/dl()` 会看它而需清；给出重排建议，最终在 John 解释 `A->B->C` 链（B 唤醒也要 `proxy_clear_curr_donor()`）后表示理解（「I completely missed that」）。
  - patch 05/07：讨论是否只在 `proxy_reset_donor()` 清 `blocked_donor` 即可，John 与 K Prateek 均确认需覆盖整条链上任意唤醒；提及历史 `rq->proxy_pick_seq` 方案可作后续优化（目前认为多余 resched 不可见）。
  - patch 08：建议用 `set_task_cpu()` 取代手写、移出 CONFIG_SMP 块以统一 trace。
  - patch 14：指出 `ttwu_queue_wakelist()` 路径的 owner UAF 窗口，建议 `smp_mb()`/`smp_load_acquire()` 排序及 `guard(irqsave)()` 提供 RCU 保护，并提供详细交错时序。
- **Zhan Xusheng（社区测试者）**：在 QEMU 4 CPU/2 CPU 上量化 patch 14 wakelist 竞态（v34 计数 221/229/216 与 141/140/154，加 test-only `TASK_WAKING` 检查后 3/0/0 与 0/0/0），无 lockdep/KASAN 报告；建议也可在 owner 真正被激活处（rq lock 下）激活 `blocked_head`。
- **John Stultz（作者）**：接受 patch 03 重排（含 `clear_task_blocked_on`/`block_task`）并拆成独立补丁；解释 chain 场景下不能把 `proxy_clear_curr_donor()` 藏在 `task_current_donor()` 条件下；说明 `blocked_donor` 清理对 proxy-futex 的意义；感谢 K Prateek 对 patch 14 竞态的分析（尚未在缓存中回复该 UAF 建议）。
- 无 NAK。未决焦点：patch 14 wakelist 竞态与 owner UAF 的修法、patch 05/07 `blocked_donor` 清理范围、整个系列仍是 RFC 阶段（Peter 尚未评审）。

## 合入评估

*likelihood=medium*。v34 已把此前多位评审者的 fixup 聚合进来并获 K Prateek 的 `Reviewed-by`（patch 04）与多数讨论收敛；但 patch 14（核心 sleeping owner 处理）当日新暴露 wakelist 竞态与 owner UAF 窗口，需作者给出修法；整体仍是 RFC 阶段、Peter 尚未回复，且 cover 自列多项未决（PELT、nr_iowait、性能回归、chain-migration 验证）。*blocking_issues*：① patch 14 wakelist 竞态与 `activate_blocked_waiters()` 的 owner UAF 未修；② Peter/Ingo 对 v34 的 review 未获取到；③ 系列仍有多项已知未解（PELT、nr_iowait、性能回归、chain migration 语义）；④ patch 03 重排与 patch 08 `set_task_cpu()` 改动尚未形成新版本。*next_action*：John 修复 patch 14 竞态/UAF 并整理 v35；Peter 对早期 fixup 是否可先收取给出意见；继续等待 K Prateek 等完成其余补丁评审。

## 效果评估

正确性/功能开发，无统一 benchmark。cover 提到完整系列曾发现性能回归（K Prateek Nayak 此前在全系列上发现），v34 仍将其列为待复评项，未给数字。本日定量数据来自 Zhan Xusheng 的 QEMU 测试（20s、1 个 kthread 持锁睡 1 jiffy 循环、6 个 SCHED_FIFO kthread 竞争同一 mutex，3 次运行）：v34 上 owner 自己唤醒的仍在 `blocked_head` 上的 donor 计数为 4 CPU 221/229/216、2 CPU 141/140/154；加 test-only `TASK_WAKING` 提前跳过后为 4 CPU 3/0/0、2 CPU 0/0/0；无 lockdep/KASAN 报告。此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）Ramin 的单 CPU 硬件实测 FIFO 延迟 51ms→5.6ms 仍可作为该修复方向的参考，但非 v34 实测。

## 我可以参与的点

- **review**：审阅 patch 14 对 `ttwu_queue_wakelist()` 竞态的修复（在 owner 激活处激活 `blocked_head` vs 在 `find_proxy_task()` 判 `TASK_WAKING`/提前 resched_idle）及其内存序；核对 K Prateek 提出的 `guard(irqsave)()` RCU 保护能否覆盖整个 `activate_blocked_waiters()`。
- **testing**：复跑 Zhan Xusheng 的 mutex/FIFO kthread 压测（2/4 CPU）与 Ramin 的两套 proxy-exec 延迟复现器，验证 v35 修复后计数为 0 且无 lockdep；测试 proxy-exec + DL/RT + sched_ext + futex 场景。
- **review**：跟进 patch 05/07 的 `blocked_donor` 清理与 patch 03 重排，确认对 `enqueue_task_rt()/dl()` 的 `blocked_on` 依赖与 `rq->proxy_pick_seq` 后续优化空间。
- **discussion**：在列表上协助回答 cover 中悬而未决的 nr_iowait 归属、chain migration 不变量验证问题并给出测试数据。

## 参考链接

- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 03: https://lore.kernel.org/all/20261202035248.1210026-4-jstultz@google.com/
- v34 patch 04: https://lore.kernel.org/all/20261202035248.1210026-5-jstultz@google.com/
- v34 patch 14: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- K Prateek review patch 03: https://lore.kernel.org/all/03af50f0-fa65-4abb-8053-79b65318ebd8@amd.com/
- K Prateek Reviewed-by patch 04: https://lore.kernel.org/all/045839d9-e3b6-4798-86b1-a300e95162f3@amd.com/
- K Prateek review patch 05: https://lore.kernel.org/all/2422a051-ea4c-47ef-b5de-9523a351faf7@amd.com/
- K Prateek review patch 07: https://lore.kernel.org/all/5034ed73-911d-4212-b78f-39b1b845a1aa@amd.com/
- K Prateek review patch 08: https://lore.kernel.org/all/40553a43-a60a-45c0-bc36-68f6df72d33a@amd.com/
- Zhan Xusheng patch 14 竞态报告: https://lore.kernel.org/all/20261202083057.2073247-1-zhanxusheng1024@gmail.com/
- K Prateek patch 14 UAF 分析: https://lore.kernel.org/all/4b2f3354-9688-4b36-ad43-dce817cbe985@amd.com/
- v33 7/7 补丁: https://lore.kernel.org/all/20261023220431.1106611-8-jstultz@google.com/
- 唤醒缺陷 RFC 1/8: https://lore.kernel.org/all/20261116192638.233125-2-mathieu.desnoyers@efficios.com/
