---
id: sched-20261127-010
date: '2026-11-27'
subject: '[REGRESSION] sched/fair: SIS_UTIL limit in select_idle_capacity() leaves
  busy tasks on little CPUs while big CPUs are idle'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM>
lore_url: https://lore.kernel.org/all/awlJ2Fp94knZQDxS@chenyu-dev/
authors: []
maintainers_involved:
- Vincent Guittot
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - max(llc_weight, 32) 正式补丁与 AMD 数据尚未发出
  - Grace 超大 LLC 的 idle-CPU floor/cluster 方案仍为草拟 diff
  - 是否先用 revert 保底未定
  next_action: Chen Yu 发出正式补丁与 AMD 数据；维护者评审并决定 revert vs 修正方案
contribution_opportunities:
- kind: testing
  description: 在 72 核 LLC 与 12 核 LLC 等平台复测 idle-CPU floor 方案的延迟/扫描开销
- kind: review
  description: 审阅 nr_idle 统计与 SIS_UTIL_IDLE_MIN 阈值的边界
- kind: discussion
  description: 就 max(llc_weight,32)、idle floor、idle_cores 扩展与 revert 保底给出取舍
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 2
related_articles:
- sched-20261113-001
- sched-20261124-018
- sched-20261125-008
tags:
- cfs
- load_balance
- regression
- arm64
title: '[REGRESSION] sched/fair: SIS_UTIL limit in select_idle_capacity() leaves busy
  tasks on little CPUs while big CPUs are idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>：Usama Arif 提交 revert 补丁，回退 `61ea17a63719`（给 `select_idle_capacity()` 套用 SIS_UTIL 扫描预算）：该提交在非对称路径下因零扫描预算而跳过 allowed domain 的全量搜索，导致唤醒型延迟敏感负载的分钟级 p50 延迟从 129ms 恶化到 223ms。补丁带完整 benchmark 数据与 `Fixes:` 标签，并 Cc stable，属于明确的回归修复，但当日尚未有维护者表态。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a>：**第二份回归报告出现，维护者倾向 revert**——James Buck 在 Orange Pi 6（CIX CD8180 "Sky1"，12 核 big.LITTLE arm64）上报告同一个 commit 使 CPU-bound 多线程负载慢 12-19%：worker util 约 850-1018 超过所有 capacity 的 fitting 余量后，`select_idle_capacity()` 的 `nr_idle_scan` 预算（约 6）让扫描在到达 idle big CPU 前就停止，线程被放到 idle little CPU；llama.cpp 8 线程 pp512/tg128 从 123.5/36.5（6.18.64）降到 109.0/29.5（7.3.5），`NO_SIS_UTIL` 或作者附的局部 patch 可恢复到 122.1/35.9 与 121.7/35.7。Andrea Righi 综合两份报告后表示「reverting the commit seems the safest thing to do for now」并征询 Prateek/Vincent；Vincent Guittot 在 radxa O6 上复现同样现象（7.4-rc4+tip 124.4 vs NO_SIS_UTIL 136.3），并疑惑为何 newly_idle/periodic load balance 未更早把任务拉到 mid/big 核（约 15-20ms 才迁移）。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>：回归线程继续发酵——Christian Loehle 在 Pixel 6（无 CLS）复现同样问题、主要影响 CPU7，并确认 James 的补丁恢复良好行为；K Prateek Nayak 提议把 `{set,test}_idle_cores()` 扩展到 !SMT 作为是否跳过 SIS_UTIL 的门控；Vincent Guittot 指出 SIS_UTIL 对每 LLC 核心数少的系统不公平（12 核 LLC 在平均利用率 839 就跳过扫描，而 64/更大 LLC 同样利用率仍扫 5/10 个 CPU）；Chen Yu 给出把 `llc_weight` 下限放大到 32 的草拟 diff，Vincent 实测在其 radxa O6 上恢复 `nr_idle_scan` 满值并确认修复回归（llc<32 核、平均利用率 <~550 时）。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-010-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261127-010</a>（今天）：**Chen Yu 明确下一步发正式补丁**（主要带 AMD server 数据，因为他只有 Intel 服务器和一台 AMD 服务器，且该 patch 对 AMD 影响可能更大）；同时指出对 Usama 的 72-CPU NVIDIA Grace arm64 服务器，`<=32 CPUs per LLC` 的修法覆盖不到，受 Andrea 启发提出把「idle CPU 数量」与 SIS_UTIL 结合来决定搜索深度（idle CPU 越多越应该多扫描），给出以 `SIS_UTIL_IDLE_MIN 2` 为门槛、`y = max(y, nr_idle)` 的草拟 diff；并考虑把 `has_idle_cores` 的计算扩展到 cluster 级，让全空闲 cluster 忽略 SIS_UTIL hint。Vincent Guittot 回复「This is worth being tried, in particular for system with high number of CPUs per LLC」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>）`61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）把 SIS_UTIL 的扫描预算套用到 `select_idle_capacity()`。`select_idle_sibling()` 会先看 target、previous、recently used CPU；若都没选中，非对称路径调用 `select_idle_capacity()` 搜索 allowed domain。但启用 SIS_UTIL 后，扫描预算为 0 时它在搜索之前就返回 -1，调用方随即返回所选 target，即使 domain 里还有未检查的 idle 且适配任务的 CPU。扫描预算由聚合 CFS utilization 推导，任务唤醒时高聚合 utilization 可与 idle CPU 并存。

在 72 核 NVIDIA Grace arm64 服务器上，reference 与受影响内核都观测到零扫描 hint，reference 忽略 hint 仍搜索 domain，受影响内核直接返回；延迟敏感的唤醒密集型生产负载分钟级 p50 延迟 reference 129ms、受影响 223ms。James 的 Orange Pi 6 场景则是预算非零但太短：任务 util 约 850-1018，超过任一 capacity 的 fitting 余量，`select_idle_capacity()` 只能返回扫描到的最佳 idle CPU，8/12 CPU busy 时 `nr_idle_scan` 约 6，从 target 起只看到 little CPU，idle big CPU 从未被检查。小 LLC 系统在中等平均利用率下就完全跳过扫描（12 核 LLC 平均每 CPU 利用率 >839 即跳过；Pixel 6 亦中招）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）原 revert 方案：直接回退 `61ea17a63719`，恢复对 allowed domain 的搜索，同时保留 capacity、uclamp 与 SMT 选择规则及其早退逻辑。副作用是 domain 中无合适 idle CPU 时可能再次需要全量扫描，扫描 CPU 成本可能回升。

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>）James 的试验 patch 仅移除 `select_idle_capacity()` 的 `nr` 限制；K Prateek Nayak 提议把 `{set,test}_idle_cores()` 扩展到 !SMT 作门控；Chen Yu 草拟 `y *= max(llc_weight, 32); do_div(y, SCHED_CAPACITY_SCALE); y = min_t(u64, y, llc_weight);` 让小 LLC 按虚拟 32 核放大扫描数（该方案同日已作为独立 RFC `[RFC PATCH] sched/fair: Expand SIS_UTIL scan depth for small LLC system` 发出，把每 LLC 少于 32 CPU 的系统按 32-CPU LLC 缩放扫描深度，并附 LLC=8/12/16 对照与 CIX P1 测试数据）。

**今日 Chen Yu 提出的新草拟 diff（idle CPU 数量作为扫描深度下限）**：

```c
+#define SIS_UTIL_IDLE_MIN	2
+
 static void update_idle_cpu_scan(struct lb_env *env,
-				 unsigned long sum_util)
+				 unsigned long sum_util,
+				 unsigned int nr_idle)
 ...
 	y *= max(llc_weight, 32);
 	do_div(y, SCHED_CAPACITY_SCALE);
 	y = min_t(u64, y, llc_weight);
+
+	if (nr_idle > SIS_UTIL_IDLE_MIN)
+		y = max_t(u64, y, nr_idle);
```

并在 `update_sd_lb_stats()` 中统计 `nr_idle` 传入。作者的设计说明：

- 受 Andrea 启发：idle CPU 越多，越应该多扫描；固定下限 3/4 可能不足以恢复 72 核 LLC 的 Grace 性能，因此直接用本 LLC 的 idle CPU 数量作为下限；
- 可视为 `has_idle_cores` 向非 SMT 系统的扩展，但不同于 `has_idle_cores` 完全忽略 SIS_UTIL hint，idle CPU 数量只作为扫描深度下限，一般情况下仍尊重 SIS_UTIL hint（避免破坏其它平台/负载）；
- 若系统支持 cluster domain，还可把 `has_idle_cores` 计算扩展到 cluster 级，使全空闲 cluster 让唤醒路径忽略 SIS_UTIL hint，以改善 work conservation。

## 版本演进与当前进展

*current_version: null（讨论线程 + 内嵌草拟 diff，无正式版本化补丁）*。今日共 2 封邮件：

- Chen Yu 回复 Vincent/James 的测试致谢，表示将把 `<=32 CPUs per LLC` 的修法作为正式补丁发出，并补 AMD server 测试数据；针对 Grace 72-CPU LLC 提出 idle-CPU 下限方案与 cluster 级 idle core 门控思路；
- Vincent Guittot 回复该思路「This is worth being tried, in particular for system with high number of CPUs per LLC」，未提反对。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：对以 idle CPU 数量作为扫描深度下限的扩展表示值得一试，特别是每 LLC 核心数很高的系统；同时此前提到的顾虑仍是扫描成本与对称/非对称平台的统一策略。
- **Chen Yu（作者）**：计划先发 `max(llc_weight, 32)` 的正式补丁并附 AMD 数据；对 72 核 LLC 提出 idle-CPU floor 方案，并考虑 `has_idle_cores` 向 cluster 级扩展。
- **James Buck（报告者）**：此前已在 Orange Pi 6 / radxa O6 验证修法可恢复性能。
- 无 NAK；争议点在于「revert 保底」与「修 SIS_UTIL 预算/下限」两条路线尚未由 Peter/Ingo 定论，以及 idle-CPU floor 是否会在高利用率对称系统引入过多扫描。

## 合入评估

*likelihood=medium*。回归已在多平台复现且维护者认可修正方向，但正式修复补丁尚未发出（作者称即将发布），且针对 Grace 72 核 LLC 的方案仍需收敛为 patch 并验证扫描开销。*blocking_issues*：① `max(llc_weight, 32)` 正式补丁与 AMD 数据尚未发出；② Grace 等超大 LLC 的 idle-CPU floor/cluster 级方案仍为草拟 diff；③ 尚未决定是否先用 Usama 的 revert 保底。*next_action*：Chen Yu 发出正式补丁与 AMD 数据；维护者（Peter/Vincent/Ingo）评审并决定 revert 与修正方案的取舍。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）72 核 Grace arm64：分钟级 p50 延迟 129ms → 223ms（+72.9%）；关闭 SIS_UTIL 后 worker 主线程聚合非自愿上下文切换率 71.6k/s → 13.3k/s，重新开启回到 73.7k/s；每请求内核 CPU 时间 -10.9%。

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a>）Orange Pi 6（llama.cpp 8 线程 pp512 / tg128 tokens/s）：6.18.64 123.5 / 36.5；7.3.5 109.0 / 29.5；7.3.5 `NO_SIS_UTIL` 122.1 / 35.9；7.3.5 + 移除 select_idle_capacity 限制的试验 patch 121.7 / 35.7。Vincent 在 radxa O6 + 7.4-rc4 + tip：124.4（带 SIS_UTIL）vs 136.3（`NO_SIS_UTIL`）。

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a>）Vincent 实测 `max(llc_weight, 32)` 在 radxa O6 上恢复 `nr_idle_scan` 满值（llc < 32 CPU、平均每 CPU 利用率 <~550 时）。今日无新量化数据；Chen Yu 表示 AMD 数据将随正式补丁提交。

## 我可以参与的点

- **testing**：在 72 核级 LLC（如 Grace）、12 核 LLC（Orange Pi 6/CIX P1）与常规大 LLC 服务器上复测 idle-CPU floor 草拟方案，量化唤醒延迟/吞吐与扫描 CPU 开销。
- **review**：审阅 `update_idle_cpu_scan()` 新签名与 `update_sd_lb_stats()` 中 `nr_idle` 统计的正确性（是否包含 misfit/idle 定义一致），以及 `SIS_UTIL_IDLE_MIN` 阈值选择的边界。
- **discussion**：就 `max(llc_weight, 32)`、idle-CPU floor、`has_idle_cores` 扩展到 !SMT/cluster 三条路线与 revert 保底策略给出取舍意见。

## 参考链接

- 回归线程 root: https://lore.kernel.org/all/CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Chen Yu 今日回复（idle-CPU floor 草拟 diff）: https://lore.kernel.org/all/awlJ2Fp94knZQDxS@chenyu-dev/
- Vincent Guittot 回复: https://lore.kernel.org/all/CAKfTPtAqP_U7MuX4ZsX+6uccdCPNSQ9hqBTX9MegF1hft2KUuQ@mail.gmail.com/
- Usama 的 revert 补丁: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
- 同日 RFC（Expand SIS_UTIL scan depth）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
