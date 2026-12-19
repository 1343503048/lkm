---
id: sched-20261218-018
date: 2026-12-18
subject: 'sched/core: Renumber WF_MIGRATED and WF_RQ_SELECTED consecutively'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261217162921.665049-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261217162921.665049-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261217162921.665049-1-jpiecuch@google.com>
  date: 2026-12-18
  summary: WF_CURRENT_CPU/MIGRATED 位互换使 MIGRATED 与 RQ_SELECTED 相邻同序，Clang 折叠单指令；依赖
    v3 系列
  review_outcome: Peter Zijlstra 当日 Acked-by
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 随 v3 系列经 sched_ext/for-7.5 收取
contribution_opportunities: []
generated_at: '2026-12-19T15:30:00'
source_email_count: 3
related_articles:
- sched-20261217-029
tags:
- sched_ext
title: 'sched/core: Renumber WF_MIGRATED and WF_RQ_SELECTED consecutively'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>：Kuba Piecuch 的 2 补丁系列修 `SCX_ENQ_CPU_SELECTED` 经 wakelist 投递丢失：`task_struct` 新增 `sched_rq_selected` 位跨 wakelist 传递 `WF_RQ_SELECTED`（Tejun Acked-by、Andrea Reviewed-by）。
- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-004-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261201-004</a>：v3 发出，Tejun 再次请求经 sched_ext 收取。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-029-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261217-029</a>：Kuba 给出多编译器代码生成测试——`WF_RQ_SELECTED` 与 `WF_CURRENT_CPU` 位互换可使 Clang 折叠出完整收益但 GCC 略退化；2-bit bitfield + `FIELD_GET()` 方案两者都优。**Peter Zijlstra 回应：`FIELD_*()` 过度、让 GCC 自己变聪明，但要求发 follow-up 补丁重排 flags**（"please send a follow up patch that renumbers the flags"）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-018-sched-core-renumber-wf-migrated-and-wf-rq-selected-consecutive.html">sched-20261218-018</a>（今天）：**该 follow-up 补丁发出**（`[PATCH sched_ext/for-7.5]`）：`WF_CURRENT_CPU` 0x40→0x20、`WF_MIGRATED` 0x20→0x40，使 `WF_MIGRATED` 与 `WF_RQ_SELECTED`（0x80）按 `task_struct` bitfield 同序相邻——Clang 可把两处打包/解包折叠成单条 shift+mask/bitfield 指令；`WF_RQ_SELECTED` 保持 bit 7 避免 GCC 在 `ttwu_queue_wakelist()` 的代码生成回退。**Peter Zijlstra 当日 Acked-by**。同时 Kuba 在 v3 1/2 线程确认会以 `sched_ext/for-7.5` 为目标跟进。

## 背景与问题

`__ttwu_queue_wakelist()` 与 `sched_ttwu_pending()` 经 `task_struct` 相邻位域（`sched_remote_wakeup:1`、`sched_rq_selected:1`）传递 `WF_MIGRATED` 与 `WF_RQ_SELECTED`。v3 系列的代码生成测试（GCC 12.5-15.2、Clang 19.1/21.1 x86_64 + Clang arm64/riscv64）显示：位序对齐后 Clang 恢复到 pre-patch 指令数，但 GCC 不自行折叠且 `ttwu_queue_wakelist()` 略退化；2-bit `sched_wake_flags` + `FIELD_GET()/FIELD_PREP()` 可两者兼优。Peter 否决 bitfield 重构（过度设计），采纳重排方案。

## 技术方案

单补丁（`kernel/sched/sched.h` +6/−2，无功能变化）：

- `WF_CURRENT_CPU` 0x40 → 0x20；`WF_MIGRATED` 0x20 → 0x40；`WF_RQ_SELECTED` 保持 0x80。
- 效果：`WF_MIGRATED`（bit 6）与 `WF_RQ_SELECTED`（bit 7）相邻且与 `task_struct::{sched_remote_wakeup, sched_rq_selected}` 位域同序——Clang 在 `__ttwu_queue_wakelist()`/`sched_ttwu_pending()` 把标志提取/打包折叠为单条指令；`WF_RQ_SELECTED` 留在 bit 7 避免 GCC 在 `ttwu_queue_wakelist()` 的回退。
- 目标分支 `sched_ext/for-7.5`：补丁依赖 v3 系列（"Preserve WF_RQ_SELECTED across queued wakeups"，`77a227669756`）。
- 补丁正文披露 AI coding assistant 辅助、作者审阅验证。

## 版本演进与当前进展

*current_version: v1（follow-up 单补丁，2026-12-18，`<20261217162921.665049-1-jpiecuch@google.com>`，Peter 当日 Acked-by）*

- 依赖链：v3 系列（WF_RQ_SELECTED 传递）→ 本补丁（重排位序）。补丁附 Peter 12-17 要求重排的原邮件 Link。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra**：12-17 否决 `FIELD_*()` 方案（代码不好看、等 GCC 进化），要求 follow-up 重排——**12-18 对重排补丁给 `Acked-by`**。
- Kuba 在 v3 1/2 线程确认（12-18 00:17）将以 `sched_ext/for-7.5` 为目标发 follow-up（当日兑现）。
- 无分歧。

## 合入评估

*likelihood=merged*（在途）：Peter 当日 `Acked-by`；目标分支明确 `sched_ext/for-7.5`；无功能变化、依赖已具备收取条件。*next_action*：随 v3 系列一起经 sched_ext 树收取。*status=under_review*（Acked 待收取）。

## 效果评估

无当日新数据；代码生成收益沿用 v3 测试结论（12-17）：Clang 在位序对齐后 `sched_ttwu_pending()` 与 `ttwu_queue_wakelist()` 回到 pre-patch 指令数；GCC 保持现状（无进一步回退）。指令数级别的优化，无端到端 benchmark（属代码生成微优化，未见整机数据——为作者陈述，未提供整机数字）。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁已 Acked、路径明确。GCC 侧「等编译器自己变聪明」的后续（若未来 GCC 折叠 bitfield，重排可再简化）属长期观察项。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261217162921.665049-1-jpiecuch@google.com/
- Peter 的 Acked-by: https://lore.kernel.org/all/20261217163712.GL2160990@noisy.programming.kicks-ass.net/
- Peter 12-17 要求重排的原帖: https://lore.kernel.org/all/20261217144841.GK2160990@noisy.programming.kicks-ass.net/
- Kuba 的跟进确认: https://lore.kernel.org/all/20261217161652.452133-1-jpiecuch@google.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-029-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261217-029</a>
- tip-bot commit: 未获取到
