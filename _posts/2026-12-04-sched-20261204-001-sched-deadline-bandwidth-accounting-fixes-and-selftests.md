---
id: sched-20261204-001
date: '2026-12-04'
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
  summary: cover/changelog 不在当日缓存（未获取到）；从 sashiko 复审可见仍含 patch 12/13/14/16/26/28/31/33/35/36/37/38
    等主题
  review_outcome: sashiko 对 12 个补丁报 51 项问题（1 High + 18 Medium + 32 Low）；作者当日未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v14 patch 36 的 High：release_task() 无条件 task_rq_lock() 回退 exit 路径
  - v14 patch 12/28/31 的 dl_release_params() 双重调用与 switched_from_dl() 擦除 constrained
    deadline/period 状态
  - Juri 要求的 check_dl_overrun() 与 sched_dl_overflow() 两项独立修复是否已加入未确认
  - Juri 对 patch 5 的简化/拆补丁要求是否在 v14 满足未确认（v14 cover 不在缓存）
  - Peter 对 PI 相关 patch 1/2 的 review 未获取到
  next_action: Mathieu 回复并修复 sashiko 对 v14 的 51 项发现（优先 patch 36 High 与 constrained
    deadline 类 Medium），确认 Juri 两项独立修复与 patch 5 方案，发 v15 或请求 Juri 最终 Reviewed-by 后交
    Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 v14 sashiko 51 项发现，重点是 patch 12/28/31 的 dl_release_params()/switched_from_dl()
    问题是否同根因，以及 patch 36 release_task() 锁开销能否条件化
- kind: review
  description: 确认 Juri 提出的 check_dl_overrun() 与 sched_dl_overflow() 两项独立修复是否进入 v14，并评估其
    0-lag 只清 runtime 的简化方案
- kind: testing
  description: 在不对称容量 CPU 与关闭 debugfs 的配置下复跑 v14 deadline_bw_test，验证 sashiko 报的硬编码阈值与
    run_p_cases() 路径
- kind: discussion
  description: 就 patch 36 exit 回归风险与 selftest ext_switched_all() 守卫缺失提供运行日志回复邮件列表
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 12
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
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：v13 发出（36 补丁，+12478/-539）。最大变化是按 Juri 要求把大部分 priority inheritance 改动拆到独立后续系列，只剩 patch 1/2（修 PI 相关后果）留在本系列；新增 patch 31–35 修 rebuild 期间离开 class / 死亡任务的带宽计数并加 warning；按 Juri 给的顺序把 5 个仅依赖 first series 的修复排在最前（1–5）。Mathieu 同时对 v12 的 sashiko 复审逐条回复；随后 sashiko-bot 对 v13 再审，在 9 个补丁上报出 12 项问题（Mathieu 当日回帖逐条确认并计划在 v14 修）；Juri 给 patch 1 与 patch 2/3/4 **Reviewed-by**，并对 patch 5 给出两条独立修复建议与一个更简洁的替代思路。
- sched-20261204（今天）：**v14 已于 2026-12-03 发出**（cover msgid 为 `<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，细节不在当日缓存）；本日缓存只收到 sashiko-bot 对 v14 的 12 封逐补丁自动复审（patch 12/13/14/16/26/28/31/33/35/36/37/38），共 51 项潜在问题（1 High + 18 Medium + 32 Low），其中 patch 36 报 `release_task()` 无条件 `task_rq_lock()` 的 High 级 exit 路径回退；Mathieu 与 Juri 本日缓存中均未回帖。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基修复已成「first」独立系列，本系列是其余部分，叠放在 first series 之上，覆盖 root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v13 cover 继续强调：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 错误，root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；其余 bug 给任务超出 reservation 的 runtime，或令 rt_mutex waiter 排序错误，deadline 任务会因此错过截止期。三个更严重后果是读码发现的（非复现）：rebuild 触发 `BUG_ON()`（v13 patch 18）；rt_mutex owner 把已退出任务保留为 deadline donor，下次 refill 会读已释放内存（v13 patch 1）；任务可能永不运行（v13 patch 2）。

v13 cover 还说明：patch 4/5 同时修复 first series 的回归——配合 first series 的 patch 9 与 patch 11，constrained task 可离开 class 后在 0-lag time 之后、下一 period 之前回来，此时会立即开始新 period 并获得超过带宽的 runtime；因此 patch 4/5 应与 first series 一起或其紧随合入。

今天（v14）的 sashiko 复审把问题进一步细化到具体补丁的补丁级缺陷上：patch 12/28/31 反复出现「`dl_release_params()` 被调用两次或 `switched_from_dl()` 清空被保留的 constrained deadline/period 状态」这一类问题；patch 36 报出唯一 High——`release_task()` 里无条件 `task_rq_lock()` 会回退进程退出路径；patch 26/33/38 则在 selftests 里报出大量边界（未检查 `probe()` 返回、硬编码带宽阈值在不对称 CPU 上失败、`pick_cpus()` 截断 CPU_SETSIZE、未关闭 pipe 导致挂死、`KSFT_SKIP` 误用、未跟踪的 `continue` 等）。

## 技术方案

（承接 v13）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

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

**v13 线程里的补丁细节**：David Laight 指出 patch 20 的 `-(s64)div_u64(tsk_bw, cpus)` 取负顺序与 4096 CPU 上限；Mathieu 答复 v13 保持该实现，并说明 `__dl_update()` 的 RCU-sched 检查只保 root domain 存活、不防两 CPU 同写 `extra_bw`，v13 不修该竞态。

**v14 的变更内容**：v14 的 cover letter 与 changelog 不在当日缓存中，无法从本日邮件确认 v14 相对 v13 具体改了什么（未获取到）；从 sashiko 对 v14 补丁的复审标题可以看出，v14 仍保留并重构了 patch 12（leaving dying task out of rebuild accounting）、13/14（selftests）、16（cgroup/cpuset wait for attach）、26/28/31/33/35/36/37/38 等同主题补丁。

**今天 sashiko 对 v14 报出的问题分布**（均为 AI 静态复审发现，作者尚未回复）：

- **sched/deadline 代码**：patch 12/28/31 三类问题同源——`dl_release_params()` 被调用两次会擦掉 constrained deadline/period 状态；`switched_from_dl()` 清空被保留的 constrained deadline 与 `period_start`；patch 28 另有 `dl_task_timer()` 对已离开任务留下幽灵 deadline、boost 时漏掉 stale callback 检查；patch 35 报 `dl_bw_gen`/`dl_bw_cpu` 数据竞态与缺 ordering；patch 37 报非 DL 迁移时 `set_task_cpu()` 读到冷 `p->dl` 以及 changelog 引用了 `__dl_clear_params()` 而非 `dl_release_params()`；patch 36 报出一项 **High**：`release_task()` 无条件 `task_rq_lock()` 令进程退出路径回退，另有 rebuild 丢弃 `dl_departed_list` 中 `dl_bw_gen` 较旧任务、丢弃 TASK_DEAD/deboost 竞态下的 0-lag 带宽、`dl_clear_root_domains()` 跳过 active CPU 上的 task/CPU 检查三项 Medium。
- **cgroup/cpuset**：patch 16 报两个 Low（cpuset 写路径里重复调用 `cpuset_full_lock()`；commit message 声称 CPU hotplug 从不等待不准确）。
- **selftests**：patch 13/14/26/33/38 共报 4+4+11+9+7 项，集中在阈值在不对称 CPU 上失败、未检查 `probe()`/错误返回值、CPU_SETSIZE 截断、pipe 未关导致挂死、`KSFT_SKIP` 误用/误导、`ext_switched_all()` 守卫缺失、`sched/debug` 轮询开销与 40 秒等待、`partition_*` 用例的 tell 标志反转等。

## 版本演进与当前进展

*current_version: v14（2026-12-03，`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`）*。

- v9（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁。
- v10（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：40 补丁。
- v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`）：43 补丁，收到 sashiko 对 10 个补丁的 19 项复审发现。
- v13（2026-12-02，`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`）：36 补丁；Juri Lelli 给 patch 1–4 的 `Reviewed-by`，对 patch 5 提简化方案与两项独立修复；sashiko 对 v13 的 9 个补丁报 12 项问题，Mathieu 当晚逐封回复并给出 v14 修复计划。
- v14（2026-12-03 发出）：cover 与 changelog 不在当日缓存，无法确认相对 v13 的逐项改动（未获取到）。
- 2026-12-04（今天）：sashiko-bot 对 v14 发出 12 封逐补丁复审（patch 12、13、14、16、26、28、31、33、35、36、37、38），合计 51 项发现（1 High + 18 Medium + 32 Low）；本日缓存中未见 Mathieu、Juri 或其他人的人类回复，也没有 v15。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：v13 时给 patch 1–4 的 `Reviewed-by`；对 patch 5 无 correctness complaint，但认为实现复杂难 digest，要求（或由他提交）两个独立修复 ahead of patch 5：① `check_dl_overrun()` 无锁清 `dl_overrun` 的位域写回问题（`Fixes: 34be39305a77`）；② `sched_dl_overflow()` 对 0-lag 前回类任务未折扣旧带宽（`Fixes: 387e31300b57`），并提出 0-lag 释放时只清 runtime、保留 constrained deadline 的更简洁设计。本日缓存未见 Juri 对 v14 的表态。
- **sashiko-bot（AI review，非维护者）**：本日对 v14 的 12 个补丁报 51 项问题；其中唯一 **High** 在 patch 36（`release_task()` 无条件 `task_rq_lock()` 回退 exit 路径），Medium 集中在 `dl_release_params()`/`switched_from_dl()` 擦除 constrained deadline 与 period 状态（patch 12/28/31）、`dl_task_timer()` 幽灵 deadline 与 stale callback（patch 28）、`dl_bw_gen`/`dl_bw_cpu` 竞态（patch 35）、冷 `p->dl` 读（patch 37）、以及一项 Medium 在 patch 33 与 patch 38 的自测缺陷；其余 32 项为 Low（多为 selftest 健壮性问题）。
- **David Laight（社区 reviewer）**：v13 时确认 patch 20 取负顺序正确并质疑 RCU/lockdep 必要性；本日无新发言。
- **Peter Zijlstra、Ingo Molnar、Waiman Long**：本日缓存未见发言。
- 无 NAK。未决焦点：① patch 5 的简化/拆补丁要求是否已在 v14 落实（v14 cover 未在缓存，未获取到）；② 本日 sashiko 的 51 项发现（尤其 patch 36 的 High 与 patch 12/28/31 的 constrained deadline 擦除类问题）是否已被 Mathieu 接受并将修复；③ Juri 要求的两项独立修复是否加入。

## 合入评估

*likelihood=high*。系列已迭代到 v14，方向明确、Juri 已在多个补丁上给出 `Reviewed-by`，且 v13 的 sashiko 反馈已在 v14 中处理（由 v14 的补丁编号与主题可见）；问题规模已收敛到补丁级细节（constrained deadline 参数清理、`release_task()` 锁开销、selftest 健壮性）。但 v14 收到 sashiko 新的 51 项发现且含 1 项 High，且 v14 的 cover/changelog 不在当日缓存，无法确认 Juri 对 patch 5 的最后意见是否已落实。*blocking_issues*：① v14 patch 36 的 High（`release_task()` 无条件 `task_rq_lock()` 令 exit 回退）需修或论证；② patch 12/28/31 的 `dl_release_params()` 双重调用与 `switched_from_dl()` 清空 constrained deadline/period 状态类问题待修；③ Juri 此前要求的 `check_dl_overrun()` 与 `sched_dl_overflow()` 两项独立修复是否已加入未确认；④ patch 5 的简化/拆补丁要求是否在 v14 满足未确认；⑤ Peter 对 PI 相关 patch 1/2 的 review 未获取到。*next_action*：Mathieu 回复并处理 sashiko 对 v14 的 51 项发现（优先 High 与 Medium），确认 Juri 的两项独立修复与 patch 5 方案，然后发 v15 或由 Juri 给出最终 `Reviewed-by` 后交 Ingo 收取。

## 效果评估

正确性修复，无性能基准数据。前几版 cover 的测试矩阵（v13 时给出）：**148 个测试用例**（`deadline_bw_test` 140 个）在 20 个 4–8 vCPU QEMU guests 全部通过，覆盖 proxy execution 开/关、PREEMPT_RT、CONFIG_CPUSETS=n、CONFIG_RT_GROUP_SCHED、isolcpus=domain，带 lockdep 且无 kernel warning；3 个 kmemleak guest 无泄漏；逐 patch 验证 tinyconfig / 无 CONFIG_RT_MUTEXES / PREEMPT_RT / CONFIG_CPUSETS=n，`test_cpuset_prs.sh` 通过。v14 的测试结果不在当日缓存（未获取到）。本日 sashiko 的发现均为静态/路径级正确性缺陷，无新增实测数字；其中 patch 36 的 High 属于退出路径开销/回归风险，但邮件中未给出量化数据。

## 我可以参与的点

- **review**：逐条核对 v14 sashiko 的 51 项发现，特别是 patch 12/28/31 上「`dl_release_params()` 双重调用擦除 constrained deadline/period」的触发路径是否同一根因，可合并为一个修复；以及 patch 36 `release_task()` 是否可改成只在确有 DL 任务被 reclaim 时才取 `task_rq_lock()`。
- **review**：确认 Juri 此前提出的 `check_dl_overrun()`（`Fixes: 34be39305a77`）与 `sched_dl_overflow()`（`Fixes: 387e31300b57`）两项独立修复是否已进入 v14，并评估 0-lag 释放只清 runtime 的简化方案等价性。
- **testing**：在不等容量/异构 CPU 上复跑 v14 的 `deadline_bw_test`（sashiko 报 patch 13 硬编码带宽阈值在不对称 CPU 上会失败），以及在关闭 debugfs 时复跑 patch 33 的 `run_p_cases()` 路径。
- **discussion**：在邮件列表回复 patch 36 的 exit 回归风险与 patch 14/26 的 selftest `ext_switched_all()` 守卫缺失，提供实际运行日志佐证。

## 参考链接

- v14 cover（由 sashiko 复审的 References 可得）: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- sashiko v14 patch 12: https://lore.kernel.org/all/sashiko-outbox-248189@kernel.org/
- sashiko v14 patch 13: https://lore.kernel.org/all/sashiko-outbox-248180@kernel.org/
- sashiko v14 patch 14: https://lore.kernel.org/all/sashiko-outbox-248179@kernel.org/
- sashiko v14 patch 16: https://lore.kernel.org/all/sashiko-outbox-248191@kernel.org/
- sashiko v14 patch 26: https://lore.kernel.org/all/sashiko-outbox-248256@kernel.org/
- sashiko v14 patch 28: https://lore.kernel.org/all/sashiko-outbox-248271@kernel.org/
- sashiko v14 patch 31: https://lore.kernel.org/all/sashiko-outbox-248294@kernel.org/
- sashiko v14 patch 33: https://lore.kernel.org/all/sashiko-outbox-248315@kernel.org/
- sashiko v14 patch 35: https://lore.kernel.org/all/sashiko-outbox-248329@kernel.org/
- sashiko v14 patch 36: https://lore.kernel.org/all/sashiko-outbox-248360@kernel.org/
- sashiko v14 patch 37: https://lore.kernel.org/all/sashiko-outbox-248334@kernel.org/
- sashiko v14 patch 38: https://lore.kernel.org/all/sashiko-outbox-248338@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
