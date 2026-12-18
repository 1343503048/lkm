---
id: sched-20261123-024
date: '2026-11-23'
subject: 'sched_ext: Update other_load_avgs on set_next_task_scx and idle entry'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122033316.2819845-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261122062121.4172437-1-penghuang@google.com/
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
  review_outcome: 11-23 Tejun Heo 否定问题定性与热路径调用，追问测试方式
upstream_commit: null
fixes_commit: 22a920209ab6
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 问题定性被维护者否定，真实漏洞是 tick-stopped CPU
  - 热路径调用 update_other_load_avgs 的开销与频率不可接受
  - 缺少测试/观测数据
  next_action: 作者回应测试质疑，聚焦 tick 停止 CPU 重做方案并控制刷新频率
contribution_opportunities:
- kind: testing
  description: 测量刷新点前移后的调度开销，验证 effective_cpu_util 读到的 RT/DL PELT 是否实际陈旧
- kind: discussion
  description: 界定 tick 停止 CPU 上 other-class 平均无人更新的真实影响与合适刷新点
- kind: review
  description: 审计新调用点频率控制与能否改为 tick 停/启事件驱动
generated_at: '2026-11-24T09:00:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-024-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261123-024</a>（今天）：**Tejun Heo（sched_ext 维护者）否定问题定性与修法**——认为补丁 overstates staleness：tick 运行时 `scx_tick()` 每 tick 都在更新，最多陈旧一个 tick，idle entry 也是，已比只按 load balancing 间隔更新的 fair 频繁得多；`update_other_load_avgs()` 不一定便宜，不该从调度热路径调用，甚至 sched_ext 已经更新得太频繁、应放慢节奏；真正的漏洞是 tick 已停的 CPU 上无人更新，而本补丁没有解决；并追问测试方式（读码还是有观测/测试）。无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-005-sched-ext-update-other-load-avgs-on-set-next-task-scx-and-id.html">sched-20261122-005</a>）`scx_switched_all()` 开启时，`scheduler_tick()` 跳过 `sched_balance_trigger()`，导致 `__update_blocked_others()` 不再运行，无法衰减 RT、DL、IRQ、HW pressure 负载平均。这些 other-class 负载平均随后依赖 `scx_tick()` 与 `set_next_task_scx()` 中 `SCX_RQ_CAN_STOP_TICK` 的转换来更新。v2 把 `update_other_load_avgs()` 前移到 `set_next_task_scx()` 入口并在切入 idle 时刷新，理由是若 `SCX_RQ_CAN_STOP_TICK` 长时间不变（如 tickless CPU 跨 idle/RT 区间保持置位，或在 tick 到来前/进入 idle 前的有限 slice 切换中保持清零），陈旧 RT/DL PELT 会被 `effective_cpu_util()`、`update_idle_rq_clock_pelt()` 读到。Tejun 则指出该问题描述夸大了陈旧范围，并认为热路径调用代价与更新频率方向反而是问题。

## 技术方案

v1（承接）：在 `set_next_task_scx()` 里显式用 `@update_load_avgs` 跟踪负载平均刷新：在 SNT_PICK 与 `SCX_RQ_CAN_STOP_TICK` 切换时调用 `update_other_load_avgs()`。

v2（承接，今日被评）：把 `update_other_load_avgs()` 前移到 `set_next_task_scx()` 入口（`SNT_REPICK` early return 之前、`ops.running()` 之前），使 `scx_bpf_cpuperf_set()` 等 BPF 回调看到最新 PELT，并覆盖 `SNT_REPICK`；同时在 `put_prev_task_scx()` 切换到 idle 类时刷新，使 `ops.update_idle()` 与 `update_idle_rq_clock_pelt()` 看到衰减后的指标。

**Tejun 今日指出的反对点**：

- 陈旧程度被夸大：tick 运行时 `scx_tick()` 每 tick 更新（idle entry 也更新），顶多陈旧一个 tick，已经比 fair 只在 load balance 间隔更新频繁得多。
- `update_other_load_avgs()` 不一定便宜，不应从 scheduling hot paths 调用；如果要说，sched_ext 已经更新得太频繁，应该把节奏放慢（pace it down）。
- 真正的漏洞是 tick 已停止的 CPU（nothing updates them），而本补丁没有解决这一点。
- 要求作者说明测试方式：读码，还是实际观测/测试到效果。

## 版本演进与当前进展

*current_version: v2（2026-11-22，`<20261122062121.4172437-1-penghuang@google.com>`）*。v1 当日发出后作者自查补强，同日发 v2：把刷新点前移到入口并覆盖 SNT_REPICK、补充 idle 切换路径。今日（11-23）Tejun Heo 回复质疑问题定性与方案方向；无 v3。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：明确不同意当前问题定性与修法：
  - 「I think this overstates the staleness. While the tick is running, scx_tick() updates them on every tick, so they're at most a tick old, at idle entry too. That's already a lot more often than fair, which updates them at load balancing intervals.」
  - 「update_other_load_avgs() isn't necessarily cheap and I don't think we want to call it from scheduling hot paths. If anything, sched_ext is already updating them too often and we should pace it down.」
  - 「The actual hole is CPUs with the tick stopped, where nothing updates them, and this patch doesn't address that.」
  - 「Also, how was this tested? Is this from reading the code, or was the effect observed or tested in some way?」
- 作者（Peng Huang）此前附 `Fixes: 22a920209ab6` 与 Cc: stable；今日尚未回应。
- 无其它维护者表态；当前方向实际上被维护者否定。

## 合入评估

*likelihood=low*。维护者认为当前方案解决的不是真正漏洞（tick 已停 CPU），反而在调度热路径增加不便宜且过频的更新。*blocking_issues*：① 问题定性需重做，聚焦 tick stopped 的 CPU 而非热路径 pick/idle；② 需评估/降低 `update_other_load_avgs()` 的调用频率与开销；③ 缺测试/观测数据（Tejun 直接追问）。*next_action*：作者回答 Tejun 关于测试的质疑，重新定位 tick-stopped CPU 的陈旧问题并给出不侵入热路径的方案。

## 效果评估

无量化数据；作者 v2 强调机制分析，未见 benchmark。Tejun 明确质疑是否有实际观测/测试到效果，并要求说明测试方式。属正确性修复（消除 tickless 下 other-class PELT 陈旧）的主张目前缺数据支撑。

## 我可以参与的点

- **testing**：在 tickless + scx_switched_all 场景测量 `update_other_load_avgs()` 前移后的调度开销（对比 per-pick 开销），并验证 `effective_cpu_util()` 读到的 RT/DL PELT 是否真的陈旧到影响决策。
- **discussion**：帮助界定「tick 停止的 CPU 上 other-class 负载平均无人更新」的真实影响范围与合适刷新点，回应 Tejun 的质疑。
- **review**：审计 `set_next_task_scx()`/`put_prev_task_scx()` 新增调用是否可被频率控制（如仅特定转换时刷新），以及是否能改为由 tick 停/启事件驱动。

## 参考链接

- lore thread (v2): https://lore.kernel.org/all/20261122062121.4172437-1-penghuang@google.com/
- v1: https://lore.kernel.org/all/20261122033316.2819845-1-penghuang@google.com/
- Tejun Heo 回复: https://lore.kernel.org/all/06baa96f105bbe10e6283e908f1240cb@kernel.org/
