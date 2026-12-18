---
id: sched-20261216-014
date: '2026-12-16'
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
    检测；12-11 撤回 07/10、09 待重写；12-12 Peter 重写 patch 14（blocked_head/sleeping_owner，ttwu_do_activate
    内 DFS 激活）并推 queue.git/sched/proxy
  review_outcome: 12-16 John Stultz 仍见 sched.h:1741 WARN（do_set_cpus_allowed/sched_change_begin/update_rq_clock/update_se/sched_change_end）及
    scheduling while atomic，先整理上游 sched/proxy fixup 再重测；K Prateek Nayak 分析 activate_blocked_waiter/proxy_set_task_cpu
    与 task_rq_lock 假设冲突，拟试 rq_lock+TASK_ON_RQ_MIGRATING
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - set_cpus_allowed_ptr 路径 sched.h:1741 WARN 与 scheduling while atomic 未修
  - activate_blocked_waiter/proxy_set_task_cpu 与 task_rq_lock 对 sleeping task 的假设冲突，需验证
    rq_lock+TASK_ON_RQ_MIGRATING
  - John 先发上游 sched/proxy fixup 再重测 sleeping owner，v35 尚未形成
  next_action: K Prateek 在 Peter 树验证锁方案；John 发上游 proxy fixup 系列后重测
contribution_opportunities:
- kind: testing
  description: 复现 torture_shuffle/set_cpus_allowed_ptr 路径 WARN 与 scheduling while
    atomic 并回帖最小 trace
- kind: review
  description: 核对 activate_blocked_waiter/proxy_set_task_cpu 与 affinity change 并发及
    rq_lock+TASK_ON_RQ_MIGRATING 覆盖
- kind: discussion
  description: 协助拆分上游 proxy fixup 与实验性 sleeping owner 的边界与发送顺序
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261125-005
- sched-20261126-011
- sched-20261202-002
- sched-20261203-002
- sched-20261210-001
- sched-20261211-005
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
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」，聚合 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等修复并加入初版 chain cycle 检测；K Prateek 评审 patch 03/04/05/07/08（patch 04 给 `Reviewed-by`），Zhan Xusheng 报 patch 14 wakelist 竞态，K Prateek 补充 owner UAF 分析。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：patch 08 与 patch 14 推进但均未闭环。John 同意尝试改用 `set_task_cpu()` 并报告完整 `set_task_cpu()` 在 sleeping owner 激活路径命中 `WARN_ON_ONCE`；K Prateek 建议 warning 条件加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan 论证 `guard(preempt)()` + `call_rcu()` 已保证 owner 生命周期。无 v35。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>：Peter Zijlstra 首次对 v34 多个补丁逐条表态——否定 patch 10（「Futex gets to ensure it never introduces a cycle」）、否定 patch 08 把 proxy move 记为 migration 并给出直接调用 `p->sched_class->migrate_task_rq(p, new_cpu)` 的改法、认为 patch 09 changelog 不清晰但 patch 本身可行、对 patch 05 给出 `cpumask_test_cpu(task_cpu(p), p->cpus_ptr)` 与 class change 路径 `resched_curr(rq)` 的修法；Mathieu 用自建 mutex/FIFO 测试验证 patch 05 修法（无修法 30 轮中 27 轮 stale blocked_donor，加修法 30/30 正常）；Andrea Righi 指出 patch 14 的 `ENQUEUE_WAKEUP` 与 `task_woken_scx()` 不配对会让 sched_ext `ddsp_deferred_locals` 悬挂。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>：John Stultz 回应 Peter 对 patch 07/09/10 的评审，撤回 patch 07/10，宣布 patch 09 将因「dropping the shortcuts」的内部 review 问题重写并 respin；loop 检测与 `EDEADLK` 路径留待 futex patches 重发再议。
- sched-20261212（今天）：**Peter Zijlstra 直接重写 v34 patch 14（sleeping owner 处理），认为原方案存在大量竞态并给出自己的实现**——把 `activate_blocked_waiters()` 移到 `ttwu_do_activate()`、在同一个 `rq->lock` 区段内先入队真实任务再排空并激活所有 waiter；`find_proxy_task()` 发现 sleeping owner 时用 `blocked_head`/`blocked_node`/`sleeping_owner` 把 waiter 挂到 owner 上；`ttwu()` 走无锁 `sleeping_owner` 读（`smp_rmb()`）加 `blocked_lock` 串行化，放弃在 `ttywu()` 里使用 `pi->lock`；`activate_blocked_waiters()` 改为栈式 DFS 并用 `get_task` guard 保护 owner 持锁期间的生命周期。补丁已推到 `queue.git/sched/proxy`，Peter 自述「it boots, it doesn't insta crash，但没怎么测，可能严重损坏」。**John Stultz 同日反馈新方案在他机器上开机崩溃**：首先命中 `ttwu_do_wakeup()` 中 `p->blocked_head` 非空的 `WARN_ON`，随后一连串 warning 后 crash；他怀疑需交换 `activate_blocked_waiters()` 中清 `blocked_head` 与取 `blocked_lock` 的顺序、应在 `activate_blocked_waiter(p)` 时持有 `p->blocked_lock`，并怀疑 sleeping owner 处于 `sched_delayed` 时 `on_rq` 语义被破坏，认为缺少 `pi_lock` 使问题更复杂，会继续排查；另称正整理一组针对上游 proxy 逻辑的近期 fix，打算发在 Peter 的 `sched/proxy` 分支上（不含本 sleeping owner enqueue patch），并询问是否应等节后再发以免给 Peter 在 7.5 收尾窗口增加负担。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-014-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261216-014</a>（今天）：John Stultz 报告在 7.4.0-rc6（PREEMPT full）+ sched/proxy 上仍大量出现 `kernel/sched/sched.h:1741` WARNING：从 `do_set_cpus_allowed+0xaf/0xc0`（CPU#47，torture_shuffle/443）开始，后续 `sched_change_begin`、`update_rq_clock`、`update_se`、`sched_change_end` 均在 `set_cpus_allowed_ptr()` 下调触发，并最终出现 `BUG: scheduling while atomic: lock_torture_wr/531/0x00000002`。John 表示先做一组针对 upstream/Peter 当前 sched/proxy 栈的 fixup，再叠加 Peter 版 sleeping owner 与 K Prateek fixup 排查。K Prateek Nayak 分析认为 `activate_blocked_waiter()` 中 `proxy_set_task_cpu()` 可能在 affinity change 中途改变状态，sched/proxy 下 `task_rq_lock()` 无法保证 `task_on_rq_queued()` 不变，需用 `rq_lock()` + `TASK_ON_RQ_MIGRATING` 保护，并表示会在 Peter 树上尝试。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。waiter 可形成树、中间节点可被唤醒，级联唤醒需要列表管理而避免真递归。此前确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 的 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。v33 预告要在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()`；v34 聚合多个正确性修复并加入初版 chain cycle 检测，但 12-10/12-11 的评审中 patch 07/10 被撤回、patch 09 待重写、patch 05/08 需按 Peter 的简化改法调整，而核心的 patch 14 sleeping owner 处理一直被认为特别难写。

今日的问题焦点是 Peter Zijlstra 对 patch 14 的直接重写：他判定 v34 原实现「a ton of races」，最突出的是 `activate_blocked_waiters()` 在真实任务还没入队前就被调用——阻塞的 waiter 可能先被选中（真实任务仍卡在 wake_list 上），于是又被放回 `blocked_waiters` 列表，等 `sched_ttwu_pending()` 到来时只会入队真实任务而不会再次检查 blocked waiters；另外 `activate_task()` 外层包装过宽，migration 等路径也会经过它；`activate_blocked_waiters()` 本应是栈式 DFS 却被写成 BFS 形式。Peter 的改法把排空 waiter 的动作放到真正激活任务的 `ttwu_do_activate()` 下、与真实任务处于同一个 `rq->lock` 区段，避免中间半完成状态；代价是此时已在 `rq->lock` 下、不能再拿 `pi->lock` 来关闭 `ttwu()` 竞态，于是改用无锁 `sleeping_owner` + `blocked_lock` 的方案，Peter 自己也承认「这仍是 lockless，我也不喜欢，但可能已是权衡下来最不坏的」。

### 2026-12-16 更新
v34 sleeping-owner 方案（Peter 重写版）在 John 机器上仍不稳定：除既有 boot crash/blocked_lock 问题外，本日暴露 `set_cpus_allowed_ptr()` 路径的 sched_change WARN 与 scheduling while atomic。John 计划先发上游 proxy fixup 系列，再重测实验性的 sleeping owner；K Prateek 提出并发状态与锁假设层面的根因假说。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）

v33（<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>）的 7/7 补丁在 `find_proxy_task()` 中处理 deactivated（sleeping）owner；作者预告下一版在 `proxy_set_task_cpu()` 下游调用 `sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()` 检查。v34 为 14 补丁系列（`1/14`…`14/14`），核心 patch 14 `Add deactivated (sleeping) owner handling to find_proxy_task()` 把 waiter 挂到 sleeping owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活，并增加 `blocked_lock`、waiter 树与链循环检测；patch 1–13 是 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup、cycle 检测等修复。12-10 的评审给出 patch 05 的 `cpumask_test_cpu()` 检查与 class change `resched_curr(rq)`、patch 08 改为直接调用 `migrate_task_rq()`、patch 10 否定；12-11 John 撤回 patch 07/10 并称 patch 09 将重写。

**今天 Peter 的重写方案（发布在 `queue.git/sched/proxy`，邮件中给出完整 diff）**：

- **新增任务字段**：`struct task_struct` 在 `CONFIG_SCHED_PROXY_EXEC` 下增加 `blocked_head`（该任务上的 blocked waiter 列表）、`blocked_node`（它挂在别人 `blocked_head` 上的节点）、`sleeping_owner`（其 `blocked_node` 所挂的 owner）；`init_task` 与 `copy_process()` 分别初始化。`DEFINE_GUARD(get_task, ...)` 用于持锁期间保 owner 存活。
- **只在 `ttwu_do_activate()` 触发排空**：新增 `ttwu_activate_task()`，在持有 `p->blocked_lock` 的情况下调用 `activate_task(rq, p, en_flags)`、`wakeup_preempt()`，随后调用 `activate_blocked_waiters(rq, p, wake_flags)`；`ttwu_do_activate()` 改调它。`activate_task()` 本身不再被包装，migration 等路径不再触发这部分逻辑；注释说明只有真正让 `!on_rq` 任务入队的 `ttwu_do_activate()` 才应影响这套机制（wake current 或已在 rq 上的任务不应该有 waiter）。
- **把 waiter 挂到 sleeping owner**：`find_proxy_task()` 在 `!owner->on_rq || owner->se.sched_delayed` 时，如果链中存在 `curr_in_chain` 仍走 `resched_idle`，否则在持 `p->blocked_lock` 与 `owner->blocked_lock` 下复查 owner 仍未入队后调用 `proxy_enqueue_on_owner(rq, owner, p)`：取 `owner`/`p` 引用、`WRITE_ONCE(p->sleeping_owner, owner)`、`list_add(&p->blocked_node, &owner->blocked_head)`、`proxy_resched_idle(rq)`，再 `block_task(rq, p, state, DEQUEUE_SPECIAL)`（避免任务被设为 `sched_delayed` 留在 rq 上）；之后 `find_proxy_task()` 返回 NULL 重新选任务。
- **唤醒时排空（DFS）**：`activate_blocked_waiters(rq, owner, wake_flags)` 在 `rq->lock` 下、`owner` 已 `on_rq` 后把 `owner->blocked_head` 挪到本地 `LIST_HEAD(stack)`，释放 owner 的 `blocked_lock` 后以栈式 DFS 逐个处理 waiter：`list_splice_tail_init(&p->blocked_head, &stack)`，`activate_blocked_waiter(rq, p, en_flags)`（必要时 `ENQUEUE_MIGRATED`、`psi_ttwu_dequeue()`、`proxy_set_task_cpu()`，修正 `nr_uninterruptible`，`activate_task()`、`wakeup_preempt()`），随后 `smp_wmb()` 后 `__proxy_remove_from_sleeping_owner(owner, p)`。`proxy_remove_from_sleeping_owner()` 用 `scoped_guard(get_task, owner)` + `owner->blocked_lock` 循环检查 `p->sleeping_owner`，避免释放正持有的锁。
- **无锁 `ttwu()` 侧同步**：`try_to_wake_up()` 在 `p->pi_lock` 下先 `smp_rmb()` 再读 `proxy_sleeping_owner(p)`，若有则 `proxy_remove_from_sleeping_owner()`；在 `ttwu_state_match()` 之后再读一次处理竞态，配合注释中的两段内存序图（`proxy_enqueue_on_owner`/`activate_blocked_waiter` 对 `ttwu()` 的 `STORE/LOAD` 配对），保证 `ttwu()` 要么看到 `sleeping_owner` 并撞上 `owner->blocked_lock`，要么看到 `p->on_rq` 并撞上 `rq->lock`。
- **不变量与清理**：`ttwu_do_wakeup()` 加 `lockdep_assert(list_empty(&p->blocked_head))` 与 `lockdep_assert(!p->sleeping_owner)`；`dequeue_block_task()`/`block_task()` 增加 `flags` 参数；`proxy_needs_return()`、`try_to_block_task()`、`proxy_deactivate()`、`sched_proxy_block_task()` 相应传 0 或 `DEQUEUE_SPECIAL`。

### 2026-12-16 更新
本日无新补丁代码。John 的处置计划：先整理并尽量发出只针对 upstream sched/proxy 栈的 fixup 系列，再在其上重 apply Peter 版 sleeping owner 与 K Prateek 的 fixup，确认是否由更早的栈引起。K Prateek 建议：sched/proxy 下不能用普通 `task_rq_lock()` 假设任务不会突然被排队，改用 `rq_lock()` + `TASK_ON_RQ_MIGRATING` 来抵御 `activate_blocked_waiter()`/`proxy_set_task_cpu()` 的并发状态变化（其 8 月补丁已有此做法）。

## 版本演进与当前进展
*current_version: v34（2026-12-02，<20261202035248.1210026-1-jstultz@google.com>）*。

- v34 系列 14 补丁持续实验性调整；12-11 撤回 07/10、09 待重写；12-12 Peter 重写 patch 14 并推 queue.git/sched/proxy。
- 2026-12-16（今天）：John 报告新 WARN/scheduling while atomic 堆栈并计划先发上游 fixup；K Prateek 提出 activate_blocked_waiter/proxy_set_task_cpu 与 task_rq_lock 假设冲突的分析；无 v35。

## Maintainer 意见与讨论焦点
- **John Stultz（作者）**：报告 `sched_change` 系列 WARN 与 `scheduling while atomic`，明确会在清理上游 proxy fixup 后再重测 sleeping owner，避免混淆早期栈问题。
- **K Prateek Nayak（社区评审）**：认为任何 sched/proxy 下的 `task_rq_lock()` 都不能保证 `task_on_rq_queued()` 不变，怀疑 `activate_blocked_waiter()` 的 `proxy_set_task_cpu()` 与 affinity change 并发是根因，建议 `rq_lock() + TASK_ON_RQ_MIGRATING`，并愿在 Peter 树上验证。
- **Peter Zijlstra**：本日未回复。
- 无 NAK；焦点转为 stability/锁与状态假设。

## 合入评估
*likelihood=low*。实验性 sleeping owner 方案仍存在稳定性和并发状态机问题，尚不具备上游合入条件。*blocking_issues*：① `set_cpus_allowed_ptr()` 路径 WARN（sched.h:1741）与 `scheduling while atomic` 未修；② `activate_blocked_waiter()`/`proxy_set_task_cpu()` 与 `task_rq_lock()` 对 sleeping task 不会被排队的假设可能冲突，需验证 `rq_lock()+TASK_ON_RQ_MIGRATING`；③ John 需先发上游 proxy fixup 并重测，v35 尚未形成。*next_action*：K Prateek 在 Peter 树验证锁方案；John 发上游 fixup 系列后重新叠加 sleeping owner 排查。

## 效果评估
本日无性能数据；John 提供了具体 WARN/BUG 堆栈（7.4.0-rc6-00363-gb1b449b4691f #95 PREEMPT(full)，QEMU Standard PC，CPU#47 torture_shuffle、lock_torture_wr），证明当前方案在 lock torture/affinity 变更下不稳定。

## 我可以参与的点
- **testing**：复现 `torture_shuffle` / `set_cpus_allowed_ptr()` 路径的 sched.h:1741 WARN 与 scheduling while atomic，缩小到最小 trace 回帖。
- **review**：核对 `activate_blocked_waiter()`/`proxy_set_task_cpu()` 与 affinity change 并发，验证 `rq_lock()+TASK_ON_RQ_MIGRATING` 是否足够覆盖。
- **discussion**：协助拆分上游 proxy fixup 与实验性 sleeping owner 的边界与发送顺序。

## 参考链接
- John Stultz WARN/crash 报告: https://lore.kernel.org/all/CANDhNCrGMFTVYgkCoug6w-4CHgWXj+OOT4Wi8_f6x8wy4Do_9A@mail.gmail.com/
- K Prateek Nayak 分析: https://lore.kernel.org/all/84c5299e-15c7-449e-93cc-6912a11c3151@amd.com/
- K Prateek 提及的 rq_lock/TASK_ON_RQ_MIGRATING 旧帖: https://lore.kernel.org/all/20260826062901.2137-1-kprateek.nayak@amd.com/
- v34 thread root: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
