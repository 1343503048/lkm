---
id: sched-20261217-023
date: '2026-12-17'
subject: 'sched/cpufreq: Improve update_hw_load_avg() comments'
subsystem: sched
type: fix
status: merged_tip
severity: none
thread_root_msgid: <179750475403.3929465.9360280146344342216.tip-bot2@tip-bot2>
lore_url: https://lore.kernel.org/all/179750475403.3929465.9360280146344342216.tip-bot2@tip-bot2/
authors:
- Ingo Molnar
maintainers_involved:
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: 225ee624ae3a8f070d51f99429a895faa3de765c
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 无需推进；随 tip/sched/core 进入主线
contribution_opportunities: []
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 2
related_articles: []
tags:
- cpufreq
- thermal
title: 'sched/cpufreq: Improve update_hw_load_avg() comments'
layout: article
---

## TL;DR
Ingo Molnar 提交并被 tip-bot2 合入 `tip/sched/core` 的纯注释改进：修正 `kernel/sched/pelt.c` 中 `update_hw_load_avg()` 上方注释的拼写、语法、大小写、空格与措辞，删除注释与函数定义之间多余空行；同时把描述精确化为「util_avg is not supported and is meaningless」及「delta capacity = actual capacity - capped capacity of a CPU due to a HW event」。无功能变化（kernel/sched/pelt.c +9/−9）；今日 tip-bot2 先发 Commit-ID `1cbf1dad77b3`，21:59 重新通知更新后的 Commit-ID `225ee624ae3a8f070d51f99429a895faa3de765c`（CommitterDate 14:54:00）。

## 背景与问题
`kernel/sched/pelt.c` 的 `update_hw_load_avg()`（`CONFIG_SCHED_HW_PRESSURE` 下）上方注释存在拼写/语法/大小写/空格与措辞不一致问题，且「util_avg and runnable_load_avg are not supported and meaningless」的表述与现状不符，需要澄清 HW pressure 用 load_avg 跟踪、util_avg 不受支持且无意义，以及「delta capacity」的确切定义。

## 技术方案
仅修改 `kernel/sched/pelt.c` 中 `update_hw_load_avg()` 上方注释（+9/−9）：

```diff
- * hardware:
+ * Hardware:
...
- *   util_avg and runnable_load_avg are not supported and meaningless.
+ *   util_avg is not supported and is meaningless.
...
- * Unlike rt/dl utilization tracking that track time spent by a cpu
- * running a rt/dl task through util_avg, the average HW pressure is
- * tracked through load_avg. This is because HW pressure signal is
- * time weighted "delta" capacity unlike util_avg which is binary.
- * "delta capacity" =  actual capacity  -
- *			capped capacity a cpu due to a HW event.
+ * Unlike RT/DL utilization tracking that track time spent by a CPU
+ * running a RT/DL task through util_avg, the average HW pressure is
+ * tracked through load_avg. This is because the HW pressure signal is
+ * a time weighted "delta" capacity, unlike util_avg, which is binary.
+ *
+ *   "delta capacity" =  actual capacity  -
+ *			 capped capacity of a CPU due to a HW event.
  */
-
 int update_hw_load_avg(u64 now, struct rq *rq, u64 capacity)
```

无设计取舍、无逻辑改动。

## 版本演进与当前进展
*current_version: 单 commit（Ingo Molnar，AuthorDate 2026-12-17 11:43:23 +0100；tip-bot2 18:52 首次通知 `1cbf1dad77b33b6a63de4821d86c4a71c60572cc`，21:59 通知更新为 `225ee624ae3a8f070d51f99429a895faa3de765c`，CommitterDate 14:54:00）*。

- 2026-12-17 18:52：tip-bot2 发 `[tip: sched/core] sched/cpufreq: Improve update_hw_load_avg() comments`（Commit-ID `1cbf1dad77b3`）。
- 2026-12-17 21:59：tip-bot2 再次通知同主题，Commit-ID 为 `225ee624ae3a8f070d51f99429a895faa3de765c`，已在 `tip/sched/core` 上更新。

## Maintainer 意见与讨论焦点
由 sched 维护者 Ingo Molnar 直接提交并进入 `tip/sched/core`，Cc 了 Peter Zijlstra、Vincent Guittot、Lukasz Luba、Qais Yousef 与 LKML；无 review 争议（纯注释改进），今日缓存无额外讨论。

## 合入评估
*likelihood=merged*。已合入 `tip/sched/core`，*merged_branch=tip/sched/core*，upstream_commit 为 `225ee624ae3a8f070d51f99429a895faa3de765c`（21:59 更新后的 Commit-ID）。无阻塞项；等待随 tip/sched/core 进入主线，纯注释改动一般无需 stable。

## 效果评估
无性能数据、无测试数据；纯注释文本改进，无运行时影响。

## 我可以参与的点
当前阶段暂无明显参与空间（已合入 tip/sched/core 的纯注释修正），持续观察后续 sched/pelt 与 HW pressure 相关改动即可。

## 参考链接
- tip-bot2 通知（18:52）: https://lore.kernel.org/all/179750475403.3929465.9360280146344342216.tip-bot2@tip-bot2/
- tip-bot2 更新通知（21:59）: https://lore.kernel.org/all/179751596300.3929465.7101548033126894498.tip-bot2@tip-bot2/
- Gitweb (tip commit): https://git.kernel.org/tip/225ee624ae3a8f070d51f99429a895faa3de765c
- stable backport: 未获取到
