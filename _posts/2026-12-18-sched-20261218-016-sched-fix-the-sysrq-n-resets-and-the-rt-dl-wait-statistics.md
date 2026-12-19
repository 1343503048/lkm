---
id: sched-20261218-016
date: 2026-12-18
subject: 'sched: Fix the sysrq-n resets and the rt/dl wait statistics'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261210144311.615876-1-mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/20261210144311.615876-1-mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
current_version: v1
patch_series:
- version: v1
  msgid: <20261210144311.615876-1-mathieu.desnoyers@efficios.com>
  date: 2026-12-10
  summary: 7 补丁修 sysrq-n 清零与 RT/DL wait 统计；1-6 面向 stable
  review_outcome: 12-18 Juri 方向认可，2/3/5/7 Reviewed-by；4/7 要求迁移等待结账；6/7 前需独立 proxy
    修复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 4/7 需按结账语义改写
  - 6/7 前需先发独立的 proxy-execution 统计修复
  next_action: 发 v2 后预期经 tip sched/core 收取并回合 stable
contribution_opportunities:
- kind: review
  description: 给出 4/7 迁移等待结账语义的具体实现草案（wait_start 结账进 sum_wait）
- kind: testing
  description: 构造 proxy 期间 sched_setscheduler 用例验证 6/7 前置修复的统计输出
generated_at: '2026-12-19T15:30:00'
source_email_count: 2
related_articles:
- sched-20261210-011
tags:
- deadline
- rt
- sched_debug
title: 'sched: Fix the sysrq-n resets and the rt/dl wait statistics'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-011-sched-fix-the-sysrq-n-resets-and-the-rt-dl-wait-statistics.html">sched-20261210-011</a>：Mathieu Desnoyers 发 v1 七补丁系列，修 sysrq-n（`normalize_rt_tasks()`）与 RT/DL schedstats 的两类统计错误：sysrq-n 仍把用户任务的 `exec_start` 与 schedstats 起始时间清零（自 `3e51f33fcc7f` 起 rq clock 不再清零，运行中任务被按「开机以来时间」计费）；开启 schedstats 时 `/proc/<pid>/sched` 可把 RT/DL 等待显示为近似 uptime、漏掉 deadline 任务的 sleep。补丁 1-6 面向 stable，作者 VM 逐补丁验证。属新系列 v1、暂无 review。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-016-sched-fix-the-sysrq-n-resets-and-the-rt-dl-wait-statistics.html">sched-20261218-016</a>（今天）：**Juri Lelli 给出完整 review**：方向认可（"Direction looks good to me"）；对 patch 2、3、5、7 给 `Reviewed-by`；对 patch 4/7 给出具体修正意见（Sashiko 发现的 migrating-wait 场景：被 `dl_check_constrained_dl()` throttle 的迁移任务只清 `wait_start` 不结账——Juri 主张在移出 dl_rq 时把已等待时间记为完成的 wait 并清零 `wait_start`）；proxy execution 的统计问题（6/7 线程）早于本系列存在，应按 Sashiko 建议在 6/7 前单独发补丁；patch 7 用 debugfs 读 total_bw 可接受。patch 1 的 tag 沿用其 v16 11/58 的意见。

## 背景与问题

见前文脉络（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-011-sched-fix-the-sysrq-n-resets-and-the-rt-dl-wait-statistics.html">sched-20261210-011</a>）：① sysrq-n 清 `exec_start`/schedstats 起始时间导致统计失真；② RT/DL wait 统计的起始时间缺失/错位。12-18 Juri 补充的具体场景（patch 4/7，Sashiko 发现）：迁移中的等待任务在新 rq 上被 `dl_check_constrained_dl()` throttle，其 `wait_start` 保留的是迁移前的值——只清零会让这段「真正导致 miss deadline 的等待」消失。

## 技术方案

七补丁结构（v1）：patch 1/6 保留 `exec_start` 与各 schedstats 起始时间、patch 7 加 selftest；patch 2 跳过无起始时间的 wait、patch 3 在 deadline dequeue 时恢复 schedstats 更新、patch 4 只对在 dl_rq 上等待的任务启动 wait、patch 5 把 deadline wait 启动移到 runtime 更新之后。12-18 的修正方向（Juri，针对 4/7）：任务在迁移中被 throttle 而离开 dl_rq 时，把已等待时间结账为完成的 wait（`wait_start` 记入 sum、清零）而不是只清 `wait_start`——「That is the wait that made the task miss its deadline, so it is worth keeping.」

## 版本演进与当前进展

*current_version: v1（2026-12-10 发出；12-18 收到 review，无新版本）*

- 12-18：Juri 对 2/3/5/7 给 `Reviewed-by`；4/7 待按其意见改；6/7 前需插入独立的 proxy-execution 统计修复。

## Maintainer 意见与讨论焦点

- **Juri Lelli**：方向认可 + 4 枚 `Reviewed-by`；对 4/7 给出「结账而非清零」的修正要求；对 6/7 要求把更早存在的 proxy-execution 统计问题拆为独立前置补丁（Sashiko 建议同）；7/7 的 debugfs 依赖可接受（不可用时 skip 干净）。patch 1 的意见沿用 v16 11/58（该补丁原为 v16 的一部分，12-18 的 17 补丁拆分系列已确认它移入本系列）。
- 分歧：无方向性分歧；4/7 的记账语义（清零 vs 结账）需作者落实。

## 合入评估

*likelihood=high*。Juri 方向认可、4 枚 `Reviewed-by` 已到手；该系列面向 stable 的定位清晰（1-6 补丁带 `Cc: stable`）。*blocking_issues*：4/7 需按「迁移等待结账」意见改写；6/7 前需先发独立的 proxy-execution 统计修复。*next_action*：作者发 v2（4/7 结账语义 + 前置 proxy 补丁）后预期经 tip sched/core 收取并回合 stable。*status=under_review*。

## 效果评估

v1 的逐补丁 VM 验证数据见 <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-011-sched-fix-the-sysrq-n-resets-and-the-rt-dl-wait-statistics.html">sched-20261210-011</a>（作者称无 case 修复后复发）。12-18 无新数据；Juri 的意见为语义级（无 benchmark 涉入）。

## 我可以参与的点

- kind: review — Juri 对 4/7 的「结账」方案描述了目标但未给 diff；`dequeue_task_dl` 迁移路径上把 `wait_start` 结账进 `sum_wait` 并清零的具体落点（与 `schedstat_add()` 宏的交互）是可直接给出实现草案的参与点。
- kind: testing — 6/7 前置的 proxy-execution 统计修复（sched_setscheduler() on proxying owner 场景，Juri 说「older than this series」）尚无人复现验证——构造 owner 在 proxy 期间被 sched_setscheduler 的用例并核对 `/proc/<pid>/sched` 输出是现成测试点。

## 参考链接

- 系列: https://lore.kernel.org/all/20261210144311.615876-1-mathieu.desnoyers@efficios.com/
- Juri 的 cover review: https://lore.kernel.org/all/ayUhVVYU3f9fbZHZ@jlelli-thinkpadt14gen4.remote.csb/
- Juri 对 4/7 的意见: https://lore.kernel.org/all/ayThxQJf5r_Hiu3B@jlelli-thinkpadt14gen4.remote.csb/
- 相关文章: <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-011-sched-fix-the-sysrq-n-resets-and-the-rt-dl-wait-statistics.html">sched-20261210-011</a>（v1 全文分析）、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>（拆分系列确认 patch 1 归属）
- tip-bot commit: 未获取到
