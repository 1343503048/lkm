# sched_ext: Update other_load_avgs on set_next_task_scx and idle entry

## TL;DR

Peng Huang 修 sched_ext tickless 下 RT/DL/IRQ/HW 负载平均陈旧的问题：`scx_switched_all()` 时 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_others()` 不再衰减这些 other-class 负载平均，它们只能依赖 `scx_tick()` 与 `set_next_task_scx()` 里的 `SCX_RQ_CAN_STOP_TICK` 切换来刷新；若该标志长时间不变，陈旧的 RT/DL PELT 会被 `effective_cpu_util()` 等消费方读到。v2 把刷新点前移到 `set_next_task_scx()` 入口并补充 idle 切换路径（`Fixes: 22a920209ab6`，Cc: stable）。

## 背景与问题

`scx_switched_all()` 开启时，`scheduler_tick()` 跳过 `sched_balance_trigger()`，导致 `__update_blocked_others()` 不再运行，无法衰减 RT、DL、IRQ、HW pressure 负载平均。这些 other-class 负载平均随后依赖 `scx_tick()` 与 `set_next_task_scx()` 中 `SCX_RQ_CAN_STOP_TICK` 的转换来更新。若该标志保持不变（如 tickless CPU 上跨 idle/RT 区间仍保持置位，或在 tick 到来前/进入 idle 前有限 slice 切换中保持清零），陈旧的 RT/DL PELT 值会保持虚高，被 `effective_cpu_util()`、`update_idle_rq_clock_pelt()` 等消费方读到。

## 技术方案

在 `set_next_task_scx()` 里显式用 `@update_load_avgs` 跟踪负载平均刷新：v1 在 SNT_PICK 与 `SCX_RQ_CAN_STOP_TICK` 切换时刷新；v2 把 `update_other_load_avgs()` 前移到 `set_next_task_scx()` 入口（`SNT_REPICK` early return 之前、`ops.running()` 之前），使 `scx_bpf_cpuperf_set()` 等 BPF 回调看到最新 PELT，并覆盖 `SNT_REPICK`；同时在 `put_prev_task_scx()` 切换到 idle 类时刷新，使 `ops.update_idle()` 与 `update_idle_rq_clock_pelt()` 看到衰减后的指标。

## 版本演进与当前进展

*current_version: v2（2026-11-22，`<20261122062121.4172437-1-penghuang@google.com>`）*。v1 当日发出后作者自查补强，同日发 v2：把刷新点前移到入口并覆盖 SNT_REPICK、补充 idle 切换路径。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。作者附 `Fixes:` 与 Cc: stable。

## 合入评估

*likelihood=medium*。定位清晰、两版改动收敛，但当日无任何 review 表态。*blocking_issues*：待 sched_ext 维护者确认刷新点前移是否引入每 pick 的额外开销（v2 比 v1 更频繁调用 `update_other_load_avgs()`）。*next_action*：等待 review/ack 并确认 stable 回合范围。

## 效果评估

无量化数据；属正确性修复（消除 tickless 下 other-class PELT 陈旧），作者强调机制分析，未见 benchmark。

## 我可以参与的点

- **testing**：在 tickless + scx_switched_all 场景下测量 `update_other_load_avgs()` 前移后的调度开销，并验证 `effective_cpu_util()` 读到的 RT/DL PELT 是否恢复衰减。

## 参考链接

- lore thread (v2): https://lore.kernel.org/all/20261122062121.4172437-1-penghuang@google.com/
- v1: https://lore.kernel.org/all/20261122033316.2819845-1-penghuang@google.com/

---
id: sched-20261122-005
date: '2026-11-22'
subject: "sched_ext: Update other_load_avgs on set_next_task_scx and idle entry"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261122033316.2819845-1-penghuang@google.com>"
lore_url: "https://lore.kernel.org/all/20261122062121.4172437-1-penghuang@google.com/"
authors: [Peng Huang]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261122033316.2819845-1-penghuang@google.com>"
    date: '2026-11-22'
    summary: "SNT_PICK 与 SCX_RQ_CAN_STOP_TICK 切换时刷新 update_other_load_avgs"
    review_outcome: "无 review，作者自查后发 v2"
  - version: v2
    msgid: "<20261122062121.4172437-1-penghuang@google.com>"
    date: '2026-11-22'
    summary: "刷新点前移到 set_next_task_scx 入口并覆盖 SNT_REPICK，补充 idle 切换路径"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "22a920209ab6"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "待 sched_ext 维护者确认刷新点前移的每 pick 开销"
  next_action: "等待 review/ack 并确认 stable 回合范围"
contribution_opportunities:
  - kind: testing
    description: "测量刷新点前移后的调度开销，验证 effective_cpu_util 读到最新 PELT"
generated_at: "2026-11-23T01:00:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext, eevdf]
---