---
id: sched-20261207-003
date: '2026-12-07'
subject: 'sched/cpufreq: fix schedutil''s boost frequency handling'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com>
lore_url: https://lore.kernel.org/all/20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com/
authors:
- Ananthu C V
maintainers_involved: []
current_version: v3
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
upstream_commit: null
fixes_commit: db80ad776cd2
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需按 Zhongqiu 意见发 v4（has_boost 替代实现、2/2 前置自包含、changelog 补 6e39ba4e5a82 影响）
  - 尚缺 cpufreq 维护者最终 review/收取
  - 今日 Tested-by 来自带额外 pressure 刷新改动的发行版 7.3.6 backport，未单独验证纯 v3
  next_action: 作者发 v4 并请 Felipe/Oleg 在纯 patch 上复测；等 Rafael/Viresh review 收取
contribution_opportunities:
- kind: testing
  description: 在主线纯 v3（不带发行版额外改动）的 Snapdragon X1E/SCMI 平台复测 boost 0→1→0 并回帖 Tested-by
- kind: testing
  description: 在 amd-pstate/intel_pstate/SCMI 上基于 v4 验证 boost 开关与回落及 DT capacity_freq_ref
    交互
- kind: review
  description: 评估 has_boost 方案与 max_base_freq 方案在各频率表边界下的等价性
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260929-004
- sched-20260930-012
- sched-20261011-005
- sched-20261202-011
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
- sched-20261207（今天）：**Felipe 在同一台 Surface Laptop 7 上实测了带 v3 backport 的发行版 7.3.6 内核并给出 `Tested-by`**——boost 0→1→0 时 `scaling_max_freq` 分别为 3417600→4012800→3417600，schedutil 的 `time_in_state` 在 4012800 kHz 上从 +0 → +997 → +0，`openssl speed -evp sha256` 吞吐 2426139 → 2838657 → 2423797（1000 B/s），即 boost 步进被正确请求（+17.0%，两频率之比）并在关闭后回落；`cpuinfo_max_freq` 三步均为 4012800。Felipe 同时注明该发行版内核在 v3 之外还带一个「capacity parsing 完成后刷新 cpufreq pressure」的改动（因 DT 系统 boot 时 `capacity_freq_ref` 高于 `policy->max`），并未测试不带该附加改动的 v3。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/29/sched-20260929-004-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260929-004</a> / <a class="article-ref" href="/lkm/2026/09/30/sched-20260930-012-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260930-012</a> / <a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a> / <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a>）schedutil 在关闭 boost 后频率无法回落到非 boost 值：commit `538b0188da46` 给 `cpuinfo->max_freq` 加了「只向上更新」guard，其后 `db80ad776cd2` 又删掉驱动默认 `policy->max = max_freq` 赋值，使该单向 guard 成为 cpuinfo max（进而 policy max）更新的唯一路径，boost 关闭后两者被钉在 boost 频率。v3 两个缺口：per-CPU capacity 频率参考在 policy 创建时设定一次、boost 之后不再更新；以及「关闭 boost 后回不去」。

12-02 与今日 Felipe 的数据为该问题增加一个厂商平台实例：SCMI cpufreq 的 boost 频率步进存在且固件可授予，但未打补丁的 schedutil 从不选择它；关闭 boost 后 `scaling_max_freq`/`cpuinfo_max_freq` 不回落，与系列描述的两个症状均吻合。今日的实测进一步表明：在带 v3 backport 的内核上，schedutil 确实会请求 boost 步进并在 boost 关闭后回到非 boost 最高频率；但测试内核还叠加了与本系列无关的 cpufreq pressure 刷新补丁，且发行版内核为 7.3.6（v3 以 backport 形式存在），不是主线上的 v3 纯补丁验证。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-011-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261202-011</a>）v3 仍两补丁：1/2 用「频率表最高值」与 `cpuinfo.max_freq` 较大者 seed capacity freq ref，让 schedutil 从 policy 创建起就知道最高可用频率；2/2 无条件跟踪频率表最高非 boost 频率（`max_base_freq`），有 boost 频率时用「频率表最高 / `max_base_freq`」控制 boost 值、关闭 boost 时回落，无 boost 频率时回退 `cpuinfo->max_freq`。`Fixes: db80ad776cd2`。

此前 Zhongqiu 对 2/2 的三点意见（尚未见 v4 回应）：changelog 描述 `6e39ba4e5a82` 影响；2/2 前置且自包含以便 backport；改用 `has_boost` 标志（`if (has_boost || policy->cpuinfo.max_freq < max_freq)`）替代新增仅频率表驱动使用的成员。今日 Felipe 的邮件未提出新的代码方案，仅报告在发行版 v3 backport 上的实测结果并给出 `Tested-by`（注明「With the caveat above about the extra change」），并提到 `Assisted-by: Claude Fable 5.2`。

测试方法（今日原文）：schedutil on policy4、AC 供电、`openssl speed -evp sha256`（16 KiB blocks，10 s）绑定 CPU 4，依次 boost 0 → 1 → 0：

```
  boost  time_in_state ticks   throughput     scaling_max_freq
         at 4012800 kHz        (1000 B/s)
  0      +0                    2426139        3417600
  1      +997                  2838657        4012800
  0      +0                    2423797        3417600
```

## 版本演进与当前进展

*current_version: v3（2026-09-29，`<20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com>`，2 补丁）*。

- v2（09-08）：运行时尽量不依赖 `cpuinfo_max_freq` + 修复关闭 boost 后无法回落；Oleg 曾给 `Tested-by`。
- v3（09-29）：drop `max_table_freq`、新增取频率表最大频率 helper、`policy_set_boost` 判断改「是否有 boost 频率」、`Fixes:` 改 `db80ad776cd2`。
- 09-30：Oleg 基于 v3 复测并给新 `Tested-by`；10-11：Zhongqiu 提三点意见，倾向需要 v4；12-02：Felipe 给 Snapdragon X1E 平台症状数据并愿测试。
- **2026-12-07（今天）**：Felipe 在同一 Snapdragon X1E-80-100 平台给出带 v3 backport 的 7.3.6 发行版内核实测数据（boost 开关与频率回落均符合预期）并给出 `Tested-by`；同时明确披露测试内核含额外 cpufreq pressure 刷新改动、未单独验证纯 v3。原 v3 补丁未见 v4 发出，Zhongqiu 的意见仍未获回应。

## Maintainer 意见与讨论焦点

- **Felipe Infante de Castro（测试者/报告者）**：今日在 Surface Laptop 7 15"（X1E-80-100，scmi-cpufreq）上基于 v3 backport 给出 `Tested-by` 与 boost 0/1/0 数据，支持「schedutil 请求 boost 步进 + boost 关闭后回落」；同时如实注明测试内核含额外 pressure 刷新改动（`capacity_freq_ref` 在 DT boot 时高于 `policy->max`），因此不算对纯 v3 的隔离验证。
- **Zhongqiu Han（Qualcomm，多次复测/二分定位 `db80ad776cd2`，非 cpufreq 维护者）**：10-11 提出 changelog、补丁顺序/自包含与 `has_boost` 替代实现三点意见；本日无新回复，仍未见 v4 响应。
- **Oleg Keri（测试者）**：09-30 已基于 v3 给 `Tested-by`（Lenovo Yoga Slim 7x Gen 11）；本日无新回复。
- **cpufreq 维护者（Rafael Wysocki / Viresh Kumar）**：仍未表态。无 NAK。
- 本日讨论焦点是测试覆盖的边界：新 `Tested-by` 来自发行版 backport 且附带额外改动，能增强信心但不能替代对主线 v3 的复测；Zhongqiu 的结构性 review 意见仍是代码层面的未决点。

## 合入评估

*likelihood=medium*。方向正确、已有 Oleg 的 v3 `Tested-by` 与今天新增的 Snapdragon X1E 独立平台实测，症状与修复后行为均被验证；但 Zhongqiu 的 v4 修改意见（`has_boost` 替代实现、2/2 前置自包含、changelog 补 `6e39ba4e5a82` 影响）仍未被响应，cpufreq 维护者尚未收取，且今日数据来自带额外改动的发行版 backport。*blocking_issues*：① 需按 Zhongqiu 意见发 v4；② 尚缺 cpufreq 维护者最终 review/收取；③ 需在纯 v3 或 v4 上确认不带额外 pressure 刷新补丁时的行为（Felipe 已注明未测）。*next_action*：作者发 v4 并请 Felipe/Oleg 复测；等 Rafael/Viresh review 收取。

## 效果评估

- **Felipe 今日数据（Microsoft Surface Laptop 7 15"，X1E-80-100，scmi-cpufreq，发行版 7.3.6 + v3 backport，boost 0→1→0）**：`time_in_state` 在 4012800 kHz：+0 → +997 → +0；吞吐（`openssl speed -evp sha256`，16 KiB blocks，10 s，绑 CPU 4，单位 1000 B/s）：2426139 → 2838657 → 2423797；`scaling_max_freq`：3417600 → 4012800 → 3417600；`cpuinfo_max_freq` 三步均 4012800。即 boost 开启时 schedutil 请求的 boost 步进约为非 boost 的 **+17.0%**（两频率之比），关闭后回落。数据为单机单次测量，且测试内核含额外的 cpufreq pressure 刷新改动。
- **Felipe 12-02 原症状数据（未打补丁的 7.3.6）**：policy4/policy8 有 4012800 kHz boost 步进高于 3417600；schedutil 从不请求超过 3417600，而 performance governor 请求 4012800 且固件批准（pinned loop 快 17%，Geekbench 6.7.1 单核 2518→2839）；boost 写回 0 后 `scaling_max_freq`/`cpuinfo_max_freq` 仍为 4012800 直到重启。
- **Oleg 的 sysfs 实测（09-30，沿用）**：boost 关闭回 4032000、开启 4723200、再关回 4032000，确认 v3 下回落行为正确。

## 我可以参与的点

- **testing**：在主线树上用纯 v3（不带发行版额外 pressure 刷新改动）于 Snapdragon X1E 或类似 SCMI 平台复测 boost 0→1→0 的 `scaling_max_freq`、`time_in_state` 与吞吐，给出可归因于 v3 的数据并回帖 `Tested-by`。
- **testing**：在 amd-pstate/intel_pstate/SCMI 等不同驱动上基于下一版（v4）验证 boost 开关与回落行为，尤其关注 `capacity_freq_ref` 在 DT 系统 boot 时高于 `policy->max` 的交互。
- **review**：评估 Zhongqiu 的 `has_boost` 方案与作者 v3 `max_base_freq` 方案在「频率表只含 boost 频率」「无 boost 频率」「policy 重建」等边界的等价性，帮助作者定 v4。

## 参考链接

- v3 cover: https://lore.kernel.org/all/20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com/
- Felipe 前日复现数据（被回复消息）: https://lore.kernel.org/all/20261202034437.39897-1-felipe.infante.de.castro@gmail.com/
- Felipe 今日实测与 Tested-by: https://lore.kernel.org/all/20261207000213.13667-1-felipe.infante.de.castro@gmail.com/
- Zhongqiu 10-11 review: 未获取到（前日文章记录，今日缓存无该 msgid）
- stable backport: 未获取到
