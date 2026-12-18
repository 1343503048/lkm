---
id: sched-20261130-012
date: '2026-11-30'
subject: 'sched/fair: Expand SIS_UTIL scan depth for small LLC system'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/20261130081607.3814336-1-yu.c.chen@intel.com/
authors:
- Chen Yu
maintainers_involved:
- Vincent Guittot
current_version: v1
patch_series:
- version: v1
  msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
  date: '2026-11-27'
  summary: 将每 LLC 少于 32 CPU 的系统按 32-CPU LLC 缩放 nr_idle_scan，放大小 LLC 扫描深度
  review_outcome: Vincent 与 Christian 给 R-b/T-b 并建议注释说明 32；James 给 T-b；作者下一版加注释
- version: v1
  msgid: <20261130081607.3814336-1-yu.c.chen@intel.com>
  date: '2026-11-30'
  summary: 正式 PATCH：补 32 注释、Fixes 61ea17a63719、Reported-by/Closes；实现 y*=max(llc_weight,32)
    并 min_t 限制
  review_outcome: 保留 Vincent/Christian R-b/T-b；新增 Andrea Righi 与 K Prateek Nayak Tested-by，Andrea
    另给 Reviewed-by
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 超大非对称 LLC（72 核 Grace）回退不在覆盖范围，需另案
  - 需 sched 维护者收取并评估 stable 适用
  next_action: sched 维护者收取；作者/报告者另行推进大非对称系统 idle-CPU floor/空闲 CPU 数方案
contribution_opportunities:
- kind: testing
  description: 在更多小 LLC 非对称平台验证延迟/吞吐，并在 72-CPU Grace 大 LLC 上测试 idle-CPU floor 后续方案
- kind: review
  description: 核对 max(llc_weight,32) 与 min_t 边界及 llc_weight 变化场景
- kind: discussion
  description: 补充大 LLC 非对称系统复现数据与空闲 CPU 数方案讨论
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261127-011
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

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>：Chen Yu 发 `[RFC PATCH]` 修小 LLC 系统上 SIS_UTIL 截断扫描导致的回归：系统每 LLC 少于 32 CPU 时按 32-CPU LLC 计算 `nr_idle_scan`（等同放大扫描数），使小 LLC 的扫描深度在中等利用率下不再被过早砍到 0。作者给出 LLC=8/12/16 的扫描数对照、Orange Pi 6 与 Radxa O6 回归被修复、AMD Milan 上 redis/mysql 无明显差异、hackbench/schbench 略有改善；Vincent Guittot 与 Christian Loehle 均给 `Reviewed-by` + `Tested-by`（并提一个加注释说明 32 来源的 nit），James Buck 在 CIX P1（12-CPU LLC）上给出 llama.cpp 测试数据并给 `Tested-by`；作者答复下一版会补注释。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a>（今天）：**正式 `[PATCH]` 发出**（补上 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Closes:` 链接与常量 32 的注释），实现为 `y *= max(llc_weight, 32); ... y = min_t(u64, y, llc_weight);`。本轮新增/重述多方验证：James Buck `Tested-by`；Vincent Guittot、Christian Loehle 的 `Tested-by`/`Reviewed-by` 保留；Andrea Righi 在 NVIDIA Vera 上无回退并给 `Tested-by`+`Reviewed-by`；K Prateek Nayak 在 2x128C/256T Zen4c 服务器上给 `Tested-by`（hackbench 16-groups +1.91%、8-groups +2.15%，tbench/netperf 负值均属 run-to-run 波动，schbench wakeup 多数改善）；作者同时说明该改动**解决了 Orange Pi 6 与 Radxa O6 回退，但无法解决 Usama 的 72-CPU NVIDIA Grace arm64 服务器回退**，大非对称系统仍需另设 idle-CPU floor/空闲 CPU 数考虑。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：先由 `util_sum` 按 LLC 聚合得到 `y`，再 `y *= llc_weight`、除以 `SCHED_CAPACITY_SCALE`，并限制到实际 `llc_weight`。在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即 `SIS_UTIL limit in select_idle_capacity()` 回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先；自 `61ea17a63719 ("sched/fair: Add SIS_UTIL support to select_idle_capacity()")` 后，James 在 Orange Pi 6（big.LITTLE arm64）上观察到多线程 CPU-bound 负载受影响。

## 技术方案

正式补丁（`kernel/sched/fair.c`，+9/-2，单补丁）：

```c
	/* equation [2] */
	y *= max(llc_weight, 32);
	do_div(y, SCHED_CAPACITY_SCALE);
	y = min_t(u64, y, llc_weight);
```

- 把小 LLC 按 32-CPU 系统缩放 `nr_idle_scan`，并把结果限制回实际 `llc_weight`（不会超过 LLC 实际 CPU 数）；
- 注释说明设计意图：扫描小 LLC 成本低，优先保 work conservation 而非限制扫描深度；条件在 `update_idle_cpu_scan()` 的 `y = SCHED_CAPACITY_SCALE - tmp` 之后；
- 标注 `Fixes: 61ea17a63719 ("sched/fair: Add SIS_UTIL support to select_idle_capacity()")`、`Reported-by: James Buck`、`Closes:` 指向 James 报告；`Tested-by: James Buck`、`Tested-by: Vincent Guittot`、`Tested-by: Christian Loehle`、`Reviewed-by: Vincent Guittot`、`Reviewed-by: Christian Loehle`。
- 作者在回复中明确该改动**不能**处理 Usama 的 72-CPU NVIDIA Grace arm64 服务器回退，大非对称系统的进一步修复需要考虑空闲 CPU 数（除利用率外）等，作者正计划在 Intel 大 LLC 服务器上测 idle-CPU floor 的影响。

扫描深度变化（`nr_idle_scan before -> after`，`Util% = util_sum / (llc_weight * 1024)`，摘录）：

| Util% | LLC=8 | LLC=12 | LLC=16 |
|-------|-------|--------|--------|
| 10% | 7→8 | 11→12 | 15→16 |
| 30% | 7→8 | 10→12 | 14→16 |
| 50% | 5→8 | 7→12 | 10→16 |
| 60% | 4→8 | 6→12 | 8→16 |
| 70% | 2→8 | 3→10 | 5→10 |
| 75% | 1→7 | 2→7 | 3→7 |
| 80% | 1→4 | 1→4 | 2→4 |
| 82% | 0→2 | 0→2 | 1→2 |
| 84% | 0→1 | 0→1 | 0→1 |
| 85% | 0→0 | 0→0 | 0→0 |

## 版本演进与当前进展

*current_version: v1（正式 PATCH，2026-11-30，`<20261130081607.3814336-1-yu.c.chen@intel.com>`；此前 2026-11-27 以 RFC 发出）*。

- 2026-11-27：RFC v1（`<20261127094038.3422499-1-yu.c.chen@intel.com>`）发出；Vincent Guittot 给 R-b/T-b 并建议给常量 32 加注释；Christian Loehle 给 R-b/T-b 并附议 nit；James Buck 给 T-b 并提供 CIX P1 数据（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）。
- **2026-11-30**：
  - 16:16 Chen Yu 发出正式 `[PATCH]`（`<20261130081607.3814336-1-yu.c.chen@intel.com>`），落实注释、`Fixes:`、`Reported-by` 与 `Closes:`，保留 Vincent/Christian 的 R-b/T-b；
  - 16:22 Chen Yu 在旧 RFC 线程回复 James，讨论 idle-CPU floor 对大 LLC（尤其 Usama 的 72-CPU NVIDIA Grace）的可能影响，并称会在 Intel 大 LLC 服务器上做基本测试；
  - 17:20 Andrea Righi 在 NVIDIA Vera 上测试无回退，给 `Tested-by` 与 `Reviewed-by`；
  - 18:28 K Prateek Nayak 在 2x128C/256T Zen4c 上给 `Tested-by` 并附完整结果，总结「no surprises and a few winners」。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：`Reviewed-by` + `Tested-by`，此前唯一 nit 是给常量 32 补注释，已在正式版落实。
- **Christian Loehle（reviewer）**：`Reviewed-by` + `Tested-by`，同意注释建议。
- **Andrea Righi（sched_ext 维护者/NVIDIA）**：在 NVIDIA Vera 上验证「Looks good to me... no regressions (as expected)」，给 `Tested-by` 与 `Reviewed-by`。
- **K Prateek Nayak（AMD）**：2x128C/256T Zen4c 全套测试，`Tested-by`；结论是负向点均有 run-to-run 波动，稳定点中性或更好。
- **James Buck（报告者）**：`Tested-by`，确认 Orange Pi 6 / Radxa O6 回归被修复；与 Chen Yu 进一步讨论大 LLC（Grace 72-CPU）仍需单独方案。
- **Chen Yu（作者）**：主动承认本改动对 Usama 的 72-CPU Grace 服务器回退无效，后续需考虑 idle CPU 数量等。
- 无 NAK、无原则分歧；唯一未决范围问题是大非对称 LLC 平台（Grace）的后续修复。

## 合入评估

*likelihood=high*。该修法直接针对已多平台复现的回归，已有三份独立 `Tested-by`（Vincent、Christian、James、Andrea、K Prateek 共五位，其中 Vincent/Christian/Andrea 同时给 `Reviewed-by`），维护者参与并给出 review；正式版已补 `Fixes:`/`Reported-by`/注释。剩余仅待 sched 维护者收取。*blocking_issues*：① 超大非对称 LLC（72 核 Grace）回退不在本补丁覆盖范围，需另案；② 需维护者将正式补丁收入 sched 树并评估 stable 适用（`Fixes: 61ea17a63719`）。*next_action*：sched 维护者收取；作者/报告者另行推进大非对称系统（idle-CPU floor/空闲 CPU 数）方案。

## 效果评估

- **扫描深度对照**：见上表（LLC=8/12/16 在 10%–84% 利用度下扫描数放大到接近满 LLC，85% 及以上仍为 0）。
- **Orange Pi 6 / Radxa O6**：`Tested-by: James Buck` 确认回归消失。
- **NVIDIA Vera**：Andrea Righi 实测无回退（未附数字）。
- **Intel 服务器**：每 LLC 通常 ≥32 CPU，作者称基本无影响，未附本日新数据。
- **AMD Milan（7.4.0-rc4-sis-patched+，5 runs）**：redis/mysql 无显著差异；hackbench threads+pipe 多数噪声（1G/1FD 1.12x、1G/2FD 1.11x 等标 noise），部分 4/8/16 组标 IMPROVED。
- **AMD 2x128C/256T Zen4c（K Prateek Nayak，完整表格）**：
  - hackbench：8-groups +2.15%、16-groups +1.91%（improved），其余 -5.11%～+0.53%（作者归为波动）；
  - tbench：各客户端 -1.33%～+0.09%（噪声）；
  - stream-100：Copy +0.46%、Scale +1.33%、Add +1.49%、Triad +1.60%；
  - stream-10：-1.55%～-3.73%（CV 5.3–9.4%，波动）；
  - netperf：-1.40%～+0.09%（波动）；
  - schbench wakeup p99：1 worker +32.00%、2 workers +66.67%、8/16/32 workers +7.69%~+9.09% 等改善；4 workers 记 -29.63%（CV 2.86%），K Prateek 总结所有负向点有运行间波动、稳定点中性或更好。
- 以上均为作者/测试者自测，无统一 CI 回归数据。

## 我可以参与的点

- **testing**：在其它小 LLC 非对称平台（Pixel 手机 SoC、Intel hybrid、更多 arm64 big.LITTLE）验证正式补丁的延迟/吞吐与扫描开销；以及在 72-CPU Grace 大非对称平台上验证「idle-CPU floor/空闲 CPU 数」后续方案。
- **review**：核对 `max(llc_weight, 32)` 与 `min_t(u64, y, llc_weight)` 在 `llc_weight` 变化（hotplug/cpuset）及 `llc_weight > 32` 时的边界，确认注释准确表达设计意图。
- **discussion**：在列表上补充大 LLC 非对称系统（Usama Grace）的复现数据与拟议 idle-CPU floor 公式，帮助把剩余回退也收敛。

## 参考链接

- 正式补丁（今天）: https://lore.kernel.org/all/20261130081607.3814336-1-yu.c.chen@intel.com/
- 原 RFC（前序）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- Vincent Guittot R-b/T-b（前序）: https://lore.kernel.org/all/CAKfTPtBexuKgiVWWk2avKzVo2MpH=8BLE3b11nXDvoKqqopgSQ@mail.gmail.com/
- Christian Loehle R-b/T-b（前序）: https://lore.kernel.org/all/20410c3b-3057-4cee-9dd6-5c3f69ac0a27@arm.com/
- James Buck 原 Tested-by 与 CIX P1 数据（前序）: https://lore.kernel.org/all/CY5P221MB0926FCB31B205A45024736C2BD412@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Chen Yu 回复 James（idle-CPU floor 讨论）: https://lore.kernel.org/all/aw0yTWSYRAprFRJF@chenyu-dev/
- Andrea Righi Tested-by/Reviewed-by: https://lore.kernel.org/all/aw0_xCiGwDwtuIyw@gpd4/
- K Prateek Nayak Tested-by 与 Zen4c 数据: https://lore.kernel.org/all/411e9712-b75d-48aa-8018-516760ed8204@amd.com/
- 大 LLC 回归报告（Link/Closes 所指）: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
