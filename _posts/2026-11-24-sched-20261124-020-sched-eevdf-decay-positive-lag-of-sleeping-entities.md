---
id: sched-20261124-020
date: '2026-11-24'
subject: 'sched/eevdf: Decay positive lag of sleeping entities'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/50f73e24-bf40-4fcf-a232-8747087ddbeb@arm.com/
authors:
- Vincent Guittot
maintainers_involved: []
current_version: v3
patch_series:
- version: v3
  msgid: <20261106151947.3991524-2-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁系列 patch 01/20：wakeup 入队时用 decay_entity_lag() 衰减睡眠任务的正 lag
  review_outcome: Peter/Kayra 评审系列；Elif 今日实测报告默认 slice + 连续 rt-app 下 cyclictest 延迟严重回退
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 01/20 decay_entity_lag() 引起 cyclictest 延迟回退，待作者分析调整
  - 08/20 push 机制实现方式未定
  - 20 补丁规模大需进一步拆分
  next_action: Vincent 回应 Elif 数据并评估调整衰减策略，再与 Peter 收敛 08/20 出 v4
contribution_opportunities:
- kind: testing
  description: 在其它平台复现 cyclictest + 连续 rt-app 场景并对比不同衰减假设
- kind: review
  description: 评估 decay_entity_lag 条件化与 08/20 复用 rq->cfs_tasks 的可行性
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-002
- sched-20261109-002
- sched-20261118-005
tags:
- eevdf
- cfs
- perf
title: 'sched/eevdf: Decay positive lag of sleeping entities'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、让 feec() 按 cost+slice 选 CPU、修复多任务同时醒来堆叠同一 idle CPU。dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%；cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：Peter Zijlstra 评审 02/06/08——对 08/20（fair push task 机制）质疑为何新增列表与 plist，建议复用 `rq->cfs_tasks`；对 02/20 要求补 `WRITE_ONCE`/文档消 KCSAN；对 06/20 指出应用 `rcu_dereference_all()` 且只选最早一个 slice_cpu。Vincent 逐条回应。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>：Kayra Cizmeci 与 Vincent 就 01/20「正 lag 衰减」的 `decay_entity_lag()` 假设展开辩论——Kayra 质疑「睡眠任务按 sleep_time 的 1/3 计运行时间」，Vincent 用 place_entity 的平均 vruntime 推导辩护；Kayra 承认两假设差别不大，表示会实测两者差异。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-020-sched-eevdf-decay-positive-lag-of-sleeping-entities.html">sched-20261124-020</a>（今天）：**Elif Topuz（Arm）在 Ampere Altra（160 CPU）上给出实测报告，对 01/20 不利**——用 cyclictest（3777us period）叠加 2×NR_CPUS rt-app 任务，连续 rt-app + 默认 slice 时 cyclictest 延迟全面恶化：P50 53→1979us、P90 54→5637us、P99 56→7119us、P99.9 287→9264us、Max 3996→10895us；连续 rt-app + 8/16ms slice 时 P99.9 269→9126us、Max 11880→15429us；periodic rt-app 下默认 slice P90 901→2734us（P99 4366→5055us），8/16ms slice 则改善（P99 86→77、P99.9 291→161）。作者定位差异来自 `decay_entity_lag()`：多数时候 cyclictest 的 lag 被衰减到 0，无法抢占 rt-app 任务。hackbench 连续 rt-app 默认 slice 场景最坏执行时间约差 50%（如 process pipe f=160 14.105→21.404s，-51.7%）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> / <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>）EEVDF 落地后仍有一类延迟问题：多个短 slice 任务同时运行时，任务容易堆叠在同一颗 CPU 上——即使系统里有 idle CPU，也只有第一个任务能立即运行，其余要等；同时「永恒的正 lag」会让长时间睡眠、攒了大量正 lag 的任务在醒来时抢占/挤占短任务，让短任务无法先跑。系列目标是分块收敛这些角例：正 lag 的记账、slice 参与 CPU 选择、短任务在 wakeup 时「没被选中」后的补救迁移，以及 EAS（feec）对 slice 的考虑。

其中 patch 01/20 `sched/eevdf: Decay positive lag of sleeping entities` 在 wakeup 入队时用 `decay_entity_lag()` 按睡眠时长、cfs 负载与该任务权重衰减正 lag（负 lag 已由 delayed dequeue 处理）；其假设（睡眠任务本应运行 sleep_time 的 1/3）是 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a> 辩论的焦点。今日 Elif 的测试显示该衰减在「cyclictest + 连续 rt-app」这类场景会把 cyclictest 赖以抢占大正 lag 衰减掉，造成严重延迟恶化。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）系列把 20 个补丁分成 5 个部分：

- **Patch 1-4（正 lag 衰减）**：`decay_entity_lag()` 在 wakeup 入队时用睡眠时长与 cfs 负载、任务权重衰减正 lag；并在「prev CPU 进入过 idle」「迁移且 prev 已 idle」「在 idle CPU 醒来」三种情形重置 lag，杜绝长时间睡眠任务凭陈旧正 lag 抢占短任务。
- **Patch 5-6（slice 参与选 CPU）**：为每个 CPU 缓存 lockless 的 `min_slice`（`struct rq` 内，范围 [100us:100ms]），并在选 CPU 时新增「min slice 检查」层级，帮醒来的任务选到能最快运行的那颗 CPU。
- **Patch 7-12（fair 的 push 回调）**：为 fair 类新增 push 任务机制（patch 8）、优化（patch 9）、rq flag 传给 tick 参数以在 tick 中强制迁移（patch 10）、force push（patch 11）、并让 `select_idle_sibling` 支持「非 wakeup」场景（patch 12），使 `select_task_rq_fair()` 能对已入队的任务重新选 CPU。
- **Patch 13-15（push 迁移没跑上的短任务）**：把「设为 next buddy 但仍未被 pick」的短 slice 任务加进 pushable 列表（patch 14），并启用 preempt short 的 push（patch 15），让它们有机会被 push 到更合适的 CPU。
- **Patch 16-19（feec 用 cost 而非 spare capacity）**：energy model 增加「取前一状态」函数（16）、移除未用的 `em_cpu_energy()`（18），feec() 改用 cost 并在 cost 相同时按 slice 选 CPU（17/19）。
- **Patch 20（修堆叠）**：当多个任务同时醒来选中同一 idle CPU 时，只有第一个立即运行；补丁利用 push 回调为「输掉竞争、没被 pick」的任务找别的 CPU，并让更高调度类也走 `wakeup_preempt`。

今日无代码变更；Elif 的测试针对上述 patch 01/20（v3）。

## 版本演进与当前进展

*current_version: v3（2026-11-06，`<20261106151947.3991524-2-vincent.guittot@linaro.org>`，系列 20 补丁之 patch 01/20）*。v3 相对 v2 的变化：移除 wake_affine 里的 min_slice 比较（最终无收益）、新增迁移时重置 lag、修复 idle CPU 堆叠角例、并尽量吸收 v2 收到的全部意见。v3 发出后先后经历 Peter Zijlstra 评审（2026-11-09）、Kayra 与 Vincent 关于 01/20 衰减假设的辩论（2026-11-18），今日新增 Elif Topuz 的 Ampere Altra 实测数据（2026-11-24）。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（作者，sched/fair 维护者）**：此前用数学推导为 1/3 假设辩护（`place_entity` 后平均 vruntime 与 lag 分布）；截至本日缓存，尚未对 Elif 的测试结果作出回应。
- **Andrea Righi / Kayra Cizmeci 等评审**（前情）：Kayra 曾质疑 `decay_entity_lag()` 的 1/3 假设并预告实测；Peter 曾指出 08/20 push 机制应复用 `rq->cfs_tasks` 而非新增列表。
- **Elif Topuz（Arm，测试者）**：指出 01/20 的 `decay_entity_lag()` 是 cyclictest 延迟恶化的来源——「most of the time cyclictest's lag reduced to zero after decay_entity_lag(), and it cannot preempt the rt-app tasks」；连续 rt-app + 默认 slice 是最坏情况，periodic rt-app + custom 8/16ms slice 则看到改善（P99.9 291→161、P99 86→77）。
- 此前的争议（08/20 push 实现方式、01/20 衰减系数）仍未见最终结论；今日新增的是一组对 01/20 不利的硬数据。

## 合入评估

*likelihood=medium*。系列规模大（20 补丁）且已获维护者/资深 reviewer 持续评审，但 01/20 的衰减假设在 Elif 的 160-CPU 实测中出现明显 RT/周期任务延迟回退（默认 slice 下 P99/P99.9 提升两个数量级），作者必须回应/调整衰减策略或证明测试配置差异；08/20 push 机制实现方式仍待定。*blocking_issues*：① 01/20 `decay_entity_lag()` 的延迟回退需作者分析并提出修正（或限定条件）；② 08/20 push 机制实现方式（新列表 vs 复用 `rq->cfs_tasks`）未定；③ 20 补丁需拆得更可评审。*next_action*：Vincent 回应 Elif 数据、评估是否调整衰减逻辑/系数，并与 Peter 就 08/20 收敛后出 v4。

## 效果评估

Elif Topuz 的测试（Ampere Altra 160 CPU，cyclictest 3777us period，2×NR_CPUS rt-app，每次 130 秒；单位 us）：

连续 rt-app：

| Slice | Kernel | P50 | P90 | P99 | P99.9 | Max |
|:--|:--|--:|--:|--:|--:|--:|
| Default | base | 53 | 54 | 56 | 287 | 3996 |
| Default | patch | 1979 | 5637 | 7119 | 9264 | 10895 |
| 8/16 ms | base | 53 | 54 | 56 | 269 | 11880 |
| 8/16 ms | patch | 53 | 54 | 62 | 9126 | 15429 |

periodic rt-app：

| Slice | Kernel | P50 | P90 | P99 | P99.9 | Max |
|:--|:--|--:|--:|--:|--:|--:|
| Default | base | 56 | 901 | 4366 | 6156 | 9039 |
| Default | patch | 60 | 2734 | 5055 | 6395 | 9165 |
| 8/16 ms | base | 56 | 61 | 86 | 291 | 554 |
| 8/16 ms | patch | 56 | 59 | 77 | 161 | 540 |

hackbench（连续 NR_CPUS rt-app 任务）：默认 slice 下 worst execution time 与 base 相差约 50%（process pipe g=1 f=160：0.172s→0.077s(+55.4%) 的个例外，多数回退，如 process pipe 160 14.105→21.404s(-51.7%)、threads pipe 160 14.412→22.659s(-57.2%)、process socket 10 0.055→0.176s(-221.8%)）；custom slice（hackbench 8ms / rt-app 16ms）差异小得多，部分改善（如 process pipe 10 0.053→0.040s，+25.6%）；g=[1,4,8,16]、f=20 时差异不大。

既有数据（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）：dragonboard rb5 上 4 个短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%，cyclictest 99.9 分位略回退（正 lag 衰减所致，作者已知）。

## 我可以参与的点

- **testing**：在其它平台（x86 异构/arm64 多核）复现 Elif 的 cyclictest + 连续 rt-app 场景，确认 `decay_entity_lag()` 导致 lag 归零的普遍性；并试不同衰减系数（1/3 vs 其他假设）的延迟/吞吐对照。
- **review**：评估是否应给 `decay_entity_lag()` 增加条件（如仅对短睡眠或特定 slice 任务衰减、或保留一部分正 lag），以及 08/20 push 机制复用 `rq->cfs_tasks` 的可行性。

## 参考链接

- patch 01/20 v3（被回复）: https://lore.kernel.org/all/20261106151947.3991524-2-vincent.guittot@linaro.org/
- v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- Elif Topuz 测试报告: https://lore.kernel.org/all/50f73e24-bf40-4fcf-a232-8747087ddbeb@arm.com/
