---
id: sched-20261125-022
date: '2026-11-25'
subject: 'sched/stats: Fix run_delay over-count for tasks parked on the runqueue while
  blocked'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122121823.2572209-1-albin_yang@163.com>
lore_url: https://lore.kernel.org/all/20261122121823.2572209-1-albin_yang@163.com/
authors:
- Wei Yang
maintainers_involved: []
current_version: v3
patch_series:
- version: v1
  msgid: <20261025130740.3324391-1-albin_yang@163.com>
  date: '2026-10-25'
  summary: '!task_is_blocked() 门控，仅覆盖 proxy-migrated donor'
  review_outcome: Prateek 提议改用 is_blocked 方案
- version: v2
  msgid: <20261114092637.3206631-1-albin_yang@163.com>
  date: '2026-11-14'
  summary: 改 is_blocked 门控，主题放宽覆盖 proxy donor + DELAY_DEQUEUE
  review_outcome: Kayra 指出误删 Prateek 注释需恢复
- version: v3
  msgid: <20261122121823.2572209-1-albin_yang@163.com>
  date: '2026-11-22'
  summary: 恢复 sched_info_dequeue/enqueue 注释，无代码变化
  review_outcome: Kayra 复查 2-3 遍后给 Reviewed-by；待维护者 ack
upstream_commit: null
fixes_commit: b049b81bdff6
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 待 sched 维护者 ack 并确认 stable 回合范围
  - DELAY_DEQUEUE 的 v6.12 老版本过计需独立 sched_delayed 变体
  next_action: 等待维护者 ack；stable 回合需避开 is_blocked 缺失的 v6.12
contribution_opportunities:
- kind: testing
  description: 复现两套 reproducer 验证 run_delay 归零且正常场景仍增长
- kind: review
  description: 核对 is_blocked 清除时机与 last_queued 在三边界的一致性
- kind: testing
  description: 验证 stable 回合到缺失 is_blocked 的旧版本变体
generated_at: '2026-11-26T00:45:00+08:00'
source_email_count: 1
related_articles:
- sched-20261122-009
tags:
- proxy_execution
- eevdf
title: 'sched/stats: Fix run_delay over-count for tasks parked on the runqueue while
  blocked'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-009-sched-stats-fix-run-delay-over-count-for-tasks-parked-on-the.html">sched-20261122-009</a>：Wei Yang 的 v3 修复 `run_delay`（/proc/<tid>/schedstat 第 2 字段）统计高估：被「parked on the runqueue while blocked」的任务（proxy-exec donor 迁到 mutex owner 的 CPU，或 DELAY_DEQUEUE 睡眠者跨 CPU 迁移）在未带 `ENQUEUE_RESTORE` 重挂时，`sched_info.last_queued` 被武装，其 parked 时间随后被错误计入 run-queue wait。v3 以 `p->is_blocked` 为主要判据修正统计边界，作者给出两套 reproducer 数据证明两类高估均归零。已迭代三版、采纳 Prateek 的建议方案，待维护者 ack。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-022-sched-stats-fix-run-delay-over-count-for-tasks-parked-on-the.html">sched-20261125-022</a>（今天）：Kayra Cizmeci 在 v3 线程给出 Reviewed-by：「Technical stuff looks correct to me. I already checked it 2–3 times.」，表示已复查 2–3 次、认为技术内容正确；仍待 sched 维护者 ack 与 stable 范围确认。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-009-sched-stats-fix-run-delay-over-count-for-tasks-parked-on-the.html">sched-20261122-009</a>）任务在「blocked 状态下 parked 在 runqueue」有两种来源：

1. proxy-exec 下，blocked donor 迁到其 mutex owner 的 CPU（`proxy_needs_return()` 场景）；
2. DELAY_DEQUEUE 睡眠者跨 CPU 迁移后被重挂。

两者都经 `activate_task()` 在无 `ENQUEUE_RESTORE` 下重挂，武装了 `sched_info.last_queued`——尽管任务并不在等 CPU。这段 parked 时间随后被错误计为 run-queue wait：donor 唤醒被 `sched_info_dequeue()` 出队时、或 DELAY_DEQUEUE 任务真正运行时被 `sched_info_arrive()` 计时。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-009-sched-stats-fix-run-delay-over-count-for-tasks-parked-on-the.html">sched-20261122-009</a>）以 `p->is_blocked` 为主要判据：`sched_info_dequeue()` 在 blocked 时清零 `last_queued` 而不计费；`sched_info_enqueue()` 在 blocked 时每次入队都刷新时间戳，使最终戳落在真实唤醒点；`ttwu_runnable()` 在既有 `!task_on_cpu()` 守卫下显式补一次 `sched_info_enqueue()`，覆盖那些没有自身入队动作的唤醒。DELAY_DEQUEUE 睡眠者也带 `is_blocked`，故两类场景都被覆盖。`try_to_wake_up()` 里 `p == current` 的 early return 补注释说明为何无需 `sched_info_enqueue()`。

`Fixes: b049b81bdff6`（"sched: Handle blocked-waiter migration (and return migration)"）。改动集中在 kernel/sched/core.c 与 kernel/sched/stats.h。

## 版本演进与当前进展

*current_version: v3（2026-11-22，`<20261122121823.2572209-1-albin_yang@163.com>`）*。

- v1（2026-10-25）：用 `!task_is_blocked()` 门控，仅覆盖 proxy-migrated donor。
- v2（2026-11-14）：弃 v1 门控，改用 Prateek Nayak 提议的 `is_blocked` 方案；主题放宽为同时覆盖 proxy donor 与 DELAY_DEQUEUE。
- v3（2026-11-22）：恢复 v2 误删的 Prateek 在 `sched_info_dequeue()/enqueue()` 的注释，无代码变化。
- 今天（2026-11-25）：Kayra Cizmeci 复查后给出 Reviewed-by，无新代码版本。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：今日给出 `Reviewed-by: Kayra Cizmeci <kayracizmeci@gmail.com>`，说明已检查 2–3 遍、认为技术内容正确。
- **Prateek Nayak（前情，Suggested-by）**：提议并敲定 `is_blocked` 方案。
- 当日缓存无 sched 维护者（Peter/Ingo）表态；无 NAK、无分歧。

## 合入评估

*likelihood=high*。三版迭代、审阅者建议已采纳、附 `Fixes:` 与两套 reproducer 数据、今日再获 Kayra Reviewed-by，无争议。*blocking_issues*：待 sched 维护者 ack；DELAY_DEQUEUE 的 v6.12 老版本过计需独立的 `sched_delayed` 变体（作者已指明分开处理，故仅一个 `Fixes:` 避免 stable 机器错回合）。*next_action*：等待维护者 ack 并确认 stable 回合范围。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-009-sched-stats-fix-run-delay-over-count-for-tasks-parked-on-the.html">sched-20261122-009</a>）作者用双 CPU（CPU0/CPU1）实测（`run_delay` 为 /proc/<tid>/schedstat 字段 2）：

- proxy exec（donor 迁到 owner CPU，约 170 ms block）：unpatched 167.07–167.09 ms、5/5 迁移；patched 0.00 ms、20/20；same-cpu 对照 0.00 ms、0/5 未迁移。
- DELAY_DEQUEUE（睡眠者跨 CPU 迁移，约 150 ms sleep）：unpatched 147.94–147.99 ms、5/20；patched 0.00 ms、0/100。
- DELAY_DEQUEUE reproducer 自检可复现，且每轮约 40 ms run_delay 增长正常（计数器仍工作，非被关掉）。

今日无新增数据。

## 我可以参与的点

- **testing**：复现两套 reproducer（proxy exec 与 DELAY_DEQUEUE）验证 patched 内核 run_delay 归零，并确认 run_delay 对正常争抢 CPU 的可运行任务仍正常增长。
- **review**：核对 `is_blocked` 的清除时机与 `last_queued` 时间戳在 `sched_info_dequeue/enqueue/arrive` 三个边界的一致性，尤其是 blocked→wakeup→再入 blocked 的转换路径。
- **testing**：验证 stable 回合到缺少 `is_blocked` 的旧版本（如 v6.12）时的独立变体。

## 参考链接

- v3 lore thread: https://lore.kernel.org/all/20261122121823.2572209-1-albin_yang@163.com/
- Kayra Reviewed-by: https://lore.kernel.org/all/awa1x5cchk1kFUKE@scheduler.schedules/
- v2: https://lore.kernel.org/all/20261114092637.3206631-1-albin_yang@163.com/
- v1: https://lore.kernel.org/all/20261025130740.3324391-1-albin_yang@163.com/
