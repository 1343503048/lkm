---
id: sched-20261212-002
date: '2026-12-12'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1797008330.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
current_version: v15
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
  summary: 58 补丁/42 修复，基座切到已含 first 系列的 tip sched/core af472be82873；新增 7 补丁、拆小 7 个
    v14 补丁；Juri fix 1/4 由 patch 15 取代；159 测试全绿
  review_outcome: sashiko 对 29 个补丁发 29 封复审，报 1 High（patch 48 mul_u64_u64_div_u64 溢出）+
    数十 Medium/Low；cover 向 Juri/Peter/Ingo/Waiman 提 20+ 问题，本日无人类回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - patch 48 High：dl_setattr_place() 中 mul_u64_u64_div_u64() 溢出（另有 next/zerolag 未封顶等
    6 条 Medium）
  - patch 9/12/16/26/30-33/35/36/43/45/46/52/53/54 等 Medium 复审发现待答复/修复
  - cover 设计问题：patch 9 kept deadline、patch 12 全局锁与 departed 带宽丢弃、patch 13 nr_deadline_tasks、patch
    31 双计窗口、patch 33 isolcpus 唤醒、patch 38 room 检查待 Juri/Waiman 表态
  - Peter 对 patches 1-3 的 review 及 patch 12 全局锁 / patch 13 tasklist walk 1.2ms 成本确认
  - Ingo 对 23 个 >100 行 Cc stable 补丁的回合策略（stable+noautosel?）
  - patch 1 与并行 rtmutex 系列 patch 4 冲突的 fixup 需协调
  - 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups
  next_action: Mathieu 逐条答复 sashiko 对 v15 的发现（优先 patch 48 High 与 Medium），收集 Juri/Peter/Ingo/Waiman
    对 cover 问题的答复，处理与 rtmutex 系列的冲突并补测，发 v16 或取得足够 Reviewed-by 后交 Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 sashiko 的 High/Medium，优先 patch 48 mul_u64_u64_div_u64 溢出与 ktime_t
    回绕、patch 12 全局 dl_departed_lock 风险、patch 33 cpudl/capacity 绕过
- kind: review
  description: 复核 cover 设计问题（patch 9 kept deadline、patch 12 departed 带宽、patch 31 双计窗口、patch
    38 room 检查）并给出代码级证据
- kind: testing
  description: 在不等容量 CPU 上复跑 deadline_bw_test；补测 cgroup v1 cpusets 与 threaded cgroups；测
    patch 13 在 10000 线程/64-vCPU 与 suspend 的 rebuild walk 耗时
- kind: discussion
  description: 回应 Ingo 的 stable 策略问题，归类 23 个 >100 行补丁的最小可回退组合与依赖顺序
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 81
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
- sched-20261212（今天）：**v15 发出（58 补丁，42 个修复）**，基于已含第一系列的 `tip sched/core af472be82873`。相对 v14 新增 7 个补丁（1, 10, 11, 19, 27, 54 和 58），并把 7 个 v14 补丁拆小；Juri 此前点名的修复排在最前（2–9，patch 2 依赖 1 所以 1 在前），patch 1–3 因「任务永不运行 / rt_mutex owner 保留已退出任务作 donor 的 KASAN UAF」而留在本系列；patch 15 取代 Juri 那枚被 Ingo 从 sched/urgent 移除的 fix 1/4（sugov kthread 在 CPU hotplug 时曾击中该 fix 的 `BUG_ON()`）。cover 向 Peter（review patch 1–3、评估 patch 12 全局锁与 patch 13 遍历 task list 的 1.2ms 开销）、Ingo（23 个 >100 行的 Cc stable patch 是否改 stable+noautosel）、Juri（五个已改动补丁上的 `Reviewed-by` 是否仍有效及 6 个设计问题）、Waiman（cpuset 7 个问题）提问。**今日 sashiko-bot 对 v15 的 29 个补丁发出 29 封逐补丁复审，报出 1 项 High（patch 48 `dl_setattr_place()` 中 `mul_u64_u64_div_u64()` 溢出）与数十项 Medium/Low**；本日缓存未见人类维护者回复。
- 关键数字：v15 cover 给出 **159 个测试用例在 40 个 4–10 vCPU QEMU guests 全部通过**；在 tip sched/core 上，重建会计循环中约 **46% 的 fair server debugfs 写入以 EBUSY 失败**（patches 10/58 修复）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a> 与 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：第一系列（地基修复 + sched_debug + 2 自测）已于 2026-12-07 全部合入 `tip/sched/core`，本系列是其余部分，v15 现在直接基于已含第一系列的 `tip sched/core`（`af472be82873`）。

v15 cover 陈述的问题域：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw`/`running_bw`/`extra_bw` 出错——root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；`SCHED_FLAG_RECLAIM` 任务 reclaim 过多或过少；schedutil 可能保持偏高的最低频率；其余 bug 让任务获得超过 reservation 的 runtime，deadline 任务因此错过截止期。patch 10 与 58 修 rebuild 期间 dl server 的准入（可能失败，或越过 root domain 容量；在 tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入 EBUSY）。三个更严重后果是：① `isolcpus=domain` 且关闭 admission control 时，rebuild 会命中 `BUG_ON()`（patch 31，读码发现）；② 任务可能永不再运行（patch 3，读码发现）；③ rt_mutex owner 可把已退出任务保留为 deadline donor，KASAN 报 use-after-free（patches 1 和 2，在 VM 中复现）。另外 patches 5 和 9 修第一系列（`dbb46475fc1e`、`5582a6d907c9`）的回归：constrained task 可在 0-lag 与下一 period 之间离开 class 又回来，立即开启新 period 并拿到超过带宽的 runtime；因第一系列已在 tip sched/core，这两枚应与第一系列进同一 release。

## 技术方案

v15 为 58 补丁、42 个修复，按 cover 的分组（每组末尾是自测）：

- **不依赖后续补丁的修复（1–10）**：1 `rtmutex: Pass a deadline donor change down the chain`（新增，改 `kernel/locking/rtmutex.c` 链 walk，patch 2 依赖它）；2 `Hold a reference on the deadline donor of a boosted task`（`dl_set_donor()` 用 `tryget_task_struct()`，最多 8 次后不再 warn、旧 donor 在释放 rq lock 后再 put，Juri 的 `Reviewed-by` 被 drop）；3 `Replenish a throttled task boosted while asleep`（迟到的 timer handler 不再 refill，`Fixes: 6713c3aa7f63`，Juri 的 `Reviewed-by` 被 drop）；4 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()`（message 改指 `Fixes: 2ef269ef1ac0`，代码同 v14）；5 `Count the 0-lag time from the next period`（补 `Fixes: dbb46475fc1e/5582a6d907c9`，代码同 v14）；6 `Clear dl_overrun under the rq lock`；7 `Admit a returning task without the old bandwidth it still holds`；8 `Leave an active task alone in the inactive timer`；9 `Keep the deadline of a departed constrained task`（比 v14 在两条额外路径上保留 deadline）；10 `Clear the default root domain in a rebuild of the accounting`（新）。
- **root domain 记账重建（11–20）**：11 `sched: Keep the exec_start of a running task in normalize_rt_tasks()`（即另一系列 `sched: Fix the sysrq-n resets...` 的 patch 1，原样）；12 `Keep departing bandwidth across a root domain rebuild`（ departed task 的全局 `dl_departed_list` 与 `dl_departed_lock`，记录 CPU 与 `dl_bw_gen`；recorded CPU 下线时迁到 active CPU）；13 `Rebuild the root domains' accounting from the task list`（去掉 `nr_deadline_tasks`，也在无 cpusets 时工作，新 `Fixes: 6c24849f5515`）；14 `Leave a sugov kthread out of a bandwidth move`（从 v14 11 拆出）；15 `Record the root domain holding a task's bandwidth`（用记录值的 CPU 取代 `dl_departed_cpu`，departing task 不再记录 CPU；仅 move 读新 mask 并记录其 active CPU；Juri 的 fix 1/4 替代品）；16 `Admit a sleeping task in the root domain it runs in`（从 v14 11 拆出，`dl_task_check_affinity()` 选 CPU 与 `sched_setattr()` 一致）；17 `Leave a released dead task out of a rebuild`（重写 message 与注释，`Fixes: 318e18ed22e8`）；18 `selftests/sched: Test SCHED_DEADLINE bandwidth across a root domain rebuild`；19 `selftests/sched: Skip the hotplug cases of deadline_bw_test under sched_ext`（新）；20 `selftests/sched: Test the root domain rebuild in deadline_bw_test`。
- **cpuset attach（21–29）**：21 `Move a task's bandwidth only where an attach made room for it`（取 patch 15 对无记录 CPU 的 warning）；22 `cgroup/cpuset: Wait for an attach before rebuilding the sched domains`（写 cpuset.cpus 与 cpuset.cpus.partition 调 `cpuset_full_lock()`，message 重写，`Fixes: f9a25f776d78`）；23 `sched: Make deadline policy changes wait for a cpuset attach`（fatal signal 可结束等待）；24 `cgroup/cpuset: Give back the bandwidth an attach did not move`；25 `sched/deadline: Add dl_task_bw_reserve_cpu()`（无功能变化）；26 `sched: Make sched_setaffinity() wait for a cpuset attach`（从 v14 17 拆出）；27 `sched: Keep a rebuild out of sched_setaffinity() without cpusets`（新，patch 26 的 cpusets 版）；28 `cgroup/cpuset: Reserve the bandwidth in the root domain a task moves to`（去掉 `src_cs_head` 列表）；29 `selftests/sched: Test cpuset moves in deadline_bw_test`（新增 26 用例：25 个本组 + 1 个 patch 10）。
- **分区与 isolcpus=domain 下的 root domain（30–39）**：30 `Use HK_TYPE_DOMAIN_BOOT for the isolated CPUs of a rebuild`（由 v14 21/22 合并再拆）；31 `Count a task in the root domain it runs in, at a rebuild`（继承 v14 23 的 `dl_bw_def` 规则）；32 `Move a task's bandwidth to the root domain it runs in`；33 `Keep a task in the root domain that counts its bandwidth`（`select_fallback_rq()` 改调 `__set_cpus_allowed_force()`）；34 `cgroup/cpuset: Add the helpers of a deadline check at CPU offline`（无功能变化）；35 `Refuse an offline that moves a task to another root domain`（`Fixes: de212f18e92c`）；36 `sched/deadline: Add dl_task_keeps_root_domain()`（无功能变化）；37 `cgroup/cpuset: Refuse to take a deadline task out of its root domain`；38 `cgroup/cpuset: Refuse a partition change that moves a deadline task`（额外拒绝三类写入，使用 tip 新 `validate_partition()`；注意与 Guopeng Zhang 的 `tasks_nocpu_error()` 参数改动冲突，后应用者要更新调用）；39 `selftests/sched: Test the root domain of a task in deadline_bw_test`（新增 43 用例）。
- **extra_bw（40）**：`Count only the active CPUs when a change of total_bw is spread over extra_bw`。
- **参数变更（41–49）**：41 `Cancel the replenishment timer with the parameters`（新 message，case 改为 0-lag 后离开 class 的睡眠或可运行任务，代码同 v14）；42 `Cap the runtime left of a constrained task at dl_runtime`；43 `Check the runtime of a task that comes back runnable`；44 `Record the start of the period`（无功能变化）；45 `Throttle a task enqueued with no runtime`；46 `Add dl_new_params`（无功能变化）；47 `Check the new parameters of a task blocked on an rt_mutex`（无功能变化，无人设 flag）；48 `Apply new parameters to the period in progress, and keep the debt`（不再在 `dl_task_timer()` 做 rq clock check，`dl_next_period()` 从 period 起点计；仍留出 stable）；49 `selftests/sched: Test parameter changes in deadline_bw_test`（新增 26 用例：本组及 patches 5/7/9）。
- **rebuild 期间离开的任务（50–56）**：50 `cgroup/cpuset: Add cpuset_cpus_allowed_rcu()`（无功能变化）；51 `Count a task that departs while a rebuild walks the tasks`；52 `Count again a departed task that a boost brings back`；53 `Keep a reaped deadline task in a rebuild`（`release_task()` 仅对持有带宽的任务取 rq lock；仍在 class 的 departed task 仍被计数）；54 `Count a task that departs as its CPU goes offline`（新）；55 `Warn when a runqueue keeps the bandwidth of a task out of the class`（`set_task_cpu()` 检查需 `CONFIG_PROVE_LOCKING`）；56 `selftests/sched: Test a deboost during a rebuild in deadline_bw_test`（新 subject，`pi_departed_offline_boost` 已删）。
- **其余（57–58）**：57 `selftests/sched: Share the helpers of the deadline tests`；58 `sched/debug: Keep a dl server write out of a root domain rebuild`（debugfs 与 sched_ext 的 dl server 准入等待 rebuild；新）。
- **v14→v15 映射与改动**：基座从 v14 改为 `tip sched/core af472be82873`；v14 1–8→v15 2–9、9–10→12–13、11→14–16、12–13→17–18、14–18→20–24/26、19→25/28、20→29、21–22→30–32、23→33、24→34–35、25→36–38、26–31→39–44、32→45–48、33→49、34→50–51、35–36→52–53、37–39→55–57，new 1/10/11/19/27/54/58。各补丁还含大量 `READ_ONCE`/`WRITE_ONCE`、`rq->rd` RCU accessor、`Fixes:` 与 message 修正（如 patch 13 三 helper static、patch 48 计数与 resched 修正、patch 51 用 `cpuset_cpus_allowed_rcu()` 等）。
- **Known limits**（cover 列出）：root domain 可能在任务不运行处计数或丢带宽（patch 12/27/31/32/35/38/50 的多个读码窗口）；可能过早释放带宽（patch 9 stalled inactive timer、patch 48 降带宽改变、cpuset attach）；可能拒绝本可容纳的（patch 12 另一 root domain 回来、patch 38 无 deadline 任务的写入）；任务可获错 runtime/deadline（patch 9/47/48/运行时迁移）；一次不可中断等待（patch 26 第二次 mask 更新无信号可结束）；`dl_bw_capacity()` 的 XXX 仍开放。未测：cgroup v1 cpusets、threaded cgroups（差一个 case）、不等容量 CPU。

## 版本演进与当前进展

*current_version: v15（2026-12-12，`<cover.1797008330.git.mathieu.desnoyers@efficios.com>`，58 补丁）*。

- v9（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）→ v10（`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）→ v12（`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`）→ v13（`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`）→ v13（`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`，36 补丁，Juri 给 patch 1–4 `Reviewed-by`、对 patch 5 提替代方案与两项独立修复）→ v14（`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，36 补丁，sashiko 对 12 个补丁报 51 项问题：1 High + 18 Medium + 32 Low）。
- 2026-12-07：**first 系列 17 补丁（14 修复 + 1 sched_debug + 2 selftests，`deadline_bw_test` 47 用例、`deadline_switch_test` 5 用例）全部合入 `tip/sched/core`**；本系列 v14 仍在 review。
- **2026-12-12（今天）**：v15 发出（58 补丁），带 cover 的分组、Questions、Known limits、Other series、Backporting、Testing、Changes since v14 七大部分；今日缓存收到 cover 与 patch 2–58 中 51 封补丁邮件（`sched/deadline: bandwidth accounting fixes and selftests` 等），以及 sashiko-bot 对 29 个补丁（02/03/09/12/15/16/18/20/22/23/26/29/30/31/32/33/35/36/39/43/45/46/48/49/51/52/53/54/56）的 29 封逐补丁复审。**sashiko 报出 1 项 High**——patch 48 `dl_setattr_place()` 中 `mul_u64_u64_div_u64()` 溢出；**Medium 级重点**包括：patch 2 `dl_set_donor()` 可能留下未 boost 未入队的非 DL 任务；patch 3 `dl_task_timer()` 用 donor 参数偿还 boost 前 overrun；patch 9 五条围绕 kept deadline 破坏 PI boost/`dl_release_params()` 保留过期 deadline 或固定无用带宽；patch 12 全局 `dl_departed_lock` 跨整个 rebuild 持锁且包裹 `dl_b->lock`/`__dl_update()`；patch 16 多处 stale `dl_bw_cpu` 与 `__sched_setscheduler()` TOCTOU；patch 26 `sched_setaffinity()` 无界重试与无标记读 `p->policy`；patch 30 误计 isolated kthread；patch 31 误计 proxy-blocked 任务；patch 32 四条 `dl_task_bw_elsewhere()`/`dl_task_move_bw()` 竞态与 departed PI-boosted 带宽；patch 33 五条 `dl_task_offline_migration()`/`__select_fallback_rq()`/`cpudl`/capacity 问题；patch 35 无锁位域读与全量 task/cgroup walk；patch 36 `dl_task_keeps_root_domain()` 漏查 `cpu_active_mask`；patch 43 `ENQUEUE_CLASS` 丢 fitted debt；patch 45 缺 `trace_sched_dl_throttle_tp()`；patch 46 replenish 跳过 `dl_new_params` 检查；patch 48 另 6 条 Medium；patch 52 `dl_bw_gen`/`dl_bw_cpu` ordering；patch 53/54 多条 departing/zombie 计数问题；其余为 selftest Low/Medium。本日缓存**未见 Mathieu/Juri/Peter/Ingo/Waiman 的人类回帖**（除 cover 与补丁自身）。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：v15 cover 明确仍保留 Juri 对 patches 4、5、17、22、41 的 `Reviewed-by`（其中 4/5/41 代码同 v14 仅改 message，17 改 message+注释、代码同，22 改了代码，作者请他确认 tag 是否仍有效）；patches 2、3 因改动被作者撤下 `Reviewed-by`，请求重新查看。Juri 此前要求「他点名的修复排在最前」已落实（2–9，patch 1 前置）；其被 Ingo 移除的 fix 1/4 由 patch 15 取代（sugov kthread 在 CPU hotplug 时击中旧 fix 的 `BUG_ON()`）。cover 还向 Juri 提 6 个设计问题：patch 9 kept deadline 是否应在 boost 时清掉、patch 12 是否也应像 tip 那样丢弃 departed 带宽、patch 13 去掉 `nr_deadline_tasks` 后是否仍需对已退出 deadline task 策略变更返回 ESRCH、patch 31 rebuild 期间任务在两个 root domain 间短暂仍在旧域计数的窗口是否可接受、patch 33 isolcpus=domain 唤醒把 housekeeping 任务送到隔离 CPU 时是否应跳过/检查 room、patch 38 分裂 root domain 不检查新域 room（测试中曾计到 125% capacity、检查会拒绝所有现有内核都接受的 partition）是否可接受。**本日缓存未见 Juri 回复。**
- **Peter Zijlstra（sched 维护者）**：**本日缓存无 Peter 原文回复**；cover 请他 review patches 1–3（patch 1 改 `kernel/locking/rtmutex.c` 链 walk），并问两个成本问题：patch 12 用一枚全局锁（关中断）保护 departed 列表、整个 clear root domains 期间持有，而 tip 是每 root domain 一枚锁——一枚是否可接受？patch 13 每次 rebuild 在 `tasklist_lock` 下遍历所有线程（非 PREEMPT_RT 时关抢占；10000 线程/64-vCPU guest 实测 rebuild walk 达 1.2 ms，suspend 每 CPU 一次 rebuild）成本是否可接受？cover 还提及 patch 2 去掉 warning 源自 Peter 对 8 次读取上限的疑问。
- **Ingo Molnar（sched 维护者）**：本日无回复；cover 提问 23 个带 `Cc: stable` 的 patch 超过 100 行 stable 规则（12/13/15/28/34/38 超过 400 行），应保持 `Cc: stable` 还是改用 `stable+noautosel` 由人工成组回合；patch 48 因改变运行中任务 `sched_setattr()` 语义且规则未定，明确不进 stable。
- **Waiman Long（cpuset 维护者）**：本日无回复；cover 向 Waiman 提 7 个 cpuset 问题（patch 33 offline 后任务在 root domain 无 active CPU 暂时取该域所有 CPU；patch 35 在 cpuset hotplug update 前检查、嵌套 partition 可能误拒，是否愿提供 dry run；cpuset 父 partition 先于子 partition 更新导致 offline 后可留无 CPU 的有效 parent；patch 37 写 cpuset.cpus 只加 CPU 也可能 EBUSY；patch 38 拒绝 isolated partition root 把 housekeeping CPU 归还非 isolated parent 的 EBUSY；若 Juri 不接受 split 后超限，是否应把 partition 标 invalid 及原因；patch 50 `cpuset_cpus_allowed_rcu()` 在非 rebuild 时可能返回旧 cpuset CPU 是否可接受）。
- **sashiko-bot（AI review，非维护者）**：29 封逐补丁复审，唯一 High 在 patch 48，多项 Medium 集中在 patch 2/3/9/12/16/26/30–33/35/36/43/45/46/48/52/53/54；均为静态分析发现，作者尚未逐条回复。
- 无 NAK；未决是 sashiko 的新 High/Medium、cover 向四位维护者提出的设计与成本问题、以及 patch 1 与 Mathieu 另一 rtmutex 系列 patch 4（`Do not stop the chain walk at an owner whose top waiter changed`）冲突的 fixup（drop patch 1 对该 top waiter 检查的改动，其余可 apply/build）。

## 合入评估

*likelihood=high*。系列已迭代到 v15，基座切到已含 first 系列的 `tip sched/core`，159 个测试全绿、58 补丁逐个可构建、tinyconfig 与 `test_cpuset_prs.sh` 通过；作者两轮（v13/v14）已解决 Juri 的结构性意见并把 PI 部分拆出，v15 又把 7 个 v14 补丁拆小、补 7 个新修复，方向与质量显著收敛。但 v15 是本日刚发出的大版本，**收到 sashiko 1 项 High 与几十项 Medium/Low**（虽多为可修的边界问题），且 cover 中向 Juri/Peter/Ingo/Waiman 提出的 20 余个问题尚无回复，因此不会立刻合入，需再一轮收口。*blocking_issues*：① patch 48 的 High（`mul_u64_u64_div_u64()` 溢出）需修；② patch 9/12/16/26/30–33/35/36/43/45/46/48/52/53/54 的 Medium 复审发现待答复/修复；③ cover 未决设计问题（patch 9/12/13/31/33/38、cpuset 7 问）需 Juri/Waiman 表态；④ Peter 对 patches 1–3 的 review 及 patch 12 全局锁 / patch 13 tasklist walk 成本确认；⑤ Ingo 对 23 个 >100 行 stable 补丁的回合策略（`stable+noautosel`?）；⑥ patch 1 与独立 rtmutex 系列的冲突 fixup 需协调；⑦ 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups。*next_action*：Mathieu 逐条答复 sashiko 对 v15 的发现（优先 patch 48 High 与 Medium），收集 Juri/Peter/Ingo/Waiman 对 cover 问题的答复，修掉冲突并处理未测配置，发 v16 或拿到足够 `Reviewed-by` 后由 Juri 交 Ingo 收取；stable 回合方式由 Ingo 决定。

## 效果评估

v15 cover 给出完整测试矩阵：**三套 deadline 自测共 159 个用例在其运行处全部通过**，全程开 lockdep、无 WARNING/BUG；在 **40 个 4–10 vCPU 的 QEMU guests** 中运行，覆盖 proxy execution 开/关、PREEMPT_RT、无 `CONFIG_CPUSETS`、`CONFIG_RT_GROUP_SCHED`、`isolcpus=domain`（部分带 PREEMPT_RT）、3 个 `nohz_full` guest、3 个 kmemleak guest（无泄漏），`deadline_bw_test` 在加载 `scx_simple` 下也通过；系列还在 20 个补丁处（部分为 v15 早期草稿）测试过；在 tip sched/core 上 58 个补丁逐个可构建（含 tinyconfig），`test_cpuset_prs.sh` 通过。异常：`runtime_raised_waited` 在 v14 基座、早期草稿 patch 48 上约 60 次运行失败过一次（job 102ms 而非 115ms，原因不明），v15 在该 guest 布局下通过 808 次；更早同补丁在 nohz_full guest 打印过一次「DL replenish lagged too much」，tip sched/core 自身在 `deadline_switch_test` 约 3000 次也有一次，原因不明。另给出 **46%**：tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入以 `EBUSY` 失败，patches 10/58 修掉。除上述数字外，本日 sashiko 为静态复审，无新增实测数据；不等容量 CPU/cgroup v1/threaded cgroups 未测。

## 我可以参与的点

- **review**：逐条核对 sashiko 的 1 项 High 与 Medium 发现，优先 patch 48 `dl_setattr_place()` 的 `mul_u64_u64_div_u64()` 溢出与 next/zerolag 未封顶导致 ktime_t 回绕；patch 12 全局 `dl_departed_lock` 跨 rebuild 与包裹 `dl_b->lock` 的死锁/延迟风险；patch 33 的 `cpumask_first_and_and()` 绕过 cpudl/capacity 检查。
- **review**：复核 cover 的设计问题并给出代码级证据：patch 9 kept deadline 在 boost 时是否应清、patch 12 是否应像 tip 一样丢弃 departed 带宽、patch 31 两个 root domain 短暂双计窗口、patch 38 分裂后 room 检查的兼容性。
- **testing**：在不等容量 CPU（big.LITTLE / asymmetric）上复跑 v15 的 deadline_bw_test 与 root domain 用例；补测 cgroup v1 cpusets 与 threaded cgroups；复测 patch 13 在 10000 线程/64-vCPU 与 suspend 场景的 rebuild walk 耗时，给 Peter 的成本问题提供独立数据。
- **discussion**：在列表上回应 Ingo 的 stable 策略问题，统计/归类 23 个 >100 行补丁的最小可回退组合与依赖顺序（cover 已给出部分依赖关系），帮助决定 `stable+noautosel` 还是人工成组回合。

## 参考链接

- v15 cover: https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
- v14 cover: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- first 系列（已合入 tip sched/core）cover: https://lore.kernel.org/all/cover.1795115075.git.mathieu.desnoyers@efficios.com/
- Juri 被 Ingo 移除的 fix 1/4: https://lore.kernel.org/all/20261103-b4-sched-dl-bw-fixes-v1-1-dd761fe005b4@redhat.com/
- 并行的 rtmutex 系列（与 patch 1 冲突）: https://lore.kernel.org/all/20261209165638.570115-1-mathieu.desnoyers@efficios.com/
- sashiko patch 02 Medium: https://lore.kernel.org/all/sashiko-outbox-264111@kernel.org/
- sashiko patch 09 Medium: https://lore.kernel.org/all/sashiko-outbox-264127@kernel.org/
- sashiko patch 12 Medium: https://lore.kernel.org/all/sashiko-outbox-264129@kernel.org/
- sashiko patch 16 Medium: https://lore.kernel.org/all/sashiko-outbox-264153@kernel.org/
- sashiko patch 32 Medium: https://lore.kernel.org/all/sashiko-outbox-264180@kernel.org/
- sashiko patch 33 Medium: https://lore.kernel.org/all/sashiko-outbox-264189@kernel.org/
- sashiko patch 48 High: https://lore.kernel.org/all/sashiko-outbox-264277@kernel.org/
- sashiko patch 53 Medium: https://lore.kernel.org/all/sashiko-outbox-264279@kernel.org/
- sashiko patch 54 Medium: https://lore.kernel.org/all/sashiko-outbox-264254@kernel.org/
- tip-bot commit: 未获取到（本系列尚未合入；first 系列已合入 `tip/sched/core`，commit hash 未在今日缓存）
- stable backport: 未获取到
