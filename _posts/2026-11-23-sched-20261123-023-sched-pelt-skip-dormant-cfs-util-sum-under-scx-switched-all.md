---
id: sched-20261123-023
date: '2026-11-23'
subject: 'sched/pelt: Skip dormant cfs util_sum under scx_switched_all'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122015729.2512645-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Vincent Guittot
current_version: v1
patch_series:
- version: v1
  msgid: <20261122015729.2512645-1-penghuang@google.com>
  date: '2026-11-22'
  summary: scx_switched_all() 期间 update_idle_rq_clock_pelt() 排除 cfs util_sum
  review_outcome: Vincent Guittot 反对为 bandaid，要求查 rq->cfs.avg.util_sum 不归零根因
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 维护者认定当前方案是 bandaid
  - 需定位 scx_switched_all 后 cfs util_sum 不归零的根因（task group 树传播）
  - 需重验修复效果
  next_action: 作者调查 util_sum 非零来源并按 Vincent 要求给根因修复
contribution_opportunities:
- kind: discussion
  description: 分析 scx_switched_all 切换时 task group 树 util 传播为何未归零
- kind: testing
  description: 观测切换前后 rq->cfs.avg.util_sum 与各层 tg util，验证根因修复后 lost_idle_time 与 RT/DL
    PELT 正常
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-004
tags:
- sched_ext
- cfs
title: 'sched/pelt: Skip dormant cfs util_sum under scx_switched_all'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。修复为在 `scx_switched_all()` 期间排除 `rq->cfs.avg.util_sum`（kernel/sched/pelt.h，+6/-1，`Fixes: f0e1a0643a59`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-023-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261123-023</a>（今天）：**Vincent Guittot（sched 维护者）明确反对当前修法**——「When all tasks are moved to sched_ext, fair utilization should be 0」「This is not the right solution but a bandaid to hide the issue. When there is not fair task, rq->cfs.avg.util_sum should become null. Please look at why it is not null.」他怀疑 update 在 task group tree 中尚未正确传播就停了，要求作者查根因而不是在 `update_idle_rq_clock_pelt()` 里旁路遮蔽。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>）`scx_switched_all()` 开启后：所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路。结果 `rq->cfs.avg.util_sum` 停止更新，保留切换到 SCX 之前的陈旧负载。当 CPU 随后进入 idle，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若陈旧的 cfs.avg.util_sum 加上活跃 RT/DL util_sum 达到 divider 阈值，`update_idle_rq_clock_pelt()` 就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。v1 的修法是旁路（在 `scx_switched_all()` 时把 util_sum 当作 0），而 Vincent 认为正确的不变量应是「无 fair 任务时 fair utilization 为 0」，即 `rq->cfs.avg.util_sum` 本身应变成 null/0，问题是为什么没变。

## 技术方案

v1（承接）：在 `update_idle_rq_clock_pelt()` 中，当 `scx_switched_all()` 活跃时排除 CFS 负载：`u32 util_sum = scx_switched_all() ? 0 : rq->cfs.avg.util_sum;`，避免休眠 CFS 负载把 idle CPU 拖进 overutilized、卡住 `rq_clock_pelt()`。改动一句话，`kernel/sched/pelt.h` +6/-1，语义仅在 scx_switched_all 下生效。

**Vincent 今日指出的问题与方向**：他反对把 `util_sum` 在消费侧硬置 0 的「bandaid」；要求作者查明为何任务全迁走、没有 fair 任务时 `rq->cfs.avg.util_sum` 仍非 0。候选根因（Vincent 猜测）：「It could be that the update stops before everything has been propagated correctly in the task group tree」——即在 `scx_switched_all()` 切换/更新停止时，cfs_rq 的 util 变化还没有沿 task group 层级正确传播，导致 cfs.avg.util_sum 保留了非 0 值。正确修法应保证切换后 fair utilization 正确归零（或由根源在更新/传播路径上解决），而不是在 `update_idle_rq_clock_pelt()` 里忽略它。

## 版本演进与当前进展

*current_version: v1（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）*。今日无新版本；Vincent 对 v1 给出方向性反对并要求查根因。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched 维护者）**：三点明确意见——① 所有任务迁到 sched_ext 后 fair utilization 应为 0；② 当前补丁不是正确解法，只是掩盖问题的 bandaid；③ 没有 fair 任务时 `rq->cfs.avg.util_sum` 应变成 null，请查清为何不是 null，可能是 update 在 task group tree 中尚未正确传播就停止。属对实现路线的实质反对，需作者改方向。
- 作者（Peng Huang）此前附 `Fixes: f0e1a0643a59` 与 Cc: stable；今日尚未回应。
- 无其他维护者表态，无明确 NAK 字样但当前方案实际上被否。

## 合入评估

*likelihood=low*。维护者明确反对当前旁路修法、要求定位 `rq->cfs.avg.util_sum` 不归零的根因（task group 树传播问题）。*blocking_issues*：① 当前方案被维护者认定为 bandaid；② 需解释并修复 `scx_switched_all()` 切换后 fair utilization/util_sum 未归零的根因（task group 层级传播）；③ 需重新验证对 RT/DL PELT 冻结的修复效果。*next_action*：作者调查 `rq->cfs.avg.util_sum` 非零来源（切换时 task group 树更新/停止时机），按 Vincent 要求给出根因修复而非消费侧过滤。

## 效果评估

无量化数据；属正确性修复（解除 `rq_clock_pelt()` 冻结，恢复 RT/DL PELT 更新），作者 v1 强调机制分析而非 benchmark。Vincent 今日未给数据，但明确指出「fair util 应为 0」这一不变量被违反。

## 我可以参与的点

- **discussion**：协助分析 `scx_switched_all()` 切换路径下 task group 树中 `util_sum` 的更新/传播为何未归零（追踪 `cfs_rq` 到 `rq`、tg 层级 `update_blocked_averages`/`__update_load_avg` 在 fair_rq 被旁路时的行为）。
- **testing**：在 scx_switched_all 调度器上观测切换前后 `rq->cfs.avg.util_sum` 与 task group 各层 util 是否残留非 0；验证根因修复后 idle CPU 的 `lost_idle_time` 不再异常增长、RT/DL PELT 正常衰减。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
- Vincent Guittot 回复: https://lore.kernel.org/all/CAKfTPtCQpVhtVT7Mhqe1=Ukcmc1pX8Jgn9ypb64--8cJ-7G4BQ@mail.gmail.com/
