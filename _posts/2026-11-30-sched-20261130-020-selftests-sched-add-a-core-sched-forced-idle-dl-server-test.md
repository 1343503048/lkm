---
id: sched-20261130-020
date: '2026-11-30'
subject: 'selftests/sched: Add a core-sched forced-idle DL server test'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261112161548.78189-6-sieberf@amazon.com>
lore_url: https://lore.kernel.org/all/20261130120943.GN2668804@noisy.programming.kicks-ass.net/
authors:
- Fernand Sieber
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: v1
patch_series:
- version: v1
  msgid: <20261112161548.78189-6-sieberf@amazon.com>
  date: '2026-11-12'
  summary: 新增 cs_dl_server_test：SMT sibling 上 FIFO spinner 与 CFS spinner 竞争，验证 CFS
    拿到 fair server 预留（2.5%）一半以上
  review_outcome: 11-23 合入 tip 但 ranking 与 selftest 分支拆分；11-29 ranking 移入 sched/urgent；11-30
    随 pull 进主线，Peter 澄清原意 selftest 留 /core
upstream_commit: edf8ee40167473828c1ae20ab9c6442f2e66dded
fixes_commit: bd9bbc96e835
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪本系列在 stable 的成对回合，并确认 cs_dl_server_test 在 stable 树的可用性
contribution_opportunities:
- kind: testing
  description: 真实 core scheduling 硬件跑 cs_dl_server_test，验证含 ranking 组合稳定通过并覆盖失败模式
- kind: review
  description: 核对 selftest skip 条件与 2.5% 阈值在噪声环境的稳定性及构建集成
- kind: discussion
  description: 跟踪 stable 回合配对，记录 Peter 分支归属说明避免 backport 放错分支
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261113-002
- sched-20261118-003
- sched-20261123-021
- sched-20261129-010
tags:
- deadline
- dl_server
- core_sched
- hyperthreading
title: 'selftests/sched: Add a core-sched forced-idle DL server test'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a>：Fernand Sieber（Amazon）发五补丁系列修复 core scheduling 下 DL server 饥饿：默认 fair server（50ms/1s）预留 5% CPU，但一个 CFS 任务在 SMT sibling 上与带 cookie 的 SCHED_FIFO 任务同核运行时，实测只拿到 0.000% 而非 5%；ext server 同样饿死。两个独立机制共同导致（core-wide pick 对 `rq->dl_server` 的交接处理错误 + deferred server 被误计 forced-idle 时间），单独修任一处份额仍在 ~0%。带自测与 5s 窗口实测数据（tip 10/10 失败 0.000%，全系列 31/31 通过 3.99-5.19%）。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-003-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261118-003</a>：**Peter Zijlstra 评审 2/5 与 3/5**——对 3/5（把 DL server pick 按 deadline 排序）「不喜欢但别无他法，yes」；对 2/5（保留 sibling 的 DL server link）指出 `pick_task()` 会 drop rq->lock 的窗口里保存 `rq->dl_server` 很脆弱，给出把前两补丁折叠的替代实现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>：**补丁已合入 tip，但分支拆分出问题**——今日 tip-bot 通知两轮合入：sched/urgent 收入 `d2583cb03113 ("sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick")`、`f4626e1c3c14 ("sched/deadline: Don't charge core-sched forced idle to the DL servers")`、`6d6fca38f51f ("selftests/sched: Add a core-sched forced-idle DL server test")`；而 ranking 补丁 `87a825f3c680 ("sched/core: Rank DL server picks as deadline in the core-wide pick")` 进了 sched/core。Fernand Sieber 回帖指出：没有 ranking 补丁时 selftest 在 sched/urgent 上失败（QEMU 8/8，CFS 任务只拿到 0-1%，低于 2.5% 下限），有它才通过；请求把 `87a825f3c680` 也移到 sched/urgent，若已决定留到 merge window 则应把 selftest 一同挪到 sched/core。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-010-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261129-010</a>：**ranking 补丁已重做并合入 tip/sched/urgent**——tip-bot 通知 `sched/core: Rank DL server picks as deadline in the core-wide pick` 以 commit `edf8ee40167473828c1ae20ab9c6442f2e66dded` 合入 `sched/urgent`（保留 `Fixes: bd9bbc96e835`，Cherry-pick/rework 后 `CommitterDate: Sun, 29 Nov 2026 14:54:20 +01:00`）；此前「ranking 在 sched/core、selftest 在 sched/urgent」的分支配对问题得以解决。Ingo Molnar 同日在 selftest 线程回复 Fernand：「I've done this, thanks Fernand!」，并在稍后的 `[GIT PULL] scheduler fixes`（sched-urgent-2026-11-29，顶部 commit 即 `edf8ee40`）中包含 Fernand 的 4 个提交。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-020-selftests-sched-add-a-core-sched-forced-idle-dl-server-test.html">sched-20261130-020</a>（今天）：**Peter Zijlstra 在 selftest 的 tip-bot 线程说明分支拆分的原因**——他回复 Ingo 的「I've done this, thanks Fernand!」：「D'0h, I think I meant to keep the selftest in /core and have all the others in /urgent. Must've fat fingered that. Thanks for sorting it out.」即按原本意图 selftest 应留在 `sched/core`、其余补丁（含 ranking）进 `sched/urgent`，此前的「反了」是手误，感谢 Ingo 整理；与本日 `[GIT PULL] scheduler fixes` 被 Linus 合入（merge commit `945795c627313ecb805efe6d7cfce35ecfd65787`）无关新增争议。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-003-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261118-003</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>）core scheduling 下 DL server 预留的 CPU 份额几乎拿不到（实测 0.000% 而非 5%），根因之一在 core-wide 选择对 `rq->dl_server` 的交接：把 stale link 传给 idle、fast path 丢失 sibling 的 link、且在 `p->dl_server` 置位前就排序。另一独立机制是 deferred server 被计上其 rq 的 forced-idle 时间，导致 runtime 在被 throttle 期间就耗尽、`replenish_dl_new_period()` 把激活推后整整一个 period。任一处单独修复，份额仍停留在 ~0%。

该 selftest（`cs_dl_server_test`）用于回归上述行为：带 cookie 的 SCHED_FIFO 50 spinner 占一个 SMT sibling、无 cookie 的 CFS spinner 占另一个，检查 CFS 份额是否达到 fair server 预留的一半（默认 2.5%），在缺 `dt`/debugfs reservation 信息时 skip。此前 11-23 的分支事故中 selftest 在 sched/urgent、ranking 在 sched/core，导致没有 ranking 的 sched/urgent 上 selftest 8/8 失败；11-29 ranking 以 `edf8ee40` 移入 sched/urgent 后，四枚相关提交随 `sched-urgent-2026-11-29` pull 一并提交。今日 Peter 说明按原意 selftest 其实应留在 `sched/core`，其余在 `sched/urgent`。

## 技术方案

**selftest 本身**（`tools/testing/selftests/sched/cs_dl_server_test.c`，402 行；来自 `sched-20261129-010` 描述）：

- 带 cookie 的 SCHED_FIFO 50 spinner 占一个 SMT sibling、无 cookie 的 CFS spinner 占另一个，检查 CFS 份额是否达到 fair server 预留的一半（默认 2.5%）；缺 `dt`/debugfs reservation 信息时 skip；
- 配套 Makefile/.gitignore/config fragment 更新，纳入 selftests/sched 构建。

**相关内核修复（同系列/同线程，供理解 selftest 目的）**：

- `sched/core: Clear stale rq->dl_server when core-sched replaces a pick`（`d2583cb03113`）：forced-idle 时 stale `rq->dl_server` 让 idle 被当成 deadline server 携带、idle 赢过可运行 sibling 任务导致整个 core 空闲并触发 `__sched_core_account_forceidle()` WARN；
- `sched/core: Keep a sibling's DL server link in the core-wide pick`：Peter 指保存时序脆弱，给出折叠替代；
- `sched/core: Rank DL server picks as deadline in the core-wide pick`（`edf8ee40`，11-29 移入 sched/urgent）：`__task_prio()` 看传入 `dl_server` 返回 `-1`（deadline），拆出 `__prio_less(a,a_dl_server,b,b_dl_server,in_fi)`，`pick_next_task()` 用 `max_dl_server` 追最大项；
- `sched/deadline: Don't charge core-sched forced idle to the DL servers`（`f4626e1c3c14`）：`update_curr_idle()` 若 `forced_idle_rq(rq)` 则 return；
- selftest `selftests/sched: Add a core-sched forced-idle DL server test`（`6d6fca38f51f`，后续重做并合入）。

**今日分支归属澄清（Peter Zijlstra，`<20261130120943.GN2668804@noisy.programming.kicks-ass.net>`）**：

- 回复 Ingo Molnar 消息 `awwwe-xwrom2dc-K@gmail.com`（「I've done this, thanks Fernand!」）；
- 原文：「D'0h, I think I meant to keep the selftest in /core and have all the others in /urgent. Must've fat fingered that. Thanks for sorting it out.」；
- 含义：最初分支归属的设计是 **selftest 进 `sched/core`、其余（DL server 两修复 + ranking）进 `sched/urgent`**；11-23 出现的相反分配是手误；Ingo 在 11-29 将 ranking 也移入 sched/urgent 以让 selftest 能在 sched/urgent 通过（「I've done this」）并随 pull 提交，Peter 对此表示谢谢整理，未要求再改分支。

## 版本演进与当前进展

*current_version: v1（2026-11-12，`<20261112161548.78189-6-sieberf@amazon.com>`，系列 5 补丁中的 selftest）*。

- 2026-11-12/13：五补丁系列 + selftest 发出（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a>）。
- 2026-11-18：Peter 评审 2/5 与 3/5（<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-003-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261118-003</a>）。
- 2026-11-23：补丁合入 tip，但 ranking 在 sched/core、selftest 与两修复在 sched/urgent；Fernand 指出分支依赖问题（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>）。
- 2026-11-29：ranking 以新 commit `edf8ee40` 移入 sched/urgent，Ingo 回复 Fernand「I've done this, thanks Fernand!」，并随 `[GIT PULL] scheduler fixes`（sched-urgent-2026-11-29）提交 Linus（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-010-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261129-010</a>）。
- **2026-11-30**：Peter 在 selftest 的 tip-bot 线程说明原意是 selftest 留 `/core`、其余在 `/urgent`，承认手误并感谢整理；同日该 pull 被 Linus 合入主线（merge commit `945795c627313ecb805efe6d7cfce35ecfd65787`）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：今日澄清分支归属意图（selftest 应留 sched/core、其余进 sched/urgent），承认自己手误（「Must've fat fingered that」），对 Ingo 的整理表示「Thanks for sorting it out」；无反对合并的表述。此前对 3/5 ranking 评价「不喜欢但别无他法，yes」，对 2/5 给出折叠替代。
- **Ingo Molnar（sched 维护者）**：将 ranking 重做并移入 sched/urgent（`edf8ee40`），回复 Fernand「I've done this, thanks Fernand!」，随后发 pull 将 4 个提交交 Linus；今日无新文字。
- **Fernand Sieber（作者）**：11-23 报告分支依赖问题（缺 ranking 时 selftest 8/8 失败）；11-29 请求解决后已在主线合入；今日未在缓存中表态。
- 无 NAK、无未决分歧；历史「ranking/selftest 分支配对」问题已由 11-29 的 ranking 移入 sched/urgent 与 11-30 主线合并彻底解决。

## 合入评估

*likelihood=merged*。系列 5 补丁（含本 selftest）已进入 `sched-urgent-2026-11-29` pull，并于 2026-11-30 由 Linus 合入 torvalds/linux.git（merge commit `945795c627313ecb805efe6d7cfce35ecfd65787`，见同日 GIT PULL 文章）；Peter 今日的澄清仅解释分支归属原意，不影响合并结果。*merged_branch=tip/sched/urgent*。*blocking_issues*：无。*next_action*：跟踪本系列（尤其 `Fixes: bd9bbc96e835` 的 DL server 修复）在 stable 的成对回合，并确认 `cs_dl_server_test` 在 stable 树上的可用性。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>）
- 作者 11-13 数据：5s 窗口 plain tip 10/10 失败，CFS 份额 0.000%；全系列 31/31 通过 3.99–5.19%（预留 5%）。
- 11-23 selftest commit 更新测量：2 cores × 2 threads 下，forced-idle charge 与 core-wide DL server pick 两者都修时 CFS 份额 4.0–5.2%，任一缺失为 0.0%。
- Fernand 邮件确认：缺 ranking 时 selftest 在 sched/urgent 上 8/8 失败（CFS 0–1%，低于 2.5% 下限），有 ranking 才通过。
- 今日邮件无新增 benchmark 数据。

## 我可以参与的点

- **testing**：在真实带 core scheduling 的硬件上跑 `cs_dl_server_test`，确认含 ranking（`edf8ee40`）的组合在不同 SMT 拓扑/CPU governor 下稳定通过，并验证缺任一修复时的失败模式可被 selftest 捕获。
- **review**：核对 selftest 的 skip 条件（`dt`/debugfs reservation 缺失、无 SMT sibling）与 2.5% 阈值在噪声环境下的稳定性；确认 Makefile/.gitignore/config fragment 已随主线合入。
- **discussion**：跟踪本系列在 stable 的回合配对（ranking 与两枚修复必须成组），并把今日 Peter 的分支归属说明记入系列参考，避免后续 backport 时再次把 selftest 与修复放错分支。

## 参考链接

- selftest 补丁（v1）: https://lore.kernel.org/all/20261112161548.78189-6-sieberf@amazon.com/
- 系列 cover: https://lore.kernel.org/all/20261112161548.78189-1-sieberf@amazon.com/
- Peter Zijlstra 今日澄清分支原意: https://lore.kernel.org/all/20261130120943.GN2668804@noisy.programming.kicks-ass.net/
- Ingo Molnar 回复 Fernand（前序）: https://lore.kernel.org/all/awwwe-xwrom2dc-K@gmail.com/
- tip-bot selftest 合入通知（前序）: https://lore.kernel.org/all/179538776573.92412.6375274230600382710.tip-bot2@tip-bot2/
- Fernand 指出分支拆分问题（前序）: https://lore.kernel.org/all/20261123153725.33870-1-sieberf@amazon.com/
- [GIT PULL] scheduler fixes（前序/本日合并）: https://lore.kernel.org/all/awwwY8hActOg4A7U@gmail.com/
- 本日 pr-tracker-bot 主线合并确认: https://lore.kernel.org/all/179599130797.2457256.6671892654371819745.pr-tracker-bot@kernel.org/
