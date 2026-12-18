---
id: sched-20261202-006
date: '2026-12-02'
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
  summary: 将每 LLC 少于 32 CPU 的系统按 32-CPU LLC 缩放 nr_idle_scan；11-30 更新版加注释
  review_outcome: Vincent/Christian R-b+T-b；James T-b；今日 Usama 提 Grace 数据与 !SMT asym
    idle hint bypass RFC
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 原补丁需转正式 PATCH 并补 32 注释（11-30 版状态待确认）
  - 超大 LLC（72 核 Grace）需 idle-CPU floor 或 idle hint bypass，当前新 RFC 未测试
  - 新 RFC 缺维护者 review
  next_action: Chen Yu 发正式版并收取；Usama 与维护者确定 !SMT asym idle hint 方案后补生产测试并正式提交
contribution_opportunities:
- kind: testing
  description: 在 Pixel SoC、x86 hybrid、更多 arm64 小 LLC 平台验证；在 !SMT asym 系统测试 idle hint
    bypass 的开销与延迟
- kind: review
  description: 核对 update_idle_core 扩到 asym-capacity 后 has_idle_cores 语义与 SIS_UTIL
    交互
- kind: testing
  description: 在大 LLC Intel 服务器确认无行为变化，AMD Milan 增加重复次数区分噪声与收益
- kind: discussion
  description: 讨论小 LLC 修法与 Grace idle-CPU floor/idle hint bypass 的合并路径
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 2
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

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>：Chen Yu 发 `[RFC PATCH]` 修小 LLC 系统上 SIS_UTIL 截断扫描导致的回归：每 LLC 少于 32 CPU 时按 32-CPU LLC 计算 `nr_idle_scan`，使小 LLC 的扫描深度在中等利用率下不再被过早砍到 0；作者给出 LLC=8/12/16 扫描数对照、Orange Pi 6 与 Radxa O6 回归被修复、AMD Milan 上 redis/mysql 无明显差异、hackbench/schbench 略有改善；Vincent Guittot 与 Christian Loehle 均给 `Reviewed-by` + `Tested-by`（并提加注释说明 32 来源的 nit），James Buck 在 CIX P1（12-CPU LLC）上给 llama.cpp 数据与 `Tested-by`；作者下一版补注释。
- sched-20261202（今天）：**两条新讨论**——Li kunyu 补充其平台共享 L3（LLC）含 8 个物理核及 16 个逻辑 CPU（SMT-2 开启），澄清 LLC 计数口径；Usama Arif 针对 11-30 更新版给出 NVIDIA Grace（72 核 Neoverse V2、单 LLC、无 SMT、~92% busy）数据并**提出 RFC follow-up「Use the idle hint to bypass SIS_UTIL on !SMT asym systems」**：在该场景下平均利用率无法反映瞬时 idle CPU（CPU 每秒 idle 33K 次但仍被 SIS_UTIL 卡住扫描），建议在 !SMT asym-capacity 系统也用 has_idle_cores 提示，当提示置位时 `select_idle_capacity()` 忽略 `nr_idle_scan`；自称 untested in production，愿上生产测试。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）

SIS_UTIL 在 `update_idle_cpu_scan()` 中按 `llc_weight` 缩放 `nr_idle_scan`：

```
y = util_sum（按 LLC 聚合）
y *= llc_weight;  // 按 llc_weight 缩放
y /= 1024 * ... ; // 再除以 max(llc_weight, 32) 等
```

在每 LLC 核心数较少的系统（如 8/12/16 核 LLC）上，中等平均利用率就会把扫描预算压到很小甚至 0，导致 `select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，忙任务留在 little CPU 而 big CPU idle（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-008-sched-fair-sis-util-limit-in-select-idle-capacity-leaves-bus.html">sched-20261125-008</a> 讨论的回归）。作者引用报告称：在小 LLC 系统上多扫描 CPU 的代价不大，work conservation 更值得优先。

本日 Usama Arif 把问题扩展到另一类系统：NVIDIA Grace（72 Neoverse V2 核、单 LLC、无 SMT），因各 CPU 容量不一致使 MC domain 被标 `SD_ASYM_CPUCAPACITY_FULL`；生产负载 per-CPU util ~870（含 util_est ~930），`nr_idle_scan` 恒为 0，只有 7% 唤醒落到 idle CPU（6.16 为 69%），p50 请求延迟几乎翻倍；运行时关闭 SIS_UTIL 几分钟内能恢复大部分。其论点是：在如此大的 domain 上平均利用率几乎无法判断当前是否有 idle CPU（机器 ~92% busy，但 72 CPU 中总有若干 idle，每秒进入 idle 33K 次），所以需要以「是否有 CPU 刚进入 idle」作为绕过 SIS_UTIL 的信号（Grace 已有 72 核 LLC 的 idle-CPU floor 方案在讨论）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）

v1 RFC 补丁（`kernel/sched/fair.c`，单补丁）：把每 LLC 少于 32 CPU 的系统当作 32-CPU 系统来缩放扫描深度，使小系统的 `nr_idle_scan` 被放大（同时不超过实际 `llc_weight`）。效果对照（`nr_idle_scan before -> after`，Load% = `util_sum / (llc_weight * 1024)`）：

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

设计取舍：不改公式结构，只通过放大虚拟 `llc_weight` 下限（32）来扩大小 LLC 的扫描深度；Intel 大 LLC 服务器行为不变。作者说明将把「32 的原因」注释写入下一版（小 LLC 扫描便宜，work conservation 优先于限制扫描深度）。

**本日新提出的 follow-up RFC（Usama Arif，仅贴 diff，untested in production）**：`sched/fair: Use the idle hint to bypass SIS_UTIL on !SMT asym systems`（`kernel/sched/fair.c` + `kernel/sched/sched.h`，+26/-10）：

- `update_idle_core()` 从「仅 `sched_smt_active()` 时维护 `__update_idle_core()`」改为「`sched_smt_active() || sched_asym_cpucap_active()` 时维护」；无 SMT 时 CPU 即 core，hint 表示有 idle CPU。
- `select_idle_capacity()` 增加 `bool has_idle_cpu = !sched_smt_active() && test_idle_cores(target);`，在 `sched_feat(SIS_UTIL) && sd->shared && !has_idle_cpu` 时才用 `nr_idle_scan` 限制（包括 `nr_idle_scan==0` 的 early return）；扫描未找到 idle 时 `set_idle_cores(target, false)`，让真正 overloaded 的 domain 恢复 SIS_UTIL 限制。
- SMT 与对称系统不变；!SMT asym-capacity 系统的代价与 SMT 现有 `has_idle_cores` 相当（idle entry 读一次、clear 时写一次、hint staled 时一次 full scan）。
- 标记 `Fixes: 61ea17a63719 ("sched/fair: Add SIS_UTIL support to select_idle_capacity()")`、`Reported-by: Arnav Aghav`，作者表示可在生产中测试（需要一些时间搭建环境）。
- 另针对 11-30 更新版有一处文字 nit：引用句子在 "e.g." 处截断、后面没有内容；并确认 72-CPU LLC 上 `max(llc_weight, 32)` 仍为 72，当前负载下扫描深度仍然是 0。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-27，`<20261127094038.3422499-1-yu.c.chen@intel.com>`；11-30 有更新版 thread `<20261130081607.3814336-1-yu.c.chen@intel.com>` 被今日回复引用）*。

- 2026-11-27：v1 RFC 发出；Vincent Guittot 与 Christian Loehle 给 `Reviewed-by` + `Tested-by` 并建议加 32 注释；James Buck 在 CIX P1 给 `Tested-by` 与 llama.cpp 数据；Chen Yu 采纳注释建议（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）。
- 2026-11-30：Chen Yu 发更新版（今日邮件引用其 msgid，但正文不在本日缓存）。
- 2026-12-02（今天）：Li kunyu 补充其 8 核/16 逻辑 CPU SMT-2 共享 L3 的口径；Usama Arif 给 Grace 数据并提出 !SMT asym bypass RFC，愿生产测试；尚无维护者对这两个新帖的回复。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者，前轮意见）**：给过 `Tested-by` + `Reviewed-by`，唯一 nit 是为常量 32 补注释说明理由；本日缓存未见他对 Usama 新 RFC 或 11-30 版的回复。
- **Christian Loehle（前轮 reviewer）**：给过 `Reviewed-by` + `Tested-by`，同意 32 注释 nit；本日无新回复。
- **James Buck（前轮测试者）**：在 CIX P1 12-CPU LLC 给 `Tested-by` 与数据；本日无新回复。
- **Li kunyu（社区 reviewer）**：更正/补充 LLC 计数口径（共享 L3 含 8 物理核、16 逻辑 CPU、SMT-2）。
- **Usama Arif（NVIDIA，reviewer/proposer）**：认可小 LLC 修法保持 Grace 不变；指出对 72-CPU LLC 平均利用率无区分度，提出 !SMT asym 的 idle hint bypass 方案，并请求确认方案是否可接受以便上生产测试。
- 无 NAK。未决焦点：Usama 的 idle hint bypass 是否与 72 核（超大 LLC）idle-CPU floor 方案（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-010-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261127-010</a>）合并设计；其对 !SMT SMT-hint 语义（`has_idle_cores` 命名）是否被维护者接受。

## 合入评估

*likelihood=high*。原小 LLC 修法已有两位贡献者 `Reviewed-by`/`Tested-by`、独立测试者数据与作者承诺的注释，仍在等正式 PATCH 化与被收取；Usama 的 follow-up 属新 RFC、尚未测试也未获维护者表态，可能独立成系列或与 Grace idle-CPU floor 方案合并。*blocking_issues*：① 原补丁需以正式 PATCH 发出并补 32 注释（11-30 版待确认是否完成）；② 超大 LLC（72 核 Grace）仍需 idle-CPU floor 或 idle hint bypass 方案，当前新 RFC untested；③ 缺维护者对新 RFC 的 review。*next_action*：Chen Yu 按 nit 补注释发正式版并收取；Usama 与维护者确定 !SMT asym idle hint 方案后补生产测试数据并正式提交。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-011-sched-fair-expand-sis-util-scan-depth-for-small-llc-system.html">sched-20261127-011</a>）扫描深度对照见上表；Orange Pi 6 / Radxa O6 回归被修（定性）；AMD Milan（7.4.0-rc4-sis-patched+，5 runs）redis/mysql 无显著差异、hackbench 约 1.11–1.12x（作者标 noise）；James Buck CIX P1（12-CPU LLC，llama.cpp Qwen2.5-1.5B Q4_K_M 8 threads，pp512 / tg128 tok/s）：v6.18 123.5/36.5、v7.3.5 109.2/30.0、v7.3.5 NO_SIS_UTIL 121.5/35.5、v7.3.5+patch 121.7/35.8、patch+idle floor 121.6/35.8（SIS_UTIL 开/关在噪声内）。

本日新增（Usama Arif，NVIDIA Grace，生产数据，未给原始重复次数/完整表格）：per-CPU util ~870（util_est ~930）时 `nr_idle_scan` 为 0；仅 **7%** 唤醒落到 idle CPU（6.16 为 **69%**），**p50 请求延迟几乎翻倍**；运行时关闭 SIS_UTIL 几分钟内可恢复大部分；机器 ~92% busy，但 72 CPU 中总有若干 idle，CPU 每秒进入 idle **33K 次**（即使扫描被截断）。这些数字用于论证提案动机，新 RFC 本身的 effect 数据尚未测试。

## 我可以参与的点

- **testing**：在其它小 LLC 非对称平台（Pixel SoC、x86 hybrid、更多 arm64 big.LITTLE）验证小 LLC 修法；在 !SMT asym-capacity 系统上测试 Usama 的 idle hint bypass（检查 hint 频繁 stale 导致的 full scan 开销与 p50 延迟/吞吐），把数据回帖支持其生产验证。
- **review**：核对 `update_idle_core()` 扩到 asym-capacity 系统后 `has_idle_cores` 语义变化是否影响 SMT 路径、`set_idle_cores()` 在 `select_idle_capacity()` 提前返回路径的清除逻辑，以及与原 32-CPU 下限/60% 等阈值逻辑的交互。
- **testing**：在大 LLC 服务器确认原补丁无行为变化（Intel）；在 AMD Milan 增加 schbench/hackbench 重复次数区分 1.1x 是噪声还是收益。
- **discussion**：参与讨论超大 LLC 到底应先合入小 LLC 修法、Grace idle-CPU floor 还是 idle hint bypass，帮助收敛为单一系列。

## 参考链接

- RFC 补丁: https://lore.kernel.org/all/20261127094038.3422499-1-yu.c.chen@intel.com/
- 11-30 更新版（被回复）: https://lore.kernel.org/all/20261130081607.3814336-1-yu.c.chen@intel.com/
- Vincent Guittot Reviewed/Tested-by: https://lore.kernel.org/all/CAKfTPtBexuKgiVWWk2avKzVo2MpH=8BLE3b11nXDvoKqqopgSQ@mail.gmail.com/
- Christian Loehle Reviewed/Tested-by: https://lore.kernel.org/all/20410c3b-3057-4cee-9dd6-5c3f69ac0a27@arm.com/
- James Buck Tested-by（CIX P1 数据）: https://lore.kernel.org/all/CY5P221MB0926FCB31B205A45024736C2BD412@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Li kunyu 澄清 LLC 口径: https://lore.kernel.org/all/9f423d1d-e55a-a516-754a-ce3d57766eb0@open-hieco.net/
- Usama Arif Grace 数据与 RFC: https://lore.kernel.org/all/20261202150534.4049760-1-usama.arif@linux.dev/
