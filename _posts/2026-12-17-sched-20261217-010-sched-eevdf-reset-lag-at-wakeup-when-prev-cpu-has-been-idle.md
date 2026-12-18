---
id: sched-20261217-010
date: '2026-12-17'
subject: 'sched/eevdf: Reset lag at wakeup when prev CPU has been idle'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/ayKdfqM1CY_RKCeT@scheduler.schedules/
authors:
- Vincent Guittot
maintainers_involved: []
current_version: v4
patch_series:
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁：正 lag 衰减、min_slice 选 CPU、fair push 回调、feec 按 cost+slice、修多任务堆叠
  review_outcome: Peter/Kayra/Elif 持续评审，08/20 push 与 01/20 假设为焦点
- version: v4
  msgid: null
  date: '2026-12-11'
  summary: v4 20 补丁（基线 be663060d1）；今日 patch 03/20 线程讨论 throttle/unthrottle 下 lag 保存与
    idle shortcut
  review_outcome: zhidao su 实测认为跳过 idle shortcut 对本系列必要；Kayra 坚持设计意图
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 08/20 push 机制实现方式未定
  - p99.9 异常回退需复现与定位
  - throttle/unthrottle 下 lag 保存与 V 的语义及 clear_entity_local_lag() idle shortcut 需作者确认
  next_action: Vincent 回应 patch 03 讨论与 v4 其他评审意见，收敛系列
contribution_opportunities:
- kind: testing
  description: 在多任务数/权重/多 CPU 场景测量 throttle→unthrottle lag 集合与顺序，验证非等权重空树情形
- kind: review
  description: 审 patch 03/20 与 clear_entity_local_lag() 在 unthrottle 路径的交互
- kind: discussion
  description: 整理 throttle task_work 延迟的时间点一致性问题及 08/20 push/p99.9 回退进展
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261106-002
- sched-20261109-002
- sched-20261118-005
- sched-20261125-016
tags:
- eevdf
- cfs
- cgroup
title: 'sched/eevdf: Reset lag at wakeup when prev CPU has been idle'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修多任务同时醒来堆叠同一 idle CPU。dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%；cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：**Peter Zijlstra 亲自评审**——对 08/20（push task 机制）质疑「为何要新增列表与 plist，rq->cfs_tasks 本身就是 MRU 序」，建议用 `list_for_each_entry_reserve` 复用；对 02/20 判定「无 WRITE_ONCE 逻辑上可行但 KCSAN 会告警」；对 06/20 指出 `READ_ONCE` 应为 `rcu_dereference_all()` 且只选最早一个 slice_cpu 的语义问题。Vincent 逐条回应。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>：**Kayra 与 Vincent 就 01/20「正 lag 衰减」的 `decay_entity_lag()` 假设展开学术式辩论**——Kayra 质疑「睡眠任务按 sleep_time 的 1/3 计运行时间」这一假设，Vincent 用 place_entity 的平均 vruntime 数学推导辩护；Kayra 承认两假设差别不大，表示会实测两者差异。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>：Vincent 回应 Elif 对 01/20 及系列的实测结果：p99.9 的一项上升在预期内（patch 1-4 让同 slice 的短任务不再轻易抢占当前任务，换来了短睡眠任务调度延迟的代价）；但另一 p99.9 数值「不符合预期」，询问是否可重复复现、其它任务 slice 是否保持默认 2.8ms，表示正在为下一版修复该问题；hackbench 单独测试尚未跑。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-010-sched-eevdf-reset-lag-at-wakeup-when-prev-cpu-has-been-idle.html">sched-20261217-010</a>（今天）：**v4 的 patch 03/20 线程讨论集中在 throttling/unthrottle 时的 lag 保存与恢复**。zhidao su 在单 vCPU QEMU（`cpu.max=1ms/100ms`，3 任务）实测：保存的 lag 取自每个任务各自的 dequeue 时刻（saved=[-86285,0,-3451] 对比 all-queued=[-86285,-136183,-205603]），unthrottle 时 place_entity 的通胀会改变 V 与已放置任务 lag，约 40% 周期顺序翻转（saved=[-9434,0,553706]→final=[-123046,-123046,553705]）；且 throttle task_work 延迟使 task 可在 throttle 与 dequeue 间运行。结论是 Kayra 所说「回到原始集合」在等权重空树情形成立、一般情形不成立；就本系列而言 unthrottle 路径任务带 saved vlag 回来、`clear_entity_local_lag()` 的 idle shortcut 会在 idle CPU 上清掉它，跳过它是需要的。Kayra Cizmeci 回复：他原本就是在解释 saved 与 final 不同「本来就不是问题」，目标是让被 throttle 的任务带着相对全体的 V 的真实 lag 回来；感谢测试，并称若保持原始集合则没问题。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-005-improving-latency-of-short-slice-tasks.html">sched-20261118-005</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）EEVDF 落地后仍有一类延迟问题：多个短 slice（short slice）任务同时运行时，任务容易堆叠在同一颗 CPU 上——即使系统里有 idle CPU，也只有第一个任务能立即运行，其余要等。同时「永恒的正 lag」会让长时间睡眠、攒了大量正 lag 的任务在醒来时抢占/挤占短任务，让短任务无法先跑。系列目标是分块收敛这些角例：正 lag 的记账、slice 参与 CPU 选择、短任务在 wakeup 时「没被选中」后的补救迁移，以及 EAS（feec）对 slice 的考虑。

今天讨论的专注点是 patch 03/20（"Reset lag at wakeup when prev CPU has been idle"）在 **cgroup CPU bandwidth throttling / unthrottle** 情形下的 lag 语义：当一个任务组被 throttle 又 unthrottle 时，被 throttle 任务的「saved lag」应该以整体 V 的基准保留，还是可以接受每个任务在各自 dequeue 时刻保存的 lag？这决定 `clear_entity_local_lag()` 的 idle shortcut 是否会在任务解 throttled 后错误清掉其应得的 lag。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 与 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）系列把 20 个补丁分成 5 个部分：

- **Patch 1-4（正 lag 衰减）**：`decay_entity_lag()` 在 wakeup 入队时用睡眠时长与 cfs 负载、任务权重衰减正 lag（负 lag 已由 delayed dequeue 处理）；并在「prev CPU 进入过 idle」「迁移且 prev 已 idle」「在 idle CPU 醒来」三种情形重置 lag，杜绝长时间睡眠任务凭陈旧正 lag 抢占短任务。**patch 03/20 属于本组**，负责「prev CPU 已 idle 时在 wakeup 重置 lag」。
- **Patch 5-6（slice 参与选 CPU）**：为每个 CPU 缓存 lockless 的 `min_slice`（`struct rq` 内，范围 [100us:100ms]），并在选 CPU 时新增「min slice 检查」这一层级，帮醒来的任务选到能最快运行的那颗 CPU。
- **Patch 7-12（fair 的 push 回调）**：为 fair 类新增 push 任务机制（patch 8）、优化（patch 9）、rq flag 传给 tick 参数以在 tick 中强制迁移（patch 10）、force push（patch 11）、并让 `select_idle_sibling` 支持「非 wakeup」场景（patch 12），使 `select_task_rq_fair()` 能对已入队的任务重新选 CPU。
- **Patch 13-15（push 迁移没跑上的短任务）**：把「设为 next buddy 但仍未被 pick」的短 slice 任务加进 pushable 列表（patch 14），并启用 preempt short 的 push（patch 15），让它们有机会被 push 到更合适的 CPU。
- **Patch 16-19（feec 用 cost 而非 spare capacity）**：energy model 增加「取前一状态」函数（16）、移除未用的 `em_cpu_energy()`（18），feec() 改用 cost 并在 cost 相同时按 slice 选 CPU（17/19）。
- **Patch 20（修堆叠）**：当多个任务同时醒来选中同一 idle CPU 时，只有第一个立即运行；补丁利用 push 回调为「输掉竞争、没被 pick」的任务找别的 CPU，并让更高调度类也走 `wakeup_preempt`，使 fair 能准备好处理堆叠。

今日讨论的技术点（围绕 patch 03 与 throttling 交互）：

- **zhidao su 的实测模型**（单 vCPU QEMU，`cpu.max=1ms/100ms`，3 个同权重任务，v4 基线 `be663060d1` + debug hooks）：每个任务在 throttle/dequeue 时各自记录 vlag，后 dequeue 的任务看到的 V 已排除先 dequeue 的任务，所以 saved 常出现 0；unthrottle 逐个放置时 `place_entity()` 的通胀又改变 V 和已放置任务的 lag，导致最终集合与 saved 不同、约 40% 周期顺序翻转；另外 throttle 的 task_work 是延迟执行的，任务可在 throttle 事件与自身 dequeue 之间继续运行，因此「throttle 时刻全体还在队列上」与「dequeue 时刻的 lag」不是同一瞬间。
- **对 patch 03 的影响**：zhidao su 认为在 unthrottle 路径上任务带着 saved vlag 回来，`clear_entity_local_lag()` 的 idle shortcut 若在 idle CPU 上清除该 lag 会违背「保留 throttle 期间 lag」的意图，跳过该 shortcut 看起来是必要的，其实测结果与这一判断一致。
- **Kayra 的立场**：saved 与 final 不同是预期内的（他上封信就是在解释这一点不是问题）；真正意图是保留任务相对「全体一起被 throttle 的 V」的真实 lag，若原始集合能保持即可；对 zhidao su 的测试表示认可与感谢。

## 版本演进与当前进展
*current_version: v4（2026-12-11 发出，20 补丁，基线 `be663060d1`；v4 cover msgid 未在今日缓存中获取到）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`，20 补丁）：此后 11-07/09/18/25 持续评审（08/20 push 实现争议、02/20 KCSAN/06/20 rcu_dereference_all、01/20 衰减假设辩论、Elif 测试结果）。
- v4（2026-12-11）：20 补丁；今日缓存含 patch 03/20 线程的三封回复（Kayra、zhidao su、Kayra），以及另外两个 patch 线程（07/20、18/20，另文分析）。
- 2026-12-17（今天）：围绕 patch 03/20 的 throttling lag 保存与 `clear_entity_local_lag()` idle shortcut 语义讨论；无新版本发出。

## Maintainer 意见与讨论焦点
- **Kayra Cizmeci（活跃 reviewer）**：解释 saved lag 与最终 lag 不同属预期；设计目标是「保留任务相对全体被 throttle 的 V 的真实 lag」；若原始集合保持不变则无问题；感谢 zhidao su 的测试。
- **zhidao su（Xiaomi，测试者）**：给出运行时测量，指出 40% 周期顺序翻转、throttle task_work 延迟导致时刻不一致；认为「回到原始集合」仅在等权重空树场景成立、一般情形不成立；但支持本系列 unthrottle 路径上跳过 idle shortcut 的 `clear_entity_local_lag()` 行为。
- **Vincent Guittot（作者，sched/fair 维护者）**：今日缓存未见对这两封邮件的回复；此前 11-25 对 Elif 数据逐项回应并承诺下一版修复 p99.9 异常。
- 无 NAK；当前是设计边界讨论（throttle/unthrottle 的 lag 集合一致性），尚未形成必须改代码的结论。

## 合入评估
*likelihood=medium*。系列仍处于活跃评审，作者为 sched/fair 维护者，patch 03 讨论中测试者认可「跳过 idle shortcut」对本系列是需要的、未见反对；但整个 20 补丁系列仍有历史阻塞（08/20 push 机制设计、01/20 衰减假设实测、p99.9 异常回退）且部分问题在 v4 后仍待闭环。*blocking_issues*：① 08/20 push 机制实现方式未定；② p99.9 异常回退需复现/定位；③ throttle/unthrottle 下 lag 保存与 V 的数学语义需作者确认（尤其 `clear_entity_local_lag()` 的 idle shortcut）；④ hackbench 单独验证。*next_action*：Vincent 回应 Kayra/zhidao su 的测试与 patch 03 行为，继续收敛 v4 评审意见。

## 效果评估
- 历史数据（v3）：4 短任务同时醒来平均延迟约 1051us→61us；hackbench pipe +15-25%；cyclictest 99.9 分位略回退；Elif 的 v3 测试结果：一项 p99.9 上升在 patch 1-4 预期内（同 slice 短任务不再轻易抢占当前任务，换成短睡眠任务调度延迟代价），另一项 p99.9 数值不符合预期、待复现。
- 今天 zhidao su 实测（单 vCPU QEMU，`cpu.max=1ms/100ms`，3 任务）：saved=[-86285, 0, -3451] 对比 all-queued=[-86285, -136183, -205603]；约 40% 周期顺序翻转（saved=[-9434, 0, 553706] → final=[-123046, -123046, 553705]）；权重压缩在 revert 本系列后仍然出现（~43/32/24 at 1% quota vs ~41/32/27 with series），说明不是本系列特有。属运行时测量观察，非 review verdict。

## 我可以参与的点
- **testing**：按 zhidao su 的方法在更多任务数/权重组合/多 CPU 场景测量 throttle→unthrottle 的 lag 集合与最终顺序，验证「等权重空树」以外的行为，并回帖数据。
- **review**：审阅 patch 03/20 与 `clear_entity_local_lag()` 在 unthrottle 路径上的交互，确认跳过 idle shortcut 不会在真正 idle CPU 上错误保留陈旧 lag。
- **discussion**：帮助推进 throttle task_work 延迟造成的时间点不一致问题（是否需要在 throttle 时刻快照全体 V/lag），并整理 08/20 push 机制与 p99.9 异常回退的进展。

## 参考链接
- 系列 v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- Kayra 今日回复（saved/final 预期差异）: https://lore.kernel.org/all/ayKdfqM1CY_RKCeT@scheduler.schedules/
- zhidao su 今日实测: https://lore.kernel.org/all/20261217063727.4023795-2-soolaugust@gmail.com/
- Kayra 今日再回复: https://lore.kernel.org/all/ayPjyQ4cCiAp3t5e@scheduler.schedules/
- Vincent 被回复的消息: https://lore.kernel.org/all/ayKY7iNsNdyvJZuC@vingu-cube/
- v4 patch 03/20 由回复引用（msgid 未在今日缓存中获取到）: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到
