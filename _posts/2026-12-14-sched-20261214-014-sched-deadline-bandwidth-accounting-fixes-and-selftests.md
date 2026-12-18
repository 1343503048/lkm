---
id: sched-20261214-014
date: '2026-12-14'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1797258819.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1797258819.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
current_version: v16
patch_series:
- version: v13
  msgid: <cover.1796146461.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-02'
  summary: 36 补丁：PI 部分拆出、Juri 点名的 1-5 排前；Juri R-b patch 1-4；sashiko 新报 12 项
  review_outcome: Juri 对 patch 5 提替代设计与两项独立修复；Mathieu 确认 v14 修 sashiko 发现
- version: v14
  msgid: <cover.1796296313.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-03'
  summary: 36 补丁；sashiko 对 12 个补丁报 51 项问题（1 High + 18 Medium + 32 Low）
  review_outcome: 作者当日未回复；v14 在缓存中无 cover
- version: v15
  msgid: <cover.1797008330.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-12'
  summary: 58 补丁/42 修复，基座切到 tip sched/core af472be82873；新增 7 补丁、拆小 7 个 v14 补丁；Juri
    fix 1/4 由 patch 15 取代；159 测试
  review_outcome: sashiko 对 29 个补丁报 1 High（patch 48 溢出）+ 数十 Medium/Low；cover 向四位维护者提
    20+ 问题，无人类回复
- version: v16
  msgid: <cover.1797258819.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-14'
  summary: 同 58 补丁同序，修 sashiko v15 三项严重问题（patch 1 链 walk 旧 donor、patch 37/38 立方级遍历、patch
    48 x86-64 除零）及多项 Medium/Low
  review_outcome: Mathieu 在 v15 线程逐条回复 29 条 sashiko 发现并在 cover 写 Changes since v15；sashiko
    对 v16 11 个补丁再报 Medium/Low（patch 9×6、12×3、16×2、2/3 各 1）；无人类维护者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - sashiko 对 v16 的新 Medium（patch 9/12/16/2/3）与 selftest Medium/Low 待答复/修复
  - Juri 对 6 个设计问题与 5 个 R-b、patches 2/3 重新 review；Peter 对 patches 1-3 及 patch 12 全局锁/patch
    13 1.2ms 成本
  - Ingo 对 23 个 >100 行 stable 补丁回合策略（stable+noautosel?）
  - Waiman 对 7 个 cpuset 问题
  - patch 38 与 Guopeng Zhang tasks_nocpu_error() 改动合并冲突
  - 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups
  next_action: Mathieu 逐条答复 sashiko 对 v16 的新发现并收口维护者对 cover 问题的答复，修冲突补测后由 Juri 交 Ingo
    收取
contribution_opportunities:
- kind: review
  description: 核对 sashiko 对 v16 的 Medium：patch 9 六条 kept deadline/boost 边界、patch 12
    全局 dl_departed_lock 与 split 错计、patch 16 torn read、patch 2/3 各一条
- kind: testing
  description: 在不等容量 CPU 复跑 deadline_bw_test；补测 cgroup v1 cpusets/threaded cgroups；复测
    patch 13 10000 线程/64-vCPU 与 suspend 的 rebuild walk 1.2ms 成本
- kind: review
  description: 复核 Juri 6 个设计问题与 Waiman 7 个 cpuset 问题；检查 patch 38 与 Guopeng Zhang tasks_nocpu_error()
    冲突修法
- kind: discussion
  description: 回应 Ingo stable 策略，归类 23 个 >100 行补丁的最小可回退组合与依赖顺序
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 93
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
- sched-20261204-001
- sched-20261207-013
- sched-20261212-002
tags:
- deadline
- dl_server
- cgroup
- affinity
- rt_bandwidth
- perf
title: 'sched/deadline: bandwidth accounting fixes and selftests'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a>：Mathieu Desnoyers 的 v2（21 补丁）在 Juri Lelli 此前 4 个 sched/urgent 修复之上再修 17 个 SCHED_DEADLINE 带宽记账 bug（其中 3 个可直接打死内核），带自测与 sched_debug；Ingo 要求「严格只含 -stable 可回退修复的子集」。
- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261106-001</a>、<a class="article-ref" href="/lkm/2026/11/07/sched-20261107-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261107-002</a>、<a class="article-ref" href="/lkm/2026/11/08/sched-20261108-003-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261108-003</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261109-001</a>、<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-009-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261110-009</a>：v3（24 补丁）→ v4（26）→ v5（29），Juri 持续评审，对 deadline boost 补丁存疑并给出 bandaid 备选。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a>：地基子集独立成「first bandwidth accounting fixes and selftests」系列，一天内迭代 v1→v3（17 补丁）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>、<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>、<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>、<a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：第二系列（v7 其余部分）v8/v9/v10/v12/v13 迭代；按 Juri 要求把 PI 部分拆出，v13 缩至 36 补丁；Juri 给 patch 1–4 `Reviewed-by`，对 patch 5 提出两项独立修复与简化方案；v13 的 sashiko 发现 12 项并确认将在 v14 修。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>：v14 发出（36 补丁）；sashiko 对 v14 的 12 个补丁报 51 项问题（1 High + 18 Medium + 32 Low），本日无人类回复。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>：**第一系列 17 补丁已全部由 tip-bot2 合入 `tip/sched/core`**（14 修复 + 1 sched_debug + 2 selftests，`deadline_bw_test` 47 用例、`deadline_switch_test` 5 用例）；第二系列仍在 review。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>：**v15 发出（58 补丁，42 个修复）**，基于已含第一系列的 `tip sched/core af472be82873`；相对 v14 新增 7 个补丁（1, 10, 11, 19, 27, 54 和 58）并拆小 7 个 v14 补丁；Juri 点名的修复排在 2–9；patch 15 取代 Juri 那枚被 Ingo 从 sched/urgent 移除的 fix 1/4；cover 向 Peter/Ingo/Juri/Waiman 提问；sashiko 对 v15 的 29 个补丁发 29 封复审，报 1 项 High（patch 48 `mul_u64_u64_div_u64()` 溢出）与数十 Medium/Low；本日缓存未见人类维护者回复。
- sched-20261214（今天）：**v16 发出（仍为 58 补丁，同序；修 sashiko 对 v15 发现的问题）并在 v15 线程逐条回复 Sashiko 的 30 个补丁复审**——① Mathieu 在 v15 cover 线程说明 Juri 休假归来后要求重发系列（v16），为间隔过短致歉；② **v16 cover** 指出 v15 的 Sashiko AI 复审发现 3 个严重问题已修：patch 1 在 owner 失去最后 waiter 且链 walk 放锁时仍可能把旧 donor 留在下层 owner；patch 37/38 的检查耗时随 cgroup 深度呈立方级（patch 37 甚至无 deadline 任务也如此），深树写 `cpuset.cpus` 可致 soft lockup/RCU stall；patch 48 在提高 `sched_deadline_period_max_us` 且对 boost 后 runtime 超自有的任务 `sched_setattr()` 时可在 rq lock 下触发 x86-64 除零 error。其余修订按 "Changes since v15" 逐补丁列出（见下）；③ Mathieu 对 v15 的 29 封 sashiko 发现逐条回复（如 patch 2 的死锁分析、patch 9 的 kept deadline 边界、patch 12 全局锁交 Peter 裁决、patch 16/22/23/32/35/48/52/53/49 等若干项保留为 Known limits 或待 Juri/Peter 决定）；④ 今日 sashiko 对新 v16 的 11 个补丁（02/03/09/12/13/15/16/18/20/22/23）再次发复审，仍报多项 Medium/Low（patch 9 六条 Medium、patch 12 三条 Medium、patch 16 两条 Medium、patch 3/2 各一条 Medium、patch 18/20 selftest 多项）。本日无人类维护者新回复。

## 背景与问题

Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：第一系列（地基修复 + sched_debug + 2 自测）已于 2026-12-07 全部合入 `tip/sched/core`，本系列是其余部分，v15/v16 直接基于已含第一系列的 `tip sched/core`（`af472be82873`）。

v15 cover 陈述的问题域：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw`/`running_bw`/`extra_bw` 出错——root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；`SCHED_FLAG_RECLAIM` 任务 reclaim 过多或过少；schedutil 可能保持偏高的最低频率；其余 bug 让任务获得超过 reservation 的 runtime，deadline 任务因此错过截止期。patch 10 与 58 修 rebuild 期间 dl server 的准入（可能失败，或越过 root domain 容量；在 tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入 EBUSY）。三个更严重后果是：① `isolcpus=domain` 且关闭 admission control 时，rebuild 会命中 `BUG_ON()`（patch 31，读码发现）；② 任务可能永不再运行（patch 3，读码发现）；③ rt_mutex owner 可把已退出任务保留为 deadline donor，KASAN 报 use-after-free（patches 1 和 2，在 VM 中复现）。另外 patches 5 和 9 修第一系列（`dbb46475fc1e`、`5582a6d907c9`）的回归：constrained task 可在 0-lag 与下一 period 之间离开 class 又回来，立即开启新 period 并拿到超过带宽的 runtime；因第一系列已在 tip sched/core，这两枚应与第一系列进同一 release。

v16 的问题背景：v15 发出后收到 sashiko AI 对 29 个补丁的复审，Mathieu 据此修出一版 v16（补丁数与顺序不变），其中三个严重缺陷如上（patch 1 链 walk 残留旧 donor、patch 37/38 cgroup 深树立方级遍历导致 soft lockup/RCU stall、patch 48 x86-64 除零）；另在 v15 线程对每条 sashiko 发现给出「v16 已修 / 保留为 Known limits / 作为问题提交 Juri/Peter」的分类。今日 sashiko 又对 v16 的 11 个补丁给出新一轮复审（多为 Medium/Low，集中在 patch 9/12/16/2/3 与 selftests）。

## 技术方案

v15 为 58 补丁、42 个修复，按 cover 的分组（每组末尾是自测）：

- **不依赖后续补丁的修复（1–10）**：1 `rtmutex: Pass a deadline donor change down the chain`（改 `kernel/locking/rtmutex.c` 链 walk，patch 2 依赖它）；2 `Hold a reference on the deadline donor of a boosted task`（`dl_set_donor()` 用 `tryget_task_struct()`，最多 8 次后不再 warn、旧 donor 在释放 rq lock 后再 put）；3 `Replenish a throttled task boosted while asleep`（迟到的 timer handler 不再 refill，`Fixes: 6713c3aa7f63`）；4 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()`（`Fixes: 2ef269ef1ac0`）；5 `Count the 0-lag time from the next period`（`Fixes: dbb46475fc1e/5582a6d907c9`）；6 `Clear dl_overrun under the rq lock`；7 `Admit a returning task without the old bandwidth it still holds`；8 `Leave an active task alone in the inactive timer`；9 `Keep the deadline of a departed constrained task`；10 `Clear the default root domain in a rebuild of the accounting`。
- **root domain 记账重建（11–20）**：11 `sched: Keep the exec_start of a running task in normalize_rt_tasks()`；12 `Keep departing bandwidth across a root domain rebuild`（departed task 全局 `dl_departed_list` 与 `dl_departed_lock`，记录 CPU 与 `dl_bw_gen`）；13 `Rebuild the root domains' accounting from the task list`（去掉 `nr_deadline_tasks`，`Fixes: 6c24849f5515`）；14 `Leave a sugov kthread out of a bandwidth move`；15 `Record the root domain holding a task's bandwidth`（Juri 的 fix 1/4 替代品）；16 `Admit a sleeping task in the root domain it runs in`；17 `Leave a released dead task out of a rebuild`（`Fixes: 318e18ed22e8`）；18 `selftests/sched: Test SCHED_DEADLINE bandwidth across a root domain rebuild`；19 `selftests/sched: Skip the hotplug cases of deadline_bw_test under sched_ext`；20 `selftests/sched: Test the root domain rebuild in deadline_bw_test`。
- **cpuset attach（21–29）**：21 `Move a task's bandwidth only where an attach made room for it`；22 `cgroup/cpuset: Wait for an attach before rebuilding the sched domains`（`Fixes: f9a25f776d78`）；23 `sched: Make deadline policy changes wait for a cpuset attach`；24 `cgroup/cpuset: Give back the bandwidth an attach did not move`；25 `sched/deadline: Add dl_task_bw_reserve_cpu()`；26 `sched: Make sched_setaffinity() wait for a cpuset attach`；27 `sched: Keep a rebuild out of sched_setaffinity() without cpusets`；28 `cgroup/cpuset: Reserve the bandwidth in the root domain a task moves to`；29 `selftests/sched: Test cpuset moves in deadline_bw_test`。
- **分区与 isolcpus=domain 下的 root domain（30–39）**：30 `Use HK_TYPE_DOMAIN_BOOT for the isolated CPUs of a rebuild`；31 `Count a task in the root domain it runs in, at a rebuild`；32 `Move a task's bandwidth to the root domain it runs in`；33 `Keep a task in the root domain that counts its bandwidth`；34 `cgroup/cpuset: Add the helpers of a deadline check at CPU offline`；35 `Refuse an offline that moves a task to another root domain`（`Fixes: de212f18e92c`）；36 `sched/deadline: Add dl_task_keeps_root_domain()`；37 `cgroup/cpuset: Refuse to take a deadline task out of its root domain`；38 `cgroup/cpuset: Refuse a partition change that moves a deadline task`（使用 tip 新 `validate_partition()`；与 Guopeng Zhang 的 `tasks_nocpu_error()` 参数改动冲突，后应用者要更新调用）；39 `selftests/sched: Test the root domain of a task in deadline_bw_test`。
- **extra_bw（40）**：`Count only the active CPUs when a change of total_bw is spread over extra_bw`。
- **参数变更（41–49）**：41 `Cancel the replenishment timer with the parameters`；42 `Cap the runtime left of a constrained task at dl_runtime`；43 `Check the runtime of a task that comes back runnable`；44 `Record the start of the period`；45 `Throttle a task enqueued with no runtime`；46 `Add dl_new_params`；47 `Check the new parameters of a task blocked on an rt_mutex`；48 `Apply new parameters to the period in progress, and keep the debt`；49 `selftests/sched: Test parameter changes in deadline_bw_test`。
- **rebuild 期间离开的任务（50–56）**：50 `cgroup/cpuset: Add cpuset_cpus_allowed_rcu()`；51 `Count a task that departs while a rebuild walks the tasks`；52 `Count again a departed task that a boost brings back`；53 `Keep a reaped deadline task in a rebuild`（`release_task()` 仅对持有带宽的任务取 rq lock）；54 `Count a task that departs as its CPU goes offline`；55 `Warn when a runqueue keeps the bandwidth of a task out of the class`；56 `selftests/sched: Test a deboost during a rebuild in deadline_bw_test`。
- **其余（57–58）**：57 `selftests/sched: Share the helpers of the deadline tests`；58 `sched/debug: Keep a dl server write out of a root domain rebuild`。

**v16 相对 v15 的改动（同 58 补丁同序，来自 Sashiko v15 复审，按 "Changes since v15"）**：1：donor 变更也越过「owner 仍持有 waiter」的检查，`rt_mutex_adjust_pi()` 在 `pi_lock` 下只读一次 `dl_prio()`；9：message 补列两条限制（kept deadline 不老化、对睡眠 departed 任务的 boost 会保留它）；15：`dl_departed_lock` 注释点名 `dl_bw_cpu`；16：span 检查与准入使用同一 CPU，`dl_task_admit_cpu()` 锁less 检查字段改 `READ_ONCE()`；26：`sched_setaffinity()` 最多重试一次，policy 用 `READ_ONCE()` 只读一次；27：`dl_task_admit_cpu()` 注释说明 `relax_compatible_cpus_allowed_ptr()` 也持 pi_lock 以及为何无 rebuild 在此期间写记录；31：blocked on mutex 的任务不计到 mutex owner 的 CPU（proxy execution 可能把它排在那里）；33：`dl_task_bw_rd()` 检查 class 而非 policy，boost 带回的 departed 任务留在计数它的 root domain；34/37：写 `cpuset.cpus` 在无 deadline 任务时立即返回，单次遍历 cpuset 层级找 CPU，跳过 mask 未变的子树，CPU offline 时 `partition_child_lost()` 仅在 partition 仍保留 CPU 时检查其下任务；36：只统计 span 中的 active CPU；38：cpuset 之下提供的 CPU 为其 exclusive CPU（含 member cpuset 下 remote partition），只剩 offline CPU 的 partition 视为消失，自身变 invalid 的写入只检查一次，partition 更新在无 deadline 任务时立即返回，message 列出估计可能漏掉的写入；45：新 throttle 在 enqueue 时发出 throttle tracepoint；46：throttled 任务保留 `dl_new_params` 到 replenishment 时检查剩余 runtime；48：debt 计算把 runtime 封顶到 `old_runtime`（boost 后可能更多导致乘法溢出），下次 enqueue 检查只在 `dl_new_params` 上运行以免舍入丢 debt，`dl_setattr_period()` 发出 throttle tracepoint，等待 capped 防重复修改把 timer 绕回；50：`guarantee_active_cpus()` 在仅 RCU 下遇到空 mask 时继续向父 cpuset 查找；53：`release_task()` 跳过已在 `dl_departed_list` 的任务，且无任务持有 deadline 带宽时全部跳过；54：rebuild 期间任何 departure 都打标记，clear 时按 walk 会选的 CPU 计数；18/20/29/39/56：修 Sashiko 复审发现的测试假结果/罕见 flake，`deadline_bw_test` 在 possible CPU >1024 时跳过。

**v15 线程中 Mathieu 对 Sashiko 29 封发现的回复要点（今日缓存）**：patch 1（342620）论证 `dl_set_donor()` 需要 DL_DONOR_TRIES 连续失败 + 互等死锁才出问题，PI futex 链 walk 会返回 -EDEADLK 且 `remove_waiter()` 重设 donor；patch 2/3/9/12 等承认若干边界并说明 v16 不修或以 Known limits/问题交给 Peter/Juri（patch 12 全局 IRQ-off `dl_departed_lock` 包裹 `dl_b->lock` 的成本已写入 cover 问 Peter，v16 不变）；patch 16 承认 arm64 `compat_elf_check_arch()`/`relax_compatible_cpus_allowed_ptr()` 无锁路径为已知限制，v16 改用 `READ_ONCE()`；patch 22 承认 `cpuset_full_lock()` 缺 context-analysis 注解只在 `WARN_CONTEXT_ANALYSIS_ALL` 下告警，v16 不变；patch 26 已改为最多重试一次 + 单次 `READ_ONCE(p->policy)`；patch 32/52 承认 `dl_bw_cpu` 与 `dl_bw_gen` 读序可配对旧 CPU 与新 gen；patch 36 承认 `dl_task_keep_root_domain()` 漏查 `cpu_active_mask`（Offline CPU 仍在 def_root_domain span）；patch 43/48 说明 v16 让检查只在 `dl_new_params` 上运行并去 `ENQUEUE_CLASS`；patch 45/48 会在 throttle 时发 tracepoint；patch 46 说明 throttled 任务保留 `dl_new_params` 到 replenishment；patch 53/54 说明 v16 的标记/跳过策略；patch 49 说明无 `HRTICK_DL`（如 arm64、HZ=250）时测试可能失败为 Known limits；patch 51 保留现实现不变；patch 18/20/29/39 说明 v16 的测试修正（等待 0-lag、检查 probe/exit 返回值、>1024 CPU 跳过等）。

## 版本演进与当前进展

*current_version: v16（2026-12-14，`<cover.1797258819.git.mathieu.desnoyers@efficios.com>`，58 补丁）*。

- v9（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）→ v10（`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）→ v12（`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`）→ v13（`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`，36 补丁）→ v14（`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，36 补丁，sashiko 报 51 项问题）→ v15（2026-12-12，`<cover.1797008330.git.mathieu.desnoyers@efficios.com>`，58 补丁，42 修复）。
- 2026-12-07：**first 系列 17 补丁全部合入 `tip/sched/core`**（`deadline_bw_test` 47 用例、`deadline_switch_test` 5 用例）。
- 2026-12-12：v15 发出；收到 sashiko 对 29 个补丁的 29 封逐补丁复审（1 High patch 48 + 数十 Medium/Low）；无人类维护者回复（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>）。
- **2026-12-14（今天）**：v16 发出（58 补丁同序，cover 在 22:44，带 "Changes since v15"、Questions、Known limits、Testing、Backporting 等；今日缓存有 v16 cover 与 58 个补丁中的 51 个补丁邮件，缺 01/24/28/34/37/38/50）。Mathieu 先在 v15 线程回复 30 封（含 Juri 要求重发的说明与对 sashiko v15 发现的逐条回复），随后 sashiko 对新 v16 的 11 个补丁再次发复审（patch 2/3/9/12/13/15/16/18/20/22/23，仍报 Medium/Low：patch 9 六条 Medium、patch 12 三条 Medium、patch 16 两条 Medium、patch 2/3 各一条 Medium、selftests 多项 Low/Medium）。无人类维护者新回复（Juri/Peter/Ingo/Waiman）。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：休假归来后要求 Mathieu 重发系列（v16）；此前 12-12 cover 中作者仍请 Juri 确认其对 patches 4/5/17/22/41 的 `Reviewed-by`（4/5/41 与 v14 代码同仅改 message，17 改 message+注释，22 改代码），并对 patches 2/3 撤下其 R-b 请重看；v16 cover 保留向 Juri 提出的 6 个设计问题（patch 9 kept deadline 在 boost 睡眠任务时保留的取舍；patch 12 cpuset 写入把 departed 任务记录 CPU 放入新 partition root 后 rebuild 无 room 检查是否应像 tip 丢弃 departed 带宽；patch 13 去掉 `nr_deadline_tasks` 后是否仍需对已退出 deadline 任务策略变更返回 ESRCH；patch 31 rebuild 期间任务在两个 root domain 短暂双计窗口；patch 33 isolcpus=domain 唤醒把 housekeeping 任务送到隔离 CPU 是否跳过/检查 room；patch 38 分裂 root domain 不检查新域 room）。**本日缓存无 Juri 对 v16 的表态。**
- **Peter Zijlstra（sched 维护者）**：v16 cover 仍请 Peter review patches 1–3（patch 1 改 `kernel/locking/rtmutex.c` 链 walk），并继续问两个成本问题：patch 12 用一枚全局 IRQ-off 锁保护 departed 列表、整个 clear root domains 期间持有，可否接受？patch 13 在 `tasklist_lock` 下遍历所有线程（10000 线程/64-vCPU guest 实测 rebuild walk 达 1.2 ms，suspend 每 CPU 一次 rebuild）成本可否接受？v15 中 sashiko 对 patch 1 的「链 walk 放锁丢最后 waiter」发现已在 v16 修复（donor 变更越过 waiter 检查）。**本日缓存无 Peter 回复。**
- **Ingo Molnar（sched 维护者）**：v16 cover 继续问 23 个带 `Cc: stable` 且超 100 行 stable 规则的补丁应保持 `Cc: stable` 还是 `stable+noautosel` 由人工成组回合；patch 48 仍不进 stable。**本日缓存无 Ingo 回复。**
- **Waiman Long（cpuset 维护者）**：v16 cover 继续提 7 个 cpuset 问题（patch 33 offline 后任务在 root domain 无 active CPU 暂时取该域所有 CPU；patch 35 在 cpuset hotplug update 前检查、嵌套 partition 可能误拒，是否愿提供 dry run；cpuset 父 partition 先于子 partition 更新导致 offline 后留无 CPU 的 parent；patch 37 写 `cpuset.cpus` 只加 CPU 也可能 EBUSY；patch 38 拒绝 isolated partition root 把 housekeeping CPU 归还非 isolated parent 的 EBUSY；若 Juri 不接受 split 后超限是否应把 partition 标 invalid 及原因；patch 50 `cpuset_cpus_allowed_rcu()` 在非 rebuild 时可能返回旧 cpuset CPU 是否可接受）。**本日缓存无 Waiman 回复。**
- **sashiko-bot（AI review，非维护者）**：v15 的 29 封复审促成了 v16（修完 3 个严重问题及多项 Medium）；今日对 v16 又发 11 封复审：patch 2（Medium：`dl_set_donor()` 可留下未 boost 未入队非 DL 任务）、patch 3（Medium：`dl_task_timer()` 用 donor 参数偿还 boost 前 overrun）、patch 9（6 条 Medium：kept deadline 固定无用带宽、被破坏的 sleeping PI boost/reentry、保留 replenished next-period deadline、隐式 bounce 绕过 throttling、period 结束后保留 stale deadline、deboost 时保留 PI donor deadline）、patch 12（3 条 Medium：全局 IRQ-off `dl_departed_lock` 跨 rebuild clear 持有并包裹 `dl_b->lock`/`__dl_update()`、split 时 `dl_clear_root_domains()` 错计 departed 带宽）、patch 13（Low：`p->prio`/`p->dl.flags` 未标注 data race）、patch 15（Low：`sched_dl_overflow()` 对 `dl_bw_gen` 无锁 plain read）、patch 16（2 条 Medium：`dl_task_admit_cpu()` 对 `dl_bw_cpu`/`dl_bw_gen` torn read、rebuild 期间返回 stale `dl_bw_cpu`）、patch 18（3 条 Low：sleeper 竞态 /proc/pid/stat 与 rq dequeue、report 把 setup 失败映到 KSFT_FAIL、pick_cpus 静默截断 >4095 字节 sysfs CPU 列表）、patch 20（Medium：`hotplug_departed()` 0-lag 竞态与非对称 CPU 失败；3 Low）、patch 22（Low：`cpuset_full_lock()` 缺 context-analysis 注解）、patch 23（Low：`attach_ctx.in_progress` 数据竞争）。
- 无 NAK；未决焦点：① sashiko 对 v16 的新 Medium（尤其 patch 9 六条、patch 12 三条、patch 16 两条、patch 2/3）与 Low 待答复/修复；② v16 cover 向 Juri(6 问)/Peter(3 问)/Ingo(1 问)/Waiman(7 问) 提出的设计与成本问题无回复；③ patch 38 调用 `tasks_nocpu_error()` 与 Guopeng Zhang fix 的冲突需后应用者更新调用；④ 已知限制（arm64 32-bit 路径、不等容量 CPU、cgroup v1 cpusets、threaded cgroups 等）。

## 合入评估

*likelihood=high*。系列已迭代到 v16，基座为已含 first 系列的 `tip sched/core`，结构稳定（58 补丁同序），v16 修掉了 sashiko 对 v15 指出的三个严重问题（patch 1 残留旧 donor、patch 37/38 立方级遍历致 soft lockup/RCU stall、patch 48 x86-64 除零）以及多项 Medium，作者对 v15 的 29 条发现逐条给出修复/限制说明，159 个测试与 58 补丁构建的既有测试矩阵仍成立；但今日 sashiko 又对 v16 的 11 个补丁报出新一批 Medium（patch 9×6、patch 12×3、patch 16×2、patch 2/3×1），且 cover 中向 Juri/Peter/Ingo/Waiman 的 17+ 个设计/成本问题仍无人类答复，因此不会立即合入，需要再一轮收口。*blocking_issues*：① sashiko 对 v16 的新 Medium（patch 9/12/16/2/3）与 selftest Medium/Low 待答复/修复；② Juri 对 6 个设计问题与 5 个 R-b 是否维持（patch 4/5/17/22/41）、对 patches 2/3 重新 review；③ Peter 对 patches 1–3 的 review 及 patch 12 全局锁 / patch 13 tasklist walk 1.2ms 成本确认；④ Ingo 对 23 个 >100 行 stable 补丁回合策略；⑤ Waiman 对 7 个 cpuset 问题；⑥ patch 38 与 Guopeng Zhang `tasks_nocpu_error()` 改动的合并冲突；⑦ 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups。*next_action*：Mathieu 逐条答复 sashiko 对 v16 的新发现（优先 patch 9/12/16/2/3 Medium）与三位维护者对 cover 问题的答复，修冲突并补测，收口后由 Juri 交 Ingo 收取；stable 回合方式由 Ingo 决定。

## 效果评估

v16 cover 未额外给出新的 benchmark 数字；延续 v15 的测试矩阵：三套 deadline 自测共 159 个用例在运行处全部通过（开 lockdep、无 WARNING/BUG），运行于 40 个 4–10 vCPU QEMU guests（覆盖 proxy execution 开/关、PREEMPT_RT、无 `CONFIG_CPUSETS`、`CONFIG_RT_GROUP_SCHED`、`isolcpus=domain`、3 个 `nohz_full` guest、3 个 kmemleak guest 无泄漏，`deadline_bw_test` 在 scx_simple 下通过）；58 补丁逐个可构建（含 tinyconfig），`test_cpuset_prs.sh` 通过；tip sched/core 上循环 rebuild 约 **46%** 的 fair server debugfs 写入 EBUSY（patches 10/58 修掉）；patch 13 的 rebuild walk 在 10000 线程/64-vCPU guest 实测可达 **1.2 ms**；v15 cover 提及的异常（`runtime_raised_waited` 在早期草稿约 60 次运行失败一次、`DL replenish lagged too much` 各出现一次、原因不明）未有新解释。本日 sashiko 两轮复审均为静态分析，无新增实测数据；v16 的 159 用例是否在新版重跑通过、以及 patch 48 除零/soft lockup 场景的复现数据未在今日缓存中给出。

## 我可以参与的点

- **review**：逐条核对 sashiko 对 v16 的 Medium——patch 9 六条（kept deadline 固定无用带宽、破坏 sleeping PI boost/reentry、保留 replenished next-period deadline、隐式 bounce 绕过 throttling、period 结束后 stale deadline、deboost 保留 donor deadline）；patch 12 三条（全局 `dl_departed_lock` 跨 clear 持锁/包裹 `dl_b->lock` 与 `__dl_update()`、split 错计 departed 带宽）；patch 16 两条（torn read / stale `dl_bw_cpu`）；patch 2/3 各一条。
- **testing**：在不等容量 CPU（big.LITTLE/asymmetric）复跑 v16 的 `deadline_bw_test` 与 root domain 用例；补测 cgroup v1 cpusets、threaded cgroups；复测 patch 13 在 10000 线程/64-vCPU 与 suspend 场景的 rebuild walk 耗时，给 Peter 的成本问题提供独立数据；验证 v16 下 `sched_deadline_period_max_us` 提高 + boost 超 runtime 任务 `sched_setattr()` 不再除零。
- **review**：复核 Juri 的 6 个设计问题（patch 9/12/13/31/33/38）与 Waiman 的 7 个 cpuset 问题并给出代码级证据；检查 patch 38 与 Guopeng Zhang `tasks_nocpu_error()` 改动的冲突修法。
- **discussion**：回应 Ingo 的 stable 策略问题，归类 23 个 >100 行补丁的最小可回退组合与依赖顺序（cover 已列部分依赖），帮助决定 `stable+noautosel` 还是人工成组回合。

## 参考链接

- v16 cover（今天）: https://lore.kernel.org/all/cover.1797258819.git.mathieu.desnoyers@efficios.com/
- v15 cover: https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
- v14 cover: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- first 系列（已合入 tip sched/core）cover: https://lore.kernel.org/all/cover.1795115075.git.mathieu.desnoyers@efficios.com/
- Mathieu 说明 Juri 要求重发 v16（今天）: https://lore.kernel.org/all/0bec9dba-2b85-46ad-bfa8-cbb7e2c7667b@efficios.com/
- Juri 被 Ingo 移除的 fix 1/4: https://lore.kernel.org/all/20261103-b4-sched-dl-bw-fixes-v1-1-dd761fe005b4@redhat.com/
- v16 sashiko patch 02 Medium: https://lore.kernel.org/all/sashiko-outbox-268797@kernel.org/
- v16 sashiko patch 03 Medium: https://lore.kernel.org/all/sashiko-outbox-268802@kernel.org/
- v16 sashiko patch 09 Medium: https://lore.kernel.org/all/sashiko-outbox-268847@kernel.org/
- v16 sashiko patch 12 Medium: https://lore.kernel.org/all/sashiko-outbox-268872@kernel.org/
- v16 sashiko patch 16 Medium: https://lore.kernel.org/all/sashiko-outbox-268897@kernel.org/
- v16 sashiko patch 20 Medium: https://lore.kernel.org/all/sashiko-outbox-268909@kernel.org/
- v16 sashiko patch 22/23 Low: https://lore.kernel.org/all/sashiko-outbox-268923@kernel.org/ 与 https://lore.kernel.org/all/sashiko-outbox-268935@kernel.org/
- 并行的 rtmutex 系列: https://lore.kernel.org/all/20261209165638.570115-1-mathieu.desnoyers@efficios.com/
- tip-bot commit / stable backport: 未获取到（本系列尚未合入；first 系列已合入 `tip/sched/core`，commit hash 未在今日缓存）
