---
id: sched-20261209-005
date: '2026-12-09'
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
current_version: v1
patch_series:
- version: v1
  msgid: <20261127094038.3422499-1-yu.c.chen@intel.com>
  date: '2026-11-27'
  summary: 将每 LLC 少于 32 CPU 的系统按 32-CPU LLC 缩放 nr_idle_scan，放大小 LLC 扫描深度；11-30 正式版补注释、Fixes、Reported-by、Closes
  review_outcome: Vincent/Christian/Andrea/K Prateek/James/Li kunyu 等多方 T-b/R-b 与数据；12-07
    tip-bot 合入 tip/sched/urgent（c8d7d8951baa）；12-09 Chen Yu 回复 Usama idle-hint RFC，条件性
    endorse
upstream_commit: c8d7d8951baad1e88a285148ced25a6173a70c00
fixes_commit: 61ea17a63719
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 主补丁跟踪进主线；Usama idle-hint bypass follow-up 需补 Grace 多负载数据并评估 72-CPU
    全量扫描常驻风险
contribution_opportunities:
- kind: testing
  description: 在 72 核/更大 !SMT asym 机器运行非 work-conservative 负载，量化 idle-hint bypass
    全量扫描开销与 p50/p99 延迟
- kind: review
  description: 审阅 update_idle_core() 扩展到 sched_asym_cpucap_active() 后 has_idle_cores
    语义与 select_idle_capacity() 闭环
- kind: discussion
  description: 比较 idle hint bypass 与按 idle CPU 数量限制扫描深度两方案，推动可量化边界条件
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-011
- sched-20261130-012
- sched-20261201-012
- sched-20261202-006
- sched-20261207-006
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
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>：**补丁已由 tip-bot2 合入 `tip/sched/urgent`**——commit `c8d7d8951baad1e88a285148ced25a6173a70c00`（Author Chen Yu，Committer Peter Zijlstra），标记 `Fixes: 61ea17a63719 ("sched/fair: Add SIS_UTIL support to select_idle_capacity()")`、`Reported-by: James Buck`、`Suggested-by/Reviewed-by/Tested-by: Vincent Guittot`、`Tested-by: James Buck`，`Closes` CIX P1 报告线程；commit message 复述 LLC=8/12/16 扫描深度对照与 Orange Pi 6/Radxa O6、Milan 结果。
- sched-20261209（今天）：**Chen Yu 回复 Usama Arif 的 idle-hint bypass RFC**（同 subject 线程）——认为补丁方向 OK，影响小且只限 `!SMT && ASYM CPUs`；提出一个顾虑：SMT 系统上 idle core 是宝贵资源，而 !SMT 大服务器（如 72-CPU Grace）上 idle CPU 没那么有吸引力，一旦找到 idle CPU 就放开全量扫描，可能因 CPU 越多 `has_idle_cores` 越容易为真而让全量扫描几乎总发生；不过对 work-conservative 负载来说跳过 SIS_UTIL 的策略是 OK 的。Chen Yu 表示自己原本考虑「按 idle CPU 数量给更低扫描上限」更灵活，但只要 Usama 的 patch 在 Grace 上其它负载没回退，**他会 endorse 该提案**，因为 61ea17a63719 最初就是为 SMT && asymmetric 系统（Vera Rubin 等）引入的。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261201-012</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>：SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

  在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（即此前报告的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。背景中还包含两类扩展讨论：Li kunyu 澄清其平台共享 L3（LLC）含 8 物理核/16 逻辑 CPU（SMT-2），说明 LLC 计数口径；Usama Arif 把问题扩展到 72 核 NVIDIA Grace（单 LLC、无 SMT、各 CPU 容量不一致），指出在超大 LLC 上平均利用率无法反映瞬时 idle CPU（~92% busy 但 72 CPU 中总有若干 idle、每秒进入 idle 33K 次），并提出独立的 idle hint bypass RFC（未包含在合入的补丁中）。
- sched-20261209（今天）：Chen Yu 的讨论背景是 Usama 的 RFC 在 `!SMT` asym-capacity 系统上把 `has_idle_cores`/idle hint 推广为「有 idle CPU」并按此跳过 `nr_idle_scan`。Chen Yu 指出该策略在 !SMT 大机器上的潜在代价与 SMT 系统不同：SMT 上 idle core 意味着两个兄弟都 idle，很珍贵，SIS 会尽力找；而 !SMT 大服务器上单个 idle CPU 的吸引力没那么大，72 核系统上 CPU 越多越容易 `has_idle_cores` 为真，从而「找到 idle CPU 就跳过 SIS_UTIL」可能让全量扫描几乎一直发生。他也回顾此前自己的替代思路（考虑 idle CPU 数量来给更低扫描上限）更灵活，但认可对 work-conservative 负载跳过 SIS_UTIL 是合理的，并把「Grace 上其它负载不回退」作为 endorse 条件。

## 技术方案

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261130-012</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-012-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261201-012</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>：最终合入补丁（`kernel/sched/fair.c`，单补丁）把每 LLC 少于 32 CPU 的系统当作 32-CPU 系统来缩放扫描深度，使小系统的 `nr_idle_scan` 被放大（同时不超过实际 `llc_weight`）。commit message 给出的效果对照（`nr_idle_scan before -> after`，Load% = `util_sum / (llc_weight * 1024)`）：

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

  设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）扩大小 LLC 扫描深度；Intel 大 LLC 服务器行为不变。最终版补上 `Fixes: 61ea17a63719`、`Reported-by: James Buck`、`Closes:` 报告线程、常量 32 注释，并保留 Vincent Guittot 的 `Suggested-by/Reviewed-by/Tested-by` 与 James Buck `Tested-by`。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a> 中提出的独立 follow-up RFC（Usama Arif，untested in production）：`sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems`（`kernel/sched/fair.c` + `kernel/sched/sched.h`，+26/-10）——`update_idle_core()` 从「仅 `sched_smt_active()` 维护 `__update_idle_core()`」改为「`sched_smt_active() || sched_asym_cpucap_active()` 时维护」；`select_idle_capacity()` 增加 `bool has_idle_cpu = !sched_smt_active() && test_idle_cores(target);`，只在 `sched_feat(SIS_UTIL) && sd->shared && !has_idle_cpu` 时用 `nr_idle_scan` 限制（含 `nr_idle_scan==0` 的 early return）；扫描未找到 idle 时 `set_idle_cores(target, false)` 让真正 overloaded 的 domain 恢复 SIS_UTIL 限制。SMT 与对称系统不变。
- sched-20261209（今天）：无新代码版本。Chen Yu 对上述 Usama follow-up 的评审意见：方向 OK、影响限于 `!SMT && ASYM CPUs`；提示「全量扫描触发概率随 CPU 数增长」的边界风险，建议关注 Grace 上其它 workload；提到自己先前设想的替代是「按 idle CPU 数量给更低的扫描上限」（引用 `awlJ2Fp94knZQDxS@chenyu-dev`），认为更灵活；若 Grace 上其它负载表现 OK 则 endorse Usama 提案。合入的 Chen Yu 主补丁不受此讨论影响。

## 版本演进与当前进展

*current_version: v1（Chen Yu 主补丁，2026-11-27 `[RFC]` → 2026-11-30 正式 `[PATCH]`，已于 2026-12-07 合入 `tip/sched/urgent`，commit `c8d7d8951baad1e88a285148ced25a6173a70c00`）；今日讨论为 Usama Arif 的 idle-hint bypass follow-up RFC 与 Chen Yu 的评审意见，尚无新版本。*

- **v1 RFC**（2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`）→ **正式补丁**（2026-11-30 v2，补 `Fixes`/`Reported-by`/`Closes`/32 注释）→ **合入 tip/sched/urgent**（2026-12-07，tip-bot2 报告 commit `c8d7d8951baa`）。
- **2026-12-09（今天）**：Chen Yu 对 Usama Arif 12-02 的 RFC follow-up（`[RFC PATCH] sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems`）给出评审回复：认可方向与对 work-conservative 负载的合理性，但提出 72-CPU !SMT 系统上全量扫描可能常驻的担忧，并以 Grace 其它负载不回退作为 endorse 条件；同时回顾自己此前「按 idle CPU 数量限制扫描深度」的备选思路。当日无新补丁版本发出。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：前序 `Reviewed-by` + `Tested-by` + `Suggested-by`，要求给 32 常量注释；主补丁已合入 tip/sched/urgent，今日无新表态。
- **Chen Yu（作者，Intel）**：今日作为评审者回应 Usama follow-up——补丁影响小且限 `!SMT && ASYM`，对 work-conservative 负载跳过 SIS_UTIL OK；但担心 !SMT 大服务器上「idle CPU 提示一置位就全量扫描」会因 CPU 数多、`has_idle_cores` 常真而让全量扫描总发生；表示若 Grace 上其它负载都 work fine，他会 endorse（原文：「But if other workloads work fine with your patch on Grace, I would endorse your proposal, as the commit was originally introduced for SMT && asymmetric system IIUC, Vera Rubin.」）。
- **Usama Arif（NVIDIA，RFC 作者）**：提出 idle hint bypass 并自称 untested in production（12-02）；今日无新回复。
- 未决/分歧：Usama follow-up 尚未带上 Grace 上其它工作负载数据，Chen Yu 的 endorse 带条件；Chen Yu 的「按 idle CPU 数量限制扫描深度」备选未形成代码；主补丁合入后的后续（进入主线、stable）未见新消息。

## 合入评估

*likelihood=merged*（针对本 subject 的 Chen Yu 主补丁：已合入 `tip/sched/urgent`，commit `c8d7d8951baad1e88a285148ced25a6173a70c00`）。后续 Usama idle-hint bypass RFC 仍为独立提案，未合入：*blocking_issues* 为 Grace 上其它负载回退数据缺失、72-CPU 全量扫描常驻风险未量化；*next_action*：Usama 补 Grace 多负载测试与开销数据，评估是否采用 Chen Yu 的按 idle CPU 数量限流或更窄触发条件，再决定是否成正式补丁。*merged_branch*：`tip/sched/urgent`。

## 效果评估

- 主补丁前序数据（见 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a>）：LLC=8/12/16 扫描深度对照表；Orange Pi 6 / Radxa O6 回归修复；AMD Milan redis/mysql 无显著差异、hackbench/schbench 噪声级改善；James Buck CIX P1 llama.cpp pp512/tg128 从 v7.3.5 的 109.2/30.0 恢复到 121.7/35.8；Li kunyu Hygon 7447v hackbench 部分组回退 7–18% 但 schbench p99 改善 10.9%–22.54%、stream-100 Copy/Scale +30.34%/+18.86%。
- Usama Grace 前序数据（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261202-006</a>）：72 核 Neoverse V2、单 LLC、无 SMT、~92% busy，per-CPU util ~870（util_est ~930），`nr_idle_scan` 为 0，仅 7% 唤醒落到 idle CPU（6.16 为 69%），p50 请求延迟近乎翻倍，运行时关 SIS_UTIL 可恢复大部分；CPU 每秒进入 idle 33K 次。今日无新数字。

## 我可以参与的点

- **testing**：在 72 核/更大 !SMT asym 机器（Grace 或同类）上运行非 work-conservative 负载（延迟敏感、少量活跃线程等），量化「全量扫描常驻」的真实开销与 p50/p99 延迟，为 Chen Yu 的 endorse 条件补数据。
- **review**：审阅 `update_idle_core()` 扩展到 `sched_asym_cpucap_active()` 后 `has_idle_cores` 在 !SMT 系统上的置位/清除语义，以及 `select_idle_capacity()` 中 `!has_idle_cpu` 条件与 `set_idle_cores(false)` 的闭环。
- **discussion**：比较 Usama 的 idle hint bypass 与 Chen Yu 提出的「按 idle CPU 数量限制扫描深度」方案，推动形成可量化的边界条件。

## 参考链接

- v1 RFC 补丁（Chen Yu）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- Usama Arif RFC follow-up（idle hint bypass）: https://lore.kernel.org/all/20261202150534.4049760-1-usama.arif@linux.dev/
- Chen Yu 今日评审回复: https://lore.kernel.org/all/axjlEs5DLUBp6H3B@chenyu-dev/
- lore thread（主补丁）: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- tip-bot commit: 见 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-006-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261207-006</a> 记录（commit `c8d7d8951baad1e88a285148ced25a6173a70c00`；当日缓存未含 tip-bot 邮件，链接未获取到）
- stable backport: 未获取到
