# sched: Let switching_to() decide whether to keep a retained proxy donor

## TL;DR

Andrea Righi 的 proxy execution 系列（[PATCH 1/4]）尝试让 `switching_to()` 决定是否保留「retained proxy donor」，Peter Zijlstra 对该 1/4 补丁给出正面但带一条要求的评审：整体「looks good」，但质疑是否应在 `DEQUEUE_SAVE` 未设置时加 assertion（否则在这些改动生效后会「go a bit funny」），并称会继续读后续补丁。补丁正文未在当日缓存中，具体 diff 与复现条件未获取到；系列仍需看完其余 3 个补丁后才能判断合入可能。

## 背景与问题

当日缓存仅有 Peter Zijlstra 对 `[PATCH 1/4] sched: Let switching_to() decide whether to keep a retained proxy donor` 的回复，原始补丁与 cover letter 未获取到。从标题与回复可确定：该系列（4 补丁）处理 proxy execution 中「retained proxy donor」在调度类切换（`switching_to()`）时的保留策略，并把决定权从调用方移到 `switching_to()` 里；Peter 的回复聚焦在 dequeue flags 中的 `DEQUEUE_SAVE` 是否被设置这一前置条件。作者为 Andrea Righi（补丁 msgid 域名 `arighi@nvidia.com`）。

## 技术方案

当日缓存未见补丁正文，无法给出完整实现细节。可确认的评审要点是：

- 该补丁使 `switching_to()` 决定是否保留 retained proxy donor；
- Peter 询问是否应断言 `DEQUEUE_SAVE` 已被设置——他认为按逻辑应当已设置，但目前「nothing screams if someone forgets」，而在这些改动下漏设会让行为「go a bit funny」；
- 该补丁是 4 补丁系列的第一枚，后续 3 枚当日尚无评审内容。

## 版本演进与当前进展

*current_version: v1（2026-11-26 发出系列，1/4，`<20261126111649.208476-2-arighi@nvidia.com>`）*。当日仅收到 Peter Zijlstra 对 1/4 的评审，尚无新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：对 1/4 总体认可（「Other than that, this looks good. Let me go read the next patches.」），唯一要求/疑问是是否应显式断言 `DEQUEUE_SAVE` 被设置，以防调用方遗漏时在改动后出现异常行为。
- 无 NAK；待 Peter 读完其余补丁，以及作者是否采纳 `DEQUEUE_SAVE` 断言建议。

## 合入评估

*likelihood=medium*。1/4 获维护者「looks good」的初步评价，但整个 4 补丁系列的其余部分评审结果未获取到，且 `DEQUEUE_SAVE` 断言与否需要作者回应。*blocking_issues*：① Peter 对完整系列（2/4–4/4）的评审尚未给出；② 是否添加 `DEQUEUE_SAVE` 断言未定。*next_action*：作者回应 `DEQUEUE_SAVE` 断言建议；等待 Peter 继续评审剩余补丁后决定是否收取。

## 效果评估

邮件中无性能或正确性量化数据；属 proxy execution 正确性/实现整理改动，效果未量化。

## 我可以参与的点

- **review**：审阅 `switching_to()` 中 retained proxy donor 的保留条件，以及 `DEQUEUE_SAVE` 缺失时的实际执行路径，验证 Peter 担心的「go a bit funny」具体场景。
- **discussion**：在列表上建议用 `WARN_ON_ONCE`/assert 还是改为在 `switching_to()` 内部推导 `DEQUEUE_SAVE`，推动该系列收敛。

## 参考链接

- lore thread（1/4 补丁）: https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/
- 系列 cover: https://lore.kernel.org/all/20261126111649.208476-1-arighi@nvidia.com/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261126160128.GL49833@noisy.programming.kicks-ass.net/

---
id: sched-20261127-001
date: '2026-11-27'
subject: "sched: Let switching_to() decide whether to keep a retained proxy donor"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261126111649.208476-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261126111649.208476-2-arighi@nvidia.com/"
authors: [Andrea Righi]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126111649.208476-2-arighi@nvidia.com>"
    date: '2026-11-26'
    summary: "4 补丁系列 1/4：让 switching_to() 决定是否保留 retained proxy donor"
    review_outcome: "Peter 认为整体 looks good，询问是否断言 DEQUEUE_SAVE 已设置；其余补丁待读"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["系列其余 3 个补丁尚未获评审", "是否断言 DEQUEUE_SAVE 被设置未定"]
  next_action: "作者回应 DEQUEUE_SAVE 断言建议；Peter 继续评审剩余补丁"
contribution_opportunities:
  - kind: review
    description: "审阅 switching_to() 的 retained proxy donor 保留条件与 DEQUEUE_SAVE 缺失场景"
  - kind: discussion
    description: "讨论 DEQUEUE_SAVE 用断言还是由 switching_to() 内部推导"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [proxy_execution]
---
