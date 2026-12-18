---
id: sched-20261203-007
date: '2026-12-03'
subject: 'sched/fair: Remove magic hardcoded margin in fits_capacity()'
subsystem: sched
type: discussion
status: under_review
severity: none
thread_root_msgid: <20260504020003.71306-5-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261203082821.569525-1-soolaugust@gmail.com/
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
  review_outcome: 12-03 zhidao su 质疑 real-util 路径丢失 capacity pressure 且注释与代码相反
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v3 04/10 中 capacity_of() 改 arch_scale_cpu_capacity() 是否有意丢弃 real-util 路径的 capacity
    pressure 待定性
  - 作者 Qais 对本轮 v3 评审未回复，10 补丁系列整体合入节奏未定
  - fits_llc_nr() 拆分独立补丁待发出并与系列排序协调
  next_action: Qais 回复 zhidao 的 pressure 语义质疑（改注释或改代码）并发更新版；按约定发出 fits_llc_nr() 拆分补丁
contribution_opportunities:
- kind: testing
  description: 在 thermal/RT/DL/irq 压力场景对比 v3 04/10 与 capacity_of() 的 misfit 行为并给出吞吐/延迟数据
- kind: review
  description: 核对 v3 04/10 所有 fits_capacity 调用点与 uclamp 路径的 pressure 语义一致性
- kind: discussion
  description: 推动 Qais 与 zhidao 收敛语义问题并跟进 fits_llc_nr() 拆分补丁发帖时机
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260923-003
- sched-20261005-006
- sched-20261102-022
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
- sched-20261203（今天）：**社区 reviewer zhidao su（Xiaomi）对 Qais Yousef 的 v3 04/10 提出新质疑：容量压力（capacity pressure）被从 real-util 路径丢掉是否是有意**。他指出新代码把 `fits_capacity(util, capacity_of(cpu))`/`fits_capacity(util, capacity)` 改为 `fits_capacity(util, cpu)` 并改用 `arch_scale_cpu_capacity()` 作阈值后，原本 `capacity_of()` 扣除 thermal 与 rt/dl/irq 压力后的比较就没了——被压制的 CPU（throttled）和空闲 CPU 现在报同一阈值，util 落在两者之间的任务在新逻辑下会 fit 而以前不会；而且下方注释仍写着「We only care about capacity pressure (by using capacity_of()) for comparing against the real util」，与代码相反（压力只剩 uclamp_min 路径经 `get_actual_cpu_capacity()` 体现），问这是否有意，若是则该补丁需同步改注释。本日无作者回复、无 v4。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> → <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a> → <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>）Qais Yousef 的 capacity-aware 系列 04/13（v2 于 2026-05-04，现推进到 v3）把 `fits_capacity(cap, max)` 的硬编码 1280/1024 margin 替换为 `fits_capacity(unsigned long util, int cpu)`，用 per-rq 的 `fits_capacity_threshold` 判断。主线后续合入的 cache-aware scheduling（`CONFIG_SCHED_CACHE`）里 `invalid_llc_nr()` 成为新签名的第二个调用者，但它传的第二参数是 `scale * per_cpu(sd_llc_size, cpu)`（LLC 内 CPU 数的缩放计数）而非容量——int 乘积无告警地绑定到 `int cpu` 参数，测试退化为 `cpu_rq(scale * sd_llc_size)->fits_capacity_threshold`，默认配置下即非法 CPU id；Zhan 因此提出拆出 `fits_llc_nr(nr_threads, nr_cpus)` 专管「线程数 vs LLC 内 CPU 数」比较。

今日 zhidao su 的讨论关注的是 v3 04/10 的语义变化：该补丁为了让 `fits_capacity()` 接收 CPU 而不是预先算好的 capacity，把调用点从 `capacity_of(cpu)` 改成了直接用 `arch_scale_cpu_capacity()`（经 `fits_capacity(util, cpu)` 内部换算阈值）。在 `fits_capacity()` 的原始语义里，`max` 是考虑 thermal/irq/rt/dl 压力后的实际可用容量（`capacity_of()`），这样被 throttle 的 CPU 与空闲 CPU 的 fit 判定不同；改动后 real-util 路径不再扣压力，只有 uclamp_min 路径仍通过 `get_actual_cpu_capacity()` 体现压力。这是否是设计取舍（若是有意则注释需改；若非有意则是回归）正是今日的开放问题。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> / <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a> / <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>）拆分方向：新增 `fits_llc_nr(nr_threads, nr_cpus)` helper 专用于「线程数 vs LLC 内 CPU 数」比较（默认约 80% 阈值、镜像 fits_capacity 的 ~20% margin），采用 `nr_threads * 5 < (u64)nr_cpus * 4` 形式（与旧式 `x*1280 < y*1024` 严格等价，且移位更快），`invalid_llc_nr()` 改调它；Qais 在 11-02 表示支持拆分但反对新增 magic number 的新 user，要求作者发拆分补丁并讨论细节。

**v3 04/10 中今日被质疑的改动（来自 zhidao su 引用的 diff）**：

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

zhidao su 的论点：`capacity_of()` 原本从 real-util 比较里扣除了 thermal 与 rt/dl/irq pressure；改成 `arch_scale_cpu_capacity()` 后，throttled CPU 与 idle CPU 报同一阈值，util 介于两者之间的任务在旧逻辑不 fit、新逻辑 fit；压力如今只在 uclamp_min 路径通过 `get_actual_cpu_capacity()` 体现，而注释仍声称 real-util 用 `capacity_of()` 计压力，因此要么修改注释，要么恢复压力对 real-util 路径的影响。今日尚无最终方案或作者回复。

## 版本演进与当前进展

*current_version: v3（04/10，2026-11-26，`<20261126051429.14091-5-qyousef@layalina.io>`，capacity-aware 10 补丁系列）*。

- v2（2026-05-04，04/13，`<20260504020003.71306-5-qyousef@layalina.io>`）：初版 `fits_capacity(util, cpu)` 改动；09-23 被 Zhan 指出参数错绑（<a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a>）。
- 09-23 至 10-05：Zhan 与 Chen Yu/Tim Chen 收敛 `fits_llc_nr()` 的 `x*5 < y*4` 形式与溢出论证，决定压后发帖（<a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>）。
- 11-02：Qais 回帖感谢并支持拆分、反对新增 magic number，请作者发拆分补丁（<a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>）。
- **2026-12-03（今天）**：zhidao su 针对 v3 04/10 在 sched/fair 列表提出 capacity pressure 语义与注释不一致的质疑（回复 Qais 11-26 的 v3 04/10）；本日缓存中无 Qais 或维护者回复，v4 未发出。

## Maintainer 意见与讨论焦点

- **zhidao su（Xiaomi，社区 reviewer）**：提出核心问题——`capacity_of()` 与 `arch_scale_cpu_capacity()` 在 real-util 路径上的差异导致 throttled CPU 与 idle CPU 阈值相同、fit 判定放宽；引用补丁注释指出与代码矛盾（「Pressure is now honoured only on the uclamp_min path, through get_actual_cpu_capacity(). Was dropping it from the real-util path intentional? If so, the comment needs to change in this patch too.」）。
- **Qais Yousef（作者）**：此前支持拆分、反对新增 magic number；今日未回复该质疑。
- **Tim Chen、Zhan Xusheng、Chen Yu**：此前 `fits_llc_nr()` 常量形式与溢出讨论已收敛（<a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>）；今日未在缓存中发言。
- **维护者**：本日无 sched 维护者表态；无 NAK。未决焦点是 v3 04/10 中「real-util 路径是否应保留 capacity pressure」的语义问题——若确认是有意，需要注释与可能与 uclamp 路径语义一致化的修改；若非有意则是能力感知 misfit 判定的行为回归。

## 合入评估

*likelihood=medium*。09-23 至 11-02 的 `fits_llc_nr()` 参数错绑讨论已收敛（形式、溢出、发帖时机均定），Qais 也表态支持拆分；但今天 zhidao su 的新质疑触及 v3 04/10 的核心语义（real-util 路径去掉 thermal/rt/dl/irq 压力会改变 misfit 判定），且注释与代码明显不一致，作者尚未回应，问题性质可能是设计取舍（需改注释）也可能是回归（需改代码）。

*blocking_issues*：
- v3 04/10 中 `capacity_of()` → `arch_scale_cpu_capacity()` 对 real-util 路径 capacity pressure 的影响需作者/维护者定性（有意则改注释、无意则需恢复压力）；
- 作者 Qais 对本轮 v3 评审尚未回复，系列（10 补丁）整体合入节奏未定；
- 拆分出的 `fits_llc_nr()` 独立补丁仍待发出并与系列排序协调。

*next_action*：Qais Yousef 回复 zhidao su 解释压力语义（或修改代码/注释）并发出更新版；若双方确认拆分方案，作者按此前约定发出 `fits_llc_nr()` 拆分补丁；维护者评估该系列是否继续推进。

## 效果评估

无性能数据。`fits_llc_nr()` 的 `x*5 < y*4` 被论证与旧式 `x*1280 < y*1024` 严格等价（no functional change）。今日 zhidao su 的质疑属行为语义分析：throttled CPU 与 idle CPU 阈值相同的场景会放宽 misfit 判定，但未附带具体 benchmark 或任务迁移数据；作者此前也未给性能评估数字。

## 我可以参与的点

- **testing**：在带 thermal 压力或 RT/DL/irq 负载的机器上，用 v3 04/10 对比 `capacity_of()` 与 `arch_scale_cpu_capacity()` 阈值下的 misfit migration 行为（例如单 LLC / 大小核混合，一个被 throttled 的 CPU 与一个空闲同容量 CPU，任务 util 介于两者之间），记录任务是否错误 fit 以及吞吐/延迟差异，为「有意取舍 vs 回归」提供数据。
- **review**：核对 v3 04/10 的全部 `fits_capacity()` 调用点，确认除 real-util 路径外是否还有其它路径丢失了 capacity pressure，以及 uclamp_min 路径的 `get_actual_cpu_capacity()` 是否与 real-util 语义一致。
- **discussion**：在列表上推动 Qais 与 zhidao 收敛该语义问题，并跟进 `fits_llc_nr()` 拆分补丁的发帖时机（此前约定排在 04/13 之后）。

## 参考链接

- zhidao su 关于 capacity pressure 的质疑（今天）: https://lore.kernel.org/all/20261203082821.569525-1-soolaugust@gmail.com/
- v3 04/10 补丁（被回复消息）: https://lore.kernel.org/all/20261126051429.14091-5-qyousef@layalina.io/
- Qais 11-02 回复（支持拆分，历史缓存已清理）: 未获取到
- Zhan 10-05 溢出论证（历史缓存已清理）: 未获取到
- Zhan 09-23 首次指出参数错绑: https://lore.kernel.org/all/20260923065407.3451520-1-zhanxusheng@xiaomi.com/
- 原 patch v2 04/13（May）: https://lore.kernel.org/all/20260504020003.71306-5-qyousef@layalina.io/
