---
id: sched-20261128-001
date: '2026-11-28'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
- Waiman Long
current_version: v12
patch_series:
- version: v9
  msgid: <cover.1795181240.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-20'
  summary: 33 补丁：修 26 个 SCHED_DEADLINE 带宽记账 bug，按主题分组并带自测
  review_outcome: sashiko-bot 逐补丁 AI 复审；Mathieu 当日逐条回应确认修法
- version: v10
  msgid: <cover.1795207232.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-21'
  summary: 40 补丁：修 32 个 bug，新增 6 修复（20/23/30/36/37/38）与 14 用例，消化 Sashiko AI 对 v9 的复审与遗留清单
  review_outcome: sashiko-bot 对 v10 逐补丁复审；Mathieu 11-23 逐条回复并给出 v11 计划
- version: v12
  msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-27'
  summary: 43 补丁：修 35 个 SCHED_DEADLINE bug 并带 selftests，继续消化 Sashiko 复审
  review_outcome: sashiko-bot 对 v12 的 patch 18/26/30/31/32/34/38/39/41/42 提出 19 项发现（17
    Medium + 2 Low），作者尚未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v12 被 Sashiko 指出 19 项潜在问题（含 patch 26/34 带宽与 timer 竞态、patch 38/39/41 boost 状态机），作者尚未回复
  - v13 尚未发出，修改需代码与测试验证
  - Juri 对剩余 known limits（departing constrained task、boost 参数变更等）待确认
  next_action: Mathieu 逐条回应 Sashiko 对 v12 的复审并发出 v13；Juri 复审关键 boost/timer 改动后由 Ingo
    收取
contribution_opportunities:
- kind: review
  description: 逐条核对 Sashiko 对 v12 的 19 项发现，重点 patch 26/34/38/41 的竞态与状态机条件
- kind: testing
  description: 在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain（nisol>2）、sched_ext 等组合上复跑
    deadline_bw_test/deadline_rebuild_test
- kind: discussion
  description: 就 patch 30/32 的 deadline==0 窗口、patch 38 held boost 设计、patch 34 文档与实现不一致向
    Mathieu/Juri 提供分析
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 10
related_articles:
- sched-20261105-001
- sched-20261106-001
- sched-20261107-002
- sched-20261108-003
- sched-20261109-001
- sched-20261110-009
- sched-20261118-001
- sched-20261119-001
- sched-20261120-001
- sched-20261121-001
- sched-20261123-002
tags:
- deadline
- dl_server
- cgroup
title: 'sched/deadline: bandwidth accounting fixes and selftests'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a>：Mathieu Desnoyers 的 v2（21 补丁）在 Juri Lelli 此前 4 个 sched/urgent 修复之上再修 17 个 SCHED_DEADLINE 带宽记账 bug（其中 3 个可直接打死内核），带自测与 sched_debug；Ingo 要求「严格只含 -stable 可回退修复的子集」。
- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261106-001</a>、<a class="article-ref" href="/lkm/2026/11/07/sched-20261107-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261107-002</a>、<a class="article-ref" href="/lkm/2026/11/08/sched-20261108-003-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261108-003</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261109-001</a>、<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-009-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261110-009</a>：v3（24 补丁）→ v4（26）→ v5（29），Juri 持续评审，对 deadline boost 补丁存疑并给 bandaid 备选。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a>：拆分落地，地基子集独立成系列「first bandwidth accounting fixes and selftests」，一天内迭代 v1→v3（17 补丁）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>：第二系列（33 补丁，v7 其余部分）一天内发出 v8 与 v9。v9 修正 Sashiko AI 对 v8 的复审发现并新增 4 个自测用例。本系列单独修 26 个 SCHED_DEADLINE bug，其中 1 个可直接打死内核（patch 13）、2 个让 rtmutex 链 walk 的 owner 持有可退出的 donor 从而读已释放内存（patch 20/21，UAF）。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：**v10 发出（40 补丁，+11432/-531 行）**。覆盖前一版遗留 + Sashiko AI 对 v9 的复审发现，新增 6 个修复与 14 个自测用例（累计修 32 个 bug）；sashiko-bot 当日对 v10 逐补丁复审，在 patch 35/38 上提出新的 Medium/High 发现，指向还需一轮收敛（v11）。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例如 `hotplug_asleep_setattr`、`hotplug_first_sibling_refused`、`hotplug_nested_partition_refused`、`hotplug_isolated_child_refused`、`deadline_widened_asleep`、`deadline_grows_running`、`period_shrunk_throttled`、`pi_owner_held_new_params`、`pi_owner_held_long`、`pi_owner_throttled_rival` 等；若干问题标记为 known limit（如 patch 25 对非 rt_mutex 睡眠任务失去部分 period、patch 28 过期 deadline waiter）并称会在 cover letter 向 Juri 提问。v11 尚未发出。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>（今天）：系列已推进到 **v12（43 补丁，覆盖 `1/43`…`43/43`）**。本日缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审，集中复现 `18/43`、`26/43`、`30/43`、`31/43`、`32/43`、`34/43`、`38/43`、`39/43`、`41/43`、`42/43`，共提出 19 项潜在问题（17 项 Medium + 2 项 Low），落在 deadline boost 状态机（patch 38/39/41）、departing constrained task 的 timer 与带宽释放（patch 26/34）、blocked/requeued deadline 任务的 period/deadline 初始化（patch 30/32）以及自测边界（patch 18/42）；Mathieu 当日尚未回帖回应这批 v12 发现，v13 尚未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基 14 修复已独立成「first」系列（2026-11-19 已拆分为独立系列「first bandwidth accounting fixes and selftests」），本系列是 v7 其余部分，叠放在地基系列之上，覆盖更难的单向问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v10 精简为「修 32 个 bug」：patch 13 可直接打死内核；patch 21-23 让 rtmutex 链 walk 中 owner 持有可退出的 donor 从而读已释放内存（UAF）；patch 26 会留下永不运行的任务；其余多数使 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 记错。v10 由 LLM 编码助手在作者指导与评审下写成，作者请熟悉 SCHED_DEADLINE 的人仔细读码。

今日（2026-11-28）的增量是：系列从 v10 继续迭代到 v12（43 补丁），`sashiko-bot` 对 v12 逐补丁做 AI 复审并在 10 个补丁上指出具体竞态/状态不一致问题。发现的核心主题包括：离开 class 的 constrained task 的 0-lag 时间与 inactive timer 重启竞态可能提前释放带宽或泄漏 `running_bw`/`this_bw`（patch 26/34）；blocked/requeued 任务进入 deadline class 或更换 donor 时 `deadline` 仍为 0/已过期的窗口会让 rtmutex 排序或 lock steal 选错任务（patch 30/32）；held boost 在 donor 更换、donor 参数被清、sleeping 任务 deboost、`runtime <= 0` 等边界上可能丢失 throttle/past deadline（patch 38/39/41）；并有两个自测在 `nisol > 2` 或 constrained task 退出后提前 probe 的边界（patch 18/42）。

## 技术方案

（承接 v10）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **root domain 重建（1-6）**：保留退出任务带宽、从 task list 重建、记录持有某任务带宽的 root domain、重建时排除已释放带宽的 dying 任务；patch 3 在 `move_became_deadline_no_room` 中把 move 后的变更失败从 EPERM 改 EBUSY。
- **cpuset 附着（7-12）**：带宽只在 attach 腾空间处迁移、attach 完成前等待、policy/affinity 变更等待进行中的 attach；patch 16 在「offline 使 sibling partition 失效」时也拒绝。
- **root domain 语义（13-18）**：patch 15 让 offline 迁移先保持在 root domain 内再 WARN；patch 16/17 拒绝让 deadline 任务在计数 domain 内失去 CPU 的 offline / cpuset 变更。
- **extra_bw（19-20）**：patch 20 修 32 位截断——带宽和在 `__dl_add/sub()` 里可能越过 S32_MAX。
- **rtmutex 链 walk（21-24）**：patch 22 移除第二个提前终止点；patch 23 让 boosted 任务持有 donor 引用（`dl_set_donor()` 用 `tryget_task_struct()`，修复链 walk 被抢占时 donor 可退出的 UAF）。
- **deadline boost（25-31）**：patch 25 deboost 取消 refill 武装的 inactive timer；patch 28 从 `dl_set_donor()` 装入的 donor 检测新 donor；patch 30 `task_blocks_on_rt_mutex()` 刷新 FUTEX_CMP_REQUEUE_PI requeue 任务的 deadline。
- **参数变更（32-39）**：patch 35 `rt_mutex_setprio()` 先 deboost 再比较；patch 36/37/38 分别「重调度入队即被节流的运行任务」「跨 dl_deadline 变更保持 period 起点（新字段 period_start）」「boost 无法在自身 reservation 上运行的 owner」；patch 40 共享 deadline 自测 helper。

**v12 今日 Sashiko 复审指出的具体问题（按补丁摘录，均已给出竞态时序或代码路径）**：

- **patch 18（selftests/sched: Test the root domain of a task in deadline_bw_test，Low）**：`hotplug_user_mask_refused()` 在 `nisol > 2` 时可能失败——root cgroup 中 `__sched_setscheduler()` 要求任务 affinity mask 是 `def_root_domain.span` 的超集，而 span 含全部 nisol 个隔离 CPU，不是只有 `fb_i1/fb_i2`；建议 `set_deadline()` 前先把全部 `isol[0..nisol-1]` 加入 mask（类似 `spin_offline()`），之后再收窄到 `fb_i1/fb_i2/fb_h`。
- **patch 26（Keep a departing constrained task until its next period，3 个 Medium）**：① `task_non_contending()` 与 `inactive_task_timer()` 竞态时，`hrtimer_try_to_cancel()` 返回 -1 且 `hrtimer_active()` 仍为 true，会让 `task_non_contending()` 立即走 `dl_task_release_bw()` / `__dl_clear_params()`，在下一 period 前释放带宽；② 只在 `task_non_contending()` 取消重启的 `inactive_timer`，会漏掉任务在 `inactive_task_timer()` 返回 `HRTIMER_RESTART` 期间重新进入 SCHED_DEADLINE（`dl_non_contending` 为 0 时 timer 仍排队）；③ 该遗留 timer 若在任务 `do_task_dead()` 退出时到期，会在 `dl_non_contending==0` 下跳过 `sub_running_bw()`/`sub_rq_bw()` 却执行 `__dl_clear_params()`，令最终 dequeue 的 `dl_runtime == 0` 提前返回，永久泄漏 runqueue 的 `running_bw`/`this_bw`。
- **patch 30（Start a period for a task that enters the class blocked，Medium）**：`__setscheduler_dl_pi()` 在 `!scope->queued && p->dl.pi_se` 变化时也应调用 `dl_boost_blocked(p)`；否则任务阻塞在 rt_mutex 且已因更早的 deadline donor 被 boost 时，`__sched_setscheduler()` 更新 `p->dl.pi_se` 却不补 `deadline`，随后 `rt_mutex_adjust_pi()` 把旧 donor deadline 复制进 waiter，等 M 的链 walk 到达 `rt_mutex_setprio(p, M)` 时 `pi_se == old_donor` 已成立而跳过 `dl_boost_blocked()`，waiter 仍按旧 donor 的过期 deadline 排序。
- **patch 31（Restore the owner's period at a deboost out of the class，Medium）**：被 boost 的任务若在首次 donor refill 前耗尽自身 runtime，`dl_end_held_boost(&p->dl, false)` 会以 `runtime == 0`、`deadline == own_deadline`（未来）、`dl_throttled == 0` 离开 class；之后睡眠期间再被 deadline waiter boost 回 class 时，`rt_mutex_setprio()`/`switched_to_dl()` 都不会给它 replenish（后续 patch 的 `dl_boost_start()` 在 `!dl_prio(p->normal_prio)` 或 `!dl_throttled && !dl_in_constrained_gap()` 时提前返回）；在 `own_deadline` 前醒来时 `update_dl_entity()` 因 runtime 为 0 不 refill，`enqueue_dl_entity()` 又因 `is_dl_boosted()` 跳过 `runtime <= 0` 检查，最终以 runtime 0 + `own_deadline` 入队，造成 EDF 优先级反转。
- **patch 32（Start a period for a task requeued onto an rt_mutex，Medium）**：`__rt_mutex_start_proxy_lock()` 在 `dl_proxy_block()` 后释放 `pi_lock` 到 `try_to_take_rt_mutex()` 之间仍有窗口：若并发 `sched_setattr()` 走 `switched_to_dl()`（任务未入队且 `pi_blocked_on == NULL`），`task->dl.deadline` 仍为 0，`try_to_take_rt_mutex()` 在锁处于 unlocked-with-waiters 过渡态时调用 `rt_mutex_steal()`，可让 deadline 为 0 的 task 抢过真实 deadline 更早的 top_waiter。
- **patch 34（Cancel the replenishment timer with the parameters，Medium）**：`dl_task_timer()` 可能在 `cancel_replenish_timer()` 之前把 `dl_next_period()` 推进一整个 period——constrained task 在 [0,P] 内被 throttle 后离开 class，`dl_timer` 先于 `inactive_timer` 触发并 `replenish_dl_entity()` 把 `dl_next_period` 推到 2P，随后 `inactive_task_timer()`/`task_non_contending()` 只把 timer 重启到 2P 而不释放带宽，使已离开任务的 `total_bw` 多锁一整 period；且 commit message 称「0-lag time 在 period 结束前」与从 `dl_next_period()` 计 0-lag 的实现不一致。
- **patch 38（Boost an owner that cannot run on its own reservation，6 个 Medium）**：① held boost 期间新 top waiter（更早 deadline）替换 `old_donor` 时，`old_donor != &p->dl` 会跳过 `dl_boost_start()`，且 `replenish_dl_entity()`/`dl_boost_blocked()` 不改 `deadline`/`runtime`，owner 继续用旧 donor 的较晚 deadline；② `dl_deboost()` 对 sleeping 任务可能无法重新 throttle（`dl_timer` 在 held boost 中触发会清 `dl_throttled=0`，或 `own_runtime < 0` 的 overrun 被 deboost 时 `!asleep || dl_throttled` 为假）；③ `dl_boost_donor_period()` 在跨 donor 恢复 period 时可能把 deadline 推到新 donor deadline 之后（旧 donor 把 `boost_period_start` 推到未来，或短 period donor 的 `boost_period_start==0` 配 constrained donor）；④ `dl_waiter_boosts()` 的 `(dl_runtime && runtime <= 0)` 与 `dl_boost_start()` 的条件不一致，前者可先 deboost 再立刻 re-boost 同一 waiter，后者则可能跳过 holding；⑤ 未 throttle 且不在 constrained gap 的 owner 被 boost 而 `!queued` 时，`dl_boost_start()` 和 `dl_boost_blocked()` 都提前返回，留下 past deadline 被写入外层 waiter tree；⑥ `rt_mutex_setprio()` 与 `__setscheduler_dl_pi()` 跳过 `dl_boost_start()` 时，任务离开 SCHED_DEADLINE 但保留 throttled/constrained-gap 状态，后续被 boost 会缺 held boost / donor period。
- **patch 39（Boost an owner throttled after its waiter blocked，2 个 Medium）**：① `rt_mutex_ask_dl_boost()` 可能读到 `pi_tree.prio` 的陈旧非 deadline 值（`waiter_update_prio()` 只更新 `waiter->tree`，`waiter_clone_prio()` 只在有 owner 且是 top waiter 时复制到 `pi_tree`），从而漏掉 `dl_request_owner_boost()`；② `dl_waiter_boosts()` 会因 `runtime <= 0` 允许 boost，但 `dl_boost_start()` 在 `!dl_throttled && !dl_in_constrained_gap()` 时提前返回，留下 runtime==0 的 owner 以自身 deadline 入队。
- **patch 41（Run a boost held at its first refill on a donor period，1 Medium + 1 Low）**：Medium——`dl_boost_held=1` 在检查 `!donor_runtime || !donor_deadline` 之前就置位，donor 参数被清时 `dl_hold_refilled_boost()` 返回 false 会留下 owner 自身 period + runtime 0，导致 deboost 保存错误 `boost_*`、`replenish_dl_new_period()` 用已清 donor 覆盖 period，并存在跨 CPU 重读 `pi_se` 字段的竞态；Low——首次 refill 持有 boost 时 `dl_boost_donor_period()` 内 `replenish_dl_new_period()` 与调用方会各触发一次 `trace_sched_dl_replenish_tp()`，同一 replenishment 打印两次。
- **patch 42（selftests/sched: Test parameter changes in deadline_bw_test，Medium）**：T 在 500ms 进入第二 constrained period 后立刻 `set_other(0)`，`task_non_contending()` 仍将其 2% 带宽保留到 1000ms；`measured()` 只等 `3 * PERIOD`（300ms）就在 800ms probe，会把 8 个 10% 探针任务误判为应只容纳 9 个而失败；`ra_t()`、`ob_owner()` 中同类用例亦受影响。

**版本演进（v10 之后）**：系列已从 v10 继续到 v12（43 补丁），v10 遗留的 boost 语义、period_start 与 known limits 问题在 v12 中继续修订；本日缓存可见的全部 v12 内容为上述 Sashiko 复审，Mathieu 尚未回复。

## 版本演进与当前进展

*current_version: v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`，43 补丁）*。

- **v9**（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁，修 26 bug，回应 Sashiko AI 对 v8 的复审。
- **v10**（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：扩到 40 补丁、修 32 bug；新增 6 修复（patch 20/23/30/36/37/38）与 14 个用例，逐条消化 Sashiko AI 对 v9 的复审与 v9 遗留清单。当日 sashiko-bot 对 v10 逐补丁复审并在 patch 35/38 提出新发现。
- **2026-11-23**：Mathieu 发出 16 封回帖（对应 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 等），逐条接受 sashiko-bot 的发现并说明 v11 改动与新增测试。
- **v12（2026-11-27）**：43 补丁；本日（2026-11-28）缓存中收到 sashiko-bot 对 v12 的 10 封逐补丁复审（patch 18/26/30/31/32/34/38/39/41/42），尚未见作者回复或新版本。v11 的 mail 未在本日缓存中（版本号从 v10 直接到本日的 v12）；`current_version` 以本日邮件引用的 v12 为准。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：历史评审中持续关注 root domain / cpuset 顺序、deadline boost 语义与地基拆分，曾表态「starting to look good」；本日缓存未见 Juri 对 v12 的新回复，焦点仍在于 boost 状态机是否收敛以及 patch 25/28/38 相关 known limits 是否可接受。
- **Waiman Long（cpuset 维护者）**：前期待确认 cpuset offline 顺序边界；本日缓存未见新回复。
- **sashiko-bot（AI review 机器人，非维护者）**：对 v12 的 patch 18/26/30/31/32/34/38/39/41/42 提出 19 项潜在问题（17 Medium、2 Low），主要是代码路径级竞态与状态不一致（详见技术方案）。这些是新发现，尚未被作者确认或否认。
- 无 NAK。当前最大争议/未决点是 patch 26/34 的 departing constrained task 带宽与 timer 归属、patch 38/39/41 的 held-boost 状态机条件是否自洽，以及 patch 30/32 在 rtmutex 链上保持有效 deadline/donor 的完整性。

## 合入评估

*likelihood=high*。系列已按 Ingo/Juri 期望拆为「地基先行 + 本系列随上」两段，v12 已迭代到 43 补丁并包含大量自测；作者与 Sashiko 的多轮复审使问题逐版收敛。但本日 Sashiko 对 v12 又发现 17 项 Medium（含精确竞态时序），说明 patch 26/30/31/32/34/38/39/41 的状态机仍有缺口，需要作者确认/答复后至少再发一版。*blocking_issues*：① v12 的 19 项 Sashiko 发现（尤其 patch 26/34/38/41）尚未得到作者回应/修复；② 下一版（v13）尚未发出，相关修改需代码与测试验证；③ Juri 对剩余 known limits（departing constrained task、boost 参数变更等）的确认。*next_action*：Mathieu 逐条回应本日 Sashiko 复审并发出 v13；Juri 复审 v13 关键 boost/timer 改动，稳定后再由 Ingo 收取。

## 效果评估

正确性修复，无性能基准数据。可观测结果来自测试矩阵：v10 cover 给出 141 个用例在 20 个 QEMU guest（4-8 vCPU）全过、lockdep 无警告、3 个 kmemleak guest 无泄漏、40 补丁各自独立可编译。本日 Sashiko 复审未给出性能数字，均为静态/路径级正确性发现（如 patch 26 的 `running_bw`/`this_bw` 永久泄漏、patch 34 的 `total_bw` 多锁一 period、patch 38 的 deadline inversion）。这些问题的严重度由复审方给出，属代码分析结论，尚未见作者或第三方实测数据。

## 我可以参与的点

- **review**：逐条核对本日 Sashiko 对 v12 的 19 项发现，尤其 patch 26（inactive timer/task_non_contending 竞态）、patch 34（dl_task_timer 推进 period）、patch 38（held boost 的 runtime<=0/跨 donor/`dl_boost_start` 条件）与 patch 41（donor 参数清空）；可回帖确认或给出反例。
- **testing**：在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain（nisol>2）、sched_ext/服务器场景等组合上复跑 `deadline_bw_test` / `deadline_rebuild_test`，重点验证 patch 18 的 nisol>2 用例、patch 26 的 timer 竞态、patch 42 的 probe 时机。
- **discussion**：针对 patch 30/32 的 deadline==0 窗口与 rtmutex steal、patch 38 的 boost held 状态机设计，向 Mathieu/Juri 提供分析或复现；对 patch 34 commit message 与实现不一致处提出澄清建议。

## 参考链接

- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- Sashiko patch 18: https://lore.kernel.org/all/sashiko-outbox-237842@kernel.org/
- Sashiko patch 26: https://lore.kernel.org/all/sashiko-outbox-237957@kernel.org/
- Sashiko patch 30: https://lore.kernel.org/all/sashiko-outbox-237979@kernel.org/
- Sashiko patch 31: https://lore.kernel.org/all/sashiko-outbox-237990@kernel.org/
- Sashiko patch 32: https://lore.kernel.org/all/sashiko-outbox-237986@kernel.org/
- Sashiko patch 34: https://lore.kernel.org/all/sashiko-outbox-237994@kernel.org/
- Sashiko patch 38: https://lore.kernel.org/all/sashiko-outbox-238043@kernel.org/
- Sashiko patch 39: https://lore.kernel.org/all/sashiko-outbox-238021@kernel.org/
- Sashiko patch 41: https://lore.kernel.org/all/sashiko-outbox-238044@kernel.org/
- Sashiko patch 42: https://lore.kernel.org/all/sashiko-outbox-238121@kernel.org/
- v10 cover: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- v9 cover: https://lore.kernel.org/all/cover.1795181240.git.mathieu.desnoyers@efficios.com/
