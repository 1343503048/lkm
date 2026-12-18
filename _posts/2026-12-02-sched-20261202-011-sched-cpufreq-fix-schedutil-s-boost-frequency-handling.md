---
id: sched-20261202-011
date: '2026-12-02'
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
  review_outcome: Oleg 10-30 复测 Tested-by；Zhongqiu 10-11 提 has_boost 替代实现与重排意见；12-02
    Felipe 给 Snapdragon X1E 数据
upstream_commit: null
fixes_commit: db80ad776cd2
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需按 Zhongqiu 意见发 v4（has_boost 替代实现、2/2 前置自包含、changelog 补 6e39ba4e5a82 影响）
  - 尚缺 cpufreq 维护者最终 review/收取
  - 新平台数据最好在 v4 上复测确认
  next_action: 作者发 v4 并请 Felipe/Oleg 复测；等 Rafael/Viresh review 收取
contribution_opportunities:
- kind: testing
  description: 在 amd-pstate/intel_pstate/SCMI 等驱动验证下一版 boost 开关与回落行为并回帖 Tested-by
- kind: review
  description: 评估 has_boost 方案与 max_base_freq 方案在各频率表边界下的等价性
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260929-004
- sched-20260930-012
- sched-20261011-005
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
- sched-20261202（今天）：**Felipe Infante de Castro 在 Qualcomm Snapdragon X1E-80-100（Microsoft Surface Laptop 7 15"，scmi-cpufreq，kernel 7.3.6）上给出新的独立复现数据**——policy4/policy8 有一个 4012800 kHz boost 步进高于 3417600；boost 开启时 schedutil 从不请求超过 3417600，而 performance governor 请求 4012800 且固件批准（pinned loop 快 17%，Geekbench 6.7.1 单核 2518→2839）；`cpuinfo_avg_freq` 始终读 3417600；boost 写回 0 后 `scaling_max_freq` 与 `cpuinfo_max_freq` 仍停在 4012800 直到重启。作者表示症状与该系列描述一致，愿意在新版本上测试。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/18/sched-20260918-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260918-005</a> / <a class="article-ref" href="/lkm/2026/09/21/sched-20260921-007-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20260921-007</a>）schedutil 在关闭 boost 后频率无法回落到非 boost 值：commit `538b0188da46` 给 `cpuinfo->max_freq` 加了「只向上更新」guard，其后 `db80ad776cd2` 又删掉驱动默认 `policy->max = max_freq` 赋值，使该单向 guard 成为 cpuinfo max（进而 policy max）更新的唯一路径，boost 关闭后两者被钉在 boost 频率。v3 两个缺口：per-CPU capacity 频率参考在 policy 创建时设定一次、boost 之后不再更新；以及「关闭 boost 后回不去」。

本日 Felipe 的数据为该问题增加一个厂商平台实例：SCMI cpufreq 的 boost 频率步进存在且固件可授予，但 schedutil 从不选择它；同时关闭 boost 后 `scaling_max_freq`/`cpuinfo_max_freq` 不回落，与系列描述的两个症状均吻合。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/10/11/sched-20261011-005-sched-cpufreq-fix-schedutil-s-boost-frequency-handling.html">sched-20261011-005</a>）v3 仍两补丁：1/2 用「频率表最高值」与 `cpuinfo.max_freq` 较大者 seed capacity freq ref，让 schedutil 从 policy 创建起就知道最高可用频率；2/2 无条件跟踪频率表最高非 boost 频率（`max_base_freq`），有 boost 频率时用「频率表最高 / `max_base_freq`」控制 boost 值、关闭 boost 时回落，无 boost 频率时回退 `cpuinfo->max_freq`。`Fixes: db80ad776cd2`。

此前 Zhongqiu 对 2/2 的三点意见（尚未见 v4 回应）：changelog 描述 `6e39ba4e5a82` 影响；2/2 前置且自包含以便 backport；改用 `has_boost` 标志（`if (has_boost || policy->cpuinfo.max_freq < max_freq)`）替代新增仅频率表驱动使用的成员。本日 Felipe 的邮件未提出新的代码方案，仅提供平台复现数据并表示可测试 revision。

## 版本演进与当前进展

*current_version: v3（2026-09-29，`<20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com>`，2 补丁）*。

- v2（09-08）：运行时尽量不依赖 `cpuinfo_max_freq` + 修复关闭 boost 后无法回落；Oleg `Tested-by`。
- v3（09-29）：drop `max_table_freq`、新增取频率表最大频率 helper、`policy_set_boost` 判断改「是否有 boost 频率」、`Fixes:` 改 `db80ad776cd2`。
- 09-30：Oleg 基于 v3 复测并给新 `Tested-by`；10-11：Zhongqiu 提三点意见，倾向需要 v4。
- 2026-12-02（今天）：Felipe 给 Snapdragon X1E 平台数据并愿测试；尚无 v4/维护者回复。

## Maintainer 意见与讨论焦点

- **Zhongqiu Han（Qualcomm，多次复测/二分定位 `db80ad776cd2`，非 cpufreq 维护者）**：10-11 提出 changelog、补丁顺序/自包含与 `has_boost` 替代实现三点意见；本日无新回复。
- **Oleg Keri（测试者）**：09-30 已基于 v3 给 `Tested-by`（Lenovo Yoga Slim 7x Gen 11）；本日无新回复。
- **Felipe Infante de Castro（测试者/报告者）**：在 Snapdragon X1E 上确认 schedutil 不用 boost 步进与关闭 boost 不回落的症状，愿参与后续版本测试（其分析注明由 AI 助手协助）。
- **cpufreq 维护者（Rafael Wysocki / Viresh Kumar）**：仍未表态。无 NAK。

## 合入评估

*likelihood=medium*。方向正确、已有 Oleg 的 v3 `Tested-by` 与今日 Snapdragon X1E 独立数据，症状多平台复现；但 Zhongqiu 的 v4 修改意见（`has_boost` 替代实现、2/2 前置自包含、changelog 补 `6e39ba4e5a82` 影响）仍未被响应，cpufreq 维护者尚未收取。*blocking_issues*：① 需按 Zhongqiu 意见发 v4；② 尚缺 cpufreq 维护者最终 review/收取；③ 新平台数据（Snapdragon X1E）最好由作者在 v4 上复测确认。*next_action*：作者发 v4 并请 Felipe/Oleg 复测；等 Rafael/Viresh review 收取。

## 效果评估

- **Felipe 的 Snapdragon X1E-80-100 数据**（Microsoft Surface Laptop 7 15"，scmi-cpufreq，kernel 7.3.6，boost 开启）：policy4/policy8 列出 4012800 kHz boost 步进（高于 3417600）；schedutil 从不超过 3417600；performance governor 请求 4012800 且固件授予，pinned loop 快 **17%**（两频率之比），**Geekbench 6.7.1 单核 2518→2839**；`cpuinfo_avg_freq` 始终 3417600；boost 写回 0 后 `scaling_max_freq`/`cpuinfo_max_freq` 仍为 4012800 直到重启。该数据直接印证症状，未在补丁版本上测得。
- **Oleg 的 sysfs 实测（09-30，沿用）**：boost 关闭回 4032000、开启 4723200、再关回 4032000，确认 v3 下回落行为正确。
- **Zhongqiu SM8850（09-22）**：二分定位问题由 `db80ad776cd2` 引入。

## 我可以参与的点

- **testing**：在是否含 boost 频率的不同 cpufreq 驱动（amd-pstate/intel_pstate/SCMI）上基于下一版验证 boost 开关与回落行为，并回帖补 `Tested-by`；如能拿到 Snapdragon X1E 或类似平台，可协助验证 schedutil 是否正确选择 4012800。
- **review**：评估 Zhongqiu 的 `has_boost` 方案与作者 v3 `max_base_freq` 方案在「频率表只含 boost 频率」「无 boost 频率」「policy 重建」等边界的等价性，帮助作者定 v4。

## 参考链接

- v3 cover: https://lore.kernel.org/all/20260929-schedutil-boost-frequency-handling-v3-0-68de169498c7@oss.qualcomm.com/
- Zhongqiu 10-11 review: 未获取到（前日文章记录，今日缓存无该 msgid）
- Felipe Snapdragon X1E 测试数据（今天）: https://lore.kernel.org/all/20261202034437.39897-1-felipe.infante.de.castro@gmail.com/
