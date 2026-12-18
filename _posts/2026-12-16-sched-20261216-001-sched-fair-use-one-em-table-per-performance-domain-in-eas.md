---
id: sched-20261216-001
date: '2026-12-16'
subject: 'sched/fair: Use one EM table per performance domain in EAS'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261215150529.304774-1-lukasz.luba@arm.com>
lore_url: https://lore.kernel.org/all/20261215150529.304774-1-lukasz.luba@arm.com/
authors:
- Lukasz Luba
maintainers_involved:
- Vincent Guittot
current_version: v1
patch_series:
- version: v1
  msgid: <20261215150529.304774-1-lukasz.luba@arm.com>
  date: '2026-12-15'
  summary: 两补丁系列：EAS 按 performance domain 使用一张 EM 表，统一 feec() 所见的能量模型数据
  review_outcome: Christian 建议 feec() 期间 EM 变化时 bail-out；Lukasz 说明 PD 顺序更新不必复杂化；Vincent
    Guittot 给 Reviewed-by
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - feec() 调用期间 EM 变化的检查/bail-out 是否需要落实尚未决定
  next_action: 作者回应 Christian 的 EM 一致性保护建议并整理后续补丁，由 sched 维护者收取
contribution_opportunities:
- kind: review
  description: 核对 feec() 中跨 PD 读取 EM 表的路径，评估 EM 变化时 bail-out 是否必要
- kind: testing
  description: 在 EAS/大小核平台构造 EM/OPP 更新与 feec() 并发，验证不会比较不同 EM 的 delta
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 3
related_articles: []
tags:
- load_balance
- cfs
- thermal
title: 'sched/fair: Use one EM table per performance domain in EAS'
layout: article
---

## TL;DR
Lukasz Luba 发出两补丁系列 [PATCH 1/2] `sched/fair: Use one EM table per performance domain in EAS`，目标是在 EAS 的 feec() 路径中按 performance domain（PD）使用一张 EM 表。今日讨论集中在 feec() 执行期间 EM 表被更新的正确性：Christian Loehle 建议当 EM 在 feec() 调用期间发生变化时直接 bail-out（例如返回 prev_cpu），避免拿不同 EM 的 delta 做跨 PD 比较；Lukasz 认为各 PD 的 EM 保证顺序更新、可能只有一个 PD 被改，不必过度复杂化；Vincent Guittot 给出 Reviewed-by。方向获维护者认可，可关注后续补丁与 EM 更新窗口处理的最终形态。

## 背景与问题
从邮件讨论可见，EAS 的 feec() 需要在多个 performance domain 之间比较能量成本 delta。若不同 PD 使用/装载了不同版本的 EM 表，或在 feec() 调用过程中 EM 表被修改，就会出现「比较的 delta 来自不同 EM」的问题，结果可能不合理。该系列即针对这一问题，把 EM 表改为每个 performance domain 一张，使 feec() 面对一致的能量模型数据；同时讨论还需决定 feec() 调用期间检测到 EM 变化时的行为。

## 技术方案
补丁 1/2 将 energy model 表按 performance domain 组织，每个 PD 一张表，从而在 EAS 中跨 PD 比较能量成本时基于统一的 EM 表。围绕 feec() 调用期间 EM 可能被更新的窗口，今日出现两种意见：
- Christian Loehle 指出仍可能比较来自不同 PD/不同 EM 的 delta，结果不合理，建议在 feec() 调用中一旦发现 EM 变化就直接 bail-out（例如返回 prev_cpu）；
- Lukasz Luba 回应称各 EM PD 的更新/修改是顺序进行的，可能只有某一个 EM PD 被更新，不需要为此把逻辑过度复杂化。

## 版本演进与当前进展
*current_version: v1（2026-12-15，<20261215150529.304774-1-lukasz.luba@arm.com>）*。

- v1 两补丁系列发出后，本日缓存收到 3 封讨论：Christian Loehle 提出 EM 变化时的 bail-out 建议；Lukasz Luba 解释 PD 顺序更新、不建议过度设计；Vincent Guittot 在 patch 1/2 上给出 Reviewed-by（"Looks good to me"）。本日无新版本发布，另一封 patch 2/2 内容未在邮件正文中展开。

## Maintainer 意见与讨论焦点
- **Vincent Guittot（sched/fair 维护者）**：在 patch 1/2 上直接给出 `Reviewed-by: Vincent Guittot`，认可当前方向。
- **Christian Loehle（reviewer）**：提出残留风险——跨 PD 比较不同 EM 的 delta 结果可能不合理，建议在 feec() 期间 EM 变化时 bail-out（返回 prev_cpu）。
- **Lukasz Luba（作者）**：认为 EM PD 是顺序更新的，可能只有单个 PD 变化，因此不应过度复杂化。
- 无 NAK。焦点是是否需要在 feec() 内加 EM 变化检测/bail-out，或维持简单实现。

## 合入评估
*likelihood=high*。维护者 Vincent Guittot 已给 Reviewed-by，方向未见反对，且讨论集中在可选的一致性保护上。*blocking_issues*：Christian 提出的 feec() 调用期间 EM 变化 bail-out 尚未落入代码或明确否决；系列 patch 2/2 的具体改动本日未展开。*next_action*：作者整理/回应 EM 更新窗口问题后继续推进，由 sched 维护者收取。

## 效果评估
暂无效果数据。邮件讨论未给出 benchmark 或能耗/性能数字，仅讨论逻辑正确性（跨 PD delta 一致性）。

## 我可以参与的点
- **review**：核对 feec() 中跨 PD 读取 EM 表的路径，评估 Christian 的「EM 变化即 bail-out」是否必要、是否会影响 wakeup 性能。
- **testing**：在 EAS/大小核平台（如热插拔或 OPP/EM 更新与 wakeup 并发）构造 EM 更新窗口，验证 feec() 不会使用不一致的 EM 数据。

## 参考链接
- patch 1/2: https://lore.kernel.org/all/20261215150529.304774-2-lukasz.luba@arm.com/
- Christian Loehle 回复: https://lore.kernel.org/all/3f50d8e7-5071-4dbc-82f3-87c16b000d2a@arm.com/
- Lukasz Luba 回复: https://lore.kernel.org/all/eb04d8a4-4b5a-4359-8a11-f154fb94f587@arm.com/
- Vincent Guittot Reviewed-by: https://lore.kernel.org/all/CAKfTPtBA8fnmdHQyo6Um2uWDDJ_aM95Se8O3cLGB+chuZpFHgw@mail.gmail.com/
