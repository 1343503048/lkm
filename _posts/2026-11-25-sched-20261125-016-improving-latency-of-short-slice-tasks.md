---
id: sched-20261125-016
date: '2026-11-25'
subject: Improving latency of short slice tasks
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/CAKfTPtDJFkSJm67CzoB=p5PCc60eVToEcy-=bxaThLXr5KGd7A@mail.gmail.com/
authors:
- Vincent Guittot
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v1
  msgid: null
  date: null
  summary: 正 lag 衰减 + min_slice 选 CPU 的早期版本
  review_outcome: 未获取到 v1 具体日期与评审记录
- version: v2
  msgid: null
  date: null
  summary: 吸收 v1 评审，新增 push 回调机制与 feec slice 改造
  review_outcome: 未获取到 v2 具体日期与评审记录
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁：正 lag 衰减、slice 选 CPU、fair push 回调、push 短任务、feec 用 cost、修 idle CPU
    堆叠
  review_outcome: Peter/Kayra/Elif 持续评审；11-25 Vincent 回应测试结果并预告下一版修复 p99.9 干扰
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 08/20 push 机制实现方式（复用 rq->cfs_tasks vs 新列表）未定
  - 01/20 衰减假设待实测佐证
  - cyclictest p99.9 异常回退需复现/定位并在下一版修复
  next_action: 作者准备 v4 并修复干扰；Elif 确认 p99.9 可复现性
contribution_opportunities:
- kind: testing
  description: 复跑 Elif 的 cyclictest/rt-app 用例并固定其它任务 slice、排除 RT/DL 干扰
- kind: testing
  description: 补跑 hackbench 单独对比验证 01/20 独立贡献
- kind: review
  description: 审阅 08/20 是否复用 rq->cfs_tasks 与 01/20 衰减方案
generated_at: '2026-11-26T00:27:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-002
- sched-20261109-002
- sched-20261118-005
tags:
- eevdf
- cfs
- load_balance
title: Improving latency of short slice tasks
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修多任务同时醒来堆叠同一 idle CPU。dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%；cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：**Peter Zijlstra 亲自评审**——对 08/20（push task 机制）质疑「为何要新增列表与 plist，rq->cfs_tasks 本身就是 MRU 序」，建议用 `list_for_each_entry_reserve` 复用；对 02/20 判定「无 WRITE_ONCE 逻辑上可行但 KCSAN 会告警」；对 06/20 指出 `READ_ONCE` 应为 `rcu_dereference_all()` 且只选最早一个 slice_cpu 的语义问题。Vincent 逐条回应。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>：**Kayra 与 Vincent 就 01/20「正 lag 衰减」的 `decay_entity_lag()` 假设展开学术式辩论**——Kayra 质疑「睡眠任务按 sleep_time 的 1/3 计运行时间」这一假设，Vincent 用 place_entity 的平均 vruntime 数学推导辩护；Kayra 承认两假设差别不大，表示会实测两者差异。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>（今天）：Vincent 回应 Elif 对 01/20 及系列的实测结果：p99.9 的一项上升在预期内（patch 1-4 让同 slice 的短任务不再轻易抢占当前任务，换来了短睡眠任务调度延迟的代价）；但另一 p99.9 数值「不符合预期」，询问是否可重复复现、其它任务 slice 是否保持默认 2.8ms（会干扰 cyclictest 抢占 rt-app，尤其 RT/DL 线程如 sugov 同时唤醒时），表示正在为下一版修复该问题并在准备下一版时深入分析；另一些结果符合预期。hackbench 单独测试尚未跑，会跟进。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> / 20261109-002 / 20261118-005）EEVDF 落地后仍有一类延迟问题：多个短 slice（short slice）任务同时运行时，任务容易堆叠在同一颗 CPU 上——即使系统里有 idle CPU，也只有第一个任务能立即运行，其余要等。同时「永恒的正 lag」会让长时间睡眠、攒了大量正 lag 的任务在醒来时抢占/挤占短任务，让短任务无法先跑。系列目标是分块收敛这些角例：正 lag 的记账、slice 参与 CPU 选择、短任务在 wakeup 时「没被选中」后的补救迁移，以及 EAS（feec）对 slice 的考虑。

## 技术方案

（承接）系列把 20 个补丁分成 5 个部分：

- **Patch 1-4（正 lag 衰减）**：`decay_entity_lag()` 在 wakeup 入队时用睡眠时长与 cfs 负载、任务权重衰减正 lag（负 lag 已由 delayed dequeue 处理）；并在「prev CPU 进入过 idle」「迁移且 prev 已 idle」「在 idle CPU 醒来」三种情形重置 lag，杜绝长时间睡眠任务凭陈旧正 lag 抢占短任务。
- **Patch 5-6（slice 参与选 CPU）**：为每个 CPU 缓存 lockless 的 `min_slice`（`struct rq` 内，范围 [100us:100ms]），并在选 CPU 时新增「min slice 检查」这一层级，帮醒来的任务选到能最快运行的那颗 CPU。
- **Patch 7-12（fair 的 push 回调）**：为 fair 类新增 push 任务机制（patch 8）、优化（patch 9）、rq flag 传给 tick 参数以在 tick 中强制迁移（patch 10）、force push（patch 11）、并让 `select_idle_sibling` 支持「非 wakeup」场景（patch 12），使 `select_task_rq_fair()` 能对已入队的任务重新选 CPU。
- **Patch 13-15（push 迁移没跑上的短任务）**：把「设为 next buddy 但仍未被 pick」的短 slice 任务加进 pushable 列表（patch 14），并启用 preempt short 的 push（patch 15），让它们有机会被 push 到更合适的 CPU。
- **Patch 16-19（feec 用 cost 而非 spare capacity）**：energy model 增加「取前一状态」函数（16）、移除未用的 `em_cpu_energy()`（18），feec() 改用 cost 并在 cost 相同时按 slice 选 CPU（17/19）。
- **Patch 20（修堆叠）**：当多个任务同时醒来选中同一 idle CPU 时，只有第一个立即运行；补丁利用 push 回调为「输掉竞争、没被 pick」的任务找别的 CPU，并让更高调度类也走 `wakeup_preempt`，使 fair 能准备好处理堆叠。

今日无新代码，讨论围绕 patch 1-4 对短任务抢占与调度延迟的取舍以及测试结果解读。

## 版本演进与当前进展

*current_version: v3（2026-11-06 发出，20 补丁，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`）*。

- v1/v2：正 lag 衰减 + min_slice 选 CPU 早期版本；v2 吸收评审，新增 push 回调与 feec slice 改造（具体日期与评审记录未获取到）。
- v3（2026-11-06）：20 补丁；此后 11-07/09/18 持续评审（08/20 push 实现争议、02/20 KCSAN/06/20 rcu_dereference_all、01/20 衰减假设辩论）。
- 今天（2026-11-25）：Elif 给出测试结果，Vincent 逐项回应，无新版本；Vincent 预告下一版会修复干扰 cyclictest 抢占的情形。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（作者，sched/fair 维护者）**：对测试数据的解读——p99.9 上升部分与 patch 1-4「弱化同 slice 短任务抢占当前任务的能力」直接相关，是换取短睡眠任务调度延迟改善的代价；但某 p99.9 值不在预期内，要求确认可复现性与其它任务 slice（默认 2.8ms 的任务会阻止 cyclictest 抢占 rt-app；RT/DL 线程如 sugov 同时唤醒也会干扰 cyclictest 抢占），并承诺下一版修复、更深入分析。对其它结果认为「更符合预期」。hackbench 单独测试未跑，会跟进；作者此前（20261118-005）已与 Kayra 就 01/20 衰减假设有数学辩论并认可需要实测。
- **Elif**（今日被回复者，具体全名与身份从邮件正文仅见名，其他测试报告正文未在今日缓存）：提交多组测试数据供作者评估。
- **Peter Zijlstra / Kayra Cizmeci**（前情）：Peter 对 08/20 push 机制主张复用 `rq->cfs_tasks`，对 02/20 提醒 KCSAN、06/20 要求 `rcu_dereference_all()` 与最新 slice_cpu 语义；Kayra 对 01/20 假设提出质疑并承诺实测。
- 无 NAK；当前争议是性能取舍（短任务延迟改善 vs cyclictest p99.9 回退）与 08/20 push 机制设计。

## 合入评估

*likelihood=medium*。系列仍被维护者与资深 reviewer 持续评审，作者本身是 sched/fair 维护者，测试数据丰富；但 20 补丁规模大、触及热路径，08/20 push 实现方式未定，且 p99.9 回退（尤其是作者也认为异常的那项）尚未解决。*blocking_issues*：① 08/20 push 机制实现方式未定；② 01/20 衰减假设待实测；③ p99.9 异常回退需要复现/定位并在下一版修复；④ hackbench 单独验证未跑。*next_action*：作者准备 v4，修复 cyclictest/rt-app 干扰并回应 Peter 的 08/20 意见；Elif 确认 p99.9 可复现性。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）作者在 dragonboard rb5 上的调度延迟测试（每个 130s）：

- 4 个短 slice 任务（各 1ms/7777ms，uclamp min 512）+ 16 个普通任务同时醒来：4 个短任务平均延迟从 tip/sched/core 的约 1051/52/1051/1093us 降到约 61/61/60/61us，99.9 分位 2400/120/2518/2408us 降到 1839/2012/63/2175us——tip 上 4 任务倾向堆同一 CPU，本系列会把没被 pick 的任务 push 走。
- cyclictest 单独跑：99 分位 91→92us（-1%）、99.9 分位 128→161us（-26%）、最大值 273→223us（+18%）——99.9 分位回退主因是正 lag 衰减（cyclictest 运行时什么都不做、靠缓慢下降的大正 lag 获益，现在正 lag 在睡眠中消逝、多数时候以 0 lag 入队）。
- hackbench pipe（默认 2.8ms slice）：4/8/16 组 process 提升约 18%/15%/15%，thread 提升约 17%/25%/13%；作者指出「Decay positive lag」这一补丁贡献了大部分提升，且提升在预期之外。

今天 Elif 给出的测试结果数值未在今日缓存邮件正文中（仅在 Vincent 的回复中被逐项评论：一项 p99.9 上升符合预期、另一项不符合预期且需复现，更多结果「更符合预期」）；作者确认 patch 1-4 在减少同 slice 任务间抢占的同时会增加短睡眠任务的调度延迟。

## 我可以参与的点

- **testing**：在 x86（尤其大小核/多 NUMA）与其它平台复跑 Elif 的 cyclictest/rt-app/hackbench 用例，确认 p99.9 异常项是否可复现，并分别固定其它任务 slice（2.8ms vs 更短）与隔离 sugov 等 RT/DL 线程排除干扰。
- **testing**：补跑作者尚未跑的 hackbench 单独对比，验证 01/20 对 hackbench 的独立贡献。
- **review**：审阅 08/20 push 机制是否可复用 `rq->cfs_tasks` 配合 `list_for_each_entry_reserve`，以及 01/20 衰减系数的实际测试方案。

## 参考链接

- v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- Vincent 今日回复: https://lore.kernel.org/all/CAKfTPtDJFkSJm67CzoB=p5PCc60eVToEcy-=bxaThLXr5KGd7A@mail.gmail.com/
- Elif 被回复的测试邮件: https://lore.kernel.org/all/50f73e24-bf40-4fcf-a232-8747087ddbeb@arm.com/
- Peter 对 08/20 的评审: https://lore.kernel.org/all/20261109155418.GL1779021@noisy.programming.kicks-ass.net/
- Kayra 对 01/20 的质疑: https://lore.kernel.org/all/av2KuYNx1A-rCz0R@scheduler.schedules/
