---
id: sched-20261211-005
date: '2026-12-11'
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
    修复与 cycle 检测；12-11 John 撤回 patch 07/10 并称 patch 09 将重写
  review_outcome: K Prateek 给 patch 04 Reviewed-by、review 03/05/07/08；Peter 对 07/09/10
    提意见，John 撤回 07/10、patch 09 因内部 review 问题将 respin
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - cyclic chain 处理方案未定（futex_lock 排除循环 vs find_proxy_task 链遍历 + EDEADLK）
  - patch 09 因 dropping shortcuts 的内部问题待重写重发
  - patch 08/14 既有顾虑尚无 v35 收敛
  - Peter/Ingo 对 v34 及分拆收取的意见未获取到
  next_action: John 重写 patch 09、整理去掉 07/10 后的 v35；futex patches 重发时继续讨论循环处理；等待 Peter
    对早期 fixup 是否先收取的意见
contribution_opportunities:
- kind: review
  description: 审阅 v35 中 find_proxy_task() 链遍历循环检测、EDEADLK 返回与 patch 09 重写后的 shortcuts
- kind: testing
  description: 复跑 Zhan 的 mutex/FIFO 压测与 Ramin 复现器，并构造跨 rq 循环 blocked_on 链验证入口遍历限制
- kind: discussion
  description: 提供 futex_lock 路径遍历 blocked 链在持 rq lock 下的耗时数据，协助循环处理方案取舍
- kind: testing
  description: 在 proxy-exec + DL/RT + sched_ext + futex 场景回归 patch 04 与 patch 14
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261125-005
- sched-20261126-011
- sched-20261202-002
- sched-20261203-002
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

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（作为 proxy 运行 donor 的调度上下文）unlock 时唤醒 donor，但 `ttwu_runnable()` 里的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较，不会触发重调度，导致 owner 继续占用 donor 的高优先级（如 FIFO 99）上下文直到自己睡眠。Ramin Moussavi 当日给出单 CPU 生产硬件上的实地复现与三处补丁原型（6.18.y），确认该机制并指出 UP 的 `proxy_needs_return()` shortcut、signal/锁被抢两种 6.18 额外路径，并请求补丁带 `Fixes:`/`Cc: stable` 以便 LT6.18.y 回合；两种复现器实测 FIFO 任务延迟从 51ms 级降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁（不再因 `p->is_blocked && !task_on_rq_migrating(p)` 提前 bail out），部分回应 Andrea 与 Juri/K Prateek 的关切。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：**John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」**。主功能仍是 sleeping owner 处理，同时聚合了 K Prateek/Shubhang Kaushik/Mathieu Desnoyers/Yu-Ting Tseng 等人的一批正确性修复（PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、TASK_DEAD 不重新激活、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等）并加入初版 chain cycle 检测。当日 K Prateek Nayak 对 patch 03/04/05/07/08 给出 review（patch 04 给 `Reviewed-by`），John 多条回复采纳；Zhan Xusheng 报 patch 14 的 wakelist 竞态（带 QEMU 实测计数），K Prateek 指出同一路径还有 owner 的 UAF 窗口并建议 `guard(irqsave)()`。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：**patch 08 与 patch 14 两个焦点各自推进但均未闭环**。John 回应 K Prateek 对 patch 08 改用 `set_task_cpu()` 的建议（承认 trace 语义顾虑但仍称「I'll take a stab at it」），报告 full `set_task_cpu()` 在 sleeping owner 激活路径命中 `WARN_ON_ONCE`；K Prateek 建议 warning 末尾加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan Xusheng 论证 `guard(preempt)()` + `call_rcu()` 已保证 owner 生命周期，无需关中断。无 v35。
- sched-20261211（今天）：**John Stultz 回应 Peter Zijlstra 对 patch 07/09/10 的评审，选择暂时撤回/重发三处改动**。① patch 07（`Avoid transient blocked_donor cycles`）：John 担心在 `futex_lock()` 入路径遍历整条链（还需 hand-over-hand 的 `wait_lock`/`blocked_on` 锁 dance 且持有 rq lock）代价高，且入口处不一定能安全遍历完整链（循环的一部分可能在不同 rq，直到 proxy migrate 后才会显现）；原计划保留 `find_proxy_task()` 链遍历中的循环检测、把 deactivation 改为设置 deadlocked 标志并唤醒 blocked waiter 以返回 `EDEADLK`；理解 Peter 希望从源头排除循环，但表示「for now I'll drop these changes」，待 futex patches 重发时再讨论。② patch 10（`Break cyclic proxy chains by deactivating blocked tasks`）：「Alright, I get ya, I'll drop this for now, but maybe will try to revisit ideas on this later.」。③ patch 09（`Activate blocked donor when no owner is found`）：为 changelog 残留 K Prateek 补丁语句道歉并承诺重写，同时透露内部 review 发现该补丁因「dropping the shortcuts altogether」存在问题，将重新 spin 并重发。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> 与 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。该逻辑复杂：waiter 可形成树、中间节点可被唤醒，级联唤醒需额外的列表管理而避免真递归。

此前确认的唤醒缺陷（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 调用 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。

此前（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的开放问题：`migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 时提前退出，影响 proxy 迁移时 DL 带宽记账；作者预告下一版会在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 并加一枚放宽检查的补丁。v34 还说明：当前完整系列仍处于第 5 阶段，后续还有 K Prateek 的 core-sched 修复、chain level balancing、Suleiman 的 proxy rwsems/futexes 等阶段；完整系列还有许多待打磨项（PELT 处理、nr_iowait 归属、性能回归复评、chain migration 验证等）。

今天讨论背景集中在 cyclic proxy chain 的处理方式：Peter Zijlstra 希望从 futex 锁路径就排除循环（避免在所有遍历 blocked task list 的地方处理潜在循环），John 则担心 futex_lock() 入口遍历整条链的成本与安全性（跨 rq 的循环在 proxy migrate 前看不出来），最终选择先撤回 patch 07/10 并在 futex patches 重发时再讨论；同时 patch 09 因内部 review 指出「去掉 shortcuts」带来的问题而准备重写。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 与 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner：owner 唤醒时重新激活 waiter 树；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。

v34 为 14 补丁系列（`1/14`…`14/14`）：

- **核心睡眠 owner 处理（patch 14）**：`sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`。waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活；增加 `blocked_lock`、处理 waiter 树、避免递归的列表与链循环检测。
- **正确性修复（patch 1–13）**：`sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`；`sched/core: Use the scheduling context for remote ticks`；`sched/proxy: Reschedule when a blocked task is woken under a proxy`；`sched/proxy: Wake blocked RT and deadline tasks through the full path`；`sched/proxy: Clear blocked_donor when the donor stops donating`；`sched/mutex: Use READ_ONCE/WRITE_ONCE for concurrent blocked_donor accesses`；`sched/proxy: Avoid transient blocked_donor cycles`（patch 07）；`sched/proxy: Invoke migrate_task_rq() on proxy-migration`（patch 08）；`sched/core: Activate blocked donor when no owner is found`（patch 09）；`sched/proxy: Break cyclic proxy chains by deactivating blocked tasks`（patch 10）；`sched/proxy: Detect cycles in proxy walks earlier`；`sched/deadline: Try to handle dl bandwidth properly with proxy blocked-waiter activations`；以及 patch 14。
- **12-02/12-03 已讨论改法**：K Prateek 建议把 patch 03 中 `proxy_needs_return()` 的检查重排，John 接受并把重排与 Mathieu 的 `resched_curr()` 改动拆成独立 patch；patch 08 上 K Prateek 建议把 `set_task_cpu()` 移出 `CONFIG_SMP` 块以统一 `sched_migrating` trace；Zhan 的 QEMU 竞态计数与 K Prateek 的 owner UAF 分析见 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>。
- **今天关于 patch 07/09/10 的处理（John 对 Peter Zijlstra 评审的回应）**：
  - **patch 07（Avoid transient blocked_donor cycles）**：John 解释不愿在 `futex_lock()` 入路径做整链遍历的理由——「it seems redundant to have to walk the chain on a futex_lock(), validate no cycle, and then set current is_blocked only to have __schedule() pick current again, walk the chain and then proxy. Particularly as we have to do the hand-over-hand wait_lock/blocked_on lock dance, all with the rq lock held.」并补充入口处不一定能安全遍历完整链（「it may be part of the cycle is on one rq and the other on a different rq, so its not until we proxy migrate the waiters to the same runqueue that we'll see the cycle」）。他的原计划是保留 `find_proxy_task()` 主链遍历中的循环检测，但把 deactivation 改为置 deadlocked 标志并唤醒 blocked waiter，以便返回 `EDEADLK`；理解 Peter 更希望从 `futex_lock` 逻辑直接排除循环（「I get you'd rather not have to deal with potential cycles everywhere we traverse these blocked task lists」），但当前先 drop 这些改动，等 futex patches 重发时再讨论（「I suspect there's a different approach to your suggestion that I must be missing」）。
  - **patch 10（Break cyclic proxy chains by deactivating blocked tasks）**：John 表示「Alright, I get ya, I'll drop this for now, but maybe will try to revisit ideas on this later.」。
  - **patch 09（Activate blocked donor when no owner is found）**：John 为 changelog 中沿用了 K Prateek 补丁的语句致歉并将重写；同时说明内部 review 发现该补丁因「dropping the shortcuts altogether」有若干问题，将 respin 重发。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）*。

- v33（2026-10-23，`<20261023220431.1106611-8-jstultz@google.com>`，7 补丁）：经历 Peter/Andrea/Kayra/K Prateek/Tejun 多轮 review；1/7 PSI 获 Tejun `Tested-by`；11-26 作者预告下一版。
- v34（2026-12-02）：14 补丁发出；K Prateek review patch 03/04/05/07/08（patch 04 给 `Reviewed-by`）；Zhan Xusheng 报 patch 14 wakelist 竞态；K Prateek 补充 patch 14 owner UAF 分析。
- 2026-12-03：John 回复 patch 08 trace 顾虑并尝试 `set_task_cpu()`，报告 full `set_task_cpu()` 触发 `WARN_ON_ONCE`；K Prateek 给 warning 条件建议；Zhan 回应 owner UAF 分析（`guard(preempt)()` + `call_rcu()`）。无 v35。
- **2026-12-11（今天）**：John Stultz 分别回复 Peter Zijlstra 对 patch 07（`<CANDhNCrG63RLthvj=CMQw52gosTTxxotf-67XA0UfquHxY5Lyw@mail.gmail.com>`）、patch 10（`<CANDhNCo++nZPK5m-8pqiv4ZbxFKg7eftCnNo+061bUTaJqhy4w@mail.gmail.com>`）、patch 09（`<CANDhNCo0amjFFX7aA9TeRWONqoNMY94YHzunt+F8t5Ai=u73hg@mail.gmail.com>`）的评审：前者撤回 cycle 相关改动待 futex 系列重发再议，中者 drop，后者因内部 review 问题将 respin（同时 changelog 重写）。本日无 v35、无新代码发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：本日缓存未含 Peter 的原文（John 的三封回复分别引用其 12-09/12-10 消息），从 John 的回应可知 Peter 对 patch 07/10 的循环处理提出方向性意见（倾向在 `futex_lock` 逻辑就排除循环、不希望所有遍历都处理潜在循环），并对 patch 09 的 changelog/实现提出意见。John 接受了 patch 10 的撤回，对 patch 07 暂时 drop 待重发时再讨论。
- **John Stultz（作者）**：采纳 Peter 意见暂时撤回 patch 07/10 的改动，保留未来 revisit 的可能；patch 09 因内部 review 指出「去掉 shortcuts」的问题将重写并发新版本；对 patch 07 的成本顾虑与跨 rq 循环可见性做了详细说明。
- **K Prateek Nayak（AMD，资深 reviewer）**：本日缓存未见新回复；此前 patch 04 `Reviewed-by` 仍有效，patch 08/14 的建议（`set_task_cpu()`、warning 条件、owner UAF）未被本日讨论推翻。
- **Zhan Xusheng（社区测试者）**：本日缓存未见新回复；12-03 的 owner 生命周期论证仍为当前结论。
- 无 NAK。未决焦点：① cyclic chain 检测/处理方案（futex_lock 排除循环 vs find_proxy_task 链遍历 + deadlocked 标志返回 EDEADLK）待 futex patches 重发时定；② patch 09 因 dropping shortcuts 的内部问题需重写；③ patch 08/14 的旧有未决点（是否需要 v35 一并带上）仍未形成新版本；④ Peter/Ingo 对 v34 整体收取/列入的意见未获取到。

## 合入评估

*likelihood=medium*。v34 已聚合多位评审者的修复并获 K Prateek 的 `Reviewed-by`（patch 04），作者对 Peter 的 review 响应积极；但本日实际结果是两枚 cycle 相关补丁（07/10）被撤回、patch 09 因内部 review 问题要重写，说明 v34 仍处于方向调整期；整体仍是 RFC，完整系列还有 PELT、nr_iowait、性能回归复评、chain migration 等自列未决项。*blocking_issues*：① cyclic chain 的最终设计（在 futex_lock 内排除循环 vs 保留链遍历检测并改为 EDEADLK）尚未定案；② patch 09 的 shortcuts 问题待修复并重发；③ patch 08/14 的既有顾虑（trace 语义、warning、wakelist 竞态后续）尚无 v35 收敛；④ Peter/Ingo 对 v34 及后续分拆收取的意见未获取到。*next_action*：John 按 Peter 意见重写 patch 09、整理去掉 07/10 后的 v35；等 futex patches 重发时继续讨论循环处理方案；等待 Peter 对早期 fixup 是否可先收取给出意见。

## 效果评估

正确性/功能开发，无统一 benchmark。本日无新增测试数字；此前唯一实测仍来自前日记录：Zhan Xusheng 的 QEMU 测试（20s、1 个 kthread 持锁睡 1 jiffy 循环、6 个 SCHED_FIFO kthread 竞争同一 mutex，3 次运行）在 v34 上计数 4 CPU 221/229/216、2 CPU 141/140/154，加 test-only `TASK_WAKING` 检查后为 4 CPU 3/0/0、2 CPU 0/0/0，无 lockdep/KASAN 报告；更早（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）Ramin 的单 CPU 硬件实测 FIFO 任务延迟从 51ms 级降到 5.6ms 级可作方向参考，非 v34 实测。本日 John 对 patch 07 的成本分析（重复遍历链、锁 dance）为主观代码路径判断，未见数据。

## 我可以参与的点

- **review**：审阅撤回 patch 07/10 后的 v35，重点核对 `find_proxy_task()` 链遍历中残留的循环检测、`EDEADLK` 返回路径与 futex_lock 侧提出方案之间的接口；同时复核 patch 09 重写后「shortcuts」是否重新引入且无原内部 review 指出的问题。
- **testing**：复跑 Zhan Xusheng 的 mutex/FIFO kthread 压测（2/4 CPU）与 Ramin 的 proxy-exec 延迟复现器，验证 v35（去掉 07/10、重写 09）无 lockdep/KASAN 且延迟不回归；构造跨 rq 的循环 blocked_on 链验证 John 所说的入口遍历限制。
- **discussion**：在列表上补充 futex_lock 路径遍历 blocked 链的实际开销数据（持 rq lock 时的耗时），帮助 Peter 与 John 在「源头排除循环」与「链遍历 + deadlocked 标志」之间做取舍。
- **testing**：在 proxy-exec + DL/RT + sched_ext + futex 组合场景下回归 patch 04（已有 Reviewed-by）与 patch 14 sleeping owner 激活路径。

## 参考链接

- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 08: https://lore.kernel.org/all/20261202035248.1210026-9-jstultz@google.com/
- v34 patch 14: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- John 回复 Peter：patch 07（今天）: https://lore.kernel.org/all/CANDhNCrG63RLthvj=CMQw52gosTTxxotf-67XA0UfquHxY5Lyw@mail.gmail.com/
- John 回复 Peter：patch 10（今天）: https://lore.kernel.org/all/CANDhNCo++nZPK5m-8pqiv4ZbxFKg7eftCnNo+061bUTaJqhy4w@mail.gmail.com/
- John 回复 Peter：patch 09（今天）: https://lore.kernel.org/all/CANDhNCo0amjFFX7aA9TeRWONqoNMY94YHzunt+F8t5Ai=u73hg@mail.gmail.com/
- K Prateek patch 04 Reviewed-by（12-02）: https://lore.kernel.org/all/045839d9-e3b6-4798-86b1-a300e95162f3@amd.com/
- K Prateek patch 14 UAF 分析（12-02）: https://lore.kernel.org/all/4b2f3354-9688-4b36-ad43-dce817cbe985@amd.com/
- Zhan patch 14 竞态报告（12-02）: https://lore.kernel.org/all/20261202083057.2073247-1-zhanxusheng1024@gmail.com/
- tip-bot commit / stable backport: 未获取到
