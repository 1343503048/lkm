---
id: sched-20261215-001
date: '2026-12-15'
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
    v14 补丁；patch 15 取代 Juri 被移除的 fix 1/4；159 测试全绿
  review_outcome: sashiko 对 29 个补丁发 29 封复审，报 1 High（patch 48 mul_u64_u64_div_u64 溢出）+
    数十 Medium/Low；cover 向 Juri/Peter/Ingo/Waiman 提 20+ 问题，本日无人类回复
- version: v16
  msgid: <cover.1797258819.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-15'
  summary: 58 补丁；本日缓存仅收到回复（cover/补丁正文不在缓存），无法确认 v15->v16 具体改动；patch 02 为 dl_set_donor()
    持 donor 引用与更窄 fallback
  review_outcome: Juri 给 patch 02/58 Reviewed-by（仅注释 nit）；sashiko 对 17 个补丁（26/29/30/31/32/33/35/36/39/41/48/49/52/53/54/56/58）报
    1 High + 46 Medium + 27 Low；无作者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - patch 48 High：dl_setattr_place() far-future deadline 令 wakeup 溢出（另有 7 条 Medium
    同补丁）
  - patch 30/31/32/33/35/36/54 的 root domain 记账重建与 CPU offline/cpuset 竞态 Medium（含
    patch 30 dl_add_task_root_domain() CPU offline BUG_ON）
  - patch 26 sched_setaffinity() 等 cpuset 相关 3 Medium
  - selftests patch 29/39/49/56 多项 Medium/Low 健壮性问题
  - v15 cover 向 Peter/Ingo/Waiman 的 20+ 问题无答复；Ingo stable 回合策略未定
  - 本日缓存缺 v16 cover 与补丁正文，无法确认 v15->v16 改动
  - 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups
  next_action: Mathieu 逐条答复 sashiko 对 v16 的发现（优先 patch 48 High 与各 Medium），收集 Juri/Peter/Ingo/Waiman
    答复，发 v17 或取得足够 Reviewed-by 后交 Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 sashiko 对 v16 patch 48 的 High/Medium 与 patch 26/32/33/35/36 的 PI-boosted/former-DL
    路径可达性
- kind: review
  description: 审阅 root domain 重建组（patch 30-36/52-54）的 TOCTOU、balance_push fallback、dying
    任务误计等竞态
- kind: testing
  description: 不等容量 CPU 复跑 deadline_bw_test；补测 cgroup v1 cpusets 与 threaded cgroups；复测
    rebuild walk 在 10000 线程/64-vCPU 与 suspend 的耗时
- kind: discussion
  description: 回应 Ingo 的 stable 策略问题，归类 >100 行补丁的最小可回退组合与依赖顺序
generated_at: '2026-12-15T23:59:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>：第一系列 17 补丁已全部由 tip-bot2 合入 `tip/sched/core`（14 修复 + 1 sched_debug + 2 selftests，`deadline_bw_test` 47 用例、`deadline_switch_test` 5 用例）；第二系列仍在 review。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>：**v15 发出（58 补丁，42 个修复）**，基于已含第一系列的 `tip sched/core af472be82873`；相对 v14 新增 7 个补丁（1, 10, 11, 19, 27, 54 和 58）、把 7 个 v14 补丁拆小；Juri 点名的修复排最前；cover 向 Peter（review patch 1–3、评估 patch 12 全局锁与 patch 13 遍历 task list 的 1.2ms 开销）、Ingo（23 个 >100 行的 Cc stable patch 是否改 stable+noautosel）、Juri（五个已改动补丁上的 `Reviewed-by` 是否仍有效及 6 个设计问题）、Waiman（cpuset 7 个问题）提问；sashiko 对 v15 的 29 个补丁发 29 封复审，报 1 High（patch 48 `dl_setattr_place()` 中 `mul_u64_u64_div_u64()` 溢出）与数十 Medium/Low；本日缓存未见人类维护者回复。
- sched-20261215（今天）：**v16（58 补丁）已在列表上**（本日缓存仅收到 v16 的回复邮件，cover 与补丁正文不在缓存中）。**Juri Lelli 对 patch 02/58 给出 `Reviewed-by`**（仅一条非阻塞注释建议）；**sashiko-bot 对 patch 26/29/30/31/32/33/35/36/39/41/48/49/52/53/54/56/58 共 17 个补丁发出逐补丁复审，合计 74 项问题：1 High + 46 Medium + 27 Low**，其中 High 仍是 patch 48 `dl_setattr_place()` 的 far-future deadline 溢出 wakeup。本日无作者回复、无其他人类维护者表态。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a> 与 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：第一系列（地基修复 + sched_debug + 2 自测）已于 2026-12-07 全部合入 `tip/sched/core`，本系列是其余部分，v15 及当前的 v16 都直接基于已含第一系列的 `tip/sched/core`（`af472be82873`）。

v15 cover 陈述的问题域：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw`/`running_bw`/`extra_bw` 出错——root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；`SCHED_FLAG_RECLAIM` 任务 reclaim 过多或过少；schedutil 可能保持偏高的最低频率；其余 bug 让任务获得超过 reservation 的 runtime，deadline 任务因此错过截止期。patch 10 与 58 修 rebuild 期间 dl server 的准入（可能失败，或越过 root domain 容量；在 tip sched/core 上循环 rebuild 时约 46% 的 fair server debugfs 写入 EBUSY）。三个更严重后果是：① `isolcpus=domain` 且关闭 admission control 时，rebuild 会命中 `BUG_ON()`（patch 31，读码发现）；② 任务可能永不再运行（patch 3，读码发现）；③ rt_mutex owner 可把已退出任务保留为 deadline donor，KASAN 报 use-after-free（patches 1 和 2，在 VM 中复现）。另外 patches 5 和 9 修第一系列（`dbb46475fc1e`、`5582a6d907c9`）的回归。

今天（v16）的缓存只包含回复邮件：v16 的 cover 与补丁正文未在本日缓存中获取到，因此无法确认 v16 相对 v15 的具体改动；从回复可见 v16 仍在 review 同一批 58 补丁中的 patch 02、26、29–33、35、36、39、41、48、49、52–54、56、58，sashiko 的复审问题集中在 root domain 记账重建、cpuset/CPU offline 迁移、`dl_setattr_place()` 参数变更与 selftests 健壮性。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>、<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>、<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>）v15 为 58 补丁、42 个修复，分组覆盖：不依赖后续补丁的修复（1–10，含 rtmutex donor 链传递、deadline donor 引用持有、throttled 任务 boost 后补充、`__dl_add/sub()` 32 位截断、0-lag 从下一 period 起算等）、root domain 记账重建（11–20，含 departing bandwidth 跨 rebuild 保留、按 task list 重建记账、`sugov` kthread、recorded root domain、released dead task 等）、以及剩余修复与自测（21–58）。

本日从 v16 的回复中可确认的补丁与复审内容（补丁正文不在本日缓存，以下基于回复邮件）：

- **02/58 `sched/deadline: Hold a reference on the deadline donor of a boosted task`**：`dl_set_donor()` 用 `tryget_task_struct()` 持有 donor 引用（reply 中引用补丁说明：KASAN 报出的 UAF 是 P 在 `replenish_dl_entity()` 读取已退出 W 的 freed `task_struct`）；最多 8 次（`DL_DONOR_TRIES`）后走更窄的 fallback；旧 donor 在释放 rq lock 后再 put。Juri 认可「changes since v13」的三点变化（无 WARN、fallback 更窄、旧 donor 在 rq lock 释放后 put）。
- **26/58 `sched: Make sched_setaffinity() wait for a cpuset attach`**：sashiko 报 4 项（3 Medium + 1 Low），包括 policy 检查漏掉 PI-boosted DL 任务、`__sched_setaffinity()` 回滚在 deadline 任务上恢复陈旧 mask、`sched_setaffinity()` 在持有 `cpuset_mutex` 期间分配与阻塞等待、无锁 `READ_ONCE(p->policy)` 与未标记写竞争。
- **29/58 `selftests/sched: Test cpuset moves in deadline_bw_test`**：sashiko 报 8 项（1 Medium + 7 Low），包括 `move_vs_rebuild()` 把 `rebuilder()` 的 -EBUSY 当作 `KSFT_SKIP`、早退路径缺 0-lag 等待、`became_deadline()` 静默反转测试变体等。
- **30/58 `sched/deadline: Use HK_TYPE_DOMAIN_BOOT for the isolated CPUs of a rebuild`**：从 `HK_TYPE_DOMAIN` 切到 `HK_TYPE_DOMAIN_BOOT`，让 sched domain rebuild 只把 boot-isolated CPU 视为隔离；sashiko 报 2 项 Medium：`dl_add_task_root_domain()` 在 CPU offline 时 `BUG_ON` panic、`dl_get_task_effective_cpus()` 对 isolated kthread 误计。
- **31/58 `sched/deadline: Count a task in the root domain it runs in at a rebuild`**：sashiko 报 3 项（2 Medium + 1 Low）：`sched_dl_overflow()` 跳过对 rebuild-omitted 任务的准入、`dl_task_rebuild_cpu()` 无锁读 `task_is_blocked()` 的竞态、tasklist_lock 下扫描远端 `rq->rd`。
- **32/58 `sched/deadline: Move a task's bandwidth to the root domain it runs in`**：sashiko 报 7 项（6 Medium + 1 Low）：`dl_task_rebuild_cpu()` 忽略 blocked move 后的 `task_cpu()`、`dl_task_move_bw()` 与 `cpuset_can_attach()` reservation 竞态、`dl_task_bw_elsewhere()` 无锁读序与 cacheline bouncing、与 `sched_cpu_activate()` 的竞态、移动 PI-boosted 任务的 departed bw、`.bss` 中 dl_bw 全局变量伪共享等。
- **33/58 `sched/deadline: Keep a task in the root domain that counts its bandwidth`**：sashiko 报 7 项 Medium，包括 `__select_fallback_rq()` 检查 subset 而非 mask span、非 DL 任务也走无条件 `dl_task_bw_span()` 与屏障、`dl_task_offline_migration()` 留下全 offline cpus_mask 或忽略 `task_cpu_possible_mask()`、`cpumask_first_and_and()` 绕过 cpudl 与容量检查、读取 live `rd->span` 的竞态。
- **35/58 `sched/deadline: Refuse an offline that moves a task to another root domain`**：sashiko 报 9 项（8 Medium + 1 Low），包括 `cpuset_offline_moves_dl()` 漏掉 departed 与 boosted DL 任务、`dl_bw_deactivate()` 与并发准入的 TOCTOU、`dl_task_leaves_span()` 未建模 `balance_push()` fallback 与 rebuild 唤醒时 NULL span、在 raw pi_lock 下遍历 cgroup 等。
- **36/58 `sched/deadline: Add dl_task_keeps_root_domain()`**：sashiko 报 6 项（3 Medium + 3 Low），包括跳过 PI-boosted former-DL 任务、`dl_tasks_hold_bw()` 与 `sched_rt_handler()` 竞态、忽略 `task_cpu_possible_mask()`。
- **39/58 `selftests/sched: Test the root domain of a task in deadline_bw_test`**：6 项 Low（静默 KSFT_SKIP、`gives_back_case()` 检查 isolated CPU 而非 housekeeping、`spin_offline()` 90% runtime 在 2 isolcpus 上仅剩 1/2^20 余量等）。
- **41/58 `sched/deadline: Cancel the replenishment timer with the parameters`**：在 `task_non_contending()`/`inactive_task_timer()` 清 deadline 参数前取消 `dl_timer`；sashiko 报 1 项 Medium：`cancel_replenish_timer()` 跳过被重新 arm 的运行中 `dl_timer`。
- **48/58 `sched/deadline: Keep the debt of a task across a change of parameters`**：sashiko 报 9 项（**1 High** + 7 Medium + 1 Low）；High 为 `dl_setattr_place()` 产生的 far-future deadline 令 wakeup 溢出，其余含 `__setparam_dl()` overloaded dl_new_params 与 period 不符、`dl_setattr_period()` 解除 throttle 时缺 push/resched、`dl_setattr_place()` 对 unused job 强加 period floor、从 PI 修改后的 deadline 推导 release、`DL_SETATTR_WAIT_MAX` 长时间钉住已退出任务与 total_bw、departed constrained 任务重入被多 throttle 一个 period、boosted wakeup 未 replenish、zerolag 回绕丢 debt。
- **49/58 `selftests/sched: Test parameter changes in deadline_bw_test`**：4 项（1 Medium + 3 Low），Medium 为无 `HRTICK_DL` 时 sub-tick throttling margin 失败。
- **52/58 `sched/deadline: Count again a departed task that a boost brings back`**：`dl_task_undepart()` 在 root domain rebuild 于 departed 状态丢弃任务带宽后重计，并用 `dl_bw_skip_gen` 标记；sashiko 报 1 项 Medium：`dl_bw_gen` 与 `dl_bw_cpu` 缺 acquire/release 序。
- **53/58 `sched/deadline: Keep a reaped deadline task in a rebuild`**：`dl_task_unhash()` 把 reaped deadline 任务放进 departed 列表；sashiko 报 3 项（2 Medium + 1 Low）：`release_task()` 的 false sharing 与锁开销、所有 DL `__sched_setscheduler()` 持全局 tasklist_lock、`dl_task_undepart()` 读 `p->exit_state` 未标记数据竞争。
- **54/58 `sched/deadline: Count a task that departs as its CPU goes offline`**：在 `dl_bw_skip_gen` 标记 rebuild 期间离开的任务，让 `dl_clear_root_domains()` 在 task-list walk 会选的 CPU 上计数；sashiko 报 1 项 Medium：未 hash 任务在 `dl_clear_root_domains()` 中 dying 的竞态误计。
- **56/58 `selftests/sched: Test a deboost during a rebuild in deadline_bw_test`**：新增 `pi_deboost_during_rebuild` 用例；sashiko 报 2 项（1 Medium + 1 Low）：`spin_ns()` 未缩放破坏 `race_t()` 的 0-lag 假设、无界 dmax 在 `pi_deboost_during_rebuild()` 中锁住 stall。
- **58/58 `sched/debug: Keep a dl server write out of a root domain rebuild`**：debugfs 写 dl server 的 runtime/period 是准入操作，`dl_server_apply_params()` 与 root domain `total_bw` 比较，需与 rebuild 互斥；sashiko 仅报 1 项 Low（缺 `Fixes:` trailer）。

## 版本演进与当前进展

*current_version: v16（cover `<cover.1797258819.git.mathieu.desnoyers@efficios.com>`，2026-12-15；补丁正文与 cover 未在本日缓存中获取到）*。

- v13（2026-12-02，`<cover.1796146461.git.mathieu.desnoyers@efficios.com>`）：36 补丁，PI 部分拆出、Juri 点名的 1–5 排前；Juri 给 patch 1–4 `Reviewed-by`；sashiko 新报 12 项（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>）。
- v14（2026-12-03，`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`）：36 补丁；sashiko 对 12 个补丁报 51 项问题（1 High + 18 Medium + 32 Low），作者当日未回复（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>）。
- v15（2026-12-12，`<cover.1797008330.git.mathieu.desnoyers@efficios.com>`）：58 补丁/42 修复，基座切到已含 first 系列的 `tip sched/core af472be82873`；新增 7 个补丁、拆小 7 个 v14 补丁；patch 15 取代 Juri 被 Ingo 从 sched/urgent 移除的 fix 1/4；sashiko 对 29 个补丁发 29 封复审，报 1 High（patch 48 `mul_u64_u64_div_u64()` 溢出）+ 数十 Medium/Low；cover 向 Juri/Peter/Ingo/Waiman 提 20+ 问题，无人类回复（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>）。
- **v16（2026-12-15，今天）**：58 补丁；本日缓存收到 18 封回复——**Juri Lelli 对 patch 02/58 给出 `Reviewed-by`**（认可 v13 以来的改动：无 `DL_DONOR_TRIES` 后 WARN、更窄 fallback、旧 donor 在释放 rq lock 后 put；仅建议把 `dl_set_donor()` 注释放成「先大局后细节」的写法，非阻塞）；**sashiko 对 17 个补丁（26/29/30/31/32/33/35/36/39/41/48/49/52/53/54/56/58）发复审，报 1 High + 46 Medium + 27 Low**。无作者回复、无其他人类维护者回复，v16 相对 v15 的改动因缓存缺失无法确认。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：对 v16 patch 02/58 给出 `Reviewed-by: Juri Lelli <juri.lelli@redhat.com>`，确认 v13 以来的三点改动符合此前要求（不再在 `DL_DONOR_TRIES` 后 WARN、fallback 更窄、旧 donor 在 rq lock 释放后 put），仅提一条「not blocking」的注释可读性 nit，并给出建议的 `dl_set_donor()` 注释全文（从大局开始：prove donor 引用、pi_task->dl.pi_se 无锁读与重读、rq lock 保住 RCU grace period、中断关闭下最多尝试 `DL_DONOR_TRIES` 次、fallback 用 `pi_task` 本身等）。
- **sashiko-bot（AI 复审）**：对 v16 的 patch 26–58 中 17 个补丁报 74 项问题（1 High / 46 Medium / 27 Low）。**唯一 High 仍在 patch 48**：`dl_setattr_place()` 产生 far-future deadline 使 wakeup 溢出。Medium 集中在：PI-boosted/former-DL 任务在 policy 检查、fallback rq、root domain 归属中被漏掉或误移动（patch 26/33/35/36）；CPU offline / cpuset attach / rebuild 之间的竞态与 TOCTOU（patch 30/31/32/35/54）；`dl_setattr_place()` 参数变更与 debt/period/release 推导（patch 48）；selftests 的静默 skip 与 margin 不足（patch 29/49/56）。
- **争议与未解决点**：v15 cover 向 Peter（review patch 1–3、patch 12 全局锁与 patch 13 tasklist 遍历 1.2ms 成本）、Ingo（23 个 >100 行 Cc stable 补丁的回合策略）、Waiman（cpuset 7 个问题）提出的问题在本日缓存中仍无答复；v16 的 cover 未在本日缓存中，无法确认作者对这些问题的回应。
- 无 NAK。

## 合入评估

*likelihood=high*。方向此前无异议，第一系列 17 补丁已经由 tip-bot2 合入 `tip/sched/core`（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>），v16 又拿到 Juri 对 patch 02/58 的 `Reviewed-by`；但系列体量大（58 补丁/42 修复）且 sashiko 在 v16 仍报出 1 High + 46 Medium + 27 Low，尚未见作者逐条回复。

*blocking_issues*：① patch 48 High：`dl_setattr_place()` 的 far-future deadline 溢出 wakeup，另有 7 条 Medium 同补丁；② patch 32/33/35/36/30/31/54 的 root domain 记账重建与 CPU offline/cpuset 竞态 Medium（含 patch 30 `dl_add_task_root_domain()` CPU offline `BUG_ON` panic）；③ patch 26 `sched_setaffinity()` 等 cpuset 相关补救；④ selftests（patch 29/39/49/56）多项 Medium/Low 健壮性问题；⑤ v15 cover 向 Peter/Ingo/Waiman 的 20+ 问题无答复，Ingo 的 stable 回合策略未定；⑥ 本日缓存缺 v16 cover 与补丁正文，无法确认 v15→v16 的改动与是否修复 v15 已有问题；⑦ 未测不等容量 CPU、cgroup v1 cpusets、threaded cgroups。*next_action*：Mathieu 逐条答复 sashiko 对 v16 的发现（优先 patch 48 High 与各补丁 Medium），收集 Juri/Peter/Ingo/Waiman 的答复，补齐 v16 相对 v15 的 changelog 审查，发 v17 或取得足够 `Reviewed-by` 后交 Ingo 收取。

## 效果评估

本日缓存未提供新的 benchmark 或测试结果；沿用的 v15 cover 数据为 **159 个测试用例在 40 个 4–10 vCPU QEMU guests 全部通过**，以及在 `tip sched/core` 上重建会计循环中约 **46% 的 fair server debugfs 写入以 EBUSY 失败**（patches 10/58 修复）。v16 的回复邮件未附新测试数字，因此这些仍是 v15 时点的数据。

## 我可以参与的点

- **review**：优先核对 sashiko 对 v16 patch 48 报出的 High（far-future deadline 溢出 wakeup）与 7 条 Medium，以及 patch 26/32/33/35/36 中「PI-boosted / former-DL 任务」路径是否在代码上真实可达，给出可复现的调用链或反证。
- **review**：审阅 root domain 记账重建组（patch 30–36、52–54）的竞态点——`dl_bw_deactivate()` 与并发准入的 TOCTOU、`dl_task_leaves_span()` 的 `balance_push()` fallback、`dl_clear_root_domains()` 中 dying 任务误计——这些是高价值且尚无维护者表态的 Medium。
- **testing**：在不等容量 CPU（big.LITTLE）上复跑 `deadline_bw_test`；补测 cgroup v1 cpusets 与 threaded cgroups；在 10000 线程/64-vCPU 与 suspend 场景复测 rebuild walk 耗时（回应 v15 cover 提到的 1.2ms 成本问题）。
- **discussion**：在列表回应 Ingo 的 stable 回合策略问题（23 个 >100 行补丁的最小可回退组合与依赖顺序），并追认 v16 cover 是否已包含对 Peter/Waiman 问题的答复。

## 参考链接

- v16 cover: https://lore.kernel.org/all/cover.1797258819.git.mathieu.desnoyers@efficios.com/
- v16 patch 02/58 与 Juri 的 Reviewed-by: https://lore.kernel.org/all/ayFRhPKS_LTS0dRm@jlelli-thinkpadt14gen4.remote.csb/
- v16 patch 48/58 sashiko 复审（High）: https://lore.kernel.org/all/sashiko-outbox-269145@kernel.org/
- v16 patch 26/58 sashiko 复审: https://lore.kernel.org/all/sashiko-outbox-268963@kernel.org/
- v15 cover（旧）: https://lore.kernel.org/all/cover.1797008330.git.mathieu.desnoyers@efficios.com/
- v13 cover（旧）: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- v14 cover（旧）: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- tip-bot commit / stable backport: 未获取到
