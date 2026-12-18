---
id: sched-20261216-008
date: '2026-12-16'
subject: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261209033523.680024-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261209033523.680024-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved:
- Tejun Heo
- Vincent Guittot
- Peter Zijlstra
current_version: v4
patch_series:
- version: v1
  msgid: <20261122015729.2512645-1-penghuang@google.com>
  date: '2026-11-22'
  summary: update_idle_rq_clock_pelt() 在 scx_switched_all() 时排除 cfs util_sum（pelt.h
    workaround）
  review_outcome: Vincent 否定为掩盖问题，要求 drain blocked load
- version: v2
  msgid: <cover.1795462673.git.penghuang@google.com>
  date: '2026-11-24'
  summary: 两补丁：清残留 _sum + scx_enable() 复用 __sched_balance_update_blocked_averages()
  review_outcome: Vincent R-b patch 2/2 并建议 drop patch 1/2；Tejun 愿走 sched_ext 并请 Peter
    ack
- version: v3
  msgid: <20261202060113.1950478-1-penghuang@google.com>
  date: '2026-12-02'
  summary: drop patch 1/2，standalone 单补丁并 rebase 到 sched_ext/for-7.4-fixes，保留 Vincent
    R-b
  review_outcome: 等待 Peter 对导出 __sched_balance_update_blocked_averages() 的 ack
- version: v4
  msgid: <20261209033523.680024-1-penghuang@google.com>
  date: '2026-12-09'
  summary: 按 Peter 意见重写 subject/changelog/注释为一次 flush pending cfs_rq->removed 并传播到
    rq->cfs.avg；保留 fair_server 注释、修正函数名、rebase 到 for-7.4-fixes
  review_outcome: 12-16 Peter Zijlstra Acked-by；Tejun Heo Applied to sched_ext/for-7.5（附加
    Peter Acked-by）；Vincent Guittot Reviewed-by 保留
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: sched_ext/for-7.5
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched_ext/for-7.5 进入主线，并评估按 Fixes f0e1a0643a59 回 stable
contribution_opportunities:
- kind: testing
  description: 在 scx_switched_all 场景复现 pending removed flush/PELT 冻结并验证合入版本与 stable
    候选
- kind: review
  description: 核对 helper 调用时 rq lock/时钟顺序与 has_blocked_load 残留语义
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261122-004
- sched-20261124-001
- sched-20261202-007
- sched-20261209-003
tags:
- sched_ext
- cfs
title: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结的问题：`scx_switched_all()` 时 fair 任务全部迁到 sched_ext、`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载；CPU 进 idle 时 `update_idle_rq_clock_pelt()` 仍累加这份休眠负载，一旦与活跃 RT/DL 负载叠加达到阈值就把 rq 判为 overutilized，持续累加 `lost_idle_time` 并冻结 `rq_clock_pelt()`，从而连带冻结 RT/DL 的 PELT 更新。v1 在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 时排除 `rq->cfs.avg.util_sum`（pelt.h，`Fixes: f0e1a0643a59`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>：v1 的 pelt.h workaround 被撤下，改为 v2 两补丁——patch 1/2 清 `update_tg_cfs_*()` 在 `delta_avg == 0` 时残留的 `< divider` 的 `*_sum`，patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环里复用 `__sched_balance_update_blocked_averages()` 一次排空；Vincent 对 patch 2/2 给 `Reviewed-by` 并建议跳过 patch 1/2，作者同意 drop；Tejun 认为 patch 2/2 没问题、应走 sched_ext 并请 Peter Zijlstra ack。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：v3 按 Vincent 意见 drop v2 patch 1/2，仅保留带 `Reviewed-by: Vincent Guittot` 的 patch 2/2，重发为 standalone 单补丁并 rebase 到 `sched_ext/for-7.4-fixes`；在 `scx_enable()` 的 per-CPU 循环中 `dl_server_detach_bw(&rq->fair_server)` 后调用导出的 `__sched_balance_update_blocked_averages(rq)`；等待 Peter Zijlstra 对导出该 helper 的 ack，当日无新回帖。
- sched-20261209（今天）：**v4 发出**——按 Peter Zijlstra 的意见重写 subject、changelog 与注释，明确这里不是「decay blocked load 直到 `has_blocked_load == 0`」，而是**一次性 flush 空 cfs_rq 上 pending 的 `cfs_rq->removed` 条目并传播到 `rq->cfs.avg`**：`switched_from_fair()` 已把全部存活 fair 任务（runnable 与 sleeping）detach，此处没有 sleeping 任务负载可供 decay；单次调用 `__sched_balance_update_blocked_averages()` 由 `__update_blocked_fair()` 自底向上走 leaf cfs_rq（`!CONFIG_FAIR_GROUP_SCHED` 时直接更新 `rq->cfs`）扣除 pending removed 条目并在一趟内传播 `util_avg/util_sum` 到 root `rq->cfs`，无需再调用（`has_blocked_load` 可能因 RT/DL/IRQ/hw 平均值或舍入残留保持置位）。同时保留原有 fair_server 注释、修正过时函数名、rebase 到 `sched_ext/for-7.4-fixes`（c65f28c86c4b）。作者在回帖中询问是否需要改用更窄的 helper 替代调用 `__sched_balance_update_blocked_averages()`，当日无新 review 回复。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-008-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261216-008</a>（今天）：Tejun Heo ping 后 Peter Zijlstra 给出 Acked-by，Tejun 当日将补丁 Applied 到 sched_ext/for-7.5（附加 `Acked-by: Peter Zijlstra (Intel)`）；此前等待的 `__sched_balance_update_blocked_averages()` 导出 ack 随合入解决。

## 背景与问题
- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：`scx_switched_all()` 开启后所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路，`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载。CPU 随后进入 idle 时，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若与活跃 RT/DL util_sum 叠加达到 divider 阈值，就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。根因（Vincent 指出 v1 只是「hid the underlying issue」后查明）：① 在 `scx_enable()` 之前退出或睡眠中迁移的任务，其负载通过 `remove_entity_load_avg()` 记在 `cfs_rq->removed` 中，`switched_from_fair()`/`detach_task_cfs_rq()` 只沿仍有活 fair 任务的 cfs_rq 链传播，未访问的 leaf cfs_rq 的 `removed` 不会排空；`__scx_switched_all` 置位后 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_fair()` 再也不运行。② `update_tg_cfs_{util,runnable,load}()` 在 `delta_avg == 0` 时提前返回会留下 `< divider` 的 `*_sum` 残留（单独影响很小，`< 1/1024` per recently-decayed group）。
- sched-20261209（今天）：v4 重新界定了问题语义——真正需要修的是「空 cfs_rq 上 pending 的 `cfs_rq->removed` 条目从未被 flush 并传播到 `rq->cfs.avg`」，而非「decay blocked load」。因为到开关完成时 `switched_from_fair()` 已经把每个 live fair 任务（可运行和睡眠）都 detach 并向上传播；没有 fair 任务留在任何 cfs_rq 上继续 decay。一旦 `__scx_switched_all` 置位，`sched_tick()` 跳过 `sched_balance_trigger()` 且 fair_sched_class 被跳过，陈旧的 `rq->cfs.avg.util_sum` 冻结，可在 `update_idle_rq_clock_pelt()` 中与活跃 RT/DL util_sum 叠加达到 divider，抬高 `rq->lost_idle_time` 并卡住 `rq_clock_pelt()`。

### 2026-12-16 更新
v4 在 12-09 发出后等待 Peter 对导出 helper 的确认；今日 Peter ack 后由 Tejun 直接收取进 sched_ext/for-7.5。

## 技术方案
- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>：v1 在 `update_idle_rq_clock_pelt()` 中当 `scx_switched_all()` 时排除 `rq->cfs.avg.util_sum`（pelt.h workaround），`Fixes: f0e1a0643a59`、`Cc: stable`；随后被 Vincent 否定为掩盖问题。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>：v2 两补丁：patch 1/2（`sched/fair: Clear residual sums on zero task-group avg propagation`）清理 `update_tg_cfs_*()` 在 `delta_avg == 0` 时残留的 `< divider` 的 `*_sum`；patch 2/2 在 `scx_enable()` 的 per-CPU `scx_switched_all()` 循环中复用 `__sched_balance_update_blocked_averages()` 一次排空。Vincent 对 patch 2/2 给 R-b 并建议跳过 patch 1/2，作者同意 drop；Tejun 同意 patch 2/2 走 sched_ext。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：v3 standalone 单补丁（`Fixes: f0e1a0643a59`，`Suggested-by: Vincent Guittot`，`Cc: stable`，`Reviewed-by: Vincent Guittot`）：`kernel/sched/fair.c` 将 `__sched_balance_update_blocked_averages()` 改为非 static 并加 `lockdep_assert_rq_held(rq)`，`sched.h` 导出声明；`kernel/sched/ext/ext.c` 在 `scx_root_enable_workfn()` 的 per-CPU `scx_switched_all()` 循环中（已持 rq lock、`update_rq_clock(rq)`、`dl_server_detach_bw(&rq->fair_server)` 之后）调用该 helper 一次；合计 +11/-6。
- sched-20261209（今天）：v4（3 文件 +12/-1）实质代码与 v3 相同，但依据 Peter Zijlstra 的语义纠正重写了 subject/changelog/ext.c 注释：

```c
	 * Also flush pending cfs_rq->removed entries on empty cfs_rqs
	 * and propagate them to rq->cfs.avg in one pass before
	 * periodic fair updates stop.
	 */
	if (scx_switched_all()) {
		...
			update_rq_clock(rq);
			dl_server_detach_bw(&rq->fair_server);
			__sched_balance_update_blocked_averages(rq);
```

  并给 `__sched_balance_update_blocked_averages()` 加说明注释「Update blocked PELT averages for fair and other classes on @rq. Caller must hold @rq's lock and have updated @rq's clock.」和 `lockdep_assert_rq_held(rq)`。changelog 明确：只需一次调用，因为 `__update_blocked_fair()` 会自底向上遍历 leaf cfs_rq（`!CONFIG_FAIR_GROUP_SCHED` 时直接更新 `rq->cfs`）、扣除 pending `cfs_rq->removed` 并在同一趟传播 `util_avg/util_sum` 到 root；不必再调用直到 `rq->has_blocked_load == 0`（该 flag 可能因 RT/DL/IRQ/hw 平均或小舍入残留保持置位）。作者在回帖中表示若 reviewer 偏好更窄的 helper 可以改（「Let me know if you'd rather have a narrower helper instead of calling __sched_balance_update_blocked_averages()」），v4 未改此点。

### 2026-12-16 更新
合入的是 v4 方案：在 `scx_enable()` 的 per-CPU 循环中 `dl_server_detach_bw(&rq->fair_server)` 之后调用 `__sched_balance_update_blocked_averages(rq)`，一次性 flush 空 cfs_rq 上 pending 的 `cfs_rq->removed` 条目并传播到 `rq->cfs.avg`，避免 scx_switched_all() 后陈旧 util_sum 冻结 `rq_clock_pelt()`；保留 Vincent Guittot 的 Reviewed-by。

## 版本演进与当前进展
*current_version: v4（2026-12-09，<20261209033523.680024-1-penghuang@google.com>）*。

- v1–v3 历史见前文；v4 按 Peter 意见重写语义与注释后等待 ack。
- 2026-12-16（今天）：Tejun ping → Peter Zijlstra Acked-by → Tejun 回复 Applied to sched_ext/for-7.5。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra**：本日 `Acked-by: Peter Zijlstra (Intel)`，认可 v4 的语义与 helper 导出的方向。
- **Tejun Heo**：Applied to sched_ext/for-7.5，并把 Acked-by 加入提交。
- **Vincent Guittot**：此前给 patch 2/2 的 Reviewed-by 保留。
- 无 NAK；此前关于是否改用「更窄 helper」的讨论在合入时未再提出阻塞。

## 合入评估
*likelihood=merged*。补丁已进入 `sched_ext/for-7.5`（v4，带 Vincent Reviewed-by 与 Peter Acked-by）。*blocking_issues*：无。*next_action*：跟踪 for-7.5 进入主线，并评估是否按 `Fixes: f0e1a0643a59` 回 stable。

## 效果评估
本日无新数据；v4 的修正是语义/正确性修复（避免空 cfs_rq 的 pending removed 条目未被 flush 导致陈旧 util_sum 冻结 PELT 更新），仅作者主观描述性能影响，邮件未附 benchmark。

## 我可以参与的点
- **testing**：在 scx_switched_all 调度器复现「任务在切换前 sleeping 退出/迁移」导致 rq_clock_pelt 冻结的场景，验证合入版本修复，并补测 stable 候选内核。
- **review**：核对调用 helper 时 rq lock/update_rq_clock 顺序与 lockdep_assert_rq_held、has_blocked_load 残留语义（合入后仍建议检查）。

## 参考链接
- v4 补丁: https://lore.kernel.org/all/20261209033523.680024-1-penghuang@google.com/
- Tejun ping: https://lore.kernel.org/all/25da7c8961e590390bb91bbb05bbfd15@kernel.org/
- Peter Acked-by: https://lore.kernel.org/all/20261215212356.GD2982931@noisy.programming.kicks-ass.net/
- Tejun Applied: https://lore.kernel.org/all/39f65a26c76aa62f9d63d0b65ecc34f1@kernel.org/
