---
id: sched-20261201-003
date: '2026-12-01'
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
  review_outcome: Tejun 认可方向并提出可替代 wakeup_preempt 大部分覆盖面；12-01 作者回应，计划 v2 移除 wakeup_preempt_scx
    的 reenqueue
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter Zijlstra 尚未对 __schedule() 通用路径改动表态
  - v2 未发出：需移除 wakeup_preempt_scx() reenqueue 并修复 core-sched sibling/RT current 例外
  - 缺少每次 pick 额外检查开销评估
  next_action: 作者发 v2 并补 core-sched 场景测试；等待 Peter 意见后转正式 PATCH
contribution_opportunities:
- kind: review
  description: 核对 IMMED 不变量在 rq_is_open/rq_owned_post_enq/scx_settle_pick/forced-idle
    与 core-sched 路径的闭环性
- kind: testing
  description: SMT + core scheduling + sched_proxy_exec=0 跑 immed_strand，并补 RT/DL
    提升、带宽解除节流、sibling 有 RT current 的竞态测试
- kind: discussion
  description: 分析统一到 scx_settle_pick 后到下一次 __schedule() 的延迟窗口是否可接受，并请 Peter 反馈
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 1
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
- sched-20261201（今天）：**Kuba Piecuch 同意 Tejun 的判断并提出不变量**：本地 DSQ 上的 IMMED 任务要么已有 reenqueue 被调度、要么其 CPU 正在 pick 中或有 resched pending；`rq_is_open()` 只在 Tejun 说的三种情况下保留单个 IMMED 任务，而 `rq_owned_post_enq()` 通过 `wakeup_preempt()`（`next_class` 低于 ext 时）或 slice reset + `resched_curr()`（PREEMPT）提供 resched，因此更高类唤醒时 CPU 必然走 `__schedule()`，`scx_settle_pick()` 会兜住（若 pick 落在 ext，IMMED 任务可在 pick 后立即运行）。两个例外：forced-idle pick 消耗 resched 并把 IMMED 留在 `next_class=idle`（符合预期，且高类唤醒走 `wakeup_preempt_idle()`）；core scheduling 下 core-wide pick 可 dispatch 到有 RT current 的 sibling（`do_pick_task_scx()` 经 ext dl_server 把 `next_class` 降到 ext 且 `SCX_RQ_IN_DISPATCH` 令 `rq_owned_post_enq()` 跳过 resched），这是 Sashiko 报告的场景，将在 v2 修复。作者决定 **v2 从 `wakeup_preempt_scx()` 中移除 reenqueue，只保留 `scx_settle_pick()` 一处**。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）`SCX_ENQ_IMMED`（commit `98d709cba319`）依靠 `rq->next_class` 检测更高调度类即将接管 CPU：`rq_is_open()` 在 `next_class` 高于 ext 时拒绝 IMMED 插入，`wakeup_preempt_scx()` 在唤醒抬高 `next_class` 时调度 reenqueue。但以下路径让高优先级任务变为 runnable 或赢得 pick 时没有经过 `wakeup_preempt_scx()`，导致 IMMED 任务滞留于本地 DSQ 直到该高优先级任务自行让出 CPU：

1. `sched_setscheduler()` 或 PI boost 把排队中的任务提升为 RT/DL：`sched_change_end()` 对非 running 任务不调 `wakeup_preempt()`，`switched_to_rt()` 只 `resched_curr()`，`switched_to_dl()` 直接调 `wakeup_preempt_dl()`。
2. DL replenishment、CFS 带宽解除节流（partial 模式）、RT group 解除节流通过 enqueue 入队而不经过 `wakeup_preempt()`。
3. ext dl_server 选到 SCX 任务时 `rq->next_class` 变为 ext，尽管有 RT 任务在排队；server 用完预算后 RT 接管但不触发 wakeup。
4. core scheduling 下 forced-idle pick 把 `rq->next_class` 重置为 idle，而本地 DSQ 上仍有任务；之后的 RT 唤醒走 `wakeup_preempt_idle()` 而非 `wakeup_preempt_scx()`。

开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部这些情况：`__schedule()` 在调用它之前根据 pick 出的任务设置 `rq->next_class`，因此无论高优先级任务是否经过 `wakeup_preempt()` 都能触发 IMMED 任务 reenqueue；但 `CONFIG_SCHED_PROXY_EXEC=n` 或 `sched_proxy_exec=0` 时没有任何机制做这件事。

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）Tejun 在评审中确认根因是 `wakeup_preempt()` 漏掉了非唤醒的调度类切换，并观察到 `scx_settle_pick()` 可能可以取代 `wakeup_preempt()` 当前覆盖的大部分逻辑；他把问题转给 Peter Zijlstra。今日作者回应这一观察并给出状态不变量分析。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）

- **Patch 1（`sched_ext: Reenqueue IMMED tasks when a higher class wins`，正文未在缓存中，cover 有完整描述）**：在 `__schedule()` 中 proxy 解析之后、所有 pick 都会经过的位置新增 `scx_settle_pick()`：当 SCX 启用、`nr_immed` 非零、且 `rq->next_class`（proxy execution 下取 donor 的类）高于 ext 时，调度一个延迟的本地 DSQ reenqueue。该 reenqueue 在上下文切换后运行，此时 `rq_is_open()` 为 false，IMMED 任务被退回 BPF scheduler。core-sched sibling 在各自的 `__schedule()` 中应用 remote pick，因此也被覆盖。原 `scx_proxy_reenqueue_retry()` 中的 IMMED 检查变为冗余并被移除。forced-idle CPU 仍不会 reenqueue IMMED 任务，这与 `rq_is_open()` 在 forced idle（`rq->next_class` 为 idle）时返回 true 一致。
- **Patch 2（`selftests/sched_ext: Add immed_strand test`）**：新增 `immed_strand` selftest 覆盖第 4 类 forced-idle 情形；因 forced-idle 是唯一在无其他非默认选项时就能确定性使 IMMED 任务滞留的情形，selftest 配置启用 `CONFIG_SCHED_CORE`；无 SMT sibling 或未开启 core scheduling 时跳过。无 patch 1 且 `sched_proxy_exec=0` 时测试失败，输出示例：

  ```
  immed_strand: CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us
  Expected bss->nr_strands == 0 (1 == 0)
  ```

  其他情形（提升、DL replenishment、dl_server）会立即 resched CPU，只在竞态时滞留；CFS/RT group 解除节流需要 `CONFIG_CFS_BANDWIDTH`/`CONFIG_RT_GROUP_SCHED`。

**今日作者给出的不变量与 v2 方案调整**：

- 不变量：本地 DSQ 上的 IMMED 任务要么已有一个待执行的 reenqueue，要么其 CPU 正在 pick 中或已有 resched pending；`rq_is_open()` 只在 Tejun 指出的三种情况下保留单个 IMMED 任务，`rq_owned_post_enq()` 为它们提供 resched（`next_class` 低于 ext 时走 `wakeup_preempt()`；PREEMPT 时走 slice reset 与 `resched_curr()`）。因此高类任务唤醒时 CPU 本就会走 `__schedule()`，若 pick 落到 ext 之上，`scx_settle_pick()` 会捕获 IMMED 任务；若 pick 落到 ext（ext dl_server 仍有预算，或被唤醒任务被 push 走），IMMED 任务可在 pick 之后立即运行。
- 已确认的两个例外：
  1. forced-idle pick 会消耗 resched 并留下 `next_class=idle` 的 IMMED 任务——这是有意的，高类唤醒在该路径本就走 `wakeup_preempt_idle()`，从 `wakeup_preempt_scx()` 删除 reenqueue 不会丢失任何东西。
  2. core scheduling 下 core-wide pick 可能 dispatch 到有 RT 任务 current 的 sibling：它通过 ext dl_server 在 sibling 上执行 `do_pick_task_scx()`，把 sibling 的 `next_class` 降为 ext 并以 `SCX_RQ_IN_DISPATCH` 运行 dispatch，`rq_owned_post_enq()` 因而跳过 resched；若 core pick 随后把该 sibling 的 current 交给它，没有任何 reschedule，IMMED 任务留在 RT 任务之后且 `next_class` 卡在 ext。这是 Sashiko 报告的场景，作者将在 v2 修复。
- 删除 `wakeup_preempt_scx()` 的 reenqueue 不会恶化上述 core-sched 场景：该 reenqueue 只在高于 ext 的任务于 sibling 上唤醒时运行，因 stale `next_class` 而走 `wakeup_preempt()` → `wakeup_preempt_scx()` → `resched_curr()`，sibling 随后进入 `__schedule()` 会按 pick 重置 `next_class` 并由 `scx_settle_pick()` 在 pick 落在 ext 之上时 reenqueue IMMED 任务；损失的只是 sibling 调度前的这段时间。
- **v2 计划**：从 `wakeup_preempt_scx()` 中移除 reenqueue，使 `scx_settle_pick()` 成为唯一位置，并修复上述 core-sched 例外。

## 版本演进与当前进展
*current_version: v1（RFC，2026-11-25，`<20261125114932.3198836-1-jpiecuch@google.com>`）*。

- 2026-11-25：RFC 2 补丁发出（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）。
- 2026-11-27：Tejun Heo 认可方案正确并提出可替代 `wakeup_preempt()` 大部分覆盖面，转请 Peter Zijlstra 表态（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-014-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261127-014</a>）。
- 2026-12-01（今天）：Kuba 回应 Tejun，提出不变量、明确两个例外（forced-idle 为预期；core-sched sibling + RT current 为 Sashiko 报告的真实例外，将在 v2 修），并决定 v2 移除 `wakeup_preempt_scx()` 中的 reenqueue、由 `scx_settle_pick()` 统一处理。v2 尚未发出。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：前一日认可方向（「wakeup_preempt() misses the transitions which aren't wakeups. This looks correct to me」）、指出 `scx_settle_pick()` 或许能替代 `wakeup_preempt()` 的大部分覆盖面，并转问 Peter。今日作者回复「I think you're right」并围绕 Tejun 提出的三种保留情形给出不变量；Tejun 当日未在缓存中再表态。
- **Kuba Piecuch（作者）**：接受移除 `wakeup_preempt_scx()` 的 reenqueue，把 `scx_settle_pick()` 收敛为唯一处理点；主动报告 Sashiko 发现的 core-sched 例外并承诺 v2 修复。
- **Peter Zijlstra**：在缓存中未获取到其对 `__schedule()` 通用路径改动的回复。
- **Sashiko（AI review）**：报告 core-sched sibling dispatch 到 RT current 时 IMMED 任务滞留的例外场景（作者确认）。
- 未决/分歧：无 NAK；主要是 `scx_settle_pick()` 与 `wakeup_preempt_scx()` 的职责边界（v2 将统一到前者），以及 `__schedule()` 每次 pick 新增检查的开销需要 Peter 确认。

## 合入评估
*likelihood=medium*。方向获 Tejun 认可，作者已按 Tejun 意见收窄为单一处理点并提出清晰不变量，v2 计划修复 Sashiko 发现的 core-sched 例外。但 Peter Zijlstra（sched 核心维护者）尚未表态，且仍为 RFC、v2 未发出。*blocking_issues*：① Peter Zijlstra 对 `__schedule()` 通用路径改动的意见缺失；② v2 未发出（需移除 `wakeup_preempt_scx()` 的 reenqueue 并修复 core-sched sibling/RT current 场景，补充相应测试）；③ 需要评估每次 pick 的额外检查开销。*next_action*：作者发 v2 并补 core-sched 场景测试；等 Peter 对方案收窄后的意见，再决定是否转正式 PATCH。

## 效果评估
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-024-sched-ext-reenqueue-immed-tasks-when-a-higher-class-wins-the.html">sched-20261125-024</a>）无性能数据。selftest 失败输出（无 patch 1 + `sched_proxy_exec=0`）：`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，说明 IMMED 任务滞留最长达约 200ms。今日为代码路径分析与不变量论证，无新增数字。

## 我可以参与的点
- **review**：核对作者提出的不变量（「IMMED 任务要么有 reenqueue、要么 CPU 在 pick 中或 resched pending」）在 `rq_is_open()`、`rq_owned_post_enq()`、`scx_settle_pick()` 及 forced-idle 路径是否完整闭环，尤其 core-sched sibling 通过 ext dl_server `do_pick_task_scx()` 的场景。
- **testing**：在 SMT + core scheduling + `sched_proxy_exec=0` 运行 `immed_strand` selftest 验证 v2，并补充 RT/DL 提升、CFS/RT 带宽解除节流、core-sched 下 sibling 有 RT current 等竞态测试。
- **discussion**：在列表上就「完全移除 `wakeup_preempt_scx()` 的 reenqueue 后延迟到下一次 `__schedule()` 的窗口是否可接受」给出分析，并请 Peter 反馈。

## 参考链接
- RFC cover: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125114932.3198836-3-jpiecuch@google.com/
- Tejun Heo 前一日评审: https://lore.kernel.org/all/df1075443b0ae279117917df4bf50425@kernel.org/
- Kuba 今日回帖（v2 计划）: https://lore.kernel.org/all/20261130162540.3997064-1-jpiecuch@google.com/
- 相关邮件: https://lore.kernel.org/all/2c4bde68cd5b1ad1bbb7a3cc7d3e3139@kernel.org/
