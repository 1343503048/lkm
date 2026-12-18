---
id: sched-20261208-007
date: '2026-12-08'
subject: 'sched/cache: Update nr_running_avg before testing it in task_cache_work()'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261203073737.2470074-1-hang.zhengyang1010@gmail.com>
lore_url: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
authors:
- Hang Zhengyang
- Tim Chen
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261203073737.2470074-1-hang.zhengyang1010@gmail.com>
  date: '2026-12-03'
  summary: 拆分 invalid_llc_nr() 为 llc_single_threaded()/exceed_llc_nr()，开头保留 exceed_llc_capacity()
    fast path，扫描更新平均值后再检查 exceed_llc_nr()；12-08 Tim 提更简化版本，Chen Yu 建议保留 fast path
    并去重
  review_outcome: 12-03 无 review；12-08 Tim Chen 确认 bug 并给简化 diff，Chen Yu 认可方向、建议保留
    exceed_llc_capacity() fast path 与避免重复 get_nr_threads() 检查，愿测试
upstream_commit: null
fixes_commit: 7b34bb1ca324
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需合并 Zhengyang v1 与 Tim 简化版（保留 exceed_llc_capacity() fast path、避免重复 get_nr_threads
    检查）并发正式 v2
  - 尚无 sched 维护者 review
  - update_avg_scale() 向零舍入在阈值附近偏保守（作者列为后续补丁）
  - 多 LLC/NUMA 大机器测试与 Chen Yu 的性能结果尚缺
  next_action: 作者按 Chen Yu 意见合并 diff 并发 v2；Chen Yu 补 visit_cpu 优化后的性能数据；等待维护者评审收取
contribution_opportunities:
- kind: testing
  description: 在 visit_cpu 优化后的 tip 上对比三种实现版本的 nr_running_avg 收敛、grp->cpu 恢复、超限扫描开销与
    hackbench/业务吞吐，并补大机器测试
- kind: review
  description: 核对合并版在 tolerance 边界、sd_llc_size 缺失、单线程/超限场景的提前返回语义及 invalid_llc_nr
    保留必要性
- kind: new_patch
  description: 为 update_avg_scale() 设计带迟滞的舍入改进作为独立后续补丁
- kind: discussion
  description: 就超限进程每 epoch 扫描的 fast path 取舍表态，帮助收敛实现
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261203-009
tags:
- cfs
- load_balance
title: 'sched/cache: Update nr_running_avg before testing it in task_cache_work()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>：Hang Zhengyang 提交单补丁修复 cache-aware scheduling（`CONFIG_SCHED_CACHE`）的逻辑 bug：`task_cache_work()` 开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 测试 `grp->nr_running_avg`，该平均值却只在函数末尾扫描后更新——线程突发把平均值推过 LLC 上限后平均值永远不再更新，进程回落到少量线程仍持续失去 cache-aware scheduling（`grp->cpu` 保持 -1），直到 exec 或调高 `llc_aggr_tolerance`。补丁把 `invalid_llc_nr()` 拆成 `llc_single_threaded()` 与 `exceed_llc_nr()`，只在单线程、`llc_aggr_tolerance` 为零或 `exceed_llc_capacity()` 时提前返回，把 `exceed_llc_nr()` 的检查移到扫描更新平均值之后（本轮 epoch 计入）。带 KVM 验证数据与 hackbench 开销测试；v1 刚发出，暂无 review。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-007-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261208-007</a>（今天）：**两位 Intel 开发者给出反馈，并出现一个更简化的替代实现**。Tim Chen 回复称「I have also noticed this bug earlier, haven't sent out the patch to fix it. Thanks for the reminder. This is my version that's a bit simpler.」，贴出 diff：开头提前返回只保留 `if (get_nr_threads(p) <= 1)`（注释「Nothing to aggregate for a single thread, and no scan to pay for.」），把 `update_avg_scale(&grp->nr_running_avg, nr_running)` 移到扫描之后、`invalid_llc_nr()`/`exceed_llc_capacity()` 测试之前，并保留该测试失败时把 `grp->cpu` 置 -1 并返回；他不再在开头做 `exceed_llc_capacity()` 快速返回，也删掉拆分出的 `llc_single_threaded()`/`exceed_llc_nr()` 结构。**Chen Yu 随后回复**：认为可以保留 `exceed_llc_capacity()` 作为 fast path（footprint 超限时无需扫描各 CPU 的 active threads）；并指出 `invalid_llc_nr()` 已有 `get_nr_threads()` 检查、前面刚做过一次，建议像 Zhengyang 那样避免重复检查；他认为改动整体「looks good to me」，尤其在 Gengkun 的 `visit_cpu` 优化合入 tip 之后，并表示「I can do some testing on this to see if this has any impact.」本日无正式 v2 补丁、无维护者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）Cache-aware scheduling 的每进程周期工作 `task_cache_work()` 负责扫描进程线程分布、更新 `grp->nr_running_avg` 并决定 `grp->cpu`（首选 LLC）。原代码顺序：

1. 函数开头调用 `invalid_llc_nr(grp, p, curr_cpu)`，若为真则提前返回并把 `grp->cpu` 置 -1；
2. 只有通过开头检查，函数才在末尾执行 `update_avg_scale(&grp->nr_running_avg, nr_running)`。

`invalid_llc_nr()` 同时检查「是否单线程」和「线程数是否超过 LLC 上限（基于 `grp->nr_running_avg` 经 `llc_aggr_tolerance` 放大后与 `per_cpu(sd_llc_size, cpu)` 比较）」。这形成自锁：一旦进程突发线程把 `nr_running_avg` 推过上限，下一次调用在开头被拦截返回，末尾 `update_avg_scale()` 永不再执行，平均值冻结在高位；进程回落到 2 个线程也会一直被判定超限，失去 cache-aware scheduling（`grp->cpu = -1`），直到 exec 或用户调高 `llc_aggr_tolerance`。该 bug 由 `Fixes: 7b34bb1ca324 ("sched/cache: Skip cache-aware scheduling for single-threaded processes")` 引入。

今天 Tim Chen 确认自己也注意过这个 bug 只是尚未发补丁；讨论因此转向两个实现的取舍：Zhengyang v1 的拆分式提前条件（保留 `exceed_llc_capacity()` 快速返回、拆出 `llc_single_threaded()`/`exceed_llc_nr()`）与 Tim 的更短版本（开头只查 `get_nr_threads(p) <= 1`、扫描后统一 `invalid_llc_nr() || exceed_llc_capacity()`）。Chen Yu 指出 Tim 版本丢掉了 `exceed_llc_capacity()` fast path（超限进程仍会先扫描各 CPU），且 `invalid_llc_nr()` 内的 `get_nr_threads()` 与开头检查重复，建议吸收两版优点；他还提到 Gengkun 的 `visit_cpu` 优化已合入 tip，可降低扫描成本，愿意测试影响。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）Hang Zhengyang v1（`kernel/sched/fair.c`，+28/-8）：

- 把原 `invalid_llc_nr(grp, p, cpu)` 拆为 `llc_single_threaded(p)`（`get_nr_threads(p) <= 1`）与 `exceed_llc_nr(grp, cpu)`（按 `llc_aggr_tolerance` 缩放 `per_cpu(sd_llc_size, cpu)` 后与 `grp->nr_running_avg` 比较）；`invalid_llc_nr()` 保留为二者组合。
- `task_cache_work()` 开头提前返回条件改为 `llc_single_threaded(p) || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)`，并加注释说明不扫描「反正无法聚合」的情况，active threads 数只有扫描后才知道。
- 扫描完成后先执行 `update_avg_scale(&grp->nr_running_avg, nr_running)`，随后再检查 `exceed_llc_nr(grp, curr_cpu)`；超限则把 `grp->cpu` 置 -1 并返回，这样超限进程每个 epoch 都会扫描并更新平均值，且上限判断包含当前 epoch 样本，进程回落后能恢复首选 LLC。

**Tim Chen 今天给出的简化版 diff**（思路相同，但结构更短）：

```c
 	curr_cpu = task_cpu(p);
-	if (invalid_llc_nr(grp, p, curr_cpu) ||
-	    exceed_llc_capacity(grp, curr_cpu)) {
+	/* Nothing to aggregate for a single thread, and no scan to pay for. */
+	if (get_nr_threads(p) <= 1) {
 		if (READ_ONCE(grp->cpu) != -1)
 			WRITE_ONCE(grp->cpu, -1);
 		...
 	}
 
+	/*
+	 * Update nr_running_avg before invalid_llc_nr() reads it, so a group
+	 * that was once too wide can regain its preferred LLC when it shrinks.
+	 */
+	update_avg_scale(&grp->nr_running_avg, nr_running);
+
+	if (invalid_llc_nr(grp, p, curr_cpu) ||
+	    exceed_llc_capacity(grp, curr_cpu)) {
+		if (READ_ONCE(grp->cpu) != -1)
+			WRITE_ONCE(grp->cpu, -1);
+
+		return;
+	}
+
 	if (m_a_occ > (2 * curr_m_a_occ)) {
 		...
 		WRITE_ONCE(grp->cpu, m_a_cpu);
 	}
-
-	update_avg_scale(&grp->nr_running_avg, nr_running);
```

要点：① 开头只对单线程早退（仍把 `grp->cpu` 置 -1）；② 扫描后、判断 `invalid_llc_nr()` 之前先 `update_avg_scale()`；③ 保留 `invalid_llc_nr() || exceed_llc_capacity()` 的统一拒绝检查；④ 删除函数末尾的旧 `update_avg_scale()`。该版本未保留原 `exceed_llc_capacity()` 开头快速返回，也未拆分 `invalid_llc_nr()`。

**Chen Yu 的评审意见**（对 Tim 版的改进建议）：保留 `exceed_llc_capacity()` 作为 fast path——如果 footprint 已超过上限，就不必再扫描各 CPU 找 active threads；`invalid_llc_nr()` 中的 `get_nr_threads()` 检查在开头已经做过，可像 Zhengyang 那样避免重复检查；整体「looks good to me」，并愿意在 Gengkun 的 `visit_cpu` 优化合入后做性能测试看影响。设计取舍仍围绕「超限进程是否每个 epoch 都扫描」以及「是否需要拆分 `invalid_llc_nr()`」两处。

## 版本演进与当前进展

*current_version: v1（2026-12-03，`<20261203073737.2470074-1-hang.zhengyang1010@gmail.com>`，单补丁；今天 Tim Chen 给出替代实现 diff，尚未形成正式 v2）*。

- 2026-12-03：Hang Zhengyang 发出 v1（拆分 `invalid_llc_nr()`、把平均更新与上限检查移到扫描后），带 `Fixes: 7b34bb1ca324`、KVM 数据与开销测试；当日无 review（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）。
- **2026-12-08（今天）**：Tim Chen 贴出更简短的版本（开头只查单线程，扫描后先 `update_avg_scale()` 再统一 `invalid_llc_nr() || exceed_llc_capacity()`）；Chen Yu 建议保留 `exceed_llc_capacity()` fast path、去掉重复的 `get_nr_threads()` 检查，称改动 looks good 并愿意测试。无正式 v2、无维护者回复。

## Maintainer 意见与讨论焦点

- **Tim Chen（Intel，社区 reviewer）**：确认自己此前也发现该 bug 但未提交；提供更简短的实现，把 `nr_running_avg` 更新提前到 `invalid_llc_nr()` 读取之前，并只对单线程早退；未回应 fast path 取舍。
- **Chen Yu（Intel，社区 reviewer）**：认可整体方向（「This change looks good to me, especially after Gengkun's visit_cpu optimization was merged into tip」）；提出两点——保留 `exceed_llc_capacity()` fast path 以免超限时仍扫描各 CPU、避免与 `invalid_llc_nr()` 重复的 `get_nr_threads()` 检查；愿意实测影响。
- **Hang Zhengyang（原作者）**：本日缓存未见回复。
- **sched 维护者（Peter Zijlstra、Vincent Guittot 等）**：本日未见表态。
- 未决焦点：两个实现的合并取舍（fast path 与是否拆分 `invalid_llc_nr()`）、`update_avg_scale()` 向零舍入在阈值附近可能偏保守的既有问题（作者在 12-03 留作独立后续补丁）、大规模机器验证。

## 合入评估

*likelihood=medium*。根因清晰、修复逻辑直接，且已有 Tim Chen 与 Chen Yu 两位同行确认/完善实现，Chen Yu 还提到相关 `visit_cpu` 优化已进 tip、愿意测试；但仍没有正式 v2、没有 sched 维护者 review，且 Tim 版与 Zhengyang v1 在 fast path/重复检查上的取舍待收敛。*blocking_issues*：① 需合并两版实现（保留 `exceed_llc_capacity()` fast path、避免重复 `get_nr_threads()` 检查）并发出正式 v2；② 尚无 sched 维护者 review；③ `update_avg_scale()` 舍入/迟滞未处理（作者列为后续）；④ 大规模多 LLC/NUMA 机器测试仍缺，Chen Yu 的测试结果尚未给出。*next_action*：作者（Hang 或 Tim）按 Chen Yu 意见合并 diff 并发 v2；Chen Yu 补 Gengkun `visit_cpu` 优化后的性能测试数据；等待维护者评审收取。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）Hang v1 的测试数据（`tip/sched/core 74ce3843347b`，KVM guest 带 debug kernel；进程先跑 16 个 busy 线程 1.5s，随后保持 2 个 busy 线程；gdb 读 `nr_running_avg` 与 `grp->cpu`）：

| guest | before | after |
|---|---|---|
| 2 x 8 cores, no SMT | avg 8, cpu -1 | avg 2-3, LLC set |
| 2 x 8 cores, SMT2 | avg 7, cpu -1 | avg 4-5, LLC set |

开销：32-CPU guest 上 4 个超限的 `hackbench -T` 进程耗时 0.665s（修复前）vs 0.663s（修复后），各 15 轮；`task_cache_work()` 在 perf 中占比 <0.01%。作者未测试大型机器。今天 Chen Yu 未给出新数字，仅表示会在 Gengkun 的 `visit_cpu` 优化合入 tip 后测影响；Tim 也未给数据。

## 我可以参与的点

- **testing**：在 Gengkun `visit_cpu` 优化已合入的 tip 上复跑「突发线程后回落」场景，对比 Zhengyang v1、Tim 简化版与保留 fast path 的合并版在 `nr_running_avg` 收敛、`grp->cpu` 恢复、超限扫描开销与 hackbench/真实业务吞吐上的差异；在多 LLC/NUMA 大机器上补测。
- **review**：核对合并版在 `llc_aggr_tolerance` 为 0/边界、`sd_llc_size` 缺失、单线程与超限并存等场景的提前返回语义，以及保留 `invalid_llc_nr()` 的必要性和调用点。
- **new_patch**：针对 `update_avg_scale()` 向零舍入导致阈值附近偏保守的问题，设计带迟滞/四舍五入的平均值更新并作为独立后续补丁。
- **discussion**：对「超限进程是否值得每 epoch 扫描（fast path vs 及时恢复）」表态，帮助作者与 Chen Yu 形成一致方案。

## 参考链接

- 原始补丁（Hang Zhengyang v1）: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
- Tim Chen 简化版 diff（今天）: https://lore.kernel.org/all/49399d692c29849e7ebbd6f7ad62b2998a3d1ce1.camel@linux.intel.com/
- Chen Yu 评审（今天）: https://lore.kernel.org/all/axfzEOxnMAQkTdNs@chenyu-dev/
- tip-bot commit: 未获取到
- stable backport: 未获取到
