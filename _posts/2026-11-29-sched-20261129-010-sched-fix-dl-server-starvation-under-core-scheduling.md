---
id: sched-20261129-010
date: '2026-11-29'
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
  review_outcome: Peter 认可 3/5、要求 2/5 折叠；11-23 合入 tip 但 ranking 与 selftest 分支拆分；11-29
    ranking 以 edf8ee40 移入 sched/urgent
upstream_commit: edf8ee40167473828c1ae20ab9c6442f2e66dded
fixes_commit: bd9bbc96e835
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 Linus 收取 GIT PULL（sched-urgent-2026-11-29），关注本系列在 stable 的成对回合
contribution_opportunities:
- kind: testing
  description: 真实 core scheduling 硬件跑 cs_dl_server_test，确认 sched/urgent 上通过
- kind: review
  description: 核对 __prio_less 新签名与 __task_prio 传参对 core tree 及 stop/DL/RT 排序的影响
- kind: discussion
  description: 跟踪主线合并与 stable 回合，确保 ranking 与两枚修复成对回退
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261113-002
- sched-20261118-003
- sched-20261123-021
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>：**补丁已合入 tip，但分支拆分出问题**——今日 tip-bot 通知两轮合入：sched/urgent 收入 `d2583cb03113 ("sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick")`、`f4626e1c3c14 ("sched/deadline: Don't charge core-sched forced idle to the DL servers")`、`6d6fca38f51f ("selftests/sched: Add a core-sched forced-idle DL server test")`；而 ranking 补丁 `87a825f3c680 ("sched/core: Rank DL server picks as deadline in the core-wide pick")` 进了 sched/core。Fernand Sieber 回帖指出：没有 ranking 补丁时 selftest 在 sched/urgent 上失败（QEMU 8/8，CFS 任务只拿到 0-1%，低于 2.5% 下限），有它才通过；请求把 `87a825f3c680` 也移到 sched/urgent，若已决定留到 merge window 则应把 selftest 一同挪到 sched/core。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-010-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261129-010</a>（今天）：**ranking 补丁已重做并合入 tip/sched/urgent**——tip-bot 通知 `sched/core: Rank DL server picks as deadline in the core-wide pick` 以 commit `edf8ee40167473828c1ae20ab9c6442f2e66dded` 合入 `sched/urgent`（提交信息保留 `Fixes: bd9bbc96e835`，Cherry-pick/rework 后 `CommitterDate: Sun, 29 Nov 2026 14:54:20 +01:00`）；此前「ranking 在 sched/core、selftest 在 sched/urgent」的分支配对问题得以解决。Ingo Molnar 同日在 selftest 线程回复 Fernand：「I've done this, thanks Fernand!」，并在稍后的 `[GIT PULL] scheduler fixes`（sched-urgent-2026-11-29，顶部 commit 即 `edf8ee40`）中包含 Fernand 的 4 个提交。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-002-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261113-002</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-003-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261118-003</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a>）core scheduling 下 DL server 预留的 CPU 份额几乎拿不到（实测 0.000% 而非 5%），根因之一在 core-wide 选择对 `rq->dl_server` 的交接：把 stale link 传给 idle、fast path 丢失 sibling 的 link、且在 `p->dl_server` 置位前就排序。另一独立机制是 deferred server 被计上其 rq 的 forced-idle 时间，导致 runtime 在被 throttle 期间就耗尽、`replenish_dl_new_period()` 把激活推后整整一个 period。任一处单独修复，份额仍停留在 ~0%。<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-021-sched-fix-dl-server-starvation-under-core-scheduling.html">sched-20261123-021</a> 记录的新问题是两枚修复 + selftest 在 sched/urgent，而让 selftest 通过所必需的 ranking 补丁却被分到 sched/core，导致 sched/urgent 分支上的 selftest 必然失败。

本日 ranking 补丁的正式提交信息进一步说明根因：commit `4b26cfdd3956 ("sched/core: Fix priority checking for DL server picks")` 曾让 core-wide 选择把「通过 DL server pick 出来的任务」按 deadline 排序，以便 core scheduling 下与 RT 任务竞争的 fair 任务仍拿到 server 带宽，它依赖 `pick_task()` 设置的 `p->dl_server`。但自 `bd9bbc96e835 ("sched: Rework dl_server")` 起，`pick_task()` 把 server 记录在 `rq->dl_server`，`p->dl_server` 只在任务被 switch in 才设置。core-wide 选择仍用 `prio_less()` 排各 sibling 的 pick，于是 sibling 的 server 刚 pick 出来的任务被按普通 fair/ext 任务排序，输给另一 sibling 上的 RT 任务；该 server 所在 CPU 随后运行带 RT 任务 cookie 的任务或被 forced idle，fair 任务在整个 RT 任务运行期间拿不到任何 server 带宽。

## 技术方案

v1 五补丁（历史方案，核心内容已在 TL;DR 与背景列出）：

- patch 1 `sched/core: Clear stale rq->dl_server when core-sched replaces a pick`：修 forced-idle 时 stale `rq->dl_server` 让 idle 被当成 deadline server 携带、idle 赢过可运行 sibling 任务导致整个 core 空闲并触发 `__sched_core_account_forceidle()` WARN。
- patch 2 `sched/core: Keep a sibling's DL server link in the core-wide pick`：Peter 指出保存时序脆弱，给出折叠替代。
- patch 3 `sched/core: Rank DL server picks as deadline in the core-wide pick`：今日以 `edf8ee40` 合入 sched/urgent（此前以 `87a825f3c680` 进 sched/core）。
- patch 4 `sched/deadline: Don't charge core-sched forced idle to the DL servers`：在 `update_curr_idle()` 中若 `forced_idle_rq(rq)` 则 return，不扣 fair/ext server 的 runtime。
- patch 5 `selftests/sched: Add cs_dl_server_test`：带 cookie 的 SCHED_FIFO 50 spinner 占一个 SMT sibling、无 cookie 的 CFS spinner 占另一个，检查 CFS 份额是否达到 fair server 预留的一半（默认 2.5%），带 `dt`/debugfs reservation 缺失时 skip。

本日 `edf8ee40` 的实际实现（来自 tip-bot commit 正文，`kernel/sched/core.c` 35+/16−）：

- `__task_prio(const struct task_struct *p, const struct sched_dl_entity *dl_server)`：不再看 `p->dl_server`，改看传入的 `dl_server` 参数来返回 `-1`（deadline）；
- 拆出 `__prio_less(a, a_dl_server, b, b_dl_server, in_fi)`：deadline 比较使用 `a_dl_server ?: &a->dl` 与 `b_dl_server ?: &b->dl`；`prio_less(a, b, in_fi)` 保留为 `__prio_less(a, a->dl_server, b, b->dl_server, in_fi)`，供 core tree 使用（core tree 上的任务并非正在被 pick，`p->dl_server` 仍有效）；
- `pick_next_task()`：新增 `max_dl_server`，每轮对各 sibling 的 `rq_i->core_pick = p; rq_i->core_dl_server = rq_i->dl_server;` 后用 `__prio_less(max, max_dl_server, p, rq_i->dl_server, fi_before)` 选最大，并更新 `max_dl_server`——即以 sibling pick 经由的 server（`rq_i->dl_server`）来判定其 deadline 优先级；
- commit 说明：`Fixes: bd9bbc96e835 ("sched: Rework dl_server")`，署名 Author Fernand Sieber、Signed-off-by Peter Zijlstra、Signed-off-by Ingo Molnar。

## 版本演进与当前进展

*current_version: v1（2026-11-12，`<20261112161548.78189-1-sieberf@amazon.com>`，5 补丁）*。

- v1（2026-11-12）：五补丁 + 自测发出。
- 2026-11-18：Peter 评审 3/5 接受、2/5 要求按折叠方案改。
- 2026-11-23：tip-bot 显示补丁拆为 sched/urgent 3 枚（两修复 + selftest）与 sched/core 1 枚（ranking `87a825f3c680`）；Fernand 回帖指出拆分依赖问题。
- 2026-11-29（今天）：ranking 补丁以 `edf8ee40167473828c1ae20ab9c6442f2e66dded` 合入 tip/sched/urgent；Ingo 在 selftest 线程回复「I've done this, thanks Fernand!」并发出包含 Fernand 4 个提交的 `[GIT PULL] scheduler fixes`（sched-urgent-2026-11-29）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前对 ranking 补丁「I don't love this, but I don't see another way either, so yes」；对 2/5 给出折叠替代实现。本日 commit 仍保留其 Signed-off-by，未见新反对。
- **Ingo Molnar（sched 维护者）**：今日将重做后的 ranking 补丁合入 tip/sched/urgent（CommitterDate 2026-11-29），并回复 Fernand 的 selftest 线程「I've done this, thanks Fernand!」，随后发 `[GIT PULL] scheduler fixes` 将本系列 4 个提交（Clear stale rq->dl_server、Don't charge forced idle、selftest、Rank DL server picks）一并提交 Linus。
- **Fernand Sieber（作者）**：此前报告了分支配对缺陷；今日具体请求内容未在本日缓存中获取到（只有 Ingo 的回复），但从 Ingo「I've done this」可确认其请求的处理已完成（ranking 移入 sched/urgent）。
- 无 NAK；此前「ranking 与 selftest 分属不同分支」的争议已由今日 sched/urgent 合入解决。

## 合入评估

*likelihood=merged*。ranking 补丁已以 `edf8ee40` 合入 tip/sched/urgent，系列 4 个提交均进入 Ingo 今日的 `[GIT PULL] scheduler fixes`（sched-urgent-2026-11-29），此前分支拆分问题消除。*blocking_issues*：无硬阻塞；等待 Linus 收取 GIT PULL（本日缓存未见合并确认）及 stable 回合配对。*next_action*：跟踪 Linus 合入及本系列在 stable 的回合（`Fixes: bd9bbc96e835` 等需与前面的 DL server 修复配套）。

## 效果评估

此前作者数据（2026-11-13）：5s 窗口 plain tip 10/10 失败 0.000%，全系列 31/31 通过 3.99-5.19%（预留 5%），作者 QEMU 自测。2026-11-23 合入 selftest commit 正文更新测量：在 2 cores x 2 threads 下，当「idle charge」与「core-wide DL server pick」两者都修时 CFS 份额 4.0-5.2%，任一缺失为 0.0%；Fernand 邮件确认缺 ranking 时 selftest 在 sched/urgent 上 8/8 失败（CFS 0-1% vs 2.5% 下限），有 ranking 即通过。本日 commit 正文未新增 benchmark 数据。

## 我可以参与的点

- **testing**：在真实带 core scheduling 的硬件上跑 `cs_dl_server_test`，确认 `edf8ee40` 合入 sched/urgent 后 selftest 在 sched/urgent 分支上通过（此前缺 ranking 时 8/8 失败）。
- **review**：核对 `__prio_less()` 新签名在 core tree 与 sched_domain 其它调用点的语义，确认 `__task_prio()` 传入 `dl_server` 后不影响 stop/DL/RT 排序。
- **discussion**：跟踪本系列进入主线及 stable 回合，确保 ranking 与两枚修复（`d2583cb03113`、`f4626e1c3c14`）成对回合。

## 参考链接

- lore thread（v1 cover）: https://lore.kernel.org/all/20261112161548.78189-1-sieberf@amazon.com/
- tip-bot Rank DL server picks（今天，sched/urgent）: https://lore.kernel.org/all/179596082758.1190409.3375537221335737018.tip-bot2@tip-bot2/
- Ingo Molnar 回复（今天）: https://lore.kernel.org/all/awwwe-xwrom2dc-K@gmail.com/
- Ingo `[GIT PULL] scheduler fixes`（今天）: https://lore.kernel.org/all/awwwY8hActOg4A7U@gmail.com/
- tip-bot Clear stale rq->dl_server（前序）: https://lore.kernel.org/all/179542707142.92412.17060348178534470717.tip-bot2@tip-bot2/
- tip-bot Don't charge forced idle（前序）: https://lore.kernel.org/all/179542706960.92412.5489131520729394753.tip-bot2@tip-bot2/
- tip-bot selftest（前序）: https://lore.kernel.org/all/179542706791.92412.6563925878089936362.tip-bot2@tip-bot2/
- Fernand 指出分支拆分问题（前序）: https://lore.kernel.org/all/20261123153725.33870-1-sieberf@amazon.com/
