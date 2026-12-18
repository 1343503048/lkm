---
id: sched-20261215-010
date: '2026-12-15'
subject: 'sched/cpufreq: fix schedutil''s boost frequency handling'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com>
lore_url: https://lore.kernel.org/all/20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com/
authors:
- Ananthu C V
maintainers_involved: []
current_version: v4
patch_series:
- version: v2
  msgid: <20260908-schedutil-boost-frequency-handling-v2-0-25312a713699@oss.qualcomm.com>
  date: '2026-09-08'
  summary: 两补丁：运行时尽量不依赖 cpuinfo_max_freq + 修复关闭 boost 后无法回落
  review_outcome: Oleg Tested-by；Zhongqiu 定位 db80ad776cd2 引入回归
- version: v3
  msgid: <20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com>
  date: '2026-09-29'
  summary: drop max_table_freq 改新增 helper；policy_set_boost 判断改是否有 boost 频率；Fixes 改
    db80ad776cd2
  review_outcome: Oleg 09-30 复测 Tested-by；Zhongqiu 10-11 提 has_boost 替代实现与重排意见；12-02/12-07
    Felipe 给 Snapdragon X1E 数据与 Tested-by
- version: v4
  msgid: <20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com>
  date: '2026-12-15'
  summary: 3 补丁（回到 v2 思路并改进）：1 缓存 max_base/max_boost_freq 修 boost 关闭后 policy max 不回落（自包含）；2
    capacity_freq_ref 用最高可用频率 seed；3 DT 系统 capacity 归一化后 cpufreq_refresh_pressure_all()；驱动文件
    cpufreq.c/freq_table.c/arch_topology.c
  review_outcome: v4 刚发出，本日无 review；Oleg/Felipe 此前 Tested-by 因实现变化未被拾取，需复测
upstream_commit: null
fixes_commit: db80ad776cd2
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需要 Oleg/Felipe 在 v4 上重新测试并回帖 Tested-by
  - 缺 cpufreq 与 arch_topology 维护者 review/收取
  - Zhongqiu 此前 changelog(6e39ba4e5a82)/has_boost 意见需确认是否被 v4 替代解决
  - patch 3 DT pressure 刷新覆盖范围与非 DT 平台行为未讨论
  - no-boost/boost-only 表边界与 Fixes/Cc stable 标记在 cover 中未明确
  next_action: 作者请 Oleg/Felipe 在 v4 复测并补 Fixes/Cc stable 与 changelog；cpufreq/arch_topology
    维护者评审收取；回应 Zhongqiu 此前意见
contribution_opportunities:
- kind: testing
  description: 主线纯 v4 的 Snapdragon X1E/SCMI 与 Lenovo Yoga Slim 7x 复测 boost 0->1->0
    的 scaling_max_freq/time_in_state/openssl 吞吐并回帖 Tested-by
- kind: testing
  description: amd-pstate/intel_pstate 与 DT 平台验证 patch 3 pressure 刷新、无 boost 表回退与全
    boost 表 ceiling
- kind: review
  description: 核对 cpufreq_frequency_table_init_limits 调用点/锁、policy_set_boost 与 capacity_freq_ref
    seed 一致性、cpufreq_refresh_pressure_all 时机与依赖
- kind: discussion
  description: 确认 Fixes/Cc stable 标记与 v4 对 Zhongqiu 意见的处理，请 cpufreq/arch_topology
    维护者评审
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260929-004
- sched-20260930-012
- sched-20261011-005
- sched-20261202-011
- sched-20261207-003
tags:
- cpufreq
title: 'sched/cpufreq: fix schedutil''s boost frequency handling'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/29/sched-20260929-004-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260929-004</a>：Ananthu C V 发 v3——drop `max_table_freq` 字段、新增从频率表取最大频率的 helper、`policy_set_boost` 判断改「是否有 boost 频率」、2/2 的 `Fixes:` 改为 `db80ad776cd2`；Oleg 对 v2 的 `Tested-by` 因实现变更未被采纳。
- <a class="article-ref" href="/lkm/2026/09/30/sched-20260930-012-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260930-012</a>：Oleg Keri 基于 v3 在 Lenovo Yoga Slim 7x Gen 11 上复测，给出 `Tested-by`（boost 关闭回 4032000、开启 4723200、再关回 4032000）——此前 v3 缺 `Tested-by` 的阻塞点解除。
- <a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a>：Zhongqiu Han 基于 v3 2/2 给出新 review——changelog 应描述 `6e39ba4e5a82` 的影响、2/2 应前置且自包含（以便独立回 backport stable）、并建议改用 `has_boost` 标志让频率表无条件成为 `cpuinfo.max_freq` 来源。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a>：Felipe Infante de Castro 在 Qualcomm Snapdragon X1E-80-100（Microsoft Surface Laptop 7 15"，scmi-cpufreq，kernel 7.3.6）上给出新的独立复现数据——policy4/policy8 有一个 4012800 kHz boost 步进高于 3417600；boost 开启时 schedutil 从不请求超过 3417600，而 performance governor 请求 4012800 且固件批准（pinned loop 快 17%，Geekbench 6.7.1 单核 2518→2839）；`cpuinfo_avg_freq` 始终读 3417600；boost 写回 0 后 `scaling_max_freq` 与 `cpuinfo_max_freq` 仍停在 4012800 直到重启。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a>：**Felipe 在同一台 Surface Laptop 7 上实测了带 v3 backport 的发行版 7.3.6 内核并给出 `Tested-by`**——boost 0→1→0 时 `scaling_max_freq` 分别为 3417600→4012800→3417600，schedutil 的 `time_in_state` 在 4012800 kHz 上从 +0 → +997 → +0，`openssl speed -evp sha256` 吞吐 2426139 → 2838657 → 2423797（1000 B/s）；`cpuinfo_max_freq` 三步均为 4012800。Felipe 注明该发行版内核在 v3 之外还带一个「capacity parsing 完成后刷新 cpufreq pressure」的改动，未测纯 v3。
- sched-20261215（今天）：**v4 发出（`[PATCH v4 0/3]`，`<20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com>`）**，从 2 补丁扩为 3 补丁、逻辑回到 v2 思路但实现按 v3 讨论改进：① `cpufreq: fix policy max not returning to non-boost freq on boost disable`（在每次表验证成功后缓存最高非 boost 与最高 boost 频率，包括已有 policy 的重新初始化，供 boost QoS 使用；启用 boost 取两者较高、关闭恢复非 boost；无 boost 表保留 `cpuinfo.max_freq` 回退、全 boost 表保留 boost ceiling；作者注明「This is not a schedutil only issue」）；② `arch_topology: seed capacity_freq_ref with highest available frequency`（用 `cpuinfo.max_freq` 与缓存的 `max_boost_freq` 较高者 seed capacity 频率参考，使 policy 创建时关闭 boost、之后启用也能让 schedutil 目标 boost 频率）；③ `cpufreq: Refresh pressure after CPU capacity normalization`（新增 `cpufreq_refresh_pressure_all()`，在 DT 系统最终 CPU capacity 归一化后为所有活跃 policy 刷新 cpufreq pressure，避免保留按旧 capacity 计算的压力值）。patch 顺序改为「1 自包含、2 依赖 1、3 新增」，变更文件为 `drivers/base/arch_topology.c`、`drivers/cpufreq/cpufreq.c`、`drivers/cpufreq/freq_table.c`、`include/linux/cpufreq.h`（+71/−2）。作者说明 v2/v3 上 Oleg 与 Felipe 的 `Tested-by` 因实现变化未被拾取（需要在新 v4 上复测）；附 boost 0→1→0 的修前/修后日志（修后 `echo 0 > policy6/boost` 能回 4454400，`time_in_state` 在 4723200 上 +569 ticks）。本日无新 review 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/29/sched-20260929-004-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260929-004</a> / <a class="article-ref" href="/lkm/2026/09/30/sched-20260930-012-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260930-012</a> / <a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a>）schedutil 在关闭 boost 后频率无法回落到非 boost 值：commit `538b0188da46` 给 `cpuinfo->max_freq` 加了「只向上更新」guard，其后 `db80ad776cd2` 又删掉驱动默认 `policy->max = max_freq` 赋值，使该单向 guard 成为 cpuinfo max（进而 policy max）更新的唯一路径，boost 关闭后两者被钉在 boost 频率。v3 两个缺口：per-CPU capacity 频率参考在 policy 创建时设定一次、boost 之后不再更新；以及「关闭 boost 后回不去」。

12-02 与 12-07 Felipe 的数据为该问题增加一个厂商平台实例：SCMI cpufreq 的 boost 频率步进存在且固件可授予，但未打补丁的 schedutil 从不选择它；关闭 boost 后 `scaling_max_freq`/`cpuinfo_max_freq` 不回落。今日 v4 cover 明确系列覆盖三个相关问题（均描述于 cover）：① 关闭 boost 后 policy max 留在 boost ceiling 且 `cpuinfo.max_freq` 只许增；② policy 创建时 boost 已关闭导致 `capacity_freq_ref` 只用非 boost 最大值 seed，之后启用 boost 时 schedutil 仍无法命中 boost 频率；③ DT 系统上在最终 CPU capacity 归一化之前初始化的 policy 会保留按旧 capacity 算出的 cpufreq pressure。

## 技术方案

**v3（此前 2 补丁，2026-09-29，<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a> 已记录其细节）**：1/2 用「频率表最高值」与 `cpuinfo.max_freq` 较大者 seed capacity freq ref；2/2 无条件跟踪频率表最高非 boost 频率（`max_base_freq`），有 boost 频率时用「频率表最高 / `max_base_freq`」控制 boost 值、关闭 boost 时回落，无 boost 频率时回退 `cpuinfo->max_freq`。`Fixes: db80ad776cd2`。此前 Zhongqiu 对 2/2 的三点意见（changelog 描述 `6e39ba4e5a82`、2/2 前置且自包含、改用 `has_boost` 标志）未被 v4 逐一照搬，v4 改为回到 v2 思路。

**v4（今天，3 补丁，4 文件 +71/−2，base-commit `b9e6e52465c9671bf006314041a9f8fd5277f9b1`）**：

1. **`cpufreq: fix policy max not returning to non-boost freq on boost disable`**：在每次频率表验证成功后（含已有 policy 的重新初始化、新 policy QoS 初始化前）由 `cpufreq_frequency_table_init_limits()` 记录 `max_base_freq` 与 `max_boost_freq`；`policy_set_boost()` 与 boost QoS 请求改用这两个上限——启用 boost 取两者较高、禁用恢复非 boost 上限；无 boost 条目时保留 `cpuinfo.max_freq` 回退，频率表只有 boost 条目时保留 boost ceiling。作者注明此问题「not a schedutil only issue」。
2. **`arch_topology: seed capacity_freq_ref with highest available frequency`**：`capacity_freq_ref` 用 `max(cpuinfo.max_freq, 缓存的 max_boost_freq)` seed，使 policy 创建时 boost 关闭、之后打开时 schedutil 也能以 boost 频率为目标（`drivers/base/arch_topology.c` +10/−1）。
3. **`cpufreq: Refresh pressure after CPU capacity normalization`**：新增 `cpufreq_refresh_pressure_all()`，在 DT 系统最终 CPU capacity 归一化后对全部活跃 policy 刷新 cpufreq pressure（对应 Felipe 12-07 提到的「发行版额外 refresh pressure 改动」被正式纳入）。
4. v4 变更说明（cover 原文）：补丁顺序改为「1 修频率不回落且自包含 → 2 依赖 patch 1 修 boost 频率实际未被使用 → 3 新增修 pressure 反映陈旧值」；整体思路回到 v2；`max_base_freq`/`max_boost_freq` 在 `cpufreq_frequency_table_init_limits()` 中每次成功表验证后跟踪（含 policy reinit，且在新 policy 的 QoS 初始化之前）；`policy_set_boost()` 与 `capacity_freq_ref` seed 使用新 limits。

作者给出的修前/修后行为对比（同为 Snapdragon 平台日志）：

```
Before fix
# cat boost                      -> 0
# cat policy6/scaling_max_freq   -> 4454400
# echo 1 > boost                 -> scaling_max_freq 4723200
# echo 0 > boost                 -> scaling_max_freq 4723200（不回落）
# echo 1 > boost; time_in_state: 4723200 0

After fix
# cat boost                      -> 0
# cat policy6/scaling_max_freq   -> 4454400
# echo 1 > boost                 -> 4723200
# echo 0 > policy6/boost         -> 4454400
# echo 1 > policy6/boost; time_in_state: 4723200 569
```

## 版本演进与当前进展

*current_version: v4（2026-12-15，`<20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com>`）*。

- v2（2026-09-08，`<20260908-schedutil-boost-frequency-handling-v2-0-25312a713699@oss.qualcomm.com>`）：两补丁（运行时尽量不依赖 cpuinfo_max_freq + 修复关闭 boost 后无法回落）；Oleg Tested-by，Zhongqiu 定位 `db80ad776cd2` 引入回归（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a> 等引用）。
- v3（2026-09-29，`<20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com>`）：drop `max_table_freq`、新增 helper、`policy_set_boost` 判断改是否有 boost 频率、`Fixes: db80ad776cd2`；Oleg 09-30 复测 Tested-by（<a class="article-ref" href="/lkm/2026/09/30/sched-20260930-012-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260930-012</a>），Zhongqiu 10-11 提 `has_boost` 与重排意见（<a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a>），Felipe 12-02 给 X1E 数据（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a>）、12-07 给发行版 v3 backport Tested-by（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a>）。
- **v4（2026-12-15，今天）**：扩为 3 补丁、顺序调整（1 自包含修频率回落、2 修 boost 使用、3 新增 pressure 刷新）；实现回到 v2 思路并用 `cpufreq_frequency_table_init_limits()` 跟踪 `max_base_freq`/`max_boost_freq`；`Tested-by` 因实现变更未拾取，需在 v4 上复测；附修前/修后日志。无新 review 回复。

## Maintainer 意见与讨论焦点

- **本日缓存无 cpufreq 维护者（Rafael/Viresh 等）回复**；此前各轮 review 主要来自 Oleg Keri、Zhongqiu Han、Felipe Infante de Castro。
- **Felipe Infante de Castro（测试者）**：此前在 Snapdragon X1E-80-100（Surface Laptop 7 15"）上给出复现数据与 v3 backport 的 `Tested-by`，并指出发行版内核带额外 pressure 刷新改动（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a>）；v4 已把该压力刷新作为 patch 3 正式纳入，但 Felipe 尚未在 v4 上复测（v4 cover 明确「have not been picked up because of the implementation changes」）。
- **Oleg Keri（测试者）**：v2/v3 均给 `Tested-by`（Yoga Slim 7x Gen 11）；v4 实现变动后 `Tested-by` 失效，需复测。
- **Zhongqiu Han（此前 review 者）**：此前对 v3 提出 changelog 补 `6e39ba4e5a82` 影响、2/2 前置自包含、改用 `has_boost` 标志；v4 改为 3 补丁且 patch 1 已自包含、使用 `max_base_freq`/`max_boost_freq` limits 而非 `has_boost` 命名，是否满足其原意见需其确认，本日无其回复。
- **争议与未解决点**：① 缺 cpufreq 维护者最终 review 与收取；② 实现相对 v3 又改回 v2 思路，Zhongqiu 的 `has_boost`/changelog 意见与两个测试者的 `Tested-by` 均未在 v4 上落地；③ 系列实际改动 `drivers/cpufreq/` 与 `arch_topology.c`（标题为 sched/cpufreq 但已超出 sched 目录），需 cpufreq/arch_topology 维护者共同评审；④ 无 boost 条目与全 boost 条目表的边界行为虽在 cover 说明，但无对应测试结果；⑤ patch 3 的压力刷新只在 DT 系统路径触发，非 DT 平台是否也需要刷新未讨论；⑥ v4 是否带上 `Fixes:`/`Cc: stable` 在本日缓存 cover 中未明确列出。

## 合入评估

*likelihood=medium*。问题有多平台复现（SCMI/Snapdragon、Lenovo Yoga Slim 7x），v2/v3 都有 `Tested-by`，v4 把此前遗漏的 DT pressure 刷新正式纳入并回到较成熟的 v2 实现，方向无 NAK；但 v4 是重新调整后的实现，需要 Oleg/Felipe 重新测试，仍需 cpufreq 维护者 review 与收取；改动涉及 `drivers/cpufreq` 与 `drivers/base/arch_topology.c`，跨维护者协调。

*blocking_issues*：① 需要 Oleg/Felipe 在 v4 上重新测试并回帖 `Tested-by`；② 尚缺 cpufreq 维护者（及 arch_topology 侧）review/收取；③ Zhongqiu 此前对 changelog（`6e39ba4e5a82` 影响）与 `has_boost` 方案的意见需确认是否已被 v4 替代解决；④ patch 3 的 DT pressure 刷新覆盖范围与非 DT 平台行为未讨论；⑤ no-boost/boost-only 表与 `Fixes`/`Cc: stable` 标记在 v4 cover 中未明确；⑥ 需要确认 v4 对 `cpuinfo_frequency_table_max()`（v3 helper）是保留还是移除。*next_action*：作者请 Oleg/Felipe 在 v4 上复测、补充 `Fixes/Cc stable` 与 changelog；cpufreq 与 arch_topology 维护者评审并收取；必要时回应 Zhongqiu 此前意见。

## 效果评估

- v4 cover 给出的修前/修后日志（本日新数据，SCMI/Snapdragon 平台）：修前 boost 0→1→0 后 `scaling_max_freq` 停在 4723200；修后 `echo 0 > policy6/boost` 使 `scaling_max_freq` 回到 4454400，再次 `echo 1 > policy6/boost` 后 `time_in_state` 显示 4723200 上累计 +569 ticks（修前为 0），说明 boost 频率确实被请求。
- 此前数据：Felipe 12-07 在带 v3 backport 的发行版 7.3.6 上测得 boost 0→1→0 对应 `scaling_max_freq` 3417600→4012800→3417600，`time_in_state` 4012800 上 +0→+997→+0，`openssl speed -evp sha256` 吞吐 2426139→2838657→2423797（1000 B/s），**+17.0%**（两频率之比）；12-02 报告 performance governor 请求 4012800 时 pinned loop 快 17%、Geekbench 6.7.1 单核 2518→2839。这些是 v3 backport 数据（含额外 pressure 刷新），非 v4 实测。

## 我可以参与的点

- **testing**：在主线纯 v4（不带发行版额外改动）的 Snapdragon X1E-80-100 / SCMI 笔记本上复测 boost 0→1→0 的 `scaling_max_freq`、`time_in_state` 与 `openssl speed` 吞吐并回帖 `Tested-by`；在 Lenovo Yoga Slim 7x Gen 11 复测 Oleg 原场景。
- **testing**：在 amd-pstate/intel_pstate 以及 DT 系统上验证 patch 3 的 pressure 刷新（正常化前后的 cpufreq pressure 值）、`cpuinfo.max_freq` 回退（无 boost 表）与 boost ceiling（全 boost 表）边界。
- **review**：核对 `cpufreq_frequency_table_init_limits()` 在 table 验证失败/重新初始化/QoS 初始化顺序下的调用点与锁，以及 `policy_set_boost()` 与 `capacity_freq_ref` seed 使用 limits 的一致性；检查 patch 3 `cpufreq_refresh_pressure_all()` 的调用时机与 `CONFIG_CPU_FREQ`/DT 依赖。
- **discussion**：在列表确认 `Fixes:`/`Cc: stable` 标记与 v4 相对 v3 对 Zhongqiu 意见（`has_boost`、changelog `6e39ba4e5a82`）的处理，请 cpufreq/arch_topology 维护者评审。

## 参考链接

- v4 cover: https://lore.kernel.org/all/20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com/
- v3 cover（旧）: https://lore.kernel.org/all/20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com/
- v2 cover（旧）: https://lore.kernel.org/all/20260908-schedutil-boost-frequency-handling-v2-0-25312a713699@oss.qualcomm.com/
- tip-bot commit / stable backport: 未获取到
