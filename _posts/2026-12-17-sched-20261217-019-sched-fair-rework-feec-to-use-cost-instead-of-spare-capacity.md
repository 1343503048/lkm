---
id: sched-20261217-019
date: '2026-12-17'
subject: 'sched/fair: Rework feec() to use cost instead of spare capacity'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/4bdb555e-6dd4-48e9-abc2-5cf7c226bae4@arm.com/
authors:
- Vincent Guittot
maintainers_involved:
- Lukasz Luba
current_version: v4
patch_series:
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁：正 lag 衰减、min_slice 选 CPU、fair push 回调、feec 按 cost+slice、修堆叠
  review_outcome: Peter/Kayra/Elif 持续评审，08/20 与 01/20 为焦点
- version: v4
  msgid: null
  date: '2026-12-11'
  summary: v4 20 补丁（基线 be663060d1）；今日 patch 18/20 线程澄清与 Lukasz urgent EAS feec() fix
    的先后关系及 v5 计划
  review_outcome: Lukasz 说明其 fix 带 Fixes 须先合入，Vincent 已 review 并将在 v5 rebase 使用新 helper、移除
    em_cpu_energy()
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Lukasz 的 urgent EAS feec() fix 需先合入
  - Vincent v5 需 rebase 并改用新 helper、删除 em_cpu_energy()
  - 08/20 push 机制与 01/20 衰减假设等历史问题
  - p99.9 异常回退与 hackbench 单独验证
  - EEVDF+EAS 多角度与功耗测试尚未完成（预计数周）
  next_action: 等 Lukasz fix 合入后 Vincent 发 v5；Lukasz 完成功耗/多角度压测并回帖
contribution_opportunities:
- kind: testing
  description: 在 arm64 EAS 平台组合验证 Vincent v4/v5 feec cost 改造与 Lukasz urgent fix 的能耗/性能/schedutil
    影响
- kind: review
  description: 审 patch 18/20 移除 em_cpu_energy()、cost 计算与注释迁移，及新 helper 单位一致性
- kind: discussion
  description: 协调 Lukasz urgent fix 与 Vincent v5 的合入顺序与依赖声明
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-002
- sched-20261109-002
- sched-20261118-005
- sched-20261125-016
tags:
- eevdf
- cfs
- cpufreq
title: 'sched/fair: Rework feec() to use cost instead of spare capacity'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修多任务同时醒来堆叠同一 idle CPU。dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%；cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：**Peter Zijlstra 亲自评审**——对 08/20（push task 机制）质疑「为何要新增列表与 plist，rq->cfs_tasks 本身就是 MRU 序」，建议用 `list_for_each_entry_reserve` 复用；对 02/20 判定「无 WRITE_ONCE 逻辑上可行但 KCSAN 会告警」；对 06/20 指出 `READ_ONCE` 应为 `rcu_dereference_all()` 且只选最早一个 slice_cpu 的语义问题。Vincent 逐条回应。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>：**Kayra 与 Vincent 就 01/20「正 lag 衰减」的 `decay_entity_lag()` 假设展开学术式辩论**——Kayra 质疑「睡眠任务按 sleep_time 的 1/3 计运行时间」这一假设，Vincent 用 place_entity 的平均 vruntime 数学推导辩护；Kayra 承认两假设差别不大，表示会实测两者差异。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>：Vincent 回应 Elif 对 01/20 及系列的实测结果：一项 p99.9 上升在预期内（patch 1-4 让同 slice 的短任务不再轻易抢占当前任务，换来短睡眠任务调度延迟的代价）；另一 p99.9 数值「不符合预期」，询问可复现性与其它任务 slice，表示下一版修复；hackbench 单独测试尚未跑。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-019-sched-fair-rework-feec-to-use-cost-instead-of-spare-capacity.html">sched-20261217-019</a>（今天）：**patch 18/20 线程收到 Lukasz Luba 的澄清**——他此前发的 feec() 改动（用 cost 替代 spare capacity 的 urgent fix）是**针对现有 EAS feec() 的带 `Fixes` 紧急修复**，目的是便于 stable 回合，必须排在 Vincent 的 EEVDF 工作之前；Vincent 已 review 并会在 v5 中 rebase 使用其新 helper，同时会移除旧的 `em_cpu_energy()`（这也解释了部分注释被移到 Documentation 目录）；Lukasz 认为大型 EEVDF 工作可能还需数周，将从不同角度测试并正在搭建功耗测量设备以压测 Vincent 的 EEVDF+EAS。今日缓存无 Vincent 对该澄清的回复。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a> 与 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）EEVDF 落地后的一类延迟问题：多个短 slice 任务同时运行时容易堆叠在同一颗 CPU，即使系统有 idle CPU 也只有第一个任务立即运行；同时「永恒正 lag」会让长时间睡眠、攒了大量正 lag 的任务醒来时抢占/挤占短任务。系列 20 补丁分五部分收敛，其中 patch 16–19 是 **EAS/feec() 改造**：energy model 增加「取前一状态」函数、移除未用的 `em_cpu_energy()`、feec() 改用 cost 并在 cost 相同时按 slice 选 CPU。

今天讨论澄清了 **patch 18/20 与 Lukasz Luba 独立紧急修复的先后与关系**：Lukasz 的补丁是对现有 EAS feec() 代码的 urgent fix（带 `Fixes`），要先合入才能方便回合；Vincent 的 v5 会把该修复的 helper 纳入并基于它 rebase，进而删除旧的 `em_cpu_energy()`，同时把部分 in-code 注释迁移到 Documentation 以配合后续代码重构。因此两个系列的评审/测试需要排序，大型 EEVDF+EAS 工作预计还要数周。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）系列 20 补丁分组：

- **Patch 1-4（正 lag 衰减）**：`decay_entity_lag()` 在 wakeup 入队时按睡眠时长、cfs 负载与任务权重衰减正 lag；在「prev CPU 进入过 idle」「迁移且 prev 已 idle」「在 idle CPU 醒来」三种情形重置 lag。
- **Patch 5-6（slice 参与选 CPU）**：每个 CPU 缓存 lockless `min_slice`（`struct rq` 内 [100us:100ms]），选 CPU 新增 min slice 检查层级。
- **Patch 7-12（fair 的 push 回调）**：fair 类新增 push 任务机制（8）、优化（9）、rq flag 传 tick 参数在 tick 强制迁移（10）、force push（11）、`select_idle_sibling` 支持非 wakeup 场景（12）。
- **Patch 13-15（push 迁移短任务）**：把「设为 next buddy 但仍未被 pick」的短 slice 任务加入 pushable 列表（14），启用 preempt short 的 push（15）。
- **Patch 16-19（feec 用 cost 而非 spare capacity）**：energy model 增加「取前一状态」函数（16）、移除未用的 `em_cpu_energy()`（18），feec() 改用 cost 并在 cost 相同时按 slice 选 CPU（17/19）。
- **Patch 20（修堆叠）**：多任务同时醒来选中同一 idle CPU 时，用 push 回调为输掉竞争的任务找别的 CPU，并让更高调度类也走 `wakeup_preempt`。

**今天澄清的技术关系（patch 18/20 线程）**：

- Lukasz Luba 的独立补丁（urgent fix，带 `Fixes`）针对现有 EAS feec() 代码，先于 Vincent 的 EEVDF 工作合入，便于回 stable；
- Vincent 已知并 review 该 fix，将在 v5 中 rebase 并使用该 fix 引入的新 helper；
- 旧的 `em_cpu_energy()` 将被移除；部分 in-code 注释迁移到 Documentation/scheduler 文档目录；
- 大型 EEVDF+EAS 改造测试周期预计数周（功耗测量设备与多角度压测正在准备）。

## 版本演进与当前进展
*current_version: v4（2026-12-11 发出，20 补丁，基线 `be663060d1`；v4 cover msgid 未在今日缓存中获取到）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`，20 补丁）：此后 11-07/09/18/25 持续评审（push 实现争议、KCSAN/rcu_dereference_all、01/20 衰减假设、Elif 测试与 p99.9 回退）。
- v4（2026-12-11）：20 补丁；今日缓存含 patch 03/20、07/20、18/20 三个线程的回复（另文分析）。
- 2026-12-17（今天）：Lukasz Luba 在 patch 18/20 线程澄清其 urgent EAS feec() fix 与本系列的先后关系及后续计划；无新版本发出。

## Maintainer 意见与讨论焦点
- **Lukasz Luba（ARM/Energy Model 侧维护者/作者）**：明确他的 feec() 修复是「urgent fix for existing EAS feec() code with 'Fixes' tag so it can be backported easier. It have to be applied earlier that this EEVDF work」；Vincent 已知并 review，将在 v5 rebase 使用新 helper；`em_cpu_energy()` 将移除、部分注释移入文档；预计测试还需数周。
- **Vincent Guittot（作者，sched/fair 维护者）**：今日缓存未见对 Lukasz 的回复；此前对 Elif 数据逐项回应并承诺下一版修 p99.9 异常。
- **Peter Zijlstra / Kayra Cizmeci / Tim Chen / Chen Yu**：此前系列评审意见仍在（08/20 push 复用 `rq->cfs_tasks`、02/20 KCSAN、06/20 `rcu_dereference_all()`、recent_used_cpu hint 污染等）；今日无新发言。
- 无 NAK；当前焦点是排程：Lukasz urgent fix 先行 → Vincent v5（含 feec cost 改造与删除 `em_cpu_energy()`），以及测试/功耗验证周期。

## 合入评估
*likelihood=medium*。系列有维护者作者与持续评审，但 20 补丁规模大、历史阻塞未清（08/20 push 机制、01/20 假设、p99.9 回退），且本补丁（feec() 重构）需依赖 Lukasz 的紧急修复先行并在 Vincent v5 中 rebase；维护者预计测试还要数周。*blocking_issues*：① Lukasz 的 urgent EAS feec() fix 需先合入；② Vincent v5 需 rebase 并改用新 helper、删除 `em_cpu_energy()`；③ 08/20 push 机制与 01/20 衰减假设等历史问题；④ p99.9 异常回退与 hackbench 单独验证；⑤ EEVDF+EAS 功耗/多角度测试尚未完成。*next_action*：等待 Lukasz fix 进入主线，Vincent 发 v5 并回应其余评审；Lukasz 完成 EEVDF+EAS 功耗压测后回帖数据。

## 效果评估
- 历史数据（v3，dragonboard rb5，每个 130s）：4 个短 slice 任务（1ms/7777ms，uclamp min 512）+16 普通任务同时醒来，4 短任务平均延迟从 tip 约 1051/52/1051/1093us 降到约 61/61/60/61us；99.9 分位 2400/120/2518/2408us 降到 1839/2012/63/2175us；cyclictest 99 分位 91→92us、99.9 分位 128→161us（−26%）、max 273→223us；hackbench pipe process G4/G8/G16 +18%/15%/15%、thread +17%/25%/13%。
- 今日无新数字；Lukasz 表示正在搭建功耗测量设备、将从不同角度压测 Vincent 的 EEVDF+EAS，预计数周内给出测试（具体数值尚未给出）。

## 我可以参与的点
- **testing**：在支持 EAS 的 arm64 平台（多性能域/大小核）上对 Vincent v4/v5 的 feec cost 改造与 Lukasz urgent fix 做组合验证，记录能耗/性能与频率选择（schedutil）影响。
- **review**：审阅 patch 18/20（移除 `em_cpu_energy()`、cost 计算及注释迁移到 Documentation）与 Lukasz 新 helper 的接口/单位（cost 与 spare capacity 的换算）一致性。
- **discussion**：帮助协调 Lukasz urgent fix 与 Vincent v5 的合入顺序/依赖声明，避免两个系列互为前置造成合并阻塞。

## 参考链接
- Lukasz Luba 今日澄清: https://lore.kernel.org/all/4bdb555e-6dd4-48e9-abc2-5cf7c226bae4@arm.com/
- 被回复的消息: https://lore.kernel.org/all/179739783883.2580771.8066019999814166677@mi-HP-ProDesk-680-G6-PCI-Microtower-PC/
- 系列 v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- v4 patch 18/20（msgid 来自 in_reply_to 引用）: 未获取到直接 patch msgid
- tip-bot commit: 未获取到
- stable backport: 未获取到
