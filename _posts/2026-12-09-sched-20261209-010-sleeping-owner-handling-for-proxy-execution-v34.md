---
id: sched-20261209-010
date: '2026-12-09'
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
  summary: 7 补丁：find_proxy_task() 处理 sleeping owner，作者预告 migrate_task_rq() 调用与 migrate_task_rq_dl()
    放宽
  review_outcome: K Prateek/Nayak/Tejun 多轮 review；1/7 获 Tejun Tested-by
- version: v34
  msgid: <20261202035248.1210026-1-jstultz@google.com>
  date: '2026-12-02'
  summary: 14 补丁：Sleeping Owner Handling + PSI/RT-DL/blocked_donor/migrate_task_rq/core-sched/DEACTIVATE_SPECIAL/RCU
    修复与 cycle 检测
  review_outcome: K Prateek 多 patch review、Zhan 报 patch 14 竞态；12-03 patch 08/14 推进未闭环；12-09
    Kayra 给 patch 01 R-b，Peter 质疑 patch 05/07 并给出 task_in_donor_chain diff 方向
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 质疑 patch 05/07 方向：需从根因（affinity、futex 死锁分析、scx_prepare_setscheduler 移除）处理
  - patch 08 WARN_ON_ONCE/trace 语义与 patch 14 wakelist/owner UAF 未闭环
  - 仍处 RFC 阶段，无 v35
  - PELT、nr_iowait、性能回归复评、chain migration 等未决
  next_action: John/Mathieu 按今日意见整理 v35，明确 patch 05/07 去留与根因改动，并继续等待 Kayra/Peter/Tejun
    等评审
contribution_opportunities:
- kind: testing
  description: 复跑三/四任务链场景（affinity 迁移 + 信号 + 第四 waiter），验证跨 rq blocked_donor 与潜在 UAF
- kind: review
  description: 审阅 Peter 提出的 task_in_donor_chain() 在 affine_move_task()/proxy_needs_return()
    的替换语义与覆盖范围
- kind: discussion
  description: 参与 patch 07 futex 死锁分析，梳理需在 block 点构造性禁止的路径，帮助 patch 05 从根因收敛
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 7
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

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（以 donor 调度上下文运行）unlock 唤醒 donor 时，`ttwu_runnable()` 的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较而不重调度，owner 继续占用 FIFO 99 等高优先级上下文；Ramin Moussavi 给出单 CPU 硬件复现（FIFO 任务延迟 51ms 级）与三处 6.18.y 原型，实测降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁（不再因 `p->is_blocked && !task_on_rq_migrating(p)` 提前 bail out），部分回应 Andrea 与 Juri/K Prateek 的关切。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：**John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」**。主功能仍是 sleeping owner 处理，同时聚合 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、TASK_DEAD 不重新激活、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等修复并加入初版 chain cycle 检测。K Prateek Nayak 对 patch 03/04/05/07/08 给出 review（patch 04 `Reviewed-by`），John 多条回复采纳；Zhan Xusheng 报 patch 14 wakelist 竞态，K Prateek 指出同路径还有 owner UAF 窗口并建议 `guard(irqsave)()`。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：patch 08 与 patch 14 两个焦点各自推进但均未闭环——John 回应 K Prateek 关于 patch 08 改用 `set_task_cpu()` 的建议并报告在 sleeping owner 激活路径触发 `WARN_ON_ONCE`；K Prateek 建议尾部加 `!p->on_rq && !task_is_blocked(p)` 并把 `proxy_set_task_cpu()` 移入 `blocked_lock` 临界区；Zhan 回应 patch 14 owner UAF：`try_to_wake_up()` 以 `guard(preempt)()` 开头覆盖 `activate_blocked_waiters()`，且 task 通过 `call_rcu()` 释放，owner 在无需关中断下仍有效。当日无 v35。
- sched-20261209（今天）：**三条线的新讨论，均未收敛**——① **Kayra Cizmeci 对 patch 01/14（PSI 保留 sleep-persistent flags）给出 `Reviewed-by`**，称与 `psi_task_switch()` 目标类似、未发现问题，只有一条关于陈旧注释的 nit；② **Peter Zijlstra 质疑 patch 05/14（Clear blocked_donor）与 patch 07/14（Avoid transient blocked_donor cycles）**：前者「I are is confused」——`owner->blocked_donor` 必然是 blocked task，按 patch 3 其唤醒必然触发 reschedule 重新评估，改变 blocked task 的亲和性在唤醒前不应生效，问「What am I missing?」；后者直言 futex 逻辑必须先做完整死锁分析，从构造上避免循环，不能靠事后清理。Mathieu Desnoyers 回复承认 wake-up 场景 patch 3 已覆盖（changelog 不应列 wake-up），但给出两条仍可让 blocked task 提前离开 owner runqueue 的路径：切到 SCHED_EXT 时 `scx_prepare_setscheduler()` 经 `sched_proxy_block_task()` 只对 `rq->donor` 重调度（三任务链中 `owner->blocked_donor` 是中间任务而非 `rq->donor`），以及 `affine_move_task()` 会移动非 running 的 queued task（中间任务正是）；并给出三任务链在 `sched_setaffinity(D, CPU1)` + D 收到信号退出 + grace period 结束 + `mutex_unlock() -> __mutex_unlock_slowpath() -> raw_spin_lock_nested(&D->blocked_lock)` 的 UAF 推演图（基于读代码，未复现）。Peter 回复：`scx_prepare_setschedule()` 已损坏并将很快被移除（引用 Andrea Righi 20261126111649 补丁），但修复应在相关处而非「somewhere random」，并表示主要问题是「you fight symptoms not address root cause」，随后亲自给出 `task_in_donor_chain(rq, p)` 的 core/sched.h 修改建议（`affine_move_task()` 与 `proxy_needs_return()` 改用该 helper）；Mathieu 回帖更正 UAF 图：D 在退出前 unlock 会唤醒 X 从而 patch 3 在 CPU 0 重调度，需第四个排在前面的 waiter 才能成立（该情形未检查），但「O 以指向另一 runqueue 上任务的 blocked_donor 继续运行」这一部分已复现。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：无法 boost 睡眠 owner，改为 deactivate 并把 waiter 挂到 owner 列表上，owner 唤醒时在同 runqueue 激活 waiter 使其 boost owner 运行（waiter 可成树、中间节点可被唤醒，需避免递归）。此前确认的唤醒缺陷是 owner `mutex_unlock()` 唤醒 donor 时 `wakeup_preempt()` 拿 donor 与 `rq->donor`（自己）比较而不重调度；开放问题包括 `migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 提前退出影响 DL 带宽记账。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：v34（14 补丁）聚合主功能与一批正确性修复（PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup、TASK_DEAD、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU 死锁、初版 chain cycle 检测等）。v34 仍处第 5 阶段 RFC，后续还有 core-sched 修复、chain level balancing、proxy rwsems/futexes 等；已知待打磨项包括 patch 08 `set_task_cpu()`/WARN_ON_ONCE、patch 14 wakelist 竞态与 owner UAF 论证。
- sched-20261209（今天）：讨论集中在 v34 的 patch 01（PSI）、patch 05（`blocked_donor` 清理）与 patch 07（避免瞬时 `blocked_donor` 循环）。Mathieu 指出两个「blocked task 在 wake-up 之外离开 owner runqueue」的真实场景：SCHED_EXT 切换路径（`scx_prepare_setscheduler()` → `sched_proxy_block_task()` 只对 `rq->donor` resched）与亲和性迁移路径（`affine_move_task()` 会移动非 running 的 queued task，而链中中间任务既非 `rq->donor` 也未 running）。Peter 认为这些是在打补丁症状而非根因，并亲自指出应先在 `affine_move_task()`/`proxy_needs_return()` 用 `task_in_donor_chain()` 判断任务是否在当前 donor 链，同时 futex 的 block 必须先经完整死锁分析从构造上避免 cycle。

## 技术方案

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：RFC 1/8 在 proxy 唤醒路径 `ttwu_runnable()` 检测 `rq->curr != rq->donor` 时补 `resched_curr(rq)`；Ramin 提出 6.18.y 三处原型（`ttwu_runnable()` resched、`__mutex_unlock_slowpath()` 唤醒后给 proxy 自身置 need_resched、`find_proxy_task()` 清掉信号场景的 `blocked_on` 并返回自身运行）与 `Fixes`/`Cc: stable` 请求；John 预告在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()` 并放宽 `migrate_task_rq_dl()`。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：v34 为 14 补丁系列（1/14…14/14）：核心 sleeping owner 处理（patch 14）在 `find_proxy_task()` 中处理 deactivated owner，waiter 挂到 `blocked_head`，owner 唤醒时 `activate_blocked_waiters()` 在同 rq 重新激活，增加 `blocked_lock`、waiter 树、无递归列表与链循环检测；正确性修复 patch 1–13 包括 `sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`、`sched/core: Use the scheduling context for remote ticks`、`sched/proxy: Reschedule when a blocked task is woken under a proxy`、`sched/proxy: Wake blocked RT and deadline tasks through the full path`、`sched/proxy: Clear blocked_donor when the donor stops donating`、`sched/proxy: Avoid transient blocked_donor cycles`、`sched/proxy: Invoke migrate_task_rq() on proxy-migration`、`sched/core: Activate blocked donor when no owner is found`、`sched/proxy: Break cyclic proxy chains by deactivating blocked tasks`、`sched/proxy: Detect cycles in proxy walks earlier`、`sched/deadline: Try to handle dl bandwidth properly with proxy blocked-waiter activations` 等。v34 期间讨论的 patch 08 改法与 patch 14 竞态见 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>。
- sched-20261209（今天）：
  - **patch 01/14 PSI**：Kayra 认为该补丁处理的 PSI flag 问题与 `psi_task_switch()` 目标相同（存在差异但未发现正确性问题），确认两个独立问题：flag 需在某处处理（`c2ae8b0df2d1` 试图修复的），以及在无 `TSK_ONCPU` 但未迁移时清空所有 flag 是错误的；给出 `Reviewed-by: Kayra Cizmeci`，仅提一处「Above comment is stale」nit。
  - **patch 05/14 的 `blocked_donor` 清理**：Mathieu 的论点是 blocked task 可能不经 wake-up 离开 owner runqueue：① 切 SCHED_EXT 路径 `scx_prepare_setscheduler()` 取走 blocked task 时 `sched_proxy_block_task()` 只在任务为 `rq->donor` 时 resched，而链中中间任务是 `owner->blocked_donor` 而非 `rq->donor`；② `affine_move_task()` 跳过 `rq->donor` 但会移动任何其他 queued、非 running 任务，链中中间任务会被 move 到新 rq。两条路径下 blocked task 都在 wake-up 前离开 owner rq，因此 patch 3 不会重调度 owner（切 SCHED_EXT 后不调 `ttwu_runnable()`；亲和性变更后在新 rq 上运行），导致 owner 以指向别处任务的 `blocked_donor` 继续运行，甚至推演出 owner 解锁时访问已释放 D 的 `blocked_lock` 的 UAF 场景（作者更正：需第四个排队 waiter 才成立；「O 带着指向另一 rq 任务的 blocked_donor 运行」部分已复现）。
  - **Peter Zijlstra 提议的实现方向**：不要零散补丁，而是在 `kernel/sched/sched.h` 增加：

```c
static inline bool task_in_donor_chain(struct rq *rq, struct task_struct *p)
{
	lockdep_assert_rq_held(rq);
#ifdef CONFIG_SCHED_PROXY_EXEC
	if (!sched_proxy_exec())
		return false;
	for (struct task_struct *d = rq->curr->blocked_donor;
	     d; d = d->blocked_donor) {
		if (d == p)
			return true;
	}
#endif
	return false;
}
```

  并在 `affine_move_task()` 中把 `(task_current_donor(rq, p) && !task_current(rq, p))` 换成 `task_in_donor_chain(rq, p)`，在 `proxy_needs_return()` 中把 `if (rq->donor != rq->curr)` 换成 `if (task_in_donor_chain(rq, p))`。对于 patch 07，Peter 坚持 futex block 必须先做完整死锁分析从构造上避免环，而非事后检测/清理。
  - 另：Peter 指出 `scx_prepare_setschedule()` 本身已损坏并将被移除（引用 `20261126111649.208476-2-arighi@nvidia.com`），相应逻辑应在该处修改而不是「somewhere random」。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）*。

- **v33**（2026-10-23）→ **v34**（2026-12-02）：14 补丁，聚合 sleeping owner 主功能与 PSI/RT-DL/blocked_donor/migrate_task_rq/core-sched/DEACTIVATE_SPECIAL/RCU/cycle 检测等修复；12-02 K Prateek 多 patch review、Zhan 报 patch 14 wakelist 竞态与 owner UAF 线索。
- **2026-12-03**：patch 08 改用 `set_task_cpu()` 触发 `WARN_ON_ONCE` 与 K Prateek 的调整建议；Zhan 为 owner UAF 给出 `guard(preempt)`+`call_rcu` 论证；无 v35。
- **2026-12-09（今天）**：Kayra 给 patch 01/14 `Reviewed-by`（带一处 stale comment nit）；Peter Zijlstra 质疑 patch 05/07 并给出 `task_in_donor_chain()` 修改建议与「先做死锁分析」原则；Mathieu 给出 SCHED_EXT 切换与 `affine_move_task()` 两条路径的细节及更正后的 UAF 推演（承认 wake-up 场景已由 patch 3 覆盖，UAF 需第四个 waiter 且未复现）。仍无 v35 发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：① 对 patch 05：`owner->blocked_donor` 必然指向 blocked task，按 patch 3 其任何唤醒都会触发 reschedule 重新评估；blocked task 在 wake-up 前不应有效改变 affinity/优先级并影响链，质疑原问题是否存在（「What am I missing?」）。② 对 patch 07：futex 路径必须先做完整死锁分析，从构造上禁止这种 block，而不是事后避免 transient cycle。③ 对修复位置：`scx_prepare_setschedule()` 本身 broken 且将被移除，不应在「somewhere random」改；表示会检查 affinity 代码，批评当前思路「mostly you appear to fight symptoms not address root cause」。④ 主动给出 `task_in_donor_chain(rq, p)` helper 及 `affine_move_task()`/`proxy_needs_return()` 两处替换的 diff 方向。
- **Mathieu Desnoyers（contributor/reviewer）**：承认 wake-up 场景在 preemptible kernel 上由 patch 3 + `__schedule()` 重设 `blocked_donor` 覆盖，changelog 不应列 wake-up；但坚持 SCHED_EXT 切换与 `affine_move_task()` 两条「blocked task 在 wake-up 前离开 owner rq」路径真实存在（前者需在 `sched_proxy_block_task()` 侧处理），并给出三任务链 UAF 推演；随后更正 UAF 图需第四个 waiter 在其前、D unlock 唤醒 X 时 patch 3 会重调度，UAF 情形未检查但「owner 携带跨 rq 的 blocked_donor 运行」已复现。
- **Kayra Cizmeci（reviewer）**：对 patch 01/14（PSI）给出 `Reviewed-by`，未发现正确性问题，仅指注释陈旧 nit。
- 未决/分歧：patch 05 是否仅是「症状修补」、应否改在 `sched_proxy_block_task()`/affinity 根因处；patch 07 的 futex 死锁分析由谁/如何做；v34 仍无 v35；patch 08 与 patch 14 的既有问题未闭环。

## 合入评估

*likelihood=medium*。v34 方向（sleeping owner handling + 一批正确性修复）仍在推进，patch 01 今日获 Kayra `Reviewed-by`，但 Peter Zijlstra 对 patch 05/07 提出方向性质疑并要求从根因（affinity 代码、futex 死锁分析、`scx_prepare_setscheduler()` 移除）重做，系列仍属 RFC 阶段且无 v35。*blocking_issues*：① patch 05/07 需按 Peter 的 `task_in_donor_chain()` 与「futex 先做死锁分析」方向重写/论证；② 依赖 `scx_prepare_setschedule()` 移除后的衔接；③ patch 08 WARN_ON_ONCE/trace 语义与 patch 14 wakelist/owner UAF 未闭环；④ PELT、nr_iowait、性能回归复评、chain migration 等未决。*next_action*：John Stultz/Mathieu 按今日意见整理 v35，明确 patch 05/07 去留与根因改动；等 Kayra/Peter/Tejun 等继续评审。

## 效果评估

本日无新性能/测试数据；v34 讨论中出现的是代码走查推演：Mathieu 给出三任务链时序图（CPU 0 上 O 以 `rq->donor == X` 运行、`O->blocked_donor == D`；CPU 1 上 T 调 `sched_setaffinity(D, CPU 1)` → `move_queued_task(D, CPU 1)`；D 收致命信号运行退出并被回收；CPU 0 tick 报告 quiescent state；grace period 结束后 D 被释放；`mutex_unlock()` → `__mutex_unlock_slowpath()` → `raw_spin_lock_nested(&D->blocked_lock)`），但作者明确说明「This comes from reading the code. I did not reproduce it」，且随后更正需第四个 waiter 才能构成 UAF。无 benchmark。

## 我可以参与的点

- **testing**：复跑 Mathieu 描述的三任务/四任务链场景（X 等 D 的 mutex、D 等 O 的 mutex、T 在另一 CPU 改 affinity 并给 D 致命信号，另加第四个排在前面的 waiter），验证 `affine_move_task()` 与 `sched_proxy_block_task()` 路径下 owner 是否携带跨 rq 的 `blocked_donor`，以及是否存在真实 UAF。
- **review**：审阅 Peter 提出的 `task_in_donor_chain()` 在 `affine_move_task()`/`proxy_needs_return()` 的替换语义（遍历 `rq->curr->blocked_donor` 链、`lockdep_assert_rq_held`、`CONFIG_SCHED_PROXY_EXEC` 守卫）是否覆盖所有 blocked donor 场景。
- **discussion**：协助 patch 01/14 的 stale comment 清理；参与 patch 07 的 futex 死锁分析（或在列表上梳理哪些 block 点需构造性禁止），帮助从根因而非 symptom 收敛 patch 05。

## 参考链接

- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- v34 patch 01/14（PSI）: https://lore.kernel.org/all/20261202035248.1210026-2-jstultz@google.com/
- Kayra 对 patch 01/14 的 Reviewed-by: https://lore.kernel.org/all/axgk9Kpmc__wX_fp@scheduler.schedules/
- Peter 对 patch 05/14 的质疑: https://lore.kernel.org/all/20261209131253.GA2668804@noisy.programming.kicks-ass.net/
- Mathieu 回复（SCHED_EXT/affinity 路径分析）: https://lore.kernel.org/all/c738f803-ba97-413c-8e2c-3a80bb8c6ca8@efficios.com/
- Peter 回复（scx_prepare_setschedule 将移除、根因批评）: https://lore.kernel.org/all/20261209143311.GU2883950@noisy.programming.kicks-ass.net/
- Peter 提出 task_in_donor_chain diff: https://lore.kernel.org/all/20261209153922.GG83911@noisy.programming.kicks-ass.net/
- Mathieu 更正 UAF 图: https://lore.kernel.org/all/37943e02-7ace-4773-8732-7d5d8811fb41@efficios.com/
- Peter 对 patch 07/14 的回复: https://lore.kernel.org/all/20261209133319.GB2668804@noisy.programming.kicks-ass.net/
- lore thread: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
