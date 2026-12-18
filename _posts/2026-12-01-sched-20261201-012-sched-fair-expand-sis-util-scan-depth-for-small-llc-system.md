---
id: sched-20261201-012
date: '2026-12-01'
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
  review_outcome: Vincent/Christian 给 R-b/T-b 并建议注释说明 32；James 给 T-b；12-01 Li kunyu
    给 T-b 并报告 Hygon 7447v 上 hackbench 退化，作者称 trade-off 并询问 LLC 大小
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 需转正式 PATCH 并补 32 常量注释
  - 需回应 Li kunyu 的 hackbench 退化（确认 LLC 规模与可接受边界）
  - 超大 LLC（72 核 Grace）仍需 idle-CPU floor 方案
  next_action: Chen Yu 补注释、回应 hackbench 退化并重发正式补丁，维护者收取
contribution_opportunities:
- kind: testing
  description: 在小 LLC/大核数机器复测 hackbench 与 schbench/stream，明确退化与 LLC 规模、线程数的关系
- kind: review
  description: 核对虚拟 32 缩放与 llc_weight 变化、nr_idle_scan 上限的边界及注释表达
- kind: discussion
  description: 界定小 LLC 放大扫描与 hackbench 退化的边界条件，推动作者发正式 PATCH v2
generated_at: '2026-12-01T23:59:00+08:00'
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
- sched-20261201（今天）：**新增独立测试数据与 hackbench 退化反馈**——Li kunyu 在 **Hygon 7447v（Model 7，384 logical cores）** 上完成对比测试并给 `Tested-by`：除 **hackbench 明显回退**（G=2/4/8/32 分别为 0.85x/+18.01%、0.90x/+10.95%、0.90x/+11.52%、0.93x/+7.22%，均标 DEGRADED）外，其它基准整体不错：schbench（99th）t=1/32/128 分别改善 22.54%/13.09%/10.90%，stream-100 Copy/Scale 改善 30.34%/18.86%，stream-10 与 unixbench 均为 noise。**Chen Yu 回复称这是 trade-off**（其它 benchmark 受益于 work conservation），并反问该机器一个 LLC 有多少 CPU；同时 Chen Yu 也回复致谢 Andrea Righi 与 K Prateek Nayak 的测试/评审（两封原文未在当日缓存中获取到）。作者上一版「下一版补注释并转正式 PATCH」的待办仍未见新版本发出。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a> 讨论的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。

今日 Li kunyu 在 Hygon 7447v（384 logical cores）上的测试表明，放大扫描深度在带来 schbench/stream-100 等收益的同时，会让 hackbench 在部分线程数上明显退化，体现 work conservation 与扫描/迁移代价之间的 trade-off。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）RFC 补丁（`kernel/sched/fair.c`，单补丁）：把每 LLC 少于 32 CPU 的系统当作 32-CPU 系统来缩放扫描深度，使小系统的 `nr_idle_scan` 被放大（同时不超过实际 `llc_weight`）。效果对照（`nr_idle_scan before -> after`，Load% = `util_sum / (llc_weight * 1024)`）：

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

设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）来扩大小 LLC 的扫描深度；Intel 大 LLC 服务器行为不变。作者此前回复将把「32 的原因」注释写入下一版（小 LLC 扫描便宜，work conservation 优先于限制扫描深度）。

今日无新版本或代码改动；Chen Yu 就 hackbench 退化提出需要确认该机器单个 LLC 的 CPU 数，以便判断放大扫描深度的边界与 trade-off。

## 版本演进与当前进展
*current_version: v1（RFC，2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`）*。当日：

- 2026-11-27：Vincent Guittot 给 `Tested-by` + `Reviewed-by`，并提 nit：值得在 32 附近加一小段注释说明原因；Christian Loehle 给 `Reviewed-by` + `Tested-by`，同意该 nit；James Buck 在 CIX P1（12-CPU LLC，v7.3.5 + 去掉本地 select_idle_capacity workaround）上测试并给 `Tested-by`；Chen Yu 回复采纳，将在下一版添加注释（给出拟用注释文字：「Scanning a small LLC is cheap, so work conservation is preferred over limiting the scan depth. Treat a small LLC as if it had 32 CPUs...」）。
- 2026-12-01（今天）：Li kunyu 在 Hygon 7447v（384 logical cores）上给出完整对比数据并给 `Tested-by`，指出 hackbench 显著退化、其余 benchmark 表现不错；Chen Yu 回复致谢并询问每个 LLC 的 CPU 数，称这是与 work conservation 收益之间的 trade-off；另回复致谢 Andrea Righi 与 K Prateek Nayak 的测试/评审（原文未在缓存中获取到）。正式 PATCH v2（带注释）尚未发出。

## Maintainer 意见与讨论焦点
- **Vincent Guittot（sched/fair 维护者）**：此前 `Tested-by` + `Reviewed-by`，唯一 nit 是为常量 32 补注释说明理由（今日缓存未见新表态）。
- **Christian Loehle（reviewer）**：此前 `Reviewed-by` + `Tested-by`，同意 32 注释的 nit。
- **James Buck（报告者/测试者）**：此前在 CIX P1（12-CPU LLC）确认该补丁修复 llama.cpp 回归，`Tested-by`。
- **Li kunyu（测试者）**：今日在 Hygon 7447v（384 logical cores）上测试并给 `Tested-by`，同时报告 hackbench 在 G=2/4/8/32 上退化 7–18%，其余基准（schbench、stream-100 等）改善或 noise；提醒存在 trade-off。
- **Chen Yu（作者）**：感谢测试与评审；承认 hackbench 退化是「trade-off, considering that other benchmarks benefit from the work conservation on your system」，并反问 Li kunyu 机器上每个 LLC 有多少 CPU，以评估是否与 LLC 规模/扫描范围有关；未撤回补丁。
- **Andrea Righi 与 K Prateek Nayak**：被 Chen Yu 致谢的测试/评审者（其回复原文未在当日缓存中获取到，故具体意见未获取到）。
- 未决/分歧：无 NAK；新增的 hackbench 退化数据使「小 LLC 放大扫描」的收益/代价边界需进一步澄清（尤其该 384 核 Hygon 的 LLC 大小未知），加上原有的 32 常量注释待办。

## 合入评估
*likelihood=high*。该修法直接针对已有多平台复现的回归，数据完整，维护者 Vincent Guittot 及 Christian Loehle 已给 R-b/T-b，独立测试者 James Buck 给 T-b，今日 Li kunyu 亦给 T-b 且多基准改善。*blocking_issues*：① 需要作为正式 PATCH 发出并补 32 的注释；② 需回应 Li kunyu 的 hackbench 退化（确认 LLC 规模、评估是否属可接受 trade-off 或需要限制条件）；③ 超大 LLC（如 72 核 Grace）仍需另外的 idle-CPU floor 方案（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-010-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261127-010</a>）。*next_action*：Chen Yu 补充注释、回应 hackbench 退化并重发正式补丁；维护者收取。

## 效果评估
- **扫描深度对照**（v1 数据）：见上表（LLC=8/12/16 在 10%–84% 负载下扫描数放大到接近满 LLC，85% 及以上仍为 0）。
- **Li kunyu（Hygon 7447v，Model 7，384 logical cores，今日数据）**：
  - hackbench（baseline s/se% → patched s/se%）：G1 0.1824/6.76% → 0.1966/11.27%（0.93x，+7.79%，noise）；G2 0.2688/5.00% → 0.3172/5.08%（0.85x，+18.01%，DEGRADED）；G4 0.3562/6.04% → 0.3952/4.39%（0.90x，+10.95%，DEGRADED）；G8 0.5348/5.42% → 0.5964/3.94%（0.90x，+11.52%，DEGRADED）；G16 0.8840/3.21% → 0.8822/1.35%（1.00x，noise）；G32 1.3798/2.09% → 1.4794/1.80%（0.93x，+7.22%，DEGRADED）；G64 2.4938/0.40% → 2.4184/0.90%（1.03x，-3.02%，IMPROVED）；G128 4.4218/3.06% → 4.3896/2.38%（1.01x，noise）。
  - schbench（99th）：t=1 14.2→11.0（1.29x，-22.54%，IMPROVED）；t=32 93.2→81.0（1.15x，-13.09%，IMPROVED）；t=128 4497.6→4007.2（1.12x，-10.90%，IMPROVED）；其余 t=2/4/8/16/64/256/512 为 noise。
  - stream-10：Copy/Scale/Add/Triad 均标 noise（+2.86%/-4.77%/-4.93%/-5.33%）。
  - stream-100：Copy 151162.38→197024.76 MB/s（1.30x，+30.34%，IMPROVED）；Scale 150290.76→178628.56（1.19x，+18.86%，IMPROVED）；Add/Triad noise。
  - unixbench：cpu=1 1780.2→1807.2（+1.52%，noise）；cpu=384 118601.8→116258.1（-1.98%，noise）。
- **前序数据**：Orange Pi 6 / Radxa O6 回归被修复（定性）；AMD Milan（7.4.0-rc4-sis-patched+，5 runs）redis/mysql 无显著差异，hackbench 变化被作者标 noise；James Buck CIX P1（12-CPU LLC）llama.cpp：v7.3.5 109.2/30.0 → v7.3.5 + patch 121.7/35.8（pp512/tg128 tok/s），与关闭 SIS_UTIL 时接近。

## 我可以参与的点
- **testing**：在其它小 LLC 与多线程数组合（含类似 Hygon 384 核但 LLC 大小明确的大机器）复测 hackbench 与 schbench/stream，确认退化是否与 LLC 规模、线程数超过 LLC CPU 数相关，为 Chen Yu 的 trade-off 判断提供数据。
- **review**：核对虚拟 32 核缩放在 `llc_weight` 变化（hotplug/cpuset）与 `nr_idle_scan` 上限（`min_t(u64, y, llc_weight)`）下的边界，以及注释文字准确表达设计意图。
- **discussion**：在列表回答「如何界定小 LLC 放大扫描 vs hackbench 退化」的边界条件（如是否对超过某 LLC 规模或线程数时限制扫描），并推动作者发正式 PATCH v2。

## 参考链接
- RFC 补丁: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- Vincent Guittot Reviewed/Tested-by: https://lore.kernel.org/all/CAKfTPtBexuKgiVWWk2avKzVo2MpH=8BLE3b11nXDvoKqqopgSQ@mail.gmail.com/
- Christian Loehle Reviewed/Tested-by: https://lore.kernel.org/all/20410c3b-3057-4cee-9dd6-5c3f69ac0a27@arm.com/
- James Buck Tested-by（CIX P1 数据）: https://lore.kernel.org/all/CY5P221MB0926FCB31B205A45024736C2BD412@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Chen Yu 前序回复（采纳注释建议）: https://lore.kernel.org/all/awmSEefDOF89Nbnb@chenyu-dev/
- Li kunyu 今日 Tested-by（Hygon 7447v 数据）: https://lore.kernel.org/all/78925260-13fe-a4e8-4ca5-4112f8565969@open-hieco.net/
- Chen Yu 回应 hackbench 退化（msgid `<aw7QubdZIIhRu/cn@chenyu-dev>`，因 msgid 含斜杠不拼接 lore URL）: 未获取到
- Chen Yu 致谢 Andrea: https://lore.kernel.org/all/aw7K49BeW0GxHo5t@chenyu-dev/
- Chen Yu 致谢 Prateek: https://lore.kernel.org/all/aw7Lg5KYThW4wtWG@chenyu-dev/
