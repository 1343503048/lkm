---
id: sched-20261208-020
date: '2026-12-08'
subject: 'sched/eevdf: Fix vprot across reweighting'
subsystem: sched
type: fix
status: stalled
severity: medium
thread_root_msgid: <20261016153721.7843-1-kayracizmeci@gmail.com>
lore_url: https://lore.kernel.org/all/20261016153721.7843-1-kayracizmeci@gmail.com/
authors:
- Kayra Cizmeci
maintainers_involved:
- Vincent Guittot
current_version: v5
patch_series:
- version: v4
  msgid: <20261016150402.6952-1-kayracizmeci@gmail.com>
  date: '2026-10-16'
  summary: sched_change_end() 路径改为 active 时 cancel protection，重算收敛回 reweight_eevdf()
  review_outcome: Vincent「looks good for me」
- version: v5
  msgid: <20261016153721.7843-1-kayracizmeci@gmail.com>
  date: '2026-10-16'
  summary: 采用 Vincent 的注释文案、收下 Reviewed-by
  review_outcome: Vincent Reviewed-by；作者未做运行时测试；12-08 再次 gentle ping Peter，无回复与合入
upstream_commit: null
fixes_commit: 80390ead2080
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等待 Peter Zijlstra 收取或回复（近两月无行动，作者今天再次 ping）
  - 作者自述 Not tested，缺运行时验证数据
  next_action: Peter 回应并收取 v5 或提修改意见；作者补充 sched_change 路径测试数据；必要时 rebase 到新 tip 并发
    v6
contribution_opportunities:
- kind: testing
  description: 验证 sched_change 路径 vprot 与 vruntime 一致性及 cancel_protect_slice 触发，并回帖公平性/延迟数据
- kind: review
  description: 复核 v5 与 EEVDF protection 其它设置/取消点的一致性及 reweight_eevdf 更新顺序
- kind: discussion
  description: 确认 v5 是否被遗漏、需否 rebase/selftest，帮助推进 Peter 收取
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261016-001
tags:
- eevdf
- cfs
title: 'sched/eevdf: Fix vprot across reweighting'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/16/sched-20261016-001-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261016-001</a>：Kayra Cizmeci 修复 EEVDF 中「vprot（slice protection）在 reweighting 时可能出错」的 bug：任务 vruntime 改变时，已死掉的 protection 可能复活、或活着的 protection 增减甚至死掉，破坏保护切片的正确性。当天 v3→v4→v5 快速迭代，Vincent Guittot 全程 review 并最终给出 Reviewed-by，v5 已收敛，等 Peter 收取。作者连续标注「Not tested」，无任何运行时验证或量化数据。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-020-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261208-020</a>（今天）：**作者 Kayra Cizmeci 再次发出 gentle ping**（「I was bored then I remembered this. I already pinged this, tho not much happened since the last time. ... Gentle ping, Peter :-). Or should I do anything else?」），询问 Peter Zijlstra 是否还需要做其它事；本日无维护者回复、无新版本补丁、仍为 v5，自 2026-10-16 以来未见合入或进一步评审。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/10/16/sched-20261016-001-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261016-001</a>）`reweight_eevdf()` 在任务权重（priority/weight）改变时重算 deadline、vruntime 等，但 `vprot`（EEVDF slice protection 的保护点，见 `bcd74b2ffdd0`「Only set slice protection at pick time」）没有被一致地跟随 vruntime 平移，导致「dead protection 可能复活、alive protection 可能增减甚至死掉」。作者给两处 `Fixes:`：`80390ead2080 ("sched/fair: Separate se->vlag from se->vprot")` 与 `bcd74b2ffdd0 ("sched/fair: Only set slice protection at pick time")`。这是 EEVDF 正确性问题，不是性能优化。

2026-10-16 当日 v3→v4→v5 的讨论已收敛（v5 获 Vincent Guittot 的 `Reviewed-by`，无阻塞）；此后补丁一直未被收取，作者今天再次 ping，说明「tho not much happened since the last time」，讨论本身无新的技术焦点。

## 技术方案

最终 v5 形态（`kernel/sched/fair.c`，+13/−2）分两处：

- `reweight_eevdf()` 的 `on_rq` 分支里：`rel_vprot` 时 `se->vprot += avruntime`；否则若 `curr`，`se->vprot = se->vruntime`。
- `enqueue_task_fair()` 的 `!curr` 路径里：`place_entity()` 之后，若 `task_current_donor(rq, p)` 则 `cancel_protect_slice(se)`（带注释说明 `sched_change` 模式下 `cfs_rq->curr == NULL` 但 `rq->donor == p`）。

关键设计取舍来自 Vincent Guittot 的 review 引导：**不要试图在所有路径上让 vprot 完全正确**——「trying to keep vprot correct in all cases is not worth the effort, nor is it achievable without cost」。改 prio/slice 后任务本就不一定还是最优选择，正确做法是 best-effort：要么跟随重算、要么直接取消/缩减保护，确保不会拿到过长的保护切片。

## 版本演进与当前进展

*current_version: v5（2026-10-16，`<20261016153721.7843-1-kayracizmeci@gmail.com>`，单补丁；v3→v5 同日迭代）*。

- v3（`<20261016084604.17999-1-kayracizmeci@gmail.com>`）：初始修复，在 `enqueue_task_fair()` 的 `!curr` 路径内做 protection 扩展，被 Vincent 评价「spread this all over the code」不优雅。
- v4（`<20261016150402.6952-1-kayracizmeci@gmail.com>`）：按 Vincent 意见，`sched_change_end()` 路径不再扩展 protection，改为 active 时直接 cancel；把重算收敛回 `reweight_eevdf()` 内。
- v5（`2026-10-16`）：采用 Vincent 给的注释文案、收下 `Reviewed-by: Vincent Guittot`；作者自述仍「Not tested」（<a class="article-ref" href="/lkm/2026/10/16/sched-20261016-001-sched-eevdf-fix-vprot-across-reweighting.html">sched-20261016-001</a>）。
- **2026-12-08（今天）**：作者再次 gentle ping Peter 并询问是否还需要做别的事；无新版本、无回复、无合入。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：2026-10-16 逐版 review，态度从「this part looks good」「但 `se != curr` 为何需要」到给出自己的重构建议，再到「yes, looks good for me」并最终给出 `Reviewed-by`；核心分歧已在 v3→v4 解决（反对把 vprot 修正逻辑散布到各调用点，主张收敛在 `reweight_eevdf()`、`sched_change` 路径只做 cancel）。本日无新回复。
- **Peter Zijlstra（sched 维护者）**：补丁待其收取；今天作者直接 ping Peter，本日缓存未见回复。
- 作者 Kayra Cizmeci：称此前已 ping 过但进展不多，询问是否还应做什么；本日无新版本。
- 无 NAK；唯一未决是维护者收取动作与作者自述的运行时验证缺口。

## 合入评估

*likelihood=high*。方案已获 Vincent Guittot 的 `Reviewed-by`，实现形态收敛、无实质阻塞；但自 2026-10-16 以来已近两个月未合入，作者两度 ping 仍无维护者响应，且作者自述未做运行时测试。*blocking_issues*：① 等待 Peter Zijlstra 收取/回复（近两月无行动，今天再次 ping）；② 作者明言「Not tested」，缺运行时验证；③ 无 `Fixes`/stable 标签之外的合入记录或 tip-bot 通知。*next_action*：Peter 回应并收取 v5（或提出修改要求）；作者可补真实测试（sched_change 路径 vprot 转换与 `cancel_protect_slice()` 触发验证）以增加说服力；若维护者要求，再发 v6。

## 效果评估

作者连续标注「Not tested at all」/「Compile tested only」/「Not tested」，无任何运行时验证或量化数据。属正确性修复，效果为逻辑推演，未见测试数据；今天邮件也未提供测试数据。

## 我可以参与的点

- **testing**：在本地验证 `sched_change` 路径（`sched_setattr()` 改变 weight/priority）下 `vprot` 的转换是否与 `vruntime` 一致，以及 `cancel_protect_slice()` 在 `!curr` 且 `task_current_donor()` 为真时是否正确触发；记录公平性/延迟对比数据并回帖，补上作者「Not tested」的缺口。
- **review**：复核 v5 两处改动与 EEVDF slice protection 其它设置/取消点（`bcd74b2ffdd0`、`set_protect_slice()`、`protect_slice()`）的一致性，确认 `rel_vprot` 分支的 `avruntime` 计算与 `reweight_eevdf()` 其它字段更新顺序无误。
- **discussion**：在列表上再次确认 v5 是否被遗漏或需要 rebase 到新 tip（近两月内核状态变化）、是否需要补充 selftest 或文档，帮助作者与 Peter 推进收取。

## 参考链接

- v5 补丁: https://lore.kernel.org/all/20261016153721.7843-1-kayracizmeci@gmail.com/
- v4 补丁: https://lore.kernel.org/all/20261016150402.6952-1-kayracizmeci@gmail.com/
- v3 补丁: 未获取到 lore 链接（v3 msgid 未在可用邮件缓存中）
- Vincent Guittot 最终 Reviewed-by: 未获取到 lore 链接（该 msgid 未在可用邮件缓存中）
- Kayra Cizmeci gentle ping（今天）: https://lore.kernel.org/all/axgQwcyaUUjugBlf@scheduler.schedules/
- tip-bot commit / stable backport: 未获取到
