---
id: sched-20261210-006
date: '2026-12-10'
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
    James 测试 Usama RFC 无回归无收益
upstream_commit: c8d7d8951baad1e88a285148ced25a6173a70c00
fixes_commit: 61ea17a63719
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched/urgent 进入主线；超大 LLC（Grace）仍需独立 idle hint bypass 或 idle-CPU
    floor 方案，等待 Usama 生产数据
contribution_opportunities:
- kind: testing
  description: 在 72-CPU Grace 或大 LLC 平台复现 idle hint bypass/full scan 频次并回报 p50/p99
    与开销；在小 LLC 平台补测交互
- kind: review
  description: 核对虚拟 32 核缩放在 llc_weight 变化与 nr_idle_scan 上限边界，审阅 Usama RFC 的 stale
    hint 风险
- kind: discussion
  description: 权衡小 LLC hackbench 回退与 Grace 方案选型，帮助收集生产数据
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-011
- sched-20261130-012
- sched-20261201-012
- sched-20261202-006
- sched-20261207-006
- sched-20261209-005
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

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`；11-30 更新版 `<20261130081607.3814336-1-yu.c.chen@intel.com>` 加注释与 Fixes/Reported-by）*。

- 2026-11-27：RFC 发出，获 Vincent Guittot/Christian Loehle R-b+T-b、James Buck T-b，作者承诺补注释。
- 2026-11-30：正式 `[PATCH]` 发出，补 `Fixes: 61ea17a63719`、`Reported-by`、`Closes` 与注释，并新增 Andrea Righi/K Prateek Nayak 测试反馈；作者明确不覆盖 72-CPU Grace 场景。
- 2026-12-01 / 12-02：Li kunyu 给出 Hygon 7447v 测试（hackbench 回退、其它改善，作者称 trade-off）；Usama Arif 提出 Grace 数据与 !SMT asym idle hint bypass RFC；无新版补丁。
- 2026-12-07：tip-bot2 通知 commit `c8d7d8951baad1e88a285148ced25a6173a70c00` 合入 `tip/sched/urgent`。
- 2026-12-09：Chen Yu 回复 Usama idle-hint bypass RFC，提出 72-CPU !SMT 全量扫描常驻风险，并以 Grace 其它负载不回退为 endorse 条件（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-005-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261209-005</a>）。
- **2026-12-10（今天）**：James Buck 在 Orange Pi 6（CIX P1 12-CPU 单 LLC、!SMT、asymmetric capacity）上对 Usama 的 RFC 做 A-B-A 测试并回帖（无回归、无收益、3.5h 无 warning），给 `Tested-by`；回应 Chen Yu 对 full scan 成本的疑问但指出不能外推 Grace。无新版本发出，合入补丁保持不变。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：早期给 `Reviewed-by` + `Tested-by` 并建议给常量 32 加注释说明；最终 commit 记录其 `Suggested-by`、`Reviewed-by` 与 `Tested-by`。今日缓存未见新表态。
- **Peter Zijlstra（sched 维护者）**：作为 committer 将补丁合入 `tip/sched/urgent`（Signed-off-by 在 commit 中），方向被接受。今日缓存未见新表态。
- **James Buck（报告者/测试者）**：CIX P1 12-CPU LLC 回归报告者，`Tested-by` 与 llama.cpp 数据；今日提供 Usama RFC 的小 LLC A-B-A 实测（无回退无收益），`Tested-by`，并说明 mixed load 下未观察到 full scan 成本、但 12 CPU 全扫便宜所以不能代表 72-CPU Grace。
- **Chen Yu（作者）**：对 Li kunyu 的 hackbench 回退称属 work conservation trade-off；12-09 作为评审者回应 Usama RFC，认可方向但担忧 !SMT 大机器全量扫描常驻、以 Grace 其它负载不回退为 endorse 条件；今日未回复 James。
- **Usama Arif（NVIDIA，reviewer/proposer）**：提出 !SMT asym idle hint bypass RFC（untested in production）；其 72-CPU Grace 生产数据仍在等待中（本日 James 明确提到需要 Usama 的 production numbers）；12-09 与今日缓存未见 Usama 新回复。
- **Li kunyu（社区 reviewer）**：Hygon 7447v 上 hackbench 明显回退、其它基准改善。
- 无 NAK；本补丁已合入。遗留讨论焦点是超大 LLC（Grace）的独立方案（含 full scan 频次/成本）及小 LLC 上 hackbench trade-off 的接受度。

## 合入评估

*likelihood=merged*。补丁已以 commit `c8d7d8951baad1e88a285148ced25a6173a70c00` 合入 `tip/sched/urgent`（`*merged_branch=tip/sched/urgent*`，AuthorDate 2026-11-27，CommitterDate 2026-12-07），带 `Fixes: 61ea17a63719`、`Reported-by`/`Tested-by` James Buck、`Reviewed-by`/`Tested-by` Vincent Guittot 与 `Closes`。*blocking_issues*：无（就本补丁而言）。*next_action*：跟踪该修复随 `sched/urgent` 进入主线；超大 LLC 的 Grace 场景仍需独立的 idle hint bypass 或 idle-CPU floor 方案，可在后续单独推进，并等待 Usama 的 72-CPU Grace 生产数据。

## 效果评估

- **扫描深度对照**：见上表（LLC=8/12/16 在 10%–84% 负载下扫描数放大到接近满 LLC，85% 及以上仍为 0）。
- **Orange Pi 6 / Radxa O6**：commit message 称该改动修复回归（定性）。
- **AMD Milan（7.4.0-rc4-sis-patched+，5 runs，历史数据）**：redis/mysql 无显著差异；hackbench threads+pipe 部分组合标 noise，部分（G=4/8/16 若干 FD）标 IMPROVED；schbench 32/128 rps 1.004x、wake_p99 1.088x 标 IMPROVED。
- **James Buck（CIX P1 12-CPU LLC，历史数据）**：v7.3.5 + 补丁 llama.cpp pp512/tg128 121.7/35.8 vs v7.3.5 109.2/30.0、v6.18 123.5/36.5。
- **Li kunyu（Hygon 7447v，历史数据）**：hackbench G=2/4/8/32 退化 7.22%–18.01%，schbench（99th）改善 10.90%–22.54%，stream-100 Copy/Scale 改善 30.34%/18.86%。
- **Usama Grace 前序数据（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a> / <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-005-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261209-005</a> 引用）**：72 核 Neoverse V2、单 LLC、无 SMT、~92% busy，per-CPU util ~870（util_est ~930），`nr_idle_scan` 为 0，仅 7% 唤醒落到 idle CPU（6.16 为 69%），p50 请求延迟近乎翻倍，运行时关 SIS_UTIL 可恢复大部分；CPU 每秒进入 idle 33K 次。
- **James Buck 今天（Orange Pi 6 / CIX P1，12 CPUs 单 LLC，无 SMT，A720+A520，7.3.8 + Chen Yu 补丁 ± Usama RFC，A-B-A）**：
  - 并行内核模块重链（`make -j6`，schedutil）：base 20 runs mean 341.1s sd 3.1；+RFC 20 runs 340.4s sd 3.9（-0.2%，noise）；base repeat 5 runs 338.2s sd 3.3（无漂移）。
  - 混合负载（模块重链 + Vulkan + stress-ng vm + NPU，performance governor）：base 12 runs 399.8s sd 1.0；+RFC 12 runs 399.0s sd 1.1（-0.2%）。
  - llama.cpp llama-bench（Qwen2.5 1.5B Q4_K_M，8 threads，3 runs 范围）pp512：base 121.5-121.6、NO_SIS_UTIL 121.0-121.5、+RFC 121.4-122.1、+RFC NO_SIS_UTIL 120.7-121.6；tg128：base 35.4-35.7、NO_SIS_UTIL 35.5-35.6、+RFC 35.2-35.6、+RFC NO_SIS_UTIL 35.4-35.7。
  - 所有运行通过，+RFC 在 3.5 小时负载下无 warning/RCU stalls/lockups。

## 我可以参与的点

- **testing**：在更大 LLC（含 72-CPU Grace 或等效 QEMU/硬件）上复现 Usama RFC 的 idle hint bypass 与 full scan 触发频次，给出 p50/p99 延迟与 full scan 开销数据（James 的小 LLC 结果不能外推，需大 LLC 数据）；在其它小 LLC 非对称平台（Pixel SoC、x86 hybrid、更多 arm64 big.LITTLE）验证已合入补丁与 RFC 的交互。
- **review**：核对已合入补丁的虚拟 32 核缩放在 `llc_weight` 变化（hotplug/cpuset）与 `nr_idle_scan` 上限（`min_t(u64, y, llc_weight)`）下的边界；审阅 Usama RFC 在 `!SMT asym` 系统上的 `has_idle_cores` 提示逻辑与 stale hint 风险。
- **discussion**：参与权衡小 LLC 上 hackbench 退化 vs 其它基准收益，以及 Grace 类超大 LLC 应优先采用 idle hint bypass 还是 idle-CPU floor；帮助整理需补充的 production data。

## 参考链接

- tip-bot2 合入通知（历史）: https://lore.kernel.org/all/179663778575.2286038.4716466604818994813.tip-bot2@tip-bot2/
- RFC 补丁（v1）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- 11-30 更新版: https://lore.kernel.org/all/20261130081607.3814336-1-yu.c.chen@intel.com/
- Usama Arif RFC follow-up（idle hint bypass）: https://lore.kernel.org/all/20261202150534.4049760-1-usama.arif@linux.dev/
- Chen Yu 12-09 评审回复: https://lore.kernel.org/all/axjlEs5DLUBp6H3B@chenyu-dev/
- Chen Yu 12-09 提到的按 idle CPU 数量限制备选: https://lore.kernel.org/all/awlJ2Fp94knZQDxS@chenyu-dev/
- James Buck 今天测试 Usama RFC: https://lore.kernel.org/all/CY5P221MB09263ACC71FC8514EDCD0243BD542@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- tip Gitweb: https://git.kernel.org/tip/c8d7d8951baad1e88a285148ced25a6173a70c00
- stable backport: 未获取到
