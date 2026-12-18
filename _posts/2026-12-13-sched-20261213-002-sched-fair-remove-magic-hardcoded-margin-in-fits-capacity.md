---
id: sched-20261213-002
date: '2026-12-13'
subject: 'sched/fair: Remove magic hardcoded margin in fits_capacity()'
subsystem: sched
type: discussion
status: under_review
severity: none
thread_root_msgid: <20260504020003.71306-5-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/ax5diwdMJM_66TM4@aerith/
authors:
- Qais Yousef
maintainers_involved: []
current_version: v3
patch_series:
- version: v2
  msgid: <20260504020003.71306-5-qyousef@layalina.io>
  date: '2026-05-04'
  summary: capacity-aware 系列 04/13：fits_capacity() 改为 per-rq 阈值，移除 1280/1024 魔数 margin
  review_outcome: Zhan 指出与 invalid_llc_nr() 参数错绑；Zhan/Chen Yu/Tim Chen 收敛 fits_llc_nr()
    x*5<y*4 形式
- version: v3
  msgid: <20261126051429.14091-5-qyousef@layalina.io>
  date: '2026-11-26'
  summary: capacity-aware 系列 10 补丁之 04/10：改用 fits_capacity(util, cpu) 与 arch_scale_cpu_capacity()
    阈值
  review_outcome: 12-03 zhidao su 质疑 real-util 路径丢失 capacity pressure 且注释与代码相反；12-13
    Qais 确认非有意，拟改为 min(fits_capacity_threshold, capacity_of(cpu))
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - min(rq->fits_capacity_threshold, capacity_of(cpu)) 方案待落成 v4 补丁并同步注释/uclamp 路径语义
  - 10 补丁系列仍缺维护者 review，作者尚未给 v4
  - fits_llc_nr() 拆分独立补丁待发出并与系列排序协调
  next_action: Qais 按今天说明发 v4（min 阈值 + 注释更新）；确认后发 fits_llc_nr() 拆分补丁；维护者评估系列推进
contribution_opportunities:
- kind: testing
  description: 在 thermal/RT/DL/irq 压力场景对比 v3 04/10 与 min(fits_capacity_threshold,
    capacity_of(cpu)) 的 misfit 行为并给出吞吐/延迟数据
- kind: review
  description: v4 发出后核对 real-util 与 uclamp_min 路径阈值语义与注释一致性，检查其它 fits_capacity 调用点
- kind: discussion
  description: 确认 Qais 提及的 Sashiko 评论内容并推动 fits_llc_nr() 拆分补丁发帖时机
generated_at: '2026-12-13T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260923-003
- sched-20261005-006
- sched-20261102-022
- sched-20261203-007
tags:
- cfs
- load_balance
title: 'sched/fair: Remove magic hardcoded margin in fits_capacity()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a>：Qais Yousef 早期 capacity-aware 系列（v2 04/13）中的清理补丁——把 `fits_capacity()` 的魔数 margin（`cap*1280 < max*1024`）换成 per-rq 的 `fits_capacity_threshold`——被 Zhan Xusheng 指出与主线交互隐患：新签名下 `invalid_llc_nr()` 把「LLC 内 CPU 数」当容量传给第二个参数、静默绑定到错误 `@cpu`；Zhan 提出拆 `fits_llc_nr()` 独立 helper（`nr_threads * 100 < (u64)nr_cpus * 80`，与旧式 `x*1280 < y*1024` 等价），Chen Yu 建议改用 `x*5 < y*4`（移位更快）。
- <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>：Zhan Xusheng 回复 Tim Chen，采纳 `x*5 < y*4` 并给出完整溢出论证（`1280/256=5`、`1024/256=4` 严格等价；左侧 u64、右侧 `scale ≤ 99` 远离 INT_MAX）；但决定把独立 helper 补丁压后到 04/13 排队之后。
- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>：Qais Yousef 回帖致谢 Zhan 抓出问题（否则 vN 会漏掉），表示「happy to split，但不乐见又出现一个用 magic number 的新 user」，请作者发拆分补丁并讨论细节。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-007-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261203-007</a>：社区 reviewer zhidao su（Xiaomi）对 Qais Yousef 的 v3 04/10 提出新质疑：容量压力（capacity pressure）被从 real-util 路径丢掉是否是有意——新代码把 `fits_capacity(util, capacity_of(cpu))`/`fits_capacity(util, capacity)` 改为 `fits_capacity(util, cpu)` 并改用 `arch_scale_cpu_capacity()` 作阈值后，原本 `capacity_of()` 扣除 thermal 与 rt/dl/irq 压力后的比较就没了，被压制的 CPU（throttled）和空闲 CPU 现在报同一阈值，util 落在两者之间的任务在新逻辑下会 fit 而以前不会；注释仍写 real-util 用 `capacity_of()` 计压力，与代码相反；当日无作者回复、无 v4。
- <a class="article-ref" href="/lkm/2026/12/13/sched-20261213-002-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261213-002</a>（今天）：**Qais Yousef 回复 zhidao su：确认丢弃 capacity pressure 并非有意（「No it wasn't」），表示看到了 Sashiko 的评论，计划把比较改为 `min(rq->fits_capacity_threshold, capacity_of(cpu))`，并认为有压力时不需要再考虑 margin**。无新版本发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> → <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a> → <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a> → <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-007-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261203-007</a>）Qais Yousef 的 capacity-aware 系列 04/13（v2 于 2026-05-04，现推进到 v3）把 `fits_capacity(cap, max)` 的硬编码 1280/1024 margin 替换为 `fits_capacity(unsigned long util, int cpu)`，用 per-rq 的 `fits_capacity_threshold` 判断。主线后续合入的 cache-aware scheduling（`CONFIG_SCHED_CACHE`）里 `invalid_llc_nr()` 成为新签名的第二个调用者，但它传的第二参数是 `scale * per_cpu(sd_llc_size, cpu)`（LLC 内 CPU 数的缩放计数）而非容量——int 乘积无告警地绑定到 `int cpu` 参数，测试退化为 `cpu_rq(scale * sd_llc_size)->fits_capacity_threshold`，默认配置下即非法 CPU id；Zhan 因此提出拆出 `fits_llc_nr(nr_threads, nr_cpus)` 专管「线程数 vs LLC 内 CPU 数」比较，Zhan/Chen Yu/Tim Chen 收敛了 `x*5 < y*4` 形式与溢出论证。

12-03 的开放问题关注的是 v3 04/10 的语义变化：该补丁为了让 `fits_capacity()` 接收 CPU 而不是预先算好的 capacity，把调用点从 `capacity_of(cpu)` 改成了直接用 `arch_scale_cpu_capacity()`（经 `fits_capacity(util, cpu)` 内部换算阈值）。在 `fits_capacity()` 的原始语义里，`max` 是考虑 thermal/irq/rt/dl 压力后的实际可用容量（`capacity_of()`），这样被 throttle 的 CPU 与空闲 CPU 的 fit 判定不同；改动后 real-util 路径不再扣压力，只有 uclamp_min 路径仍通过 `get_actual_cpu_capacity()` 体现压力。今天 Qais 的回答确认这并非有意，并给出 `min(rq->fits_capacity_threshold, capacity_of(cpu))` 的修复方向。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> / <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a> / <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-007-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261203-007</a>）拆分方向：新增 `fits_llc_nr(nr_threads, nr_cpus)` helper 专用于「线程数 vs LLC 内 CPU 数」比较（默认约 80% 阈值、镜像 fits_capacity 的 ~20% margin），采用 `nr_threads * 5 < (u64)nr_cpus * 4` 形式（与旧式 `x*1280 < y*1024` 严格等价，且移位更快），`invalid_llc_nr()` 改调它；Qais 在 11-02 表示支持拆分但反对新增 magic number 的新 user，要求作者发拆分补丁并讨论细节。

**v3 04/10 中被质疑的改动（来自 zhidao su 引用的 diff）**：

```c
-	unsigned long capacity = capacity_of(cpu);
...
-	fits = fits_capacity(util, capacity);
+	fits = fits_capacity(util, cpu);
```

以及补丁内保留的旧注释：

```
	/*
	 * We must use arch_scale_cpu_capacity() for comparing against uclamp_min and
	 * uclamp_max. We only care about capacity pressure (by using
	 * capacity_of()) for comparing against the real util.
```

zhidao su 的论点：`capacity_of()` 原本从 real-util 比较里扣除了 thermal 与 rt/dl/irq pressure；改成 `arch_scale_cpu_capacity()` 后，throttled CPU 与 idle CPU 报同一阈值，util 介于两者之间的任务在旧逻辑不 fit、新逻辑 fit；压力如今只在 uclamp_min 路径通过 `get_actual_cpu_capacity()` 体现，而注释仍声称 real-util 用 `capacity_of()` 计压力，因此要么修改注释，要么恢复压力对 real-util 路径的影响。

**今天的回应与拟定方案（Qais Yousef）**：确认丢弃 pressure 不是有意（回应 zhidao su 的「Was dropping it from the real-util path intentional?」），并说明已看到 Sashiko 的评论；下一步计划把 real-util 比较改为：

```c
min(rq->fits_capacity_threshold, capacity_of(cpu))
```

即阈值取 per-rq 的 `fits_capacity_threshold` 与扣除 thermal/rt/dl/irq 压力后的 `capacity_of(cpu)` 两者较小值，并在有压力时不再额外考虑 margin（「I don't think we need to consider any 'margin' when there's pressure」）。该方案尚未进入新版本补丁，具体调用点与 uclamp 路径/注释的同步修改待 v4 给出。

## 版本演进与当前进展

*current_version: v3（04/10，2026-11-26，`<20261126051429.14091-5-qyousef@layalina.io>`，capacity-aware 10 补丁系列）*。

- v2（2026-05-04，04/13，`<20260504020003.71306-5-qyousef@layalina.io>`）：初版 `fits_capacity(util, cpu)` 改动；09-23 被 Zhan 指出参数错绑（<a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a>）。
- 09-23 至 10-05：Zhan 与 Chen Yu/Tim Chen 收敛 `fits_llc_nr()` 的 `x*5 < y*4` 形式与溢出论证，决定压后发帖（<a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>）。
- 11-02：Qais 回帖感谢并支持拆分、反对新增 magic number，请作者发拆分补丁（<a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>）。
- 12-03：zhidao su 针对 v3 04/10 提出 capacity pressure 语义与注释不一致的质疑（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-007-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261203-007</a>）；当日无作者回复。
- **2026-12-13（今天）**：Qais Yousef 在该线程回复 zhidao su，确认丢弃 pressure 非有意、提到 Sashiko 的评论，并给出 `min(rq->fits_capacity_threshold, capacity_of(cpu))`、有压力时不考虑 margin 的后续修改方向；v4 尚未发出，`fits_llc_nr()` 拆分补丁仍未见发帖。

## Maintainer 意见与讨论焦点

- **Qais Yousef（作者，capacity-aware 系列作者）**：今天明确回应——「No it wasn't. Saw Sashiko's comment.」确认 v3 04/10 从 real-util 路径丢弃 capacity pressure 并非有意；拟改为与 `min(rq->fits_capacity_threshold, capacity_of(cpu))` 比较，压力存在时无需 margin。此前（11-02）支持拆分 `fits_llc_nr()` 但反对新增 magic number。
- **zhidao su（Xiaomi，社区 reviewer）**：12-03 提出的质疑（throttled CPU 与 idle CPU 阈值相同、real-util 路径丢失 thermal/rt/dl/irq 压力、注释与代码相反）在今天得到作者正面回应；尚未对 Qais 拟定的 `min()` 方案表态。
- **Sashiko（AI review bot）**：Qais 提到「Saw Sashiko's comment」，但该评论正文未出现在今日缓存（未获取到具体内容）。
- **Tim Chen、Zhan Xusheng、Chen Yu**：此前 `fits_llc_nr()` 常量形式与溢出讨论已收敛（<a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>）；今日未在缓存中发言。
- **sched 维护者**：本日仍无维护者（如 Peter Zijlstra/Vincent Guittot）表态，无 NAK。未决焦点转为：`min(rq->fits_capacity_threshold, capacity_of(cpu))` 在 uclamp_min/real-util 两条路径的语义是否统一、注释如何同步，以及 `fits_llc_nr()` 拆分补丁何时发出。

## 合入评估

*likelihood=medium*。今天作者 Qais 确认 v3 04/10 丢失 real-util 路径的 capacity pressure 并非有意，并给出 `min(rq->fits_capacity_threshold, capacity_of(cpu))` 的修复方向，12-03 的语义质疑从「有意取舍还是回归」收敛为「按压力下限修正阈值」；这消除了一个主要分歧，但方案尚未落到 v4 代码，注释与 uclamp 路径一致性、`fits_llc_nr()` 拆分补丁发帖时机仍未定，10 补丁系列整体合入节奏仍缺维护者 review。

*blocking_issues*：
- `min(rq->fits_capacity_threshold, capacity_of(cpu))` 方案待作者落成 v4 补丁并同步更新 real-util 路径注释/uclamp 路径语义；
- 作者 Qais 尚未对 zhidao 的后续确认与 Sashiko 评论给出完整 v4，10 补丁系列仍缺维护者 review；
- 拆分出的 `fits_llc_nr()` 独立补丁仍待发出并与系列排序协调。

*next_action*：作者按今天说明发出 v4（含 `min()` 阈值修正与注释更新）；确认后按此前约定发出 `fits_llc_nr()`（`x*5 < y*4` 形式）拆分补丁；维护者评估 series 推进。

## 效果评估

无性能数据。`fits_llc_nr()` 的 `x*5 < y*4` 此前被论证与旧式 `x*1280 < y*1024` 严格等价（no functional change）。12-03 zhidao 的质疑与今天 Qais 的回应均属行为语义分析：`min(rq->fits_capacity_threshold, capacity_of(cpu))` 将在有 thermal/rt/dl/irq 压力时把阈值压低到 `capacity_of(cpu)`，使被压制 CPU 的 fit 判定更保守、与旧 `capacity_of()` 语义一致；但未附带具体 benchmark 或任务迁移数据，也无量化验证。

## 我可以参与的点

- **testing**：在带 thermal 压力或 RT/DL/irq 负载的机器上对比 v3 04/10 与 `min(rq->fits_capacity_threshold, capacity_of(cpu))` 方案的 misfit migration 行为（单 LLC/大小核混合、一个 throttled 与一个空闲同容量 CPU、任务 util 介于两者之间），记录任务是否 fit 及吞吐/延迟差异，为 v4 提供实测。
- **review**：v4 发出后核对 real-util 与 uclamp_min 两条路径的阈值语义（`min(threshold, capacity_of(cpu))` vs `get_actual_cpu_capacity()`）以及补丁注释是否与代码一致；检查其它 `fits_capacity()` 调用点是否仍丢失压力。
- **discussion**：在列表上确认 Qais 提到的 Sashiko 评论内容并推动 `fits_llc_nr()` 拆分补丁发出时机（此前约定排在 04/13 之后）。

## 参考链接

- Qais Yousef 回应与拟定方案（今天）: https://lore.kernel.org/all/ax5diwdMJM_66TM4@aerith/
- zhidao su 关于 capacity pressure 的质疑（被回复）: https://lore.kernel.org/all/20261203082821.569525-1-soolaugust@gmail.com/
- v3 04/10 补丁（被回复）: https://lore.kernel.org/all/20261126051429.14091-5-qyousef@layalina.io/
- 原 patch v2 04/13（May）: https://lore.kernel.org/all/20260504020003.71306-5-qyousef@layalina.io/
- Zhan 09-23 首次指出参数错绑: https://lore.kernel.org/all/20260923065407.3451520-1-zhanxusheng@xiaomi.com/
- Qais 11-02 回复（支持拆分，历史缓存已清理）: 未获取到
- Sashiko 评论（Qais 提及，正文未在缓存）: 未获取到
