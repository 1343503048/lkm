---
id: sched-20261210-002
date: '2026-12-10'
subject: 'sched_ext: Reenqueue IMMED tasks when a higher class wins the pick'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261125114932.3198836-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261209164840.1867875-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261125114932.3198836-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: 在 __schedule 统一 pick 路径新增 scx_settle_pick()，高类赢得 pick 时延迟 reenqueue IMMED
    任务；新增 immed_strand selftest
  review_outcome: Tejun 认可方向并提出可替代 wakeup_preempt 大部分覆盖面；讨论倾向统一到 scx_settle_pick 并修
    core-sched 例外
- version: v2
  msgid: <20261209164840.1867875-1-jpiecuch@google.com>
  date: '2026-12-09'
  summary: 5 补丁：scx_settle_pick(rq,next) 覆盖 __schedule 与 core-sched sibling 保留 curr；新增
    proxy owner 停靠与 cookie-matching 修复；移除唤醒路径 reenqueue；扩展 immed_strand selftest
  review_outcome: 当日发出，未见评审回复；作者请 Tejun 确认 forced-idle 策略、请 Peter 审 core.c 改动
upstream_commit: null
fixes_commit: 98d709cba319
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter Zijlstra 对 __schedule()/pick_next_task() 通用路径改动未回复
  - Tejun Heo 确认 forced-idle CPU 不 reenqueue IMMED 是否符合预期
  - patch 2 proxy owner 停靠（reject DSQ）缺维护者审阅
  - 仍为 RFC，未转正式 PATCH；基线为 sched_ext/for-7.5 未含 for-7.4-fixes
  next_action: Kuba 等 Tejun 确认与 Peter 评审 core.c 改动，按反馈转正式 PATCH；可在含 for-7.4-fixes
    基线上复测
contribution_opportunities:
- kind: testing
  description: 在 SMT+core_sched 与 proxy_exec 开关组合下跑 immed_strand 及 DL/带宽解除节流/dl_server/cookie-matching
    场景，测 patch 2 停靠行为
- kind: review
  description: 审 __scx_settle_pick(rq,next) 的 idle 判定与 pick_next_task sibling 还原/need_sync
    完备性，及 patch 4 仅保留 lazy preempt 提升窗口
- kind: discussion
  description: 协助回应 forced-idle 保留 IMMED 任务是否符合 rq_is_open 语义，并汇总 core.c 改动风险给 Peter
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 6
related_articles:
- sched-20261125-024
- sched-20261127-014
- sched-20261130-014
- sched-20261201-003
tags:
- sched_ext
- core_sched
- proxy_execution
title: 'sched_ext: Reenqueue IMMED tasks when a higher class wins the pick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）修 `SCX_ENQ_IMMED` 任务在「更高调度类赢得 pick」时滞留在本地 DSQ 的问题：IMMED 任务依赖 `rq->next_class` 与 `wakeup_preempt_scx()` 检测高优先级类即将运行，但多条路径（策略提升、DL replenishment、CFS/RT 带宽解除节流、ext dl_server 选到 SCX 任务后 RT 接管、core scheduling forced-idle 后的 RT 唤醒）绕过该钩子；proxy execution 开启时 `scx_proxy_reenqueue_retry()` 已覆盖，未开启时无机制处理。补丁 1 在 `__schedule()` 统一 pick 路径新增 `scx_settle_pick()`，高类赢得 pick 时调度延迟本地 DSQ reenqueue；补丁 2 新增 `immed_strand` selftest。属 RFC，无当日评审回复。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>：Tejun Heo 给出正面评审——确认 `wakeup_preempt()` 确实漏掉「非唤醒」的调度类切换；认为方案「looks correct to me」，指出 `scx_settle_pick()` 看起来可取代 `wakeup_preempt()` 覆盖的大部分场景，并把问题转给 Peter Zijlstra。Peter 当日未回复。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261130-014</a>：Tejun 与 Kuba 讨论是否撤掉 `wakeup_preempt_scx()` 的旧 reenqueue、统一到 `scx_settle_pick()`：Kuba 称正确性上旧 reenqueue 已不需要，保留是为延迟（唤醒时立刻把 IMMED 任务交回 BPF scheduler 以便迁到其它 CPU，而只靠 `scx_settle_pick()` 要等 curr 真正调度出，若 curr 在 preempt-off/IRQ-off 区段可能较久），可在 v2 删掉；Tejun 列出旧路径能找到「本地 DSQ 上尚无已调度 reenqueue 的 IMMED 任务」的三种情形（CPU idle 尚未 pick、CPU 正在 dispatch、任务以 `SCX_ENQ_PREEMPT/LAZY` 插入且 curr 尚未调度出），认为前两种本就马上 pick、第三种差别不显著，反问「Am I missing something?」。Peter 仍无表态。
- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-003-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261201-003</a>：Kuba 回应 Tejun 的判断并提出不变量（本地 DSQ 上的 IMMED 任务要么已有 reenqueue 被调度、要么 CPU 正在 pick 中或有 resched pending）；`rq_is_open()` 只在 Tejun 说的三种情况下保留单个 IMMED 任务，而 `rq_owned_post_enq()` 通过 `wakeup_preempt()` 或 slice reset + `resched_curr()` 提供 resched，更高类唤醒时 CPU 必然走 `__schedule()` 由 `scx_settle_pick()` 兜住。明确两个例外：forced-idle pick（符合预期，高类唤醒走 `wakeup_preempt_idle()`）；core scheduling 下 core-wide pick 可经 ext dl_server 在 RT current 的 sibling 上 dispatch，`SCX_RQ_IN_DISPATCH` 令 `rq_owned_post_enq()` 跳过 resched（Sashiko 报告，将在 v2 修）。作者决定 v2 从 `wakeup_preempt_scx()` 移除 reenqueue，只留 `scx_settle_pick()`。
- sched-20261210（今天）：**RFC v2（5 补丁）发出**，按前期评审重构并新增两项修复：把 `scx_settle_pick()` 扩为带 `@next` 参数，在 `__schedule()` 与 core-sched sibling 保留 curr 的路径都调用；新增 patch 2 在 `reenq_local()` 对运行中的 proxy owner（`sched_proxy_exec() && task_on_cpu(rq, p) && !task_current_donor(rq, p)`）改为 `scx_proxy_reject_task()` 停到 reject DSQ；新增 patch 3 修复 core-sched cookie matching 留下的 IMMED 任务（Sashiko 报告）；patch 4 按 Tejun 建议移除 `wakeup_preempt_scx()` 对唤醒路径的 reenqueue（仅保留 current task 被提升到更高类的 `SCX_ENQ_PREEMPT_LAZY` 窗口）；patch 5 扩展 `immed_strand` selftest 覆盖 forced-idle。作者请 Tejun 确认 forced-idle CPU 不 reenqueue IMMED 是否符合预期，并请 Peter 审 `kernel/sched/core.c` 改动。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261130-014</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-003-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261201-003</a>）

`SCX_ENQ_IMMED`（commit `98d709cba319`）依靠 `rq->next_class` 检测更高调度类即将接管 CPU：`rq_is_open()` 在 `next_class` 高于 ext 时拒绝 IMMED 插入，`wakeup_preempt_scx()` 在唤醒抬高 `next_class` 时调度 reenqueue。但以下路径让高优先级任务变为 runnable 或赢得 pick 时没有经过 `wakeup_preempt_scx()`，导致 IMMED 任务滞留于本地 DSQ 直到该高优先级任务自行让出 CPU：

1. `sched_setscheduler()` 或 PI boost 把排队中的任务提升为 RT/DL（v2 说明 setscheduler/PI 已被 commit `118a2cf4ced6` 修复，v2 收窄了该 claim）。
2. DL replenishment、CFS 带宽解除节流（partial 模式）、RT group 解除节流通过 enqueue 入队而不经过 `wakeup_preempt()`。
3. ext dl_server 选到 SCX 任务时 `rq->next_class` 变为 ext，尽管有 RT 任务在排队；server 用完预算后 RT 接管但不触发 wakeup。
4. core scheduling 下 forced-idle pick 把 `rq->next_class` 重置为 idle，而本地 DSQ 上仍有任务；之后的 RT 唤醒走 `wakeup_preempt_idle()` 而非 `wakeup_preempt_scx()`。
5. （v2 补充）core scheduling 下 core-wide pick 在 `pick_next_task()` 对每个 SMT sibling 运行 `pick_task()`，可能经 ext dl_server 在有更高类任务的 sibling 上 dispatch SCX 任务；cookie matching 随后选中另一个任务（或保留 sibling 的 curr），被 dispatch 的 IMMED 任务留在本地 DSQ，且保留 curr 的 sibling 根本不进入 `__schedule()`，`next_class` 也被 `do_pick_task_scx()` 降到 ext。

开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖 1)–3)（`__schedule()` 在调用前按 picked task 设置 `rq->next_class`），但 `CONFIG_SCHED_PROXY_EXEC=n` 或 `sched_proxy_exec=0` 时无机制处理；第 4) 类 forced-idle 与第 5) 类 core-sched 场景在 proxy 开关两侧都需覆盖（第 4) 类在 v2 中作为明确的 forced-idle 策略处理）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261130-014</a> / <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-003-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261201-003</a>）

v1 的方案：在 `__schedule()` 中 proxy 解析之后、所有 pick 都会经过的位置新增 `scx_settle_pick()`：当 SCX 启用、`nr_immed` 非零、且 `rq->next_class`（proxy execution 下取 donor 的类）高于 ext 时，调度一个延迟的本地 DSQ reenqueue。该 reenqueue 在上下文切换后运行，此时 `rq_is_open()` 为 false，IMMED 任务被退回 BPF scheduler。原 `scx_proxy_reenqueue_retry()` 中的 IMMED 检查变为冗余并被移除。`immed_strand` selftest 覆盖 forced-idle 情形（需 `CONFIG_SCHED_CORE=y` 与 SMT sibling；无 patch 1 且 `sched_proxy_exec=0` 时失败）。

**v2（今天，`sched_ext/for-7.5`，5 补丁，7 files +793/−38）**：

- **patch 1/5 `sched_ext: Reenqueue IMMED tasks when a higher class wins the pick`**：在 `__schedule()` 的 `keep_resched:` 后调用 `scx_settle_pick(rq)`（static branch 化的 `__scx_settle_pick`），如果 `rq->scx.nr_immed` 非零且 `sched_class_above(rq->next_class, &ext_sched_class)`，调用 `scx_schedule_reenq_local(rq, 0)`；删除 `scx_proxy_reenqueue_retry()` 中原来的 IMMED 检查。
- **patch 2/5 `sched_ext: Park running proxy owners instead of reenqueueing them`**：proxy execution 下运行中的 lock owner 以 `rq->curr` 运行但仍在 sched_ext 排队，同 CPU local DSQ 插入可把该 running owner 放到本地 DSQ；`reenq_local()` 会再次 reenqueue 已执行的任务，若 BPF scheduler 又以 `SCX_ENQ_IMMED` 放回本地 DSQ，则因 `set_next_task_scx()` 不运行而 `reenq_cnt` 不重置，最终触发 `SCX_REENQ_MAX_REPEAT` 弹出调度器。修法：在 `reenq_local()` dequeue 候选项后，若 `sched_proxy_exec() && task_on_cpu(rq, p) && !task_current_donor(rq, p)`，调用 `scx_proxy_reject_task(task_sch, rq, p, 0)` 停到 `reject_dsq`，由 `scx_reenq_reject()` 等任务离开 CPU 后再以 `SCX_TASK_REENQ_PROXY` reenqueue 一次；把 `SCX_EV_REENQ_IMMED` 事件计数从 `local_task_should_reenq()` 移到实际 reenqueue 处。`Fixes: c6fe97c34a1a`。
- **patch 3/5 `sched_ext: Reenqueue IMMED tasks left behind by core-sched cookie matching`**：`__scx_settle_pick(rq, next)` 改为带 `@next`，当 CPU 不进入 idle 且（更高类赢了或 core scheduling 开启）时调度 reenqueue（非 core-sched SCX pick 跳过，避免 `dispatch_one()` 已排 balance callback 时再发无用 irq_work 自 IPI）；`pick_next_task()` 中保留 curr 的 sibling 若 `pick_task()` 降低了 `next_class` 则还原为 donor 的类并调用 `scx_settle_pick(rq_i, rq_i->curr)`；core-wide pick 在 siblings 已执行 `pick_task()` 后若重启则以 `need_sync = true` 走完整 core-wide 流程。`Fixes: 98d709cba319`，`Reported-by: Sashiko`。
- **patch 4/5 `sched_ext: Drop the IMMED reenqueue on wakeups from wakeup_preempt_scx()`**：移除 `wakeup_preempt_scx()` 对「高类任务唤醒」的 reenqueue（该路径总会 `resched_curr()` 并在下次 pick 由 `scx_settle_pick()` 处理）；仅保留 current task 被提升到更高类时（`sched_change_end()` 调 `wakeup_preempt_scx()` 但无 `resched_curr()`）且 IMMED 任务以 `SCX_ENQ_PREEMPT_LAZY` 插在其后的窗口（`NO_HZ_FULL` 下 tick 可能停止）。
- **patch 5/5 `selftests/sched_ext: Add immed_strand test`**：新增 476 行测试与 BPF 程序；启用 `CONFIG_SCHED_CORE`，覆盖 forced-idle 遗留；无 SMT/core scheduling 时 skip。失败示例：
  `immed_strand: CPU 3: inserts=1 reenqs=0 hazards=2 strands=1 max=200149us` / `Expected bss->nr_strands == 0 (1 == 0)`。

## 版本演进与当前进展

*current_version: v2（RFC，2026-12-09，`<20261209164840.1867875-1-jpiecuch@google.com>`，5 补丁）*。

- v1（2026-11-25，2 补丁，`<20261125114932.3198836-1-jpiecuch@google.com>`）：新增 `scx_settle_pick()` + `immed_strand` selftest；无评审（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）。
- 2026-11-27：Tejun 认可方向并提出可替代 `wakeup_preempt()` 大部分覆盖面，转问 Peter（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>，Peter 未回）。
- 2026-11-30：Kuba 与 Tejun 讨论删除旧 reenqueue 的延迟权衡（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261130-014</a>）。
- 2026-12-01：作者给出不变量分析，确认 core-sched sibling/RT current 为例外，决定 v2 收敛到 `scx_settle_pick()`（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-003-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261201-003</a>）。
- **2026-12-10（今天）**：RFC v2 5 补丁发出；落实 v1 评审：收窄 core-sched sibling claim、删除已由 `118a2cf4ced6` 修复的 setscheduler/PI 场景、删除「wakeup_preempt_scx reenqueue 更早」claim；新增 proxy owner 停靠与 core-sched cookie-matching 修复；移除唤醒路径 reenqueue；基于 `sched_ext/for-7.5`；无 v2 回复意见（本日缓存仅发出消息）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者，历史意见）**：v1 评审认可方案正确（「looks correct to me」）并提出 `scx_settle_pick()` 可覆盖 `wakeup_preempt()` 大部分场景；11-30 分析旧 reenqueue 可找到 IMMED 任务的三种情形并认为差异不显著；v2 按他的建议删除了唤醒路径 reenqueue，并仍保留 forced-idle 不 reenqueue 的行为。今天作者在 cover 中直接问 Tejun「can you confirm that this is the intended behavior for IMMED tasks on a forced idle CPU?」，本日缓存未见 Tejun 回复。
- **Peter Zijlstra（sched 维护者）**：本日缓存未见回复。作者在 cover 中明确请求 Peter 审阅 `kernel/sched/core.c` 改动（patch 1 在 `__schedule()` 加 `scx_settle_pick()`；patch 3 在 `pick_next_task()` 的 next_class 还原、`scx_settle_pick()` 与 `need_sync = true`）。这是 v1 以来一直缺失的意见。
- **Sashiko（自动 review bot）**：报告 core-sched cookie-matching 遗留 IMMED 任务场景，v2 patch 3 修复并带 `Reported-by`/`Closes`。
- **Kuba Piecuch（作者）**：主动说明强迫空闲 CPU 不 reenqueue 与现有 `rq_is_open()` 行为一致，IMMED 任务留在本地 DSQ 等下一次 core pick；patch 2 的停靠机制是为避免 patch 3 引入 dispatch-reenqueue 循环；说明补丁在 AI 编码助手协助下完成、本人已 review 并验证测试。
- 无 NAK；未决点：① forced-idle CPU 保留 IMMED 任务是否符合 Tejun 期望；② Peter 对 `__schedule()`/`pick_next_task()` 通用路径改动的意见；③ patch 2 新增的 proxy-owner 停靠对既有 proxy+sched_ext 行为的回归风险。

## 合入评估

*likelihood=medium*。v2 全面响应了 Tejun 的前期意见（收窄 claim、修正 Sashiko 场景、删除唤醒路径 reenqueue）并补上 selftest 覆盖，方向更成熟；但仍是 RFC，关键维护者 Peter Zijlstra 对 `__schedule()`/`pick_next_task()` 通用路径改动尚未表态，Tejun 对 forced-idle 策略的确认也未获取到，patch 2 属于 proxy execution 新行为需额外审阅。

*blocking_issues*：
- Peter Zijlstra 对 `kernel/sched/core.c` 通用路径（`__schedule()` 中 `scx_settle_pick()`、`pick_next_task()` 的 next_class 还原/`need_sync`）未回复；
- Tejun Heo 尚未确认 forced-idle CPU 不 reenqueue IMMED 的设计是否符合预期；
- patch 2 的 proxy owner 停靠（reject DSQ/`SCX_TASK_REENQ_PROXY`）涉及 proxy execution + sched_ext 交互，缺维护者审阅；
- 仍为 RFC，未转为正式 `[PATCH]`，且基于 `sched_ext/for-7.5` 而非已含 for-7.4-fixes 的基线。

*next_action*：Kuba 等 Tejun 确认 forced-idle 行为与 Peter 审阅 `core.c` 改动；根据反馈收尾后转正式 PATCH；可在 `for-7.4-fixes` 基线复测以验证 rebase 干净。

## 效果评估

正确性修复，无性能 benchmark。作者给出 selftest 失败输出：无 patch 1 且 `sched_proxy_exec=0` 时 `immed_strand: CPU 3: inserts=1 reenqs=0 hazards=2 strands=1 max=200149us`，断言 `bss->nr_strands == 0` 失败（1 == 0），表明 IMMED 任务可滞留约 200ms；v2 patch 5 扩展覆盖后仍以该用例验证。邮件未给出延迟改善数字或每 pick 开销测量；`scx_settle_pick()` 在无 BPF scheduler 时为静态分支（作者说明）。patch 4 对 IMMED 返回 BPF scheduler 时机由「唤醒时」变为「上下文切换后」，作者定性认为可能被 preempt_disable 区段推迟但未量化。

## 我可以参与的点

- **testing**：在 SMT + core scheduling + `CONFIG_SCHED_PROXY_EXEC=n`、`sched_proxy_exec=0/1` 组合下运行 `immed_strand` 与自建测试，覆盖 DL replenishment、CFS/RT 带宽解除节流、dl_server 预算耗尽、core-sched cookie mismatch、forced-idle 后 RT 唤醒等场景，并把通过日志回帖；特别测试 patch 2 的 proxy owner 停靠是否引入额外延迟或 reenqueue 丢失。
- **review**：审 `__scx_settle_pick()` 的 `@next` 判定（`task_is_idle` 区分 forced-idle/proxy-idle 与真正空转）以及 `pick_next_task()` 中 sibling 保留 curr 时还原 `next_class` 与 `need_sync = true` 在 pick 重启下的完备性；核对 patch 4 仅保留 `SCX_ENQ_PREEMPT_LAZY` 场景是否覆盖 `sched_change_end()` 提升路径的所有状态。
- **discussion**：在列表上回应作者向 Tejun 提出的 forced-idle 策略问题，从 `rq_is_open()` 语义与 core-sched 行为出发提供分析；并帮助向 Peter 汇总 `core.c` 改动的风险点。

## 参考链接

- v2 cover（今天）: https://lore.kernel.org/all/20261209164840.1867875-1-jpiecuch@google.com/
- v2 patch 1/5: https://lore.kernel.org/all/20261209164840.1867875-2-jpiecuch@google.com/
- v2 patch 2/5: https://lore.kernel.org/all/20261209164840.1867875-3-jpiecuch@google.com/
- v2 patch 3/5: https://lore.kernel.org/all/20261209164840.1867875-4-jpiecuch@google.com/
- v2 patch 4/5: https://lore.kernel.org/all/20261209164840.1867875-5-jpiecuch@google.com/
- v2 patch 5/5: https://lore.kernel.org/all/20261209164840.1867875-6-jpiecuch@google.com/
- v1 cover（历史）: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
- Tejun Heo v1 评审（历史）: https://lore.kernel.org/all/df1075443b0ae279117917df4bf50425@kernel.org/
- Kuba v1 讨论回复（历史）: https://lore.kernel.org/all/20261130111711.2673199-1-jpiecuch@google.com/
- Tejun 三种情形分析（历史）: https://lore.kernel.org/all/2c4bde68cd5b1ad1bbb7a3cc7d3e3139@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
