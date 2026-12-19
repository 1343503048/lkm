---
id: sched-20261218-007
date: 2026-12-18
subject: 'sched/fair: Clear ->h_load_next when unregistering a cgroup'
subsystem: sched
type: bug
status: merged_tip
severity: high
thread_root_msgid: <20261218155307.2243751-1-rkeilty@meta.com>
lore_url: https://lore.kernel.org/all/20261218155307.2243751-1-rkeilty@meta.com/
authors: []
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v3
  msgid: null
  date: null
  summary: f85fd15b0da7：unregister_fair_sched_group 清 h_load_next；未进主线，85570f10a4c6
    后不再适用
  review_outcome: 当年讨论中疑 rq 锁依赖（Rick 12-18 反驳该疑虑）；tip:sched/urgent 后续收有该修复
upstream_commit: null
fixes_commit: null
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues:
  - mainline 侧在 85570f10a4c6 之后的 rebase 版本（v4）尚未有明确认领
  next_action: Peng/Cruz 或 Rick 发 v4 rebase 到 mainline（Rick 提出两周内可代发，原作者署名）
contribution_opportunities:
- kind: new_patch
  description: 在 Rick 的两周窗口内协作 v4（rebase mainline + changelog 补全），或在自家分支先行携带验证
- kind: review
  description: 正式确认 Rick 的「不依赖 rq 锁」RCU 论证，消除当年搁置 v3 的疑点
generated_at: '2026-12-19T15:30:00'
source_email_count: 2
related_articles: []
tags:
- cfs
- cgroup
- crash
title: 'sched/fair: Clear ->h_load_next when unregistering a cgroup'
layout: article
---

## TL;DR

Meta 在生产环境持续命中 `update_cfs_rq_h_load()` 的 NULL 解引用（arm64 KVM 宿主、Neoverse V2，6.18 与 7.3 都出现、7.3 更频繁）：cgroup 注销后其 `cfs_rq->h_load_next` 仍指向已释放的 sched_entity，唤醒路径拿着 `p->pi_lock` 走 `task_h_load()` 时踩空。修复（`unregister_fair_sched_group()` 时清 `->h_load_next`）已在 `tip:sched/urgent`（Peter Zijlstra 的合并邮件），但此前的 v3（`f85fd15b0da7`）从未进入主线、且在 `85570f10a4c6`（"sched/eevdf: Move to a single runqueue"）之后不再能干净 apply。Meta 的 Rick Keilty 12-18 回帖给出生产 vmcore 证据与锁分析，并提出若原作者（Peng、Cruz）不重发，他可代发 rebase 到 mainline 的 v4。

## 背景与问题

`sched_unregister_group()` 走 `unregister_fair_sched_group()` 时不清 `cfs_rq->h_load_next`，此后 RCU 宽限期内读侧仍能走到悬垂指针。Rick 的生产证据（Neoverse V2 arm64 KVM 宿主，与此前 Peng 报告的签名一致）：

- 三份 vmcore 各有 130-253 个 `cfs_rq` 的 `->h_load_next` 指向无主 entity（几分钟到几小时前释放的 cgroup 留下）；其中两份存在并发唤醒重指路径，符合 changelog 里的 A->B->C 时序。
- 唤醒路径 NULL deref，持 `p->pi_lock`，无 NUMA balancing 参与。
- 在 x86 VM 的 mainline 上：负载下创建/删除嵌套 cpu cgroup，无补丁时每个 CPU 的父级 `->h_load_next` 都指向已释放 entity，有补丁时为零。

Rick 同时回应了此前合并讨论中的疑点：该修复**不依赖 rq 锁**——`unregister_fair_sched_group()` 由 `sched_unregister_group()` 调用，后者在又一个 RCU 宽限期后才释放 group；宽限期后开始的读者看到已清的指针或更新的，宽限期前开始的读者仍能读到完好内存；且只有空 group 会被注销，没有谁会再把死 entity 存回去。

## 技术方案

单补丁：`unregister_fair_sched_group()` 清除 `cfs_rq->h_load_next`（及关联链），保证 group 释放前读者不再持有指向其 entity 的链表。补丁本体不在当日缓存（tip:sched/urgent 版本为 Peter 合并邮件所指向的 commit），当日证据来自 Rick 的分析与复现描述。

## 版本演进与当前进展

*current_version: v3（f85fd15b0da7，未进主线；tip:sched/urgent 已有合并版本）*

- 一段时间以来存在至少 v1-v3 迭代（作者 Peng、Cruz，完整姓名未获取到）；v3 `f85fd15b0da7` 未到 Linus、在 `85570f10a4c6` 后不再适用。
- tip:sched/urgent 已合并该修复（Peter 的邮件，msgid `<aWilDYZ8S-yoZA9u@templeofstupid.com>`，具体 commit hash 未获取到）；同日 0-day 对 tip:sched/urgent HEAD `e604ec6f3c03`（另一 commit "sched/core: Don't lower rq->next_class in proxy_reset_donor()"）报 BUILD SUCCESS，说明该 urgent 分支处于活跃合并期。
- 12-18 Rick 提出可代发 v4（同代码 rebase mainline、原作者署名、补全 changelog）。

## Maintainer 意见与讨论焦点

- Peter Zijlstra：已把该修复收入 tip:sched/urgent（12-18 无新发言）。
- Rick Keilty（Meta，报告方）：确认生产命中、给出 vmcore 与 x86 复现、反驳「依赖 rq 锁」的疑虑、询问 v3 被搁置的原因并主动提出 v4。
- 未解决：v3 为何未进主线（Rick 猜测与当年讨论中的疑问有关，未获答复）；mainline 上 `85570f10a4c6` 之后的等价修复由谁以什么版本落地。

## 合入评估

*likelihood=merged*。修复已在 `tip:sched/urgent`（Peter 合并邮件为证）；该分支例行进入主线的 urgent 修复流。*merged_branch*：`tip/sched/urgent`。遗留问题：tip 版本与 mainline rebase（v4）的关系、是否需要 Rick 的 v4 走主线流程，取决于 Peng/Cruz 是否重发（Rick 提出两周内可代发）。*status=merged_tip*。

## 效果评估

- 生产：Meta arm64 KVM 宿主 6.18/7.3 命中同签名 NULL deref（7.3 更频繁）；vmcore 130-253 个 stale `h_load_next`。
- 复现：x86 VM mainline 上负载下嵌套 cpu cgroup 创建/删除——无补丁 100% 留 stale 指针，有补丁 0%。

## 我可以参与的点

- kind: new_patch — Peng/Cruz 若不重发，主线 rebase 版（v4）尚无人认领前 Rick 已表示可代发；若希望跟进，可在其两周窗口内主动协作（提供 rebase 后的 review 或在自维护分支先行携带，属自家分支回合场景）。
- kind: review — Rick 的「不依赖 rq 锁」论证（RCU 宽限期边界分析）值得在 v4 讨论中被正式确认——此前正是这个疑点疑似导致 v3 搁置。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261218155307.2243751-1-rkeilty@meta.com/
- Peter 的 tip:sched/urgent 合并邮件: https://lore.kernel.org/all/aWilDYZ8S-yoZA9u@templeofstupid.com/
- 0-day tip:sched/urgent BUILD SUCCESS: https://lore.kernel.org/all/20261218143005.6U12M0Ts-lkp@intel.com/
- tip-bot commit: 未获取到（tip commit hash 未在缓存邮件中出现）
- 历史脉络: 10 月的 "Rework/fix task_h_load()" 系列（<a class="article-ref" href="/lkm/2026/10/02/sched-20261002-011-sched-fair-rework-fix-task-h-load.html">sched-20261002-011</a>、<a class="article-ref" href="/lkm/2026/10/14/sched-20261014-008-sched-fair-rework-fix-task-h-load.html">sched-20261014-008</a>）重构了 task_h_load 路径，本修复是其在 cgroup 注销侧的补丁
