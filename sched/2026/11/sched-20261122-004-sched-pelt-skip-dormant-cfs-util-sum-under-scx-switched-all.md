# sched/pelt: Skip dormant cfs util_sum under scx_switched_all

## TL;DR

Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。修复为在 `scx_switched_all()` 期间排除 `rq->cfs.avg.util_sum`（kernel/sched/pelt.h，+6/-1，`Fixes: f0e1a0643a59`，Cc: stable）。

## 背景与问题

`scx_switched_all()` 开启后：所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路。结果 `rq->cfs.avg.util_sum` 停止更新，保留切换到 SCX 之前的陈旧负载。当 CPU 随后进入 idle，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若陈旧的 cfs.avg.util_sum 加上活跃 RT/DL util_sum 达到 divider 阈值，`update_idle_rq_clock_pelt()` 就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。

## 技术方案

在 `update_idle_rq_clock_pelt()` 中，当 `scx_switched_all()` 活跃时排除 CFS 负载：`u32 util_sum = scx_switched_all() ? 0 : rq->cfs.avg.util_sum;`，避免休眠 CFS 负载把 idle CPU 拖进 overutilized、卡住 `rq_clock_pelt()`。改动一句话，kernel/sched/pelt.h +6/-1，语义仅在 scx_switched_all 下生效。

## 版本演进与当前进展

*current_version: v1（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）*。当日发出，暂无 review。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。作者为 sched_ext 相关修复的惯常提交者，附 `Fixes:` 与 Cc: stable。

## 合入评估

*likelihood=medium*。定位清晰、改动微小、附 Cc: stable，但当日无任何 review 表态。*blocking_issues*：待 sched_ext/PELT 维护者确认 `scx_switched_all()` 分支的判定边界是否正确覆盖所有 idle 入口。*next_action*：等待 review/ack 并确认 stable 回合范围。

## 效果评估

无量化数据；属正确性修复（解除 `rq_clock_pelt()` 冻结，恢复 RT/DL PELT 更新），作者强调的是机制分析而非 benchmark。

## 我可以参与的点

- **testing**：在启用 `scx_switched_all()` 的 scx 调度器上验证 idle CPU 的 `lost_idle_time` 不再异常增长、RT/DL 的 PELT 正常衰减；并核对非 scx_switched_all 路径行为不变。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/

---
id: sched-20261122-004
date: '2026-11-22'
subject: "sched/pelt: Skip dormant cfs util_sum under scx_switched_all"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261122015729.2512645-1-penghuang@google.com>"
lore_url: "https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/"
authors: [Peng Huang]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261122015729.2512645-1-penghuang@google.com>"
    date: '2026-11-22'
    summary: "scx_switched_all() 期间 update_idle_rq_clock_pelt() 排除 cfs util_sum"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "待 sched_ext/PELT 维护者确认 scx_switched_all() 分支边界"
  next_action: "等待 review/ack 并确认 stable 回合范围"
contribution_opportunities:
  - kind: testing
    description: "在 scx_switched_all 场景验证 lost_idle_time 恢复正常、RT/DL PELT 正常衰减"
generated_at: "2026-11-23T01:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, cfs]
---