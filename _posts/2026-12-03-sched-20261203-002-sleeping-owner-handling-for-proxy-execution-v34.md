---
id: sched-20261203-002
date: '2026-12-03'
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
    修复与 cycle 检测
  review_outcome: K Prateek 给 patch 04 Reviewed-by、review 03/05/07/08；Zhan 报 patch
    14 竞态与回应 owner UAF；John 报 full set_task_cpu 触发 WARN_ON_ONCE 并称将尝试 patch 08 改动
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 14 wakelist 竞态修法未落地（owner UAF 论证倾向已有 RCU/preempt 保护，待作者确认）
  - patch 08 改用 set_task_cpu() 后 WARN_ON_ONCE 处置未定，trace 语义待确认
  - Peter/Ingo 对 v34 的 review 未获取到
  - PELT、nr_iowait、性能回归复评、chain migration 未决
  - patch 03 重排与 patch 08 set_task_cpu 改动未形成 v35
  next_action: John 处理 patch 08 的 set_task_cpu/warning 与 patch 14 wakelist 竞态并整理 v35；Peter
    给出早期 fixup 是否可先收取的意见；等待其余补丁评审收敛
contribution_opportunities:
- kind: testing
  description: 在 v34 + set_task_cpu 改动上复现 WARN_ON_ONCE 并验证加 !p->on_rq && !task_is_blocked(p)
    或移入 blocked_lock 临界区后消失
- kind: review
  description: 审阅 patch 08 sched_migrating trace 在 sleeping owner 激活场景的语义与最终补丁两处竞态
- kind: review
  description: 复核 Zhan 对 patch 14 owner 生命周期（guard(preempt) + call_rcu）论证在所有路径成立
- kind: discussion
  description: 协助回答 nr_iowait 归属与 chain migration 不变量验证问题
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261125-005
- sched-20261126-011
- sched-20261202-002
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：**John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」**。主功能仍是 sleeping owner 处理，同时聚合了 K Prateek/Shubhang Kaushik/Mathieu Desnoyers/Yu-Ting Tseng 等人的一批正确性修复（PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、TASK_DEAD 不重新激活、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等）并加入初版 chain cycle 检测。当日 K Prateek Nayak 对 patch 03/04/05/07/08 给出 review（patch 04 给 `Reviewed-by`），John 多条回复采纳；Zhan Xusheng 报 patch 14 的 wakelist 竞态（带 QEMU 实测计数），K Prateek 指出同一路径还有 owner 的 UAF 窗口并建议 `guard(irqsave)()`。
- sched-20261203（今天）：**patch 08 与 patch 14 两个焦点各自推进但均未闭环**。John Stultz 回应 K Prateek 昨日对 patch 08 的 `set_task_cpu()` 建议：他同意可做，但担心 proxy migration（尤其 sleeping owner 激活时的反复迁移）上的 `sched_migrating` trace event 不被现有工具理解，仍表示「I'll take a stab at it」；随后他报告改用完整 `set_task_cpu()` 路径后，经 `try_to_wake_up() → activate_blocked_waiters() → do_activate_blocked_waiter() → proxy_set_task_cpu() → set_task_cpu()` 在 sleeping owner 激活时仍会命中 `WARN_ON_ONCE(state != TASK_RUNNING && state != TASK_WAKING && !p->on_rq)`，询问是否也放宽该 warning。K Prateek Nayak 回复：希望「如实 trace」以观察 waiter 是否跟随 owner；认为在末尾加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移进 `blocked_lock` 临界区（此时 `p->blocked_on` 稳定）应正确，且强调除最终补丁的两处潜在竞态外其余多为 nitpick。对 patch 14，Zhan Xusheng 回应 K Prateek 昨日的 owner UAF 分析：`try_to_wake_up()` 以 `guard(preempt)()` 开头并覆盖 `out:` 的 `activate_blocked_waiters()`，期间 RCU grace period 不会结束；最后一次 `put_task_struct()` 与 `put_task_struct_rcu_user()` 都经 `call_rcu()` 释放 task，因此该处无需关中断 owner 即保持有效。当日无 v35 发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 与 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。该逻辑复杂：waiter 可形成树、中间节点可被唤醒，级联唤醒需额外的列表管理而避免真递归。

此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 调用 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。

此前（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的开放问题：`migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 时提前退出，影响 proxy 迁移时 DL 带宽记账；作者预告下一版会在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 并加一枚放宽检查的补丁。

v34 还说明：期间发现并修了大量实际 proxy 相关问题；当前完整系列仍处于第 5 阶段，后续还有 K Prateek 的 core-sched 修复、chain level balancing、Suleiman 的 proxy rwsems/futexes 等阶段；完整系列还有许多待打磨项（PELT 处理、nr_iowait 归属、性能回归复评、chain migration 验证等）。

今天的讨论背景集中在两处：① patch 08（`Invoke migrate_task_rq() on proxy-migration`）中原方案手写 `set_task_cpu()` 相关风格，K Prateek 昨日建议用 `set_task_cpu()` 统一并移出 `CONFIG_SMP` 块；John 担心 proxy migration（特别是 sleeping owner 激活时任务的反复迁移）产生的 trace event 会困扰现有工具，但计划尝试。② 改用完整 `set_task_cpu()` 路径后，`set_task_cpu()` 的 `WARN_ON_ONCE(state != TASK_RUNNING && state != TASK_WAKING && !p->on_rq)` 在 sleeping owner 激活（任务已被 deactivate）路径上会触发，需要在 warning 条件或 `proxy_set_task_cpu()` 的调用时机上解决。③ patch 14 的 wakelist 竞态与 owner UAF 仍待 fix，今天 Zhan 针对 K Prateek 的 UAF 分析给出反驳依据（RCU/preempt 保护）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 与 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner：owner 唤醒时重新激活 waiter 树；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。

v34 为 14 补丁系列（`1/14`…`14/14`）：

- **核心睡眠 owner 处理（patch 14）**：`sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`。waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活；增加 `blocked_lock`、处理 waiter 树、避免递归的列表与链循环检测。
- **正确性修复（patch 1–13）**：`sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`；`sched/core: Use the scheduling context for remote ticks`；`sched/proxy: Reschedule when a blocked task is woken under a proxy`；`sched/proxy: Wake blocked RT and deadline tasks through the full path`；`sched/proxy: Clear blocked_donor when the donor stops donating`；`sched/mutex: Use READ_ONCE/WRITE_ONCE for concurrent blocked_donor accesses`；`sched/proxy: Avoid transient blocked_donor cycles`；`sched/proxy: Invoke migrate_task_rq() on proxy-migration`；`sched/core: Activate blocked donor when no owner is found`；`sched/proxy: Break cyclic proxy chains by deactivating blocked tasks`；`sched/proxy: Detect cycles in proxy walks earlier`；`sched/deadline: Try to handle dl bandwidth properly with proxy blocked-waiter activations`；以及 patch 14。
- **昨日讨论后已采纳的改法**：K Prateek 建议把 patch 03 中 `proxy_needs_return()` 的检查重排，John 接受并把重排与 Mathieu 的 `resched_curr()` 改动拆成独立 patch；patch 08 上 K Prateek 建议把 `set_task_cpu()` 移出 `CONFIG_SMP` 块并统一 `sched_migrating` trace。

**今日技术讨论（v34 线程）**：

- **patch 08 的 trace 语义**：K Prateek 昨日建议 patch 08 改用 `set_task_cpu()` 以统一 `sched_migrating` trace。John 今天回应：他原本的顾虑是「trace event might not be wanted on proxy migrations, as existing tooling may not understand it, especially all the sleeping owner activations potentially bouncing things around」，但仍认为「it does look doable. I'll take a stab at it」。
- **full `set_task_cpu()` 触发 warning**：John 随后报告，改用完整 `set_task_cpu()` 后仍会命中 `WARN_ON_ONCE(state != TASK_RUNNING && state != TASK_WAKING && !p->on_rq)`，路径为 `try_to_wake_up() -> activate_blocked_waiters() -> do_activate_blocked_waiter() -> proxy_set_task_cpu() -> set_task_cpu()`；询问是否也放宽该 warning（「I guess we could loosen that warning up as well? Any preferences?」）。
- **K Prateek 的回应**：认为「it would be nice to trace it honestly to know if the waiters are following the owners or not」；对 warning 条件，判断在末尾加 `... && !p->on_rq && !task_is_blocked(p)` 应正确，前提是把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区（此时 `p->blocked_on` 稳定）；表示「I don't have any strong preference - apart from the couple of possible races in the final patch, most of my suggestions are nitpicks」。
- **patch 14 的 owner UAF 回应**：Zhan Xusheng 回应 K Prateek 昨日分析的 UAF 窗口：`try_to_wake_up()` 开头即 `guard(preempt)()`，该保护也覆盖 `out:` 处的 `activate_blocked_waiters()` 调用，所以 RCU grace period 不会在其返回前结束；最后一次 `put_task_struct()` 和 `put_task_struct_rcu_user()` 都通过 `call_rcu()` 释放 task_struct，因此该处 owner 在无需关中断的情况下仍保持有效。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）*。

- v33（2026-10-23，`<20261023220431.1106611-1-jstultz@google.com>`，7 补丁）：经历 Peter/Andrea/Kayra/K Prateek/Tejun 多轮 review；1/7 PSI 获 Tejun `Tested-by`；11-26 作者预告下一版。
- v34（2026-12-02）：14 补丁发出；K Prateek 当日 review patch 03/04/05/07/08（patch 04 给 `Reviewed-by`）；Zhan Xusheng 报 patch 14 wakelist 竞态；K Prateek 补充 patch 14 owner UAF 分析。
- 2026-12-03（今天）：John 回复 patch 08 trace 顾虑并称将尝试 `set_task_cpu()`；又报 full `set_task_cpu()` 在 sleeping owner 激活路径命中 `WARN_ON_ONCE` 并征求意见；K Prateek 建议末尾加 `!p->on_rq && !task_is_blocked(p)`、把 `proxy_set_task_cpu()` 移进 `blocked_lock`；Zhan 回应 owner UAF 分析（`guard(preempt)()` + `call_rcu()` 已保证安全）。本日无 v35、无代码 patch 发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra、Ingo Molnar**：v34 cover 直接 @ Peter（希望即使整集未排队也先收部分早期 fixup，并询问 fix vs feature 的提交方式），并 Cc Ingo/Thomas/Juri/Vincent/Valentin 等；本日缓存仍未见 Peter/Ingo 对 v34 的回复。
- **K Prateek Nayak（AMD，资深 reviewer，非 maintainer）**：
  - 昨日的 patch 04 `Reviewed-by` 仍有效；今日针对 patch 08 表示希望「如实 trace」（`sched_migrating` 有助于观察 waiter 是否跟随 owner）。
  - 对 full `set_task_cpu()` 的 warning：建议 `WARN_ON_ONCE` 条件末尾加 `!p->on_rq && !task_is_blocked(p)`，并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区使 `p->blocked_on` 稳定；称除最终补丁中两处潜在竞态外，「most of my suggestions are nitpicks」。
  - 昨日对 patch 14 的 owner UAF 分析（建议 `guard(irqsave)()`）今日得到 Zhan 的反驳论证，K Prateek 尚未再回。
- **Zhan Xusheng（社区测试者）**：今日回应 patch 14 UAF 讨论，提供两点时序论证——`try_to_wake_up()` 的 `guard(preempt)()` 覆盖 `out:` 处 `activate_blocked_waiters()`，且 task_struct 释放走 `call_rcu()`——认为无需关中断即可保证 owner 有效。
- **John Stultz（作者）**：同意尝试 patch 08 的 `set_task_cpu()` 方案（对 trace 有顾虑但可做）；主动提出放宽 `WARN_ON_ONCE` 的选项并征求偏好；尚未在缓存中回复 K Prateek 关于 `blocked_lock` 临界区与 `task_is_blocked(p)` 的建议，也未回复 patch 14 竞态/UAF 的最终修法。
- 无 NAK。未决焦点：① full `set_task_cpu()` 与 `WARN_ON_ONCE` 的处置（放宽 warning vs 调整 `proxy_set_task_cpu()` 调用时机/锁区）；② patch 08 trace 语义是否可接受；③ patch 14 wakelist 竞态与 owner UAF 的修法仍未形成补丁；④ 整体仍是 RFC 阶段，Peter 尚未评审。

## 合入评估

*likelihood=medium*。v34 已把多位评审者的 fixup 聚合进来并获 K Prateek 的 `Reviewed-by`（patch 04），今日讨论说明 patch 08 与 patch 14 的方向都在收敛（trace 可接受、warning 可用条件放宽或锁区调整解决、owner 在 `guard(preempt)` + `call_rcu` 下可能无需额外关中断）；但 patch 14 wakelist 竞态的修法尚未落地，full `set_task_cpu()` 的 warning 处置未定，整体仍属 RFC 且 Peter/Ingo 尚未回复，cover 自列多项未决（PELT、nr_iowait、性能回归、chain-migration 验证）。

*blocking_issues*：
- patch 14 wakelist 竞态修法未落地（owner UAF 讨论倾向已有 RCU/preempt 保护，但需作者确认并形成补丁）；
- patch 08 改用 `set_task_cpu()` 后的 `WARN_ON_ONCE` 处置未定（放宽条件或移入 `blocked_lock` 临界区），trace 语义需作者与评审者确认；
- Peter/Ingo 对 v34 的 review 未获取到；
- PELT、nr_iowait、性能回归复评、chain migration 语义等自列未决项；
- patch 03 重排、patch 05/07 等改动尚未形成 v35。

*next_action*：John 按 K Prateek 建议处理 patch 08 的 `set_task_cpu()`/warning 与 patch 14 的 wakelist 竞态（并按讨论确认 owner 生命周期论证），整理发出 v35；Peter 对早期 fixup 是否可先收取给出意见；等待其余补丁评审收敛。

## 效果评估

正确性/功能开发，无统一 benchmark。cover 提到完整系列曾发现性能回归（K Prateek Nayak 此前在全系列上发现），v34 仍将其列为待复评项，未给数字。本日前日（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>）定量数据仍为唯一实测：Zhan Xusheng 的 QEMU 测试（20s、1 个 kthread 持锁睡 1 jiffy 循环、6 个 SCHED_FIFO kthread 竞争同一 mutex，3 次运行）在 v34 上 owner 自己唤醒的仍在 `blocked_head` 上的 donor 计数为 4 CPU 221/229/216、2 CPU 141/140/154；加 test-only `TASK_WAKING` 提前跳过后为 4 CPU 3/0/0、2 CPU 0/0/0，无 lockdep/KASAN 报告。此前（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>）Ramin 的单 CPU 硬件实测 FIFO 延迟 51ms→5.6ms 可作参考，但非 v34 实测。本日无新增测试数字；Zhan 对 UAF 的回应为代码路径论证，非实测。

## 我可以参与的点

- **testing**：基于 today 的 warning 报告，在 v34 + `set_task_cpu()` 改动上复现 `WARN_ON_ONCE(state != TASK_RUNNING && state != TASK_WAKING && !p->on_rq)`（2/4 CPU、mutex/FIFO kthread 压测），验证加 `!p->on_rq && !task_is_blocked(p)` 或把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区后 warning 消失且无锁序问题。
- **review**：审阅 patch 08 的 `sched_migrating` trace 在 sleeping owner 激活场景下的语义，确认现有调度 trace 工具（如 perf sched、rtla）不会因 proxy 多次迁移产生误导；同时核对 K Prateek 指出的最终补丁两处竞态。
- **review**：复核 Zhan 对 patch 14 owner 生命周期的论证（`guard(preempt)()` 覆盖 `out:`、`put_task_struct`/`put_task_struct_rcu_user` 走 `call_rcu()`）是否对所有调用路径成立，特别是 `ttwu_queue_wakelist()` 停顿与其它 CPU 并发退出 owner 的交错。
- **discussion**：在列表上协助回答 cover 中悬而未决的 nr_iowait 归属、chain migration 不变量验证问题并给出测试数据。

## 参考链接

- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 08: https://lore.kernel.org/all/20261202035248.1210026-9-jstultz@google.com/
- v34 patch 14: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- John 回应 patch 08 trace 顾虑（今天）: https://lore.kernel.org/all/CANDhNCrWGoHwkhqv7nqD-i04mksJzJFscbV1uaKuh-3=tOd5kg@mail.gmail.com/
- John 报告 full set_task_cpu warning（今天）: https://lore.kernel.org/all/CANDhNCpRW3YVa3r3ZiBO0wMZ+7ahkYsLNzMhLi-JSp8b34dW-w@mail.gmail.com/
- K Prateek 回应 warning 与 trace（今天）: https://lore.kernel.org/all/26d5ca8a-be9f-490f-a109-5039a1c90dd6@amd.com/
- Zhan 回应 patch 14 owner UAF（今天）: https://lore.kernel.org/all/20261203073830.2469126-1-zhanxusheng1024@gmail.com/
- K Prateek patch 08 评审（前日）: https://lore.kernel.org/all/40553a43-a60a-45c0-bc36-68f6df72d33a@amd.com/
- K Prateek patch 14 UAF 分析（前日）: https://lore.kernel.org/all/4b2f3354-9688-4b36-ad43-dce817cbe985@amd.com/
- Zhan patch 14 竞态报告（前日）: https://lore.kernel.org/all/20261202083057.2073247-1-zhanxusheng1024@gmail.com/
