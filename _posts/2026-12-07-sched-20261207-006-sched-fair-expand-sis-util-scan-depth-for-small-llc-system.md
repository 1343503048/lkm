---
id: sched-20261207-006
date: '2026-12-07'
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
  review_outcome: Vincent/Christian R-b+T-b、James T-b；12-07 tip-bot 合入 tip/sched/urgent（c8d7d8951baa）
upstream_commit: c8d7d8951baad1e88a285148ced25a6173a70c00
fixes_commit: 61ea17a63719
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched/urgent 进入主线；超大 LLC（Grace）仍需独立 idle hint bypass 或 idle-CPU
    floor 方案
contribution_opportunities:
- kind: testing
  description: 在 Pixel SoC/x86 hybrid/arm64 小 LLC 平台验证效果与开销；在大 LLC 服务器确认无回退并复测 Milan
    统计显著性
- kind: testing
  description: 对 72-CPU Grace 测试 idle hint bypass 或 idle-CPU floor 方案并回报开销与 p50 延迟
- kind: review
  description: 核对虚拟 32 核缩放在 llc_weight 变化与 nr_idle_scan 上限下的边界
- kind: discussion
  description: 权衡小 LLC 上 hackbench 回退与其它收益，以及 Grace 方案选型
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-011
- sched-20261130-012
- sched-20261201-012
- sched-20261202-006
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
- sched-20261207（今天）：**补丁已由 tip-bot2 合入 `tip/sched/urgent`**——commit `c8d7d8951baad1e88a285148ced25a6173a70c00`（Author Chen Yu，AuthorDate 2026-11-27 17:40:38 +08:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:40 +01:00），标记 `Fixes: 61ea17a63719 ("sched/fair: Add SIS_UTIL support to select_idle_capacity()")`、`Reported-by: James Buck`、`Suggested-by: Vincent Guittot`、`Reviewed-by: Vincent Guittot`、`Tested-by: James Buck`、`Tested-by: Vincent Guittot`，`Closes` CIX P1 报告线程。commit message 复述了 LLC=8/12/16 扫描深度对照表、Orange Pi 6/Radxa O6 回归修复、AMD Milan 上 redis/mysql/hackbench/schbench 结果（hackbench 多组 IMPROVED，其余 noise）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261201-012</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a>）SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即此前报告的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。

背景中还包含两类扩展讨论：Li kunyu 澄清其平台共享 L3（LLC）含 8 物理核/16 逻辑 CPU（SMT-2），说明 LLC 计数口径；Usama Arif 把问题扩展到 72 核 NVIDIA Grace（单 LLC、无 SMT、各 CPU 容量不一致），指出在超大 LLC 上平均利用率无法反映瞬时 idle CPU，并提出独立的 idle hint bypass RFC（该 follow-up 未包含在本次合入的补丁中）。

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

设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）来扩大小 LLC 的扫描深度；Intel 大 LLC 服务器行为不变。最终版按评审意见补上了 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Closes:` 报告线程、常量 32 的注释，并保留 `Suggested-by`/`Reviewed-by`/`Tested-by` Vincent Guittot 与 `Tested-by` James Buck。Usama 的 !SMT asym idle hint bypass RFC 仍为独立提案，未进入本补丁。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`；11-30 更新版 `<20261130081607.3814336-1-yu.c.chen@intel.com>` 加注释与 Fixes/Reported-by）*。

- 2026-11-27：RFC 发出，获 Vincent Guittot/Christian Loehle R-b+T-b、James Buck T-b，作者承诺补注释。
- 2026-11-30：正式 `[PATCH]` 发出，补 `Fixes: 61ea17a63719`、`Reported-by`、`Closes` 与注释，并新增 Andrea Righi/K Prateek Nayak 测试反馈；作者明确不覆盖 72-CPU Grace 场景。
- 2026-12-01 / 12-02：Li kunyu 给出 Hygon 7447v 测试（hackbench 回退、其它改善，作者称 trade-off）；Usama Arif 提出 Grace 数据与 !SMT asym idle hint bypass RFC；无新版补丁。
- **2026-12-07（今天）**：tip-bot2 通知 commit `c8d7d8951baad1e88a285148ced25a6173a70c00` 合入 `tip/sched/urgent`（Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:40 +01:00；AuthorDate 保持 2026-11-27 17:40:38 +08:00）。补丁正式进入 tip 分支，带完整 Reviewed-by/Tested-by/Closes/Fixes 标签。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：早期给 `Reviewed-by` + `Tested-by` 并建议给常量 32 加注释说明；最终 commit 记录其 `Suggested-by`、`Reviewed-by` 与 `Tested-by`。
- **Peter Zijlstra（sched 维护者）**：作为 committer 将补丁合入 `tip/sched/urgent`（Signed-off-by 在 commit 中），表示方向被接受。
- **James Buck（报告者/测试者）**：CIX P1 12-CPU LLC 回归报告者，`Tested-by` 与 llama.cpp 数据；commit 记录 `Reported-by` 与 `Tested-by`，并 `Closes` 其报告线程。
- **Christian Loehle（reviewer）**：给 `Reviewed-by` + `Tested-by`（前轮，最终 commit 未重列或未获取到其最终标签）。
- **Li kunyu（社区 reviewer）**：Hygon 7447v 上 hackbench 明显回退、其它基准改善；Chen Yu 回复称是 work conservation trade-off，并反问该机器每 LLC CPU 数。
- **Usama Arif（NVIDIA，reviewer/proposer）**：认可小 LLC 修法但不解决 72-CPU Grace；提出 !SMT asym idle hint bypass RFC（尚未获维护者表态，与本补丁分离）。
- 无 NAK；本补丁已合入。遗留讨论焦点是超大 LLC（如 Grace）的独立方案及小 LLC 上 hackbench trade-off 的接受度。

## 合入评估

*likelihood=merged*。补丁已以 commit `c8d7d8951baad1e88a285148ced25a6173a70c00` 合入 `tip/sched/urgent`（`merged_branch=tip/sched/urgent`，AuthorDate 2026-11-27，CommitterDate 2026-12-07），带 `Fixes: 61ea17a63719`、`Reported-by`/`Tested-by` James Buck、`Reviewed-by`/`Tested-by` Vincent Guittot 与 `Closes`。*blocking_issues*：无（就本补丁而言）。*next_action*：跟踪该修复随 `sched/urgent` 进入主线；超大 LLC 的 Grace 场景仍需独立的 idle hint bypass 或 idle-CPU floor 方案，可在后续单独推进。

## 效果评估

- **扫描深度对照**：见上表（LLC=8/12/16 在 10%–84% 负载下扫描数放大到接近满 LLC，85% 及以上仍为 0）。
- **Orange Pi 6 / Radxa O6**：commit message 称该改动修复回归（定性）。
- **AMD Milan（7.4.0-rc4-sis-patched+，5 runs）**：redis/mysql 无显著差异；hackbench threads+pipe 部分组合标 noise，部分（G=4/8/16 若干 FD）标 IMPROVED（如 4/8 1.06x、4/16 1.09x、8/16 1.03x、16/8 1.04x、16/16 1.05x）；schbench 32/128 rps 1.004x、wake_p99 1.088x 标 IMPROVED，其余多 noise。
- **James Buck（CIX P1 12-CPU LLC，v7.3.5，llama.cpp Qwen2.5-1.5B Q4_K_M，8 threads，pp512/tg128 tok/s，沿用前期数据）**：v6.18 123.5/36.5；v7.3.5 109.2/30.0；v7.3.5+patch 121.7/35.8（与前轮一致）。
- **Li kunyu（Hygon 7447v，384 logical cores，前日数据）**：hackbench G=2/4/8/32 退化 7.22%–18.01%，schbench（99th）改善 10.90%–22.54%，stream-100 Copy/Scale 改善 30.34%/18.86%。

## 我可以参与的点

- **testing**：在其它小 LLC 非对称平台（Pixel SoC、x86 hybrid、更多 arm64 big.LITTLE）验证扫描深度放大效果与开销；在大 LLC 服务器（Intel）确认无行为变化，并在 AMD Milan 增加重复次数区分 1.1x 与 hackbench 回退的统计显著性。
- **testing**：对超大 LLC（如 72-CPU NVIDIA Grace）测试 Usama 的 idle hint bypass 或 idle-CPU floor 方案，验证 hint 频繁 stale 导致的 full scan 开销与 p50 延迟/吞吐。
- **review**：核对最终合入补丁中虚拟 32 核缩放在 `llc_weight` 变化（hotplug/cpuset）与 `nr_idle_scan` 上限（`min_t(u64, y, llc_weight)`）下的边界。
- **discussion**：参与权衡小 LLC 上 hackbench 退化 vs 其它基准收益是否可接受，以及 Grace 类超大 LLC 应优先采用 idle hint bypass 还是 idle-CPU floor。

## 参考链接

- tip-bot2 合入通知（今天）: https://lore.kernel.org/all/179663778575.2286038.4716466604818994813.tip-bot2@tip-bot2/
- RFC 补丁（v1）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- 11-30 更新版: https://lore.kernel.org/all/20261130081607.3814336-1-yu.c.chen@intel.com/
- tip Gitweb: https://git.kernel.org/tip/c8d7d8951baad1e88a285148ced25a6173a70c00
- stable backport: 未获取到
