---
id: sched-20261216-019
date: '2026-12-16'
subject: 'sched/fair: Expand SIS_UTIL scan depth for small LLC system'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
authors:
- Chen Yu
maintainers_involved:
- Vincent Guittot
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
  date: '2026-11-27'
  summary: 将每 LLC 少于 32 CPU 的系统按 32-CPU LLC 缩放 nr_idle_scan，放大小 LLC 扫描深度；11-30 更新版补注释、Fixes、Reported-by、Closes
  review_outcome: Vincent/Christian R-b+T-b、James T-b；12-07 tip-bot 合入 tip/sched/urgent（c8d7d8951baa）；12-10
    James 测试 Usama RFC 无回归无收益；12-16 Usama Arif 感谢 James Buck 测试其 RFC 并表示加入 Tested-by（无新代码）
upstream_commit: c8d7d8951baad1e88a285148ced25a6173a70c00
fixes_commit: 61ea17a63719
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 tip/sched/urgent 进入主线；大规模 Grace 场景由 Usama 后续独立补丁处理
contribution_opportunities:
- kind: testing
  description: 在 72-CPU Grace 或大 LLC/非对称系统量化后续 idle hint bypass 补丁收益与全扫描开销
- kind: review
  description: 审阅 Usama 后续补丁 stale hint/全扫描边界及与本补丁的交互回归
- kind: discussion
  description: 收集小 LLC 与大 LLC 生产数据推动后续方案定稿
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-011
- sched-20261130-012
- sched-20261201-012
- sched-20261202-006
- sched-20261207-006
- sched-20261209-005
- sched-20261210-006
tags:
- cfs
- load_balance
- regression
- arm64
title: 'sched/fair: Expand SIS_UTIL scan depth for small LLC system'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>：Chen Yu 发 `[RFC PATCH]` 修小 LLC 系统上 SIS_UTIL 截断扫描导致的回归：每 LLC 少于 32 CPU 时按 32-CPU LLC 计算 `nr_idle_scan`，使小 LLC 的扫描深度在中等利用率下不再被过早砍到 0；作者给出 LLC=8/12/16 扫描数对照、Orange Pi 6 与 Radxa O6 回归被修复、AMD Milan 上 redis/mysql 无明显差异、hackbench/schbench 略有改善；Vincent Guittot 与 Christian Loehle 均给 `Reviewed-by` + `Tested-by`（并提加注释说明 32 来源的 nit），James Buck 在 CIX P1（12-CPU LLC）上给 llama.cpp 数据与 `Tested-by`；作者下一版补注释。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a>：正式 `[PATCH]` 发出（补上 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Closes:` 与常量 32 的注释）；新增/重述多方验证：James Buck `Tested-by`；Vincent Guittot、Christian Loehle 的 R-b/T-b 保留；Andrea Righi 在 NVIDIA Vera 上无回退给 `Tested-by`+`Reviewed-by`；K Prateek Nayak 在 2x128C/256T Zen4c 服务器上给 `Tested-by`（hackbench 16-groups +1.91%、8-groups +2.15%，tbench/netperf 负值属波动，schbench wakeup 多数改善）；作者说明该改动解决 Orange Pi 6/Radxa O6 回退但无法解决 Usama 的 72-CPU NVIDIA Grace 回退。
- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261201-012</a>：Li kunyu 在 Hygon 7447v（384 logical cores）完成对比并给 `Tested-by`：hackbench 明显回退（G=2/4/8/32 分别 0.85x/+18.01%、0.90x/+10.95%、0.90x/+11.52%、0.93x/+7.22%），其它基准整体不错（schbench p99 改善 10.90%–22.54%，stream-100 Copy/Scale +30.34%/+18.86%）；Chen Yu 回复称这是 trade-off 并反问每 LLC CPU 数。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a>：Li kunyu 澄清其平台共享 L3 含 8 物理核/16 逻辑 CPU（SMT-2）；Usama Arif 针对 11-30 版给 NVIDIA Grace（72 核 Neoverse V2、单 LLC、无 SMT、~92% busy）数据并提出 RFC follow-up「Use the idle hint to bypass SIS_UTIL on !SMT asym systems」（建议 !SMT asym 系统也用 has_idle_cores 提示跳过 `nr_idle_scan`；untested in production）；当日无维护者回复。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>：补丁已由 tip-bot2 合入 `tip/sched/urgent`——commit `c8d7d8951baad1e88a285148ced25a6173a70c00`（Author Chen Yu，AuthorDate 2026-11-27 17:40:38 +08:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:40 +01:00），标记 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Suggested-by: Vincent Guittot`、`Reviewed-by: Vincent Guittot`、`Tested-by: James Buck`、`Tested-by: Vincent Guittot`，`Closes` CIX P1 报告线程。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-005-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261209-005</a>：**Chen Yu 回复 Usama Arif 的 idle-hint bypass RFC**（同 subject 线程）——认为方向 OK、影响小且只限 `!SMT && ASYM CPUs`；提出顾虑：SMT 系统上 idle core 是宝贵资源，而 !SMT 大服务器（如 72-CPU Grace）上 idle CPU 没那么有吸引力，一旦找到 idle CPU 就放开全量扫描，可能因 CPU 越多 `has_idle_cores` 越容易为真而让全量扫描几乎总发生；不过对 work-conservative 负载跳过 SIS_UTIL 的策略 OK。Chen Yu 原考虑「按 idle CPU 数量给更低扫描上限」更灵活，但只要 Usama 的 patch 在 Grace 上其它负载没回退，他会 endorse 该提案。
- sched-20261210（今天）：**James Buck 在 Orange Pi 6（CIX P1，12 CPU 单 LLC、无 SMT、A720+A520 非对称容量）上对 Usama 的 RFC 做 A-B-A 测试**（基线 7.3.8 + Chen Yu small-LLC patch，两个内核唯一差别是该 RFC，SIS_UTIL 保持开启）：并行内核模块重链 341.1s vs 340.4s（-0.2% noise）、混合负载 399.8s vs 399.0s（-0.2%）、llama.cpp Qwen2.5-1.5B 8 threads pp512 121.4-122.1 vs 121.5-121.6、tg128 35.2-35.6 vs 35.4-35.7，均无回归也无明显收益；3.5 小时负载无 warning/RCU stall/lockup，给 `Tested-by: James Buck`。他回应 Chen Yu 的 full-scan 疑问：混合负载 12 CPU 持续忙、idle/wake 频繁，未看到 full scan 成本，但 12-CPU 全扫很便宜，不能说明 72-CPU Grace 的成本；仍需 Usama 的生产数据。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-019-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261216-019</a>（今天）：Usama Arif 感谢 James Buck 测试其 RFC 版本（Orange Pi 6 / CIX P1，12 CPU 单 LLC、无 SMT、A720+A520 非对称；A-B-A 对照：无回归也无明显收益），表示会在补丁中加入 James 的 Tested-by。Chen Yu 的 small-LLC 补丁本身已合入 tip/sched/urgent（c8d7d8951baa），本日无代码变化或维护者意见。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261201-012</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>）SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即此前报告的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。

背景中还包含两类扩展讨论：Li kunyu 澄清其平台共享 L3（LLC）含 8 物理核/16 逻辑 CPU（SMT-2），说明 LLC 计数口径；Usama Arif 把问题扩展到 72 核 NVIDIA Grace（单 LLC、无 SMT、各 CPU 容量不一致），指出在超大 LLC 上平均利用率无法反映瞬时 idle CPU，并提出独立的 idle hint bypass RFC（该 follow-up 未包含在本次合入的补丁中）。

<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-005-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261209-005</a> 补充的 Usama RFC 技术方案：`sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems`（`kernel/sched/fair.c` + `kernel/sched/sched.h`，+26/-10）——`update_idle_core()` 从「仅 `sched_smt_active()` 维护 `__update_idle_core()`」改为「`sched_smt_active() || sched_asym_cpucap_active()` 时维护」；`select_idle_capacity()` 增加 `bool has_idle_cpu = !sched_smt_active() && test_idle_cores(target);`，只在 `sched_feat(SIS_UTIL) && sd->shared && !has_idle_cpu` 时用 `nr_idle_scan` 限制（含 `nr_idle_scan==0` 的 early return）；扫描未找到 idle 时 `set_idle_cores(target, false)` 让真正 overloaded 的 domain 恢复 SIS_UTIL 限制。SMT 与对称系统不变。Chen Yu 的顾虑是该策略在 !SMT 大机器上可能让全量扫描常驻，并提到自己「按 idle CPU 数量限制扫描深度」的替代思路（引用 `awlJ2Fp94knZQDxS@chenyu-dev`）；Usama 的 RFC 自称 untested in production，Grace 上 p50 延迟近乎翻倍而运行时关 SIS_UTIL 可恢复大部分。

今天 James Buck 补充了 Usama RFC 在「小 LLC 非对称容量、!SMT」端的实测动机：他最初观察到 SIS_UTIL 回归的负载（llama.cpp）就在这台机器上，但在此 12-CPU 单 LLC 上 Chen Yu 的补丁已合并，Usama 的 RFC 走新路径；他想验证该 RFC 是否会在小 LLC 上引入成本或回退（结果无回退也无收益）。Chen Yu 此前关心 mixed load 下 idle hint 频繁触发 full scan 的开销，James 的数据说明小 LLC 上 full scan 便宜，但无法外推到大 LLC。

### 2026-12-16 更新
本系列（Chen Yu 的 small-LLC SIS_UTIL 扩展）已合并；今日同一线程的更新来自 Usama Arif 对其 RFC（后续独立补丁）测试结果的致谢与 Tested-by 确认，不改变已合入补丁。

## 技术方案
（承接此前版本）最终合入补丁（`kernel/sched/fair.c`，单补丁）把每 LLC 少于 32 CPU 的系统当作 32-CPU 系统来缩放扫描深度，使小系统的 `nr_idle_scan` 被放大（同时不超过实际 `llc_weight`）。commit message 给出的效果对照（`nr_idle_scan before -> after`，Load% = `util_sum / (llc_weight * 1024)`）：

| Load% | LLC=8 | LLC=12 | LLC=16 |
|-------|-------|--------|--------|
| 10% | 7→8 | 11→12 | 15→16 |
| 20% | 7→8 | 11→12 | 15→16 |
| 30% | 7→8 | 10→12 | 14→16 |
| 40% | 6→8 | 9→12 | 12→16 |
| 50% | 5→8 | 7→12 | 10→16 |
| 55% | 4→8 | 7→12 | 9→16 |
| 60% | 4→8 | 6→12 | 8→16 |
| 65% | 3→8 | 5→12 | 6→13 |
| 70% | 2→8 | 3→10 | 5→10 |
| 75% | 1→7 | 2→7 | 3→7 |
| 80% | 1→4 | 1→4 | 2→4 |
| 82% | 0→2 | 0→2 | 1→2 |
| 84% | 0→1 | 0→1 | 0→1 |
| 85% | 0→0 | 0→0 | 0→0 |
| 86% | 0→0 | 0→0 | 0→0 |

设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）来扩大小 LLC 的扫描深度；Intel 大 LLC 服务器行为不变。最终版按评审意见补上了 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Closes:` 报告线程、常量 32 的注释，并保留 `Suggested-by`/`Reviewed-by`/`Tested-by` Vincent Guittot 与 `Tested-by` James Buck。Usama 的 !SMT asym idle hint bypass RFC 仍为独立提案，未进入本补丁（其方案要点为 `update_idle_core()` 扩展到 `sched_smt_active() || sched_asym_cpucap_active()`、`select_idle_capacity()` 在 `!has_idle_cpu` 时用 `nr_idle_scan` 限制并在未找到 idle 时 `set_idle_cores(target, false)`；本日 James 测试的即是该 follow-up RFC，20261210 缓存未含其补丁文本）。

### 2026-12-16 更新
本日无本系列新补丁内容。Usama 的 RFC 测试由 James Buck 在 Orange Pi 6（CIX P1，12 CPU 单 LLC，A720+A520 非对称）完成，结论为无回归、无明显收益（误差在噪声内），Usama 将把 Tested-by 加入其补丁；该 RFC 的详细方案另见同日新提交。

## 版本演进与当前进展
*current_version: v1（2026-11-27，<20261127094038.3422499-1-yu.c.chen@intel.com>）*。

- v1 更新版（11-30）后获 Vincent Guittot/Christian Loehle R-b+T-b、James Buck T-b；12-07 tip-bot 合入 tip/sched/urgent（`c8d7d8951baad1e88a285148ced25a6173a70c00`）。
- 2026-12-16（今天）：Usama Arif 感谢 James Buck 测试其 RFC 并表示加入 Tested-by；本系列（Chen Yu 补丁）无新版本或代码变化。

## Maintainer 意见与讨论焦点
- **本日无维护者对本系列的新表态**。
- **Usama Arif**：感谢 James Buck 测试其 RFC，确认将加入 Tested-by；该 RFC 针对小 LLC !SMT 非对称系统的 SIS_UTIL 行为。
- **James Buck**：提供 Orange Pi 6 测试数据（该数据支持 Usama 的后续补丁）。
- 已合入的 Chen Yu 补丁本身无争议。

## 合入评估
*likelihood=merged*。本系列补丁已在 tip/sched/urgent 合入（`c8d7d8951baad1e88a285148ced25a6173a70c00`，Fixes `61ea17a63719`）。*blocking_issues*：无。*next_action*：跟踪进入主线；超大 LLC/Grace 场景由 Usama 的后续独立补丁处理，本系列无需改动。

## 效果评估
- 已合入补丁（Chen Yu）此前验证目标是小 LLC 系统扫描深度回退；当前无新数据。
- 本日线程中 James Buck 对 Usama RFC 的测试（12 CPU 单 LLC 非对称，7.3.8 + 本 small-LLC 补丁为基线，A-B-A）：模块重链 base 341.1s（sd 3.1）vs +RFC 340.4s（sd 3.9，约 −0.2% 噪声）；混合负载 399.8s vs 399.0s（−0.2%）；llama.cpp pp512/tg128 在范围相近；3.5 小时无 warning/RCU stall/lockup；结论无回归、无明显收益。注意这是对 Usama RFC 的测试，不是已合入 Chen Yu 补丁的收益数据。

## 我可以参与的点
- **testing**：在 72-CPU Grace 等大 LLC/大规模 !SMT 非对称系统复现并量化后续 idle hint bypass 补丁的收益与全扫描开销。
- **review**：协助审阅 Usama 后续补丁的 stale hint/全扫描边界，并与本已合入 small-LLC 补丁的交互做回归验证。
- **discussion**：收集生产环境中小 LLC 与大 LLC 的对比数据，推动后续方案定稿。

## 参考链接
- tip-bot commit: https://lore.kernel.org/all/179663778575.2286038.4716466604818994813.tip-bot2@tip-bot2/
- 原始补丁 thread root: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- Usama Arif 今日回复: https://lore.kernel.org/all/20261216135823.1065050-1-usama.arif@linux.dev/
