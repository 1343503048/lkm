---
id: sched-20261215-005
date: '2026-12-15'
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
    内 DFS 激活）并推 queue.git/sched/proxy；12-15 K Prateek 给出修正 diff
  review_outcome: Peter 认为原方案竞态多并亲自重写；John 报重写版开机 crash；K Prateek 定位 activate_blocked_waiters
    过早释放 blocked_lock 并贴修正 diff（smp_mb/list_empty/proxy_enqueue_on_owner 序）；无 v35
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Peter 重写版 patch 14 在 John 机器上开机 ttwu_do_wakeup blocked_head 非空 WARN + crash，在
    K Prateek 机器上 list corruption + NPD
  - activate_blocked_waiters() 持锁/摘链与 ttwu() 并发是主根因，K Prateek 修正 diff 待审
  - proxy_needs_return() fast-path 内存序方案待 Peter 在不加锁 vs 加锁间裁决
  - ttwu_runnable() 路径缺 activate_blocked_waiters() 的处理待确认
  - 512 CPU ww selftest hang、压测不充分
  - patch 07/10 已撤回、patch 09 待重写、v35 未出
  next_action: Peter/John 审阅并合并 K Prateek 的 queue.git/sched/proxy 修正 diff，确认 proxy_needs_return
    锁方案与 ttwu_runnable 路径，跑 512 CPU 与 ww_mutex/sched-messaging 压测后整理 v35
contribution_opportunities:
- kind: testing
  description: 复现 ttwu 与 activate_blocked_waiters 并发的 list corruption/NPD（ww_mutex
    selftest、maxcpus=8 与 512 CPU），验证 K Prateek diff 并回帖 512 CPU hang trace
- kind: review
  description: 审阅 K Prateek diff 的锁序/锁生命周期、active_donors 列表及 proxy_enqueue_on_owner
    的 smp_mb/READ_ONCE 序
- kind: review
  description: 检查 ttwu_runnable()->ttwu_do_wakeup 路径的 activate_blocked_waiters 调用点与
    proxy_needs_return fast-path 锁方案
- kind: discussion
  description: 推动把实验性 sleeping owner(patch 14) 与上游 proxy fix 系列解耦，讨论发送时机并请 Peter 对
    fast-path 锁方案拍板
generated_at: '2026-12-15T23:59:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>：Peter Zijlstra 首次对 v34 多个补丁逐条表态——否定 patch 10（「Futex gets to ensure it never introduces a cycle」）、否定 patch 08 把 proxy move 记为 migration 并给出直接调用 `p->sched_class->migrate_task_rq(p, new_cpu)` 的改法、认为 patch 09 changelog 不清晰但 patch 本身可行、对 patch 05 给出 `cpumask_test_cpu(task_cpu(p), p->cpus_ptr)` 与 class change 路径 `resched_curr(rq)` 的修法。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>：John Stultz 回应 Peter 对 patch 07/09/10 的评审，撤回 patch 07/10，宣布 patch 09 将因「dropping the shortcuts」的内部 review 问题重写并 respin；loop 检测与 `EDEADLK` 路径留待 futex patches 重发再议。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>：**Peter Zijlstra 直接重写 v34 patch 14（sleeping owner 处理）**——把 `activate_blocked_waiters()` 移到 `ttwu_do_activate()`、在同一 `rq->lock` 区段内先入队真实任务再排空并激活所有 waiter；用 `blocked_head`/`blocked_node`/`sleeping_owner` 与无锁方案；John 报告该方案在其机器上开机 crash（`ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN 后 crash），K Prateek 也给出分析 diff；下周继续排查。
- sched-20261215（今天）：**两位测试者继续确认 Peter 重写版 patch 14 仍未修好**：John Stultz 报告开机 `ttwu_do_wakeup()` 因 `p->blocked_head` 非空命中 WARN_ON 并随后 crash；**K Prateek Nayak 报告 list corruption 警告与空指针 crash**，并用 ww_mutex selftest 定位到 `activate_blocked_waiters()` 把 `owner->blocked_head` splice 后过早释放 `owner->blocked_lock`（`ttwu()` 并发持 `p->sleeping_owner->blocked_lock` 摘链导致 stack list 损坏），贴出完整修正 diff（重写 `activate_blocked_waiters()` 的 owner 遍历与锁生命周期，加 `smp_mb()`/`list_empty()` 序保护 `proxy_needs_return()` 与 `proxy_enqueue_on_owner()`），在 ww-mutex selftest 与 sched-messaging 上“测试了一些”；同时坦承 512 CPU 系统上 ww (die) mutex selftest 会 hang，maxcpus=8 才能跑完。本日缓存无 Peter/John 的新回复、无 v35。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>、<a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>、<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）

Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。waiter 可形成树、中间节点可被唤醒，级联唤醒需要列表管理而避免真递归。此前确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 的 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠；单 CPU 6.18 上还有 signal 导致 `TASK_RUNNING + blocked_on` 与锁被抢两个唤醒 no-op 路径。

12-12 Peter Zijlstra 判定 v34 原 patch 14 实现存在大量竞态并直接重写：把 `activate_blocked_waiters()` 移到真正激活任务的 `ttwu_do_activate()` 下、与真实任务处于同一个 `rq->lock` 区段，用锁less `sleeping_owner` + `blocked_lock` 关闭 `ttwu()` 竞态。但当天 John 即报告该重写在其机器上开机 crash；12-14 K Prateek 给出第一个分析 diff（提到 `ttwu_runnable()`→`ttwu_do_wakeup()` 路径没有 `activate_blocked_waiters()` 等），今天两人确认问题仍未解决并给出新的定位与修正 diff。

今天（12-15）的核心问题：**`activate_blocked_waiters()` 中 `owner->blocked_head` 被 splice 到本地 `stack` 后立刻释放 `owner->blocked_lock`**（代码注释声称「no further sleepers will be enqueued」），但 `ttwu()` 仍可能持 `p->sleeping_owner->blocked_lock` 并发地从 `blocked_head` 摘除 `p->blocked_node`，于是 `stack` 链表被并发修改，出现 list corruption 与随后的空指针 crash；同时 `proxy_needs_return()` 的快速路径在 `list_empty(&p->blocked_head)` 检查与 `ttwu_runnable()` 清 `p->se.sched_delayed` 之间缺乏内存序，且 `proxy_enqueue_on_owner()` 未处理 owner 已被并发置回 `on_rq && !sched_delayed` 的窗口。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> 至 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）v34 为 14 补丁系列，核心 patch 14 `sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()` 在 `find_proxy_task()` 发现 owner deactivated/sched_delayed 时把 waiter 挂到 owner 的 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同一 rq 重新激活。Peter 12-12 的重写（发布在 `queue.git/sched/proxy`，邮件中给出完整 diff）：

- 新增 `struct task_struct` 字段 `blocked_head`（该任务上的 blocked waiter 列表）、`blocked_node`（挂在别人 `blocked_head` 上的节点）、`sleeping_owner`（其 `blocked_node` 所挂的 owner）；`init_task` 与 `copy_process()` 初始化。
- 只在 `ttwu_do_activate()` 触发排空：新增 `ttwu_activate_task()`，在持 `p->blocked_lock` 时调用 `activate_task(rq, p, en_flags)`、`wakeup_preempt()`，再调用 `activate_blocked_waiters(rq, p, wake_flags)`；`ttwu_do_activate()` 改调它，`activate_task()` 不被包装，migration 等路径不再触发。
- `find_proxy_task()` 在 `!owner->on_rq || owner->se.sched_delayed` 时调用 `proxy_enqueue_on_owner(rq, owner, p)`：取引用、`WRITE_ONCE(p->sleeping_owner, owner)`、`list_add(&p->blocked_node, &owner->blocked_head)`、`proxy_resched_idle(rq)`，再 `block_task(rq, p, state, DEQUEUE_SPECIAL)`。
- 唤醒时 `activate_blocked_waiters(rq, owner, wake_flags)` 在 `rq->lock` 下、owner 已 `on_rq` 后把 `owner->blocked_head` 挪到本地 `LIST_HEAD(stack)`，释放 `owner->blocked_lock` 后以栈式 DFS 遍历并激活 waiter。

**今天 K Prateek Nayak 的修正 diff（基于 `queue:sched/proxy` commit `0aabd2a8cd2f`，针对 Peter 重写版）**：

1. `activate_blocked_waiters()`：不再一次性 `list_splice_tail_init(&owner->blocked_head, &stack)` 后立刻释放 `owner->blocked_lock`；改为按 owner 逐个处理（`current_owner = owner; do { ... }`），在持有当前 owner `blocked_lock` 的情况下遍历并激活挂在其上的 waiter；当 waiter 的 `sleeping_owner` 中途变化（`if (owner != p->sleeping_owner) continue;`）时跳过该子链；把子链拼到 `active_donors` 而不是提前释放锁。注释解释：`ttwu()` 可以持 `p->sleeping_owner->blocked_lock` 把 donor 从它所在链表中摘除，因此在所有挂在 `current_owner` 上的任务被激活并清掉 `->sleeping_owner` 之前释放 `blocked_lock` 不安全；激活后并发 `ttwu()` 会看到 `p->on_rq = 1` 而停在 `ttwu_runnable()`。
2. `proxy_needs_return()`：在 `task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p) && cpumask_test_cpu(...)` 的快速返回处增加 `smp_mb()` 与 `list_empty(&p->blocked_head)` 检查，若 `blocked_head` 非空则标记 `wakeup_local = true`，之后在 `p->blocked_lock` 临界区中若 `task_current(rq, p) || wakeup_local` 时调用 `activate_blocked_waiters(rq, p, 0)` 再返回 false；使 `ttwu_runnable()` 清掉 `sched_delayed` 后仍能被正确排空。
3. `proxy_enqueue_on_owner()`：在 `list_add` 与 `proxy_resched_idle()` 后加 `smp_mb()`，若 `READ_ONCE(owner->on_rq) && !READ_ONCE(owner->se.sched_delayed)`（owner 已被并发唤醒入队），则 `WRITE_ONCE(p->sleeping_owner, NULL)`、`list_del_init(&p->blocked_node)` 并返回，避免 waiter 留在已入队 owner 的列表上。
4. K Prateek 在来信中还指出另一个可选方向：把 `proxy_needs_return()` 的早返回整体放进 `p->blocked_lock` 临界区（依赖 `smp_mb()` + 无锁 `list_empty()` 的二选一），并请 Peter 在「fast-path 不加锁」与「加锁」之间表态。

John Stultz 今日报告的失败现场（来自 12-14 的回复，今天转述）：开机 3.76s 即出现 `list_add corruption. next->prev should be prev (ffff88810cf4d250), but was ffff888108bf5260. (next=ffff88810815af20)`，`WARNING: lib/list_debug.c:29 at __list_add_valid_or_report`，调用栈 `__schedule` → `proxy_enqueue_on_owner`（`kernel/sched/core.c:7370`）→ `find_proxy_task`（`core.c:7502`）→ `__schedule`（`core.c:7745`），workqueue 为 `test-ww_mutex stress_inorder_work`，随后空指针 crash；John 早期还提到先命中 `ttwu_do_wakeup()` 中 `p->blocked_head` 非空的 `WARN_ON`。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`；后续 12-12 的 Peter 重写版与 12-15 K Prateek 的修正 diff 均发布在 `queue.git/sched/proxy`，未形成新的邮件版本号）*。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：RFC v1 8 补丁（1/8）提出 owner boost 唤醒缺陷。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John 预告 v34 的 `migrate_task_rq()` 与 `migrate_task_rq_dl()` 方向。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：v34（14 补丁）发出，K Prateek 评审 03/04/05/07/08、Zhan 报 patch 14 竞态（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>）。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：John 尝试 `set_task_cpu()` 命中 WARN；K Prateek 提修法；无 v35。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>：Peter 否定 patch 10/08 并给出 05/09 意见；<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a> John 撤回 07/10、09 将重写。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>：Peter 直接重写 patch 14 并 push 到 `queue.git/sched/proxy`；John 报开机 crash。
- **sched-20261215（今天）**：John Stultz 转述/确认 Peter 重写版开机 WARN + crash；K Prateek Nayak 报告 12-14 深夜在 ww_mutex selftest 下观察到 list corruption 与 NPD，并定位 `activate_blocked_waiters()` 提前释放 `blocked_lock` 的根因，贴出修正 diff（`activate_blocked_waiters()` 按 owner 持锁遍历、`proxy_needs_return()` 的 `smp_mb()`+`list_empty()` 与 `activate_blocked_waiters()` 调用、`proxy_enqueue_on_owner()` 的并发入队窗口）。K Prateek 注明在 ww-mutex selftest 与 sched-messaging 上“测了一些”，512 CPU 系统 ww selftest 会 hang、maxcpus=8 可跑完，并称若再发现问题会继续更新线程。无 Peter/John 对新 diff 的确认，无 v35。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：12-12 已明确判断 v34 原 patch 14 有大量竞态、亲自重写并给出了无锁 `sleeping_owner` + `blocked_lock` 的替代实现：把 `activate_blocked_waiters()` 移到 `ttwu_do_activate()`、在同一 `rq->lock` 区段内先入队真实任务再排空并激活所有 waiter，新增 `blocked_head`/`blocked_node`/`sleeping_owner` 字段与 `proxy_enqueue_on_owner()` 路径（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）；本日缓存无 Peter 对 John/K Prateek 崩溃报告或修正 diff 的回复，其 12-12 重写版目前被两位测试者证明仍有 list corruption/crash。
- **K Prateek Nayak（外部评审者/测试者）**：给出根因分析（`activate_blocked_waiters()` splice 后过早丢 `blocked_lock`，`ttwu()` 持单个 `p->sleeping_owner->blocked_lock` 并发摘链）与完整修正 diff；并对 fast-path 无锁 `smp_mb()+list_empty()` 与整体加锁两种实现请 Peter 表态；坦承测试不充分（512 CPU ww selftest hang、maxcpus=8 可跑完，sched-messaging 通过），希望 John 不介意其更新线程。
- **John Stultz（作者）**：感谢 Prateek 节日期间测试，报告 Peter 重写版在其机器上仍 crash（先 `ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN，随后 NPD/list corruption），并贴出完整 trace；本日无对修正 diff 的正向确认。
- **争议与未解决点**：① Peter 重写版 `activate_blocked_waiters()` 的 `blocked_lock` 生命周期与 `ttwu()` 并发摘链是当前最明确的根因，K Prateek 的 diff 尚未被 Peter/John 确认；② `proxy_needs_return()` fast-path 是否保留 `smp_mb()`+无锁 `list_empty()` 或改为拿 `p->blocked_lock` 待 Peter 裁决；③ `ttwu_runnable()` 路径下 sleeping owner 的 waiter 如何激活（K Prateek 12-14 曾指出 `ttwu_runnable()` 的 delayed task 没有走 `activate_blocked_waiters()`）；④ 512 CPU 系统 ww selftest hang、完整压测未完成；⑤ 除 patch 14 外 patch 07/10 已撤回、patch 09 待重写、v35 未出。

## 合入评估

*likelihood=low*。核心难点 patch 14 的 sleeping owner 处理在 Peter 亲自重写后仍连续两天被两位测试者报告 boot crash / list corruption / NPD；虽然今天 K Prateek 的 diff 给出了有说服力的根因和修法，但尚未被 Peter 审阅确认、测试覆盖有限，且系列还缺 patch 07/10/09 的整理与 v35。

*blocking_issues*：① Peter 重写版 patch 14 在 John 机器上开机 `ttwu_do_wakeup()` blocked_head 非空 WARN + crash，在 K Prateek 机器上 list corruption + NPD；② `activate_blocked_waiters()` 持锁/摘链与 `ttwu()` 的并发是主根因，K Prateek 的修正 diff 待审；③ `proxy_needs_return()` 快速路径内存序方案待 Peter 在「fast-path 不加锁」与「加锁」间裁决；④ `ttwu_runnable()` 路径缺 `activate_blocked_waiters()` 的处理待确认；⑤ 512 CPU 系统 ww selftest hang、压测不充分；⑥ patch 07/10 已撤回、patch 09 待重写、完整系列尚未形成 v35；⑦ 节前/节后发送时机（John 未定）。*next_action*：Peter 与 John 在 `queue.git/sched/proxy` 上审阅并合并 K Prateek 的修正 diff，确认 `proxy_needs_return()` 锁方案与 `ttwu_runnable()` 路径，补全 smp 内存序/锁注释后跑 512 CPU 与 ww_mutex/sched-messaging 压测；再整理 v35。

## 效果评估

本日无性能数据；失败症状数据（均来自邮件）：John 的启动 trace 显示 3.76s 时 `list_add corruption`（`next->prev` 值为 `ffff888108bf5260` 而应为 `ffff88810cf4d250`），调用栈在 `__schedule → proxy_enqueue_on_owner (core.c:7370) → find_proxy_task (core.c:7502)`，随后空指针 crash；K Prateek 自述 ww_mutex selftest 在 512 CPU 系统 hang、`maxcpus=8` 时能完成，并称「I've considered not-crashing as a success criteria for the fully online system」——说明修复目前只达到「不崩」的弱验证，性能与正确性均无量化数据。

## 我可以参与的点

- **testing**：复现 K Prateek 指出的 `ttwu()` 与 `activate_blocked_waiters()` 并发（ww_mutex selftest、maxcpus=8 与 512 CPU 配置），验证其修正 diff 是否消除 list corruption/NPD，并把 512 CPU hang 的最小 trace 回帖。
- **review**：审阅 K Prateek diff 的锁顺序与锁生命周期（`activate_blocked_waiters()` 持 `current_owner->blocked_lock` 期间激活 waiter 是否可能反向等待 `p->blocked_lock`/`rq->lock`，`active_donors` 列表的正确性），以及 `proxy_enqueue_on_owner()` 中 `smp_mb()` 与 `READ_ONCE(owner->se.sched_delayed)` 是否足以覆盖 `ttwu_do_activate()` 路径。
- **review**：检查 `ttwu_runnable()` → `ttwu_do_wakeup()` 路径下 delayed sleeping owner 的 `activate_blocked_waiters()` 调用点是否齐全（K Prateek 12-14 的疑问），以及 `proxy_needs_return()` 取 `blocked_lock` 与不取锁两方案的 fast-path 成本。
- **discussion**：在列表推动把「实验性 sleeping owner（patch 14）」与「上游 proxy fix 系列」解耦，讨论 John 提出的节假日发送时机；请 Peter 对 fast-path 锁方案拍板。

## 参考链接

- v34 cover（旧）: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 14 线程: https://lore.kernel.org/all/20261202035248.1210026-15-jstultz@google.com/
- Peter 12-12 的重写（旧）: https://lore.kernel.org/all/20261211163400.GF2668804@noisy.programming.kicks-ass.net/
- John 报告 Peter 重写版开机 crash（今天）: https://lore.kernel.org/all/CANDhNCrZnA93dMCxNb0auqaH=HpO9UUzXjEYgNQWLjD=qZ0Afw@mail.gmail.com/
- K Prateek 的修正 diff（今天）: https://lore.kernel.org/all/b615e46e-ba9c-475e-9283-4e55f9bab98b@amd.com/
- 12-14 K Prateek 的分析（被引用）: https://lore.kernel.org/all/525e8e49-f74d-42db-ad43-96fd13c146bf@amd.com/
- tip-bot commit / stable backport: 未获取到
