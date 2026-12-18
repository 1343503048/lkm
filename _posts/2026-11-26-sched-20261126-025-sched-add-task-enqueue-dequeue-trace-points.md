---
id: sched-20261126-025
date: '2026-11-26'
subject: 'sched: Add task enqueue/dequeue trace points'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261126130004.127155-1-gmonaco@redhat.com>
lore_url: https://lore.kernel.org/all/20261126130004.127155-2-gmonaco@redhat.com/
authors:
- Nam Cao
- Gabriele Monaco
maintainers_involved: []
current_version: v3
patch_series:
- version: v2
  msgid: null
  date: '2026-10-01'
  summary: DECLARE_TRACE sched_enqueue/sched_dequeue + GPL 导出；enqueue_task/dequeue_task/__block_task
    打点
  review_outcome: K Prateek Reviewed-by；Peter 质疑动机与 partial series，要求 RV 模型工件一致
- version: v3
  msgid: <20261126130004.127155-2-gmonaco@redhat.com>
  date: '2026-11-26'
  summary: 作为 18 补丁 v3 系列的 01/18 重发，代码与 v2 一致，trailer 补全
  review_outcome: 今日无新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 系列 cover 与其他补丁未在缓存中，无法确认动机说明是否补全
  - 历史维护者质疑（partial series、RV 模型工件一致性）是否解决不明
  - 今日无 review/ack
  next_action: 维护者评审 v3 系列；作者确认 cover 已说明动机与 RV 关系
contribution_opportunities:
- kind: review
  description: 审阅 dequeue_task() 打点时机与 DEQUEUE_DELAYED/返回 false 的语义
- kind: testing
  description: 测量 tracepoint 开关开销并验证 RV deadline monitor 消费
- kind: discussion
  description: 讨论是否脱离 RV 系列独立合入及 __block_task() 无 enabled 检查的取舍
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261001-011
- sched-20261002-004
- sched-20261003-002
- sched-20261004-005
- sched-20261012-020
tags:
- cfs
- sched_debug
title: 'sched: Add task enqueue/dequeue trace points'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/01/sched-20261001-011-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261001-011</a>：Gabriele Monaco（Red Hat）在 20 补丁 RFC 中首发该 tracepoint 补丁——在通用 `enqueue_task()`/`dequeue_task()`/`__block_task()` 路径加一对 `sched_enqueue`/`sched_dequeue` tracepoint 并 GPL 导出，方向由 Peter Zijlstra 建议、K Prateek Nayak 已 `Reviewed-by`；同日作为新 15 补丁系列的 01/15 再发 v2（`From: Nam Cao`），Peter 回帖说「不记得来龙去脉、其余补丁没发我、changelog 没说明动机——As is I'm clueless as to why we want this」。
- <a class="article-ref" href="/lkm/2026/10/02/sched-20261002-004-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261002-004</a>：Gabriele 解释用途——RV deadline monitor 建模 dl_server 从 idle 变成 ready、任务跨调度类 runqueue 移动；Peter 亮出「partial series 直接进 later pile」原则，并要求 RV 模型 `.c` 与 `.dot` 一致、文档折进 `.dot`。
- <a class="article-ref" href="/lkm/2026/10/03/sched-20261003-002-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261003-002</a>：讨论 RV 模型工件一致性（.dot 单源 + dot2c 扩展）与事件-tracepoint 映射手工维护的问题。
- <a class="article-ref" href="/lkm/2026/10/04/sched-20261004-005-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261004-005</a>：Steven Rostedt 入场，与 Peter 就内核文档格式（rst vs 纯文本）与 CC 礼仪公开分歧；tracepoint 本体不变。
- <a class="article-ref" href="/lkm/2026/10/12/sched-20261012-020-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261012-020</a>：Peter 的后续回帖仍集中在工具/格式牢骚，无代码层面反馈。
- sched-20261126（今天）：**该补丁以 `[PATCH v3 01/18]` 重发**（`From: Nam Cao`、`Signed-off-by: Gabriele Monaco`、`Suggested-by: Peter Zijlstra`、`Reviewed-by: K Prateek Nayak`、`Co-developed-by: Gabriele Monaco`）——正文内容与 v2 基本一致：`DECLARE_TRACE(sched_enqueue/sched_dequeue)`（`TP_PROTO(struct task_struct *tsk, int cpu)`）并 `EXPORT_TRACEPOINT_SYMBOL_GPL`；`enqueue_task()` 仅当 trace 启用且 `!(flags & ENQUEUE_DELAYED)` 时打点；`dequeue_task()` 保存 `p->sched_class->dequeue_task()` 返回值后、当 trace 启用且 `!(flags & DEQUEUE_SLEEP)` 时打点；`__block_task()` 开头补 `trace_sched_dequeue_tp()`。宿主系列现为 18 补丁的 v3（缓存中仅收到 01/18，cover 与其他补丁未获取到）；当日无新 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/10/01/sched-20261001-011-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261001-011</a> → 20261012-020）现有 sched tracepoint 覆盖事件语义（`sched_wakeup`/`sched_switch`/`sched_migrate_*`），缺一对「任务被放进/拿出 runqueue」的通用观察点；想看调度类无关层面的 runqueue 增删（含 `__block_task()` 这类不走 `dequeue_task()` 的路径）只能靠 kprobe 或改代码。该补丁的动机是 RV（Runtime Verification）deadline monitor：需要观测 dl_server 从 idle 到 ready、任务跨 scheduler runqueue 移动。补丁已辗转多个宿主系列（20 补丁 RFC → RV 10 补丁 → 15 补丁 v2 → 今天 18 补丁 v3），此前多次因「宿主系列变换导致上下文丢失」而让评审者难以追索动机。

## 技术方案

（承接 v2，v3 代码一致）：

- `include/trace/events/sched.h`：新增 `DECLARE_TRACE(sched_enqueue, TP_PROTO(struct task_struct *tsk, int cpu), TP_ARGS(tsk, cpu));` 与 `sched_dequeue` 同形；`kernel/sched/core.c` 中 `EXPORT_TRACEPOINT_SYMBOL_GPL(sched_enqueue_tp)`、`EXPORT_TRACEPOINT_SYMBOL_GPL(sched_dequeue_tp)`。
- `enqueue_task()`：入口处 `if (trace_sched_enqueue_tp_enabled() && !(flags & ENQUEUE_DELAYED)) trace_call__sched_enqueue_tp(p, cpu_of(rq));`。
- `dequeue_task()`：先存 `ret = p->sched_class->dequeue_task(rq, p, flags);`，再 `if (trace_sched_dequeue_tp_enabled() && !(flags & DEQUEUE_SLEEP)) trace_call__sched_dequeue_tp(p, cpu_of(rq)); return ret;`。
- `kernel/sched/sched.h` 的 `__block_task()`：开头补 `trace_sched_dequeue_tp(p, cpu_of(rq));`。
- 两处均先做 `trace_*_enabled()` 静态键判断以控制开销；diffstat 3 文件 +21/-1（v2 数据）。

## 版本演进与当前进展

*current_version: v3（2026-11-26，`<20261126130004.127155-2-gmonaco@redhat.com>`，系列 01/18）*。

- v1（`sched-20260831-010`）→ v2（`sched-20261001-011`，其原始 Message-ID 不在当前邮件缓存中，未获取到）→ v3（今天，18 补丁系列中的 01/18）。
- 评审历史：Peter 指出动机缺失与 partial series 问题后，Gabriele 补了 RV 用途说明；K Prateek 早已 `Reviewed-by`；Steven Rostedt 与 Peter 在文档格式/CC 礼仪上公开分歧（与 tracepoint 代码无关）。
- 今天：v3 重发（同一代码、trailer 更完整），缓存中未见任何新 review 回复。

## Maintainer 意见与讨论焦点

- 今日无维护者/评审者在缓存中回帖；无 NAK。
- 历史表态（延续到本版）：**Peter Zijlstra** 此前要求动机说明、反对 partial series 直接进主线（「partial series 直接进 later pile」），并对 RV 模型 `.dot` 单源/`dot2c` 生成提出要求；**Steven Rostedt** 支持文档走 docs.kernel.org/rst 的工作流，与 Peter 在格式/礼仪上分歧；**K Prateek Nayak** 早已给 `Reviewed-by`。
- 未决点：本补丁与 RV deadline monitor 的耦合程度（是否必须随整套 18 补丁走）；Peter 是否接受其进入主线；宿主系列变化再次可能带来追踪上下文的问题（cover 未在缓存中获取到，无法确认本版是否补足了动机说明）。

## 合入评估

*likelihood=medium*。补丁本体早已 `Reviewed-by`、代码面清晰，且 v3 trailer 完整；但补丁依赖 RV monitor 系列（v3 18 补丁）的整套叙事，Peter 此前明确质疑其动机与 partial series 方式，今日又无新 review，能否合入取决于系列 cover 是否补全动机与 Peter/维护者的接受度。

*blocking_issues*：① 系列 cover 与其他 17 枚补丁未在缓存中获取到（无法确认动机说明是否已按 Peter 要求补全）；② 历史遗留的维护者质疑（partial series、RV 模型工件一致性）是否已解决不明；③ 无今日 review/ack。

*next_action*：维护者（Peter/RV 维护者）评审 v3 系列；作者确认 cover 已说明动机与 RV 关系。

## 效果评估

- 无性能数据；新增 tracepoint 用 `trace_*_enabled()` 静态键控制开销（关闭时只有一次静态分支判断）。作者/评审者未提供开/关开销基准。

## 我可以参与的点

- **review**：审阅 `dequeue_task()` 中打点时机（在 `sched_class->dequeue_task()` 之后、仅非 `DEQUEUE_SLEEP`）与 `dequeue_task_fair()` 等类的行为（返回 false 时是否有语义差异，以及 `DEQUEUE_DELAYED` 场景的覆盖）。
- **testing**：在开启 tracepoint 的负载下测量开销（对照 `perf bench sched`/hackbench），并验证 RV deadline monitor 能正确消费 `sched_enqueue`/`sched_dequeue`。
- **discussion**：就「补丁是否应脱离 RV 系列独立合入」及 `__block_task()` 里无条件调用 `trace_sched_dequeue_tp()`（未加 enabled 检查是否可接受）给出意见。

## 参考链接

- v3 01/18: https://lore.kernel.org/all/20261126130004.127155-2-gmonaco@redhat.com/
- v3 cover（系列）: https://lore.kernel.org/all/20261126130004.127155-1-gmonaco@redhat.com/
- v2 补丁的 lore 链接: 未获取到（原始 msgid 不在缓存中）
- 前几日文章: <a class="article-ref" href="/lkm/2026/10/01/sched-20261001-011-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261001-011</a>、<a class="article-ref" href="/lkm/2026/10/02/sched-20261002-004-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261002-004</a>、<a class="article-ref" href="/lkm/2026/10/03/sched-20261003-002-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261003-002</a>、<a class="article-ref" href="/lkm/2026/10/04/sched-20261004-005-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261004-005</a>、<a class="article-ref" href="/lkm/2026/10/12/sched-20261012-020-sched-add-task-enqueue-dequeue-trace-points.html">sched-20261012-020</a>
