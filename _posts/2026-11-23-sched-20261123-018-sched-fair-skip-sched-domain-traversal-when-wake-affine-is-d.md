---
id: sched-20261123-018
date: '2026-11-23'
subject: 'sched/fair: Skip sched-domain traversal when wake affine is disabled'
subsystem: sched
type: fix
status: under_review
severity: none
thread_root_msgid: <20261109120522.1704752-2-srikar@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261109120522.1704752-2-srikar@linux.ibm.com/
authors:
- Srikar Dronamraju
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261109120522.1704752-2-srikar@linux.ibm.com>
  date: '2026-11-09'
  summary: want_affine==false 的 wakeup 跳过 sched-domain 遍历
  review_outcome: Kayra 给出跨域慢路径反例，作者澄清 WF_TTWU 语义；11-23 0day 报 autonuma -23.8%
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Kayra 的跨域慢路径反例未获改补丁回应
  - 无维护者表态确认
  - 0day 数据基于 v7.3 且为单一基准单次迭代
  next_action: 作者回应 Kayra 反例并争取维护者评审，必要时改版
contribution_opportunities:
- kind: testing
  description: 在 wake_wide 高频负载与不同拓扑、最新 tip 上复测收益与无回退
- kind: review
  description: 验证 Kayra 跨域反例下补丁是否改变慢路径行为
- kind: discussion
  description: 分析 autonuma system_time -42.8% 来源，帮助评估优化价值
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261109-010
- sched-20261110-012
tags:
- cfs
- load_balance
- affinity
- perf
title: 'sched/fair: Skip sched-domain traversal when wake affine is disabled'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-010-sched-fair-skip-sched-domain-traversal-when-wake-affine-i.html">sched-20261109-010</a>：Srikar Dronamraju 发单补丁：`select_task_rq_fair()` 中 when `want_affine == false`（`wake_wide()` 返回 true 或醒来的 CPU 不在任务允许 mask 内）的 TTWU wakeup 本已走快路径，但仍会进入 sched-domain 遍历随即 break——把这类 wakeup 直接跳入既有快路径，省掉无谓的 sd 遍历。Kayra Cizmeci 回帖指出 `SD_BALANCE_WAKE` 实际根本没被设置，并给出一个更直接的替代改法。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-012-sched-fair-skip-sched-domain-traversal-when-wake-affine-is-d.html">sched-20261110-012</a>：**Kayra 深化质疑**——构造反例（prev_cpu 落在第一个域、该域设 `SD_WAKE_AFFINE|SD_BALANCE_FORK` 而下一域只设 `SD_WAKE_AFFINE` 时，补丁会把 sd 置 NULL 直接返回 new_cpu，而旧代码会进入该域的慢路径）；作者认可「fair point」并解释代码用 `WF_TTWU` 代指 SD_BALANCE_WAKE（`WF_TTWU=0x08`），主张快/慢路径由 WF_* 决定、补丁不改变语义。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-018-sched-fair-skip-sched-domain-traversal-when-wake-affine-is-d.html">sched-20261123-018</a>（今天）：**kernel test robot 报告补丁带来 23.8% 改善**——在 Intel 0day 的 `autonuma-benchmark`（`numa01_THREAD_ALLOC`，x86_64-rhel-9.4，Sapphire Rapids 224 threads 2 sockets，base v7.3）上，patch `d9f685e0573ed835e37d8053690c646cff017954`（`[PATCH] sched/fair: Skip sched-domain traversal when wake affine is disabled`）使 `autonuma-benchmark.numa02.seconds` 从 8.24 降到 6.28（**-23.8%**）、minor_page_faults -17.1%、system_time -42.8%。Kayra 此前提出的语义/HF_FORK 慢路径反例仍未获作者改补丁回应，也仍无维护者表态；这份正向 benchmark 为优化价值提供首个外部数据。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-010-sched-fair-skip-sched-domain-traversal-when-wake-affine-i.html">sched-20261109-010</a> / <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-012-sched-fair-skip-sched-domain-traversal-when-wake-affine-is-d.html">sched-20261110-012</a>）`select_task_rq_fair()` 里，`wake_wide()` 返回 true、或醒来的 CPU 不在任务 allowed CPU mask 内的 TTWU wakeup，`want_affine` 被置 false；这类 wakeup 不做 wake-affine 放置，现有代码已把它当快路径（在找到 SD_BALANCE_WAKE 域之前就退出 sched-domain 遍历，落回 `select_idle_sibling()`）。但即便如此，`select_task_rq_fair()` 仍会进入 sched-domain 遍历然后几乎立刻 break，属不必要的开销。Kayra 的反例则质疑「跳过遍历」是否会改变 WF_FORK/WF_EXEC 的慢路径行为——若 prev_cpu 的第一域只设 `SD_BALANCE_FORK`、第二域才设 `SD_WAKE_AFFINE`，补丁可能把本该走慢路径的 wakeup 也快路径化。

## 技术方案

补丁做四点清理（`kernel/sched/fair.c`，9 行 +5/-4）：把 `want_affine` 移进使用它的 WF_TTWU 块；`want_affine == false` 时完全跳过 sched-domain 遍历；从 `SD_WAKE_AFFINE` 检查里删掉冗余的 `want_affine` 判断；删除对应的 `!want_affine` 循环终止逻辑。作者主张行为上保持既有放置语义不变。

Kayra 的评审意见：`SD_BALANCE_WAKE` 在代码里根本没被设置，所以「定位 SD_BALANCE_WAKE 域」的既有注释/逻辑本就不成立；若要做这件事，不如在 WF_TTWU 块里 `if (!want_affine) return select_idle_sibling(p, prev_cpu, new_cpu);`——但这会改变 WF_FORK/WF_TTWU 的 behavior（旧代码 WF_FORK=1、WF_TTWU=0 时跳过第一个 if 块再在 find domain 后走慢路径；新代码则直接返回 `select_idle_sibling()`）。作者以 `WF_TTWU=0x08 /* maps to SD_BALANCE_WAKE */` 回应，主张快路径判定由 WF_* 决定、补丁不改变语义；今日 KTR 的基准测试则对优化收益给出正向数据（numa01_THREAD_ALLOC 场景）。

## 版本演进与当前进展

*current_version: v1（2026-11-09，`<20261109120522.1704752-2-srikar@linux.ibm.com>`）*。无新版本；今日（11-23）kernel test robot 在 0day 上测试该补丁（applied on base v7.3，commit `d9f685e0573ed835e37d8053690c646cff017954`）并报告 autonuma-benchmark 改善。此前 Kayra 的反例与语义澄清仍未有维护者结论。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：此前连续两日指出 `SD_BALANCE_WAKE` 未设置的前提问题，并给出跨域慢路径反例，要求作者澄清跳遍历是否改变 WF_FORK/WF_EXEC 慢路径行为；今日缓存无其新回复。
- **Srikar Dronamraju（作者）**：认可 Kayra 的「fair point」，用 `WF_TTWU==SD_BALANCE_WAKE` 宏定义辩护，主张快路径判定由 WF_* 决定。是否据此改补丁或补说明仍未明确。
- **kernel test robot（0day，非维护者）**：给出正向 benchmark（autonuma-benchmark numa02.seconds -23.8% 等），但测试 base 为 v7.3 + 单独补丁，非 tip/主线，且只覆盖单一 benchmark/平台。
- 仍无调度维护者（Peter/Vincent）表态；分歧集中在语义是否守恒，优化价值目前只有 0day 单点正向数据。

## 合入评估

*likelihood=medium*。优化动机获得首个外部正向 benchmark 支持（autonuma -23.8%、system_time -42.8%），但 Kayra 的跨域慢路径反例仍未通过改补丁/清晰说明关闭，且无维护者背书；此外 0day 测试基于 v7.3 而非当前 tip，需要复核适用性。*blocking_issues*：① Kayra 的跨域慢路径反例未获作者用改补丁方式回应；② 无维护者表态确认优化价值与语义安全；③ 需在其它 wake_wide 负载（fork/短任务）上确认无回退。*next_action*：作者正面回应 Kayra 反例（明确 WF_TTWU/WF_FORK/WF_EXEC 下跳过遍历的行为不变）并争取维护者评审，必要时改版。

## 效果评估

今日 0day 数据（base v7.3 → v7.3 + patch `d9f685e0573ed835e37d8053690c646cff017954`；`autonuma-benchmark`，test `numa01_THREAD_ALLOC`，iterations 1x，config x86_64-rhel-9.4，gcc-14，cpufreq_governor=performance，Sapphire Rapids 224 threads 2 sockets）：

- `autonuma-benchmark.numa02.seconds`：8.24 → 6.28 ±17%（**-23.8%**）
- `autonuma-benchmark.time.minor_page_faults`：1115596 ±4% → 924791 ±6%（-17.1%）
- `autonuma-benchmark.time.percent_of_cpu_this_job_got`：20753 → 20388（-1.8%）
- `autonuma-benchmark.time.system_time`：1387 ±7% → 794.05 ±33%（-42.8%）

此前（2026-11-09/10）无任何 benchmark 数据；今日结果为单一基准、单一平台、单次迭代（1x），尚有 ±17%~±33% 波动，属初步正向信号。

## 我可以参与的点

- **testing**：在 wake_wide 高频的负载（fork/exec、hackbench、短任务 wakeup）与不同拓扑（非对称容量、多 NUMA node）复测该补丁，确认优化收益与无回退；在最新 tip 上复测而非 v7.3 base。
- **review**：验证 Kayra 构造的反例（第一个域只 SD_BALANCE_FORK、下一域才 SD_WAKE_AFFINE）下补丁是否真的改变慢路径行为——这是当前唯一未决的正确性问题。
- **discussion**：分析 autonuma 场景 system_time -42.8% 的来源（是否确为省掉 sd 遍历），帮助维护者判断优化价值。

## 参考链接

- lore thread（原补丁）: https://lore.kernel.org/all/20261109120522.1704752-2-srikar@linux.ibm.com/
- 0day autonuma 改善报告: https://lore.kernel.org/all/202611230828.f45dac3e-lkp@intel.com/
- Kayra 的跨域反例: https://lore.kernel.org/all/avH3rQ4W6d4jfny2@scheduler.schedules/
