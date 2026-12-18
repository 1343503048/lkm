---
id: sched-20261126-022
date: '2026-11-26'
subject: 'sched/eevdf: Decay positive lag of sleeping entities'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/17853c0e-9981-47f2-a62e-8ac4b2a192a6@arm.com/
authors:
- Vincent Guittot
maintainers_involved:
- Vincent Guittot
current_version: v3
patch_series:
- version: v3
  msgid: <20261106151947.3991524-2-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁系列 patch 01/20：wakeup 入队时用 decay_entity_lag() 衰减睡眠任务的正 lag
  review_outcome: Peter/Kayra 评审；Elif 复测确认 cyclictest 延迟严重回退可重复、排除其它任务 slice 混淆；Vincent
    表示将修正
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 01/20 在 cyclictest + 连续 rt-app 下严重延迟回退（已复现可重复）
  - 作者承诺的下一版修复未发出
  - 08/20 push 机制实现方式未定
  next_action: 作者发出修正 01/20 影响的下一版；Elif 验证；维护者评审
contribution_opportunities:
- kind: testing
  description: 在其它平台复跑 cyclictest+rt-app 与 hackbench 矩阵，拆分 01/20 独立贡献
- kind: testing
  description: 验证下一版在 periodic 与连续 rt-app 之间的折中效果
- kind: review
  description: 审阅 decay_entity_lag() 的衰减比例/适用边界条件
- kind: discussion
  description: 给出是否用 sched_feat 开关或窄化适用面的实测支持意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-002
- sched-20261109-002
- sched-20261118-005
- sched-20261124-020
- sched-20261125-016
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
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：Peter Zijlstra 评审 02/06/08——质疑 08/20（fair push task 机制）为何新增列表与 plist、建议复用 `rq->cfs_tasks`；要求 02/20 补 `WRITE_ONCE`/文档消 KCSAN；指出 06/20 应用 `rcu_dereference_all()` 且只选最早一个 slice_cpu。Vincent 逐条回应。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>：Kayra Cizmeci 与 Vincent 就 01/20「正 lag 衰减」的 `decay_entity_lag()` 假设展开辩论——Kayra 质疑「睡眠任务按 sleep_time 的 1/3 计运行时间」，Vincent 用 place_entity 的平均 vruntime 推导辩护；Kayra 承认两假设差别不大，会实测两者差异。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-020-sched-eevdf-decay-positive-lag-of-sleeping-entities.html">sched-20261124-020</a>：**Elif Topuz（Arm）在 Ampere Altra（160 CPU）上给出对 01/20 不利的实测**——cyclictest（3777us period）叠加 2×NR_CPUS rt-app 任务：连续 rt-app + 默认 slice 时 cyclictest 延迟全面恶化（P50 53→1979us、P90 54→5637us、P99 56→7119us、P99.9 287→9264us、Max 3996→10895us）；8/16ms slice 时 P99.9 269→9126us、Max 11880→15429us；periodic rt-app 默认 slice P90 901→2734us，8/16ms slice 则改善（P99 86→77、P99.9 291→161）。作者定位差异来自 `decay_entity_lag()`：多数时候 cyclictest 的 lag 被衰减到 0 无法抢占 rt-app；hackbench 连续 rt-app 默认 slice 最坏执行时间差约 50%（如 process pipe f=160 14.105→21.404s，-51.7%）。
- sched-20261126（今天）：**Elif Topuz 复跑实验确认结果可重复**——同一实验多跑几次得到相似结果；确认其它任务保持默认 2.8ms slice；单独运行（不与其它任务并发）结果也相似；并列出默认 slice 下的完整 hackbench 对比表（process/threads × pipe/socket × 并发 10/20/40/80/160）：4 组场景多数并发度上 Patch 相比 Base 变慢（如 threads pipe 80: -31.6%、threads pipe 20: -26.5%、process pipe 10: -22.9%），少数改善（process pipe 160: +25.4%、process pipe 20: +13.0%、threads socket 10: +10.2%）。Vincent 当日未回复；系列与 01/20 仍未更新。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> / 20261109-002 / 20261118-005）EEVDF 落地后仍有一类延迟问题：多个短 slice 任务同时运行时任务容易堆叠在同一颗 CPU 上——即使有 idle CPU，也只有第一个任务能立即运行；同时「永恒的正 lag」会让长时间睡眠、攒了大量正 lag 的任务在醒来时抢占/挤占短任务。系列据此分块收敛：正 lag 记账、slice 参与 CPU 选择、短任务 wakeup 落选后的补救迁移，以及 EAS（feec）对 slice 的考虑。

其中 patch 01/20 `sched/eevdf: Decay positive lag of sleeping entities` 在 wakeup 入队时用 `decay_entity_lag()` 按睡眠时长、cfs 负载与任务权重衰减正 lag（负 lag 已由 delayed dequeue 处理）。11-18 的辩论聚焦其「睡眠任务本应运行 sleep_time 的 1/3」假设；11-24 Elif 的测试显示该衰减在「cyclictest + 连续 rt-app」场景会把 cyclictest 赖以抢占的大正 lag 衰减掉，导致严重延迟恶化。今日她进一步验证该结果的可重复性并补出默认 slice 下的完整 hackbench 表。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）系列把 20 个补丁分成 5 个部分：

- **Patch 1-4（正 lag 衰减）**：`decay_entity_lag()` 在 wakeup 入队时用睡眠时长与 cfs 负载、任务权重衰减正 lag；并在「prev CPU 进入过 idle」「迁移且 prev 已 idle」「在 idle CPU 醒来」三种情形重置 lag，杜绝长时间睡眠任务凭陈旧正 lag 抢占短任务。
- **Patch 5-6（slice 参与选 CPU）**：为每个 CPU 缓存 lockless 的 `min_slice`（`struct rq` 内，范围 [100us:100ms]），并在选 CPU 时新增「min slice 检查」层级，帮醒来的任务选到能最快运行的那颗 CPU。
- **Patch 7-12（fair 的 push 回调）**：为 fair 类新增 push 任务机制（patch 8）、优化（9）、rq flag 传给 tick 参数以在 tick 中强制迁移（10）、force push（11）、让 `select_idle_sibling` 支持「非 wakeup」场景（12），使 `select_task_rq_fair()` 能对已入队的任务重新选 CPU。
- **Patch 13-15（push 迁移没跑上的短任务）**：把「设为 next buddy 但仍未被 pick」的短 slice 任务加进 pushable 列表（14），并启用 preempt short 的 push（15）。
- **Patch 16-19（feec 用 cost 而非 spare capacity）**：energy model 增加「取前一状态」函数（16）、移除未用的 `em_cpu_energy()`（18）、feec() 改用 cost 并在 cost 相同时按 slice 选 CPU（17/19）。
- **Patch 20（修堆叠）**：多个任务同时醒来选中同一 idle CPU 时，只有第一个立即运行；补丁利用 push 回调为「输掉竞争、没被 pick」的任务找别的 CPU，并让更高调度类也走 `wakeup_preempt`。

今日无新代码；Elif 的复测针对上述 patch 01/20（v3），并排除「其它任务 slice 非默认」这一混淆因素（确认其它任务保持默认 2.8ms）。

## 版本演进与当前进展

*current_version: v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`，20 补丁）*。

- 11-18：Kayra 与 Vincent 就 01/20 的衰减假设辩论；Kayra 会实测两假设差异。
- 11-24：Elif 给出 cyclictest/rt-app 与 hackbench 的负面实测。
- 11-25：Vincent 回应 Elif（对应 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）：一项 p99.9 上升在预期内（patch 1-4 让同 slice 的短任务不再轻易抢占当前任务，代价是短睡眠任务调度延迟），但另一 p99.9 数值不符合预期，询问是否可重复复现、其它任务 slice 是否保持默认 2.8ms（会干扰 cyclictest 抢占 rt-app，尤其 RT/DL 线程如 sugov 同时唤醒时），表示正在为下一版修复该问题；hackbench 单独测试尚未跑。
- 11-26（今天）：Elif 复跑确认可重复（同实验多次、单独运行也相似）、确认其它任务默认 slice 2.8ms，并给出默认 slice 下的 hackbench 对照表；Vincent 未回复，下一版未发出。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（作者，sched/fair 维护者）**：11-25 承认 01/20 的衰减假设在「同 slice 的短任务不轻易抢占当前任务」与「短睡眠任务调度延迟」之间存在取舍，认为其中一项 p99.9 上升符合预期、另一项「不符合预期」正在分析，表示会准备下一版修复并请 Elif 确认复现条件；今日无新表态。
- **Elif Topuz（Arm，测试者）**：确认问题可重复、排除「其它任务 slice」混淆、补充默认 slice 下的 hackbench 数据；其数据与 11-24 一致地指向 01/20 对「高优先级/短睡眠抢占 rt-app」场景的负面影响。
- **Peter Zijlstra / Kayra Cizmeci**：更早轮次对 08/20 实现方式、01/20 假设提出过质疑；今日无新发言。
- 未闭环焦点：01/20 的衰减是否需限定场景/重调参数；08/20 push 机制实现方式未定；cyclictest p99.9 异常是否已定位。

## 合入评估

*likelihood=medium*。系列方向受维护者推动（作者即 sched/fair 维护者），但 01/20 的实测负面结果已被复现并排除混淆因素，作者自己承认需修复；下一版未发出，08/20 实现方式也未定。

*blocking_issues*：① 01/20 在 cyclictest + 连续 rt-app 下的严重延迟回退（已可重复）；② 作者承诺的下一版修复尚未发出；③ 08/20 的 push 机制实现方式（复用 `rq->cfs_tasks` 与否）未定。

*next_action*：作者分析并发出下一版（修复 01/20 的影响）；Elif 继续验证新一轮结果；维护者评审。

## 效果评估

Elif Topuz 今日给出默认 slice 下 hackbench（Base vs Patch，diff% 为 Patch 相对 Base）：

| 场景 | 并发 10 | 20 | 40 | 80 | 160 |
|---|---|---|---|---|---|
| process pipe | -22.9% | +13.0% | -1.9% | -2.5% | +25.4% |
| process socket | -5.3% | +8.4% | +0.2% | -0.5% | +2.9% |
| threads pipe | -15.3% | -26.5% | +3.5% | -31.6% | -7.2% |
| threads socket | +10.2% | -6.9% | +0.7% | +8.1% | +2.4% |

（完整表格在原邮件，含 Base(s)/CV 与 Patch(s)/CV 两列；邮件中的表覆盖至 threads socket 160，其余部分以 [...] 省略。）结论：低并发区间多处显著变慢（如 threads pipe 80 -31.6%、threads pipe 20 -26.5%、process pipe 10 -22.9%），高并发个别改善（process pipe 160 +25.4%）；与 11-24 的 cyclictest 结果一致地指向 01/20 的负面副作用。复测可重复性：同一实验多跑几次结果相似，单独运行结果也相似。

## 我可以参与的点

- **testing**：在其它 big.LITTLE / 多核平台复跑 Elif 的 cyclictest + rt-app 与 hackbench 矩阵，并对照「只应用 01/20」与「20 补丁全系列」，拆分 01/20 的独立贡献。
- **testing**：验证 Vincent 下一版对「同 slice 短任务不抢占」与「短睡眠高优先级任务抢占」的折中，特别是 periodic vs 连续 rt-app 的差异。
- **review**：审阅 01/20 `decay_entity_lag()` 的衰减比例/边界条件，看是否可能限定为「目标 CPU 有其它短任务运行时才衰减」等更窄的适用面。
- **discussion**：在「衰减多少/是否由 schedule feature 开关控制」上给出实测支持的意见。

## 参考链接

- Elif 今日复测: https://lore.kernel.org/all/17853c0e-9981-47f2-a62e-8ac4b2a192a6@arm.com/
- Vincent 11-25 回应: https://lore.kernel.org/all/CAKfTPtDJFkSJm67CzoB=p5PCc60eVToEcy-=bxaThLXr5KGd7A@mail.gmail.com/
- 前几日文章: <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>、<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-020-sched-eevdf-decay-positive-lag-of-sleeping-entities.html">sched-20261124-020</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>
