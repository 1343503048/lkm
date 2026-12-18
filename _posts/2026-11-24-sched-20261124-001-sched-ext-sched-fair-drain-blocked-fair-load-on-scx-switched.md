---
id: sched-20261124-001
date: '2026-11-24'
subject: 'sched_ext, sched/fair: Drain blocked fair load on scx_switched_all'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122015729.2512645-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/cover.1795462673.git.penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Vincent Guittot
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261122015729.2512645-1-penghuang@google.com>
  date: '2026-11-22'
  summary: scx_switched_all() 期间 update_idle_rq_clock_pelt() 排除 cfs util_sum
  review_outcome: Vincent 指出只是掩盖问题，建议 drain blocked load 并清零 avg 残留 sum
- version: v2
  msgid: <cover.1795462673.git.penghuang@google.com>
  date: '2026-11-24'
  summary: 2 补丁：patch 1 清 tg 零 avg 传播残留 _sum；patch 2 在 scx_enable() 复用 __sched_balance_update_blocked_averages()
    排空 blocked/removed fair load；去掉 pelt.h workaround
  review_outcome: Vincent 对 patch 2/2 给 Reviewed-by 并建议跳过 patch 1/2；Tejun 认可 patch
    2/2 并请 Peter Zijlstra ack（走 sched_ext）
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等 Peter Zijlstra 对 patch 2/2 的 ack
  - patch 1/2 已同意 drop，可能需重发 standalone v3
  next_action: Tejun 经 sched_ext 树收取 patch 2/2（Vincent 已 Reviewed-by）
contribution_opportunities:
- kind: review
  description: 核对在 scx_enable() 持 rq lock 调用 __sched_balance_update_blocked_averages()
    的开销与 lockdep 断言
- kind: testing
  description: 在 scx_switched_all() 场景验证 blocked load 被排空、lost_idle_time 与 RT/DL PELT
    不再冻结
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 13
related_articles:
- sched-20261122-004
tags:
- sched_ext
- cfs
- eevdf
title: 'sched_ext, sched/fair: Drain blocked fair load on scx_switched_all'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。修复为在 `scx_switched_all()` 期间排除 `rq->cfs.avg.util_sum`（kernel/sched/pelt.h，+6/-1，`Fixes: f0e1a0643a59`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>（今天）：**v1 的 pelt.h workaround 被撤下，改为 v2 两补丁系列**。按 Vincent Guittot 意见，作者查明根因是（1）`scx_enable()` 切换时未被遍历的 leaf cfs_rq 里 `cfs_rq->removed` 未排空、（2）`update_tg_cfs_{util,runnable,load}()` 在 `delta_avg == 0` 时提前返回留下 `< divider` 的 `*_sum` 残留；v2 patch 1/2 清残留 `_sum`，patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环里复用 `__sched_balance_update_blocked_averages()` 一次排空。Vincent 对 patch 2/2 给 `Reviewed-by` 并建议跳过不需要的 patch 1/2，作者同意 drop；Tejun Heo 认为 patch 2/2 没问题、应走 sched_ext 并请 Peter Zijlstra ack。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>）`scx_switched_all()` 开启后：所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路。结果 `rq->cfs.avg.util_sum` 停止更新，保留切换到 SCX 之前的陈旧负载。当 CPU 随后进入 idle，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若陈旧的 cfs.avg.util_sum 加上活跃 RT/DL util_sum 达到 divider 阈值，`update_idle_rq_clock_pelt()` 就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。

今天 Vincent Guittot 指出 v1 只是「hid the underlying issue」：一旦所有 fair 任务切到 sched_ext，fair 的 blocked load 应被真正排空并向上传播，而不是继续留在 `rq->cfs.avg` 里。Peng Huang 顺着这一意见排查，确认 `rq->cfs.avg.util_sum` 之所以非零有两个原因：

1. **未遍历的兄弟 task group 与延迟的 `cfs_rq->removed`**：在 `scx_enable()` 之前退出（`task_dead_fair()`）或睡眠中迁移（`migrate_task_rq_fair()`）的任务，其负载/利用率通过 `remove_entity_load_avg()` 记在 `cfs_rq->removed` 中而不是当场扣减传播。`scx_enable()` 里 `switched_from_fair()` → `detach_task_cfs_rq()` 只沿「仍有活 fair 任务」的 cfs_rq 链遍历传播；任何已无 fair 任务的 CPU 或兄弟 cgroup cfs_rq 都不会被访问，其 `cfs_rq->removed` 未排空、`tg_se` 贡献仍留在 `rq->cfs.avg`。`__scx_switched_all` 置位后 `scheduler_tick()` 跳过 `sched_balance_trigger()`、fair 类被旁路，`__update_blocked_fair()` 再也不会运行去排空这些 leaf cfs_rq。
2. **小于 divider 的 `util_sum` 残留**：即使是被访问的链上，若 `tg_se->avg.util_avg` 已衰减到 0（而 `0 < tg_se->avg.util_sum < divider`）时子 gcfs_rq 的最后一个任务 detach，`update_tg_cfs_util()` 看到 `delta_avg == 0` 就提前返回，没有把 `tg_se->avg.util_sum` 从父 cfs_rq 中减去；独立 PELT 衰减截断与 `removed.util_avg` 的整数记账也会在 util_avg 归零后留下 `< divider` 的余量。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>）v1 的修法是在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 活跃时排除 CFS 负载：`u32 util_sum = scx_switched_all() ? 0 : rq->cfs.avg.util_sum;`，避免休眠 CFS 负载把 idle CPU 拖进 overutilized、卡住 `rq_clock_pelt()`；改动仅 kernel/sched/pelt.h +6/-1，语义只在 scx_switched_all 下生效。该方案在 v2 中被放弃。

v2 改为两补丁（kernel/sched/ext/ext.c、kernel/sched/fair.c、kernel/sched/sched.h，合计 +38/-14）：

- **patch 1/2 `sched/fair: Clear residual sums on zero task-group avg propagation`**（`Fixes: 7ceb77103001`，Suggested-by Vincent Guittot，Cc: stable）：在 `update_tg_cfs_util()/update_tg_cfs_runnable()/update_tg_cfs_load()` 中，`delta_avg == 0` 时不再无条件返回——若子 gcfs_rq 的 avg 非零则保持原样（保留父 cfs_rq divider 缩放 `new_sum = se->avg.*_avg * divider` 以维持 `period_contrib` 对齐），若子 avg 已为 0 且 `se` 仍有非零 `_sum` 则继续执行以把残留 `_sum` 从 `se` 与父 cfs_rq 中清掉。
- **patch 2/2 `sched_ext, sched/fair: Drain blocked load on scx_switched_all`**（`Fixes: f0e1a0643a59`，Suggested-by Vincent Guittot，Cc: stable）：把 `__sched_balance_update_blocked_averages()` 改为非 static 并在 `sched.h` 导出、加 `lockdep_assert_rq_held(rq)`；在 `scx_root_enable_workfn()` 的 per-CPU `scx_switched_all()` 循环中（已持 rq lock、已 `update_rq_clock(rq)`、已 `dl_server_detach_bw(&rq->fair_server)`）调用它，排空 pending `cfs_rq->removed` 并传播 task-group 负载。

## 版本演进与当前进展

*current_version: v2（2026-11-24，`<cover.1795462673.git.penghuang@google.com>`，2 补丁）*。

- **v1**（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）：pelt.h 单点 workaround，当日无 review。
- **v2**（今天）：去掉 pelt.h workaround；按 Vincent 建议拆为 patch 1/2（清残留 `_sum`）+ patch 2/2（复用 `__sched_balance_update_blocked_averages()` 一次排空）。随后 Vincent 明确「If patch 1/2 is not needed for scx_switched_all() case, I suggest to skip it」，作者回复同意 drop patch 1/2，并告知 Tejun：patch 2/2 可单独干净应用且带 Vincent 的 Reviewed-by，请求直接收取或等单独的 v3。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：否定 v1 的头痛医头——「that hid the underlying issue」，要求复用 `__update_blocked_fair()` 并处理 `util_avg == 0` 而 `util_sum != 0` 的残留（建议用 `delta_sum = gcfs_rq->avg.util_sum - se->avg.util_sum`）。对 v2 patch 2/2 给出 `Reviewed-by: Vincent Guittot`；对 patch 1/2 认为 fair 任务在场时后续衰减本就会把 `*_sum` 清零，「I suggest to skip this patch if it's not needed for scx_switched_all() case」。
- **Tejun Heo（sched_ext 维护者）**：确认方向——`__update_blocked_fair()` 本就做 bottom-up 遍历、flush `cfs_rq->removed` 并向上传播，只是 `scx_switched_all()` 后不再运行；在切换完成后跑一遍即可解决 #1。质疑 #2 的残留量是否足以影响 `update_idle_rq_clock_pelt()`（「fair can leave similar leftovers behind once the avgs reach zero」）。最终对 patch 2/2 表态「This looks fine to me and this probably should go through sched_ext too. Can you please ack?」并 @Peter Zijlstra。
- 作者 Peng Huang 回应：确认 v2 正是 Vincent 建议的一遍排空；#2 单独看很小（`< divider`，即每个刚衰减完的 group `< 1/1024` capacity），`#1` 才是复现中的真正元凶；拆出 patch 1/2 只为让 `cfs_rq_is_decayed()` 在纯 fair 场景下也能正确清掉残留，patch 2/2 单独即可解决 sched_ext 问题。
- 无 NAK。剩余分歧仅在 patch 1/2 是否值得保留（已同意 drop）。

## 合入评估

*likelihood=high*。根因分析获 sched/fair 与 sched_ext 两位维护者认可，patch 2/2 已有 Vincent 的 Reviewed-by，Tejun 明确愿经 sched_ext 树收取，仅待 Peter Zijlstra ack。*blocking_issues*：等 Peter Zijlstra 对 patch 2/2 的 ack；patch 1/2 已同意 drop，可能需要作者重发仅含 patch 2/2 的 v3 或由 Tejun 直接 pick。*next_action*：Tejun 经 sched_ext 树收取 patch 2/2（含 Cc: stable），或作者发 standalone v3。

## 效果评估

无 benchmark 数字。作者给出量级判断：原因 #2 单独贡献 `< divider`（`< 1/1024` per recently-decayed group），不足以触发 `update_idle_rq_clock_pelt()` 的 overutilized 判定；#1（未排空的 `cfs_rq->removed` 与未访问 cfs_rq）才是其复现中导致 `rq_clock_pelt()` 卡住、RT/DL 负载平均冻结的真正原因。属机制分析，未见独立测试数据。

## 我可以参与的点

- **review**：核对在 `scx_enable()` 持 rq lock 且 `update_rq_clock()` 之后调用 `__sched_balance_update_blocked_averages()` 的 lockdep 断言是否在所有调用路径成立；确认 `scx_switched_all()` 不是 partial mode 时不会误排空仍需 fair 使用的负载。
- **testing**：在 `scx_switched_all()` 的 scx 调度器上复现 v1 描述的 idle rq_clock_pelt 冻结场景，验证 patch 2/2 后 `lost_idle_time`/RT-DL PELT 不再异常，并确认 patch 1/2 drop 后无残留副作用。

## 参考链接

- lore thread（v1）: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
- v2 cover: https://lore.kernel.org/all/cover.1795462673.git.penghuang@google.com/
- patch 2/2: https://lore.kernel.org/all/2b1ef28e12d12a1f894827b951910c1979d54d45.1795462673.git.penghuang@google.com/
- Vincent Reviewed-by: https://lore.kernel.org/all/CAKfTPtAkNzqFbNsw2YKoNCsqzpC0wEs_LTrV0S_TU-FvDPu21g@mail.gmail.com/
- Tejun 请 Peter ack: https://lore.kernel.org/all/322ab097a3e7c2dbae960aee2e8b4573@kernel.org/
