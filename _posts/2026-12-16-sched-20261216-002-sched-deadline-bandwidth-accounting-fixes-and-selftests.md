---
id: sched-20261216-002
date: '2026-12-16'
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
  summary: 58 补丁/42 修复，基座切到已含 first 系列的 tip sched/core af472be82873；新增 7 补丁、拆小 7 个
    v14 补丁；Juri fix 1/4 由 patch 15 取代；159 测试全绿
  review_outcome: sashiko 对 29 个补丁发 29 封复审，报 1 High（patch 48 mul_u64_u64_div_u64 溢出）+
    数十 Medium/Low；cover 向 Juri/Peter/Ingo/Waiman 提 20+ 问题，本日无人类回复
- version: v16
  msgid: <cover.1797258819.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-14'
  summary: 58 补丁 v16；Juri 提出拆出 1-10 + 42 + 43 组成 v17 修复子集先合入 tip sched/core，12+ 设计问题另开系列；补最小测试补丁
  review_outcome: Juri 对 02/06/07/08/09/10/11/42/43 给意见或 R-b（09 需 v17 复核）；建议 patch
    03 改为抬 throttle 并拆 hrtimer 检查、patch 11 移出；Mathieu 接受并报告复现测试通过
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v17 首批子集（1-10、42、43）需 Peter Zijlstra/Ingo 同意收取
  - patch 01 rtmutex chain walk 修改待 Peter 对 rtmutex/proxy exec 范围表态
  - patch 09 代码已改（implicit deadline 也保留 deadline），Juri 要求 v17 重新 review
  - 需从 29/49 拆出最小测试补丁并验证 params_return_full 等用例
  - patch 43 需补充老 stable 树适配说明（ENQUEUE_CLASS 自 v6.19 起）
  - 12+ 设计问题仍未解决，转独立系列
  next_action: 作者发 v17：拆分 ready 子集并带最小测试补丁，Juri 复核 patch 03/09，Peter/Ingo 确认收取
contribution_opportunities:
- kind: testing
  description: 复跑 patch 03 复现器，在 PREEMPT_RT/proxy exec/KASAN/不等容量 CPU 与 cgroup 场景补测
- kind: review
  description: 审 v17 中 patch 03 throttle 方案、hrtimer_is_queued 独立补丁、patch 09 implicit
    deadline 新行为及 patch 43 stable 适配
- kind: discussion
  description: 协助归类五个 reenter_*_in_gap 等最小测试用例与 12+ 拆系列的依赖关系
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 18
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
- sched-20261212（今天）：**v15 发出（58 补丁，42 个修复）**，基于已含第一系列的 `tip sched/core af472be82873`。相对 v14 新增 7 个补丁（1, 10, 11, 19, 27, 54 和 58），并把 7 个 v14 补丁拆小；Juri 此前点名的修复排在最前（2–9，patch 2 依赖 1 所以 1 在前），patch 1–3 因「任务永不运行 / rt_mutex owner 保留已退出任务作 donor 的 KASAN UAF」而留在本系列；patch 15 取代 Juri 那枚被 Ingo 从 sched/urgent 移除的 fix 1/4（sugov kthread 在 CPU hotplug 时曾击中该 fix 的 `BUG_ON()`）。cover 向 Peter（review patch 1–3、评估 patch 12 全局锁与 patch 13 遍历 task list 的 1.2ms 开销）、Ingo（23 个 >100 行的 Cc stable patch 是否改 stable+noautosel）、Juri（五个已改动补丁上的 `Reviewed-by` 是否仍有效及 6 个设计问题）、Waiman（cpuset 7 个问题）提问。**今日 sashiko-bot 对 v15 的 29 个补丁发出 29 封逐补丁复审，报出 1 项 High（patch 48 `dl_setattr_place()` 中 `mul_u64_u64_div_u64()` 溢出）与数十项 Medium/Low**；本日缓存未见人类维护者回复。
- 关键数字：v15 cover 给出 **159 个测试用例在 40 个 4–10 vCPU QEMU guests 全部通过**；在 tip sched/core 上，重建会计循环中约 **46% 的 fair server debugfs 写入以 EBUSY 失败**（patches 10/58 修复）。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261216-002</a>（今天）：Juri Lelli 集中 review v16：对 patch 02/06/07/08/09/10/11/42/43 表态或给 Reviewed-by（09 因代码改动要求 v17 再看）；对 patch 03 认为应修 throttle 路径，建议改为直接抬 throttle 而非 refill，并把 hrtimer_is_queued() 检查拆成独立补丁带 Fixes；对 cover 提议拆出 1-10 + 42 + 43 组成 v17 修复子集先进 tip sched/core（需 Peter/Ingo 确认），同时从 29/49 拆出最小测试补丁（params_return_full、return_running_new_params、wake_constrained_new_params、server_write_vs_rebuild 和五个 reenter_*_in_gap）；12+ 设计问题另开系列。Mathieu 全部接受：确认采用 Juri 的 throttle 方案并报告复现测试（tip 上 8 次均 T 不再运行，改后每次按时运行；KASAN、proxy exec、PREEMPT_RT 与 deadline selftests 均通过）；patch 09 因 Sashiko AI review 发现 implicit deadline 情形而改为保留 deadline，请 Juri 复核。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a> 与 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：第一系列（地基修复 + sched_debug + 2 自测）已于 2026-12-07 全部合入 `tip/sched/core`，本系列是其余部分，v15 现在直接基于已含第一系列的 `tip sched/core`（`af472be82873`）。

v15 cover 陈述的问题域：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw`/`running_bw`/`extra_bw` 出错——root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；`SCHED_FLAG_RECLAIM` 任务 reclaim 过多或过少；schedutil 可能保持偏高的最低频率；其余 bug 让任务获得超过 reservation 的 runtime，deadline 任务因此错过截止期。patch 10 与 58 修 rebuild 期间 dl server 的准入（可能失败，或越过 root domain 容量；在 tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入 EBUSY）。三个更严重后果是：① `isolcpus=domain` 且关闭 admission control 时，rebuild 会命中 `BUG_ON()`（patch 31，读码发现）；② 任务可能永不再运行（patch 3，读码发现）；③ rt_mutex owner 可把已退出任务保留为 deadline donor，KASAN 报 use-after-free（patches 1 和 2，在 VM 中复现）。另外 patches 5 和 9 修第一系列（`dbb46475fc1e`、`5582a6d907c9`）的回归：constrained task 可在 0-lag 与下一 period 之间离开 class 又回来，立即开启新 period 并拿到超过带宽的 runtime；因第一系列已在 tip sched/core，这两枚应与第一系列进同一 release。

### 2026-12-16 更新
v16（58 补丁）评审进入收敛阶段：Juri 把系列拆为「可先合入的修复子集（1-10、42、43）」和「后续设计讨论（12+）」两部分，优先让 ready 的修复在 v17 进入 tip sched/core。讨论焦点集中在 patch 03 的 boost/throttle 处理、patch 09 的 departed/constrained task deadline 语义（新增 implicit deadline 情形）以及 patch 11 是否移出到 sysrq-n 系列。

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

### 2026-12-16 更新
按 Juri 建议调整的方向：
- patch 01（rtmutex walk）采用 Juri 提出的 walk 修改，待 Peter 对 rtmutex/proxy exec 改动范围表态；
- patch 03 改为像 enqueue_task_dl() 对 queued boosted task 那样，在 timer handler 中直接清 `dl_throttled` 而不再从 donor 参数 refill；超期由 wakeup 时 update_dl_entity() 正常开启新周期处理；hrtimer_is_queued() 前置检查单独成 patch 并加 Fixes；
- patch 09 的 dl_release_params() 对 implicit deadline 任务也保留 deadline（`__dl_clear_params(dl_se); dl_se->deadline = deadline;`），标题去掉 constrained；
- patch 11 从本系列移除，带 Juri R-b 转入作者 sysrq-n 系列；
- patch 43 需为老 stable 树注明 ENQUEUE_CLASS 自 v6.19 commit 637b0682821b 才存在，老树需在 switched_to_dl() 等等价位置检查；
- 从 29/49 拆出 Juri 点名的最小测试补丁；12+ 作为独立系列继续讨论。

## 版本演进与当前进展
*current_version: v16（2026-12-14，<cover.1797258819.git.mathieu.desnoyers@efficios.com>）*。

- v16 系列（58 补丁）发出后，本日迎来 Juri Lelli 集中评审：对 02/06/07/08/09/10/11/42/43 逐条回复，07/08/10/42 直接 Reviewed-by，09 因代码变化要求 v17 再看，11 的 R-b 可带到 sysrq-n 系列；同时对 03/cover/测试拆分提出改造方案。
- Mathieu Desnoyers 逐条接受，确认 patch 02/06/08 仅注释/说明调整，patch 09 增加 implicit deadline 保留 deadline 的行为，patch 03 采纳 Juri 的 throttle 方案；复现代码与 KASAN/PREEMPT_RT/selftests 均通过。

## Maintainer 意见与讨论焦点
- **Juri Lelli（deadline 维护者）**：对多个补丁给出 Reviewed-by；要求 patch 03 放弃 refill 改抬 throttle，hrtimer_is_queued() 检查独立成补丁并带 Fixes；要求 patch 09 v17 复核；要求把 patch 11 移到 sysrq-n 系列；要求 patch 43 补充老 stable 树适配说明；并提议把 1-10 + 42 + 43 拆成 v17 先合入、从 29/49 拆最小测试补丁、12+ 另开系列。Juri 在 cover 回复中正式询问 Peter Zijlstra 与 Ingo 是否接受该第一子集。
- **Mathieu Desnoyers（作者）**：全部接受上述意见，说明 Juri 的 throttle 改动已实测通过（见效果评估）；patch 09 因 Sashiko AI review 发现 implicit deadline 任务可回来变成 implicit 保留 deadline 的问题而增加行为变更，请 Juri 复核后保留 Reviewed-by。
- **Peter Zijlstra / Ingo**：本日缓存中未直接回复，Juri 的 cover 回复是向他们征求意见。
- 无 NAK；唯一明确要求复核的是代码已变的 patch 09。

## 合入评估
*likelihood=high*。系列已获 Juri 对大量补丁的 Reviewed-by，且 Juri 主动提出把 ready 的修复子集（1-10、42、43）拆出优先合入 tip sched/core，收敛路径明确。*blocking_issues*：① v17 首批子集需 Peter Zijlstra/Ingo 确认收取；② patch 01 的 rtmutex chain walk 修改待 Peter 对改动范围表态；③ patch 09 代码已改（implicit deadline 也保留 deadline），需 Juri 在 v17 重新 review；④ 需从 patch 29/49 拆出最小测试补丁并验证 params_return_full、return_running_new_params、wake_constrained_new_params、server_write_vs_rebuild 及五个 reenter_*_in_gap；⑤ patch 43 老 stable 树适配说明尚未补充；⑥ 12+ 设计问题仍未解决，转独立系列。*next_action*：作者发布 v17（拆分 ready 子集 + 测试补丁），Juri 复核 patch 09/03，Peter/Ingo 确认 route。

## 效果评估
- **Mathieu Desnoyers 的复现测试**（采纳 Juri 的 patch 03 修改后）：按 changelog 图示复现器，在 tip 上任务 T **8/8 次不再运行**；加上 Juri 的改动后 **每次运行都按时执行**。作者还在 KASAN 下（tip + patches 1-3，以及完整系列）、含/不含 proxy execution、PREEMPT_RT 上运行，posted 补丁本身也通过；deadline selftests 在该改动叠加系列后全部通过。
- patch 09 相关新增限制（作者说明/评审讨论）：任务离开后若在 0-lag time 与 deadline 之间回来会无 runtime 直到下一周期；boost 会覆盖 runnable 任务的 kept deadline、对 sleeping 任务保留；kept deadline 不老化；任务睡眠离开、回来又离开且未运行会持有带宽到 kept next period；inactive timer handler 可能 stalled。
- 其余补丁本日无新 benchmark 数据。

## 我可以参与的点
- **testing**：复跑 Juri/Mathieu 的 patch 03 复现器，在 PREEMPT_RT、proxy exec、KASAN 以及不等容量 CPU 上验证；补测 cgroup v1 cpusets、threaded cgroups 等此前未覆盖路径。
- **review**：重点审 v17 中 patch 03 的 throttle 处理与 hrtimer_is_queued() 独立补丁、patch 09 的 implicit deadline 新行为，以及 patch 43 的老 stable 树适配说明。
- **discussion**：协助归类 Juri 点名的五个 reenter_*_in_gap 等最小测试用例、讨论 12+ 拆分为独立系列后的依赖关系。

## 参考链接
- v16 cover: https://lore.kernel.org/all/cover.1797258819.git.mathieu.desnoyers@efficios.com/
- Juri cover 回复（v17 拆分方案）: https://lore.kernel.org/all/ayKq2iHgQ2WNoImr@jlelli-thinkpadt14gen4.remote.csb/
- Juri patch 03 评审: https://lore.kernel.org/all/ayFvF3WjBrPnx2mo@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu patch 03 回复: https://lore.kernel.org/all/104b061e-4d0c-451d-9ce7-a76c42c9be14@efficios.com/
- Juri patch 09 评审: https://lore.kernel.org/all/ayKXK7pWudfW_tlR@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu patch 09 回复: https://lore.kernel.org/all/075ed31b-9b33-4f15-9bdc-5eace91034c8@efficios.com/
- prior article thread root (v15): https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
