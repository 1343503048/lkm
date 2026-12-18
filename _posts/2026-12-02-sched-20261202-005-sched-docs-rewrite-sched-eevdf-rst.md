---
id: sched-20261202-005
date: '2026-12-02'
subject: 'sched/docs: Rewrite sched-eevdf.rst'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261114183618.56111-1-kayracizmeci@gmail.com>
lore_url: https://lore.kernel.org/all/20261114183618.56111-1-kayracizmeci@gmail.com/
authors:
- Kayra Cizmeci
maintainers_involved:
- Jonathan Corbet
current_version: v1
patch_series:
- version: v1
  msgid: <20261114183618.56111-1-kayracizmeci@gmail.com>
  date: '2026-11-15'
  summary: 重写 sched-eevdf.rst，补充核心概念公式与示例
  review_outcome: 11-15 无 review；12-02 作者 ping，Corbet 愿 apply 但等 sched Ack
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched 维护者/EEVDF 作者对公式与示例准确性的 Ack
  next_action: 等待 sched 领域 reviewer Ack；有修改意见则作者修文，Corbet 收取
contribution_opportunities:
- kind: review
  description: 逐条核对 weight/vruntime/V/deadline/lag 公式与 delayed dequeue 描述并给 Ack
- kind: testing
  description: 用用户态程序或 trace 验证文档数值示例与当前内核行为一致
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261115-007
tags:
- eevdf
title: 'sched/docs: Rewrite sched-eevdf.rst'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-007-sched-docs-rewrite-sched-eevdf-rst.html">sched-20261115-007</a>：Kayra Cizmeci 重写 EEVDF 文档 `sched-eevdf.rst`（+155/-39），补充 V、vruntime、deadline、eligibility、lag、delayed dequeue 等核心概念的公式与数值示例，并修复一处指向随机回复而非 cover letter 的引用链接；文档类改动，当日无 review。
- sched-20261202（今天）：作者 Kayra 发出**友好 ping**（「Gentle ping. Peter / Corbet or anyone that is willing to answer.」）；Jonathan Corbet 回复表示**愿意收取该补丁，但希望先得到 sched 领域某人的 Ack**，并称维护者当前和其他人一样忙、需要耐心等待。补丁仍未合入、无 sched maintainer 表态。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-007-sched-docs-rewrite-sched-eevdf-rst.html">sched-20261115-007</a>）现版 `sched-eevdf.rst` 对大多数 EEVDF 核心概念语焉不详（intro commit 也承认这一点），且第二个参考链接指向一个随机回复页而非 Peter Zijlstra 的 cover letter。作者整体重写，弥补概念覆盖与引用准确性两处不足。

本日增量仅为一轮 ping/回复：作者担心自己补丁有问题而无人回应；Documentation 维护者说明并未拒绝、只是要等 sched 侧 Ack。核心阻塞仍是缺少 sched 领域 review。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-007-sched-docs-rewrite-sched-eevdf-rst.html">sched-20261115-007</a>）重写 `Documentation/scheduler/sched-eevdf.rst`：从「Core Basics」讲起，给出 weight/vruntime/V 的公式（`(delta * NICE_0_LOAD) / weight`、`Sum(weight*vruntime)/Sum(weight)`）；定义 eligibility（vruntime ≤ V）、deadline（`vruntime + (slice*NICE_0_LOAD)/weight`，slice 默认 `sysctl_sched_base_slice` 0.70ms）；讲 lag（`V - vruntime`）与睡眠任务的 lag placement 修正公式（`(Sum(weight)+weight)*lag/Sum(weight)`）；并用 delayed dequeue 的负 lag 例子说明两种结束方式。全篇配数值示例表，References 修正为正确链接。

本日无代码/文档内容改动。

## 版本演进与当前进展

*current_version: v1（2026-11-15，`<20261114183618.56111-1-kayracizmeci@gmail.com>`，单补丁）*。

- 2026-11-14/15：v1 发出，无 review（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-007-sched-docs-rewrite-sched-eevdf-rst.html">sched-20261115-007</a>）。
- 2026-12-02（今天）：Kayra ping；Jonathan Corbet 回复愿 apply 但需 sched Ack；无 v2。

## Maintainer 意见与讨论焦点

- **Jonathan Corbet（Documentation 维护者）**：明确「I'm happy to apply the patch, but really would like an ack from somebody in schedulerland first」，并解释维护者可能正忙、需要 patience；态度正面，非 NAK。
- **Peter Zijlstra / sched 维护者**：本日缓存未见回复，文档公式与概念表述的技术正确性仍无人确认。
- 作者 Kayra：因长期无回复而 ping，担心补丁本身有问题。

## 合入评估

*likelihood=medium*。Documentation 维护者已表态愿意收取，唯一阻塞是缺少 sched 领域的 Ack；文档方向与内容完整，无明显争议。*blocking_issues*：① 缺 sched 维护者/EEVDF 作者对公式与示例准确性的 Ack；② Documentation 侧等待该 Ack 后才 apply。*next_action*：等待 Peter Zijlstra 或其他 sched 领域 reviewer 给出 Ack/修改意见；若有 review，作者修文后 Corbet 即可收取。

## 效果评估

无可量化数据；效果体现在文档可读性与概念覆盖度。本日无新增数据。

## 我可以参与的点

- **review**：逐条核对 Weight/vruntime/V/deadline/lag 公式与 delayed dequeue 描述是否符合内核实际实现（尤其 lag placement 的 scaling 公式、`sysctl_sched_base_slice` 默认值、delayed dequeue 结束时是否真的「从 runqueue 移除」的措辞），在列表上给 Ack 以解除 Corbet 的阻塞。
- **testing**：用小型用户态程序或 trace 验证文档数值示例（weight/vruntime/V、lag placement）与当前内核行为一致后回帖。

## 参考链接

- v1 lore thread: https://lore.kernel.org/all/20261114183618.56111-1-kayracizmeci@gmail.com/
- Kayra ping: https://lore.kernel.org/all/aw8gKE2wbs2GD1cu@scheduler.schedules/
- Jonathan Corbet 回复: https://lore.kernel.org/all/878q28g4am.fsf@trenco.lwn.net/
