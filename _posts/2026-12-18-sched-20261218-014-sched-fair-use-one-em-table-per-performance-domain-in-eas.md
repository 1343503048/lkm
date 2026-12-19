---
id: sched-20261218-014
date: 2026-12-18
subject: 'sched/fair: Use one EM table per performance domain in EAS'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: null
lore_url: https://lore.kernel.org/all/20261215150529.304774-2-lukasz.luba@arm.com/
authors:
- Lukasz Luba
- Vincent Guittot
maintainers_involved:
- Dietmar Eggemann
current_version: v1
patch_series:
- version: v1
  msgid: <20261215150529.304774-2-lukasz.luba@arm.com>
  date: 2026-12-15
  summary: feec() 每 PD 固定一张 EM 表快照，EM 变化时 fallback target=prev
  review_outcome: 12-18 Dietmar 给两行简化方案与 JUNO mismatch 数据（<0.02%）；等 Rafael ACK 2/2
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等 Rafael 对 patch 2/2 的 ACK
  - 按两行方案简化实现后需重发
  - 跨 PD 一致性问题残留
  next_action: 简化 patch 1/2 重发，Rafael ACK 后经 tip/sched/core 收取
contribution_opportunities:
- kind: testing
  description: 在 4+ PD 硬件与更高 EM 更新频率下补齐 em_mismatch 分布数据
- kind: review
  description: 评审简化后是否需要 per-wakeup EM 代数校验以解决跨 PD 一致性
generated_at: '2026-12-19T15:30:00'
source_email_count: 2
related_articles:
- sched-20261217-018
tags:
- cfs
- cpufreq
title: 'sched/fair: Use one EM table per performance domain in EAS'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-018-sched-fair-use-one-em-table-per-performance-domain-in-eas.html">sched-20261217-018</a>：Lukasz Luba（EM 维护者）在 patch 1/2 线程表示要等 Rafael Wysocki 对 patch 2/2 的 ACK，这样整个系列可经 `tip/sched/core` 合入、与 Vincent 的 v4 EEVDF 工作并行推进；当日缓存内补丁本体未获取到，合入可能性保守为 unknown。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-014-sched-fair-use-one-em-table-per-performance-domain-in-eas.html">sched-20261218-014</a>（今天）：**Dietmar Eggemann（Arm，EAS 维护者）在 1/2 线程连发两条技术 review**：① 指出 EM 在 `base_energy` 与 `prev/cur_delta` 计算之间变化时结果依然可疑，但 EM 变化期间返回 `target = prev` 放置任务是合理行为；对 `rcu_dereference_all()` 的命名表困惑，**建议 feec() 里只用两行代码**（`lockdep_assert(rcu_read_lock_any_held()); em_table = rcu_dereference_all(pd->em_table)->state;`）而不是新增 helper/文档/样板；② 补充 JUNO（6 CPU、2 PD）实测：每 100ms 切换一次 EM、rt-app 20 个小任务，530 万次 EAS wakeup 中 `em_mismatch` 仅 709 次（<0.02%），inter-PD mismatch（204）多于 intra-PD（45）。

## 背景与问题

EAS 的 `feec()`（find_energy_efficient_cpu）在一次 wakeup 评估中跨多个 performance domain 读能量模型（EM）表。EM 表可在运行时更新（thermal、`em_dev_perf_scale_update()` 等），RCU 保证读侧拿到的是一张完整存活的表，但**不能阻止指针在读侧临界区内被替换**——一次 wakeup 评估内不同 PD（甚至同 PD 不同阶段）可能用新旧两张表计算，得出不可比的能量估值。系列（Lukasz Luba 的 2 补丁，patch 1 由 Vincent Guittot 携带 sched 侧改动）让 feec() 对每个 PD 固定一张表快照。

## 技术方案

当日讨论聚焦 patch 1/2 的实现形态：Dietmar 建议放弃专门的 helper（含文档与样板代码），直接在 feec() 用两行——先 `lockdep_assert(rcu_read_lock_any_held())`，再 `em_table = rcu_dereference_all(pd->em_table)->state`（第二行在 `em_cpu_energy()` 已存在，只是上移两层并传 em_table 下去）。他也确认了一个语义边界：RCU 让 em_table 在读者使用期间存活、但不阻止指针被替换；且 feec() 跨多个 PD 的问题依然存在（多个 em_table 各自的快照时点不同）——所以「EM 变化期间 fallback 到 target=prev」是合理的兜底。Dietmar 对 `_all` 后缀的困惑（`rcu_dereference()` vs `rcu_dereference_all()`，前者已用于 `em_perf_state_from_pd()`）说明命名/文档也需打磨。

## 版本演进与当前进展

*current_version: v1（2 补丁系列在审；当日为 review 收敛，无新版本）*

- 12-18：Dietmar 两条 review 给出实现简化方向（去 helper、两行方案）与首批定量数据（mismatch 率）。

## Maintainer 意见与讨论焦点

- **Dietmar Eggemann**：方向认可（返回 prev 是 EM 变化时的正确兜底）；实现上要求简化（两行而非 helper）；指出跨 PD 的多表一致性问题依旧。
- **Lukasz Luba / Vincent Guittot**：当日未在缓存中回复（Lukasz 12-17 在等 Rafael 的 ACK）。
- 未解决：跨多个 PD 的 em_table 快照一致性（Dietmar 明说「we will still have an issue」）；`rcu_dereference_all()` 命名与 `em_perf_state_from_pd()` 用 `rcu_dereference()` 的不一致；Dietmar 的 intra-PD mismatch 计数代码还在补充中。

## 合入评估

*likelihood=medium*。EAS 维护者 Dietmar 已进入实质 review 且方向认可；收取路径明确（Rafael ACK patch 2/2 → 经 tip/sched/core）。*blocking_issues*：等待 Rafael 对 2/2 的 ACK；按 Dietmar 意见简化实现后需重发；跨 PD 一致性问题被明示为残留。*next_action*：作者按两行方案简化 patch 1/2 并重发，等 Rafael 的 ACK 后经 tip/sched/core 收取。*status=under_review*。

## 效果评估

Dietmar 的 JUNO 实测（6 CPU、2 PD、每 100ms 切 EM、rt-app 20 小任务）：

- 5,337,243 次 EAS wakeup，fail=0，`em_mismatch=709`（<0.02%）。
- 加分类后（同 setup）：1,432,477 次 wakeup，`em_mismatch_inter_pd=204`、`em_mismatch_intra_pd=45`——inter 多于 intra 符合预期（跨 PD 评估窗口更长）。

## 我可以参与的点

- kind: testing — Dietmar 自述「Will have to add test code to count possible intra PD mismatches」已完成一半（分类计数），但在更多 PD 数（>2）与更高 EM 更新频率下的 mismatch 分布仍无数据；在多 PD 硬件（如 4+ PD 的 big.LITTLE/DynamIQ）上跑同类 tracepoint 统计可补齐。
- kind: review — Dietmar 提出的两行简化与「跨 PD 一致性仍存」之间的差距值得评审：简化后是否需要 per-wakeup 的全局 EM 代数（generation）校验，是一个可以提出讨论的设计点。

## 参考链接

- Dietmar 的 review: https://lore.kernel.org/all/8150e95f-41bc-4456-a01b-f82a52de6ce7@arm.com/
- Dietmar 的 mismatch 数据: https://lore.kernel.org/all/d43b1c8c-a0b5-476a-b10d-3720ceaa3c70@arm.com/
- patch 1/2: https://lore.kernel.org/all/20261215150529.304774-2-lukasz.luba@arm.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-018-sched-fair-use-one-em-table-per-performance-domain-in-eas.html">sched-20261217-018</a>
- tip-bot commit: 未获取到
