---
id: sched-20261217-022
date: '2026-12-17'
subject: 'sched/cpufreq: Fix typos, grammar and a stale function name in the CONFIG_SCHED_HW_PRESSURE
  help text'
subsystem: sched
type: fix
status: merged_tip
severity: none
thread_root_msgid: <179750475436.3929465.9204261203712411680.tip-bot2@tip-bot2>
lore_url: https://lore.kernel.org/all/179750475436.3929465.9204261203712411680.tip-bot2@tip-bot2/
authors:
- Ingo Molnar
maintainers_involved:
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: 152de753e0289460245cbd68b4dac57f05eaccd2
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 无需推进；随 tip/sched/core 进入主线，纯 help 文本修正一般不需 stable
contribution_opportunities: []
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 2
related_articles: []
tags:
- cpufreq
- thermal
title: 'sched/cpufreq: Fix typos, grammar and a stale function name in the CONFIG_SCHED_HW_PRESSURE
  help text'
layout: article
---

## TL;DR
Ingo Molnar 提交并被 tip-bot2 合入 `tip/sched/core` 的文档/帮助文本修正：修正 `init/Kconfig` 中 `CONFIG_SCHED_HW_PRESSURE` 帮助文本的语法，并把过时的 `arch_scale_thermal_pressure()` 函数名更新为 `arch_scale_hw_pressure()`（该函数在 `d4dbc991714ee` "sched/cpufreq: Rename arch_update_thermal_pressure() => arch_update_hw_pressure()" 中已重命名）。改动为纯文案（init/Kconfig +5/−4），无功能变化；今日 tip-bot2 先发一次 commit ID `d07ccd50f53c`，21:59 重新通知更新后的 Commit-ID `152de753e0289460245cbd68b4dac57f05eaccd2`（CommitterDate 14:53:22）。

## 背景与问题
`CONFIG_SCHED_HW_PRESSURE` 的 Kconfig help 文本存在语法问题（"capacity resulted from" 应为 "capacity resulting from"），并引用了旧函数名 `arch_scale_thermal_pressure()`，而前序 commit `d4dbc991714ee` 已将其重命名为 `arch_scale_hw_pressure()`，导致帮助文本与实际架构需要实现的接口不一致。

## 技术方案
仅修改 `init/Kconfig` 的 `config SCHED_HW_PRESSURE` help（+5/−4）：

```diff
-	  that reflects the reduction in CPU compute capacity resulted from
-	  HW throttling. HW throttling occurs when the performance of
-	  a CPU is capped due to high operating temperatures as an example.
+	  that reflects the reduction in CPU compute capacity resulting
+	  from HW throttling. HW throttling occurs when the performance
+	  of a CPU is capped, for example due to high operating
+	  temperatures.
...
-	  arch_update_hw_pressure() and arch_scale_thermal_pressure().
+	  arch_update_hw_pressure() and arch_scale_hw_pressure().
```

无设计取舍、无代码逻辑变化，仅刷新帮助文本措辞与函数名。

## 版本演进与当前进展
*current_version: 单 commit（Ingo Molnar，AuthorDate 2026-12-17 11:12:07 +0100；tip-bot2 18:52 首次通知 `d07ccd50f53ca8fffc6f4800060ccab308fd831d`，21:59 通知 commit ID 更新为 `152de753e0289460245cbd68b4dac57f05eaccd2`，CommitterDate 14:53:22）*。

- 2026-12-17 18:52：tip-bot2 发 `[tip: sched/core] sched/cpufreq: Fix typos, grammar and a stale function name in the CONFIG_SCHED_HW_PRESSURE help text`（Commit-ID `d07ccd50f53c`）。
- 2026-12-17 21:59：tip-bot2 再次通知同主题，Commit-ID 为 `152de753e0289460245cbd68b4dac57f05eaccd2`（说明该 commit 在 tip 分支上被 amend/重提交），已合入 `tip/sched/core`。

## Maintainer 意见与讨论焦点
该 commit 由 sched 维护者 Ingo Molnar 直接提交并进入 `tip/sched/core`，Cc 了 Peter Zijlstra、Vincent Guittot、Lukasz Luba、Qais Yousef 与 LKML；无 review 争议（纯文案修正），今日缓存无额外讨论。

## 合入评估
*likelihood=merged*。已由 tip-bot2 合入 `tip/sched/core`，*merged_branch=tip/sched/core*，upstream_commit 为 `152de753e0289460245cbd68b4dac57f05eaccd2`（21:59 更新后的 Commit-ID）。无阻塞项，无需后续推进（等待随 tip/sched/core 进入主线并评估是否需要 stable 回合——纯 help 文本修正通常不需 stable）。

## 效果评估
无性能数据、无测试数据；纯 Kconfig 帮助文本语法与函数名修正。

## 我可以参与的点
当前阶段暂无明显参与空间（已合入 tip/sched/core 的纯文案修正），持续观察后续 sched/cpufreq / SCHED_HW_PRESSURE 相关改动即可。

## 参考链接
- tip-bot2 通知（18:52）: https://lore.kernel.org/all/179750475436.3929465.9204261203712411680.tip-bot2@tip-bot2/
- tip-bot2 更新通知（21:59）: https://lore.kernel.org/all/179751596329.3929465.3776745317146829231.tip-bot2@tip-bot2/
- Gitweb (tip commit): https://git.kernel.org/tip/152de753e0289460245cbd68b4dac57f05eaccd2
- 引用的重命名 commit: 未获取到其邮件 msgid（tip commit 正文给出 `d4dbc991714ee`）
- stable backport: 未获取到
