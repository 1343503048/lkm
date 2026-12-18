---
id: sched-20261204-016
date: '2026-12-04'
subject: 'sched: Fix load accounting and improve imbalance calculation'
subsystem: sched
type: fix
status: stalled
severity: low
thread_root_msgid: <20261120014946.1355234-5-srikar@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261120014946.1355234-5-srikar@linux.ibm.com/
authors:
- Srikar Dronamraju
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261120014946.1355234-5-srikar@linux.ibm.com>
  date: '2026-11-20'
  summary: 3 补丁：排除 delayed-dequeued 任务出 sum_nr_running、不对称组改用 runnable imbalance、清理
    cache_nice_tries 初始化
  review_outcome: Peter 对 patch 1 提出 h_nr_runnable/h_nr_queued 口径疑问；12-04 作者 ping
    无回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - patch 1 的 sum_nr_running 与 h_nr_runnable/h_nr_queued 口径差异未澄清
  - 作者未发 v2，无任何 Reviewed-by/Acked-by
  - 缺少负载均衡统计差异的复现数据
  next_action: 作者回应 Peter 的口径指正并发 v2；必要时改走 tip/sched/core 重新提交
contribution_opportunities:
- kind: discussion
  description: 分析 update_sg_lb_stats() 上下游计数对 delayed-dequeued 任务的口径差异，回答 Peter 的疑问
- kind: testing
  description: 在对称机与 asymmetric（Power 等）机型分别复测 patch 1/2 并给出 sched_debug/schedstat
    前后对比
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-004
tags:
- cfs
- load_balance
title: 'sched: Fix load accounting and improve imbalance calculation'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>：Srikar Dronamraju（IBM）发 3 补丁系列：patch 1 把 delayed-dequeued 任务从 `sum_nr_running` 剔除（修正调度组负载统计高估），patch 2 对「组内 core 数不同」的域改用可运行任务分布计算 imbalance，patch 3 清理 `cache_nice_tries` 初始化。Peter Zijlstra 对 patch 1 指出 `h_nr_runnable` 已排除 delayed、含 delayed 的是 `h_nr_queued`。刚发出，处于澄清阶段。
- sched-20261204（今天）：作者发出 gentle ping，请 Ingo Molnar、Peter Zijlstra 给意见并询问是否有 objection，同时强调如需修改「updates that I need to fix」随时可做；本日缓存无维护者回复，无 v2，系列仍停在 v1 的澄清阶段。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>）delayed-dequeued 任务在 `rq->nr_running` 中仍可见（尽管已不可运行），导致 `update_sg_lb_stats()` 的 `sum_nr_running` 高估可运行负载、负载均衡统计失真。此外，含「core 数不同」的组的调度域里，仅看 idle CPU 数会误导——较大的组天然有更多 idle CPU，即便它相对更忙；应改按可运行任务分布计算不平衡。第 3 个补丁是 `cache_nice_tries` 初始化的纯清理（结果不变）。

今天的 ping 表明阻塞点未变：v1 发出两周后，patch 1 的记账口径（`sum_nr_running` 与 `h_nr_runnable`/`h_nr_queued` 的关系）尚无作者的澄清回复，维护者也未给出进一步意见，作者担心滞留在无人评审状态。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>）

- **patch 1/3** `sched/fair: Exclude delayed-dequeued tasks from sum_nr_running`：从 `update_sg_lb_stats()` 的 `sum_nr_running` 里排除 delayed-dequeued 任务。
- **patch 2/3** `sched/fair: Use runnable task imbalance for asymmetric groups`：对组规模不等的域，用可运行任务分布替代 idle CPU 计数做 imbalance 计算。
- **patch 3/3** `sched/topology: Simplify cache_nice_tries initialization`：简化初始化、结果不变。

Peter 对 patch 1 的第一条评论：`h_nr_runnable already excludes delayed; its is h_nr_queued that includes it.`——即作者所用的记账口径可能不准确（`sum_nr_running` 与 `h_nr_*` 的关系待澄清）。今日无任何补丁内容更新；作者在 ping 中未回复该口径问题，只询问是否有 objection。

## 版本演进与当前进展

*current_version: v1（2026-11-20，`<20261120014946.1355234-5-srikar@linux.ibm.com>`，3 补丁）*。

- 2026-11-20：首版（0/3 封面当日 00:35 与 01:49 各发一次，后者为补丁配套）；Peter 对 patch 1 提出口径疑问（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>）。
- 2026-12-04（今天）：Srikar 在 patch 1/3 线程上发 ping，向 Ingo、Peter 询问评论/修改项/objection（原文：`Hi  Ingo, Peter / Are there any comments, updates that I need to fix or are there any objections to the patches?`）。无回复，无 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前（11-20）对 patch 1 提示 `h_nr_runnable` 已排除 delayed、含 delayed 的是 `h_nr_queued`，点出作者引用的记账口径可能不准；本日被 ping 但未见回复。
- **Ingo Molnar（sched 维护者）**：本日被 ping，未见回复。
- **Srikar Dronamraju（作者）**：本日只询问是否有 objection，未就 Peter 的口径问题给出答复或补丁更新，这是当前停滞的关键。
- 无 NAK；未决点是 patch 1 的 `sum_nr_running` 口径澄清以及 patch 2 对不对称组 imbalance 的论证。

## 合入评估

*likelihood=unknown*。系列已停滞两周：作者 ping 了 Ingo/Peter 但未先回答 Peter 对 patch 1 记账口径的质疑，维护者也未给新意见。方向（修正 `sum_nr_running` 高估、改进不对称组 imbalance 计算）仍合理，但缺少作者对口径问题的回应与任何性能/统计验证。*blocking_issues*：① patch 1 的 `sum_nr_running` 与 `h_nr_runnable`/`h_nr_queued` 口径差异未澄清；② 作者未发 v2；③ 无任何 Reviewer 的 Acked-by/Reviewed-by，也缺少可复现的负载均衡统计差异数据。*next_action*：作者先逐条回应 Peter 关于 `h_nr_runnable`/`h_nr_queued` 的指正，必要时发 v2（例如是否应直接改读 `h_nr_queued` 的口径）；若维护者仍无回应，可尝试在 `tip/sched/core` 分支上重新提交以进入 tip 流程。

## 效果评估

作者未给出具体性能/统计数据，仅说明 patch 1 修正 `sum_nr_running` 高估、patch 2 改进不对称组 imbalance 计算的正确性；属正确性修复，效果为「主观判断，未见数据」。今日亦无新增数据。

## 我可以参与的点

- **discussion**：就 `sum_nr_running` 与 `h_nr_runnable`/`h_nr_queued` 在 delayed-dequeued 任务上的口径差异提供分析（例如在 `update_sg_lb_stats()` 上下游哪些计数含 delayed、哪些不含），直接回答 Peter 的疑问，帮助作者推进。
- **testing**：在不含大小核/异构拓扑的对称机上验证 patch 1/2 无负载均衡回归，在与 asymmetric（如 Power）机型上复测 patch 2，并给出 `sched_debug`/`/proc/schedstat` 前后对比数据。

## 参考链接

- lore thread（0/3 cover）: https://lore.kernel.org/all/20261120014946.1355234-5-srikar@linux.ibm.com/
- 作者本日 ping（patch 1/3 线程）: https://lore.kernel.org/all/axGbzljy5F3xadMA@linux.ibm.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
