---
id: sched-20261127-014
date: '2026-11-27'
subject: 'sched_ext: Reenqueue IMMED tasks when a higher class wins the pick'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261125114932.3198836-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261125114932.3198836-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: 在 __schedule 统一 pick 路径新增 scx_settle_pick()，高类赢得 pick 时延迟 reenqueue IMMED
    任务；新增 immed_strand selftest
  review_outcome: Tejun 认可方案正确，提出可替代 wakeup_preempt 大部分覆盖面，转问 Peter
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter Zijlstra 尚未表态
  - scx_settle_pick 与 wakeup_preempt 路径职责边界需定论
  - 仍为 RFC 需转正式 PATCH
  next_action: 等待 Peter 回复，作者据意见决定范围并转正式补丁
contribution_opportunities:
- kind: testing
  description: SMT + core scheduling + sched_proxy_exec=0 跑 immed_strand，并补 RT/DL
    提升与带宽解除节流竞态测试
- kind: review
  description: 评估 scx_settle_pick 是否可替代 wakeup_preempt 大部分覆盖面及 __schedule 开销
- kind: discussion
  description: 给出统一 pick 后结算 vs 保留 wakeup_preempt_scx 的取舍分析
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-024
tags:
- sched_ext
- core_sched
title: 'sched_ext: Reenqueue IMMED tasks when a higher class wins the pick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）修 `SCX_ENQ_IMMED` 任务在「更高调度类赢得 pick」时滞留在本地 DSQ 的问题：IMMED 任务依赖 `rq->next_class` 与 `wakeup_preempt_scx()` 检测高优先级类即将运行，但多条路径（调度策略提升到 RT/DL、DL replenish、CFS/RT 带宽解除节流、ext dl_server 选到 SCX 任务后 RT 接管、core scheduling forced-idle 后的 RT 唤醒）绕过该钩子；开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部情况，未开启时没有机制处理。补丁 1 在 `__schedule()` 的统一 pick 路径后新增 `scx_settle_pick()`，当 SCX 启用、有 `nr_immed` 且有更高类赢得 pick 时调度延迟的本地 DSQ reenqueue，使 IMMED 任务回到 BPF scheduler；补丁 2 新增 `immed_strand` selftest（forced-idle + core scheduling 场景）。属 RFC，无当日评审回复。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>（今天）：**Tejun Heo 给出正面评审**——确认 `wakeup_preempt()` 确实漏掉「非唤醒」的调度类切换；认为方案「looks correct to me」，并指出它看起来可以取代 `wakeup_preempt()` 覆盖的大部分场景；随后把问题转给 Peter Zijlstra（「Peter, what do you think?」）。Peter 当日尚未回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）`SCX_ENQ_IMMED`（commit `98d709cba319`）依靠 `rq->next_class` 检测更高调度类即将接管 CPU：`rq_is_open()` 在 `next_class` 高于 ext 时拒绝 IMMED 插入，`wakeup_preempt_scx()` 在唤醒抬高 `next_class` 时调度 reenqueue。但多条路径让高优先级任务变为 runnable 或赢得 pick 时没有经过 `wakeup_preempt_scx()`，导致 IMMED 任务滞留于本地 DSQ 直到该高优先级任务自行让出 CPU：

1. `sched_setscheduler()` 或 PI boost 把排队中的任务提升为 RT/DL：`sched_change_end()` 对非 running 任务不调 `wakeup_preempt()`，`switched_to_rt()` 只 `resched_curr()`，`switched_to_dl()` 直接调 `wakeup_preempt_dl()`。
2. DL replenishment、CFS 带宽解除节流（partial 模式）、RT group 解除节流通过 enqueue 入队而不经过 `wakeup_preempt()`。
3. ext dl_server 选到 SCX 任务时 `rq->next_class` 变为 ext，尽管有 RT 任务在排队；server 用完预算后 RT 接管但不触发 wakeup。
4. core scheduling 下 forced-idle pick 把 `rq->next_class` 重置为 idle，而本地 DSQ 上仍有任务；之后的 RT 唤醒走 `wakeup_preempt_idle()` 而非 `wakeup_preempt_scx()`。

开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部这些情况；但 `CONFIG_SCHED_PROXY_EXEC=n` 或 `sched_proxy_exec=0` 时没有任何机制处理。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）

- **Patch 1 `sched_ext: Reenqueue IMMED tasks when a higher class wins`**：在 `__schedule()` 中 proxy 解析之后、所有 pick 都会经过的位置新增 `scx_settle_pick()`：当 SCX 启用、`nr_immed` 非零、且 `rq->next_class`（proxy execution 下取 donor 的类）高于 ext 时，调度一个延迟的本地 DSQ reenqueue。该 reenqueue 在上下文切换后运行，此时 `rq_is_open()` 为 false，IMMED 任务被退回 BPF scheduler。core-sched sibling 在各自的 `__schedule()` 中应用 remote pick，因此也被覆盖。原 `scx_proxy_reenqueue_retry()` 中的 IMMED 检查变为冗余并被移除。forced-idle CPU 仍不会 reenqueue IMMED 任务（与 `rq_is_open()` 在 forced idle 时返回 true 一致），本地 DSQ 头部的 IMMED 任务等下一次 core pick。
- **Patch 2 `selftests/sched_ext: Add immed_strand test`**：新增 `immed_strand` selftest 覆盖第 4 类 forced-idle 情形；需 `CONFIG_SCHED_CORE=y` 与 SMT sibling pair（无则 skip）。无 patch 1 且 `sched_proxy_exec=0` 时测试失败（`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，`nr_strands == 0` 断言失败）。

**今日 Tejun 的评审观点**：Tejun 认为「wakeup_preempt() misses the transitions which aren't wakeups」正是问题所在，该方案看起来正确；并补充「it also looks like it can replace most of what wakeup_preempt() covers」——即 `scx_settle_pick()` 在 `__schedule()` 统一 pick 路径上的检查可能可以替代原有 `wakeup_preempt_scx()` 的大部分逻辑。他请 Peter Zijlstra 发表意见。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-25，`<20261125114932.3198836-1-jpiecuch@google.com>`）*。

- 2026-11-25：RFC 2 补丁发出（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）。
- 2026-11-27（今天）：Tejun Heo 回复认可方案正确，提出其可能替代 `wakeup_preempt()` 大部分覆盖面的观察，并转请 Peter Zijlstra 表态；无新版本。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：认可方向——「Yeah, wakeup_preempt() misses the transitions which aren't wakeups. This looks correct to me」；提出架构性问题：`scx_settle_pick()` 是否可以取代 `wakeup_preempt()` 当前覆盖的大部分场景（若可以，代码可进一步简化/统一）；将最终意见征询 Peter Zijlstra。
- **Peter Zijlstra**：当日尚未回复。
- 无 NAK；争议/未决点是 `__schedule()` 新增 settle 逻辑与现有 `wakeup_preempt_scx()` 的职责边界与开销。

## 合入评估

*likelihood=medium*。方案补齐了非 proxy execution 配置下的真实漏洞，Tejun 已认可正确性并考虑扩大其覆盖（替代 wakeup_preempt），但最终需 Peter 对 `__schedule()` 通用路径新增逻辑的意见；目前仍是 RFC。*blocking_issues*：① Peter Zijlstra 尚未表态；② 是否据此简化/替代 `wakeup_preempt()` 路径需定论；③ 仍为 RFC（需转正式 PATCH 并补其他路径测试）。*next_action*：等待 Peter 回复；作者据 Tejun/Peter 意见决定是否扩大范围并转正式 PATCH。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）无性能数据。selftest 失败输出（无 patch 1 + `sched_proxy_exec=0`）：`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，说明 IMMED 任务滞留最长达约 200ms。今日无新增数据。

## 我可以参与的点

- **testing**：在 SMT + core scheduling + `sched_proxy_exec=0` 环境运行 `immed_strand` selftest，确认 patch 1 修复 forced-idle 滞留；并构造 RT/DL 提升、CFS/RT 带宽解除节流等竞态场景补充数据。
- **review**：评估 Tejun 提出的「`scx_settle_pick()` 替代 `wakeup_preempt()` 大部分覆盖面」是否成立，审阅在 `__schedule()` 每次切换的检查开销与 `rq_is_open()`/`rq->next_class` 交互。
- **discussion**：在列表上就统一由 `__schedule()` pick 后结算 IMMED 状态与保留 `wakeup_preempt_scx()` 的取舍给出分析。

## 参考链接

- RFC cover: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125114932.3198836-3-jpiecuch@google.com/
- Tejun Heo 评审: https://lore.kernel.org/all/df1075443b0ae279117917df4bf50425@kernel.org/
