---
id: sched-20261217-017
date: '2026-12-17'
subject: 'sched/eevdf: Add min slice check when selecting CPU'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261211141119.1442608-8-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261211141119.1442608-8-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved:
- Vincent Guittot
current_version: v4
patch_series:
- version: v1
  msgid: null
  date: '2026-09-21'
  summary: 8 补丁早期版本，含 min slice 选 CPU 雏形
  review_outcome: v1 为早期 8 补丁版本，无当日 review 摘要；后续 v2 获 Tim Chen、Chen Yu、Kayra 等多封 review
- version: v2
  msgid: null
  date: '2026-10-02'
  summary: 18 补丁：min slice 并入 select_idle_capacity/select_idle_cpu，新增 lag 管理/push/feec
    改造
  review_outcome: Tim Chen 指 recent_used_cpu hint 污染；Chen Yu/Chen Yu/Kayra 多封 review
- version: v4
  msgid: null
  date: '2026-12-11'
  summary: v4 20 补丁（基线 be663060d1）；今日讨论 patch 07/20 的 nohz mask 提议与 ASYM core bias
    排名
  review_outcome: Vincent 否决 nohz mask 遍历提议；zhidao su 提 ASYM 排名冲突待回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - zhidao su 指出 ASYM_BUSY_THREAD_FITS 与 ASYM_IDLE_CORE_BIAS 排序冲突待 Vincent 确认/修正
  - 08/20 push 机制实现方式未定
  - 01/20 衰减假设与 p99.9 回退等历史问题
  - hackbench 单独验证未跑
  next_action: Vincent 回应 zhidao su 并视情况修正 v4 ASYM 排名；Li kunyu 调研 nohz mask 拆分作为独立
    follow-up
contribution_opportunities:
- kind: review
  description: 核对 choose_idle_cpu/ASYM/preferred_core 路径并判定 busy CPU 是否压过 idle sibling
- kind: testing
  description: 在 SMT + asym capacity 机器上构造 zhidao su 的 has_idle_cores 场景测放置/抢占行为
- kind: discussion
  description: 跟进 K Prateek Nayak 的 nohz.idle_cpus_mask 拆分工作，评估后续独立查找方案
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20260921-001
- sched-20260929-018
- sched-20261001-010
- sched-20261002-001
- sched-20261005-001
- sched-20261007-008
- sched-20261125-016
tags:
- eevdf
- cfs
- nohz
title: 'sched/eevdf: Add min slice check when selecting CPU'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/21/sched-20260921-001-improving-latency-of-short-slice-tasks.html">sched-20260921-001</a> / <a class="article-ref" href="/lkm/2026/09/29/sched-20260929-018-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20260929-018</a> / <a class="article-ref" href="/lkm/2026/10/01/sched-20261001-010-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261001-010</a> / <a class="article-ref" href="/lkm/2026/10/02/sched-20261002-001-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261002-001</a> / <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-001-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261005-001</a>：Vincent Guittot 从 v1（8 补丁）扩到 v2（18 补丁）的「Improving latency of short slice tasks」系列里，min slice 选 CPU 从单一 `select_slice_cpu()` 并入 `select_idle_capacity()`/`select_idle_cpu()`，并逐步吸收正 lag 衰减、per-CPU min_slice 缓存、fair push 机制与 feec() OPP cost 改造；Kayra Cizmeci 对多个补丁连续 review（DEQUEUE_SAVE 漏项、`cfs_rq_min_slice()` 值域、`select_idle_cpu()` 预算耗尽时 slice_cpu 不晋升等）。
- <a class="article-ref" href="/lkm/2026/10/07/sched-20261007-008-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261007-008</a>：Tim Chen 指出 push 路径复用 `select_idle_sibling()` 会污染 `recent_used_cpu` 提示并给修复 diff；Chen Yu 在 192 核 Xeon hackbench 上测 07/18 无明显差异（「it is good now」）并提出 cache-aware×push 评估补丁；Kayra 提出 proxy execution 下 `task_tick_fair()` 拿 `rq->donor` 的边界疑虑与 feec() 死条件。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>：系列在 v3 之后继续评审（Peter 对 08/20 push 机制主张复用 `rq->cfs_tasks`、02/20 KCSAN、01/20 衰减假设辩论、Elif 测试结果与 cyclictest p99.9 回退分析），作者承诺下一版修复异常回退。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-017-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261217-017</a>（今天）：**v4 的 patch 07/20「Add min slice check when selecting CPU」线程出现两条技术讨论**：① Li kunyu 建议在 `select_idle_cpu()` 最后增加一次 based on `nohz.idle_cpus_mask` 的 LLC 内 idle CPU 查找，问是否必要；Vincent Guittot 明确否决——`nohz.idle_cpus_mask` 在大型/NUMA 系统上访问昂贵、不随每次 exit idle 更新且已有拆分 proposal，不愿再加一个 `for_each` 循环，并给出 K Prateek Nayak 的相关工作链接；Li kunyu 表示会查是否已有按 LLC 拆分的 patch 并可做 follow-up；② zhidao su 审 v4 rebase 后的 ASYM 排名常量：`has_idle_cores` 置位时，运行较长 slice 的 busy CPU（`ASYM_BUSY_THREAD_FITS` −2 加上 `ASYM_IDLE_CORE_BIAS` −4 变 −6）会压过其自身 idle SMT sibling（`ASYM_IDLE_THREAD_FITS` −3），使 wakee 抢占长 slice 任务而 sibling 闲置，与该层「an idle core is always given priority over (partially) busy core」的注释矛盾；建议不要把 `ASYM_BUSY_THREAD_FITS` 纳入 core bias rebase。今日缓存未见 Vincent 对 zhidao su 的回复。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/10/07/sched-20261007-008-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261007-008</a> 与 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）EEVDF 下短 slice 任务「放置时不挑 CPU、放错后无人推走」的两阶段问题：系列 v2 以 18 补丁覆盖 min slice 选 CPU、lag 管理、push task 机制、feec() OPP cost 重构；v3/v4 扩为 20 补丁并引入 EAS 相关改动。

今天两条讨论指向该补丁的两个边界：

1. **空闲 CPU 查找开销（Li kunyu / Vincent）**：在 `select_idle_cpu()` 已有关闭/预算限制下，额外遍历 `nohz.idle_cpus_mask` 是否值得——Vincent 指出该 mask 的访问在大型/NUMA 系统本身昂贵，且调度域内已有 `for_each` 循环，不应再加；`nohz.idle_cpus_mask` 不被频繁更新也是因为开销。
2. **v4 rebase 后的 ASYM 排名语义（zhidao su）**：`select_slice_cpu()`/ASYM 排名常量的层级假设在 core bias 重排后可能让「部分忙 core 上运行长 slice 的 CPU」排名高于同 core 的 idle sibling，导致 wakee 抢占长 slice 任务而让真正 idle 的 SMT sibling 闲置——与注释及 commit 文案「该级别只在找不到 idle CPU 时使用」不一致。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/10/07/sched-20261007-008-sched-eevdf-add-min-slice-check-when-selecting-cpu.html">sched-20261007-008</a> 与 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-016-improving-latency-of-short-slice-tasks.html">sched-20261125-016</a>）系列仍由 20 补丁组成（正 lag 衰减、slice 参与选 CPU、fair push 回调、短任务 push 迁移、feec cost、修堆叠）。本补丁「Add min slice check when selecting CPU」为 patch 07/20（v4 中重新编号/v4 迭代）：

- 在选 CPU 时增加「min slice 检查」层级：为每个 CPU 缓存 lockless 的 `min_slice`（`struct rq` 内，[100us:100ms]），`select_slice_cpu()` 并入 `select_idle_capacity()`/`select_idle_cpu()`；
- v4 rebase 后的 ASYM 排名逻辑（zhidao su 引用）：

```c
} else if (fits > 0 && task_slice < get_rq_min_slice(cpu_rq(cpu))) {
	fits = ASYM_BUSY_THREAD_FITS;		/* -2 */
...
if (preferred_core)
	fits += ASYM_IDLE_CORE_BIAS;		/* -4 -> ASYM_BUSY_FITS -6 */
```

- **Li kunyu 的提议（被否决，未采纳入补丁）**：在 `select_idle_cpu()` 最后加如下 `CONFIG_NO_HZ_COMMON` 分支，按 LLC domain span（或全局 `nohz.idle_cpus_mask`）再找一次 idle CPU：

```c
if (idle_cpu == -1) {
	int nohz_idle_cpu = 0;
	struct sched_domain *sd = highest_flag_domain(target, SD_SHARE_LLC);
	struct cpumask *nohz_cpumask;
	if (sd)
		nohz_cpumask = sched_domain_span(sd);
	else
		nohz_cpumask = nohz.idle_cpus_mask;
	for_each_cpu_and(nohz_idle_cpu, nohz.idle_cpus_mask, nohz_cpumask) {
		if (!available_idle_cpu(nohz_idle_cpu))
			continue;
		if (!cpumask_test_cpu(nohz_idle_cpu, p->cpus_ptr))
			continue;
		idle_cpu = nohz_idle_cpu;
		break;
	}
}
```

Vincent 的答复：`nohz.idle_cpus_mask` 访问昂贵（尤其大/ NUMA 机），这就是不随每次 exit idle 更新它、也不用它做选择的原因；已有提案尝试按 NUMA node/LLC 拆分以降低开销；若它足够便宜本来就会用它替代域内全 CPU 遍历。再增加一个 `for_each` 循环不可接受。Li kunyu 随后表示会查相关 split 补丁是否已有，可行则做 follow-up。

- **zhidao su 的观察**：`has_idle_cores` 置位时，满足条件的场景（任务 `cpus_ptr` 外的完全 idle core 或不合 fit，mask 内 partially-busy core 有可 fit 但运行长 slice 的 CPU）会让 idle sibling 永远不被排名最优；`choose_idle_cpu()` 只对 busy CPU 返回 false。建议将 `ASYM_BUSY_THREAD_FITS` 排除在 core bias 的 rebase 之外（保持在 thread tier 无 BIAS），这样仍优于 `ASYM_IDLE_THREAD_MISFIT` 但输给真正 idle CPU。Vincent 尚未回复。

## 版本演进与当前进展
*current_version: v4（2026-12-11 发出，20 补丁，基线 `be663060d1`；v4 cover msgid 未在今日缓存中获取到）*。

- v1（2026-09-21，8 补丁）、v2（2026-10-02，18 补丁）、v3（2026-11-06，20 补丁）→ v4（2026-12-11）：系列 v3 为 20 补丁（正 lag 衰减、min_slice 选 CPU、fair push 回调、feec cost 改造、修多任务堆叠），v4 基线 `be663060d1`；本补丁在 v1/v2 阶段经历 Kayra Cizmeci（DEQUEUE_SAVE、cfs_rq_min_slice 值域、slice_cpu 晋升）、Tim Chen（push 复用 select_idle_sibling 污染 recent_used_cpu 并给 diff）、Chen Yu（192 核 Xeon hackbench 无明显差异并提 cache-aware×push 评估补丁）、Kayra（PE 下 rq->donor 语义与 feec 死条件）等评审。
- 2026-12-17（今天）：Li kunyu 提出 `nohz.idle_cpus_mask` 末尾查找 → Vincent 否决并给 K Prateek Nayak 的拆分工作链接 → Li 计划跟进；zhidao su 对 v4 ASYM core bias 排名提出疑问；无新版本发出。

## Maintainer 意见与讨论焦点
- **Vincent Guittot（作者，sched/fair 维护者）**：明确拒绝在 `select_idle_cpu()` 增加 `nohz.idle_cpus_mask` 循环（访问昂贵、不宜每次 exit idle 更新、已有按 NUMA/LLC 拆分 proposal）；对 zhidao su 的 ASYM 排名问题今日未回复；此前对 series review 有持继续修改/回应。
- **Li kunyu（reviewer）**：提出采用 nohz idle mask 的最后一次查找方案；被否后接受，表示将查是否已有 split nohz.idle_cpus_mask by LLC 的 patch 并视可行性发 follow-up。
- **zhidao su（Xiaomi，reviewer）**：指出 v4 rebase 使 `ASYM_BUSY_THREAD_FITS` 叠加 `ASYM_IDLE_CORE_BIAS` 后可能排到 idle SMT sibling 之前，建议只对 thread tier 不做 BIAS；属待作者确认的实质语义问题。
- **Peter Zijlstra / Kayra Cizmeci / Tim Chen / Chen Yu**：此前系列评审意见仍在（08/20 push 复用 `rq->cfs_tasks`、02/20 KCSAN、06/20 `rcu_dereference_all()`、recent_used_cpu hint 污染、cache-aware×push 评估、PE 下 donor 语义等）；今日无新发言。
- 无 NAK；今日新增一个需作者答复的 ASYM 排名语义问题与一个被明确否决的 nohz mask 方案。

## 合入评估
*likelihood=medium*。系列本身有维护者作者、大量实测与持续评审，但 20 补丁规模大、历史阻塞未清；本线程今日 Vincent 的否决明确了不再扩展 nohz 遍历路径，zhidao su 的 ASYM core bias 排名问题若成立需修改 patch 07/20 v4 逻辑。*blocking_issues*：① zhidao su 指出的 `ASYM_BUSY_THREAD_FITS` 与 `ASYM_IDLE_CORE_BIAS` 排序冲突待 Vincent 确认/修正；② 08/20 push 机制实现方式未定；③ 01/20 衰减假设与 p99.9 回退等历史问题；④ hackbench 单独验证。*next_action*：Vincent 回应 zhidao su 并修正 v4 ASYM 排名（若确认）；Li kunyu 调研 nohz idle mask 按 LLC 拆分工作作为后续独立方向；作者继续推进 v5。

## 效果评估
- 本线程今日无新增基准数字；既有数据（v1/v2）：dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us；hackbench pipe +15-25%（process G4/G8/G16 +18%/15%/15%，thread +17%/25%/13%）；cyclictest 99.9 分位 +14%~+25% 回退（v1）并随后续版本调整；Chen Yu 192 核 Xeon hackbench 在 v2 的 patch 07/18 上 DIFF ∈ [+2.50%, −7.42%] 波动内（「no obvious difference」）。
- Li kunyu 的 nohz 提议与 zhidao su 的 ASYM 排序结论均为代码推理/设计分析，无新测试数据；K Prateek Nayak 的 split nohz.idle_cpus_mask 工作链接作为后续参考。

## 我可以参与的点
- **review**：核对 zhidao su 描述的 `choose_idle_cpu()`/`ASYM_*`/`preferred_core` 路径，确认 `has_idle_cores` 下 busy CPU 是否会压过 idle sibling，并给出是否应保留 `ASYM_BUSY_THREAD_FITS` 在 core tier 之外的结论。
- **testing**：在 SMT + asym capacity（有 idle core 与 partially busy core 混合）的机器上构造 zhidao su 的场景，测 wakee 放置与实际抢占行为，为 patch 07/20 调整提供数据。
- **discussion**：跟进 K Prateek Nayak 的 `nohz.idle_cpus_mask` 按 NUMA/LLC 拆分工作，评估在其上做 `select_idle_cpu()` 末尾查找是否可行（作为独立 follow-up，而非本系列）。

## 参考链接
- Li kunyu 今日提议: https://lore.kernel.org/all/f35ec225-0db4-4380-b873-64d6b47ed46d@open-hieco.net/
- Vincent 今日否决回复: https://lore.kernel.org/all/CAKfTPtCwCzeqzBiH+Z_i2LMV=Nh9UA7i1TM6eNp01gSwXEONNQ@mail.gmail.com/
- Li kunyu 后续回应: https://lore.kernel.org/all/7bba667d-6323-4488-ab18-966b35a0f2a9@open-hieco.net/
- Vincent 指的拆分工作起点: https://lore.kernel.org/all/20261001192849.74788-1-kprateek.nayak@amd.com/
- zhidao su 的 ASYM 排名观察: https://lore.kernel.org/all/20261217153818.762639-2-soolaugust@gmail.com/
- 系列 v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- v4 patch 07/20 被回复的消息（msgid 来自 in_reply_to）: https://lore.kernel.org/all/20261211141119.1442608-8-vincent.guittot@linaro.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
