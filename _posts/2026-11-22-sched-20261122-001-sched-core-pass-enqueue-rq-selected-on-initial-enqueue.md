---
id: sched-20261122-001
date: '2026-11-22'
subject: 'sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261112144935.583937-2-cui.tao@linux.dev>
lore_url: https://lore.kernel.org/all/3c8a9bd9ea1d3faf7a072eaf4666125c@kernel.org/
authors:
- Tao Cui
maintainers_involved:
- Tejun Heo
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261112144935.583937-2-cui.tao@linux.dev>
  date: '2026-11-12'
  summary: fork 路径 wake_up_new_task() 补 ENQUEUE_RQ_SELECTED，与唤醒路径对齐
  review_outcome: Tejun Acked 并合入 sched_ext/for-7.4-fixes（stable v6.12+）；Peter 同意路由
upstream_commit: null
fixes_commit: 9b671793c7d9
merged_branch: sched_ext/for-7.4-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 关注 v7.4 与 stable（v6.12+）落地；patch 2 独立推进
contribution_opportunities:
- kind: review
  description: 核对初始入队语义与唤醒路径一致性；跟进 patch 2 的替代修复方向
generated_at: '2026-11-23T01:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261112-001
- sched-20261115-002
- sched-20261121-015
tags:
- sched_ext
title: 'sched/core: Pass ENQUEUE_RQ_SELECTED on initial enqueue'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-001-sched-ext-fix-entry-path-contract-breaks-in-core-c.html">sched-20261112-001</a>：Tao Cui 两补丁修复 sched_ext 在 core.c 里的进入路径契约；patch 1 即本系列——在 fork 路径 `wake_up_new_task()` 给初始入队补 `ENQUEUE_RQ_SELECTED`，与唤醒路径对齐（仅 sched_ext 消费该标志）。当时 Peter 只对 patch 2 表态 NAK，patch 1 未获单独确认。
- <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-002-sched-core-pass-enqueue-rq-selected-on-initial-enqueue.html">sched-20261115-002</a>：Tejun Heo 对 patch 1 给 Acked-by，并问 Peter 该补丁走 sched/core 还是 sched_ext 路由。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-015-sched-core-pass-enqueue-rq-selected-on-initial-enqueue.html">sched-20261121-015</a>：Peter Zijlstra 回复「take it through sched_ext; I don't think I've got any conflicts around there.」——路由定案：经 sched_ext 收取。
- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-001-sched-core-pass-enqueue-rq-selected-on-initial-enqueue.html">sched-20261122-001</a>（今天）：**Tejun Heo 回复「Applied to sched_ext/for-7.4-fixes with a stable tag (v6.12+) added.」——patch 1 已合入 sched_ext 树并加 stable 标签（v6.12+），本系列收敛。**

## 背景与问题

sched_ext 在 core.c 里有「进入路径契约」：`ops.enqueue()` 需知道 `ops.select_cpu()` 是否已跑过。唤醒路径 `ttwu_do_activate()` 把 `select_task_rq()` 置的 `WF_RQ_SELECTED` 映射成 `ENQUEUE_RQ_SELECTED`；fork 路径 `wake_up_new_task()` 同样调 `select_task_rq()` 却不带该标志激活新任务——fork 侧 `ops.enqueue()` 看不到 `SCX_ENQ_CPU_SELECTED`，依赖该标志的调度器还会对已放好的任务重复跑 `select_cpu_dfl()`。

## 技术方案

在 `wake_up_new_task()` 里新增 `en_flags = ENQUEUE_NOCLOCK | ENQUEUE_INITIAL`，若 `select_task_rq()` 后 `wake_flags & WF_RQ_SELECTED` 则追加 `ENQUEUE_RQ_SELECTED`，传给 `activate_task()`，与唤醒路径对齐（`Fixes: 9b671793c7d9`）。改动限 core.c，仅 sched_ext 消费该标志。

## 版本演进与当前进展

*current_version: v1（2026-11-12，`<20261112144935.583937-2-cui.tao@linux.dev>`）*。当日无新版本；进展为 patch 1 经 sched_ext 树合入并带 stable 标签。

## Maintainer 意见与讨论焦点

- **Tejun Heo**（今天）：「Applied to sched_ext/for-7.4-fixes with a stable tag (v6.12+) added.」——已收取并加 stable 标签。此前已 Acked-by。
- **Peter Zijlstra**（前情）：同意经 sched_ext 路由、无冲突顾虑。
- 无 NAK；此前对同系列 patch 2 的 NAK 与本 patch 1 无关。

## 合入评估

*likelihood=merged*。patch 1 已由 Tejun 合入 sched_ext/for-7.4-fixes 并加 stable tag。*blocking_issues*：无实质阻塞。*next_action*：关注该修复在 v7.4 与 stable（v6.12+）的落地；同系列 patch 2（rt_mutex_setprio 路径）独立推进。

## 效果评估

属正确性修复，无性能数据。前情作者在 qemu 上 A/B：40k fork 中打 patch 1 后 fork 与唤醒两条路径均 1:1 计数 fallback 事件（patch 前 fork 侧为 0）。

## 我可以参与的点

- **review**：核对 `ENQUEUE_RQ_SELECTED` 在初始入队路径语义与唤醒路径的一致性；跟进同系列 patch 2（`rt_mutex_setprio()` 路径，此前被 Peter NAK）的替代修复方向。

## 参考链接

- lore thread (patch 1/2): https://lore.kernel.org/all/20261112144935.583937-2-cui.tao@linux.dev/
- Tejun 今日合入确认: https://lore.kernel.org/all/3c8a9bd9ea1d3faf7a072eaf4666125c@kernel.org/
