---
id: sched-20261123-021
date: '2026-11-23'
subject: 'sched: Fix DL server starvation under core scheduling'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <20261112161548.78189-1-sieberf@amazon.com>
lore_url: https://lore.kernel.org/all/20261112161548.78189-1-sieberf@amazon.com/
authors:
- Fernand Sieber
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: v1
patch_series:
- version: v1
  msgid: <20261112161548.78189-1-sieberf@amazon.com>
  date: '2026-11-13'
  summary: 五补丁修 core-sched 下 DL server 饥饿 + cs_dl_server_test 自测
  review_outcome: Peter 认可 3/5、要求 2/5 折叠；11-23 合入 tip 但 ranking 与 selftest 被拆到不同分支
upstream_commit: d2583cb031135d3e2f6eeec9049fc2066fd3655c
fixes_commit: bd9bbc96e835
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues:
  - ranking 补丁 87a825f3c680 在 sched/core 而 selftest 在 sched/urgent，sched/urgent 上
    selftest 8/8 失败
  next_action: Peter/Ingo 将 ranking 移入 sched/urgent 或把 selftest 移到 sched/core 配对
contribution_opportunities:
- kind: testing
  description: 真实 core scheduling 硬件跑 cs_dl_server_test，并分别在 sched/urgent 与 sched/core
    复测
- kind: review
  description: 核对 87a825f3c680 对 prio_less/__task_prio 的影响与 core tree 路径
- kind: discussion
  description: 跟踪分支拆分处理，提醒 stable 回退时 ranking 与修复需成对
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 8
related_articles:
- sched-20261113-002
- sched-20261118-003
tags:
- deadline
- dl_server
- core_sched
- hyperthreading
title: 'sched: Fix DL server starvation under core scheduling'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a>：Fernand Sieber（Amazon）发五补丁系列修复 core scheduling 下 DL server 饥饿：默认 fair server（50ms/1s）预留 5% CPU，但一个 CFS 任务在 SMT sibling 上与带 cookie 的 SCHED_FIFO 任务同核运行时，实测只拿到 0.000% 而非 5%；ext server 同样饿死。两个独立机制共同导致（core-wide pick 对 `rq->dl_server` 的交接处理错误 + deferred server 被误计 forced-idle 时间），单独修任一处份额仍在 ~0%。带自测与 5s 窗口实测数据（tip 10/10 失败 0.000%，全系列 31/31 通过 3.99-5.19%）。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-003-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261118-003</a>：**Peter Zijlstra 评审 2/5 与 3/5**——对 3/5（把 DL server pick 按 deadline 排序）「不喜欢但别无他法，yes」；对 2/5（保留 sibling 的 DL server link）指出 `pick_task()` 会 drop rq->lock 的窗口里保存 `rq->dl_server` 很脆弱，给出把前两补丁折叠的替代实现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>（今天）：**补丁已合入 tip，但分支拆分出问题**——今日 tip-bot 通知两轮合入：sched/urgent 收入 `d2583cb03113 ("sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick")`、`f4626e1c3c14 ("sched/deadline: Don't charge core-sched forced idle to the DL servers")`、`6d6fca38f51f ("selftests/sched: Add a core-sched forced-idle DL server test")`；而 ranking 补丁 `87a825f3c680 ("sched/core: Rank DL server picks as deadline in the core-wide pick")` 进了 sched/core。Fernand Sieber 回帖指出：没有 ranking 补丁时 selftest 在 sched/urgent 上失败（QEMU 8/8，CFS 任务只拿到 0-1%，低于 2.5% 下限），有它才通过；请求把 `87a825f3c680` 也移到 sched/urgent，若已决定留到 merge window 则应把 selftest 一同挪到 sched/core。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a>）core scheduling 下 DL server 预留的 CPU 份额几乎拿不到（实测 0.000% 而非 5%），根因之一在 core-wide 选择对 `rq->dl_server` 的交接：把 stale link 传给 idle、fast path 丢失 sibling 的 link、且在 `p->dl_server` 置位前就排序。另一独立机制是 deferred server 被计上其 rq 的 forced-idle 时间，导致 runtime 在被 throttle 期间就耗尽、`replenish_dl_new_period()` 把激活推后整整一个 period。任一处单独修复，份额仍停留在 ~0%。今日合入后的新问题是两枚修复 + selftest 在 sched/urgent，而让 selftest 通过所必需的 ranking 补丁却被分到 sched/core，导致 sched/urgent 分支上的 selftest 必然失败。

## 技术方案

v1 五补丁（历史方案，核心内容已在上文 TL;DR 与背景中列出）：

- patch 1 `sched/core: Clear stale rq->dl_server when core-sched replaces a pick`（问题：forced-idle 时 stale `rq->dl_server` 让 idle 被当成 deadline server 携带，idle 赢过可运行的 sibling 任务，整个 core 空闲并触发 `__sched_core_account_forceidle()` WARN）。
- patch 2 `sched/core: Keep a sibling's DL server link in the core-wide pick`（Peter 指出保存时序脆弱，给出折叠替代）。
- patch 3 `sched/core: Rank DL server picks as deadline in the core-wide pick`（Peter 接受；今日以 `87a825f3c680` 进 sched/core）。
- patch 4 `sched/deadline: Don't charge core-sched forced idle to the DL servers`（在 `update_curr_idle()` 中若 `forced_idle_rq(rq)` 则 return，不扣 fair/ext server 的 runtime）。
- patch 5 `selftests/sched: Add cs_dl_server_test`：带 cookie 的 SCHED_FIFO 50 spinner 占一个 SMT sibling、无 cookie 的 CFS spinner 占另一个，检查 CFS 份额是否达到 fair server 预留的一半（默认 2.5%），带 `dt`/debugfs reservation 缺失时 skip。

**今日合入的实际提交（tip-bot 摘录）**：

- `sched/urgent`：
  - `d2583cb031135d3e2f6eeec9049fc2066fd3655c` `sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick`（初版 `5b65edb7f582`）：见上面的 stale `rq->dl_server` 修复；commit 正文给出 t0-t6 时间线与 `Fixes: bd9bbc96e835`。
  - `f4626e1c3c14306453e89bfc7799bd295f38b402` `sched/deadline: Don't charge core-sched forced idle to the DL servers`（初版 `051820698aae`）：`update_curr_idle()` 在 `forced_idle_rq(rq)` 时提前返回；`Fixes: a110a81c52a9`，Cc stable。
  - `6d6fca38f51f414b75201d07b9ad4003f714551e` `selftests/sched: Add a core-sched forced-idle DL server test`（初版 `70f43730a814`）：`cs_dl_server_test`（402 行）；在 2 cores x 2 threads 下份额实测 4.0-5.2%（两者都修时），任一缺失为 0.0%。
- `sched/core`：
  - `87a825f3c680474eeb5c2a28398ad625bb69319e` `sched/core: Rank DL server picks as deadline in the core-wide pick`：自 `bd9bbc96e835 ("sched: Rework dl_server")` 后 `pick_task()` 把 server 记在 `rq->dl_server`，`p->dl_server` 要到任务切进才设；core-wide 选择仍用 `prio_less()` 排序各 sibling 的 pick，导致经 server pick 的 fair 任务按普通 fair/ext 排序、输给另一 sibling 的 RT 任务；修复让 `__task_prio()`/`prio_less()` 以 sibling 的 `rq_i->dl_server` 判定 deadline（core tree 仍用 `p->dl_server`）。`Fixes: bd9bbc96e835`。

## 版本演进与当前进展

*current_version: v1（2026-11-12，`<20261112161548.78189-1-sieberf@amazon.com>`，5 补丁）*。

- **v1**（2026-11-12）：五补丁 + 自测。
- **2026-11-18**：Peter 评审 3/5 接受、2/5 要求按折叠方案改。
- **2026-11-23（今天）**：tip-bot 显示补丁拆为 sched/urgent 3 枚（两修复 + selftest）与 sched/core 1 枚（ranking）；Fernand 回帖指出拆分依赖问题，请求把 ranking 移回 sched/urgent 或把 selftest 移到 sched/core。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前对 ranking 补丁「I don't love this, but I don't see another way either, so yes」；对 2/5 给出折叠替代实现。今日 Fernand 的回帖直接致 Peter，指出分支拆分的依赖问题。
- **Ingo Molnar（sched 维护者）**：tip-bot 显示其将三枚合入 sched/urgent、ranking 合入 sched/core（CommitterDate 均为 2026-11-23 10:38/10:45）。
- **Fernand Sieber（作者）**：感谢 Peter 收取这些补丁，但报告拆分缺陷：sched/urgent 只有两修复 + selftest，缺少 `87a825f3c680`（ranking）时 selftest 在 QEMU 中 8/8 失败（CFS task 只有 0-1%，低于 2.5% 下限），有它才通过；请求把 ranking 移到 sched/urgent，或若留到 merge window 则 selftest 应随它去 sched/core。
- 未决点：分支配对（ranking 与 selftest 必须同分支）需 Peter/Ingo 处理；v1 patch 2（Keep sibling's DL server link）未在今日 tip-bot 合入列表中单独出现，是否折叠/调整未在邮件中详述。

## 合入评估

*likelihood=merged*。核心修复与 selftest 已合入 tip/sched/urgent，ranking 已合入 tip/sched/core；但当前分支拆分使 sched/urgent 上的 selftest 缺少 ranking 支持而 8/8 失败，需要调整。*blocking_issues*：`87a825f3c680` 与 selftest 不在同一分支导致 sched/urgent 上 selftest 失败。*next_action*：Peter/Ingo 将 `87a825f3c680` 也移入 sched/urgent，或把 selftest 移入 sched/core 与 ranking 配对；随后进入主线并考虑 stable（`Fixes: bd9bbc96e835` / `a110a81c52a9`）。

## 效果评估

此前作者数据（2026-11-13）：5s 窗口 plain tip 10/10 失败 0.000%，全系列 31/31 通过 3.99-5.19%（预留 5%），作者 QEMU 自测。今日合入 selftest commit 正文更新测量：在 2 cores x 2 threads 下，当「idle charge」与「core-wide DL server pick」两者都修时 CFS 份额 4.0-5.2%，任一缺失为 0.0%；Fernand 邮件确认缺 ranking 时 selftest 在 sched/urgent 上 8/8 失败（CFS 0-1% vs 2.5% 下限），有 ranking 即通过。

## 我可以参与的点

- **testing**：在真实带 core scheduling 的硬件上跑 `cs_dl_server_test`，验证份额恢复且无 forced-idle WARN；在 sched/urgent（无 ranking）与 sched/core（有 ranking）分支分别复测 selftest 结果，确认 Fernand 报告的 8/8 失败。
- **review**：核对 `87a825f3c680` 对 `__task_prio()`/`prio_less()` 的改动是否影响 core tree 及其它 core-wide pick 排序路径；确认 sched/urgent 分支若只含两修复 + selftest 是否需要临时跳过 selftest。
- **discussion**：跟踪 Peter/Ingo 对分支拆分的处理决定，并在必要时提醒 stable 回退时 ranking 与修复必须成对（ranking 本身也是 `Fixes: bd9bbc96e835`）。

## 参考链接

- lore thread（v1 cover）: https://lore.kernel.org/all/20261112161548.78189-1-sieberf@amazon.com/
- tip-bot Clear stale rq->dl_server: https://lore.kernel.org/all/179542707142.92412.17060348178534470717.tip-bot2@tip-bot2/
- tip-bot Don't charge forced idle: https://lore.kernel.org/all/179542706960.92412.5489131520729394753.tip-bot2@tip-bot2/
- tip-bot selftest: https://lore.kernel.org/all/179542706791.92412.6563925878089936362.tip-bot2@tip-bot2/
- tip-bot Rank DL server picks（sched/core）: https://lore.kernel.org/all/179542773720.92412.4774760214632371644.tip-bot2@tip-bot2/
- Fernand 指出分支拆分问题: https://lore.kernel.org/all/20261123153725.33870-1-sieberf@amazon.com/
