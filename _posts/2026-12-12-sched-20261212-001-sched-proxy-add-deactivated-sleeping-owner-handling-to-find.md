---
id: sched-20261212-001
date: '2026-12-12'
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
  review_outcome: Peter 认为原方案竞态多并亲自重写；John 报告新方案开机 crash 并指出 blocked_lock 顺序与 sched_delayed
    语义问题，下周继续排查
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Peter 重写的 patch 14 在 John 机器上开机 crash（ttwu_do_wakeup() blocked_head 非空 WARN 后
    crash）
  - activate_blocked_waiters() 清 blocked_head 与取 blocked_lock 顺序、activate_blocked_waiter()
    是否应持 p->blocked_lock 待确认
  - sleeping owner 处于 sched_delayed 时 on_rq 语义与无锁 ttwu 检查的配合未验证
  - patch 07/10 已撤回、patch 09 待重写、patch 08/05 改法未形成 v35
  - 完整系列 PELT/nr_iowait/性能回归/chain migration 等未决
  next_action: Peter/John 在 queue.git/sched/proxy 上修复 boot crash（重新验证 sleeping_owner、调整
    blocked_lock 顺序、处理 sched_delayed owner）并跑压测；整理 v35；决定 John 上游 proxy fix 系列的发送时机
contribution_opportunities:
- kind: testing
  description: 复现新方案开机时 ttwu_do_wakeup() blocked_head 非空 WARN/crash，定位 blocked_lock
    顺序、sched_delayed on_rq 或 p->blocked_lock 缺失根因并回帖最小 trace
- kind: review
  description: 核对 try_to_wake_up() 两次 sleeping_owner 读取的 smp_rmb 内存序与 proxy_remove_from_sleeping_owner()
    的 get/put 生命周期
- kind: review
  description: 检查 activate_blocked_waiters() 摘链后释放 blocked_lock 期间是否仍可能被 proxy_enqueue_on_owner()
    挂 waiter
- kind: discussion
  description: 在列表回应 John 关于节前/节后发送上游 proxy fix 系列的时机问题，建议与实验性 sleeping owner 解耦
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261125-005
- sched-20261126-011
- sched-20261202-002
- sched-20261203-002
- sched-20261210-001
- sched-20261211-005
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

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。waiter 可形成树、中间节点可被唤醒，级联唤醒需要列表管理而避免真递归。此前确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 的 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。v33 预告要在 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()`；v34 聚合多个正确性修复并加入初版 chain cycle 检测，但 12-10/12-11 的评审中 patch 07/10 被撤回、patch 09 待重写、patch 05/08 需按 Peter 的简化改法调整，而核心的 patch 14 sleeping owner 处理一直被认为特别难写。

今日的问题焦点是 Peter Zijlstra 对 patch 14 的直接重写：他判定 v34 原实现「a ton of races」，最突出的是 `activate_blocked_waiters()` 在真实任务还没入队前就被调用——阻塞的 waiter 可能先被选中（真实任务仍卡在 wake_list 上），于是又被放回 `blocked_waiters` 列表，等 `sched_ttwu_pending()` 到来时只会入队真实任务而不会再次检查 blocked waiters；另外 `activate_task()` 外层包装过宽，migration 等路径也会经过它；`activate_blocked_waiters()` 本应是栈式 DFS 却被写成 BFS 形式。Peter 的改法把排空 waiter 的动作放到真正激活任务的 `ttwu_do_activate()` 下、与真实任务处于同一个 `rq->lock` 区段，避免中间半完成状态；代价是此时已在 `rq->lock` 下、不能再拿 `pi->lock` 来关闭 `ttwu()` 竞态，于是改用无锁 `sleeping_owner` + `blocked_lock` 的方案，Peter 自己也承认「这仍是 lockless，我也不喜欢，但可能已是权衡下来最不坏的」。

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

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁；今日 Peter 在 `queue.git/sched/proxy` 推送的是基于 v34 patch 14 的重写版，尚未形成正式 v35）*。

- v33（2026-10-23，7 补丁）→ v34（2026-12-02，14 补丁）：多轮 review 与 fixup 聚合（K Prateek 评审 03/04/05/07/08 并给 patch 04 Reviewed-by，Zhan 报 patch 14 wakelist 竞态，K Prateek 补 owner UAF 分析，John 同意尝试 set_task_cpu() 并报告 WARN_ON_ONCE，Zhan 论证 guard(preempt)+call_rcu 保护 owner 生命周期）。
- 2026-12-10：Peter Zijlstra 对 v34 多补丁给出方向性评审（patch 05/08/09/10）；Mathieu/Andrea 给出测试与 sched_ext 侧意见（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>）。
- 2026-12-11：John 撤回 patch 07/10，patch 09 待重写；loop 处理留待 futex patches（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）。
- **2026-12-12（今天）**：Peter Zijlstra 重写 patch 14 并在同线程（回复 v34 patch 14）发出完整 diff，随后补充两点自我审视：① 发信时立刻意识到 `activate_blocked_waiter()` 可能需要重新验证 `p->sleeping_owner()`（任务可能被「偷走」）；② 回应 Zhan 的「同样发现」时强调他尽力保证先入队真实任务、再在同一 `rq->lock` 区段入队所有 waiter，但「Not sure how well I succeeded, but it boots」。John 当天两次回复：先表示原 `activate_blocked_waiters()` 从 `sched_ttwu_pending()` 调用是自己之前被 Peter 否掉后删掉的、承认这打开了窗口，随后报告新方案在他机器上**开机即崩溃**（先在 `ttwu_do_wakeup()` 命中 `p->blocked_head` 非空的 `WARN_ON`，之后更多 warning 直至 crash）；中午第二次回复给出更细的怀疑点：应交换 `activate_blocked_waiters()` 中清 `blocked_head` 与取锁的顺序（否则清掉后别的 CPU 的 `proxy_enqueue_on_owner()` 可能插进来），应在调用 `activate_blocked_waiter(p)` 时持有 `p->blocked_lock`，以及 sleeping owner 处于 `sched_delayed` 时 `on_rq` 语义被破坏；他怀疑缺 `pi_lock` 让问题更难查，下周继续，并提到正在整理一组针对上游 proxy 逻辑的 fix，可能发在 Peter 的 `sched/proxy` 分支之上（不含本 patch），同时询问是否应等节后再发。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：今天亲自重写 patch 14，明确列出原方案的三个问题——`activate_blocked_waiters()` 先于真实任务入队导致 waiter 先被选中并再次进入 `blocked_waiters`、`sched_ttwu_pending()` 不会再次检查 blocked waiters；`activate_task()` 包装过宽（migration 不应影响）；`activate_blocked_waiters()` 应为栈式 DFS。他选择了把排空移进 `ttwu_do_activate()`（在 `rq->lock` 下），并坦承因此不能用 `pi->lock` 关 ttwu 竞态、改用无锁 `sleeping_owner` + `blocked_lock` 是「least worst」；同时强调「I think there's a ton of races」，自述只 boot 过、没怎么测，「might be horribly broken」，并把代码推到 `queue.git/sched/proxy`。补充邮件中他意识到 `activate_blocked_waiter()` 需重新验证 `p->sleeping_owner()`，并确认他与 Zhan 看到了同一个问题。
- **John Stultz（作者）**：接受 Peter 指出的窗口与 DFS 建议（承认是自己之前删掉 `sched_ttwu_pending()` 调用导致），并感谢 Peter 花时间重写；但报告新代码在自己的机器上**启动即崩溃**（`ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN 后 crash），提出需交换清 `blocked_head` 与取 `blocked_lock` 的顺序、应在 `activate_blocked_waiter()` 时持 `p->blocked_lock`、怀疑 sleeping owner 为 `sched_delayed` 时 `on_rq` 语义不成立、认为没有 `pi_lock` 让同步更复杂。另询问是否等节后再发他整理的上游 proxy fix 系列，以免增加 Peter 在 for-7.5 收尾窗口的负担。
- **Zhan Xusheng（社区测试者）**：与 Peter 发现同一问题（其消息在 Peter 12-12 00:37 回复中被引用，本日缓存中未含原文）。
- **Mathieu Desnoyers / Andrea Righi / K Prateek Nayak**：今日缓存未见新发言；12-10 的测试（patch 05 修法 30/30 轮正确）与 sched_ext `ddsp_deferred_locals` 问题仍是既有关切。
- 无 NAK，但核心 patch 14 由维护者亲自改写且新实现尚未跑通，讨论焦点已从「是否这样设计」转为「Peter 的 lockless 方案如何修掉 boot crash 与 `blocked_lock`/`sched_delayed` 的竞态」。

## 合入评估

*likelihood=low*。虽然 Peter Zijlstra 亲自介入重写 patch 14、方向（真实任务与 waiter 在同一 `rq->lock` 区段入队、DFS 激活、blocked_head/sleeping_owner）已由维护者给出，但新实现**在 John 的机器上开机即 crash**，Peter 自述存在大量竞态、未做实质测试、「might be horribly broken」；且 patch 07/10 已被撤回、patch 09 待重写、patch 08 的 trace/migration 语义与 patch 05 的 class-change 修复尚未形成新版本。整个 sleeping owner handling 仍是 RFC 阶段的实验性功能，短期不具备合入条件。*blocking_issues*：① 新方案 boot crash（`ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN 及后续 crash）未解决；② `activate_blocked_waiters()` 中清 `blocked_head`/取锁顺序与 `p->blocked_lock` 持有规则待确认（John 两次指出）；③ sleeping owner 为 `sched_delayed` 时 `on_rq` 语义与无锁 `ttwu()` 检查的配合需验证；④ patch 07/10 撤回、patch 09 重写、patch 08 改法未合并成 v35；⑤ 完整系列自列的 PELT、nr_iowait、性能回归复评、chain migration 验证等未决。*next_action*：Peter/John 先在 `queue.git/sched/proxy` 上解决 boot crash（重新验证 `sleeping_owner`、调整 `blocked_lock` 顺序、处理 `sched_delayed` owner），跑通 mutex/FIFO 压测与 lockdep/KASAN；确认后整理 v35，并决定 John 的上游 proxy fix 系列是否在节前/节后发出。

## 效果评估

本日无性能数据。Peter 自述新方案「it boots, it doesn't insta crash」但基本没测；John 的实测结果是启动时在 `ttwu_do_wakeup()` 命中 `p->blocked_head` 非空 WARN 后 crash。此前唯一定量数据仍来自 12-02/12-03 记录：Zhan Xusheng 的 QEMU 测试（20s、1 个 kthread 持锁睡 1 jiffy、6 个 SCHED_FIFO kthread 竞争同一 mutex，3 次运行）在 v34 上计数 4 CPU 221/229/216、2 CPU 141/140/154，加 test-only `TASK_WAKING` 提前跳过后为 4 CPU 3/0/0、2 CPU 0/0/0；12-10 Mathieu 的自建 mutex/FIFO 测试中无 patch 05 修法 30 轮有 27 轮触发 stale blocked_donor，加修法后 30/30 轮正确。以上都不是今日新方案的数据；今日 John 对新方案的崩溃报告属实际观察，Peter 的「boot 正常」属主观判断，未见系统测试。

## 我可以参与的点

- **testing**：按 John 的崩溃路径复现新方案开机时 `ttwu_do_wakeup()` 的 `lockdep_assert(list_empty(&p->blocked_head))` / `WARN_ON`（见其「blocked_head isn't empty」描述），在 QEMU 多 CPU 上跑 `proxy` 配置的启动循环，定位是 `activate_blocked_waiters()` 清 `blocked_head` 顺序、`p->blocked_lock` 缺失，还是 `sched_delayed` owner 的 `on_rq` 语义导致；把最小 trace/log 回帖。
- **review**：重点审阅 `try_to_wake_up()` 中两次 `proxy_sleeping_owner()` 读取与 `smp_rmb()` 的内存序配对是否真的覆盖 `proxy_enqueue_on_owner()` 与 `activate_blocked_waiter()` 的所有交错，以及 `proxy_remove_from_sleeping_owner()` 中 `scoped_guard(get_task, owner)` 的 put/ref 生命周期是否会在 owner 成为最后引用时出现锁释放问题。
- **review**：核对 `activate_blocked_waiters()` 从 owner 的 `blocked_list` 摘除后释放 `blocked_lock`、再递归处理子节点时，`proxy_enqueue_on_owner()` 是否确实无法再往已 `on_rq` 的 owner 上挂新 waiter（尤其是 owner 为 `sched_delayed` 场景）。
- **discussion**：在列表回应 John 关于节前/节后发出上游 proxy fix 系列的时机问题，帮助判断是否值得把已经稳定的 fix 与这个实验性 sleeping owner 重写解耦收取。

## 参考链接

- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 14（被回复）: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- Peter Zijlstra 重写 patch 14（今天）: https://lore.kernel.org/all/20261211163400.GF2668804@noisy.programming.kicks-ass.net/
- Peter 补充需重新验证 sleeping_owner（今天）: https://lore.kernel.org/all/20261211163518.GT2669272@noisy.programming.kicks-ass.net/
- Peter 回应 Zhan「同样发现」（今天）: https://lore.kernel.org/all/20261211163712.GG2668804@noisy.programming.kicks-ass.net/
- John 承认窗口并报告 boot crash（今天）: https://lore.kernel.org/all/CANDhNCrcruBpooqLgvdQgisZzcqy-+QSEWBQtJv1=fu75a4Q_g@mail.gmail.com/
- John 进一步分析 blocked_lock / sched_delayed（今天）: https://lore.kernel.org/all/CANDhNCqXDD3XeQdBX+rH5B7vMiBL4VOiwwpdg4SWBcwy1YV6Qg@mail.gmail.com/
- 此前 Peter 对 v34 的评审线索（12-10 文章引用）: https://lore.kernel.org/all/20261211163400.GF2668804@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
