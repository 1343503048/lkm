---
id: sched-20261203-001
date: '2026-12-03'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1796296313.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
current_version: v14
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
- version: v14
  msgid: <cover.1796296313.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-03'
  summary: 39 补丁（+13009/-530）：新增 patch 5/6/7（dl_overrun 持锁清、回类旧带宽折扣、inactive timer
    bail），patch 8 按 Juri 方案重写（保留 constrained deadline、删 dl_inactive_pending 与 timer
    重启）；153 用例通过
  review_outcome: sashiko 对 patch 01/02/08/09/10 报 15 项（patch 08 一项 High、patch 09/10
    多项 Medium）；Juri 待 14 号后复审
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v14 sashiko 对 patch 01/02/08/09/10 的 15 项发现待处理（patch 08 switched_from_dl 清掉保留
    deadline 为 High）
  - Juri 对重写后的 v14 尚未复审，14 号后只回来一周
  - patch 24 给 Waiman 的两个 cpuset 问题未获答复
  - Peter 对 patch 1/2（priority inheritance）的 review 未获取到
  next_action: Mathieu 回应 sashiko 对 v14 的 15 项发现并发出 v15（优先修 patch 08 的 switched_from_dl
    交互）；Juri 在可用窗口复审；Waiman 答复 patch 24 两问；Peter 评审 patch 1/2；随后由 Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 v14 patch 08 中 switched_from_dl() 清零保留 deadline 的 High 发现与 PI-boosted
    重置顺序
- kind: review
  description: 评估 patch 09/10 的全局 dl_departed_lock、关 IRQ 重建与 tasklist_lock 遍历开销
- kind: testing
  description: 在 cgroup v1、threaded cgroups、sched_ext server、不等容量 CPU 上复跑三个 deadline
    selftest
- kind: discussion
  description: 回应 cover 向 Waiman 提的 cpuset hotplug dry run 与 valid-but-no-CPU partition
    问题
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 42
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
- sched-20261202-001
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：**v13 发出（36 补丁，+12478/-539）**。最大变化是按 Juri 要求把大部分 priority inheritance 改动拆到独立后续系列，只剩 patch 1/2（修 PI 相关后果）留在本系列；新增 patch 31–35 修 rebuild 期间离开 class / 死亡任务的带宽计数并加 warning；按 Juri 给的顺序把 5 个仅依赖 first series 的修复排在最前（1–5）。当日 Juri 给 patch 1–4 `Reviewed-by`，对 patch 5 提出两项独立修复建议与更简洁的替代思路；sashiko-bot 对 v13 的 9 个补丁报 12 项问题。
- sched-20261203（今天）：**Juri Lelli 与 Mathieu Desnoyers 就 v13 patch 5 的简化方案达成一致**（0-lag 释放时仅清 runtime、保留 constrained task 的 deadline，去掉 `dl_inactive_pending` 与 timer 重启；Juri 建议把 `inactive_task_timer()` 的 bail 拆成独立修复；对 Mathieu 提出的 inactive timer 窗口问题，Juri 认为可留作 known limit）。**同日 Mathieu 发出 v14（39 补丁，+13009/-530）**，落实 Juri 的全部要求：新增 patch 5/6/7（`dl_overrun` 在 rq lock 下清、回类旧带宽折扣、inactive timer 对 active 任务 bail），patch 8 按 Juri 方案重写；Juri 先前 `Reviewed-by` 保留在 patch 1 与 patch 3。v14 发出后 sashiko-bot 对 patch 01/02/08/09/10 报出 15 项新发现（含 patch 08 一项 High），Mathieu 尚未回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基修复已成「first」独立系列，本系列是其余部分，叠放在 first series 之上，覆盖 root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v13 cover 强调：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 错误，root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；其余 bug 给任务超出 reservation 的 runtime，或令 rt_mutex waiter 排序错误，deadline 任务会因此错过截止期。三个更严重后果是读码发现的（非复现）：rebuild 触发 `BUG_ON()`（v13 patch 18）；rt_mutex owner 把已退出任务保留为 deadline donor，下次 refill 会读已释放内存（v13 patch 1）；任务可能永不运行（v13 patch 2）。

v13 cover 还说明：patch 4/5 同时修复 first series 的回归——配合 first series 的 patch 9 与 patch 11，constrained task 可离开 class 后在 0-lag time 之后、下一 period 之前回来，此时会立即开始新 period 并获得超过带宽的 runtime；因此 patch 4/5 应与 first series 一起或其紧随合入。

v14 cover 继续同样描述：多数 bug 在带宽记账（root domain 超额接纳或拒绝本可容纳的任务），其余给任务超出 reservation 的 runtime 导致错过截止期；三个读码发现的严重后果（patch 21 rebuild 触发 `BUG_ON()`；patch 1 rt_mutex owner 保留已退出任务为 deadline donor 导致 refill 读已释放内存；patch 2 任务永不运行）。v14 特别说明：patch 1–8 是 Juri 点名的修复，不含对 patch 9–39 的依赖，可单独叠在 first series 上；patch 1/2 涉及 priority inheritance 但为上述严重后果留在本系列；patch 4 与 patch 8 还修 first series 的回归（constrained task 在 0-lag 后、下个 period 前回类会立即开新 period 并获得超带宽 runtime），应与 first series 一起或其紧随合入。

## 技术方案

（承接 v12 的分组描述）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **仅依赖 first series 的修复（1–5）**：1 `Hold a reference on the deadline donor of a boosted task`（`dl_set_donor()` 用 `tryget_task_struct()` 拿引用，失败重读、最多 8 次后 warn 并用 top waiter 自身作 donor）；2 `Replenish a throttled task boosted while asleep`；3 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()`（带宽和在 `__dl_add/sub()` 可能越过 S32_MAX，64 位除法）；4 `Count the 0-lag time from the next period`（constrained task 留到付清已运行带宽）；5 `Keep a departing constrained task until its next period`。
- **root domain 重建（6–11）**：6 保留离开任务带宽（`dl_departed_list` 等 0-lag time）；7 从 task list 重建 root domain 记账；8 记录持有某任务带宽的 root domain（取代 Juri 被 Ingo 从 sched/urgent 移除的 fix 1/4，记录计数该任务带宽的 CPU）；9 rebuild 时排除已释放带宽的 dying 任务；10 新增 `deadline_rebuild_test`；11 补 7 个 `deadline_bw_test` 用例。
- **cpuset attach（12–17）**：12 带宽只在 attach 腾出空间处迁移（新 `set_cpus_allowed_bw_reserved()` 标 `SCA_DL_BW_RESERVED`）；13 `cgroup/cpuset: Wait for an attach before rebuilding the sched domains`；14 policy/affinity 变更等待进行中的 cpuset attach；15 attach 未迁移的带宽归还；16 在目标任务迁入的 root domain 预留 attach 带宽；17 补 24 个自测用例。
- **root domain 语义（18–23）**：18 rebuild 按任务实际运行的 root domain 计数；19 将任务带宽移到其运行的 root domain；20 mask 中有该 root domain CPU 时为其选该 CPU；21 拒绝 offline 掉任务在其计数 root domain 中的最后一个 CPU，以及让 partition 失效并移动 deadline 任务的 offline；22 cpuset 变更若令 deadline 任务在计数 root domain 无 CPU 则拒绝；23 补 36 个自测用例。
- **extra_bw（24）**：`Count only active CPUs when spreading extra_bw`（offline 迁移与 rebuild 时只按 active CPU 分摊带宽变化）。
- **参数变更（25–30）**：25 replenishment timer 用新参数取消；26 runtime 在任何参数变更时封顶于 `dl_runtime`；27 回到 class 可运行的任务按 wakeup 检查 runtime；28 `Record the start of the period`（无功能变化）；29 新参数应用到进行中的 period，任务保留已超用债务并按新带宽偿还；30 补 24 个自测用例。
- **rebuild 期间的 departed task（31–35）**：31 统计 rebuild 遍历 task list 期间离开 class 或死亡的任务；32 boost 把 rebuilt 丢弃的 departed task 带回 class 时重新计数；33 被 reap 的 deadline 任务放入 departed list，rebuild 仍计到它最后一次 schedule；34 runqueue 保留 out-of-class 任务或已清参数任务的带宽时 WARN；35 补 2 个用例。
- **36**：把三个 deadline 自测共用 helper 移到 `deadline_utils.h`。

**v14 的技术方案（今天，39 补丁）**：

- cover 明确分组：1–8 为仅依赖 first series 的修复；9–14 root domain 记账重建；15–20 cpuset attach；21–26 任务 root domain（partition 与 isolcpus=domain）；27 extra_bw；28–33 参数变更；34–38 rebuild 期间的 departed task；39 自测 helper 移入共享头文件。
- **patch 5（新增，Juri 发现）`Clear dl_overrun under the rq lock`**：`check_dl_overrun()` 无 rq lock 用普通 store 清 `dl_overrun` 位域，x86 整字读写会回写覆盖同一 word 中其它已变更的标志；改为新增 `dl_task_clear_overrun()` 在 `task_rq_lock()` 下清（`Fixes: 34be39305a77`，`Reported-by: Juri Lelli`，`Closes:` 指 Juri 评审邮件）。
- **patch 6（新增，Juri 发现）`Admit a returning task without the bandwidth it holds`**：`sched_dl_overflow()` 对 0-lag 前回类的任务传 `old_bw=0` 做准入，导致满 root domain 下 `sched_setattr()` 返 `-EBUSY`；改为当 inactive timer 仍 active 时把旧带宽计入 `__dl_overflow()` 折扣（`Fixes: 387e31300b57`，`Reported-by: Juri Lelli`），新增用例 `params_return_full`。
- **patch 7（新增，从 v13 patch 5 拆出）`Leave an active task alone in the inactive timer`**：`inactive_task_timer()` 先检查任务离开 class 或正在死亡，后看 `dl_non_contending`，导致 wakeup 后死亡的任务仍走释放分支把带宽留在 `running_bw`/`this_bw`；改为 handler 看到任务已回类且 active 时不做动作（独立修复 v7.4-rc2 上的 race）。
- **patch 8（按 Juri 方案重写，替代 v13 patch 5）`Keep the deadline of a departed constrained task`**：0-lag 释放时照 v7.4-rc2 归还带宽，但对 constrained task 只清 runtime、保留 deadline（新 helper `dl_release_params()` 在 `task_non_contending()` 与 `inactive_task_timer()` 两个释放路径调用，取代 `__dl_clear_params()`）；回类任务在下一 period 前无 runtime，`dl_check_constrained_dl()` 节流、`dl_check_resched` 等路径按在类任务处理；v13 的 timer 自重启与 `dl_inactive_pending` 全部删除。
- **其余 v14 相对 v13 的变化**：patch 9（原 6）不再把离开任务放上 departed list（因 patch 8 改为立即释放），若计数旧带宽的 root domain 与回类目标一致，`sched_dl_overflow()` 在同一锁区交换新旧带宽；patch 21（原 18）cpuset attach 为目标在 rebuild 中被漏计的任务预留空间再计数；patch 22（原 19）blocked 任务迁到 mutex owner CPU 时带宽留在原 root domain（配合 proxy execution 的 `migrate_task_rq()` 调用）；patch 23（原 20）`dl_bw_def` 记录默认 root domain 是否计数该任务并在 rebuild 时重设；patch 25（原 22）新增拒绝「写 cpuset 使 partition root 失效并令 deadline 任务改变 root domain」，并检查只归还 CPU 的 partition root；patch 26 增 4 个用例；patch 31（原 28）`dl_release_params()` 同时保留 period 起点 `period_start`；patch 33 增 `params_return_full` 用例；patch 34/35 用新 `dl_task_count_cpu()` 选 CPU 计数（不询问 cpuset）；patch 36（原 33）`dl_task_unhash()` 在 rq lock 下读 `dl_bw`，reaped 任务在记录 CPU inactive 时改在 mask 内 active CPU 计数，boost 把已退出任务带回 class 时 rebuild 也计它；patch 38 修 `pi_deboost_during_rebuild` 在少于 4 个非 isolated CPU 时的越界读。
- **v14 cover 的 backport 说明**：patch 1 在旧 stable 需 `8671bad873eb`（早于 v6.12 还需 `tryget_task_struct()`，来自 `a8532fac7b5d`）；patch 5–8 各自叠在 patch 4 上；patch 9 需 patch 6/8；patch 9–25 成组；patch 11 取代 Juri 被 Ingo 从 sched/urgent 移除的 fix 1/4。
- **已知限制（cover）**：patch 8 令 runtime 尚多就离开的 constrained task 在 deadline 前到达 0-lag、在 deadline 与下个 period 之间回类时整段 period 无 runtime（若留在 class 本可用到 deadline）；PI boost 会替换离开任务保留的 deadline、deboost 清掉，若随后在下个 period 前回类会立即开新 period（将由 PI 系列处理）；inactive timer 跨 period 窗口（Juri 认为可留作 known limit）。

## 版本演进与当前进展

*current_version: v14（2026-12-03，`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，39 补丁）*。

- v9（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁。
- v10（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：40 补丁。
- v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`）：43 补丁，收到 sashiko 对 10 个补丁的 19 项复审发现。
- v13（2026-12-02，`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`）：36 补丁，PI 部分拆出、Juri 点名的 1–5 排前、新增 31–35；Juri 给 patch 1–4 `Reviewed-by`，对 patch 5 提修改方案；sashiko 报 12 项。
- **2026-12-03 凌晨**：Mathieu 回复 Juri 的 v13 patch 5 review（`<9430f4cd-bdb6-4003-98a2-740296aed499@efficios.com>`）：接受两项独立修复（新增 `dl_task_clear_overrun()` 在 `task_rq_lock()` 下清 `dl_overrun`；`sched_dl_overflow()` 对 0-lag 前回类任务折扣 active inactive timer 的旧带宽，并新增 `params_return_full` 用例）；接受 Juri 的简化方案（0-lag 释放只清 runtime 保留 deadline，`dl_inactive_pending` 与 timer 重启都去掉，`reenter_asleep_late_in_gap` 3/3 通过）；把 `inactive_task_timer()` 对回类任务的 bail 拆成独立修复（v7.4-rc2 race）；说明从 patch 6 起 departed task 记录计数其旧带宽的 CPU、跨 root domain 回类时旧带宽在第二个锁区移除并列为 known limit；列出两项代价与一个开放问题（inactive timer 可跨 period，若 handler 等 rq lock 期间任务离开 class 会提前释放带宽）。
- **今天 15:27**：Juri 回复（`<axEZ88Ol8IJdCGBv@jlelli-thinkpadt14gen4.remote.csb>`）：对该窗口「I'd leave it open」，认为 v7.4-rc2 已存在、rework 未加宽且极难命中，可列为 known limit/corner case；感谢 Mathieu 把两个修复与 bail 作为独立补丁并新增测试用例，表示等 v14 出来后复审，但提醒「今天之后我 14 号只回来一周，然后消失到新年」。
- **今天 22:58**：**v14 发出（39 补丁，+13009/-530，基于 first series + 更新后的 patch 10）**。相对 v13：新增 patch 5/6/7，patch 8 替换 v13 patch 5，原 6–36 顺延为 9–39；patch 1 带 Juri 的 `Reviewed-by`；patch 22 因 proxy execution 新补丁改动；其余按 Juri 对 v13 patch 5 的 review 与 Sashiko 对 v13 的复审修改；新增已知限制；测试扩到 153 个用例。
- **今天 23:29–23:57**：sashiko-bot 对 v14 的 patch 01/02/08/09/10 逐补丁复审，共报 15 项：patch 01 1 Medium（`dl_replace_donor()` 在持 rq lock 下 `put_task_struct()` → `call_rcu()` 可递归取锁）；patch 02 1 Low（`Fixes:` 标签应指向 `aee38ea95419` 而非 `feff2e65efd8`）；patch 08 6 项（1 High：`switched_from_dl()` 在 queued constrained task 离开时把刚保留的 deadline 清零；5 Medium：`dl_release_params()` 非幂等、PI boost 在 `update_dl_entity()` 中被破坏、保留陈旧 deadline、future deadline 配零 runtime、保留已 replenish 的下 period deadline）；patch 09 3 Medium（全局 `dl_departed_lock` 跨 `dl_b->lock` 与 `__dl_update()`、跨所有 root domain 持锁且关 IRQ、`dl_clear_root_domains()` 中 departed 带宽归属错误）；patch 10 4 项（1 Medium：rebuild 在 `tasklist_lock` 下遍历全部线程；3 Low：死代码/陈旧命名/`dl_bw` 无标记读数据竞争）。本日缓存中 Mathieu 尚未回复这些发现，也无新版本。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：
  - 对 v13 patch 1–4 已给 `Reviewed-by`（v14 保留在 patch 1/2/3 等；patch 1 今日再次确认）。
  - 对 v13 patch 5：无正确性异议但认为补丁难读；今日确认接受 Mathieu 按他的方案重写（0-lag 释放时只清 runtime 保留 deadline）并感谢把 `check_dl_overrun()` 与 `sched_dl_overflow()` 两个修复、`inactive_task_timer()` bail 拆成独立补丁。
  - 对 Mathieu 提出的 inactive timer 跨 period 窗口：明确「I'd leave it open」，理由是 v7.4-rc2 已存在、rework 未加宽、极难命中（handler 需在 `__run_hrtimer()` 标记后到 `task_rq_lock()` 之间停顿约一个 period），建议列为 known limit 或 corner case。
  - 明确时间约束：今天之后只会在 14 号回来一周，然后休假到新年，所以 v14 的复审可能较慢。
- **sashiko-bot（AI review，非维护者）**：对 v14 patch 01/02/08/09/10 报 15 项问题，其中 patch 08 的 `switched_from_dl()` 清零保留 deadline 标为 High（会令回类任务绕过节流、超出带宽）；patch 09/10 的全局锁与 `tasklist_lock` 遍历标为 Medium。作者尚未答复。
- **Mathieu Desnoyers（作者）**：逐条回应 Juri，全部按 Juri 方案在 v14 落地；v14 cover 公开说明本系列由 LLM 编码助手在其指导下编写与测试，他熟悉 SCHED_DEADLINE 概念但不熟悉实现，请熟悉代码的评审者仔细阅读 fix；请 Peter Zijlstra 重点 review（尤其 patch 1/2 涉及 priority inheritance），请 Waiman Long 就 patch 24 回答两个问题（cpuset hotplug 更新是否要 dry run 后续补丁；offline 留下 valid 但无 CPU 的 partition 是否预期）。
- **Peter Zijlstra、Ingo Molnar、Waiman Long**：v14 提及/CC，但本日缓存未见回复；Mark Rutland/Thomas 等未发言。
- 无 NAK。主要未决：v14 新暴露的 15 项 sashiko 发现（patch 8 High、patch 9/10 Medium/锁与遍历开销）、Waiman 对 patch 24 两问的答复、Peter 对 PI 相关 patch 1/2 的 review、以及 Juri 度假导致的复审延迟。

## 合入评估

*likelihood=medium*。v14 已把 Juri 对 v13 的所有要求落实（新增 5/6/7、按方案重写 patch 8、保留 `Reviewed-by`），测试矩阵扩到 153 用例并全过，方向与设计已获 Juri 认可；但 v14 当天即被 sashiko-bot 新报 15 项问题（patch 8 一项 High 直接涉及 Juri 方案与 `switched_from_dl()` 交互，patch 9/10 有全局 raw spinlock 与 `tasklist_lock` 长遍历的 Medium 质疑），Waiman 对 patch 24 的两个问题未答，Peter 对 patch 1/2 未 review，且 Juri 14 号后才可能复审。

*blocking_issues*：
- v14 sashiko 对 patch 01/02/08/09/10 的 15 项发现待处理，尤其 patch 08 `switched_from_dl()` 清掉保留 deadline 的 High 发现；
- Juri 对重写后的 v14（含 patch 8 与新增 5/6/7）尚未复审，且其 14 号后才回来；
- patch 24 给 Waiman 的两个 cpuset 问题未获答复；
- Peter 对 patch 1/2（priority inheritance）的 review 未获取到。

*next_action*：Mathieu 回应 sashiko 对 v14 的 15 项发现（优先修正 patch 8 的 `switched_from_dl()` 交互）并发出 v15；Juri 在其可用窗口复审；Waiman 答复 patch 24 两问；Peter 评审 patch 1/2；随后由 Ingo 收取并与 first series 一起排队。

## 效果评估

正确性修复，无性能基准数据。v14 cover 给出测试矩阵：**153 个测试用例**（`deadline_bw_test` 145 个）在 20 个 4–8 vCPU QEMU guests 全部通过（覆盖 proxy execution 开/关、PREEMPT_RT、无 CONFIG_CPUSETS、CONFIG_RT_GROUP_SCHED、isolcpus=domain 于 CPU 1-2/0-1/6-7 部分配 PREEMPT_RT），带 lockdep 且无 kernel warning；31 个需 isolated CPU 的用例在无 isolated CPU 的 guest 跳过；3 个 kmemleak guest 跑完整系列无泄漏；每个 test patch 处 12 个 guest 的 kernel 与用例通过；39 个 patch 各自可编译，并逐 patch 验证 tinyconfig / 无 CONFIG_RT_MUTEXES、逐 test patch 验证无 CONFIG_CPUSETS / PREEMPT_RT / CONFIG_RT_GROUP_SCHED，`test_cpuset_prs.sh` 通过；明确列为未测试：cgroup v1 cpusets、threaded cgroups、sched_ext server、不等容量 CPU。另 cover 说明单 CPU CBS 模拟器搜索验证无任务超带宽、admitted task 满足 deadline（未在 v13/v14 规则上重跑搜索），v13 的 Spin 模型未含 v14 改动。本日 sashiko 与 Juri 的发现均为静态/路径级正确性缺陷，无新增实测数字。

## 我可以参与的点

- **review**：核对 v14 patch 08 中 sashiko 报的 High 发现——`switched_from_dl()` 底部 `if (!p->dl.dl_runtime) { p->dl.deadline = 0; p->dl.runtime = 0; }` 是否会把 `task_non_contending()` → `dl_release_params()` 刚保留的 deadline 清掉，以及把 PI-boosted 任务的重置移到 `task_non_contending()` 之前是否完整。
- **review**：审阅 sashiko 对 patch 09/10 的锁与开销质疑（`dl_departed_lock` 跨 `dl_b->lock`/`__dl_update()`、`dl_clear_root_domains()` 关 IRQ 遍历所有 root domain、`dl_rebuild_rd_accounting()` 持 `tasklist_lock` 遍历全部线程），评估是否可改回按 root domain 细粒度加锁或仅在 `dl_nr_bw_tasks` 非零时触发。
- **testing**：在 cgroup v1 cpusets、threaded cgroups、sched_ext server、不等容量 CPU 等 cover 自列「未测试」组合上复跑 `deadline_bw_test`/`deadline_rebuild_test`/`deadline_switch_test`，并针对 patch 6 的 `params_return_full` 与 patch 8 的 `reenter_*_in_gap` 做复现确认。
- **discussion**：回应 v14 cover 向 Waiman 提的两个 cpuset 问题（hotplug 更新 dry run 后续补丁、offline 留下 valid 但无 CPU partition 是否预期），或从 cpuset 顺序语义角度分析 patch 24 对父子 partition 更新顺序的建模缺口。

## 参考链接

- v14 cover: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 01: https://lore.kernel.org/all/22d46c764dc269349e9d1cbb90c880d349974d2a.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 02: https://lore.kernel.org/all/820b6a522c53eef14d41b0893f72e090ad8da92e.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 05: https://lore.kernel.org/all/75d9b1000ae69e7bc18ef464fc3ce813f33ec90c.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 06: https://lore.kernel.org/all/16136cf033633c7051410b4eb683afe857d32b15.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 08: https://lore.kernel.org/all/65864008a1fdbd111bd0612860a4ccad3f4c7a75.1796296313.git.mathieu.desnoyers@efficios.com/
- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- v13 patch 05: https://lore.kernel.org/all/835511935d961be832cbaf24e902762d1926e611.1796146461.git.mathieu.desnoyers@efficios.com/
- Juri review v13 patch 5（前日）: https://lore.kernel.org/all/axAxdNEE1Q2OuxNQ@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 回复 Juri（今天，方案一致）: https://lore.kernel.org/all/9430f4cd-bdb6-4003-98a2-740296aed499@efficios.com/
- Juri 确认可留作 known limit（今天）: https://lore.kernel.org/all/axEZ88Ol8IJdCGBv@jlelli-thinkpadt14gen4.remote.csb/
- sashiko v14 patch 01（Medium）: https://lore.kernel.org/all/sashiko-outbox-248140@kernel.org/
- sashiko v14 patch 02（Low）: https://lore.kernel.org/all/sashiko-outbox-248109@kernel.org/
- sashiko v14 patch 08（6 项，含 High）: https://lore.kernel.org/all/sashiko-outbox-248143@kernel.org/
- sashiko v14 patch 09（3 项 Medium）: https://lore.kernel.org/all/sashiko-outbox-248147@kernel.org/
- sashiko v14 patch 10（4 项）: https://lore.kernel.org/all/sashiko-outbox-248162@kernel.org/
