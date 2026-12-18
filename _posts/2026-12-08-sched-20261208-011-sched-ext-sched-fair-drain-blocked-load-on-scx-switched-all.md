---
id: sched-20261208-011
date: '2026-12-08'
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
- Peter Zijlstra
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
  review_outcome: 12-08 Peter 质疑 has_blocked_load 保证，Vincent 澄清目的是 root cfs_rq util_avg
    归零，Peter 称 Subject/Changelog 与目的不符需改进；无 v4
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 指出 Subject/Changelog 声称 Drain blocked load 与 Vincent 澄清的目的（root cfs_rq util_avg
    归零）不符，需修订说明或论证保证
  - 仍需 Peter 对导出 __sched_balance_update_blocked_averages() 给 ack 并接受收取路径
  - 上游 commit 未获取到
  next_action: 作者回应 Peter 的保证疑问，按 Vincent 澄清重写 Subject/Changelog 与注释（准确说明 util_avg
    归零/removed 排空），必要时补代码说明；获 ack 后由 Tejun 经 sched_ext/for-7.4-fixes 收取
contribution_opportunities:
- kind: testing
  description: 在 scx_switched_all 调度器复现 idle rq_clock_pelt 冻结，跟踪 root cfs_rq util_avg
    是否归零并验证 partial mode 不受影响
- kind: review
  description: 核对 scx_root_enable_workfn 锁/时钟/顺序与一次调用是否足以覆盖所有 task group 及 removed
    传播
- kind: discussion
  description: 回应 has_blocked_load 保证疑问并协助重写 Subject/Changelog 与注释
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261122-004
- sched-20261124-001
- sched-20261202-007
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：**v3 发出——按 Vincent 意见 drop v2 patch 1/2，仅保留经 `Reviewed-by: Vincent Guittot` 的 patch 2/2，重发为 standalone 单补丁**（`[PATCH v3]`），rebase 到 `sched_ext/for-7.4-fixes`；diff 在 `scx_enable()` 的 per-CPU 循环中 `dl_server_detach_bw(&rq->fair_server)` 后调用 `__sched_balance_update_blocked_averages(rq)`，并导出该函数（`kernel/sched/ext/ext.c` +9/-5、`fair.c` +7/-1、`sched.h` +1）。补丁说明 Peter 在 v2 被 Tejun 请求对导出 `__sched_balance_update_blocked_averages()` 给 ack；本日缓存尚无 Peter 或 Tejun 的新回帖。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-011-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261208-011</a>（今天）：**Peng Huang 发出 gentle ping，Peter Zijlstra 与 Vincent Guittot 就 patch 的「目的/保证」展开讨论，暴露出 Subject/Changelog 与实现目的不符的问题**。Peng 13:04 提醒补丁仍带 Vincent v2 的 `Reviewed-by` 且能干净应用到 `sched_ext/for-7.4-fixes`（`c65f28c86c4b`），请 Peter 看导出 `__sched_balance_update_blocked_averages()` 以便 Tejun 经 sched_ext 收取。**Peter 19:36 质疑**：「I am a little confused; what guarantees this is called until `rq->has_blocked_load == 0`?」**Vincent 21:05 解释**：`scx_switched_all()` 情形下其实不使用 `rq->has_blocked_load`，补丁要保证的是 **root cfs_rq 的 `util_avg` 回到 0**，`__sched_balance_update_blocked_averages()` 会遍历所有 task group 直到 root 并传播 `util_avg == 0`。**Peter 22:10 回应**：「But that is not what either Subject of Changelog claim. Clearly something needs improving here.」即讨论焦点从代码行为转为 Subject/Changelog 未准确说明目的，需要改进；本日无新版本补丁或合入通知。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>）`scx_switched_all()` 开启后：所有 fair 类任务迁到 sched_ext；`scheduler_tick()` 跳过 `sched_balance_trigger()`，fair_rq 调度被旁路，`rq->cfs.avg.util_sum` 停止更新并保留切换前的陈旧负载。当 CPU 随后进入 idle，`update_idle_rq_clock_pelt()` 仍会累加这份休眠的 `rq->cfs.avg.util_sum`；若与活跃 RT/DL util_sum 叠加达到 divider 阈值，就把 rq 判为 overutilized，持续递增 `rq->lost_idle_time`，卡住 `rq_clock_pelt()`，进而冻结 RT 与 DL 的 PELT 更新。

根因（Vincent 指出 v1 只是「hid the underlying issue」后查明）：① 在 `scx_enable()` 之前退出或睡眠中迁移的任务，其负载通过 `remove_entity_load_avg()` 记在 `cfs_rq->removed` 中，`switched_from_fair()`/`detach_task_cfs_rq()` 只沿仍有活 fair 任务的 cfs_rq 链传播，未访问的 leaf cfs_rq 的 `removed` 不会排空；`__scx_switched_all` 置位后 `scheduler_tick()` 跳过 `sched_balance_trigger()`，`__update_blocked_fair()` 再也不运行。② `update_tg_cfs_{util,runnable,load}()` 在 `delta_avg == 0` 时提前返回会留下 `< divider` 的 `*_sum` 残留（单独影响很小，`< 1/1024` per recently-decayed group）。

今天讨论焦点：Peter 追问「什么保证该函数会被持续调用直到 `rq->has_blocked_load == 0`」，Vincent 澄清 `scx_switched_all()` 场景并不依赖 `has_blocked_load`，补丁目的是把 root cfs_rq 的 `util_avg` 归零（`__sched_balance_update_blocked_averages()` 遍历所有 task group 并向 root 传播 `util_avg == 0`）；Peter 随后指出这与补丁 Subject 和 Changelog 所声称的「Drain blocked load」不一致，需要改进文档/提交说明（或重新审视实现保证）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>）v1 的 pelt.h workaround 在 v2 被放弃；v2 的 patch 1/2 按 Vincent 建议 drop。当前 v3 为 standalone 单补丁（`Fixes: f0e1a0643a59`，`Suggested-by: Vincent Guittot`，`Cc: stable`，`Reviewed-by: Vincent Guittot`）：

- `kernel/sched/fair.c`：把 `__sched_balance_update_blocked_averages()` 改为非 static 并加 `lockdep_assert_rq_held(rq)`；`kernel/sched/sched.h` 导出声明。
- `kernel/sched/ext/ext.c`：在 `scx_root_enable_workfn()` 的 per-CPU `scx_switched_all()` 循环中（已持 rq lock、已 `update_rq_clock(rq)`、已 `dl_server_detach_bw(&rq->fair_server)`）调用 `__sched_balance_update_blocked_averages(rq)`，一次排空 pending `cfs_rq->removed` 并传播 task-group 负载；同时更新注释说明在切换完全提交、周期 fair blocked-load 更新停止后排空剩余 blocked/removed 负载。
- 变更统计：`kernel/sched/ext/ext.c | 9 ++++-----`、`kernel/sched/fair.c | 7 ++++++-`、`kernel/sched/sched.h | 1 +`（合计 +11/-6）。
- 今天的讨论明确其实际目标应为「确保 root cfs_rq 的 `util_avg` 回到 0（`__sched_balance_update_blocked_averages()` 遍历所有 task group 直至 root 并传播 util_avg == 0）」，而非等待 `rq->has_blocked_load == 0`；Peter 认为 Subject/Changelog 的「Drain blocked load」描述与此不符，需要修订说明或进一步论证。

## 版本演进与当前进展

*current_version: v3（2026-12-02，`<20261202060113.1950478-1-penghuang@google.com>`，standalone 单补丁）*。

- v1（2026-11-22，`<20261122015729.2512645-1-penghuang@google.com>`）：pelt.h 单点 workaround，当日无 review（<a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a>）。
- v2（2026-11-24，`<cover.1795462673.git.penghuang@google.com>`）：两补丁；Vincent 给 patch 2/2 `Reviewed-by`、建议 skip patch 1/2；Tejun 认可并请 Peter ack；作者同意 drop patch 1/2（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-001-sched-ext-sched-fair-drain-blocked-fair-load-on-scx-switched.html">sched-20261124-001</a>）。
- v3（2026-12-02，`<20261202060113.1950478-1-penghuang@google.com>`）：drop patch 1/2，重发为 standalone 单补丁，收集 Vincent `Reviewed-by`，rebase 到 `sched_ext/for-7.4-fixes`（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>）。
- **2026-12-08（今天）**：Peng 发出 gentle ping；Peter 质疑 `has_blocked_load == 0` 的保证来源；Vincent 解释目标是 root cfs_rq `util_avg` 归零；Peter 指出 Subject/Changelog 与目的不符，「Clearly something needs improving here」。尚无 v4、没有合入动作。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v1 被否（只掩盖问题），要求排空 blocked/removed fair load；v2 给 patch 2/2 `Reviewed-by` 并建议跳过 patch 1/2；今天澄清 `scx_switched_all()` 情形下不使用 `rq->has_blocked_load`，补丁目的是确保 root cfs_rq 的 `util_avg` 回到 0——`__sched_balance_update_blocked_averages()` 遍历所有 task group 到 root 并传播 `util_avg == 0`。
- **Peter Zijlstra（sched 维护者）**：今天提出两个问题——先问「what guarantees this is called until `rq->has_blocked_load == 0`?」；在 Vincent 解释后指出「But that is not what either Subject of Changelog claim. Clearly something needs improving here.」，明确要求修正 Subject/Changelog（以及可能需要重新考虑「once」是否足够/是否需要在之后继续确保归零）。尚未给导出 helper 的 ack。
- **Tejun Heo（sched_ext 维护者）**：前期认为 patch 2/2 looks fine、应走 sched_ext 并请 Peter 对导出函数给 ack；本日无新回复。
- **Peng Huang（作者）**：今天仅发 gentle ping，强调补丁带 Vincent v2 的 Reviewed-by 且可干净应用于 `sched_ext/for-7.4-fixes`（`c65f28c86c4b`），请求 Peter 审阅导出需求；尚未回应 Peter 对 Subject/Changelog 的意见。
- 未决焦点：Peter 的「has_blocked_load 保证/Subject-Changelog 不实」质疑尚未被作者回复；导出 helper 的 ack 与最终收取路径（sched_ext 树）待定；无 NAK。

## 合入评估

*likelihood=medium*。根因分析此前已获 Vincent/Tejun 认可，v3 是带 Vincent `Reviewed-by` 的干净 standalone 补丁；但今天 Peter 明确指出 Subject/Changelog 声称的「Drain blocked load」与 Vincent 澄清的实际目的（root cfs_rq `util_avg` 归零）不一致，并要求「something needs improving」，同时尚未给导出函数 ack，因此出现新的文档/语义阻塞。*blocking_issues*：① Peter 对 Subject/Changelog 与实现目标不符的质疑未解决（需重写提交说明/Subject，或补充实现确保 `util_avg` 归零的持续性与保证）；② 仍需 Peter 对导出 `__sched_balance_update_blocked_averages()` 给 ack/接受；③ 上游 commit 未获取到。*next_action*：作者按 Peter/Vincent 的澄清修订 Subject 与 Changelog（准确说明使 root cfs_rq `util_avg` 回到 0 并排空 removed load），必要时调整注释/代码并说明为何一次调用足够；拿到 Peter ack 后由 Tejun 经 `sched_ext/for-7.4-fixes` 收取并回 stable。

## 效果评估

无 benchmark 数字。作者此前给出量级判断：原因 #2 单独贡献 `< divider`（`< 1/1024` per recently-decayed group），不足以触发 `update_idle_rq_clock_pelt()` 的 overutilized 判定；#1（未排空的 `cfs_rq->removed` 与未访问 cfs_rq）才是复现中导致 `rq_clock_pelt()` 卡住、RT/DL 负载平均冻结的真正原因。属机制分析；本日讨论是语义澄清与提交说明质疑，无新增测试数据或延迟/吞吐数字。

## 我可以参与的点

- **testing**：在 `scx_switched_all()` 的 BPF 调度器上复现 idle `rq_clock_pelt()` 冻结场景（scx_enable 前有任务退出/睡眠迁移、随后 CPU idle 且叠加 RT/DL 负载），验证 v3 后 `lost_idle_time` 与 RT/DL PELT 不再冻结，并跟踪 root cfs_rq `util_avg` 在调用 `__sched_balance_update_blocked_averages()` 后是否确实归零（回应 Peter 的疑问）；同时确认 per-CPU 循环不会在 partial mode 误排空仍需 fair 使用的负载。
- **review**：核对 `scx_root_enable_workfn()` 中 `lockdep_assert_rq_held(rq)` 与 `update_rq_clock()`/`dl_server_detach_bw()` 的顺序，以及一次调用是否足以覆盖所有 task group/removed 传播（或需要周期重试）；评估 Subject 与 Changelog 应如何准确描述「util_avg 归零/排空 blocked load」。
- **discussion**：在邮件列表回应 Peter 的「what guarantees ... until has_blocked_load == 0」与 Vincent 的解释，帮助作者明确一次调用后是否还有残留负载窗口，并协助重写 Subject/Changelog 与注释。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261202060113.1950478-1-penghuang@google.com/
- v2 cover: https://lore.kernel.org/all/cover.1795462673.git.penghuang@google.com/
- v1 补丁: https://lore.kernel.org/all/20261122015729.2512645-1-penghuang@google.com/
- Peng Huang gentle ping（今天）: https://lore.kernel.org/all/20261208050450.121038-1-penghuang@google.com/
- Peter Zijlstra 质疑（今天）: https://lore.kernel.org/all/20261208113623.GW2668564@noisy.programming.kicks-ass.net/
- Vincent Guittot 解释（今天）: https://lore.kernel.org/all/CAKfTPtA2AjcrbKxesBuZaX+iM+k9JnO1efPyxd1m24Y7ACFLnw@mail.gmail.com/
- Peter Zijlstra 再回应（今天）: https://lore.kernel.org/all/20261208141049.GS2883950@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
