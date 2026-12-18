---
id: sched-20261126-013
date: '2026-11-26'
subject: 'sched/core: Activate blocked donor when no owner is found'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261023220431.1106611-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/CANDhNCpb3pt=9SwKXSFegYHwLBURv1nm_0fF3kYmev_zroneAw@mail.gmail.com/
authors:
- John Stultz
maintainers_involved: []
current_version: v33
patch_series:
- version: v33
  msgid: <20261023220431.1106611-4-jstultz@google.com>
  date: '2026-10-23'
  summary: 3/7：mutex 慢路径无 owner（含 null mutex）时激活 blocked donor 抢锁；作者今日决定去掉 early return、改总是
    goto activate
  review_outcome: 作者接受评审意见并预告简化实现；下一版未发出
upstream_commit: null
fixes_commit: f13beb010e4a
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 去掉 shortcut 的修改尚未发版
  - 统一 activate 对 null 场景与开销的影响待确认
  - 属 RFC 阶段 v33 系列
  next_action: 作者发下一版（去掉 early return）并说明覆盖场景；评审者确认
contribution_opportunities:
- kind: review
  description: 审阅总是 goto activate 后所有入口（owner/blocked_on/mutex 为 NULL）的锁与状态前置条件
- kind: testing
  description: 构造无 owner / null mutex 的慢路径复现，验证 donor 不再被长期停用
- kind: discussion
  description: 讨论统一 activate 的额外唤醒/开销及是否需要条件区分
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261024-001
- sched-20261026-006
tags:
- proxy_execution
title: 'sched/core: Activate blocked donor when no owner is found'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>：John Stultz 的 proxy execution 第 5 阶段「Sleeping Owner Handling」v33（7 补丁）之 3/7——K Prateek Nayak 的作者修改：mutex 慢路径未观察到 owner（或 `blocked_on`/mutex 为 NULL）时唤醒 blocked donor 抢锁，避免 donor 被停用后要等成为 first waiter 才被自然唤醒而中断代理；v33 新增了 null mutex 情况（`Fixes: f13beb010e4a`）。
- <a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>：K Prateek Nayak 密集 review v33 各补丁，指出 blocked donor 入睡需补设 PSI flags、可用 `DEQUEUE_DELAYED` 早退等；7/7 的 get/put、`TASK_WAKING` 竞态与 DL 带宽记账成为焦点。
- sched-20261126（今天）：John Stultz 回复评审（请见谅迟复）——**认为应直接删掉 3/7 里的 early return 条件，改为总是 `goto activate`**：该 shortcut 可能跳过了太多逻辑，而把逻辑再复制一遍会变得很乱。当日无新版本发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>）在 proxy execution 的 sleeping-owner 模型中，blocked donor 由 owner 的等待表管理，正常是在 owner 唤醒时被重新激活。但 mutex 慢路径某些情况下观察不到 owner（或 `blocked_on`/mutex 为 NULL），若不主动唤醒，donor 会被停用并要等它自己成为 first waiter 才被自然唤醒，期间 proxy 关系中断、任务继续受阻。3/7 的修法是在此时直接唤醒 blocked donor 去抢锁。

今日的讨论点：3/7 中有一个 early-return 条件（shortcut）——作者复看评审意见后认为它可能跳过太多逻辑，复制会杂乱。

## 技术方案

（承接 v33 的 3/7）3/7 `sched/core: Activate blocked donor when no owner is found`（`Fixes: f13beb010e4a`）：mutex 慢路径未找到 owner（或 `blocked_on`/mutex 为 NULL）时，调用激活路径唤醒 blocked donor 抢锁，v33 相比早版补上了 null mutex 情形。

今日作者提出的修改方向：去掉 early return 的 conditional shortcut，改为无条件 `goto activate`——

> Yeah. Looking at this more, I'm thinking we should just drop the early return conditional and just always call goto activate, as the shortcut potentially skips maybe too much logic, and duplicating it all will just get messy.

## 版本演进与当前进展

*current_version: v33（2026-10-23，`<20261023220431.1106611-4-jstultz@google.com>`，v33 系列中的 3/7）*。

- 10-24 / 10-26：v33 发出并获 K Prateek 等 review；作者跟进。
- 11-26（今天）：作者回帖表示将去掉 early return、总是走 activate；下一版尚未发出。

## Maintainer 意见与讨论焦点

- **John Stultz（作者）**：接受评审意见，决定删除 shortcut、统一走 `goto activate`，理由是 shortcut 可能跳过过多逻辑、复制又会杂乱。
- 今日缓存中无维护者/评审者新表态（回帖对象为邮件列表中该补丁的评审者）。
- 未决/分歧：early return 到底跳过了哪些逻辑（可能涉及 `blocked_on`/mutex 为 NULL 的判定与 rq 锁状态）、是否所有情形都应该 activate，需在下一版中给出清晰代码与注释。

## 合入评估

*likelihood=medium*。方向（让无 owner 时也走激活路径）在 v33 评审中未见反对，作者已将评审建议收敛为简化实现；但修改未成代码、作为 RFC 系列一部分仍需整体推进。

*blocking_issues*：① 修改尚未发版；② 去掉 shortcut 后可能导致的冗余激活/额外开销或对某些 null 场景的误触需要确认；③ 属 RFC 阶段系列。

*next_action*：作者发出下一版（去掉 early return、统一 activate）并说明覆盖的所有场景；维护者/评审者确认。

## 效果评估

- 无性能数据；本补丁是正确性修复（避免 blocked donor 在无 owner 路径被停用而中断代理）。

## 我可以参与的点

- **review**：审阅去掉 early return、总是 `goto activate` 后的所有入口（owner 为 NULL、`blocked_on` 为 NULL、mutex 为 NULL）是否都满足锁与状态前置条件。
- **testing**：构造 mutex 慢路径无 owner / null mutex 的复现场景，验证 donor 不再被长期停用。
- **discussion**：讨论统一 activate 是否会带来不必要的唤醒/开销，以及是否需要按条件区分。

## 参考链接

- John 今日回复: https://lore.kernel.org/all/CANDhNCpb3pt=9SwKXSFegYHwLBURv1nm_0fF3kYmev_zroneAw@mail.gmail.com/
- v33 3/7: https://lore.kernel.org/all/20261023220431.1106611-4-jstultz@google.com/
- 前几日文章: <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>、<a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>
