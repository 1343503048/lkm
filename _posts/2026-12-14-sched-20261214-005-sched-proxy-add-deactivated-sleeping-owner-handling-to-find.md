---
id: sched-20261214-005
date: '2026-12-14'
subject: 'sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()'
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
- version: v34
  msgid: <20261202035248.1210026-1-jstultz@google.com>
  date: '2026-12-02'
  summary: 14 补丁：Sleeping Owner Handling + PSI/RT-DL/blocked_donor/migrate_task_rq/core-sched/cycle
    检测；12-12 Peter 重写 patch 14 并推 queue.git/sched/proxy
  review_outcome: John 报告 Peter 重写版 boot crash；12-14 K Prateek 定位 ttwu_runnable()->ttwu_do_wakeup()
    并给出可启动的最小修复 diff（激活子链校验、proxy_needs_return/proxy_enqueue_on_owner 同步），尚无维护者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Peter 重写版 ttwu_do_wakeup() blocked_head 非空 WARN/boot crash 尚无最终修复确认
  - proxy_needs_return()/proxy_enqueue_on_owner()/activate_blocked_waiters() 无锁同步方案待
    Peter 评审
  - sched_delayed sleeping owner 的 on_rq 语义与 ttwu 路径需验证
  - patch 07/10 撤回、patch 09 待重写、patch 08/05 改法未成 v35
  next_action: Peter/John 评审并测试 K Prateek 的 diff，在 queue.git/sched/proxy 跑通 boot 与压测后整理
    v35
contribution_opportunities:
- kind: testing
  description: 在 QEMU 多 CPU 复跑 John 的 boot 循环验证 K Prateek diff 是否消除 blocked_head WARN/crash
    并覆盖 sched_delayed owner
- kind: testing
  description: 高频 mutex/FIFO/pi_futex 竞争+hotplug 压测无锁 list_empty 快路径与撤销挂链的交错
- kind: review
  description: 核对 activate_blocked_waiters() 子链跳过是否保证由 ttwu 路径完整激活及 get_task 生命周期
- kind: discussion
  description: 回应 fast-path 无锁检查 vs blocked_lock 内检查的取舍，推动稳定 fix 与实验重写解耦
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-005
- sched-20261211-005
- sched-20261202-002
- sched-20261203-002
- sched-20261210-001
- sched-20261212-001
tags:
- proxy_execution
- psi
- core_sched
- deadline
- rt
title: 'sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（以 donor 调度上下文运行）unlock 唤醒 donor 时，`ttwu_runnable()` 的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较而不重调度，owner 继续占用 FIFO 99 等高优先级上下文；Ramin Moussavi 给出单 CPU 硬件复现（FIFO 任务延迟 51ms 级）与三处 6.18.y 原型，实测降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」，聚合 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等修复并加入初版 chain cycle 检测；K Prateek 评审 patch 03/04/05/07/08（patch 04 给 `Reviewed-by`），Zhan Xusheng 报 patch 14 wakelist 竞态，K Prateek 补充 owner UAF 分析。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：patch 08 与 patch 14 推进但均未闭环。John 同意尝试改用 `set_task_cpu()` 并报告完整 `set_task_cpu()` 在 sleeping owner 激活路径命中 `WARN_ON_ONCE`；K Prateek 建议 warning 条件加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan 论证 `guard(preempt)()` + `call_rcu()` 已保证 owner 生命周期。无 v35。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>：Peter Zijlstra 首次对 v34 多个补丁逐条表态——否定 patch 10（「Futex gets to ensure it never introduces a cycle」）、否定 patch 08 把 proxy move 记为 migration 并给出直接调用 `p->sched_class->migrate_task_rq(p, new_cpu)` 的改法、认为 patch 09 changelog 不清晰但 patch 本身可行、对 patch 05 给出 `cpumask_test_cpu(task_cpu(p), p->cpus_ptr)` 与 class change 路径 `resched_curr(rq)` 的修法；Mathieu 用自建 mutex/FIFO 测试验证 patch 05 修法（无修法 30 轮中 27 轮 stale blocked_donor，加修法 30/30 正常）；Andrea Righi 指出 patch 14 的 `ENQUEUE_WAKEUP` 与 `task_woken_scx()` 不配对会让 sched_ext `ddsp_deferred_locals` 悬挂。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>：John Stultz 回应 Peter 对 patch 07/09/10 的评审，撤回 patch 07/10，宣布 patch 09 将因「dropping the shortcuts」的内部 review 问题重写并 respin；loop 检测与 `EDEADLK` 路径留待 futex patches 重发再议。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>：**Peter Zijlstra 直接重写 v34 patch 14（sleeping owner 处理）**——把 `activate_blocked_waiters()` 移到 `ttwu_do_activate()`、在同一 `rq->lock` 区段内先入队真实任务再排空并激活所有 waiter；`find_proxy_task()` 发现 sleeping owner 时用 `blocked_head`/`blocked_node`/`sleeping_owner` 把 waiter 挂到 owner 上；`ttwu()` 走无锁 `sleeping_owner` 读（`smp_rmb()`）加 `blocked_lock` 串行化；`activate_blocked_waiters()` 改为栈式 DFS 并用 `get_task` guard 保护 owner。**John Stultz 同日报告新方案开机即崩溃**（先命中 `ttwu_do_wakeup()` 中 `p->blocked_head` 非空的 WARN，随后 crash），怀疑需交换清 `blocked_head` 与取 `blocked_lock` 的顺序、应在 `activate_blocked_waiter(p)` 时持 `p->blocked_lock`、以及 sleeping owner 为 `sched_delayed` 时 `on_rq` 语义问题。
- sched-20261214（今天）：**K Prateek Nayak 给出可开机运行的最小修复 diff 并定位 WARN 来源**——认为 `!list_empty()` WARN 可能来自 `ttwu_runnable() -> ttwu_do_wakeup()`，因为看不到有任何路径为 delayed 任务调用 `activate_blocked_waiters()`；他在应用 Peter 建议（`activate_blocked_waiters()` 快照 `owner = p->sleeping_owner` 后重取 `blocked_lock` 前再校验）之前曾命中 `BUG_ON(p->sleeping_owner != owner)` in `__proxy_remove_from_sleeping_owner()`，加上后不再 crash/hang。他在 `queue:sched/proxy` 之上给出轻量测试通过的 diff：① `activate_blocked_waiters()` 重新加锁后若 `owner != p->sleeping_owner` 则 `continue` 跳过子链（该任务已在 ttwu 路径被出队、其子 waiter 由 ttwu 处理）；② `proxy_needs_return()` 在本地 wakeup 快路径加 `smp_mb()` + `list_empty(&p->blocked_head)` 检查并在 `task_current(rq,p) || wakeup_local` 时调用 `activate_blocked_waiters(rq, p, 0)`；③ `proxy_enqueue_on_owner()` 挂链后再检查 `READ_ONCE(owner->on_rq) && !READ_ONCE(owner->se.sched_delayed)`，若 owner 已入队/非 delayed 则撤销挂链。K Prateek 称可启动到提示符并跑通 sched-messaging（lightly tested），若不需要无锁 `list_empty()` 检查则需把提前返回放进 `p->blocked_lock` 区段，留给 Peter 选择。本日无 Peter/John 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 至 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。waiter 可形成树、中间节点可被唤醒，级联唤醒需要列表管理而避免真递归。此前确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 的 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。v33 预告要在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()`；v34 聚合多个正确性修复并加入初版 chain cycle 检测，但 12-10/12-11 的评审中 patch 07/10 被撤回、patch 09 待重写、patch 05/08 需按 Peter 的简化改法调整，而核心的 patch 14 sleeping owner 处理一直被认为特别难写。

12-12 的焦点是 Peter Zijlstra 对 patch 14 的直接重写：他判定 v34 原实现存在大量竞态，最突出的是 `activate_blocked_waiters()` 在真实任务还没入队前就调用；于是把排空 waiter 的动作放进 `ttwu_do_activate()` 的同一 `rq->lock` 区段，代价是改用无锁 `sleeping_owner` + `blocked_lock`。但 John 当天实测该重写在开机时即命中 `ttwu_do_wakeup()` 的 `p->blocked_head` 非空 WARN 并 crash。今天 K Prateek 的分析把问题拆成三个具体点：`ttwu_runnable()` 路径没有为 `sched_delayed` 任务调用 `activate_blocked_waiters()`；`activate_blocked_waiters()` 在锁空窗中 owner 变化后仍处理子链；以及 `proxy_enqueue_on_owner()` 在 owner 已入队后仍把 waiter 挂上去（与 `proxy_needs_return()` 的快路径竞态），并给出对应修复。

## 技术方案

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。v34 为 14 补丁系列（`1/14`…`14/14`），核心 patch 14 `Add deactivated (sleeping) owner handling to find_proxy_task()` 把 waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活，并增加 `blocked_lock`、waiter 树与链循环检测；patch 1–13 是 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup、cycle 检测等修复。12-10 的评审给出 patch 05 的 `cpumask_test_cpu()` 检查与 class change `resched_curr(rq)`、patch 08 改为直接调用 `migrate_task_rq()`、patch 10 否定；12-11 John 撤回 patch 07/10 并称 patch 09 将重写。

**12-12 Peter 的重写方案（发布在 `queue.git/sched/proxy`，邮件中给出完整 diff）**：

- **新增任务字段**：`struct task_struct` 在 `CONFIG_SCHED_PROXY_EXEC` 下增加 `blocked_head`（该任务上的 blocked waiter 列表）、`blocked_node`（它挂在别人 `blocked_head` 上的节点）、`sleeping_owner`（其 `blocked_node` 所挂的 owner）；`init_task` 与 `copy_process()` 分别初始化。`DEFINE_GUARD(get_task, ...)` 用于持锁期间保 owner 存活。
- **只在 `ttwu_do_activate()` 触发排空**：新增 `ttwu_activate_task()`，在持有 `p->blocked_lock` 的情况下调用 `activate_task(rq, p, en_flags)`、`wakeup_preempt()`，随后调用 `activate_blocked_waiters(rq, p, wake_flags)`；`ttwu_do_activate()` 改调它。`activate_task()` 本身不再被包装，migration 等路径不再触发这部分逻辑；注释说明只有真正让 `!on_rq` 任务入队的 `ttwu_do_activate()` 才应影响这套机制（wake current 或已在 rq 上的任务不应该有 waiter）。
- **把 waiter 挂到 sleeping owner**：`find_proxy_task()` 在 `!owner->on_rq || owner->se.sched_delayed` 时，如果链中存在 `curr_in_chain` 仍走 `resched_idle`，否则在持 `p->blocked_lock` 与 `owner->blocked_lock` 下复查 owner 仍未入队后调用 `proxy_enqueue_on_owner(rq, owner, p)`：取 `owner`/`p` 引用、`WRITE_ONCE(p->sleeping_owner, owner)`、`list_add(&p->blocked_node, &owner->blocked_head)`、`proxy_resched_idle(rq)`，再 `block_task(rq, p, state, DEQUEUE_SPECIAL)`（避免任务被设为 `sched_delayed` 留在 rq 上）；之后 `find_proxy_task()` 返回 NULL 重新选任务。
- **唤醒时排空（DFS）**：`activate_blocked_waiters(rq, owner, wake_flags)` 在 `rq->lock` 下、`owner` 已 `on_rq` 后把 `owner->blocked_head` 挪到本地 `LIST_HEAD(stack)`，释放 owner 的 `blocked_lock` 后以栈式 DFS 逐个处理 waiter：`list_splice_tail_init(&p->blocked_head, &stack)`，`activate_blocked_waiter(rq, p, en_flags)`（必要时 `ENQUEUE_MIGRATED`、`psi_ttwu_dequeue()`、`proxy_set_task_cpu()`，修正 `nr_uninterruptible`，`activate_task()`、`wakeup_preempt()`），随后 `smp_wmb()` 后 `__proxy_remove_from_sleeping_owner(owner, p)`。`proxy_remove_from_sleeping_owner()` 用 `scoped_guard(get_task, owner)` + `owner->blocked_lock` 循环检查 `p->sleeping_owner`，避免释放正持有的锁。
- **无锁 `ttwu()` 侧同步**：`try_to_wake_up()` 在 `p->pi_lock` 下先 `smp_rmb()` 再读 `proxy_sleeping_owner(p)`，若有则 `proxy_remove_from_sleeping_owner()`；在 `ttwu_state_match()` 之后再读一次处理竞态，配合注释中的两段内存序图（`proxy_enqueue_on_owner`/`activate_blocked_waiter` 对 `ttwu()` 的 `STORE/LOAD` 配对），保证 `ttwu()` 要么看到 `sleeping_owner` 并撞上 `owner->blocked_lock`，要么看到 `p->on_rq` 并撞上 `rq->lock`。
- **不变量与清理**：`ttwu_do_wakeup()` 加 `lockdep_assert(list_empty(&p->blocked_head))` 与 `lockdep_assert(!p->sleeping_owner)`；`dequeue_block_task()`/`block_task()` 增加 `flags` 参数；`proxy_needs_return()`、`try_to_block_task()`、`proxy_deactivate()`、`sched_proxy_block_task()` 相应传 0 或 `DEQUEUE_SPECIAL`。

**今天 K Prateek Nayak 的修复 diff（栈于 `queue:sched/proxy`，轻量测试通过）**：

- **`activate_blocked_waiters()` 子链校验**：DFS 中从 `p->sleeping_owner` 取 owner 并重加 `owner->blocked_lock` 后，若 `owner != p->sleeping_owner` 则 `continue` 跳过子链——注释说明任务已在 ttwu 路径从该 owner 出队，其阻塞的 donor 会由 ttwu 路径处理。
- **`proxy_needs_return()` 本地唤醒路径**：新增 `wakeup_local` 标志；原快路径 `task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p) && cpumask_test_cpu(task_cpu(p), p->cpus_ptr)` 不再直接 `return false`，而是先 `smp_mb()` 再检查 `list_empty(&p->blocked_head)`（为空才返回 false），否则置 `wakeup_local = true`；在 `blocked_lock` 临界区内若 `task_current(rq, p) || wakeup_local`，调用 `activate_blocked_waiters(rq, p, 0)` 后返回 false。注释强调此时 `p->on_rq = 1`、`p->se.sched_delayed = 0`，需用 `smp_mb()` 把 `clear_delayed()` 与 `list_empty()` 检查排序。
- **`proxy_enqueue_on_owner()` 补查**：在 `list_add()` 与 `proxy_resched_idle(rq)` 之后加 `smp_mb()`，若 `READ_ONCE(owner->on_rq) && !READ_ONCE(owner->se.sched_delayed)` 则 `WRITE_ONCE(p->sleeping_owner, NULL)`、`list_del_init(&p->blocked_node)` 并返回，与 `proxy_needs_return()` 在 `ttwu_runnable()` 清除 `p->se.sched_delayed` 后的 `list_empty()` 检查配对。
- K Prateek 备注：若不需要无锁 `smp_mb() + list_empty()` 检查，可将 `proxy_needs_return()` 的提前返回移入 `p->blocked_lock` 临界区；他请 Peter 决定（鉴于 Peter 之前倾向 fast-path 不持锁），并称「Your mileage may vary」。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁；今日讨论基于 Peter 在 `queue.git/sched/proxy` 上对 patch 14 的重写版，尚未形成正式 v35）*。

- v33（2026-10-23，7 补丁）→ v34（2026-12-02，14 补丁）：多轮 review 与 fixup 聚合（K Prateek 评审 03/04/05/07/08 并给 patch 04 Reviewed-by，Zhan 报 patch 14 wakelist 竞态，K Prateek 补 owner UAF 分析，John 同意尝试 set_task_cpu() 并报告 WARN_ON_ONCE，Zhan 论证 guard(preempt)+call_rcu 保护 owner 生命周期）。
- 2026-12-10：Peter Zijlstra 对 v34 多补丁给出方向性评审（patch 05/08/09/10）；Mathieu/Andrea 给出测试与 sched_ext 侧意见（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>）。
- 2026-12-11：John 撤回 patch 07/10，patch 09 待重写；loop 处理留待 futex patches（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）。
- 2026-12-12：Peter 重写 patch 14 并推送到 `queue.git/sched/proxy`；John 报告新方案开机 crash（`ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN 后 crash），提出 `blocked_lock` 顺序与 `sched_delayed` owner 语义疑点（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）。
- **2026-12-14（今天）**：K Prateek Nayak 给出针对 `queue:sched/proxy` 的最小修复 diff（`activate_blocked_waiters()` 子链校验、`proxy_needs_return()`/`proxy_enqueue_on_owner()` 的无锁 `list_empty()`/撤销挂链检查），称可启动到 prompt 且 sched-messaging 正常（lightly tested）；指出此前曾命中 `__proxy_remove_from_sleeping_owner()` 的 `BUG_ON(p->sleeping_owner != owner)`，按 Peter 建议的快照校验后消失。无新版本、无 Peter/John 回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：12-12 亲自重写 patch 14，指出原方案三个问题（waiter 在真实任务入队前被选中、`activate_task()` 包装过宽、`activate_blocked_waiters()` 应为栈式 DFS），并坦承改用无锁 `sleeping_owner` + `blocked_lock` 是「least worst」，自述「might be horribly broken」；今日无新发言。K Prateek 请他决定 `proxy_needs_return()` 是保留无锁 `list_empty()` 快路径还是移入 `blocked_lock` 临界区。
- **John Stultz（作者）**：12-12 报告 Peter 重写版开机 crash（`ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN 后 crash），提出交换清 `blocked_head` 与取 `blocked_lock` 的顺序、`activate_blocked_waiter()` 时持 `p->blocked_lock`、怀疑 `sched_delayed` owner 的 `on_rq` 语义；今日无回复，尚未确认 K Prateek 的 diff 是否解决他的 crash。
- **K Prateek Nayak（AMD，社区 reviewer）**：今天定位 `!list_empty()` WARN 可能来自 `ttwu_runnable() -> ttwu_do_wakeup()`（认为没有路径为 delayed 任务调用 `activate_blocked_waiters()`），报告自己早前撞到 `BUG_ON(p->sleeping_owner != owner)` 并在采用 Peter 的快照校验后不再 crash/hang；给出三处修复 diff 并报告可开机启动、跑通 sched-messaging（轻量测试）。他认为这些改动解决 `proxy_needs_return()`/`proxy_enqueue_on_owner()` 与 ttwu 的竞态，且不认为有 hang（解锁唤醒最终会唤醒排队任务）。
- **Zhan Xusheng / Mathieu Desnoyers / Andrea Righi**：今日缓存无新发言；此前发现的窗口/测试（patch 05 修法 30/30 正常）与 sched_ext `ddsp_deferred_locals` 问题仍属既有关切。
- 无 NAK；讨论焦点从「Peter 的 lockless 重写为何 boot crash」推进到「如何在 `proxy_needs_return()`/`proxy_enqueue_on_owner()` 与 ttwu 之间正确同步 `blocked_head`/`sleeping_owner`」，以及 fast-path 是否允许无锁 `list_empty()` 检查。

## 合入评估

*likelihood=low*。整体仍处于实验性 RFC 阶段：patch 07/10 已撤回、patch 09 待重写、patch 08/05 改法未成 v35，核心 patch 14 由维护者重写且在 John 机器上开机 crash。今天 K Prateek 提供了可启动运行的最小修复 diff（与 `ttwu_runnable()` 的 WARN 定位），说明问题可能可控，但已标注 lightly tested，尚无作者/维护者确认或 review，也未见 John 复测其 crash 场景。*blocking_issues*：① Peter 重写版的 `ttwu_do_wakeup()` `blocked_head` 非空 WARN/boot crash 尚无最终修复确认；② `proxy_needs_return()`/`proxy_enqueue_on_owner()`/`activate_blocked_waiters()` 的无锁同步方案（`smp_mb()` + `list_empty()`、撤销挂链、子链 `owner != p->sleeping_owner` 跳过）待 Peter 评审；③ `sched_delayed` sleeping owner 的 `on_rq` 语义与 ttwu 路径需验证；④ patch 07/10 撤回、patch 09 重写、patch 08/05 改法未成 v35；⑤ 系列自列 PELT/nr_iowait/性能回归复评/chain migration 等未决。*next_action*：Peter 与 John 评审/测试 K Prateek 的 diff，决定快路径是否引入 `smp_mb()+list_empty()`；在 `queue.git/sched/proxy` 上跑通 boot、mutex/FIFO 压测与 lockdep/KASAN 后整理 v35。

## 效果评估

本日无性能数据。今天的验证结果：K Prateek 在 `queue:sched/proxy` 上加其 diff 后「can boot to prompt and runs sched-messaging fine」（轻量测试，未给具体运行次数/时长）；此前他未应用快照校验时曾命中 `BUG_ON(p->sleeping_owner != owner)`，应用后不再出现 crash/hang。John 12-12 对 Peter 版本的崩溃报告仍是未验证修复的单次实测。更早的定量数据仍为 Zhan Xusheng 的 QEMU 测试（20s、1 kthread 持锁睡 1 jiffy、6 SCHED_FIFO 竞争同一 mutex：v34 上 4 CPU 221/229/216、2 CPU 141/140/154；加 test-only `TASK_WAKING` 提前跳过后 4 CPU 3/0/0、2 CPU 0/0/0）与 Mathieu 的 patch 05 测试（无修法 30 轮中 27 轮 stale blocked_donor，加修法 30/30 正常）。

## 我可以参与的点

- **testing**：在 QEMU 多 CPU + `CONFIG_SCHED_PROXY_EXEC` 上复跑 John 的 boot 循环，验证 K Prateek 的 diff 是否消除 `ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN/crash，并覆盖 `sched_delayed` sleeping owner 场景，把最小 trace 回帖。
- **testing**：压测无锁 `list_empty()` 快路径：高频多线程 mutex/FIFO/pi_futex 竞争 + CPU hotplug，检查 `proxy_enqueue_on_owner()` 撤销挂链与 `proxy_needs_return()` 激活 waiter 之间的交错是否丢 waiter 或重复激活。
- **review**：核对 `activate_blocked_waiters()` 中 `owner != p->sleeping_owner` 跳过后，被跳过的子链是否保证由 ttwu 路径完整激活（含多层 owner 链与 `get_task` 引用生命周期）。
- **discussion**：在列表回应 K Prateek 交给 Peter 的取舍（fast-path 无锁 `smp_mb()+list_empty()` vs 在 `blocked_lock` 内检查），并推动把稳定的上游 proxy fix 与实验性 sleeping owner 重写解耦收取。

## 参考链接

- K Prateek Nayak 的修复 diff 与 WARN 定位（今天）: https://lore.kernel.org/all/525e8e49-f74d-42db-ad43-96fd13c146bf@amd.com/
- John 报告 boot crash（12-12）: https://lore.kernel.org/all/CANDhNCrcruBpooqLgvdQgisZzcqy-+QSEWBQtJv1=fu75a4Q_g@mail.gmail.com/
- Peter 重写 patch 14（12-12）: https://lore.kernel.org/all/20261211163400.GF2668804@noisy.programming.kicks-ass.net/
- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 14（被回复）: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- tip-bot commit / stable backport: 未获取到
