---
id: sched-20261217-016
date: '2026-12-17'
subject: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261209033523.680024-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261217074640.4124384-2-soolaugust@gmail.com/
authors:
- Peng Huang
maintainers_involved: []
current_version: v4
patch_series:
- version: v1
  msgid: <20261122015729.2512645-1-penghuang@google.com>
  date: '2026-11-22'
  summary: update_idle_rq_clock_pelt() 中 scx_switched_all() 时排除 rq->cfs.avg.util_sum（被
    Vincent 否定为掩盖问题）
  review_outcome: Vincent 否定，要求从根因 flush removed
- version: v2
  msgid: <cover.1795462673.git.penghuang@google.com>
  date: '2026-11-24'
  summary: 两补丁：清 residual sums + 在 scx_enable per-CPU 循环复用 __sched_balance_update_blocked_averages()
  review_outcome: Vincent R-b patch 2/2 并建议 drop patch 1/2；Tejun 同意走 sched_ext
- version: v3
  msgid: <20261202060113.1950478-1-penghuang@google.com>
  date: '2026-12-02'
  summary: drop patch 1/2，standalone 单补丁，rebase sched_ext/for-7.4-fixes
  review_outcome: 等 Peter 对导出 helper 的 ack
- version: v4
  msgid: <20261209033523.680024-1-penghuang@google.com>
  date: '2026-12-09'
  summary: 按 Peter 意见重写为一次性 flush pending cfs_rq->removed 并传播到 rq->cfs.avg；代码同 v3
  review_outcome: zhidao su 今日报告 throttled cfs_rq 未被 flush 的覆盖性疑点
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需 Peter Zijlstra 对导出 __sched_balance_update_blocked_averages()（或改更窄 helper）给 ack
  - zhidao su 指出 throttled 且无排队任务的 cfs_rq 不在 leaf_cfs_rq_list、flush 未覆盖，需作者回应/验证
  - 维护者尚未对 v4 明确表态
  next_action: 作者回应覆盖性疑点或补 tg_unthrottle_up() flush；等待 Peter ack 后由 Tejun 经 sched_ext/for-7.4-fixes
    收取
contribution_opportunities:
- kind: testing
  description: 构造 throttled 无排队任务产生 removed 后切换 scx_switched_all 的场景，验证是否残留 removed/util_sum
- kind: testing
  description: 在 CFS_BANDWIDTH + scx_switched_all 上验证 tg_unthrottle_up() 路径是否仍需 flush
- kind: review
  description: 评估是否需在 tg_unthrottle_up()/scx_enable 循环补 per-cfs_rq flush，以及导出 helper
    vs 更窄 helper 的取舍
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-004
- sched-20261124-001
- sched-20261202-007
- sched-20261209-003
tags:
- sched_ext
- cfs
- cgroup
- regression
title: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。v1 在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 时排除 `rq->cfs.avg.util_sum`（pelt.h，`Fixes: f0e1a0643a59`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>：v1 的 pelt.h workaround 被撤下，改为 v2 两补丁——patch 1/2 清 `update_tg_cfs_*()` 在 `delta_avg == 0` 时残留的 `< divider` 的 `*_sum`，patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环里复用 `__sched_balance_update_blocked_averages()` 一次排空；Vincent 对 patch 2/2 给 `Reviewed-by` 并建议跳过 patch 1/2，作者同意 drop；Tejun 认为 patch 2/2 没问题、应走 sched_ext 并请 Peter Zijlstra ack。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：v3 按 Vincent 意见 drop v2 patch 1/2，仅保留带 `Reviewed-by: Vincent Guittot` 的 patch 2/2，重发为 standalone 单补丁并 rebase 到 `sched_ext/for-7.4-fixes`；在 `scx_enable()` 的 per-CPU 循环中 `dl_server_detach_bw(&rq->fair_server)` 后调用导出的 `__sched_balance_update_blocked_averages(rq)`；等待 Peter Zijlstra 对导出该 helper 的 ack。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-003-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261209-003</a>：**v4 发出**——按 Peter Zijlstra 的意见重写 subject、changelog 与注释，明确这里不是「decay blocked load 直到 `has_blocked_load == 0`」，而是**一次性 flush 空 cfs_rq 上 pending 的 `cfs_rq->removed` 条目并传播到 `rq->cfs.avg`**；单次调用 `__sched_balance_update_blocked_averages()` 由 `__update_blocked_fair()` 自底向上走 leaf cfs_rq 扣除 pending removed 条目并在一趟内传播 `util_avg/util_sum` 到 root；作者询问是否需要更窄的 helper，当日无新 review 回复。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-016-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261217-016</a>（今天）：**zhidao su 报告实测覆盖性疑点**——在 7.1 树（QEMU 单 vCPU、`CFS_BANDWIDTH`、`cpu.max=1ms/100ms`、scx_simple）上，per-CPU flush 确实在 `__scx_switched_all` 置位后执行一次；但被 throttle 且无排队的 cfs_rq 已被 `tg_throttle_down()` 从 `rq->leaf_cfs_rq_list` 摘除，flush 从不访问它（从 throttle 到 SCXFLUSH 及之后其指针未变，未见对该 cfs_rq 的 `update_cfs_rq_load_avg()`）。作者未能构造「该 cfs_rq 上实际持有 removed entries」的情形，因此这只是覆盖性观察、不能证明存在 stale util_sum；询问是否应在 `tg_unthrottle_up()` 中做 per-cfs_rq flush，或 throttle 的 cfs_rq 由于其存在原因不会持有 removed entries。作者 Peng Huang 今日未回复。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>、<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a> 与 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-003-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261209-003</a>）`scx_switched_all()` 开启后所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路，`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载。CPU 随后进入 idle 时，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若与活跃 RT/DL util_sum 叠加达到 divider 阈值，就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。根因（Vincent 指出 v1 只是「hid the underlying issue」后查明）：① 在 `scx_enable()` 之前退出或睡眠中迁移的任务，其负载通过 `remove_entity_load_avg()` 记在 `cfs_rq->removed` 中，`switched_from_fair()`/`detach_task_cfs_rq()` 只沿仍有活 fair 任务的 cfs_rq 链传播，未访问的 leaf cfs_rq 的 `removed` 不会排空；`__scx_switched_all` 置位后 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_fair()` 再也不运行。② `update_tg_cfs_{util,runnable,load}()` 在 `delta_avg == 0` 时提前返回会留下 `< divider` 的 `*_sum` 残留（单独影响很小，`< 1/1024` per recently-decayed group）。

v4 重新界定了问题语义——真正需要修的是「空 cfs_rq 上 pending 的 `cfs_rq->removed` 条目从未被 flush 并传播到 `rq->cfs.avg`」，而非「decay blocked load」：因为到开关完成时 `switched_from_fair()` 已经把每个 live fair 任务（可运行和睡眠）都 detach 并向上传播；没有 fair 任务留在任何 cfs_rq 上继续 decay。一旦 `__scx_switched_all` 置位，`sched_tick()` 跳过 `sched_balance_trigger()` 且 fair_sched_class 被跳过，陈旧的 `rq->cfs.avg.util_sum` 冻结，可在 `update_idle_rq_clock_pelt()` 中与活跃 RT/DL util_sum 叠加达到 divider，抬高 `rq->lost_idle_time` 并卡住 `rq_clock_pelt()`。

**今天 zhidao su 提出的覆盖性疑点**：被 CPU bandwidth throttled 且没有 queued task 的 cfs_rq 会被 `tg_throttle_down()` 从 `rq->leaf_cfs_rq_list` 取下，因此 `__update_blocked_fair()` 的 flush 不会遍历到它；而 `tg_unthrottle_up()` 重新把 cfs_rq 加到 leaf list 时也不做 flush，`__scx_switched_all` 之后 fair 更新停止，该 cfs_rq 的 `removed`（若存在）将再无机会排空。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a> 与 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-003-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261209-003</a>）

- v1：在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 时排除 `rq->cfs.avg.util_sum`（pelt.h workaround），`Fixes: f0e1a0643a59`、`Cc: stable`；随后被 Vincent 否定为掩盖问题。
- v2 两补丁：patch 1/2 清理 `update_tg_cfs_*()` 在 `delta_avg == 0` 时残留的 `< divider` 的 `*_sum`；patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环中复用 `__sched_balance_update_blocked_averages()` 一次排空。Vincent 对 patch 2/2 给 R-b 并建议跳过 patch 1/2，作者同意 drop；Tejun 同意 patch 2/2 走 sched_ext。
- v3 standalone 单补丁（`Fixes: f0e1a0643a59`，`Suggested-by: Vincent Guittot`，`Cc: stable`，`Reviewed-by: Vincent Guittot`）：`kernel/sched/fair.c` 将 `__sched_balance_update_blocked_averages()` 改为非 static 并加 `lockdep_assert_rq_held(rq)`，`sched.h` 导出声明；`kernel/sched/ext/ext.c` 在 `scx_root_enable_workfn()` 的 per-CPU `scx_switched_all()` 循环中（已持 rq lock、`update_rq_clock(rq)`、`dl_server_detach_bw(&rq->fair_server)` 之后）调用该 helper 一次；合计 +11/−6。
- v4（3 文件 +12/−1）：实质代码与 v3 相同，按 Peter 意见重写 subject/changelog/ext.c 注释为「flush pending `cfs_rq->removed` entries on empty cfs_rqs and propagate them to `rq->cfs.avg` in one pass before periodic fair updates stop」；给 `__sched_balance_update_blocked_averages()` 加说明注释与 `lockdep_assert_rq_held(rq)`；changelog 明确只需一次调用（`__update_blocked_fair()` 自底向上遍历 leaf cfs_rq、扣除 pending removed 并在同一趟传播到 root），不必等到 `has_blocked_load == 0`。

**今日讨论的可能后续方向（尚未成补丁）**：zhidao su 询问是否应在 `tg_unthrottle_up()` 重新把 cfs_rq 加入 leaf list 时做 per-cfs_rq flush（或是否有理由认为 throttled cfs_rq 不可能持有 removed entries）；这直接关系到「空 cfs_rq 覆盖完全」的设计目标。

## 版本演进与当前进展
*current_version: v4（2026-12-09，`<20261209033523.680024-1-penghuang@google.com>`，单补丁）*。

- v1（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）：pelt.h workaround；Vincent 否定。
- v2（2026-11-24 cover，`<cover.1795462673.git.penghuang@google.com>`）：两补丁；Vincent R-b patch 2/2 并建议 drop patch 1/2；Tejun 愿走 sched_ext 并请 Peter ack。
- v3（2026-12-02，`<20261202060113.1950478-1-penghuang@google.com>`）：drop patch 1/2，standalone 单补丁，rebase 到 `sched_ext/for-7.4-fixes`；等 Peter 对导出的 ack。
- v4（2026-12-09，`<20261209033523.680024-1-penghuang@google.com>`）：按 Peter 意见重写语义与注释，保留 Vincent R-b（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-003-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261209-003</a>）。
- 2026-12-17（今天）：zhidao su 在 v4 线程给出 7.1 树上的覆盖性测试观察并提出 `tg_unthrottle_up()` flush 疑问；作者尚未回复，无 v5。

## Maintainer 意见与讨论焦点
- **Vincent Guittot（sched/fair 维护者）**：此前否定 v1 的 pelt.h workaround，要求从根因 flush removed；对 v2 patch 2/2 给 `Reviewed-by` 并建议 drop patch 1/2；v3/v4 保留其 R-b。今日未发言。
- **Peter Zijlstra（sched 维护者）**：v4 changelog 注明按他的意见重写了 subject/changelog/注释；此前 v2/v3 阶段需其对导出 `__sched_balance_update_blocked_averages()` 给 ack，今日缓存未见明确 ack。
- **Tejun Heo（sched_ext 维护者）**：此前认为 patch 2/2 没问题、应走 sched_ext 并请 Peter ack；今日无新表态。
- **zhidao su（测试者，Xiaomi）**：今日指出 throttled 且无排队任务的 cfs_rq 被 `tg_throttle_down()` 摘除后 flush 不会访问它，且未能构造其持有 removed entries 的实例；提出 `tg_unthrottle_up()` per-cfs_rq flush 的可能方向。
- 未决/分歧：导出通用 `__sched_balance_update_blocked_averages()` 是否可接受（或换更窄 helper）；throttled cfs_rq 的 removed entries 覆盖是否真实存在缺口。

## 合入评估
*likelihood=medium*。根因清晰、v4 语义与注释经 Peter 反馈修正，带 Vincent `Reviewed-by` 与 `Cc: stable`，改动很小；但今日新增的 throttled cfs_rq 覆盖性疑点尚未得到作者回应，且导出的通用 helper 仍需 Peter ack。*blocking_issues*：① 需 Peter Zijlstra 对导出 `__sched_balance_update_blocked_averages()`（或改用更窄 helper）给 ack；② 需回答/验证 zhidao su 的 throttled cfs_rq 未覆盖问题（以及是否要加 `tg_unthrottle_up()` flush）；③ 维护者尚未对 v4 明确表态。*next_action*：作者回应覆盖性疑点（或补 `tg_unthrottle_up()` 路径），等待 Peter ack 后由 Tejun 经 `sched_ext/for-7.4-fixes` 收取并回 stable。

## 效果评估
- 本系列无 benchmark 数据；v4 以代码路径论证单次 flush 足够：`__update_blocked_fair()` 自底向上遍历 leaf cfs_rq（`!CONFIG_FAIR_GROUP_SCHED` 时直接更新 `rq->cfs`）、扣除 pending `cfs_rq->removed` 并在同一趟传播 `util_avg/util_sum` 到 root。属正确性修复。
- 今天 zhidao su 的运行时观察（7.1 树，QEMU 单 vCPU，`CFS_BANDWIDTH`，`cpu.max=1ms/100ms`，scx_simple）：per-CPU flush 在 `__scx_switched_all` 后执行一次；throttled 且无 queued task 的 cfs_rq 未被 flush 访问（其指针从 throttle 到 SCXFLUSH 及之后未变，无该 cfs_rq 的 `update_cfs_rq_load_avg()`）；未能构造其含 removed entries 的场景，因此只是覆盖性观察。

## 我可以参与的点
- **testing**：构造「cgroup 被 throttle 且无排队任务 → 任务在 throttle 期间 exit/迁移产生 `removed` → 随后 `scx_switched_all` 切换」的场景，验证该 cfs_rq 是否真的残留 removed entries 与 `rq->cfs.avg.util_sum` 是否偏高。
- **testing**：在 `CFS_BANDWIDTH` + `scx_switched_all` 调度器上验证 `tg_unthrottle_up()` 路径（切换后 unthrottle 的组）是否仍需要 flush，为 zhidao su 的疑问提供数据。
- **review**：审阅是否应在 `tg_unthrottle_up()` 或 `scx_enable()` 循环中补充 per-cfs_rq flush，以及导出 helper 与更窄 helper 的取舍；核对调用点 rq lock/`update_rq_clock()` 顺序。

## 参考链接
- v4 补丁（被回复的线程根）: https://lore.kernel.org/all/20261209033523.680024-1-penghuang@google.com/
- zhidao su 覆盖性观察（今天）: https://lore.kernel.org/all/20261217074640.4124384-2-soolaugust@gmail.com/
- v3 补丁: https://lore.kernel.org/all/20261202060113.1950478-1-penghuang@google.com/
- v2 cover: https://lore.kernel.org/all/cover.1795462673.git.penghuang@google.com/
- v1 补丁: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
