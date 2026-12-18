---
id: sched-20261127-011
date: '2026-11-27'
subject: 'sched/fair: Expand SIS_UTIL scan depth for small LLC system'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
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
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 需转正式 PATCH 并补 32 常量注释
  - 超大 LLC（72 核 Grace）仍需 idle-CPU floor 方案
  next_action: 作者补注释重发正式版，维护者收取
contribution_opportunities:
- kind: testing
  description: 在 Pixel SoC、x86 hybrid、更多 arm64 小 LLC 平台验证扫描深度放大效果与开销
- kind: review
  description: 核对虚拟 32 缩放与 llc_weight 变化、扫描上限的边界
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 6
related_articles: []
tags:
- cfs
- load_balance
- regression
- arm64
title: 'sched/fair: Expand SIS_UTIL scan depth for small LLC system'
layout: article
---

## TL;DR

Chen Yu 发 `[RFC PATCH]` 修小 LLC 系统上 SIS_UTIL 截断扫描导致的回归：系统每 LLC 少于 32 CPU 时按 32-CPU LLC 计算 `nr_idle_scan`（等同放大扫描数），使小 LLC 的扫描深度在中等利用率下不再被过早砍到 0。作者给出 LLC=8/12/16 的扫描数对照、Orange Pi 6 与 Radxa O6 回归被修复、AMD Milan 上 redis/mysql 无明显差异、hackbench/schbench 略有改善；Vincent Guittot 与 Christian Loehle 均给 `Reviewed-by` + `Tested-by`（并提一个加注释说明 32 来源的 nit），James Buck 在 CIX P1（12-CPU LLC）上给出 llama.cpp 测试数据并给 `Tested-by`；作者答复下一版会补注释。

## 背景与问题

SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a> 讨论的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。

## 技术方案

RFC 补丁（`kernel/sched/fair.c`，单补丁）：把每 LLC 少于 32 CPU 的系统当作 32-CPU 系统来缩放扫描深度，使小系统的 `nr_idle_scan` 被放大（同时不超过实际 `llc_weight`）。效果对照（`nr_idle_scan before -> after`，Load% = `util_sum / (llc_weight * 1024)`）：

| Load% | LLC=8 | LLC=12 | LLC=16 |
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

测试结果：

- Orange Pi 6 与 Radxa O6 上回归被修复（作者/报告者确认）；
- Intel 服务器通常每 LLC ≥32 CPU，影响不大；
- AMD 服务器每 CCX 16 CPU，AMD Milan 上 redis/mysql 无显著差异，hackbench/schbench 略有改善（hackbench threads+pipe 基线 6.352/6.225/8.834s 等对比 patched 5.680/5.624/... 约 1.11–1.12x，但作者标注为 noise）。

设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）来扩大小 LLC 的扫描深度；Intel 大 LLC 服务器行为不变。作者在后续回复中说明将把「32 的原因」注释写入下一版（小 LLC 扫描便宜，work conservation 优先于限制扫描深度）。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`）*。当日：

- Vincent Guittot 给 `Tested-by` + `Reviewed-by`，并提 nit：值得在 32 附近加一小段注释说明原因；
- Christian Loehle 给 `Reviewed-by` + `Tested-by`，同意 Vincent 的 nit；
- James Buck 在 CIX P1（8x Cortex-A720 capacities 1024/984/905/866 + 4x Cortex-A520@279，12-CPU LLC，v7.3.5 + 去掉其本地 select_idle_capacity workaround）上测试并给 `Tested-by`；
- Chen Yu 回复采纳，将在下一版添加注释（给出拟用注释文字：「Scanning a small LLC is cheap, so work conservation is preferred over limiting the scan depth. Treat a small LLC as if it had 32 CPUs...」）。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：`Tested-by` + `Reviewed-by`，唯一 nit 是为常量 32 补注释说明理由。
- **Christian Loehle（reviewer）**：`Reviewed-by` + `Tested-by`，同意 Vincent 关于 32 注释的 nit。
- **James Buck（报告者/测试者）**：确认该补丁在 CIX P1 12-CPU LLC 上修复了 llama.cpp 回归，`Tested-by`。
- 无 NAK、无原则分歧；唯一待办是补注释并转正式 PATCH。

## 合入评估

*likelihood=high*。该修法直接针对已有多平台复现的回归，数据完整，两位经验贡献者 R-b/T-b，报告者独立 T-b，维护者 Vincent 参与并测试；仅剩把 RFC 转正式版并补注释。*blocking_issues*：① 需要作为正式 PATCH 发出（加 32 的注释）；② 超大 LLC（如 72 核 Grace）仍需另外的 idle-CPU floor 方案（见 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-010-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261127-010</a>）。*next_action*：Chen Yu 按 nit 补注释并重发正式补丁，维护者收取。

## 效果评估

- **扫描深度对照**：见上表（LLC=8/12/16 在 10%–84% 负载下扫描数放大到接近满 LLC，85% 及以上仍为 0）。
- **Orange Pi 6 / Radxa O6**：作者称回归被此改动修复（定性）。
- **AMD Milan（7.4.0-rc4-sis-patched+，5 runs）**：redis/mysql 无显著差异；hackbench threads+pipe 1G/1FD 6.352/7.57% → 5.680/5.74%（1.12x，标 noise）、1G/2FD 6.225/8.75% → 5.624/7.27%（1.11x，noise）等。
- **James Buck（CIX P1 12-CPU LLC，v7.3.5，llama.cpp Qwen2.5-1.5B Q4_K_M，8 threads，llama-bench pp512 / tg128 tok/s）**：
  - v6.18：123.5 / 36.5
  - v7.3.5：109.2 / 30.0
  - v7.3.5，NO_SIS_UTIL：121.5 / 35.5
  - v7.3.5 + this patch：121.7 / 35.8
  - v7.3.5 + this patch，NO_SIS_UTIL：121.8 / 35.7
  - v7.3.5 + this patch + idle floor：121.6 / 35.8
  - v7.3.5 + this patch + idle floor，NO_SIS_UTIL：121.1 / 35.8
  说明：打补丁后 SIS_UTIL 开/关在噪声内且与 v7.3.5 关 SIS_UTIL 一致；idle-CPU floor follow-up 在该 12-CPU LLC 上没有额外差异（扫描深度已满）。

## 我可以参与的点

- **testing**：在其它小 LLC 非对称平台（Pixel 手机 SoC、Intel hybrid、更多 arm64 big.LITTLE）验证该补丁与 idle-CPU floor follow-up 的延迟/吞吐及扫描开销。
- **review**：核对虚拟 32 核缩放在 `llc_weight` 变化（hotplug/cpuset）与 `nr_idle_scan` 上限（`min_t(u64, y, llc_weight)`）下的边界，以及注释文字准确表达设计意图。
- **testing**：在大 LLC 服务器上确认无行为变化（Intel），并在 AMD Milan 上增加更多 schbench/hackbench 重复次数以区分 1.1x 是噪声还是收益。

## 参考链接

- RFC 补丁: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- Vincent Guittot Reviewed/Tested-by: https://lore.kernel.org/all/CAKfTPtBexuKgiVWWk2avKzVo2MpH=8BLE3b11nXDvoKqqopgSQ@mail.gmail.com/
- Christian Loehle Reviewed/Tested-by: https://lore.kernel.org/all/20410c3b-3057-4cee-9dd6-5c3f69ac0a27@arm.com/
- James Buck Tested-by（CIX P1 数据）: https://lore.kernel.org/all/CY5P221MB0926FCB31B205A45024736C2BD412@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Chen Yu 采纳注释建议: https://lore.kernel.org/all/awmSEefDOF89Nbnb@chenyu-dev/
