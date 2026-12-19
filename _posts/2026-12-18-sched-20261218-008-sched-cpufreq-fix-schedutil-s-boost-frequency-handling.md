---
id: sched-20261218-008
date: 2026-12-18
subject: 'sched/cpufreq: fix schedutil''s boost frequency handling'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261218-schedutil-boost-frequency-handling-v5-0-9724fe992c7d@oss.qualcomm.com>
lore_url: https://lore.kernel.org/all/20261218-schedutil-boost-frequency-handling-v5-0-9724fe992c7d@oss.qualcomm.com/
authors:
- Ananthu C V
maintainers_involved: []
current_version: v5
patch_series:
- version: v4
  msgid: <20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com>
  date: 2026-12-15
  summary: 3 补丁：policy max 回落、capacity_freq_ref seed、pressure 刷新；带 max_base/max_boost
    跟踪
  review_outcome: Sashiko 建议简化；实现变化导致此前的 Tested-by 不能沿用
- version: v5
  msgid: <20261218-schedutil-boost-frequency-handling-v5-0-9724fe992c7d@oss.qualcomm.com>
  date: 2026-12-18
  summary: drop 频率限制跟踪，改 forced 参数直击 cpuinfo max 下调；patch 2 简化
  review_outcome: 当日无新 review；前序 Tested-by 待复测
upstream_commit: null
fixes_commit: db80ad776cd2
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v5 无 Tested-by（Oleg/Felipe 需在新实现上复测）
  - 收取路径与 patch 3 的跨子系统归属未排定
  next_action: 在 v5 上复测 boost 三态与 time_in_state 后请求收取
contribution_opportunities:
- kind: testing
  description: 在带 boost 的硬件上复测 v5 的 boost 0→1→0 三态与 time_in_state 并回帖
- kind: review
  description: 审 patch 1 forced 参数放开 cpuinfo max 下调后对 driver 自设最大值/全 boost 表的边界覆盖
generated_at: '2026-12-19T15:30:00'
source_email_count: 3
related_articles:
- sched-20261215-010
tags:
- cpufreq
title: 'sched/cpufreq: fix schedutil''s boost frequency handling'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/29/sched-20260929-004-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260929-004</a> 至 <a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a>：v3 迭代（drop `max_table_freq`、新增表最大频率 helper、`Fixes:` 改 `db80ad776cd2`）；Oleg Keri 给 v2 `Tested-by`（因实现变更未沿用）；Zhongqiu Han 提出 changelog/顺序/`has_boost` 建议。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a>：Felipe Infante de Castro 在 Surface Laptop 7（X1E-80-100）实测确认 bug：boost 开启时 schedutil 从不请求超过非 boost 顶频（performance governor 可达且固件批准，pinned loop 快 17%，GB6 单核 2518→2839）。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-003-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261207-003</a>：Felipe 对带 v3 回移的发行版 7.3.6 给 `Tested-by`（boost 0→1→0 三态正确）。
- <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-010-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261215-010</a>：v4 发出（3 补丁：policy max 回落、capacity_freq_ref 用最高可用频率 seed、capacity 归一化后刷新 cpufreq pressure）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-008-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261218-008</a>（今天）：**v5 发出**——patch 1 改为给 `cpufreq_frequency_table_cpuinfo()` 加 `forced` 参数（Sasha Levin/Sashiko 思路：boost 状态切换时强制更新 cpuinfo max，drop 整套频率限制跟踪），patch 2 用更简 helper 重取表最大频率（Zhongqiu）。当日无新 review。

## 背景与问题

三个相关 bug（cover 概括）：① 关 boost 后 policy max 停在 boost 顶频（`db80ad776cd2` 删除默认 policy->max 赋值后，`cpufreq_frequency_table_cpuinfo()` 只增不减的单向保护成为唯一更新路径）——影响整个 cpufreq 而非仅 schedutil；② policy 创建时 boost 关闭会让 capacity frequency reference 只反映非 boost 最大值，之后再开 boost，schedutil 的 util→频率映射也够不到 boost 频率；③ DT 系统 CPU capacity 最终归一化前初始化的 policy 保留了按旧 capacity 算的 cpufreq pressure（调度器持续看到过时的容量折损，直到 policy limits 更新）。

## 技术方案

v5 三补丁（4 文件 +53/−6）：

- 1/3 `cpufreq: fix policy max not returning to non-boost freq on boost disable`：`cpufreq_frequency_table_cpuinfo(policy, forced)` 增加 forced 参数；`cpufreq_boost_set_sw()` 切换 boost 时传 `true`，使 `cpuinfo.max_freq` 能降回最高非 boost 表频；表校验路径保留单向保护（保 driver 提供的最大值）。`Fixes: db80ad776cd2`。
- 2/3 `arch_topology: seed capacity_freq_ref with highest available frequency`：capacity 频率参考用表内最高可用频率（含 boost）seed，使「创建时关 boost、以后开」也能让 schedutil 触达 boost 频率。
- 3/3 `cpufreq: Refresh pressure after CPU capacity normalization`：新增 `cpufreq_refresh_pressure_all()`，在 `parsing_done_workfn()` 完成 `topology_normalize_cpu_scale()` 后为所有 policy 重算 pressure（`for_each_possible_cpu` 逐 policy `cpufreq_update_pressure`）。

v5 相对 v4：drop 整套 max_base_freq/max_boost_freq 跟踪，改为 forced 参数直击问题（Sashiko/Sasha 方向）；patch 2 恢复用函数取表最大但实现更简（Zhongqiu）。

## 版本演进与当前进展

*current_version: v5（2026-12-18，`<20261218-schedutil-boost-frequency-handling-v5-0-9724fe992c7d@oss.qualcomm.com>`）*

- v1（2026-08-06，Sibi Sankar）→ v2（max_table_freq/max_base_freq 字段）→ v3（helper + has_boost）→ v4（v2 思路回归 + 三补丁 + pressure 刷新）→ v5（forced 参数）。Oleg（Yoga Slim 7x）与 Felipe（Surface Laptop 7）在 v2/v3/v4 上的 `Tested-by` 因实现变化未被拾取（cover 明说需要复测）。

## Maintainer 意见与讨论焦点

12-18 当天无新回复。历史焦点：Viresh Kumar（cpufreq 维护者）对 v1 RFC「表内只含 boost 频率」场景的讨论、Zhongqiu Han 对 changelog 与 `Fixes` 的核查、Sashiko 对 v4 频率限制跟踪的简化建议——v5 全部吸收。未解决：v5 尚无 `Tested-by`（前序测试者需在新实现上复测）。

## 合入评估

*likelihood=medium*。方向经 Viresh/Zhongqiu 多轮确认，v5 实现比 v4 更简；但每次实现变化都会丢掉测试标签，v5 需要 Oleg/Felipe 重新验证后才可能被收取。*blocking_issues*：v5 无 `Tested-by`；patch 3 修改 `drivers/base/arch_topology.c` 与 `drivers/cpufreq/cpufreq.c`，收取路径（cpufreq 树 vs sched 相关）需维护者排定。*next_action*：等待 Oleg/Felipe 在 v5 上复测（Lenovo Yoga Slim 7x Gen 11、Surface Laptop 7 两台机器此前都测过）。*status=under_review*。

## 效果评估

cover 附的修复前后日志（policy6，非 boost 顶 4454400 / boost 顶 4723200）：

- 修前：`echo 0 > boost` 后 `scaling_max_freq` 与 `cpuinfo_max_freq` 停在 4723200；`time_in_state` 在 4588800/4723200 上为 0。
- 修后：boost 关闭后回到 4454400；再开 boost 后 `time_in_state` 在 4723200 上 +569 ticks（schedutil 实际用到 boost 频率）。
- patch 3 的 pressure 修正无量化数据（机理描述：避免用旧 capacity 计算的容量折损持续误导调度器）。

## 我可以参与的点

- kind: testing — v5 实现变化后 cover 明确说明此前的 `Tested-by` 未拾取；在带 boost 的硬件（X Elite/X1E 或其他有 boost 表的平台）跑 boost 0→1→0 三态 + `time_in_state` 验证并把结果回帖，是当前最直接的推进方式。
- kind: review — patch 1 的 `forced` 参数会放开 `cpuinfo.max_freq` 的下调；审查「表校验路径保留单向保护」与「boost 切换强制更新」两条路径的边界（driver 自设最大值、全 boost 表）是否完整覆盖。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261218-schedutil-boost-frequency-handling-v5-0-9724fe992c7d@oss.qualcomm.com/
- v4: https://lore.kernel.org/r/20261215-schedutil-boost-frequency-handling-v4-0-815d46bee40f@oss.qualcomm.com
- patch 1/3: https://lore.kernel.org/all/20261218-schedutil-boost-frequency-handling-v5-1-9724fe992c7d@oss.qualcomm.com/
- patch 3/3: https://lore.kernel.org/all/20261218-schedutil-boost-frequency-handling-v5-3-9724fe992c7d@oss.qualcomm.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-010-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261215-010</a>（v4）
- tip-bot commit: 未获取到
