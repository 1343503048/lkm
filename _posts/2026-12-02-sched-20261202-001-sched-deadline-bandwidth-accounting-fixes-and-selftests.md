---
id: sched-20261202-001
date: '2026-12-02'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1796146461.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
current_version: v13
patch_series:
- version: v10
  msgid: <cover.1795207232.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-21'
  summary: 40 补丁：修 32 个 bug，新增 6 修复与 14 用例
  review_outcome: sashiko 逐补丁复审；Mathieu 逐条回复
- version: v12
  msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-27'
  summary: 43 补丁：修 35 个 SCHED_DEADLINE bug 并带 selftests
  review_outcome: sashiko 对 10 个补丁报 19 项问题；Mathieu 12-02 逐条回复
- version: v13
  msgid: <cover.1796146461.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-02'
  summary: 36 补丁：PI 部分拆出、Juri 点名的 1-5 排前、新增 31-35 修 departed task rebuild；Juri R-b
    patch 1-4；sashiko 新报 12 项
  review_outcome: Juri 对 patch 5 提替代设计与两项独立修复；Mathieu 确认 v14 修 sashiko 发现
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Juri 对 patch 5 的复杂度/替代设计分歧未定
  - Juri 提出的 check_dl_overrun() 与 sched_dl_overflow() 两项独立修复未加入
  - v13 sashiko 对 9 个补丁的 12 项发现待 v14 修复
  - Peter 对 PI 相关 patch 1/2 的 review 未获取到
  next_action: Mathieu 按 Juri 意见处理 patch 5 并加入两项修复、发出含 sashiko 修复的 v14；Juri 复审后由 Ingo
    收取
contribution_opportunities:
- kind: review
  description: 评估 Juri 对 patch 5 的替代设计（0-lag 释放只清 runtime 保留 deadline）在各路径的等价性
- kind: review
  description: 核对 v13 sashiko 12 项发现对应的 v14 修复与 rq lock 下 dl_task_unhash 的锁顺序
- kind: testing
  description: 在 cgroup v1、threaded cgroups、sched_ext server、不等容量 CPU 等组合复跑 deadline_bw_test/deadline_rebuild_test
- kind: discussion
  description: 回应 cover 向 Waiman 提的 cpuset hotplug dry run 与 valid-but-no-CPU partition
    问题
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 69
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
- sched-20261127-018
- sched-20261128-001
tags:
- deadline
- dl_server
- cgroup
- affinity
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
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：v10 发出（40 补丁，+11432/-531 行），覆盖 Sashiko AI 对 v9 的复审发现，新增 6 个修复与 14 个自测用例（累计修 32 个 bug）；sashiko-bot 当日对 v10 逐补丁复审并在 patch 35/38 提出新的 Medium/High 发现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例；若干问题标记为 known limit。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>：v12 发出（43 补丁），同日 Mathieu 回帖答复 sashiko-bot 对 v11 的 13 条审阅意见并列出 v12 改动；v12 patch 01 又被 sashiko-bot 报 2 个 Medium 发现。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>：系列推进到 v12（43 补丁），本日缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审，共提出 19 项潜在问题（17 Medium + 2 Low），落在 deadline boost 状态机、departing constrained task 的 timer 与带宽释放、blocked/requeued deadline 任务的 period/deadline 初始化以及自测边界；Mathieu 当日尚未回帖。
- sched-20261202（今天）：**v13 发出（36 补丁，+12478/-539）**。最大变化是按 Juri 要求把大部分 priority inheritance 改动拆到独立后续系列，只剩 patch 1/2（修 PI 相关后果）留在本系列；新增 patch 31–35 修 rebuild 期间离开 class / 死亡任务的带宽计数并加 warning；按 Juri 给的顺序把 5 个仅依赖 first series 的修复排在最前（1–5）。Mathieu 同时对 v12 的 sashiko 复审逐条回复；随后 sashiko-bot 对 v13 再审，在 9 个补丁上报出 12 项问题（Mathieu 当日回帖逐条确认并计划在 v14 修）；Juri 给 patch 1 与 patch 2/3/4 **Reviewed-by**，并对 patch 5 给出两条独立修复建议与一个更简洁的替代思路。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基修复已成「first」独立系列，本系列是其余部分，叠放在 first series 之上，覆盖 root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v13 cover 继续强调：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 错误，root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；其余 bug 给任务超出 reservation 的 runtime，或令 rt_mutex waiter 排序错误，deadline 任务会因此错过截止期。三个更严重后果是读码发现的（非复现）：rebuild 触发 `BUG_ON()`（v13 patch 18）；rt_mutex owner 把已退出任务保留为 deadline donor，下次 refill 会读已释放内存（v13 patch 1）；任务可能永不运行（v13 patch 2）。

v13 cover 还说明：patch 4/5 同时修复 first series 的回归——配合 first series 的 patch 9 与 patch 11，constrained task 可离开 class 后在 0-lag time 之后、下一 period 之前回来，此时会立即开始新 period 并获得超过带宽的 runtime；因此 patch 4/5 应与 first series 一起或其紧随合入。

## 技术方案

（承接 v12）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **仅依赖 first series 的修复（1–5）**：1 `Hold a reference on the deadline donor of a boosted task`（`dl_set_donor()` 用 `tryget_task_struct()` 拿引用，失败重读、最多 8 次后 warn 并用 top waiter 自身作 donor）；2 `Replenish a throttled task boosted while asleep`；3 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()`（带宽和在 `__dl_add/sub()` 可能越过 S32_MAX，64 位除法）；4 `Count the 0-lag time from the next period`（constrained task 留到付清已运行带宽）；5 `Keep a departing constrained task until its next period`。
- **root domain 重建（6–11）**：6 保留离开任务带宽（`dl_departed_list` 等 0-lag time）；7 从 task list 重建 root domain 记账；8 记录持有某任务带宽的 root domain（取代 Juri 被 Ingo 从 sched/urgent 移除的 fix 1/4，记录计数该任务带宽的 CPU）；9 rebuild 时排除已释放带宽的 dying 任务；10 新增 `deadline_rebuild_test`；11 补 7 个 `deadline_bw_test` 用例。
- **cpuset attach（12–17）**：12 带宽只在 attach 腾出空间处迁移（新 `set_cpus_allowed_bw_reserved()` 标 `SCA_DL_BW_RESERVED`）；13 `cgroup/cpuset: Wait for an attach before rebuilding the sched domains`；14 policy/affinity 变更等待进行中的 cpuset attach；15 attach 未迁移的带宽归还（`set_cpus_allowed_bw_reserved()` 报告搬动的带宽）；16 在目标任务迁入的 root domain 预留 attach 带宽；17 补 24 个自测用例。
- **root domain 语义（18–23）**：18 rebuild 按任务实际运行的 root domain 计数；19 将任务带宽移到其运行的 root domain；20 mask 中有该 root domain CPU 时为其选该 CPU（`select_fallback_rq()`/`__set_cpus_allowed_ptr_locked()` 保持 deadline 任务在其 root domain）；21 拒绝 offline 掉任务在其计数 root domain 中的最后一个 CPU，以及让 partition 失效并移动 deadline 任务的 offline；22 cpuset 变更若令 deadline 任务在计数 root domain 无 CPU 则拒绝；23 补 36 个自测用例。
- **extra_bw（24）**：`Count only active CPUs when spreading extra_bw`（offline 迁移与 rebuild 时只按 active CPU 分摊带宽变化）。
- **参数变更（25–30）**：25 replenishment timer 用新参数取消；26 runtime 在任何参数变更时封顶于 `dl_runtime`；27 回到 class 可运行的任务按 wakeup 检查 runtime；28 `Record the start of the period`（无功能变化）；29 新参数应用到进行中的 period，任务保留已超用债务并按新带宽偿还；30 补 24 个自测用例。
- **rebuild 期间的 departed task（31–35，新增）**：31 统计 rebuild 遍历 task list 期间离开 class 或死亡的任务；32 boost 把 rebuilt 丢弃的 departed task 带回 class 时重新计数；33 被 reap 的 deadline 任务放入 departed list，rebuild 仍计到它最后一次 schedule；34 runqueue 保留 out-of-class 任务或已清参数任务的带宽时 WARN；35 补 2 个用例。
- **36**：把三个 deadline 自测共用 helper 移到 `deadline_utils.h`。

**v13 相对 v12 的关键改动（cover「Changes since v12」）**：

- 系列从 43 减到 36 补丁：v12 的 21/24/28–33/38–41（及 37 的 boosted task 部分、42 的 PI 用例）移到独立的 priority inheritance 系列；v12 patch 22 移到下一个 rtmutex 系列；按 Juri 要求 v12 patch 37 拆成 v13 patch 28（只记录 period 起点、无功能变化）与 patch 29（把新参数应用到进行中的 period）。
- **patch 1**：按 Juri 建议 `dl_set_donor()` 最多读 8 次 donor；commit message 说明 old stable 需 `tryget_task_struct()` 及正确原因（lockless tryget 需要 `call_rcu()` 释放 task_struct）。
- **patch 4**：message 解释 `dl_time_to_zerolag()` 与 `dl_check_constrained_dl()` 为何跳过尚无 period 的任务，并新增 `Fixes: df8eac8cafce`。
- **patch 5**：新增 flag `dl_inactive_pending` 表示 `inactive_task_timer()` handler 是否仍将行动；`task_non_contending()` 若发现 handler 将行动则留给 handler，否则按无 timer 武装处理；handler 在任务 contention 期间不再动作，避免 dying 任务参数在其最后一次 dequeue 前被清导致 `running_bw`/`this_bw` 泄漏；不再直接调用 `dl_task_depart()` 以便独立叠在 first series 上（该调用移到 patch 6）。
- **patch 22/23**：补 isolated partition root 把 CPU 归还给非 isolated parent 的检查，并允许非 isolated partition root 在父任务仍保留 root domain CPU 时保持有效；新增 4 个 `deadline_bw_test` 用例；`hotplug_user_mask_refused` 一开始允许全部 isolated CPU（修 sashiko 对 v12 指出的 nisol≥3 失败）。
- **patch 29/30**：无 PI 部分时 boosted task 的参数变更在 deboost 后首次 enqueue 按 wakeup 检查；enqueue 也会节流 `sched_setattr()` 后已无 runtime 而被唤醒的任务；`reenter_*_in_gap` 用例等待 T 的第三个 period；多项用例等待 `this_bw` 恢复（修 `random_mix` 偶发失败）。
- Known limits 新增 6 条（patch 6 两条、patch 22 四条），并列出 Juri 指过的 `dl_bw_capacity()` 中 XXX 仍开放等遗留项。

**今日（v12 线程）讨论的补丁细节**：David Laight 指出 patch 20 的 `-(s64)div_u64(tsk_bw, cpus)` 取负顺序与 4096 CPU 上限；Mathieu 答复 v13 保持该实现，并说明 `__dl_update()` 的 RCU-sched 检查只保 root domain 存活、不防两 CPU 同写 `extra_bw`，v13 不修该竞态。

## 版本演进与当前进展

*current_version: v13（2026-12-02，`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`，36 补丁）*。

- v9（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁。
- v10（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：40 补丁。
- v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`）：43 补丁，收到 sashiko 对 10 个补丁的 19 项复审发现。
- 2026-12-02 凌晨：Mathieu 对 v12 sashiko 复审逐封回复（patch 01/05/18/26/30/31/32/34/38/39/41/42 等），确认多数问题并说明归入 v13 或后续 PI 系列（如 patch 38/39/41 的 boost 状态机修法移入 PI 系列，`dl_cannot_run_own()` 统一条件；patch 39 的 stale `pi_tree` 键由 rtmutex 系列 `rt_mutex_enqueue_pi()` 克隆排序键修复）。
- v13（今天）：36 补丁；Juri Lelli 给 patch 1 的 `Reviewed-by`，并给 patch 2/3/4 的 `Reviewed-by`（cover 记录）；Juri 对 patch 5 详细 review。sashiko-bot 对 v13 的 patch 5/6/18/20/30/31/32/33/35 报出 12 项问题（9 Medium + 2 Low 等，patch 33 有 3 项 Medium）；Mathieu 晚间逐封回复确认，并逐项给出 v14 修复计划（如 `dl_clear_root_domains()` 调 `dl_record_bw_cpu()`、`dl_task_unhash()` 在 rq lock 下检查 `dl_bw`、`dl_task_undepart()` 设 `dl_bw_skip_gen`、`dl_task_depart()` 记录离开 CPU 等）。
- Juri 对 patch 5 的意见：代码正确性无异议，但认为补丁难读（约 100 行、半数为注释、120 行 changelog）；提出两项独立修复（`check_dl_overrun()` 无锁清 `dl_overrun` 丢位；`sched_dl_overflow()` 对 0-lag 前回类的任务未扣旧带宽）以及一个更简洁方案：在 0-lag 释放时保留 constrained task 的 deadline（只清 runtime），不再需要重启 timer 和 `dl_inactive_pending`。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：
  - 对 v13 patch 1（hold donor reference）给出 `Reviewed-by`：「This is what I had in mind, and the patch looks OK to me」；cover 同时记录他对 patch 2/3/4 的 `Reviewed-by`。
  - 对 patch 5：无 correctness complaint，但认为实现复杂难 digest；要求（或由他提交）两个独立修复 ahead of patch 5：① `check_dl_overrun()` 用普通 store 清 `dl_overrun` 而无 rq lock，x86 上整字读写会写回陈旧位域，应在 `task_rq_lock()` 下清（`Fixes: 34be39305a77`）；② `sched_dl_overflow()` 让 0-lag 前回类的任务带着 `old_bw=0` 检查，满 root domain 下可能 -EBUSY，应对 active `inactive_timer` 折扣旧带宽（`Fixes: 387e31300b57`）。他并提出更简洁的替代设计（0-lag 释放时仅清 constrained task runtime、保留 deadline），若可行则 timer 重启与 `dl_inactive_pending` 都不需要；否则至少把 `inactive_task_timer()` 对回类任务的 bail 拆成独立修复。
- **sashiko-bot（AI review，非维护者）**：对 v13 的 9 个补丁报 12 项问题（patch 5 两项：pending race 提前释带宽、`dl_task_timer()` 先于 inactive timer 多等一 period；patch 6 两项：`dl_clear_root_domains()` deprecated bw 归属错误、`sched_dl_overflow()` 未持锁折扣；patch 18 `__dl_task_bw_move_cpu()` 缺 `dl_bw_gen` 检查；patch 20 departed task 的 `dl_bw_def` 陈旧；patch 30 死测试模式；patch 31 `dl_task_depart()` 忽略 `cpus_mask`/`dl_bw_def`；patch 32 漏 asleep on inactive CPU；patch 33 三项：`dl_task_unhash()` 无锁检查、rebuild 丢弃 active 任务带宽、stale `dl_bw_cpu`；patch 35 越界读）。Mathieu 已确认并排入 v14。
- **David Laight（社区 reviewer）**：确认 patch 20 取负顺序正确，并质疑 RCU/lockdep 与全局锁必要性；Mathieu 解释后其结束争论。
- **Peter Zijlstra、Ingo Molnar**：cover 请 Peter 重点 review patch 1/2（PI 相关），本日缓存未见 Peter/Ingo 发言。
- **Waiman Long（cpuset 维护者）**：cover 向他就 patch 21/22 提两个问题（是否要 cpuset hotplug update dry run、offline 留下 valid 但无 CPU 的 partition 是否预期），本日缓存未见其回复。
- 无 NAK。主要未决：Juri 对 patch 5 的简化方案/拆补丁要求、两项独立修复是否由作者加入、v14 对 sashiko v13 12 项发现的修复。

## 合入评估

*likelihood=high*。v13 已按 Juri 要求重组（PI 拆出、Juri 点名的 1–5 排前、37 拆分），收获多项 `Reviewed-by`，且 Mathieu 当日即回应全部 sashiko 发现并明确 v14 修复点；自测与验证矩阵完整（148 用例在 20 个 QEMU guests 全过、kmemleak 无泄漏）。但 v13 仍有 12 项 sashiko 发现待 v14、Juri 对 patch 5 的复杂度/设计有实质分歧并要求补两项独立修复，合入前至少还需 v14 与 Juri 对关键补丁的复审。*blocking_issues*：① Juri 提出的 patch 5 替代设计或拆补丁方案未定；② Juri 要求的 `check_dl_overrun()` 与 `sched_dl_overflow()` 两项独立修复未加入；③ v13 的 sashiko 12 项发现需 v14 落地；④ Peter 对 PI 相关 patch 1/2 的 review 未获取到。*next_action*：Mathieu 按 Juri 意见处理 patch 5 并加入两项修复、发出含 sashiko 修复的 v14；Juri 复审后由 Ingo 收取。

## 效果评估

正确性修复，无性能基准数据。v13 cover 给出测试矩阵：**148 个测试用例**（`deadline_bw_test` 140 个）在 20 个 4–8 vCPU QEMU guests 全部通过，覆盖 proxy execution 开/关、PREEMPT_RT、CONFIG_CPUSETS=n、CONFIG_RT_GROUP_SCHED、isolcpus=domain（CPU 1-2、0-1、6-7 部分 PREEMPT_RT），带 lockdep 且无 kernel warning；29 个需 isolated CPU 的用例在无 isolated CPU 的 guest 跳过；3 个 kmemleak guest 跑完整系列无泄漏；每个 test patch 处 12 个 guest 中该 patch 的 kernel 与用例通过、36 个 patch 各自可编译，逐 patch 还验证 tinyconfig / 无 CONFIG_RT_MUTEXES / PREEMPT_RT / CONFIG_RT_GROUP_SCHED / CONFIG_CPUSETS=n，`test_cpuset_prs.sh` 通过。一个 Spin model 检查带宽记账（含 departed list、rebuild 与 boost，假设顺序一致性），在 patch 31–33 下对两任务一 root domain 未发现错误；另用单 CPU CBS 模拟器与随机/对抗任务集搜索验证无 task 超过带宽、admitted task 满足 deadline（但未在 v13 规则上重跑搜索）。本日 sashiko/Juri 发现均为静态/路径级正确性缺陷，无新增实测数字。

## 我可以参与的点

- **review**：审阅 Juri 提出的 patch 5 替代方案（0-lag 释放时只清 runtime 保留 constrained deadline）在 wakeup、runnable return、`dl_check_constrained_dl()` 与 `dl_task_timer()` 各路径下的等价性，判断能否去掉 `dl_inactive_pending` 与 timer 重启。
- **review**：逐条核对 v13 sashiko 12 项发现（patch 6 deprecated bw、patch 18 `dl_bw_gen`、patch 20/31/32/33 departed/undepart/rebuild 记账）对应 v14 计划是否完整，尤其 `dl_task_unhash()` 在 rq lock 下检查的开销与锁顺序。
- **testing**：在更多配置（cgroup v1 cpusets、threaded cgroups、sched_ext server、不等容量 CPU、含 isolcpus=domain 且无 CONFIG_CPUSETS 之外的组合）复跑 `deadline_bw_test`/`deadline_rebuild_test`；验证 Juri 两项独立修复（`check_dl_overrun()`、`sched_dl_overflow()`）的复现与修复。
- **discussion**：回应 Juri 关于 cpuset hotplug update dry run 与 valid-but-no-CPU partition 状态的两个问题，或协助分析 Waiman 视角下的 cpuset 顺序语义。

## 参考链接

- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- v13 patch 01: https://lore.kernel.org/all/1fe992bb3b14c04df8e9d2e58fd9ad794e6f806f.1796146461.git.mathieu.desnoyers@efficios.com/
- v13 patch 05: https://lore.kernel.org/all/835511935d961be832cbaf24e902762d1926e611.1796146461.git.mathieu.desnoyers@efficios.com/
- Juri Reviewed-by patch 1: https://lore.kernel.org/all/aw_oL0jVjsZnK7h-@jlelli-thinkpadt14gen4.remote.csb/
- Juri review patch 5: https://lore.kernel.org/all/axAxdNEE1Q2OuxNQ@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 回应 v12 sashiko patch 01: https://lore.kernel.org/all/20261201161900.284450-1-mathieu.desnoyers@efficios.com/
- Mathieu 回应 v12 sashiko patch 26: https://lore.kernel.org/all/20261201161900.284450-6-mathieu.desnoyers@efficios.com/
- Mathieu 回应 v12 sashiko patch 38: https://lore.kernel.org/all/20261201161900.284450-11-mathieu.desnoyers@efficios.com/
- Mathieu 回应 v12 sashiko patch 41: https://lore.kernel.org/all/20261201161900.284450-13-mathieu.desnoyers@efficios.com/
- sashiko v13 patch 05: https://lore.kernel.org/all/sashiko-outbox-243957@kernel.org/
- sashiko v13 patch 06: https://lore.kernel.org/all/sashiko-outbox-243962@kernel.org/
- sashiko v13 patch 18: https://lore.kernel.org/all/sashiko-outbox-244012@kernel.org/
- sashiko v13 patch 20: https://lore.kernel.org/all/sashiko-outbox-244007@kernel.org/
- sashiko v13 patch 31: https://lore.kernel.org/all/sashiko-outbox-244097@kernel.org/
- sashiko v13 patch 32: https://lore.kernel.org/all/sashiko-outbox-244117@kernel.org/
- sashiko v13 patch 33: https://lore.kernel.org/all/sashiko-outbox-244136@kernel.org/
- Mathieu 回应 v13 sashiko patch 05: https://lore.kernel.org/all/20261202145428.341797-1-mathieu.desnoyers@efficios.com/
- Mathieu 回应 v13 sashiko patch 33: https://lore.kernel.org/all/20261202145428.341797-9-mathieu.desnoyers@efficios.com/
- David Laight 讨论 patch 20: https://lore.kernel.org/all/20261201161454.61083505@pumpkin/
