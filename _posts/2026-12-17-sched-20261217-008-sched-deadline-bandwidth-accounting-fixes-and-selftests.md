---
id: sched-20261217-008
date: '2026-12-17'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: null
lore_url: https://lore.kernel.org/all/20261216222630.904622-2-mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
- Peter Zijlstra
current_version: v16
patch_series:
- version: v15
  msgid: <cover.1797008330.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-12'
  summary: 58 补丁基于 tip sched/core af472be82873；新增 7 补丁并拆分 7 补丁，sashiko 报 1 High 与数十
    Medium/Low；159 测试用例全通过
  review_outcome: sashiko 29 封逐补丁复审；尚无人类维护者回复
- version: v16
  msgid: null
  date: '2026-12-16'
  summary: 58 补丁 v16（cover msgid 未获取到）；今日 Mathieu 逐项回复 sashiko 28 封，明确 v17 将改 patches
    02/03/09/18/20/29/30/31/35/36/58
  review_outcome: Peter Zijlstra 表示快速读过所指补丁与 v17 讨论改动 seem reasonably；Juri 建议被采纳进
    v17
upstream_commit: null
fixes_commit: 6713c3aa7f63
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v17 需落地今日承诺的改动（patches 02/03/09/18/20/29/30/31/35/36/58 等）
  - Peter 对 patch 12 全局锁与 patch 13 task-list walk 1.2ms 开销的最终取舍待确认
  - Waiman 的 cpuset 问题、Ingo 的 stable+noautosel 分组规则仍待答复
  - sashiko 此前 patch 48 mul_u64_u64_div_u64() 溢出等 Known limits 状态需跟踪
  next_action: 作者发 v17 并附逐项 changelog；维护者就剩余设计问题给出结论后走 sched/core 合入
contribution_opportunities:
- kind: testing
  description: 在 QEMU 与裸机（多 root domain/cpuset partition/isolcpus=domain/CPU hotplug/不等容量
    CPU/cgroup v1/v2）复跑 deadline_bw_test 与 deadline_switch_test，验证 Known limits
- kind: review
  description: 审阅 v17 承诺改动（patch 02/03/09/31/35/36/12）及 global lock 可接受性
- kind: discussion
  description: 整理 sashiko 提出的 Known limits 与 patch 48 溢出问题的状态，帮助维护者收敛
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 29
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
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>、<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>、<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>、<a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>、<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：第二系列（其余部分）v8/v9/v10/v12/v13 迭代；按 Juri 要求把 PI 部分拆出，v13 缩至 36 补丁；Juri 给 patch 1–4 `Reviewed-by`，对 patch 5 提出两项独立修复与简化方案；v13 的 sashiko 发现 12 项并确认将在 v14 修。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>：v14 发出（36 补丁）；sashiko 对 v14 的 12 个补丁报 51 项问题（1 High + 18 Medium + 32 Low），本日无人类回复。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>：**第一系列 17 补丁已全部由 tip-bot2 合入 `tip/sched/core`**（14 修复 + 1 sched_debug + 2 selftests，`deadline_bw_test` 47 用例、`deadline_switch_test` 5 用例）；第二系列仍在 review。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>：**v15 发出（58 补丁，42 个修复）**，基于已含第一系列的 `tip sched/core af472be82873`；相对 v14 新增 7 个补丁并把 7 个补丁拆小；Juri 此前点名的修复排在最前（2–9），patch 15 取代 Juri 那枚被 Ingo 从 sched/urgent 移除的 fix 1/4；sashiko-bot 对 29 个补丁发出 29 封逐补丁复审，报 1 项 High（patch 48 `mul_u64_u64_div_u64()` 溢出）与数十项 Medium/Low；cover 给出 159 个测试用例在 40 个 4–10 vCPU QEMU guests 全通过、tip sched/core 上重建会计循环约 46% fair server debugfs 写入以 EBUSY 失败（patches 10/58 修复）。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-008-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261217-008</a>（今天）：**v16 线程进入逐项回应阶段**——Mathieu Desnoyers 针对 sashiko 对 v16 提出的问题在 28 个补丁线程逐一回复（多数说明为已知限制/保持不变，部分明确 v17 会改：patch 02/03/09 message 修正、patch 31 用 `p->is_blocked`、patch 29/30/35/36 与多个 selftest 调整）；**Peter Zijlstra 回复**「a quick read through those patches mentioned and the changes discussed for v17 seem reasonably」，认可方向但仍按 patch 范围推进。今日缓存未见新版本（v17 未发出）。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>、<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>、<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw`/`running_bw`/`extra_bw` 的记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：第一系列（地基修复 + sched_debug + 2 自测）已于 2026-12-07 全部合入 `tip/sched/core`，本系列是其余部分，v15/v16 直接基于已含第一系列的 `tip sched/core`（`af472be82873`）。

v15/v16 的问题域：多数 bug 出在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw`/`running_bw`/`extra_bw` 出错——root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；`SCHED_FLAG_RECLAIM` 任务 reclaim 过多或过少；schedutil 可能保持偏高的最低频率；其余 bug 让任务获得超过 reservation 的 runtime，deadline 任务因此错过截止期。patch 10 与 58 修 rebuild 期间 dl server 的准入（可能失败，或越过 root domain 容量；在 tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入 EBUSY）。三个更严重后果是：① `isolcpus=domain` 且关闭 admission control 时 rebuild 会命中 `BUG_ON()`（patch 31，读码发现）；② 任务可能永不再运行（patch 3，读码发现）；③ rt_mutex owner 可把已退出任务保留为 deadline donor，KASAN 报 use-after-free（patches 1 和 2，在 VM 中复现）。另外 patches 5 和 9 修第一系列（`dbb46475fc1e`、`5582a6d907c9`）的回归：constrained task 可在 0-lag 与下一 period 之间离开 class 又回来，立即开启新 period 并拿到超过带宽的 runtime；因第一系列已在 tip sched/core，这两枚应与第一系列进同一 release。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>，v16 为 58 补丁、42 个修复，分组不变）

- **不依赖后续补丁的修复（1–10）**：1 `rtmutex: Pass a deadline donor change down the chain`（改 `kernel/locking/rtmutex.c` 链 walk，patch 2 依赖它）；2 `Hold a reference on the deadline donor of a boosted task`（`dl_set_donor()` 用 `tryget_task_struct()`，最多 8 次后不再 warn、旧 donor 在释放 rq lock 后再 put）；3 `Replenish a throttled task boosted while asleep`（迟到的 timer handler 不再 refill，`Fixes: 6713c3aa7f63`）；4 `Do not truncate a bandwidth to 32 bits in __dl_add/sub()`；5 `Count the 0-lag time from the next period`（`Fixes: dbb46475fc1e/5582a6d907c9`）；6 `Clear dl_overrun under the rq lock`；7 `Admit a returning task without the old bandwidth it still holds`；8 `Leave an active task alone in the inactive timer`；9 `Keep the deadline of a departed constrained task`；10 `Clear the default root domain in a rebuild of the accounting`。
- **root domain 记账重建（11–20）**：11 `sched: Keep the exec_start of a running task in normalize_rt_tasks()`；12 `Keep departing bandwidth across a root domain rebuild`（`dl_departed_list`/`dl_departed_lock`，记录 CPU 与 `dl_bw_gen`；recorded CPU 下线时迁到 active CPU）；13 `Rebuild the root domains' accounting from the task list`（去掉 `nr_deadline_tasks`，也在无 cpusets 时工作，`Fixes: 6c24849f5515`）；14 `Leave a sugov kthread out of a bandwidth move`；15 `Record the root domain holding a task's bandwidth`（用记录值的 CPU 取代 `dl_departed_cpu`）；16 `Admit a sleeping task in the root domain it runs in`（`dl_task_check_affinity()` 选 CPU 与 `sched_setattr()` 一致）；17 `Leave a released dead task out of a rebuild`（`Fixes: 318e18ed22e8`）；18 `selftests/sched: Test SCHED_DEADLINE bandwidth across a root domain rebuild`；19 `selftests/sched: Skip the hotplug cases of deadline_bw_test under sched_ext`；20 `selftests/sched: Test the root domain rebuild in deadline_bw_test`。
- **cpuset attach（21–29）**：21 `Move a task's bandwidth only where an attach made room for it`；22 `cgroup/cpuset: Wait for an attach before rebuilding the sched domains`（`cpuset_full_lock()`，`Fixes: f9a25f776d78`）；23 `sched: Make deadline policy changes wait for a cpuset attach`；24 `cgroup/cpuset: Give back the bandwidth an attach did not move`；25 `sched/deadline: Add dl_task_bw_reserve_cpu()`（无功能变化）；26 `sched: Make sched_setaffinity() wait for a cpuset attach`；27 `sched: Keep a rebuild out of sched_setaffinity() without cpusets`；28 `cgroup/cpuset: Reserve the bandwidth in the root domain a task moves to`；29 `selftests/sched: Test cpuset moves in deadline_bw_test`（26 用例）。
- **分区与 isolcpus=domain 下的 root domain（30–39）**：30 `Use HK_TYPE_DOMAIN_BOOT for the isolated CPUs of a rebuild`；31 `Count a task in the root domain it runs in, at a rebuild`；32 `Move a task's bandwidth to the root domain it runs in`；33 `Keep a task in the root domain that counts its bandwidth`（`select_fallback_rq()` 改调 `__set_cpus_allowed_force()`）；34 `cgroup/cpuset: Add the helpers of a deadline check at CPU offline`；35 `Refuse an offline that moves a task to another root domain`（`Fixes: de212f18e92c`）；36 `sched/deadline: Add dl_task_keeps_root_domain()`；37 `cgroup/cpuset: Refuse to take a deadline task out of its root domain`；38 `cgroup/cpuset: Refuse a partition change that moves a deadline task`；39 `selftests/sched: Test the root domain of a task in deadline_bw_test`（43 用例）。
- **extra_bw（40）**：`Count only the active CPUs when a change of total_bw is spread over extra_bw`。
- **参数变更（41–49）**：41 `Cancel the replenishment timer with the parameters`；42 `Cap the runtime left of a constrained task at dl_runtime`；43 `Check the runtime of a task that comes back runnable`；44 `Record the start of the period`；45 `Throttle a task enqueued with no runtime`；46 `Add dl_new_params`；47 `Check the new parameters of a task blocked on an rt_mutex`；48 `Apply new parameters to the period in progress, and keep the debt`；49 `selftests/sched: Test parameter changes in deadline_bw_test`（26 用例）。
- **rebuild 期间离开的任务（50–56）**：50 `cgroup/cpuset: Add cpuset_cpus_allowed_rcu()`；51 `Count a task that departs while a rebuild walks the tasks`；52 `Count again a departed task that a boost brings back`；53 `Keep a reaped deadline task in a rebuild`；54 `Count a task that departs as its CPU goes offline`；55 `Warn when a runqueue keeps the bandwidth of a task out of the class`；56 `selftests/sched: Test a deboost during a rebuild in deadline_bw_test`。
- **其余（57–58）**：57 `selftests/sched: Share the helpers of the deadline tests`；58 `sched/debug: Keep a dl server write out of a root domain rebuild`（debugfs 与 sched_ext 的 dl server 准入等待 rebuild）。

**v17 计划改动（今日 28 封 Mathieu 回复 sashiko 汇总）**：

- patch 02（donor 引用）：v15 回复有误，无需死锁；`tip` 同样会出现 `rt_mutex_setprio()` 把 Q 的 donor（即 P 自己）复制过来、P 带 DL 优先级但 SCHED_OTHER policy 且无 donor 而不入队，直到 CPU0 walk 恢复后 deboost Q 再 P 回 fair；v17 会在 changelog 说明。
- patch 03（睡眠中被 boost 的 throttled 任务）：按 Juri 建议，v17 不再在 `dl_task_timer()` 里 refill 睡眠任务，timer 只解除 throttle；下个 period 开始时 deadline 已过，wakeup 再按 donor（仍 boost）或自身参数开启新 period。
- patch 09：message 将补充「保留到 kept deadline 与新参数给出的下一 period，不再更长」的限制说明。
- patch 15：sysrq-n 路径竞态无影响（离类任务不会改带宽，`sched_dl_overflow()` 不记录；KCSAN 也不报，`kernel/sched/Makefile` `KCSAN_SANITIZE := n`），v17 保持。
- patch 12/13/16/22/23/41/52/54 等：多为已知限制或按既有语义保持；KCSAN 在 sched 目录不报告/读取为 plain read 等说明。
- patch 20（selftest）：v17 将从任务开始到 offline 结束计时，超过 90ms 则跳过，避免未测试 rebuild 就通过。
- patch 29（selftest）：`rebuilder()` 将在 EBUSY 时 exit 2 并让用例失败，其它错误仍 skip。
- patch 30：v17 在该情形取 default root domain 的活动 CPU，避免仅允许 boot-isolated CPU 的任务拿到空 mask 触发 `BUG_ON()`（后续 patch 已移除 `BUG_ON()`）。
- patch 31：rebuild walk 将改测 `p->is_blocked` 取代 `task_is_blocked()`。
- patch 35：将按 `select_fallback_rq()` 的方式给出 mask（cgroup v2 用 `top_cpuset.cpus_allowed`，否则 `task_cpu_fallback_mask()`），避免 cgroup rebind 时读到不一致。
- patch 36：`dl_cpu_last_of_task()` 与 `dl_task_keeps_root_domain()` 将改测 `p->dl.dl_bw` 取代 policy；`dl_task_bw_span()` 在 pi_lock 下测 class。
- patch 18（selftest）：`asleep()` 与 `proc_state_of()` 将额外读取 `/proc/<pid>/wchan`，只在内核给出（任务已 off rq）时才认为 asleep。
- patch 58：下一个版本会补上 `97e1c7d467d0` 的 tag。

## 版本演进与当前进展
*current_version: v16（2026-12-16 发出、2026-12-17 入缓存，58 补丁；v16 cover msgid 未在今日缓存中获取到）*。

- 第一系列（17 补丁：14 修复 + 1 sched_debug + 2 selftests）已于 2026-12-07 全部合入 `tip/sched/core`。
- 第二系列：v8（`sched-20261120-001`）→ v9 → v10 → v12 → v13（36 补丁，Juri 给 patch 1–4 R-b）→ v14（36 补丁，sashiko 报 51 项）→ v15（58 补丁，<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>）→ **v16（58 补丁，今日缓存含 28 封 Mathieu 对 sashiko 回复 + Peter Zijlstra 一句认可）**。
- 2026-12-17（今天）：sashiko 对 v16 的 28 个补丁再次逐项复审，Mathieu 当日逐封回应并说明 v17 将做的改动（见技术方案）；Peter Zijlstra 回复「quick read through those patches mentioned and the changes discussed for v17 seem reasonably」；Juri 此前提出的意见（如 patch 03 不 refill、保留/回退限制）在回复中被明确采纳。**今日无 v17 正式邮件**。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：今日回复（`<20261217154129.GX2668804@noisy.programming.kicks-ass.net>`）表示快速读过所指补丁与 v17 讨论的改动「seem reasonably」，为 v17 推进释放正面信号；此前 cover 向他提出的 patch 12 全局锁、patch 13 遍历 task list 1.2ms 开销等问题本日没有新的逐项拍板。
- **Juri Lelli（sched/deadline 维护者）**：今日未直接发信，但 Mathieu 多条回复明确「as Juri suggested」/「reply to this on v15 still holds」——例如 patch 03 按 Juri 意见在 v17 改为 timer 只解除 throttle；patch 12 全局锁与 Known limits 仍按 cover 中对 Juri 的提问等待裁决；patch 30/35/38 等行为问题仍列 Known limits。
- **sashiko-bot（自动 review）**：对 v16 多个补丁再次提出竞态/限制问题；Mathieu 逐条承认或论证，多数归入 Known limits，部分明确 v17 修改（见技术方案）。
- **Thomas Gleixner / Waiman Long / Ingo Molnar**：今日缓存未见新的直接回复；cover 中对 Waiman 的 cpuset 问题、对 Ingo 的 stable+noautosel 分组问题仍待答复。
- 无 NAK；主要未决点从「能否推进」转为「v17 如何把 sashiko/Juri 的修正落成补丁」以及「哪些 Known limits 可接受」。

## 合入评估
*likelihood=high*。第一系列已合入，第二系列 v16 为 58 补丁并在今日得到 Peter Zijlstra「reasonably」的正面快速评估，Mathieu 也明确了 v17 的具体修改；主要风险仍是补丁体量与多处 Known limits（rebuild 期间 root domain 计数窗口、selftest 假设默认限制等）。*blocking_issues*：v17 需落地今日承诺的改动（patches 02/03/09/18/20/29/30/31/35/36/58 等）；Peter 对 global lock（patch 12）与 task-list walk 1.2ms 的最终取舍、Juri 对若干设计问题的答复、Waiman 的 cpuset 问题、Ingo 的 stable 分组与 >100 行 Cc stable 规则仍需收敛；v16 cover 未在今日缓存，无法核对是否含 sched_ext 下 selftest skip 等细节更新。*next_action*：作者发出 v17 并附逐项 changelog；维护者（Peter/Juri）就剩余设计问题给出结论后走 sched/core 合入。

## 效果评估
- **v15/v16 cover**：159 个测试用例在 40 个 4–10 vCPU QEMU guests 全部通过；在 `tip/sched/core` 上重建会计循环约 46% 的 fair server debugfs 写入以 EBUSY 失败（patches 10/58 修复）。
- **今日回复补数据/论证**：
  - patch 52/12/31/30 等：说明 rebuild 与 move 窗口（任务运行 root domain 与计数 root domain 不一致直至 wakeup/move/rebuild；只允许 boot-isolated CPU 的任务在 default root domain 下的空 mask 问题）。
  - patch 33：非 DL 任务增加一次调用、一次 acquire load（x86 为普通 load）读极少写入的 cache line。
  - patch 49/56：无 HRTICK_DL 或低于全速时 selftest 可能失败/跳过，已列入 Known limits。
  - patch 02：读到 tip 上同样的 donor 行为，说明并非新回归。
- 本日无新的 benchmark 数据，属正确性与稳定性的代码路径论证。

## 我可以参与的点
- **testing**：在 QEMU 及裸机（多 root domain、cpuset partition、isolcpus=domain、CPU hotplug、不等容量 CPU、cgroup v1/v2 cpusets）复跑 `deadline_bw_test`/`deadline_switch_test`，特别验证 Known limits（patch 12/30/31/35 窗口与 patch 48 参数变更）是否可构造失败。
- **review**：审阅 v17 承诺的改动（patch 02/03/09 的 message 与代码、patch 31 的 `p->is_blocked`、patch 36 的 `p->dl.dl_bw`、patch 35 的 `select_fallback_rq()` mask 逻辑），以及 patch 12 global lock 是否满足 Peter 的可接受性。
- **discussion**：在列表中整理 v16 sashiko 提出的多项 Known limits 与补丁 48 `mul_u64_u64_div_u64()` 溢出问题的当前状态，帮助维护者收敛哪些必须在主线上修复、哪些可留 follow-up。

## 参考链接
- v16 cover: 未获取到（今日缓存仅含逐补丁回复，cover msgid 未获取到）
- v16 patch 02/58（今日被回复的 v16 补丁）: https://lore.kernel.org/all/20261216222630.904622-2-mathieu.desnoyers@efficios.com/
- v16 patch 03/58 回复（不 refill）: https://lore.kernel.org/all/20261216222630.904622-3-mathieu.desnoyers@efficios.com/
- v16 patch 31/58 回复（p->is_blocked）: https://lore.kernel.org/all/20261216222630.904622-17-mathieu.desnoyers@efficios.com/
- v16 patch 36/58 回复（p->dl.dl_bw）: https://lore.kernel.org/all/20261216222630.904622-22-mathieu.desnoyers@efficios.com/
- v16 patch 58/58 回复（补 tag）: https://lore.kernel.org/all/20261216222630.904622-34-mathieu.desnoyers@efficios.com/
- Peter Zijlstra 回复（今日）: https://lore.kernel.org/all/20261217154129.GX2668804@noisy.programming.kicks-ass.net/
- v15 cover（前文）: https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
- v15 patch 02/58: https://lore.kernel.org/all/20261216222630.904622-2-mathieu.desnoyers@efficios.com/
- tip-bot commit（第一系列已合入 tip/sched/core）: 未获取到具体 commit hash
- stable backport: 未获取到
