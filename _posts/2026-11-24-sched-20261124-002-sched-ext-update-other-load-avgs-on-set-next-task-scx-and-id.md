---
id: sched-20261124-002
date: '2026-11-24'
subject: 'sched_ext: Update other_load_avgs on set_next_task_scx and idle entry'
subsystem: sched
type: fix
status: superseded
severity: medium
thread_root_msgid: <20261122033316.2819845-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261123201958.3988584-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261122033316.2819845-1-penghuang@google.com>
  date: '2026-11-22'
  summary: SNT_PICK 与 SCX_RQ_CAN_STOP_TICK 切换时刷新 update_other_load_avgs
  review_outcome: 无 review，作者自查后发 v2
- version: v2
  msgid: <20261122062121.4172437-1-penghuang@google.com>
  date: '2026-11-22'
  summary: 刷新点前移到 set_next_task_scx 入口并覆盖 SNT_REPICK，补充 idle 切换路径
  review_outcome: Tejun 认为热路径开销不必要、问测试依据；作者撤回补丁
upstream_commit: null
fixes_commit: 22a920209ab6
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues:
  - 维护者认为 set_next_task_scx/put_prev_task_scx 调用带来不必要热路径开销
  - 无 mainline 独立复现
  next_action: 作者已撤回；未来有 tick-stopped CPU 具体问题再带 benchmark 重提
contribution_opportunities:
- kind: testing
  description: 在 SCX_RQ_CAN_STOP_TICK 长时间不变的 tick-stopped CPU 上构造隔离复现并度量 PELT 陈旧
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-005
tags:
- sched_ext
- eevdf
title: 'sched_ext: Update other_load_avgs on set_next_task_scx and idle entry'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-005-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261122-005</a>：Peng Huang 修 sched_ext tickless 下 RT/DL/IRQ/HW 负载平均陈旧的问题：`scx_switched_all()` 时 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_others()` 不再衰减这些 other-class 负载平均，它们只能依赖 `scx_tick()` 与 `set_next_task_scx()` 里的 `SCX_RQ_CAN_STOP_TICK` 切换来刷新；若该标志长时间不变，陈旧的 RT/DL PELT 会被 `effective_cpu_util()` 等消费方读到。v2 把刷新点前移到 `set_next_task_scx()` 入口并补充 idle 切换路径（`Fixes: 22a920209ab6`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-002-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261124-002</a>（今天）：**作者 Peng Huang 宣布撤回该补丁**——认可 Tejun 的反馈：在 `set_next_task_scx()` 与 `put_prev_task_scx()` 中调用 `update_other_load_avgs()` 在 `scx_tick()` 已覆盖 active-tick CPU 的情况下只是不必要的热路径开销。作者同时承认之前观察到的 Android 6.18 `avg_rt` 冻结真正根因是 `rq->cfs.avg.util_sum` 残留导致的 idle `rq_clock_pelt()` 卡住（已由另一系列处理），本补丁并无 mainline 上的独立复现。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-005-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261122-005</a>）`scx_switched_all()` 开启时，`scheduler_tick()` 跳过 `sched_balance_trigger()`，导致 `__update_blocked_others()` 不再运行，无法衰减 RT、DL、IRQ、HW pressure 负载平均。这些 other-class 负载平均随后依赖 `scx_tick()` 与 `set_next_task_scx()` 中 `SCX_RQ_CAN_STOP_TICK` 的转换来更新。若该标志保持不变（如 tickless CPU 上跨 idle/RT 区间仍保持置位，或在 tick 到来前/进入 idle 前有限 slice 切换中保持清零），陈旧的 RT/DL PELT 值会保持虚高，被 `effective_cpu_util()`、`update_idle_rq_clock_pelt()` 等消费方读到。

今日作者补充复现背景：在运行 sched_ext 的 Android 6.18 环境里确实在 Perfetto trace 中观察到 `avg_rt` 冻结/偏高，但根因事后查明是 idle 时 `rq_clock_pelt()` 因休眠的非零 `rq->cfs.avg.util_sum` 而卡住（属单独的 sched/pelt 线程）；这个 upstream 补丁是之后通读 `SCX_RQ_CAN_STOP_TICK` 代码路径推出来的，并非在 mainline 上有隔离复现。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-005-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261122-005</a>）v1 在 `set_next_task_scx()` 的 SNT_PICK 与 `SCX_RQ_CAN_STOP_TICK` 切换时刷新 `update_other_load_avgs()`；v2 把 `update_other_load_avgs()` 前移到 `set_next_task_scx()` 入口（`SNT_REPICK` early return 之前、`ops.running()` 之前），使 `scx_bpf_cpuperf_set()` 等 BPF 回调看到最新 PELT，并覆盖 `SNT_REPICK`；同时在 `put_prev_task_scx()` 切换到 idle 类时刷新，使 `ops.update_idle()` 与 `update_idle_rq_clock_pelt()` 看到衰减后的指标。

今日结论：按 Tejun 的评审意见放弃该方案——在 `set_next_task_scx()` 与 `put_prev_task_scx()` 调 `update_other_load_avgs()` 在 `scx_tick()` 已每 tick 覆盖 active-tick CPU 的前提下会带来不必要的热路径开销。作者表示未来若在 tick-stopped CPU 上观察到具体问题，再带目标性修复和 benchmark 数据重提。

## 版本演进与当前进展

*current_version: v2（2026-11-22，`<20261122062121.4172437-1-penghuang@google.com>`，单补丁）*。v1 → v2 为刷新点前移与补充 idle 切换路径；今日作者回复（`<20261123201958.3988584-1-penghuang@google.com>`）明确「Let's drop this patch」，系列终止。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：此前评审指出把 `update_other_load_avgs()` 放在 `set_next_task_scx()`/`put_prev_task_scx()` 的热路径上开销不必要（`scx_tick()` 已覆盖 active-tick CPU），并追问测试/复现依据。作者今日回复认可「Fair points on all counts」并撤回补丁。
- 无 NAK 字眼；结果是作者主动撤回（withdrawn）。

## 合入评估

*likelihood=rejected*。*blocking_issues*：维护者认为引入不必要热路径开销、且缺 mainline 可复现案例；作者已主动撤回。*next_action*：无需推进；若未来在 tick-stopped CPU 上发现实际 PELT 陈旧问题，再带复现与 benchmark 重提。

## 效果评估

无性能数据；作者承认原 Android 6.18 观察到的 `avg_rt` 冻结根因是另一问题（休眠 `rq->cfs.avg.util_sum` 导致 idle `rq_clock_pelt()` 卡住），本补丁在 mainline 上无独立复现。因此撤回不损失已验证收益。

## 我可以参与的点

- **testing**：若在 tick-stopped CPU（`SCX_RQ_CAN_STOP_TICK` 长时间不变）场景下确实观测到 RT/DL PELT 陈旧，可构造隔离复现并附 benchmark，为将来重提该方向提供依据。

## 参考链接

- lore thread（v2）: https://lore.kernel.org/all/20261122062121.4172437-1-penghuang@google.com/
- v1: https://lore.kernel.org/all/20261122033316.2819845-1-penghuang@google.com/
- 作者撤回回复: https://lore.kernel.org/all/20261123201958.3988584-1-penghuang@google.com/
