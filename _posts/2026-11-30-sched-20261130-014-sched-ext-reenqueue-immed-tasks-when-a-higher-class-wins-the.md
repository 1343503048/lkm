---
id: sched-20261130-014
date: '2026-11-30'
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
  review_outcome: Tejun 认可正确性并提出可替代 wakeup_preempt 大部分覆盖面；11-30 进一步讨论是否删除旧 reenqueue
    统一到 settle_pick，Peter 仍未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter Zijlstra 尚未表态
  - 是否删除 wakeup_preempt_scx 旧 reenqueue 统一到 scx_settle_pick 未定论
  - 仍为 RFC，需转正式 PATCH 并补测试
  next_action: Kuba 回应 Tejun 三种情形疑问并决定 v2 是否删除旧 reenqueue；等 Peter 回复后转正式补丁
contribution_opportunities:
- kind: testing
  description: 构造四类滞留场景，测量保留/删除旧 reenqueue 两版下 IMMED 返回 BPF scheduler 的延迟
- kind: review
  description: 审阅 scx_settle_pick 在 __schedule 的位置与删除旧 reenqueue 后 next_class 状态机自洽性
- kind: discussion
  description: 梳理三种情形下 rq_is_open 与延迟 reenqueue 时序，帮助维护者决定是否合并单点
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261125-024
- sched-20261127-014
tags:
- sched_ext
- core_sched
title: 'sched_ext: Reenqueue IMMED tasks when a higher class wins the pick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）修 `SCX_ENQ_IMMED` 任务在「更高调度类赢得 pick」时滞留在本地 DSQ 的问题：IMMED 任务依赖 `rq->next_class` 与 `wakeup_preempt_scx()` 检测高优先级类即将运行，但多条路径（调度策略提升到 RT/DL、DL replenish、CFS/RT 带宽解除节流、ext dl_server 选到 SCX 任务后 RT 接管、core scheduling forced-idle 后的 RT 唤醒）绕过该钩子；开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部情况，未开启时没有机制处理。补丁 1 在 `__schedule()` 的统一 pick 路径后新增 `scx_settle_pick()`，当 SCX 启用、有 `nr_immed` 且有更高类赢得 pick 时调度延迟的本地 DSQ reenqueue，使 IMMED 任务回到 BPF scheduler；补丁 2 新增 `immed_strand` selftest（forced-idle + core scheduling 场景）。属 RFC，无当日评审回复。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>：**Tejun Heo 给出正面评审**——确认 `wakeup_preempt()` 确实漏掉「非唤醒」的调度类切换；认为方案「looks correct to me」，并指出它看起来可以取代 `wakeup_preempt()` 覆盖的大部分场景；随后把问题转给 Peter Zijlstra（「Peter, what do you think?」）。Peter 当日尚未回复。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261130-014</a>（今天）：**Tejun 与 Kuba 讨论是否可以撤掉 `wakeup_preempt_scx()` 里的旧 reenqueue，统一到 `scx_settle_pick()`**——Kuba 表示正确性上旧 reenqueue 已不再需要，保留它是为了延迟：唤醒时 reenqueue 立即把 IMMED 任务交回 BPF scheduler 以便迁到别的 CPU，而只靠 `scx_settle_pick()` 要等 curr 真正调度出去（若 curr 在 preempt-off/IRQ-off 区段可能较久）；若 Tejun 希望单点处理，他可以在 v2 删掉 `wakeup_preempt_scx()` 里的 reenqueue。Tejun 随后逐条分析旧路径能找到「本地 DSQ 上尚无已调度 reenqueue 的 IMMED 任务」的三种情形（CPU idle 尚未 pick、CPU 正在 dispatch、任务以 `SCX_ENQ_PREEMPT/LAZY` 插入且 curr 尚未调度出），认为前两种本就马上要 pick、第三种虽稍早触发但任务本来就在等 curr 让出，差别不显著，反问 Kuba「Am I missing something?」作者尚未再回复，Peter 仍无表态。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）`SCX_ENQ_IMMED`（commit `98d709cba319`）依靠 `rq->next_class` 检测更高调度类即将接管 CPU：`rq_is_open()` 在 `next_class` 高于 ext 时拒绝 IMMED 插入，`wakeup_preempt_scx()` 在唤醒抬高 `next_class` 时调度 reenqueue。但多条路径让高优先级任务变为 runnable 或赢得 pick 时没有经过 `wakeup_preempt_scx()`，导致 IMMED 任务滞留于本地 DSQ 直到该高优先级任务自行让出 CPU：

1. `sched_setscheduler()` 或 PI boost 把排队中的任务提升为 RT/DL：`sched_change_end()` 对非 running 任务不调 `wakeup_preempt()`，`switched_to_rt()` 只 `resched_curr()`，`switched_to_dl()` 直接调 `wakeup_preempt_dl()`。
2. DL replenishment、CFS 带宽解除节流（partial 模式）、RT group 解除节流通过 enqueue 入队而不经过 `wakeup_preempt()`。
3. ext dl_server 选到 SCX 任务时 `rq->next_class` 变为 ext，尽管有 RT 任务在排队；server 用完预算后 RT 接管但不触发 wakeup。
4. core scheduling 下 forced-idle pick 把 `rq->next_class` 重置为 idle，而本地 DSQ 上仍有任务；之后的 RT 唤醒走 `wakeup_preempt_idle()` 而非 `wakeup_preempt_scx()`。

开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部这些情况；但 `CONFIG_SCHED_PROXY_EXEC=n` 或 `sched_proxy_exec=0` 时没有任何机制处理。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）

- **Patch 1 `sched_ext: Reenqueue IMMED tasks when a higher class wins`**：在 `__schedule()` 中 proxy 解析之后、所有 pick 都会经过的位置新增 `scx_settle_pick()`：当 SCX 启用、`nr_immed` 非零、且 `rq->next_class`（proxy execution 下取 donor 的类）高于 ext 时，调度一个延迟的本地 DSQ reenqueue。该 reenqueue 在上下文切换后运行，此时 `rq_is_open()` 为 false，IMMED 任务被退回 BPF scheduler。core-sched sibling 在各自的 `__schedule()` 中应用 remote pick，因此也被覆盖。原 `scx_proxy_reenqueue_retry()` 中的 IMMED 检查变为冗余并被移除。forced-idle CPU 仍不会 reenqueue IMMED 任务（与 `rq_is_open()` 在 forced idle 时返回 true 一致），本地 DSQ 头部的 IMMED 任务等下一次 core pick。
- **Patch 2 `selftests/sched_ext: Add immed_strand test`**：新增 `immed_strand` selftest 覆盖第 4 类 forced-idle 情形；需 `CONFIG_SCHED_CORE=y` 与 SMT sibling pair（无则 skip）。无 patch 1 且 `sched_proxy_exec=0` 时测试失败（`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，`nr_strands == 0` 断言失败）。

**今日关于 `wakeup_preempt_scx()` 旧 reenqueue 的取舍讨论**：

- Kuba（`<20261130111711.2673199-1-jpiecuch@google.com>`）回应 Tejun 昨日「可替代 wakeup_preempt 大部分覆盖面」的观察：正确性上 `wakeup_preempt_scx()` 的 reenqueue 已不需要，因为 `wakeup_preempt()` 其后总会 `resched_curr()` 并抬高 `next_class`，`rq_is_open()` 会拒绝新的 IMMED 插入直到下一次 pick，而该 pick 落在 ext 之上并运行 `scx_settle_pick()`；保留它是为了**延迟**——唤醒时 reenqueue 通过延迟 irq_work 或 balance 回调立刻把 IMMED 任务还给 BPF scheduler，使其在 curr 走到抢占点之前就能迁到其它 CPU；若只靠 `scx_settle_pick()`，任务要等 curr 真正调度出，而 curr 若处于 preempt-off/IRQ-off 区段可能等较久。Kuba 表示若 Tejun 更希望单点处理，可在 v2 删掉 `wakeup_preempt_scx()` 的 reenqueue。
- Tejun（`<2c4bde68cd5b1ad1bbb7a3cc7d3e3139@kernel.org>`）从代码阅读列出 `wakeup_preempt_scx()` 会发现本地 DSQ 上「尚无已调度 reenqueue」IMMED 任务的三种情形：① CPU 空闲、还没 pick 刚插入的任务；② CPU 正在 dispatch；③ 任务以 `SCX_ENQ_PREEMPT` 或 `SCX_ENQ_PREEMPT_LAZY` 插入且 curr 尚未调度出。Tejun 认为前两种 CPU 已在去 pick 的路上、差别不大；第三种旧路径触发稍早，但该任务本来就在等 curr 让出，「that doesn't seem that significant to me」。他反问是否遗漏了其它场景。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-25，`<20261125114932.3198836-1-jpiecuch@google.com>`）*。

- 2026-11-25：RFC 2 补丁发出，无评审（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）。
- 2026-11-27：Tejun 认可方案正确，提出可替代 `wakeup_preempt()` 大部分覆盖面并转问 Peter；Peter 未回复（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）。
- **2026-11-30**：Kuba 回复 Tejun，说明旧 reenqueue 仅为延迟、可在 v2 删除；Tejun 分析三种情形并倾向认为保留意义不大；无新版本发出，Peter 仍无回复。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：昨日认可正确性；今日进一步质疑保留 `wakeup_preempt_scx()` 旧 reenqueue 的必要性，列出三种可能差异场景并认为都不显著，倾向统一到 `scx_settle_pick()`；仍在等作者澄清是否遗漏场景。
- **Peter Zijlstra（sched 维护者）**：连续两日未回复。由于 patch 1 改 `__schedule()` 通用路径，其意见仍是合入前关键。
- **Kuba Piecuch（作者）**：承认 `scx_settle_pick()` 已足以保证正确性，保留旧 reenqueue 是为在 curr 的 preempt-off/IRQ-off 区段期间尽早把 IMMED 任务交回 BPF scheduler 以降低延迟；愿在 v2 按维护者偏好统一处理。
- 无 NAK；未决点是「统一单点结算（删旧 reenqueue）」与「保留唤醒时提前 reenqueue 的延迟优势」之间的权衡，以及 Peter 对通用 `__schedule()` 新增逻辑的意见。

## 合入评估

*likelihood=medium*。方案补齐了非 proxy execution 配置下的真实漏洞，Tejun 已认可正确性且讨论正朝简化收敛；但仍为 RFC，v2 尚未发出（是否删除旧 reenqueue 未定），且 Peter Zijlstra 对 `__schedule()` 通用路径改动尚未表态。*blocking_issues*：① Peter Zijlstra 尚未回复；② 是否删除 `wakeup_preempt_scx()` 旧 reenqueue 并统一到 `scx_settle_pick()` 需定论（Kuba 已提出可在 v2 做）；③ 仍为 RFC，需转正式 PATCH 并补足其它绕过路径测试。*next_action*：Kuba 回应 Tejun 关于三种情形的疑问并决定 v2 是否删旧 reenqueue；等 Peter 回复后转正式 PATCH。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）无性能数据。selftest 失败输出（无 patch 1 + `sched_proxy_exec=0`）：`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，说明 IMMED 任务滞留最长达约 200 ms。今日讨论未给出新的延迟数据；Kuba 对 preempt-off/IRQ-off 区段延迟差异仅作定性说明（「can take a while」），Tejun 认为「not that significant」，双方均未附测量值。

## 我可以参与的点

- **testing**：在 SMT + core scheduling + `sched_proxy_exec=0` 构造四种滞留场景（策略提升、带宽/节流解除、dl_server 交接、forced-idle 后 RT 唤醒），分别在「保留旧 reenqueue」与「删旧 reenqueue」两版下测量 IMMED 任务从插入到返回 BPF scheduler 的延迟（尤其 curr 在 preempt-off/IRQ-off 区段的场景），用数据回答 Tejun 与 Kuba 的延迟差异之争。
- **review**：审阅 `scx_settle_pick()` 在 `__schedule()` 中的位置是否覆盖 proxy execution 与 core-sched remote pick 全部路径，以及删除 `wakeup_preempt_scx()` reenqueue 后 `rq_is_open()`/`next_class` 状态机是否仍自洽。
- **discussion**：在列表上梳理三种情形下 `rq_is_open()` 与延迟 reenqueue 的时序，帮助维护者决定是否合并为单点结算。

## 参考链接

- RFC cover: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125114932.3198836-3-jpiecuch@google.com/
- Tejun Heo 昨日评审: https://lore.kernel.org/all/df1075443b0ae279117917df4bf50425@kernel.org/
- Kuba 今日回复（旧 reenqueue 为延迟保留）: https://lore.kernel.org/all/20261130111711.2673199-1-jpiecuch@google.com/
- Tejun 今日回复（三种情形分析）: https://lore.kernel.org/all/2c4bde68cd5b1ad1bbb7a3cc7d3e3139@kernel.org/
