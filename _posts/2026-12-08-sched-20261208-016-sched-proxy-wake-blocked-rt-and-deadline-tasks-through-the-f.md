---
id: sched-20261208-016
date: '2026-12-08'
subject: 'sched/proxy: Wake blocked RT and deadline tasks through the full path'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261202035248.1210026-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
authors:
- Mathieu Desnoyers
- John Stultz
maintainers_involved:
- Peter Zijlstra
current_version: v34
patch_series:
- version: v34
  msgid: <20261202035248.1210026-1-jstultz@google.com>
  date: '2026-12-02'
  summary: 14 补丁 v34 系列；patch 04 让 RT/deadline 阻塞任务在 proxy_needs_return() 中走完整 wake-up
    路径，Fixes 7918cf369361
  review_outcome: K Prateek 对 patch 04 给 Reviewed-by；12-08 Peter Zijlstra 回复 ENQUEUE_BLOCKED
    也可能有帮助，但「lets do this for now」接受当前修法
upstream_commit: null
fixes_commit: 7918cf369361
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 依赖 RFC v34 系列整体推进/早期 fixup 收取方式，尚无合并 commit
  - Peter 提到的 ENQUEUE_BLOCKED 长期方案可能取代 rt_or_dl_task() 特判
  next_action: 维持 patch 04 现状随 v34/v35 或早期 fixup 提交；评估 ENQUEUE_BLOCKED 成熟后是否统一特判；跟进
    v35 对系列其余未决项的处理
contribution_opportunities:
- kind: testing
  description: 两 CPU 复现 SCHED_FIFO/deadline proxy 唤醒 500ms 延迟，验证完整 wake-up 路径并回归对
    RT/DL 迁移与带宽的影响
- kind: review
  description: 核对 rt_or_dl_task 判定覆盖与 proxy_needs_return 与原语 blocked_on/迁移记账交互
- kind: discussion
  description: 比较当前特判与 ENQUEUE_BLOCKED 方案并推动早期 fixup 收取路径
- kind: testing
  description: 在 patch 14 sleeping owner 激活压力场景验证 full wake-up 路径无重复入队或锁序问题
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261203-002
tags:
- proxy_execution
- rt
- deadline
title: 'sched/proxy: Wake blocked RT and deadline tasks through the full path'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>：John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」，聚合多位评审者的正确性修复（PSI、RT/DL blocked 唤醒、blocked_donor、`migrate_task_rq()`、core-sched wakeup、`DEACTIVATE_SPECIAL`、RCU/proxy 死锁等）与初版 chain cycle 检测；其中 patch 04/14 即 `sched/proxy: Wake blocked RT and deadline tasks through the full path`（作者 Mathieu Desnoyers，John 整理提交并简化条件判断），当日 K Prateek Nayak 对 patch 04 直接给出 `Reviewed-by`。v34 整体仍处 RFC 阶段，patch 08 的 `set_task_cpu()`/`WARN_ON_ONCE` 与 patch 14 的 wakelist 竞态/UAF 等尚未闭环。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-016-sched-proxy-wake-blocked-rt-and-deadline-tasks-through-the-f.html">sched-20261208-016</a>（今天）：**Peter Zijlstra 对 v34 patch 04/14 线程回复，表示可以接受该补丁（「But sure, lets do this for now.」），同时指出 2026-09-16 提出的 `ENQUEUE_BLOCKED` 方案「might also help here」**。本日无新版本补丁；patch 04 的修法（在 `proxy_needs_return()` 中让 RT/deadline 任务走完整 wake-up 路径）获得维护者「先这样做」的认可，但其长期方案可能与 `ENQUEUE_BLOCKED` 演进合并。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>）Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。patch 04/14 解决的问题（据 12-02 v34 补丁正文）：

- 任务阻塞在 mutex 上时仍留在其 runqueue；RT 与 deadline 类不会把这类 blocked 任务放进可 push 的列表：`enqueue_task_rt()` 与 `put_prev_task_rt()` 跳过 blocked 任务，`enqueue_task_dl()` 与 `put_prev_task_dl()` 同样跳过；`find_proxy_task()` 则把它迁移。
- Commit `7918cf369361 ("sched/proxy: Only return migrate when needed")` 在任务仍在原 CPU 时采用「原地唤醒」（in-place wake-up）。该 wake-up 不做 enqueue，也跳过 `select_task_rq()` 与调度类的 `task_woken()` 方法；于是被唤醒的任务变成 runnable 但不可 push，其它 CPU 也无法 pull 它。
- 实测场景：一个 SCHED_FIFO 任务被这样唤醒后，会排在一个更高优先级任务后面等待，而另一个 CPU 处于 idle；在两 CPU 测试中它在 mutex 释放后、直到高优先级任务停止时才在 500ms 后运行；不用 proxy execution 时它能立刻在 idle CPU 上运行。deadline 类走同一代码路径。

今天 Peter 的回复背景：他在接受「当前修法」的同时提到早先提出的 `ENQUEUE_BLOCKED` 机制（引用链接 `https://patch.msgid.link/20260916091908.GG4121339%40noisy.programming.kicks-ass.net`）可能也能解决此问题，因此存在「先用当前补丁还是改用更通用的 ENQUEUE_BLOCKED」的长期设计取舍；不过对当前 v34 的 patch 04 本身明确表示「lets do this for now」。

## 技术方案

patch 04/14（`kernel/sched/core.c`，+6/−1）在 `proxy_needs_return()` 中修改条件，让 RT 或 deadline 任务走完整 wake-up 路径（与被 proxy-migrated 的任务相同），其它调度类保留原地唤醒：

```diff
@@ static inline bool proxy_needs_return(struct rq *rq, struct task_struct *p)
 	 * only set p->wake_cpu when !p->on_rq, and since here p->on_rq, this
 	 * will not apply. But if it did, this check is the safe way around
 	 * and would migrate.
+	 *
+	 * The RT and deadline classes place a task at wake-up:
+	 * select_task_rq(), the pushable list, a push to another CPU. An
+	 * in-place wake-up skips all of that. So their tasks take the full
+	 * wake-up path too.
 	 */
-	if (task_cpu(p) == p->wake_cpu)
+	if (task_cpu(p) == p->wake_cpu && !rt_or_dl_task(p))
 		return false;
```

要点：`proxy_needs_return()` 原本当 `task_cpu(p) == p->wake_cpu` 时返回 false（不要求迁移、走原地唤醒）；现在若任务属于 RT（`rt_or_dl_task(p)`）或 deadline 类，即使在同一 CPU 也返回 true，使其走完整唤醒路径（经过 `select_task_rq()`、可加入 pushable 列表并可被其它 CPU 拉取）。`Fixes: 7918cf369361 ("sched/proxy: Only return migrate when needed")`，`Signed-off-by: Mathieu Desnoyers`，`[jstultz: Simplified the conditional check a touch]`、`Signed-off-by: John Stultz`。

**备选/后续方向**：Peter 提到 `ENQUEUE_BLOCKED` 提案（2026-09-16，`noisy.programming.kicks-ass.net` 邮件）「might also help here」，即未来可能用阻塞任务的入队机制统一解决，而非在每个 `proxy_needs_return()` 判断处区分调度类；但本次回复明确先接受当前 patch（「lets do this for now」），未要求作者先改方案。

## 版本演进与当前进展

*current_version: v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁；本线程为 patch 04/14 `<20261202035248.1210026-5-jstultz@google.com>`）*。

- 2026-12-02：v34 发出；K Prateek Nayak 对 patch 04 给 `Reviewed-by`（`<045839d9-e3b6-4798-86b1-a300e95162f3@amd.com>`），并对 patch 03/05/07/08 给出 review。
- 2026-12-03：v34 线程继续（patch 08 `set_task_cpu()`/`WARN_ON_ONCE`、patch 14 wakelist 竞态与 owner UAF 讨论）；本 patch 无新讨论（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>）。
- **2026-12-08（今天）**：Peter Zijlstra 回复 patch 04/14 线程：「I suppose the proposed ENQUEUE_BLOCKED thing ... might also help here. But sure, lets do this for now.」；无 v35、无合入 commit。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：以「But sure, lets do this for now.」接受当前 patch 修法，同时提示 2026-09-16 的 `ENQUEUE_BLOCKED` 提案可能也能覆盖此问题；属于「接受现有修复、保留长期更通用机制」的态度，未提出阻塞性修改要求，也无 NAK。
- **K Prateek Nayak（AMD，资深 reviewer）**：12-02 对 patch 04 给 `Reviewed-by`（此前已在 v34 cover 讨论中认可该修复）；本日无新回复。
- **Mathieu Desnoyers（patch 作者）/ John Stultz（v34 作者/提交者）**：本日缓存未见回复；patch 由 Mathieu 撰写、John 在 v34 中携带并微调了条件判断。
- 未决焦点：当前 patch 是否随 v34/v35 或早期 fixup 被收取；`ENQUEUE_BLOCKED` 方案成熟后当前 `rt_or_dl_task(p)` 特判是否需要被取代（例如是否也覆盖 deadline 的其它路径、或统一 blocked 任务的入队/唤醒语义）。整体 v34 系列仍有其它未决项（patch 08 的 `set_task_cpu()`/warning、patch 14 的 wakelist 竞态与 owner UAF 等），不在本 patch 线程。

## 合入评估

*likelihood=high*。patch 04 有明确的回归根因（`7918cf369361` 的原地唤醒跳过 `select_task_rq()`/pushable list 导致 RT/DL 任务不可 push）、简洁修复（`proxy_needs_return()` 排除 `rt_or_dl_task(p)` 的原地唤醒）、K Prateek Nayak 的 `Reviewed-by` 以及 Peter Zijlstra 今天「lets do this for now」的接受表态；风险在于它依附于整体 RFC v34 系列（patch 08/14 等尚未闭环，系列尚未排队），且 Peter 提到 `ENQUEUE_BLOCKED` 可能是更通用的长期方案。*blocking_issues*：① 依赖 v34 系列整体推进/收取方式（cover 曾询问 Peter 是否可先收早期 fixup，尚无结论）；② `ENQUEUE_BLOCKED` 备选方案的演进可能影响该特判是否保留；③ 无合并 commit。*next_action*：维持 patch 04 现状，随 v34/v35 提交或由维护者先收取早期 fixup；作者可评估是否在 `ENQUEUE_BLOCKED` 完成后将 `rt_or_dl_task(p)` 特判统一进新机制；关注 v35 是否处理系列其余未决项。

## 效果评估

（据 12-02 补丁正文）作者给出定性复现：两 CPU 测试中，SCHED_FIFO 任务在 mutex 释放时被原地唤醒，因不可 push 而排在高优先级任务之后，直到该任务停止才在 500ms 后运行；不使用 proxy execution 时该任务可立即在 idle CPU 上运行。patch 04 让 RT/deadline 任务改走完整 wake-up 路径（可被 push/pull），预期消除该 500ms 级延迟。该数据为作者测试描述（未给出多次统计/吞吐 benchmark）；今天 Peter 的回复无新增数据。整体 v34 曾发现性能回归但 patch 04 无相关量化数字。

## 我可以参与的点

- **testing**：按 patch 04 描述的两 CPU + SCHED_FIFO/高优先级任务场景构造复现（proxy execution 开/关、RT 与 deadline 两种类），测量 mutex 释放到被唤醒任务实际运行的时间，验证完整 wake-up 路径消除 500ms 级延迟，并回归 `select_task_rq()`/pushable list 路径对 RT/DL 带宽与迁移的影响。
- **review**：核对 `rt_or_dl_task(p)` 判定是否覆盖所有 proxy 场景（包括 boost/deboost、deadline server、sched_ext 混合、任务在 `wake_cpu` 但亲和性变化等），以及 `proxy_needs_return()` 返回 true 走完整路径对 patch 03/08 中 `blocked_on`/迁移记账的交互。
- **discussion**：在列表或另开线程比较当前 `rt_or_dl_task(p)` 特判与 Peter 提到的 `ENQUEUE_BLOCKED` 方案，评估后者成熟后是否取代本 patch 的特判，并推动系列早期 fixup 的收取路径明确。
- **testing**：围绕 v34 patch 14 的 sleeping owner 处理构造多任务/多 CPU 压力场景，确认 patch 04 的 full wake-up 路径在 sleeping owner 激活链上没有意外重复入队或锁序问题。

## 参考链接

- v34 patch 04/14（被回复原帖）: https://lore.kernel.org/all/20261202035248.1210026-5-jstultz@google.com/
- v34 cover: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- K Prateek Nayak Reviewed-by（前日）: https://lore.kernel.org/all/045839d9-e3b6-4798-86b1-a300e95162f3@amd.com/
- Peter Zijlstra 回复（今天）: https://lore.kernel.org/all/20261208124548.GZ2668804@noisy.programming.kicks-ass.net/
- ENQUEUE_BLOCKED 提案（Peter 回复中引用，仅 patch.msgid.link）: 未获取到 lore 链接
- tip-bot commit / stable backport: 未获取到
