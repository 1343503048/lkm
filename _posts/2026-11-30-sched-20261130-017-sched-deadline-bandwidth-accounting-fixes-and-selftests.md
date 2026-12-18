---
id: sched-20261130-017
date: '2026-11-30'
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
  summary: 40 补丁：修 32 个 bug，新增 6 修复（20/23/30/36/37/38）与 14 用例，消化 Sashiko AI 对 v9 的复审与遗留清单
  review_outcome: sashiko-bot 对 v10 逐补丁复审；Mathieu 11-23 逐条回复并给出 v11 计划
- version: v12
  msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-27'
  summary: 43 补丁：修 35 个 SCHED_DEADLINE bug 并带 selftests，继续消化 Sashiko 复审
  review_outcome: 11-28 Sashiko 报 19 项发现待回应；11-30 Juri 评审 patch 20/23/27 并给 20、27
    Reviewed-by，要求 23/27 有限重试并前置，Mathieu 接受拟于 v13 落实
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - patch 23/27 需按今日评审改写（8 次有限重试/warn 回退 top waiter、changelog 引用 23、前置为 patch 1/2）并发出
    v13
  - v12 其余 Sashiko 发现（patch 26/34/38/39/41 等）仍待作者回应/修复
  - 其余 known limits 需 Juri 确认
  - extra_bw 锁与无锁写问题需另案补丁
  next_action: Mathieu 发出 v13（落实 23/27 前置与改写并逐条回应 Sashiko）；Juri 推动 23/27 先行合入；extra_bw
    锁问题单独发修复
contribution_opportunities:
- kind: testing
  description: 在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain、sched_ext 等组合复跑 deadline_bw_test/deadline_rebuild_test，重点验证
    patch 23/27/20 与用例边界
- kind: review
  description: 审阅 v13 中 dl_set_donor 有限重试与 top-waiter 回退、patch 27 changelog 依赖及 patch
    20 的 64 位边界
- kind: discussion
  description: 提供 patch 26/34/38 复现分析，并就 extra_bw 双读与 sysctl 无锁写竞态提出修复建议
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 7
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例如 `hotplug_asleep_setattr`、`hotplug_first_sibling_refused` 等；若干问题标记为 known limit（如 patch 25 对非 rt_mutex 睡眠任务失去部分 period、patch 28 过期 deadline waiter）并称会在 cover letter 向 Juri 提问。v11 尚未发出。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>：系列已推进到 **v12（43 补丁，覆盖 `1/43`…`43/43`）**。本日缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审，集中复现 `18/43`、`26/43`、`30/43`、`31/43`、`32/43`、`34/43`、`38/43`、`39/43`、`41/43`、`42/43`，共提出 19 项潜在问题（17 项 Medium + 2 项 Low），落在 deadline boost 状态机（patch 38/39/41）、departing constrained task 的 timer 与带宽释放（patch 26/34）、blocked/requeued deadline 任务的 period/deadline 初始化（patch 30/32）以及自测边界（patch 18/42）；Mathieu 当日尚未回帖回应这批 v12 发现，v13 尚未发出。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-017-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261130-017</a>（今天）：**Juri Lelli 对 v12 的 patch 20、23、27 给出实质评审**——patch 20 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()` 获 `Reviewed-by`，David Laight 质疑去掉 64 位截断是否明智、建议至少用 `(u32)`、担心 64 位除法与 `__dl_update()` 中 `rq->dl_extra_bw += bw` 的锁及每次 deadline 进程挂起的开销，Mathieu 逐条回应调用频率极低（仅 admission/release/root domain 迁移等）、`(u32)` 在 `__dl_add()` 会出现无符号转 s64 变正导致 extra_bw 增长且 MAXSMP 8192 CPU 可超 `U32_MAX`，并承认 `extra_bw` 的读侧/无锁写确实是 v7.4-rc2 已有问题、另案修复。patch 23 `Hold a reference on the deadline donor of a boosted task` 与 patch 27 `Replenish a throttled task boosted while asleep`：Juri 认可 patch 23 覆盖所有 `pi_se` 写者、无需前两枚 rtmutex 补丁即可闭合 UAF，但要求把无界重试循环改为有限次数（建议几次后 warn 并回退到 top waiter 自身）并把 23 提到系列最前；对 patch 27 要求 changelog 把依赖从链 walk 补丁改为 23 并给 `Reviewed-by`、建议 23 与 27 一起放到系列前部。Mathieu 全部接受：下一版 patch 23 成为 patch 1、patch 27 成为 patch 2，`dl_set_donor()` 最多读 8 次 donor、失败则 warn 并让 top waiter 自身带引用成为 donor，27 的 changelog 引用 23 并保留 Juri 的 `Reviewed-by`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基 14 修复已独立成「first」系列，本系列是 v7 其余部分，叠放在地基系列之上，覆盖更难的单向问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v10 精简为「修 32 个 bug」：patch 13 可直接打死内核；patch 21-23 让 rtmutex 链 walk 中 owner 持有可退出的 donor 从而读已释放内存（UAF）；patch 26 会留下永不运行的任务；其余多数使 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 记错。v10 由 LLM 编码助手在作者指导与评审下写成，作者请熟悉 SCHED_DEADLINE 的人仔细读码。v12（43 补丁）又接收了 sashiko-bot 对 patch 18/26/30/31/32/34/38/39/41/42 的 19 项发现（详下技术方案节）。

今天的新增问题是 Juri 在 v12 单个补丁层面对 **patch 20（32 位截断）**、**patch 23（donor 引用）** 与 **patch 27（睡眠中被 boost 的 throttled 任务 replenish）** 的评审，以及 David Laight 对 patch 20 的质疑：核心争议在于 `__dl_add/sub()` 去掉 64 位截断后的代价与 `(u32)` 方案的正确性（符号翻转、U32_MAX 溢出）、`__dl_update()` 的 `extra_bw` 锁与运行频率；以及 patch 23 的无界 `tryget_task_struct()` 重试循环在持有 rq lock + pi_lock、关中断下的风险。

## 技术方案

（承接 v10/v12 整体方案）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **root domain 重建（1-6）**：保留退出任务带宽、从 task list 重建、记录持有某任务带宽的 root domain、重建时排除已释放带宽的 dying 任务；patch 3 在 `move_became_deadline_no_room` 中把 move 后的变更失败从 EPERM 改 EBUSY。
- **cpuset 附着（7-12）**：带宽只在 attach 腾空间处迁移、attach 完成前等待、policy/affinity 变更等待进行中的 attach；patch 16 在「offline 使 sibling partition 失效」时也拒绝。
- **root domain 语义（13-18）**：patch 15 让 offline 迁移先保持在 root domain 内再 WARN；patch 16/17 拒绝让 deadline 任务在计数 domain 内失去 CPU 的 offline / cpuset 变更。
- **extra_bw（19-20）**：patch 20 修 32 位截断——带宽和在 `__dl_add/sub()` 里可能越过 S32_MAX。今日讨论的该补丁实现为去掉截断、让带宽计算保持 64 位（详见下方争议）。
- **rtmutex 链 walk（21-24）**：patch 22 移除第二个提前终止点；patch 23 让 boosted 任务持有 donor 引用（`dl_set_donor()` 用 `tryget_task_struct()`），修复链 walk 被抢占时 donor 可退出的 UAF。今日 Juri 指出该补丁独立成立、可提前；Mathieu 下一版将 `dl_set_donor()` 重试改为最多 8 次、失败 warn 并让 top waiter 自身成为 donor。
- **deadline boost（25-31）**：patch 25 deboost 取消 refill 武装的 inactive timer；patch 28 从 `dl_set_donor()` 装入的 donor 检测新 donor；patch 30 `task_blocks_on_rt_mutex()` 刷新 FUTEX_CMP_REQUEUE_PI requeue 任务的 deadline；patch 27 处理 throttled 任务在睡眠中被 boost 后的 replenish，其正确性依赖 patch 23 的 donor 引用（今日 Juri 要求 changelog 明确这一点并把两枚前置）。
- **参数变更（32-39）**：patch 35 `rt_mutex_setprio()` 先 deboost 再比较；patch 36/37/38 分别「重调度入队即被节流的运行任务」「跨 dl_deadline 变更保持 period 起点（新字段 period_start）」「boost 无法在自身 reservation 上运行的 owner」；patch 40 共享 deadline 自测 helper。

**v12 的 Sashiko 发现（摘要，承接 <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>）**：
- patch 18（Low）：`hotplug_user_mask_refused()` 在 `nisol > 2` 时可能失败，建议先把全部 `isol[0..nisol-1]` 加入 mask；
- patch 26（3 Medium）：`task_non_contending()` 与 `inactive_task_timer()` 竞态、重启期间重新进入 SCHED_DEADLINE 漏取消、timer 在 `do_task_dead()` 到期导致永久泄漏 `running_bw`/`this_bw`；
- patch 30/32（Medium）：blocked/requeued 任务 `deadline` 为 0/过期导致 rtmutex 排序或 lock steal 选错任务；
- patch 31（Medium）：boost 任务在首次 donor refill 前耗尽自身 runtime，deboost 后以 runtime 0/`own_deadline` 入队造成 EDF 反转；
- patch 34（Medium）：`dl_task_timer()` 在 `cancel_replenish_timer()` 前推进整个 period，已离开任务的 `total_bw` 多锁一 period；
- patch 38（6 Medium）、patch 39（2 Medium）、patch 41（1 Medium + 1 Low）：held boost 的 donor 替换、deboost 重节流、跨 donor period、waiter boost 条件不一致、`dl_boost_held` 置位顺序与重复 trace 等；
- patch 42（Medium）：自测在 800ms probe 过早在 300ms 等 3*PERIOD，会误判探针任务数。

**今日对 patch 20/23/27 的评审要点**：

- **patch 20（Do not truncate a bandwidth to 32 bits in `__dl_add/sub()`）**：
  - David Laight 质疑：casts 看起来是为避免昂贵的 64 位除法才加的，不确定去掉是否合理；改成 `(u32)` 足以阻止符号翻转，且需 4096 CPU 才可能溢出；代码对全部 CPU 循环在大系统上可扩展性存疑；`__dl_update()` 中 `rq->dl_extra_bw += bw` 的锁未知；若每次 deadline 进程挂起都执行，即使没有除法也可能很贵。
  - Mathieu 逐条回应：除法极少运行，`__dl_add()/__dl_sub()` 只在 deadline 带宽被 admitted/released/移到另一 root domain 时运行（`sched_setattr()`/`sched_setaffinity()`、cpuset attach/CPU hotplug/root domains 重建、写 debugfs 中 deadline server 参数、sched_ext 调度器 load/unload、任务离开 deadline class 或退出、任务唤醒/迁移进入不计该任务带宽的 root domain［本系列 patch 14 新增］）；每个调用者先用 `dl_bw_cpus()` 统计 active CPU，`__dl_update()` 再写这些 CPU 的 `extra_bw`，与这两个循环相比一次除法的成本很小；`div_u64()` 在 64 位是一条除法指令、32 位 x86 是一到两条 `divl`。
  - `(u32)` 的两个问题：`__dl_add()` 中 `-((u32)tsk_bw / cpus)` 是 unsigned int，传给 `__dl_update()` 的 `s64` 参数会得到很大的正值，使 `extra_bw` 反向增长而非减小；x86 在 MAXSMP 下允许 8192 CPU，带宽和仍可超过 `U32_MAX`。
  - 关于频率：deadline 任务阻塞/唤醒只改其 runqueue 的 `running_bw`/`this_bw`；唤醒时只有上述最后一种情形会调用 `__dl_sub()/__dl_add()`，且只在该任务更换 root domain 时调用一次；所涉及的 CPU 循环本就存在于 v7.4-rc2，本补丁不改它们并只在列出的路径运行。
  - 关于锁：承认 `__dl_update()` 在 root domain 的 `dl_bw` 锁下写 `extra_bw`，而 `grub_reclaim()` 只持自己的 rq 锁读两次，两个读之间写入可令 `u_act` 回绕、32 位内核还可能读到撕裂值；`init_dl_rq_bw_ratio()` 还在 `sched_rt_runtime_us/period` sysctl handler 中无 `dl_bw` 锁写 `extra_bw`，重置为 `max_bw` 会忘掉已 admitted 带宽——这些都是 v7.4-rc2 既有问题，仅静态阅读确认，作者希望另发补丁修复。
- **patch 23（Hold a reference on the deadline donor of a boosted task）**：
  - Juri：感谢实现，确认覆盖所有 `pi_se` 写者、无需前面两枚 rtmutex 补丁即可闭合 UAF；nit：第二行 Cc 冗余；`tryget_task_struct()` 自 v6.12 才存在，旧树需在 `8671bad873eb` 之上补别的实现；推理上循环会终止（`tryget` 只在最后一个引用消失时失败，而 waiter 只在 `dl_replace_donor()` 把新 donor 写入 `pi_se` 后才 drop 自己的引用，`smp_rmb()` 后重读会看到更新指针，rq lock 保证旧 task_struct 不被释放），但这是持 rq lock + pi_lock、关中断的无界循环，只要任一写 `pi_se` 的写者忘持引用就会永久自旋无提示；建议试几次后放弃、warn 并回退到 top waiter 自身（它阻塞着不会消失，无自身参数的 waiter 由「Do not replenish a boost from cleared parameters」处理），精度损失优于静默 lockup，同时给关中断时间硬上限；并请求把这枚 UAF 修复提到系列最前。
  - Mathieu：两点都接受；下一版去掉第二个 Cc 行并在 changelog 说明早于 v6.12 的树需 `tryget_task_struct()`（该 helper 由 `a8532fac7b5d ("sched_ext: TASK_DEAD tasks must be switched into SCX on ops_enable")` 引入，旧树只需 `include/linux/sched/task.h` 里的该 helper）；下一版 `dl_set_donor()` 最多读 top waiter 的 donor 8 次，若 `tryget_task_struct()` 每次失败则 warn，并让 top waiter 自身带引用成为 donor；后续补丁把循环移到 `dl_top_donor()` 并保留上限；下一版它变为 patch 1，patch 27 紧随为 patch 2。
- **patch 27（Replenish a throttled task boosted while asleep）**：
  - Juri：changelog 里的第二依赖应为 patch 23 而非链 walk 补丁；从 timer refill 需要的是有效内存的 donor 指针，链 walk 补丁覆盖更多但无法保证（其 changelog 已把 stale donor 列为 known limit 并指向 23）；有引用后 stale donor 仍可读，若已离开 class 其参数被清由「Do not replenish a boost from cleared parameters」处理，stale 但有效的 donor 只让 refill 精度降低（与当前 queued boosted 任务相同）；反过来没有 23 时本补丁让 timer 成为 donor 的读者，donor 可能已消失；因此建议 23 与 27 一起放到系列前部并修正 changelog，并给 `Reviewed-by: Juri Lelli`。
  - Mathieu：接受；下一版 changelog 引用 23 替代链 walk 并说明 stale donor 只降低 refill 精度；下一版 23 与 27 为 patch 1、patch 2，27 仅依赖 23 与 first 系列，保留 Juri 的 `Reviewed-by`。

## 版本演进与当前进展

*current_version: v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`，43 补丁）*。

- **v9**（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁，修 26 bug，回应 Sashiko AI 对 v8 的复审。
- **v10**（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：扩到 40 补丁、修 32 bug；新增 6 修复（patch 20/23/30/36/37/38）与 14 个用例，逐条消化 Sashiko AI 对 v9 的复审与 v9 遗留清单。当日 sashiko-bot 对 v10 逐补丁复审并在 patch 35/38 提出新发现。
- **2026-11-23**：Mathieu 发出 16 封回帖，逐条接受 sashiko-bot 的发现并说明 v11 改动与新增测试。
- **v12（2026-11-27）**：43 补丁；11-28 缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审（patch 18/26/30/31/32/34/38/39/41/42），作者尚未逐条回复。
- **2026-11-30（今天）**：Juri Lelli 评审 v12 的 patch 20/23/27——patch 20 获 `Reviewed-by`（同时 David Laight 质疑、Mathieu 逐条回应）；patch 23 获认可并要求有限重试与前置；patch 27 获 `Reviewed-by` 并要求改 changelog 依赖、与 23 一起前置。Mathieu 全部接受并在回帖中给出下一版具体安排（23 为 patch 1、27 为 patch 2、`dl_set_donor()` 最多 8 次重试并 warn 回退）。v13 尚未正式发出，其余 Sashiko v12 发现仍待作者逐条答复。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：本日实质推进三枚补丁——`Reviewed-by` patch 20 与 patch 27；认可 patch 23 的 UAF 修复并给出「有限重试 + warn + 回退 top waiter」的明确改法，要求把 patch 23（及 patch 27）提到系列最前以便先行合入；对 patch 27 的依赖关系与 changelog 提出纠正。无 NAK。
- **David Laight**：对 patch 20 提出技术质疑（64 位除法成本、`(u32)` 足够且 4096 CPU 才溢出、`__dl_update()` 的锁与调用频率）；Mathieu 已逐条给出反驳/说明，尤其指出 `(u32)` 在 `__dl_add()` 会导致符号/提升错误且 8192-CPU MAXSMP 会溢出 `U32_MAX`，并承认 `extra_bw` 锁问题是 v7.4-rc2 既有问题应另案。
- **Mathieu Desnoyers（作者）**：接受 Juri 关于 patch 23/27 的全部修改建议并在回帖中承诺 v13 中 23/27 变为 patch 1/2；对 patch 20 给出调用路径与频率分析，并提出 `extra_bw` 竞态/无锁写另案修复。
- **sashiko-bot（AI review）**：11-28 对 v12 的 19 项发现（patch 18/26/30/31/32/34/38/39/41/42）本日未获作者逐条回复，仍是 v13 的主要收敛项。
- 未决焦点：v13 是否落实 23/27 前置与有限重试、`dl_set_donor()` 8 次上限细节；patch 26/30/31/32/34/38/39/41 的 Sashiko 发现是否解决；`extra_bw` 锁问题另案补丁的形态；patch 20 关于除法开销的结论作者以静态分析说明，未见实测性能数据。

## 合入评估

*likelihood=high*。系列已按 Ingo/Juri 期望拆为「地基先行 + 本系列随上」两段，v12 已迭代到 43 补丁并包含大量自测；今日 Juri 对 20/23/27 的评审实质推进了最关键的 UAF 与带宽修复，明确给出可落地的改法并要求将 23/27 前置独立合入。但 v12 仍有 19 项 Sashiko 发现待作者逐条回应，v13 尚未发出。*blocking_issues*：① patch 23/27 需按今日评审改写（有限 8 次重试、warn 回退 top waiter、changelog 引用 23、前置为 patch 1/2）并发出 v13；② v12 其余 Sashiko 发现（尤其 patch 26/34 的带宽与 timer 竞态、patch 38/39/41 的 held boost 状态机）仍待作者回应/修复；③ 其余 known limits 需 Juri 确认；④ `extra_bw` 锁问题需另案补丁。*next_action*：Mathieu 发出 v13（落实 23/27 前置与改写、逐条回应 Sashiko）；Juri 复用已给的 `Reviewed-by` 推动 23/27 先行合入；`extra_bw` 锁问题单独发修复。

## 效果评估

正确性修复，无性能基准数据。可观测结果来自测试矩阵：v10 cover 给出 141 个用例在 20 个 QEMU guest（4-8 vCPU）全过、lockdep 无警告、3 个 kmemleak guest 无泄漏、40 补丁各自独立可编译；11-28 Sashiko 复审给出静态/路径级正确性发现（如 patch 26 的 `running_bw`/`this_bw` 永久泄漏、patch 34 的 `total_bw` 多锁一 period、patch 38 的 deadline inversion）。今日讨论无新增实测数据：Mathieu 对 patch 20 的除法成本给出指令级论证（`div_u64()` 在 64 位为一条除法指令、32 位 x86 为一到两条 `divl`，且仅在 admission/release/root domain 变化等罕见路径执行），未提供 benchmark；Juri 对 patch 23 的无界循环风险为代码推理，未附复现 duration。

## 我可以参与的点

- **testing**：在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain（nisol>2）、sched_ext/服务器场景等组合上复跑 `deadline_bw_test` / `deadline_rebuild_test`，重点验证 v13 中 patch 23 的 8 次重试与 top-waiter 回退路径、patch 27 的 timer refill、patch 20 的 32 位/64 位带宽计算，以及 patch 18/26/42 的用例边界。
- **review**：审阅 v13 中 `dl_set_donor()` 的有限重试实现（warn 条件、引用获取/回退到 top waiter 自身时的生命周期）、patch 27 的 changelog 依赖与 `Reviewed-by` 保留；核对 patch 20 的 `__dl_add/sub()` 64 位运算在不同 `nr_cpus_allowed`/MAXSMP 配置下的边界；评估 `extra_bw` 无锁写修复草案。
- **discussion**：在列表上提供 patch 26/34/38 的复现或反例分析；就 `extra_bw` 在 `grub_reclaim()` 双读与 sysctl handler 无 `dl_bw` 锁写的竞态提出修复建议（Mathieu 已表示愿单独修）。

## 参考链接

- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- patch 20（v12）: https://lore.kernel.org/all/3300daac81b2483e451bca006dfaa2da5b21fced.1795771148.git.mathieu.desnoyers@efficios.com/
- Juri Lelli 给 patch 20 的 Reviewed-by: https://lore.kernel.org/all/aw1ykItMlv6n3cmV@jlelli-thinkpadt14gen4.remote.csb/
- David Laight 对 patch 20 的质疑: https://lore.kernel.org/all/20261130141225.1e78e5f2@pumpkin/
- Mathieu 对 patch 20 的回应: https://lore.kernel.org/all/777f6ac1-d7e2-43cf-b9c0-19cd5bebf8a6@efficios.com/
- patch 23（v12）: https://lore.kernel.org/all/fc9257df5e5f4a17ad017384f78ae7965f72baed.1795771148.git.mathieu.desnoyers@efficios.com/
- Juri Lelli 对 patch 23 的评审: https://lore.kernel.org/all/aw2HXlwi46s8dGIZ@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 对 patch 23 的回应: https://lore.kernel.org/all/6252c968-bb3b-42d3-b375-3ab6370cdacc@efficios.com/
- patch 27（v12）: https://lore.kernel.org/all/20a888f86e1cf2d286e5848b10e419c0a5e2a3af.1795771148.git.mathieu.desnoyers@efficios.com/
- Juri Lelli 对 patch 27 的评审与 Reviewed-by: https://lore.kernel.org/all/aw2MywDTn3-4OkuK@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 对 patch 27 的回应: https://lore.kernel.org/all/a7dfc111-d114-42f7-98be-4d1489cc6a21@efficios.com/
- v12 的 Sashiko 复审（前序）: https://lore.kernel.org/all/sashiko-outbox-237957@kernel.org/
- v10 cover（前序）: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- v9 cover（前序）: https://lore.kernel.org/all/cover.1795181240.git.mathieu.desnoyers@efficios.com/
