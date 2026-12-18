---
id: sched-20261216-020
date: '2026-12-16'
subject: 'sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261216141724.1653121-1-usama.arif@linux.dev>
lore_url: https://lore.kernel.org/all/20261216141724.1653121-1-usama.arif@linux.dev/
authors:
- Usama Arif
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261216141724.1653121-1-usama.arif@linux.dev>
  date: '2026-12-16'
  summary: '!SMT 非对称容量系统上扩展 idle hint 语义，hint 置位时绕过 SIS_UTIL 的 nr_idle_scan 限制，扫描无果清
    hint'
  review_outcome: 刚发出；James Buck 已在 Orange Pi 6 小系统测试并给 Tested-by（无回归无明显收益）；无维护者 review
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched/fair 维护者 review，尤其 72-CPU Grace 上 full scan 的频率/开销
  - 只有 12-CPU Orange Pi 测试且无明显收益，缺少 Grace 生产数据
  - stale hint 风险与全扫描代价需确认
  next_action: 收集 Grace 生产数据并推动维护者评审，按反馈优化或采纳替代限幅方案
contribution_opportunities:
- kind: testing
  description: 在 72-CPU Grace 等大 !SMT 非对称系统测 wakeup 落 idle 比例、延迟与 full scan 频次开销
- kind: review
  description: 核对 update_idle_core 调用频率、has_idle_cpu 与 set_idle_cores(false) stale
    hint 逻辑
- kind: discussion
  description: 比较 idle hint bypass 与按 idle CPU 数量限幅等替代方案
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
related_articles: []
tags:
- cfs
- load_balance
- regression
- arm64
title: 'sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems'
layout: article
---

## TL;DR
Usama Arif 发单补丁修复 `61ea17a63719` 引入的回归：`select_idle_capacity()` 在 SIS_UTIL 将 `nr_idle_scan` 置 0 后直接返回，导致 72-CPU NVIDIA Grace（!SMT、非对称容量）上的生产负载只有 7% wakeup 落到 idle CPU（6.16 为 69%）、p50 延迟接近翻倍。方案是在 !SMT 的非对称容量系统上也维护 `has_idle_cores`（即 idle CPU）hint，hint 置位时绕过 SIS_UTIL 限制，扫描无果则清除 hint 回到 `nr_idle_scan`。补丁已带 Reported-by Arnav Aghav 与 Tested-by James Buck；James 在 Orange Pi 6 上测无回归也无明显收益，72-CPU Grace 开销仍需生产数据；本日无维护者 review。

## 背景与问题
自 commit `61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）起，`select_idle_capacity()` 在 `sd->shared->nr_idle_scan` 为 0 时会不扫描直接返回；SIS_UTIL 在该 domain 平均利用率达到约 85% 时就把 `nr_idle_scan` 置 0，无论 domain 大小。

NVIDIA Grace（72 个 Neoverse V2 core，一个 LLC，无 SMT）有场景踩中：其 CPU 报告容量不全相同，因此 MC domain 标记 `SD_ASYM_CPUCAPACITY_FULL`。某生产负载跑到每 CPU util ~870（含 util_est ~930），`nr_idle_scan` 长期为 0：只有 7% 的 wakeup 落到 idle CPU（6.16 为 69%），p50 请求延迟几乎翻倍；运行时关闭 SIS_UTIL 后几分钟内大部分恢复。

问题在于大 domain 上平均利用率无法反映瞬时是否有 idle CPU：机器约 92% 忙，但 72 个 CPU 中任一时刻仍有若干 idle，即使扫描被截断每秒仍有约 33K 次进入 idle。SMT 系统上该 commit 不会截断寻找 idle core 的扫描，但 !SMT 系统因 `update_idle_core()` 只在 SMT active 时维护 hint 而缺少对应机制。

## 技术方案
两个文件的改动（kernel/sched/fair.c +16/−2，kernel/sched/sched.h +20/−8）：
1. `update_idle_core()` 从只判断 `sched_smt_active()` 扩展为 `if (sched_smt_active() || sched_asym_cpucap_active()) __update_idle_core(rq);`，把定义移到 `sched_asym_cpucap_active()` 之后；这样在没有 SMT 的非对称容量系统上，一个 CPU 就是一个 core，hint 代表「有 idle CPU」。
2. `select_idle_capacity()` 中新增 `bool has_idle_cpu = !sched_smt_active() && test_idle_cores(target);`；把 SIS_UTIL 限制分支条件改为 `if (sched_feat(SIS_UTIL) && sd->shared && !has_idle_cpu)`，即在 hint 置位时忽略 `nr_idle_scan`（包括其提前返回为 0 的分支），继续扫描。
3. 扫描结束若 `has_idle_cpu && best_cpu < 0`（没找到 idle CPU），调用 `set_idle_cores(target, false)` 清除 hint，从而真正过载的 domain 仍回到 SIS_UTIL 限制；下次有 CPU 进入 idle 时 hint 再被置起。
SMT 与对称系统行为不变。!SMT 非对称系统的额外代价等同于 SMT 系统已有的 `has_idle_cores` 开销：idle entry 读一次 shared hint、hint 为 clear 时写一次、每次 hint 过期时做一次完整扫描。

## 版本演进与当前进展
*current_version: v1（2026-12-16，<20261216141724.1653121-1-usama.arif@linux.dev>）*。

- v1 单补丁刚发出，带 `Fixes: 61ea17a63719`、`Reported-by: Arnav Aghav <aghav@meta.com>`、`Tested-by: James Buck <jbuck2005.linux@outlook.com>`；本日另有一封 Usama 感谢 James 测试的回帖，表示会把 Tested-by 加入补丁。
- 尚无 v2 或维护者 review。

## Maintainer 意见与讨论焦点
- 本日缓存无 sched/fair 维护者（Peter/Vincent 等）对本补丁的明确回复；Chen Yu 在早前讨论中提出的顾虑（!SMT 大系统上 idle CPU 不如 idle core 稀缺，hint 可能让 72-CPU 系统频繁全扫描）在作者补丁说明中被正面回应：cost 等同 SMT has_idle_cores，且扫描无果会清 hint 回到 `nr_idle_scan`，但 72-CPU 的实际成本仍需数据。
- **James Buck（测试者）**：在小规模 !SMT 非对称 Orange Pi 6 上测试无回归也无明显收益，明确 12 CPU 全扫描便宜、不能代表 72-CPU Grace；本日已给 Tested-by。
- 无 NAK；主要未决是 Grace 生产数据与维护者 review。

## 合入评估
*likelihood=medium*。回归明确（Fixes 61ea17a63719）、方案局部、已有小系统 Tested-by，但缺大系统数据与维护者 review。*blocking_issues*：① 需要 sched/fair 维护者 review，尤其 72-CPU Grace 上 full scan 的频率/开销；② 目前 12-CPU Orange Pi 测试无收益数据，缺少 Grace 生产数字；③ stale hint 风险需确认（全扫描频率与代价）。*next_action*：收集 Grace 生产数据并推动维护者评审；作者可按反馈优化（例如 Chen Yu 早前提过的 idle 数量限幅方案）。

## 效果评估
- **作者给出的 Grace 生产数据**：72 Neoverse V2 cores、单 LLC、无 SMT，~92% 忙、每 CPU util ~870（util_est ~930）；只 7% wakeup 落到 idle CPU（6.16 为 69%），p50 请求延迟接近翻倍；运行时关闭 SIS_UTIL 可在几分钟内恢复大部分；每秒约 33K 次进入 idle。
- **James Buck（Orange Pi 6 / CIX P1，12 CPU 单 LLC，无 SMT，A720+A520 非对称）**：基线 7.3.8 + Chen Yu small-LLC 补丁，A-B-A 对照，SIS_UTIL 开启。
  - 模块重链（make -j6，schedutil）：base 20 runs mean 341.1s sd 3.1；+RFC 20 runs mean 340.4s sd 3.9（-0.2%，噪声）；重复 base 5 runs mean 338.2s sd 3.3。
  - 混合负载（module relink + Vulkan + stress-ng vm + NPU，performance governor）：base 12 runs 399.8s sd 1.0；+RFC 12 runs 399.0s sd 1.1（-0.2%）。
  - llama.cpp (Qwen2.5 1.5B Q4_K_M, 8 threads) pp512/tg128 与 base 相近；3.5 小时无 warning/RCU stall/lockup。
  - 结论：小 !SMT 非对称系统无回归也无明显收益；12 CPU 全扫描便宜，不能说明 72-CPU Grace 的成本。

## 我可以参与的点
- **testing**：在 72-CPU NVIDIA Grace 或类似大规模 !SMT 非对称系统上测 wakeup 落 idle CPU 比例、p50/p99 延迟以及 full scan 频次/CPU 开销，把生产数据回帖。
- **review**：核对 `update_idle_core()` 在 asym_cpucap 下的调用频率、`has_idle_cpu` 与 `set_idle_cores(false)` 的 stale hint 逻辑及热路径成本。
- **discussion**：与 Chen Yu 早前提出的「按 idle CPU 数量给更低扫描限幅」替代方案比较，帮助维护者选型。

## 参考链接
- 补丁: https://lore.kernel.org/all/20261216141724.1653121-1-usama.arif@linux.dev/
- James Buck 测试回复: https://lore.kernel.org/all/CY5P221MB09263ACC71FC8514EDCD0243BD542@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Usama Arif 致谢并加入 Tested-by: https://lore.kernel.org/all/20261216135823.1065050-1-usama.arif@linux.dev/
