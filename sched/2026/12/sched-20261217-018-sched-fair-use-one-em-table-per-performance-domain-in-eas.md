# sched/fair: Use one EM table per performance domain in EAS

## TL;DR
本线程为 Energy-Aware Scheduling（EAS）中「每个 performance domain 使用一张能量表（EM table）」的补丁讨论。今日缓存只包含 Lukasz Luba 对 Vincent 的一封简短回复（原补丁/cover 与 patch 2/2 正文均未在今日缓存中获取到）：Lukasz 表示**要等 Rafael 对 patch 2/2 的 ACK**，这样整个系列可以经 `tip/sched/core` 合入，并与 Vincent 的 v4 EEVDF 工作并行推进。证据仅此一封，具体补丁内容与效果未获取到，合入可能性保守评估为 unknown。

## 背景与问题
主题为 EAS（Energy-Aware Scheduling，`sched/fair` 的 `find_energy_efficient_cpu()`/energy model 路径）中使用**每个 performance domain 一张 EM table**（而不是每 CPU/全局单一表）的改进。今日缓存中**未包含原始补丁正文与 cover letter**，因此具体动机（例如减少 EM 表查找/复制开销、按 performance domain 组织 OPP/cost 数据以配合 feec() 改造）**未获取到**；从回复可知该系列为 2 补丁（patch 2/2 涉及需要 Rafael（cpufreq/PM 侧）ACK 的改动），并与 Vincent Guittot 正在进行的 v4 EEVDF/EAS 系列相互关联：同日 patch 18/20 `sched/fair: Rework feec() to use cost instead of spare capacity` 线程中，Lukasz 澄清其带 Fixes 的 urgent EAS feec() 修复须先合入，Vincent 将在 v5 rebase 并使用新 helper、移除旧的 em_cpu_energy()。

## 技术方案
今日缓存**未获取到补丁 diff 或技术描述**；仅能从 Lukasz Luba 的回复确认以下协作安排：

- 该系列共 2 个补丁（patch 2/2 需 Rafael 的 ACK）；
- 目标是通过 `tip/sched/core` 合入（sched 树），让 Lukasz 与 Vincent 可以继续聚焦 Vincent 的 v4 EEVDF 系列；
- 与 feec() 改造相关：Lukasz 在另一线程（patch 18/20 线程，另文）说明他先发了一个带 `Fixes` 的 urgent EAS feec() 修复，Vincent 将 rebase v5 并使用该修复引入的新 helper。

在没有原文的情况下不对具体实现（数据结构、EM 表生命周期/引用计数、cpufreq 侧接口变化）作推测。

## 版本演进与当前进展
*current_version: 未获取到（今日缓存仅有一封回复，无法确认补丁版本号；回复对象为 Vincent 的邮件 `<CAKfTPtBA8fnmdHQyo6Um2uWDDJ_aM95Se8O3cLGB+chuZpFHgw@mail.gmail.com>`）*。

- 2026-12-17（今天）：Lukasz Luba 回复：「I would wait for an ACK from Rafael for the patch 2/2 so this could go via tip/sched/core and we can focus on your v4 eevdf stuff.」——表示需等 Rafael 对 patch 2/2 的 ACK；无其他进展信息。

## Maintainer 意见与讨论焦点
- **Lukasz Luba**：明确前置条件是 **Rafael 对 patch 2/2 的 ACK**，并希望经 `tip/sched/core` 合并，让团队聚焦 Vincent 的 v4 EEVDF 工作。
- **Rafael（cpufreq/PM 维护者）**：今日缓存未见其 ACK 或评论。
- **Vincent Guittot**：今日缓存未见其在本次回复中的发言；其 v4 EEVDF 工作同日另有 patch 03/20（throttle lag 讨论）、07/20（nohz mask/ASYM 排名）与 18/20（feec cost 与 Lukasz urgent fix 顺序）三个线程的讨论。
- **sched 维护者（Peter Zijlstra / Ingo Molnar）**：今日缓存未见表态；无 NAK。
- 未决焦点：patch 2/2 的 cpufreq/EM 侧改动是否能获 Rafael ACK，以及该 2 补丁与 Vincent v5 EEVDF 系列的先后顺序。

## 合入评估
*likelihood=unknown*。今日缓存证据不足（原始补丁与 patch 2/2 内容、测试数据均未获取到），唯一可确认的是 Lukasz 表示等 Rafael ACK 后走 `tip/sched/core`。*blocking_issues*：① 等 Rafael 对 patch 2/2 的 ACK；② 需先看清 patch 2/2 是否涉及 cpufreq/EM 接口改动及与 Vincent v5 的依赖顺序；③ 今日缓存缺补丁正文，无法评估实现与风险。*next_action*：等待 Rafael ACK；作者（Lukasz/Vincent）在收到反馈后按 `tip/sched/core` 路由推进，并同步与 v5 EEVDF 系列的 rebase。

## 效果评估
未获取到效果数据（今日缓存仅一封回复，无 benchmark 或测试结果）。该补丁主题属 EAS/EM 基础设施整理，是否有性能收益需等补丁正文或后续邮件提供。

## 我可以参与的点
- **testing**：在支持 EAS 与多 performance domain（如多簇大小核/多 PD）的平台测试每 PD 一张 EM 表的补丁，检查 EM 表注册/更新/热插拔与能量计算一致性。
- **review**：审阅 patch 2/2 是否改动 cpufreq/EM 公共接口（Rafael 侧关注点），并检查与 Vincent v4/v5 feec() 改造的接口兼容性。
- **discussion**：在列表上帮助确认 patch 2/2 的 ACK 状态与合入顺序（先 Lukasz urgent fix → 本系列 → Vincent v5），避免多层依赖阻塞。

## 参考链接
- Lukasz Luba 今日回复（唯一缓存邮件）: https://lore.kernel.org/all/1b601878-ce56-4389-84cf-52cc2beacb9b@arm.com/
- 被回复的 Vincent 邮件: https://lore.kernel.org/all/CAKfTPtBA8fnmdHQyo6Um2uWDDJ_aM95Se8O3cLGB+chuZpFHgw@mail.gmail.com/
- 原始补丁（v1/v2 cover）: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-018
date: '2026-12-17'
subject: "sched/fair: Use one EM table per performance domain in EAS"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: null
lore_url: "https://lore.kernel.org/all/1b601878-ce56-4389-84cf-52cc2beacb9b@arm.com/"
authors: [Vincent Guittot]
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "等 Rafael 对 patch 2/2 的 ACK"
    - "今日缓存缺原始补丁与 patch 2/2 正文，无法评估 cpufreq/EM 接口改动"
    - "与 Vincent v5 EEVDF 系列的依赖顺序待协调"
  next_action: "等 Rafael ACK；作者按 tip/sched/core 路由推进并与 v5 EEVDF 系列同步"
contribution_opportunities:
  - kind: testing
    description: "在多 performance domain EAS 平台测试每 PD 一张 EM 表的注册/更新/热插拔与能量计算一致性"
  - kind: review
    description: "审 patch 2/2 是否改动 cpufreq/EM 公共接口及其与 v4/v5 feec 改造的兼容性"
  - kind: discussion
    description: "确认 patch 2/2 ACK 状态与 urgent fix/本系列/v5 的合入顺序"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, cpufreq]
---
