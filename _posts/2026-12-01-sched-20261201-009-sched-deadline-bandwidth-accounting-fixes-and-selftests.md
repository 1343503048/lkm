---
id: sched-20261201-009
date: '2026-12-01'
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
  summary: 40 补丁：修 32 个 bug，新增 6 修复（20/23/30/36/37/38）与 14 用例
  review_outcome: sashiko-bot 逐补丁复审；Mathieu 11-23 逐条回复并给出 v11 计划
- version: v12
  msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-27'
  summary: 43 补丁：修 35 个 SCHED_DEADLINE bug 并带 selftests，继续消化 Sashiko 复审
  review_outcome: 11-28 sashiko 提 19 项发现；12-01 Juri 给收敛路线与 25/43 Reviewed-by，作者确定
    v13 顶部 23/27/20/25/26、PI 拆出、新增三修复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v13 尚未发出（顶部 5 补丁、departed-list 三修复、26 timer race 修复、25 拆分）
  - rtmutex/PI 拆出的新系列需 Peter Zijlstra 与 Thomas Gleixner 审阅
  - Juri 1 月前评审带宽有限，且按 CPU 记账替代方案待 1 月 RFC 对比
  - patch 18/42 自测边界与拆分后测试结果待 v13 体现
  next_action: Mathieu 发 v13 与独立 PI 系列；Juri 优先评审顶部 crash/hang 修复；Peter/Thomas 评审 PI
    系列；1 月对比记账 RFC
contribution_opportunities:
- kind: review
  description: 审阅 v13 顶部 23/27/20/25/26、新 patch 31/32/33 与 patch 5 的 dl_inactive_pending
    timer 修复
- kind: testing
  description: 在 PREEMPT_RT、CPUSETS=n、isolcpus=domain(nisol>2)、hotplug/partition 下复跑
    deadline_bw_test/deadline_rebuild_test
- kind: discussion
  description: 整理按 CPU 记账新方案与当前方案的复杂度/正确性对比；协助 Peter/Thomas 判断 PI bug 是否留给 proxy execution
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 6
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
- sched-20261128-001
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
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>：系列已推进到 **v12（43 补丁，覆盖 `1/43`…`43/43`）**。本日缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审，集中复现 `18/43`、`26/43`、`30/43`、`31/43`、`32/43`、`34/43`、`38/43`、`39/43`、`41/43`、`42/43`，共提出 19 项潜在问题（17 项 Medium + 2 项 Low），落在 deadline boost 状态机（patch 38/39/41）、departing constrained task 的 timer 与带宽释放（patch 26/34）、blocked/requeued deadline 任务的 period/deadline 初始化（patch 30/32）以及自测边界（patch 18/42）；Mathieu 当日尚未回帖回应这批 v12 发现，v13 尚未发出。
- sched-20261201（今天）：**Juri Lelli 对 v12 给出方向性评审并开始收敛**：① 表示接下来约一周到假期前只处理最高优先级（crash/hang 修复 23、27 及 20，以及 25、26），其余 1 月前可能反馈很慢或没有；② 认为 rtmutex/PI 部分扩张 DEADLINE PI 太多（held boosts、donor periods、hard irq 中 `rt_mutex_setprio()` 的 irq_work），而 proxy execution 本应取代该代码，倾向只保留正确性所需改动，且需 Peter/Thomas 把关；22 像老 RT 优先级 bug 可另发；③ 提出完全不同的记账方案（按 CPU 维护 task 带宽和，重建时只对 root domain 的 CPU 求和，不遍历任务）并将于 1 月发 RFC 对比；④ 认为 26 需先修 Sashiko 报告的 race（前两项发现）；⑤ 更易审阅的做法是拆分（`period_start`/`dl_next_period()` 可独立）。Juri 对 25/43 给 `Reviewed-by`，要求给 `dl_check_constrained_dl()` 对 deadline 0 的跳过加注释+changelog，并建议把该 fix 放系列最前。**Mathieu 当晚回复并确定 v13 计划**：v13 顶部按 Juri 顺序放 23、27、20、25、26 五个补丁（可只叠在 first 系列上）；rtmutex/PI 改动拆出到新 PI 系列（给 Peter/Thomas，40 随其移动，22 移到 rtmutex 系列并补 SCHED_FIFO 用例）；v13 只保留 23/27 两个 memory-safety/hang 修复；v13 新增 departed-list/rebuild 三个修复（v13 patch 31/32/33，由代码阅读和 Spin 模型发现，patch 35 加前两个测试）；v13 patch 5 按 `dl_inactive_pending` 修复两处 timer 竞态及退出时 `running_bw/this_bw` 泄漏；25/26 已按 Juri 意见拆分与调整。**David Laight 与 Mathieu 就 20/43 的 32 位截断细节往返**：Mathieu 以 10% CPU / 4 CPU root domain 为例说明 `__dl_update()` 会得到 4294941082 而非 -26214，并分析 `<< 20`、`BW_SHIFT` 与 `rq_attach_root()` 并发丢 `extra_bw`（v7.4-rc2 已存在，v13 不修）。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基 14 修复已独立成「first」系列（2026-11-19 已拆分为独立系列「first bandwidth accounting fixes and selftests」），本系列是 v7 其余部分，叠放在地基系列之上，覆盖更难的单向问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v10 精简为「修 32 个 bug」：patch 13 可直接打死内核；patch 21-23 让 rtmutex 链 walk 中 owner 持有可退出的 donor 从而读已释放内存（UAF）；patch 26 会留下永不运行的任务；其余多数使 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 记错。v10 由 LLM 编码助手在作者指导与评审下写成，作者请熟悉 SCHED_DEADLINE 的人仔细读码。

（承接 <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）v12 的 Sashiko 复审聚焦：离开 class 的 constrained task 的 0-lag 时间与 inactive timer 重启竞态可能提前释放带宽或泄漏 `running_bw`/`this_bw`（patch 26/34）；blocked/requeued 任务进入 deadline class 或更换 donor 时 `deadline` 仍为 0/已过期的窗口会让 rtmutex 排序或 lock steal 选错任务（patch 30/32）；held boost 在 donor 更换、donor 参数被清、sleeping 任务 deboost、`runtime <= 0` 等边界上可能丢失 throttle/past deadline（patch 38/39/41）；并有两个自测在 `nisol > 2` 或 constrained task 退出后提前 probe 的边界（patch 18/42）。

（今日 2026-12-01）Juri 首次给出收敛路线：把系列按「最高优先级 crash/hang 修复（23、27、20 及 25、26）」先行，把 rtmutex/PI 改动与可能被 proxy execution 取代的部分拆出、交给 Peter/Thomas；并指出 26 的 Sashiko race 需先修。Mathieu 据此确定 v13 的结构（见技术方案与版本演进）。

## 技术方案
（承接 v10）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **root domain 重建（1-6）**：保留退出任务带宽、从 task list 重建、记录持有某任务带宽的 root domain、重建时排除已释放带宽的 dying 任务；patch 3 在 `move_became_deadline_no_room` 中把 move 后的变更失败从 EPERM 改 EBUSY。
- **cpuset 附着（7-12）**：带宽只在 attach 腾空间处迁移、attach 完成前等待、policy/affinity 变更等待进行中的 attach；patch 16 在「offline 使 sibling partition 失效」时也拒绝。
- **root domain 语义（13-18）**：patch 15 让 offline 迁移先保持在 root domain 内再 WARN；patch 16/17 拒绝让 deadline 任务在计数 domain 内失去 CPU 的 offline / cpuset 变更。
- **extra_bw（19-20）**：patch 20 修 32 位截断——带宽和在 `__dl_add/sub()` 里可能越过 S32_MAX。
- **rtmutex 链 walk（21-24）**：patch 22 移除第二个提前终止点；patch 23 让 boosted 任务持有 donor 引用（`dl_set_donor()` 用 `tryget_task_struct()`，修复链 walk 被抢占时 donor 可退出的 UAF）。
- **deadline boost（25-31）**：patch 25 deboost 取消 refill 武装的 inactive timer；patch 28 从 `dl_set_donor()` 装入的 donor 检测新 donor；patch 30 `task_blocks_on_rt_mutex()` 刷新 FUTEX_CMP_REQUEUE_PI requeue 任务的 deadline。
- **参数变更（32-39）**：patch 35 `rt_mutex_setprio()` 先 deboost 再比较；patch 36/37/38 分别「重调度入队即被节流的运行任务」「跨 dl_deadline 变更保持 period 起点（新字段 period_start）」「boost 无法在自身 reservation 上运行的 owner」；patch 40 共享 deadline 自测 helper。

（承接 <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）v12 的 Sashiko 复审发现（patch 18/26/30/31/32/34/38/39/41/42 共 19 项，17 Medium + 2 Low）在今日 Mathieu 的 v13 计划中被逐项处理或分流：

- **v13 的排序与拆分**：v13 顶部五个补丁按 Juri 顺序为 23、27、20、25、26，且可单独叠在 first 系列上 `git am`；25/26 位于其后（25 最终成为 v13 patch 4，在 23、27、20 之后，不再依赖它们）。rtmutex 与 PI 变更移出 v13，另成给 Peter/Thomas 的 PI 系列（叠在 v13 之上发出）；40 随 PI 系列移动（须在 38/39 之后）；PI 系列一个测试用例需要 22，22 移到作者的 `locking/rtmutex: priority inheritance fixes and tests` 系列并加 SCHED_FIFO 用例；v13 仅在 PI 相关变更中保留 23、27（memory safety 与 hang 修复）。
- **PI 拆出的具体 bug 类别**（每项都有测试/复现/模型/阅读依据）：任务运行超过其 reservation（28、37 中 boosted 任务部分、40、41）；deadline waiter 等待无法运行的 owner 的下一个 period（38、39）；deadline 为 0 或已过的 waiter 抢先于更早 deadline 的 waiter 获锁（30、32）；`this_bw`/`total_bw` 对 boosted 任务计错导致 WARN 或 `sched_setattr()` 拒绝本可容纳的任务（29、31）；锁环中 `rt_mutex_setprio()` 可让无 deadline policy 的任务成为自身 donor（38 一部分）；链 walk 过早终止使末端 owner 保留旧 donor（21）。Mathieu 说明 held boosts 与 donor periods 为 28、38 的修复所需，irq_work 为 39 所需，并指出 throttling owner 的代码持 rq 锁而 `rt_mutex_setprio()` 需要嵌套在 rq 锁外的 owner `pi_lock`；若 Juri/Peter 愿意把某些 bug 留给 proxy execution，他会 drop 对应补丁。
- **26 的 Sashiko race 修复（v13 patch 5）**：两处发现都发生在 inactive timer handler 运行中、timer 无法取消时：① 新标志 `dl_inactive_pending` 指示 handler 是否仍会释放带宽或重启 timer，若是则 `task_non_contending()` 交给 handler 处理；② 重启后的 timer 可能在任务回到 class 后触发，下一次 `task_non_contending()` 像 v12 那样取消；若在此之前触发，handler 因 `dl_non_contending` 已清而放过任务；这同时修复第三项发现（退出时 `running_bw`/`this_bw` 残留）。v13 中 26 不再调用 `dl_task_depart()`，因此不依赖 1–19；26 把部分 departing 任务交给 timer handler；departed list 补丁 1 改为 v13 patch 6，排 26 之后并把这类任务加入列表。
- **v13 新增的三项 departed-list/rebuild 修复**（由代码阅读与 Spin 模型发现，均会使 `total_bw` 暂时漏算任务带宽、admission control 可能放行过多）：v13 patch 31——任务在 rebuild 遍历 task list 时离开 class；v13 patch 32——boost 把 rebuild 已丢弃带宽的 departed 任务带回 class；v13 patch 33——任务在最后一次 schedule 前被 reap。v13 patch 35 为前两项加测试用例。
- **25 的拆分与修正**：按 Juri 意见拆为两枚（v13 patch 28/29）：第一枚只记录 `period_start`；第二枚应用规则并从 `period_start` 计算 `dl_next_period()`（boosted 任务部分移入 PI 系列）。Mathieu 说明 `dl_next_period()` 不能在第一枚就从 `period_start` 计数，否则 `deadline_bw_test` 的 `wake_after_deadline_shrunk`、`period_shrunk_no_burst`、`constrained_after_job` 会失败；并补充 `dl_check_constrained_dl()` 的同源 bug（自 `df8eac8cafce "sched/deadline: Throttle a constrained deadline task activated after the deadline"` 起，deadline 0 被当作已过），因此该补丁加第二个 `Fixes:` 指向 `df8eac8cafce`。Juri 的注释文字被接受并调整：节流发生在 `rq_clock` 低于 `dl_period - dl_deadline`（而非 `dl_period`）时。
- **22 的迁移**：Mathieu 同意 22 不依赖 deadline 任务（SCHED_FIFO waiter 也会让链末端 owner 保持旧 RT 优先级），移到 `locking/rtmutex: priority inheritance fixes and tests` 并加 SCHED_FIFO 测试。
- **记账替代方案**：Juri 提出按 CPU 保存任务带宽和（记录在 CPU 上）、rebuild 只对各 root domain 的 CPU 求和，不访问 task、自然保留 departed 任务，可去掉 departed list、`dl_bw_gen` 与 attach bookkeeping 的很大部分；仍是 WIP，计划 2026 年 1 月发 RFC。Mathieu 欢迎对比，认为 `deadline_bw_test` 与 `deadline_rebuild_test` 可用于比较，并主动在 v13 加入三项 departed-list/rebuild 修复作为对比基准。
- **20/43 的 32 位截断讨论（David Laight ↔ Mathieu）**：David 质疑是否可用 `unsigned int cpus`、`<< 20` 是否应为 `<< 19`、常数是否无需重算、以及 `rd->span` 是否互斥更新；Mathieu 解释：u64 步骤不改变结果，问题在 32 位取负 `-(u32)x` 得到 `2^32 - x` 再转 s64，举例 10% CPU 任务（104857）在 4 active CPU root domain 下 `__dl_update()` 会得到 `4294941082` 而非 `-26214`（已用用户态小程序验证）；`unsigned int cpus` 会使除法与取负都为无符号，令 `__dl_add()` 对所有带宽传入 `2^32 - quotient`，不合适；`BW_SHIFT` 是带宽比例精度，64 位除法下无需改小；该值只在 CPU hotplug 与 root domain rebuild 时变化，可以保留在 root domain；至于不互斥：每个 CPU 只属于其 `rq->rd` 的 span，但 `partition_sched_domains()` 经 `cpu_attach_domain() → rq_attach_root()` 在仅持 rq 锁下把 CPU 从旧 span 清掉再加入新 span，而 `__dl_update()` 调用者持各自 rd 的 `dl_bw` 锁而非 rq 锁，于是 `task_non_contending()`（旧 rd 另一 CPU 释放离开任务带宽，读到清前的 span）与 `rq_attach_root()`（经 `__dl_server_attach_root()` 把 fair server 带宽加到新 rd）可在不同锁下写同一 CPU 的 `extra_bw`，可能丢一次更新；`partition_sched_domains()` 结束时重建记账，`dl_clear_root_domain()` 会重设 `extra_bw`，所以丢失只持续到 rebuild 结束；该问题在 v7.4-rc2 已存在（仅通过阅读确认），v13 不修。

**v12 遗留的 Sashiko 项今日去向**：patch 26/34 的 timer 竞态由 v13 patch 5 修复（② 覆盖 34 的 timer 重启问题）；patch 30/32 属 PI 系列；patch 31/32/33 作为 v13 新增 departed-list 修复；patch 38/39/41 拆出到 PI 系列；patch 18/42 的自测边界待 v13 处理（`execve_test`/probe 时机未在今日邮件中逐一展开）。

## 版本演进与当前进展
*current_version: v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`，43 补丁；v13 正在筹备，尚未发出）*。

- **v9**（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁，修 26 bug，回应 Sashiko AI 对 v8 的复审。
- **v10**（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：扩到 40 补丁、修 32 bug；新增 6 修复（patch 20/23/30/36/37/38）与 14 个用例，逐条消化 Sashiko AI 对 v9 的复审与 v9 遗留清单。
- **2026-11-23**：Mathieu 发出 16 封回帖（patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 等），逐条接受 sashiko-bot 的发现并说明 v11 改动与新增测试。
- **v12**（2026-11-27）：43 补丁；11-28 收到 sashiko-bot 对 v12 的 10 封逐补丁复审（19 项发现），作者尚未回复（<a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）。
- **2026-12-01（今天）**：Juri Lelli 给出收敛路线（23、27、20、25、26 优先；PI/rtmutex 拆出；1 月前只做高优先级）；对 25/43 给 `Reviewed-by` 并要求注释+changelog 与前置；提出按 CPU 记账的替代方案（1 月 RFC）；指出 26 需先修 Sashiko race 与拆分 `period_start`/`dl_next_period()` 更易审阅。Mathieu 当晚逐条回复，确定 v13 结构：顶部 23、27、20、25、26；PI 系列独立；新增三枚 departed-list/rebuild 修复；26 的 timer 竞态在 v13 patch 5 修复；25 拆为两枚（28/29）；22 移到 rtmutex 系列；v13 尚未发出。David Laight 与 Mathieu 就 20/43 的 32 位截断/`BW_SHIFT`/`rq_attach_root()` 并发做技术往返。

## Maintainer 意见与讨论焦点
- **Juri Lelli（sched/deadline 维护者）**：
  1. 时间预期：接下来约一周到假期只处理最高优先级；具体是 crash/hang 修复（23、27 与 20）加 25、26；其余可能 1 月前无法给反馈或很慢；把急迫修复放新版顶部会有帮助。
  2. **对 rtmutex/PI 部分的保留**：认为在 memory safety/hang 修复之外，DEADLINE PI 被扩张太多（held boosts、donor periods、hard irq 中调 `rt_mutex_setprio()` 的 irq_work），而 proxy execution 本意取代这段代码；倾向只保留正确性所需，其余需 Peter 与 Thomas 审阅；22 像旧 RT 优先级 bug 可单独发。
  3. **记账替代方案**：正在试验按 CPU 维护任务带宽和、rebuild 只对各 root domain CPU 求和（不遍历任务、天然保留 departed 任务、可去掉 departed list/`dl_bw_gen`/attach bookkeeping 大部分）；计划 1 月发 RFC 对比。
  4. 顺序/拆分：重视把急迫修复放顶部；26 需先修 Sashiko 报告的 race（前两项发现是对的）；`period_start`/`dl_next_period()` 部分可以独立，拆开更易 review；对 25/43 给 `Reviewed-by`，要求补充 deadline 0 的注释与 changelog 句子，并建议该 fix 放系列顶部。
- **Mathieu Desnoyers（作者）**：全面接受 Juri 的约束——PI/rtmutex 改动拆出到新系列交 Peter/Thomas，40 随其移动，22 移到 rtmutex 系列并加 SCHED_FIFO 测试，v13 仅保留 23/27 的 memory safety/hang 修复；v13 顶部为 23、27、20、25、26 并可在 first 系列上单独 `git am`；新增三枚 departed-list/rebuild 修复（patch 31/32/33）作为对比基准；26 的 timer 竞态在 patch 5 修复；25 按建议拆分并在 changelog 写入 `dl_next_period()` 与 `dl_check_constrained_dl()` 两段说明、追加 `Fixes: df8eac8cafce`；欢迎 1 月对比替代记账方案；若 Juri/Peter 想把某些 bug 留给 proxy execution 可 drop 对应补丁。
- **David Laight（reviewer，20/43）**：提出若干实现细节质疑——`int cpus` 改 `unsigned int cpus` 效果、`<< 20` 是否应 `<< 19`、常数是否可不必反复重算、commit 未提性能、`rd->span` 是否互斥更新；Mathieu 逐条解释并在不相关/大机器性能议题上标记 out of scope（large machine 的 `extra_bw` 并发问题在 v7.4-rc2 已存在，v13 不修）。
- 未决/分歧：Juri 对 rtmutex/PI 扩大的担忧是主要分歧，已通过拆分到独立 PI 系列缓解但仍需 Peter/Thomas 意见；PATCH 26 的 Sashiko race 是否修完备待 v13 review；Juri 的按 CPU 记账替代方案需等 1 月 RFC 才能比较；无 NAK。

## 合入评估
*likelihood=high*。系列已按 Ingo/Juri 的期望两段拆分，Juri 今日给出明确优先级并把 23、27、20、25、26 定为可先行处理，25/43 已获 `Reviewed-by`，Mathieu 随即按 Juri 意见重排 v13 并把 PI 部分拆出交由 Peter/Thomas，显著收敛了评审面。*blocking_issues*：① v13 尚未发出（需验证顶部 5 补丁在 first 系列上独立 `git am`、新增 departed-list 三修复与 26 timer race 修复）；② PI 系列需 Peter Zijlstra 与 Thomas Gleixner 审阅（存在被 proxy execution 取代的路线争议）；③ Juri 1 月前的评审带宽有限，且提出按 CPU 记账的替代方案可能与当前记账改动竞争（1 月 RFC 后再比较）；④ patch 18/42 的自测边界与 25/26 拆分后的测试结果需在 v13 中体现。*next_action*：Mathieu 发出 v13（顶部 23、27、20、25、26 + 新增修复 + 26 修复 + 25 拆分）与独立 PI 系列；Juri 优先评审顶部 crash/hang 修复，Peter/Thomas 评审 PI 系列；1 月对比 Juri 的按 CPU 记账 RFC。

## 效果评估
正确性修复，无性能基准数据。前序数据：v10 cover 给出 141 个用例在 20 个 QEMU guest（4-8 vCPU）全过、lockdep 无警告、3 个 kmemleak guest 无泄漏、40 补丁各自独立可编译；v12 的 19 项 Sashiko 发现为静态/路径级正确性（如 patch 26 的 `running_bw`/`this_bw` 永久泄漏、patch 34 的 `total_bw` 多锁一 period、patch 38 的 deadline inversion）。今日数据：Mathieu 以 10% CPU 任务（104857）在 4 active CPU root domain 给出 `__dl_update()` 错误值 `4294941082`（应为 `-26214`），由用户态小程序验证；并指出 25 的第一枚拆分若直接从 `period_start` 计数会使 `deadline_bw_test` 的 `wake_after_deadline_shrunk`、`period_shrunk_no_burst`、`constrained_after_job` 三个用例失败（测试依据）；v13 的新修复由代码阅读与 Spin 模型发现，尚无新一版实测结果。

## 我可以参与的点
- **review**：审阅 v13 顶部 23/27/20/25/26 与新增 patch 31/32/33、patch 5（`dl_inactive_pending`）的实现，尤其 26 的两处 timer 竞态与退出时 `running_bw`/`this_bw` 泄漏是否闭合。
- **testing**：在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain（nisol>2）、不同 CPU hotplug/partition 场景复跑 `deadline_bw_test` / `deadline_rebuild_test`，重点验证 25 拆分后的三个失败用例、departed-list/rebuild 新修复与 26 的 timer 用例。
- **discussion**：参与 Juri 提出的按 CPU 记账方案与当前方案的比较（1 月 RFC 前可整理两者的复杂度/正确性对比）；并请 Peter/Thomas 对 PI 系列给出意见，协助判断哪些 PI bug 应留给 proxy execution。

## 参考链接
- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- Juri Lelli 对 00/43 评审: https://lore.kernel.org/all/aw2vPl8O-LffQ-33@jlelli-thinkpadt14gen4.remote.csb/
- Juri Lelli 对 25/43 评审（Reviewed-by）: https://lore.kernel.org/all/aw2oiW0VDlbUiq7N@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 回复 Juri（v13 计划）: https://lore.kernel.org/all/f897938f-65a0-418a-b1dd-360291185102@efficios.com/
- Mathieu 回复 Juri（25/43 修正）: https://lore.kernel.org/all/b0e03d9a-86ab-4af2-abd3-c15ddc04b9bd@efficios.com/
- David Laight 对 20/43 的评论: https://lore.kernel.org/all/20261130181642.23d46e0a@pumpkin/
- Mathieu 回复 David（20/43 细节）: https://lore.kernel.org/all/f05cca75-04e1-4b54-973d-fa4eb5e9dbaa@efficios.com/
- v10 cover: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- v9 cover: https://lore.kernel.org/all/cover.1795181240.git.mathieu.desnoyers@efficios.com/
