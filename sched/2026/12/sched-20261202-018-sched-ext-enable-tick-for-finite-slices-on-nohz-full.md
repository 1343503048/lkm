# sched_ext: Enable tick for finite slices on nohz_full

## TL;DR

本日缓存的全部内容是 stable 维护者 Sasha Levin 对 6.18.y 与 6.12.y 两个 stable 候选补丁 `[PATCH 6.18.y] sched_ext: Enable tick for finite slices on nohz_full` 与 `[PATCH 6.12.y] ...` 的排队回复：**「Queued for 6.18, thanks.」/「Queued for 6.12, thanks.」**。补丁本身（原始提交的正文、作者、diff、测试数据）不在本日缓存内，未获取到；仅能确认两个 stable 分支已接受排队。

## 背景与问题

从原始 patch 标题「sched_ext: Enable tick for finite slices on nohz_full」可知其目标是处理 sched_ext 在 `nohz_full`（tickless）CPU 上运行有限长度 slice 时的 tick 需求。但本日邮件缓存中**未包含原始补丁正文、reproducer 或问题描述**，因此具体的 bug 现象（如有限 slice 在 nohz_full 上因无 tick 导致无法及时被调度器抢占/切换）、触发条件与影响范围均未获取到，无法进一步断言。

已知相关背景：sched_ext 支持为任务的 slice 设置有限长度（finite slices），而 `nohz_full` CPU 默认停掉调度 tick；若 slice 到期需要调度事件，可能需要在启用 SCX 时让这些 CPU 保持 tick。该推断出自标题与子系统常识，**原邮件未在缓存中出现，不能视为已证实的事实**。

## 技术方案

未获取到原始补丁的 diff；本日缓存仅有 Sasha Levin 的两封 stable 排队回复（同一 base subject，分别针对 6.18.y 与 6.12.y 版本）。无法描述具体代码改动、涉及文件或数据；如有原始补丁应涉及 `kernel/sched/ext.c`（或 `ext/` 目录下对应版本路径）与 tick/nohz 交互，但这属推测，需以原始邮件为准。

## 版本演进与当前进展

*current_version: 6.18.y / 6.12.y stable 候选（原始补丁日期/版本未获取到；本日 Sasha 回复日期 2026-12-02）*。

- 2026-12-02：Sasha Levin 分别回复 6.18.y 与 6.12.y 邮件：「Queued for 6.18, thanks.」与「Queued for 6.12, thanks.」，表示已进入对应 stable 队列。原始补丁的提交/作者信息在本日缓存中缺失，未获取到更多版本历史。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：两封回复均确认已排队（Queued for 6.18 / 6.12），无反对意见。
- 其他 maintainer/reviewer：本日缓存未见任何讨论或反对；原补丁的 upstream review 情况未获取到。

## 合入评估

*likelihood=merged*（就 stable 队列而言）：两封回复明确「Queued for 6.18」与「Queued for 6.12」，stable 分支已接受；上游主线 commit hash 未获取到，stable 队列后续是否成功落地亦未获取到。*blocking_issues*：无已知阻塞；但原补丁正确性与后续是否被 stable 撤回无法从本日缓存确认。*next_action*：无需作者推进；可在后续日期关注 6.18.y/6.12.y release 是否包含该 commit。

## 效果评估

暂无效果数据。本日缓存未包含原作者给出的 benchmark、延迟改善或复现结果，未获取到。

## 我可以参与的点

当前阶段暂无明显参与空间，可持续观察后续 stable 发布与主线对应 commit。（若后续有用户在 `nohz_full` + sched_ext 有限 slice 场景遇到 tick 缺失/延迟问题，可协助复现并回帖测试数据。）

## 参考链接

- 6.18.y 原补丁（被回复消息）: https://lore.kernel.org/all/20261201100626.3602852-1-jpiecuch@google.com/
- 6.12.y 原补丁（被回复消息）: https://lore.kernel.org/all/20261201100829.1669582-1-jpiecuch@google.com/
- Sasha 6.18 排队回复: https://lore.kernel.org/all/2026-12-01-1-daily-reply-0025@kernel.org/
- Sasha 6.12 排队回复: https://lore.kernel.org/all/2026-12-01-1-daily-reply-0026@kernel.org/

---
id: sched-20261202-018
date: '2026-12-02'
subject: "sched_ext: Enable tick for finite slices on nohz_full"
subsystem: sched
type: fix
status: merged_stable
severity: medium
thread_root_msgid: "<20261201100626.3602852-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261201100626.3602852-1-jpiecuch@google.com/"
authors: []
maintainers_involved: [Sasha Levin]
current_version: "6.18.y/6.12.y"
patch_series:
  - version: "6.18.y"
    msgid: "<20261201100626.3602852-1-jpiecuch@google.com>"
    date: '2026-12-01'
    summary: "stable 候选补丁正文未在本日缓存中，原始改动未获取到"
    review_outcome: "Sasha Levin 回复 Queued for 6.18"
  - version: "6.12.y"
    msgid: "<20261201100829.1669582-1-jpiecuch@google.com>"
    date: '2026-12-01'
    summary: "stable 候选补丁正文未在本日缓存中，原始改动未获取到"
    review_outcome: "Sasha Levin 回复 Queued for 6.12"
upstream_commit: null
fixes_commit: null
merged_branch: "6.18.y / 6.12.y stable queue"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "无需推进；后续关注 6.18.y/6.12.y release 是否包含对应 commit"
contribution_opportunities: []
generated_at: "2026-12-02T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext, nohz]
---
