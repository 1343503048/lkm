---
id: sched-20261209-013
date: '2026-12-09'
subject: 'sched/eevdf: Fix vprot across reweighting'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261016153721.7843-1-kayracizmeci@gmail.com>
lore_url: https://lore.kernel.org/all/20261016153721.7843-1-kayracizmeci@gmail.com/
authors:
- Kayra Cizmeci
maintainers_involved:
- Vincent Guittot
- Christian Loehle
current_version: v5
patch_series:
- version: v5
  msgid: <20261016153721.7843-1-kayracizmeci@gmail.com>
  date: '2026-10-16'
  summary: reweight_eevdf on_rq 分支平移 vprot + enqueue_task_fair cancel_protect_slice
  review_outcome: Vincent R-b，等 Peter 收取；11-18 作者补自测；12-09 Christian 认为应等下一个 merge
    window（非 urgent）
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 等待 Peter/sched 维护者按下一个 merge window 安排收取 v5
contribution_opportunities:
- kind: testing
  description: 在 renice/cgroup weight 变更 + slice protection 场景复测 vprot 正确性及嵌套 cgroup/迁移边界
- kind: review
  description: 复核 v5 on_rq/非 on_rq、curr/donor 与负值边界下的 vprot 数学一致性
- kind: discussion
  description: 关注合并窗口安排并向 Peter 提供额外测试数据支持收取
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261102-019
- sched-20261118-010
tags:
- eevdf
title: 'sched/eevdf: Fix vprot across reweighting'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-019-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261102-019</a>：Kayra Cizmeci 修 EEVDF 的 vprot（slice protection）在 reweighting 时的正确性 bug（v3→v4→v5 迭代，Vincent Guittot 全程 review 并给 `Reviewed-by`，v5 收敛等 Peter 收取）。作者当日对 Peter 温和 ping。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-010-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261118-010</a>：**作者自述「等得无聊就实测了」**——验证两件事：只有 sched 变更走新加路径、所有任务的 protection 处理正确；结果 ~318000 次 curr 的 reweight、其中 ~48000 次存活，无一异常。补丁仍处「等 Peter 收取」状态。
- sched-20261209（今天）：**Christian Loehle 评论合入时机**——认为这属于「should wait until the next merge window as they're not urgent enough」的修复，调侃「That would be a shame, I was well-entertained so far.」；无技术反对意见，也无新代码版本，补丁继续等维护者/合并窗口安排。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-019-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261102-019</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-010-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261118-010</a>：`reweight_eevdf()` 权重变化时 vprot 未跟 vruntime 平移，导致死掉的 protection 复活、活着的增减甚至死掉；v5 已收敛并具备 Vincent 的 `Reviewed-by`，只差 Peter 收取。作者 11-18 补了自测：~318000 次 curr reweight、其中 ~48000 次存活，未发现异常。
- sched-20261209（今天）：Christian Loehle 从合入时机角度评论：该修复不紧急，应等到下一个合并窗口；未质疑技术本身，也未提出新问题。

## 技术方案

- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-019-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261102-019</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-010-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261118-010</a>：v5 形态两处：`reweight_eevdf()` 的 `on_rq` 分支平移/重置 `se->vprot`；`enqueue_task_fair()` 的 `!curr` 路径在 `place_entity()` 后按 `task_current_donor()` 调 `cancel_protect_slice(se)`。11-18 无代码变化，仅有作者自测数据。
- sched-20261209（今天）：无代码改动、无新技术方案；仅有 Christian Loehle 关于合并窗口时机的评论。

## 版本演进与当前进展

*current_version: v5（2026-10-16，`<20261016153721.7843-1-kayracizmeci@gmail.com>`）*。

- v3→v4→v5（2026-10）：收敛为上述两处修改，Vincent Guittot 全程 review 并给 `Reviewed-by`。
- 2026-11-02：作者 reply 温和 ping Peter 是否可收取。
- 2026-11-18：作者补自测数据（~318k 次 curr reweight、~48k 次存活，无一异常）。
- 2026-12-09（今天）：Christian Loehle 评论应等下一个 merge window（非 urgent），无新版本/无收取动作。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：前序全程 review 并给 `Reviewed-by`（v5 已收敛），今日无新表态。
- **Christian Loehle（reviewer）**：今日表示该修复不够紧急、应等下个合并窗口；纯时机/释出节奏意见，无技术反对或 NAK。
- **Peter Zijlstra（sched 维护者）**：前序被作者 ping 与等待收取；今日缓存无 Peter 新回复。
- 无未解决技术分歧；唯一待决是收取/合并窗口时机。

## 合入评估

*likelihood=high*。补丁已收敛为 v5、具 Vincent `Reviewed-by`、作者补过自测数据，无技术争议；今日 Christian Loehle 仅评论应等待下一个 merge window（非 urgent），意味着可能不会作为 urgent fix 立即收取，而是排入下个合并窗口。*blocking_issues*：无技术阻塞；仅有合并窗口时机。*next_action*：等待 Peter/sched 维护者按合并窗口安排收取 v5；作者保持 ping/响应即可。

## 效果评估

本日无新数据。前序作者自测（2026-11-18）：约 318000 次 curr reweight，其中约 48000 次存活，验证只有 sched 变更走新路径且所有任务 protection 处理正确，未观察到异常。未提供业务 benchmark 数字。

## 我可以参与的点

- **testing**：在 EEVDF 负载（renice/cgroup weight 变更 + slice protection）下复测 vprot 正确性，验证 `reweight_eevdf()` 的 `on_rq` 平移与 `enqueue_task_fair()` 的 `cancel_protect_slice()` 在嵌套 cgroup/CPU 迁移场景无回归。
- **review**：复核 v5 在 `on_rq`/非 `on_rq`、curr/donor（proxy execution）与负 vruntime/vprot 边界下的数学一致性。
- **discussion**：关注合并窗口安排；如需可向 Peter 提供额外测试数据支持收取。

## 参考链接

- v5 补丁: https://lore.kernel.org/all/20261016153721.7843-1-kayracizmeci@gmail.com/
- Christian Loehle 今日回复: https://lore.kernel.org/all/708644f5-51c7-4559-9a21-0c33513d1e77@arm.com/
- lore thread: https://lore.kernel.org/all/20261016153721.7843-1-kayracizmeci@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
