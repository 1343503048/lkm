# sched/numa: Only pick a fair task as a swap partner

## TL;DR

arighi@nvidia.com 的 3 补丁系列之 3/3 收紧了 NUMA balancing 的「swap partner」选择条件：只允许 fair（CFS）任务作为交换伙伴，避免 NUMA 任务交换迁移选到非 fair 调度类的任务。Balbir Singh 当日回复「Makes sense!」并给出 Acked-by；补丁正文未在当日缓存中，细节有限，但已获社区 Ack，方向无明显争议。

## 背景与问题

补丁正文未在当日缓存中，具体复现条件与触发日志未获取到。从标题与系列上下文可知：sched/numa 的任务交换（swap partner）迁移逻辑原先在选择交换对象时未排除非 fair 调度类任务（如 RT/DL/其他类），而 NUMA balancing 的负载/亲和性假设（利用 fair 类的迁移与 vruntime/weight 记账）并不适用于这些任务；补丁要求在挑选 swap partner 时只选 fair 任务。该补丁为 3 补丁系列的最后一枚（3/3），前两枚内容未在今日缓存中获取到。

## 技术方案

补丁正文（diff）未在当日缓存中，无法逐行确认实现。根据标题与 Ack 反馈：在 NUMA swap partner 选择路径上增加「任务属于 fair 调度类」的过滤条件，只把 fair 任务作为交换候选，从而保证与 fair 类的 NUMA 记账/迁移语义一致；其他调度类任务不再被选为 swap partner。未在邮件中看到被放弃的备选方案。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124070011.2498455-4-arighi@nvidia.com>`，系列 3/3）*。

- v1（2026-11-24）：发出 3 补丁系列（cover `<20261124070011.2498455-1-arighi@nvidia.com>`）。
- 今天（2026-11-25）：Balbir Singh 回复 Acked-by，无新版本；缓存中无其他讨论。

## Maintainer 意见与讨论焦点

- **Balbir Singh**：回复「Makes sense! Acked-by: Balbir Singh <balbirs@nvidia.com>」，明确认可补丁方向。
- 当日缓存未见 sched/NUMA 维护者（如 Peter Zijlstra、Ingo Molnar、Raghavendra K T 等）直接表态；无 NAK、无分歧。由于补丁正文未获取到，讨论中是否存在对非 fair 任务处理方式的其它意见无法确认。

## 合入评估

*likelihood=high*。改动范围小、方向清晰，已获长期参与 sched/NUMA 的 Balbir Singh Acked-by；属 3 补丁系列的一部分，整体进度取决于前两枚补丁（今日缓存未获取到）。*blocking_issues*：等待 sched 维护者收取；3/3 所属系列的前两枚评审状态未获取到。*next_action*：维护者收取该补丁（或等待系列整体被审阅）。

## 效果评估

暂无效果数据；邮件中未给出性能/正确性测试数字。属 NUMA balancing 行为正确性收紧。

## 我可以参与的点

- **testing**：在 NUMA 机器上运行包含 RT/DL 与 CFS 任务混合的负载，验证 NUMA balancing 不再把非 fair 任务选为 swap partner，且 CFS 任务交换迁移行为无回归。
- **review**：由于补丁正文未在缓存中，可在 lore 线程核对过滤条件的位置（是否在候选遍历/权重计算前即排除）以及是否与 sched class 迁移回调语义一致。

## 参考链接

- 3 补丁系列 cover: https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/
- 3/3 补丁: https://lore.kernel.org/all/20261124070011.2498455-4-arighi@nvidia.com/
- Balbir Singh Acked-by: https://lore.kernel.org/all/awZPWf67TkDy5Tkg@parvat/

---
id: sched-20261125-012
date: '2026-11-25'
subject: "sched/numa: Only pick a fair task as a swap partner"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261124070011.2498455-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261124070011.2498455-4-arighi@nvidia.com/"
authors: ["arighi@nvidia.com"]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261124070011.2498455-4-arighi@nvidia.com>"
    date: '2026-11-24'
    summary: "NUMA swap partner 只选 fair 任务，排除非 fair 调度类"
    review_outcome: "Balbir Singh Acked-by；无维护者表态"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "等待 sched 维护者收取"
    - "所属 3 补丁系列前两枚评审状态未获取到"
  next_action: "维护者收取该补丁或整体审阅 3 补丁系列"
contribution_opportunities:
  - kind: testing
    description: "NUMA 混合负载（RT/DL + CFS）验证不再选非 fair 任务为 swap partner 且无 CFS 回归"
  - kind: review
    description: "在 lore 核对过滤位置与 sched class 迁移语义一致性"
generated_at: "2026-11-26T00:15:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing]
---
