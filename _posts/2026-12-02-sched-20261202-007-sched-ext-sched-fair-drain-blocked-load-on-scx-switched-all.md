---
id: sched-20261202-007
date: '2026-12-02'
subject: 'sched_ext, sched/fair: Drain blocked load on scx_switched_all'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261202060113.1950478-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261202060113.1950478-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Vincent Guittot
- Tejun Heo
current_version: v3
patch_series:
- version: v1
  msgid: <20261122015729.2512645-1-penghuang@google.com>
  date: '2026-11-22'
  summary: scx_switched_all() 期间 update_idle_rq_clock_pelt() 排除 cfs util_sum
  review_outcome: Vincent 否定为掩盖问题，要求 drain blocked load
- version: v2
  msgid: <cover.1795462673.git.penghuang@google.com>
  date: '2026-11-24'
  summary: 两补丁：清残留 _sum + scx_enable() 复用 __sched_balance_update_blocked_averages()
  review_outcome: Vincent R-b patch 2/2 并建议 skip patch 1/2；Tejun 愿走 sched_ext 并请 Peter
    ack
- version: v3
  msgid: <20261202060113.1950478-1-penghuang@google.com>
  date: '2026-12-02'
  summary: drop patch 1/2，standalone 单补丁保留 Vincent R-b，rebase 到 sched_ext/for-7.4-fixes
  review_outcome: 等 Peter 对导出 __sched_balance_update_blocked_averages() 的 ack
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等 Peter Zijlstra 对导出 __sched_balance_update_blocked_averages() 的 ack
  - 上游 commit 未获取到
  next_action: Tejun 经 sched_ext/for-7.4-fixes 收取 standalone patch 并回 stable
contribution_opportunities:
- kind: testing
  description: 在 scx_switched_all() 调度器复现 idle rq_clock_pelt 冻结并验证 v3 修复
- kind: review
  description: 核对 scx_enable 持 rq lock 调用 helper 的顺序与导出约定，协助 Peter ack
- kind: discussion
  description: 如仍偶现残留，提供 trace 确认是否需要推进被 drop 的 patch 1/2
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-004
- sched-20261124-001
tags:
- sched_ext
- cfs
title: 'sched_ext, sched/fair: Drain blocked load on scx_switched_all'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。v1 在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 时排除 `rq->cfs.avg.util_sum`（pelt.h，`Fixes: f0e1a0643a59`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>：v1 的 pelt.h workaround 被撤下，改为 v2 两补丁——patch 1/2 清 `update_tg_cfs_*()` 在 `delta_avg == 0` 时残留的 `< divider` 的 `*_sum`，patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环里复用 `__sched_balance_update_blocked_averages()` 一次排空；Vincent 对 patch 2/2 给 `Reviewed-by` 并建议跳过 patch 1/2，作者同意 drop；Tejun 认为 patch 2/2 没问题、应走 sched_ext 并请 Peter Zijlstra ack。
- sched-20261202（今天）：**v3 发出——按 Vincent 意见 drop v2 patch 1/2，仅保留经 `Reviewed-by: Vincent Guittot` 的 patch 2/2，重发为 standalone 单补丁**（`[PATCH v3]`），rebase 到 `sched_ext/for-7.4-fixes`；diff 在 `scx_enable()` 的 per-CPU 循环中 `dl_server_detach_bw(&rq->fair_server)` 后调用 `__sched_balance_update_blocked_averages(rq)`，并导出该函数（`kernel/sched/ext/ext.c` +9/-5、`fair.c` +7/-1、`sched.h` +1）。补丁说明 Peter 在 v2 被 Tejun 请求对导出 `__sched_balance_update_blocked_averages()` 给 ack；本日缓存尚无 Peter 或 Tejun 的新回帖。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>）`scx_switched_all()` 开启后：所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路，`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载。当 CPU 随后进入 idle，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若与活跃 RT/DL util_sum 叠加达到 divider 阈值，就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。

根因（Vincent 指出 v1 只是「hid the underlying issue」后查明）：（1）在 `scx_enable()` 之前退出或睡眠中迁移的任务，其负载通过 `remove_entity_load_avg()` 记在 `cfs_rq->removed` 中，`switched_from_fair()`/`detach_task_cfs_rq()` 只沿仍有活 fair 任务的 cfs_rq 链传播，未访问的 leaf cfs_rq 的 `removed` 不会排空；`__scx_switched_all` 置位后 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_fair()` 再也不运行。（2）`update_tg_cfs_{util,runnable,load}()` 在 `delta_avg == 0` 时提前返回会留下 `< divider` 的 `*_sum` 残留（单独影响很小，`< 1/1024` per recently-decayed group）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>）v1 的 pelt.h workaround 在 v2 被放弃；v2 的两补丁方案中 patch 1/2（`sched/fair: Clear residual sums on zero task-group avg propagation`）按 Vincent 建议 drop。当前 v3 为 standalone 单补丁（`Fixes: f0e1a0643a59`，`Suggested-by: Vincent Guittot`，`Cc: stable`，`Reviewed-by: Vincent Guittot`）：

- `kernel/sched/fair.c`：把 `__sched_balance_update_blocked_averages()` 改为非 static 并加 `lockdep_assert_rq_held(rq)`；`kernel/sched/sched.h` 导出声明。
- `kernel/sched/ext/ext.c`：在 `scx_root_enable_workfn()` 的 per-CPU `scx_switched_all()` 循环中（已持 rq lock、已 `update_rq_clock(rq)`、已 `dl_server_detach_bw(&rq->fair_server)`）调用 `__sched_balance_update_blocked_averages(rq)`，一次排空 pending `cfs_rq->removed` 并传播 task-group 负载；同时更新注释说明在切换完全提交、周期 fair blocked-load 更新停止后排空剩余 blocked/removed 负载。
- 变更统计：`kernel/sched/ext/ext.c | 9 ++++-----`、`kernel/sched/fair.c | 7 ++++++-`、`kernel/sched/sched.h | 1 +`（合计 +11/-6）。

## 版本演进与当前进展

*current_version: v3（2026-12-02，`<20261202060113.1950478-1-penghuang@google.com>`，standalone 单补丁）*。

- v1（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）：pelt.h 单点 workaround，当日无 review（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>）。
- v2（2026-11-24，`<cover.1795462673.git.penghuang@google.com>`）：两补丁；Vincent 给 patch 2/2 `Reviewed-by`、建议 skip patch 1/2；Tejun 认可并请 Peter ack；作者同意 drop patch 1/2（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>）。
- v3（今天）：drop v2 patch 1/2，重发为 standalone 单补丁，收集 Vincent `Reviewed-by`，rebase 到 `sched_ext/for-7.4-fixes`。尚无新 review 或合入消息。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v1 被否（只掩盖问题），要求排空 blocked/removed fair load；v2 对 patch 2/2 给 `Reviewed-by: Vincent Guittot`，建议跳过 patch 1/2（「If patch 1/2 is not needed for scx_switched_all() case, I suggest to skip it」）；v3 沿用其 `Reviewed-by`。
- **Tejun Heo（sched_ext 维护者）**：v2 时确认方向——`__update_blocked_fair()` 本就 bottom-up 遍历、flush `cfs_rq->removed` 并传播，只是 `scx_switched_all()` 后不再运行；认为 patch 2/2「looks fine to me and this probably should go through sched_ext too. Can you please ack?」并 @ Peter Zijlstra；v3 说明 Tejun 认为可走 sched_ext 并等 Peter 对导出函数的 ack。
- **Peter Zijlstra（sched 维护者）**：被请 ack 导出 `__sched_balance_update_blocked_averages()`；本日缓存未见回复。
- 无 NAK；唯一待办是 Peter 对导出 helper 的 ack，以及由 Tejun 经 sched_ext 树收取。

## 合入评估

*likelihood=high*。根因分析已获 sched/fair 与 sched_ext 两位维护者认可，v3 已是干净 standalone 补丁、带 Vincent 的 `Reviewed-by` 与 `Suggested-by`、`Fixes`+`Cc: stable`，且作为 v3 重发正回应 Tejun 的收取路径；仅剩 Peter 对导出函数的 ack。*blocking_issues*：① 等 Peter Zijlstra 对导出 `__sched_balance_update_blocked_averages()` 的 ack；② 尚无实际合入 commit（`upstream_commit` 未获取到）。*next_action*：Tejun 经 sched_ext/for-7.4-fixes（或 Peter ack 后）收取该 standalone patch，并回 stable。

## 效果评估

无 benchmark 数字。作者给出量级判断：原因 #2 单独贡献 `< divider`（`< 1/1024` per recently-decayed group），不足以触发 `update_idle_rq_clock_pelt()` 的 overutilized 判定；#1（未排空的 `cfs_rq->removed` 与未访问 cfs_rq）才是其复现中导致 `rq_clock_pelt()` 卡住、RT/DL 负载平均冻结的真正原因。属机制分析，本日无新增测试数据。

## 我可以参与的点

- **testing**：在 `scx_switched_all()` 的 BPF 调度器上复现 idle `rq_clock_pelt()` 冻结场景（scx_enable 前有任务退出/睡眠迁移、随后 CPU idle 且叠加 RT/DL 负载），验证 v3 后 `lost_idle_time` 与 RT/DL PELT 不再冻结，并确认 per-CPU 循环内调用 `__sched_balance_update_blocked_averages()` 在 partial mode 不会误排空仍需 fair 使用的负载。
- **review**：核对 `scx_root_enable_workfn()` 中 `lockdep_assert_rq_held(rq)` 与 `update_rq_clock()`/`dl_server_detach_bw()` 顺序在所有路径成立，及导出 helper 的命名/头文件放置是否符合 sched 树约定（帮助 Peter 完成 ack）。
- **discussion**：若后续 `random_mix`/PELT 场景仍偶现残留，可提供 trace 数据确认是否需要推进被 drop 的 patch 1/2。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261202060113.1950478-1-penghuang@google.com/
- v2 cover: https://lore.kernel.org/all/cover.1795462673.git.penghuang@google.com/
- v1 补丁: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
- Vincent Reviewed-by: https://lore.kernel.org/all/CAKfTPtAkNzqFbNsw2YKoNCsqzpC0wEs_LTrV0S_TU-FvDPu21g@mail.gmail.com/
- Tejun 请 Peter ack: https://lore.kernel.org/all/322ab097a3e7c2dbae960aee2e8b4573@kernel.org/
