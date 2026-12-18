---
id: sched-20261208-006
date: '2026-12-08'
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
- Peter Zijlstra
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
  summary: 39 补丁（+13009/-530）：新增 patch 5/6/7，patch 8 按 Juri 方案重写；Sashiko 两轮复审共 66
    项，12-05 暴露 stale donor/WARN 问题
  review_outcome: 12-08 Mathieu 17 封回帖逐条确认 Sashiko 发现并给出 v15 修订（dl_release_params/switched_from_dl
    顺序、READ_ONCE/WRITE_ONCE、移除 list、dl_task_unhash 快读、自测加固、known limits）；v15 尚未发出
upstream_commit: null
fixes_commit: 2279f540ea7d
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v15 尚未提交（需落地 17 个补丁的 Sashiko 修订、删 WARN 与 rtmutex donor 链方案）
  - stale donor / top waiter 无参数 fallback 致 owner deadline=now 与错过截止期，v14 与删 WARN
    均不能修
  - 若干 known limit（关抢占遍历、关中断 clear、0-lag 后 runtime 丢失、PI 排序、task_woken_dl 窗口）需维护者接受
  - Juri 后续复审与 Peter 对 patch 1/2 的 review 未获取到
  next_action: Mathieu 发出 v15（补齐修复、新增 rtmutex 链补丁、更新 cover/Fixes/注释）并删 WARN；Juri 复审；Ingo/Peter
    收取
contribution_opportunities:
- kind: testing
  description: 复跑 patch 1 的 PI futex 链场景量化 v15 的 deadline miss，测量 rebuild 遍历与关中断 clear
    的耗时
- kind: testing
  description: 在 cgroup v1/v2、sched_ext server、不等容量 CPU、isolcpus=domain、PREEMPT_RT
    开关下复跑 v15 的 deadline_bw_test/deadline_switch_test
- kind: review
  description: 审 dl_task_unhash 无锁快读与 tasklist_lock 协议、dl_clear_root_domains 关中断边界与
    switched_from_dl 先测 dl_runtime 的影响
- kind: discussion
  description: 对 v15 cover 的 known limit 列表与 stale donor/无参数 replenish 修复方案表态
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 17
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
- sched-20261203-001
- sched-20261204-001
- sched-20261205-005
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
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>：第二系列（33 补丁，v7 其余部分）一天内发出 v8 与 v9；v9 修正 Sashiko 对 v8 的复审发现并新增 4 个自测用例，本系列单独修 26 个 SCHED_DEADLINE bug（含 1 个可打死内核、2 个 rtmutex donor 的 UAF）。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：v10 发出（40 补丁，+11432/-531），覆盖 Sashiko 对 v9 的复审，新增 6 个修复与 14 个自测（累计修 32 个 bug）；Sashiko 对 patch 35/38 报新发现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回复 Sashiko 对 v10 的逐补丁复审（patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40），列出 v11 修复点与新增用例，若干问题标为 known limit。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>：v12 发出（43 补丁），同日 Mathieu 回复 Sashiko 对 v11 的 13 条意见并列出 v12 改动；v12 patch 01 又被报 2 个 Medium。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>：Sashiko 对 v12 的 10 个补丁提出 19 项问题（17 Medium + 2 Low），落在 boost 状态机、departed constrained task timer/带宽释放、blocked/requeued 任务 period/deadline 初始化与自测边界。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：v13 发出（36 补丁，+12478/-539）：按 Juri 要求把大部分 priority inheritance 改动拆到独立后续系列；新增 patch 31–35 修 rebuild 期间离开/死亡任务带宽计数；Juri 给 patch 1–4 `Reviewed-by`、对 patch 5 给替代设计；Sashiko 对 v13 9 个补丁报 12 项。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261203-001</a>：Juri 与 Mathieu 就 v13 patch 5 简化方案达成一致（0-lag 释放仅清 runtime、保留 constrained deadline，去掉 `dl_inactive_pending` 与 timer 重启）；同日 Mathieu 发出 v14（39 补丁，+13009/-530），落实 Juri 全部要求（新增 patch 5/6/7、patch 8 按 Juri 方案重写，patch 1/3 保留 R-b）；Sashiko 对 v14 patch 01/02/08/09/10 报 15 项（含 patch 08 一项 High）。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a>：Sashiko 对 v14 的 12 个补丁（patch 12/13/14/16/26/28/31/33/35/36/37/38）报 51 项（1 High + 18 Medium + 32 Low），其中 patch 36 报 `release_task()` 无条件 `task_rq_lock()` 的 High；作者与 Juri 当日未回帖。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-005-sched-deadline-hold-a-reference-on-the-deadline-donor-of-a-b.html">sched-20261205-005</a>：v14 patch 01/39 线程中，Peter Zijlstra 质疑 `WARN_ON_ONCE()` 可被正确写者构造触发，Mathieu 承认并计划删 WARN；Sebastian Andrzej Siewior 提醒持 rq lock printk 危险；Mathieu 用单 CPU 复现揭示 stale donor 使 owner 得到 `deadline=now`、无 runtime，3 个 deadline 任务中 2 个错过截止期，且 v14 与删 WARN 均不能修。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-006-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261208-006</a>（今天）：**Mathieu 连发 17 封回帖（06:08），逐条答复 Sashiko 对 v14 的全量复审意见（patch 01/02/08/09/10/12/13/14/16/26/28/31/33/35/36/37/38），全部确认「Yes」并列入 v15 计划**。核心修改包括：`dl_release_params()` 在 `dl_runtime == 0` 时提前返回、`switched_from_dl()` 在 `task_non_contending()` 前先测 `dl_runtime`、新增自测 `reenter_yielded_in_gap`（VM 中 20/20 复现）；用 `READ_ONCE()/WRITE_ONCE()` 修 `dl_bw` 数据竞争；移除不再被读取的 departed task list 并把 `dl_add_task_root_domain()`/`dl_clear_root_domain()`/`dl_clear_root_domains()` 改成 static；`dl_task_unhash()` 无锁快读 `dl_bw`；`dl_task_depart()` 覆盖 clear 遗漏的在列任务；patch 02 的 `Fixes:` 改指 `6713c3aa7f63`；patch 37 的 check 仅在 `CONFIG_PROVE_LOCKING` 下运行；patch 01 将新增「rtmutex: Pass a deadline donor change down the chain」并在释放 rq lock 后再 put 旧 donor；多处自测加固（状态检查、skip 条件、重试、缓冲区边界、父进程关闭 ack[1] 等）。同时新增/明确若干 known limit：rebuild 遍历期间关抢占（64-vCPU guest、10000 线程时遍历 0.7–1.2 ms）、`dl_clear_root_domains()` 持锁关中断、PI 任务在首个 period 前的 deadline 排序、departed task 在 0-lag 后返回丢失一段 runtime 等。Spin 模型（2 root domain/3 CPU）在撤销 v15 修复时能找到 patch 36 的三个竞态、加入修复后一个也找不到。本日无新版本补丁发出，v15 尚未提交。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-005-sched-deadline-hold-a-reference-on-the-deadline-donor-of-a-b.html">sched-20261205-005</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分：地基修复已成独立 first 系列（现已合入 `tip/sched/core`），本系列是其余部分，覆盖 root domain 重建/迁移带宽归属、cpuset 附着同步、partition/isolcpus=domain 语义、rtmutex 链 donor 生命周期、deadline boost 记账与参数变更。v13 定位了大量带宽记账 bug（3 个严重后果：rebuild 触发 `BUG_ON()`、owner 保留已退出任务作 donor 导致 refill 读已释放内存、任务可能永不运行）；v14 按 Juri 对 v13 patch 5 的评审拆出 patch 5–8 并扩到 39 补丁。

本日的增量是 v14 的两轮 Sashiko 复审（12-03 对 patch 01/02/08/09/10 的 15 项、12-04 对 patch 12/13/14/16/26/28/31/33/35/36/37/38 的 51 项）的作者答复。仍悬而未决的前日问题包括：patch 01 的 `WARN_ON_ONCE()` 可被正确写者触发（Peter 质疑、作者计划删 WARN）、持 rq lock printk 风险（Sebastian）、以及 stale donor / top waiter 无参数 fallback 导致 owner `deadline=now` 与 deadline miss（作者确认 v14 与删 WARN 都不能修）。今天作者对 Sashiko 的 51+15 项发现逐条确认并给出 v15 修订方案，同时承认若干无法彻底消除的窗口并拟在 cover 中列为 known limit。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261203-001</a> / <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261204-001</a> / <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-005-sched-deadline-hold-a-reference-on-the-deadline-donor-of-a-b.html">sched-20261205-005</a>）v14 为 39 补丁系列，叠在已合入的 first 系列之上，按主题包含：root domain 重建/迁移期间的 departed task 带宽记账（`dl_departed_lock`、`dl_bw`/`dl_bw_gen`/`dl_bw_skip_gen`、`dl_add_task_root_domain()`、`dl_clear_root_domain()` 等）、cpuset attach 重建同步、deadline boost/PI donor 引用与变更、参数变更（`dl_release_params()`/`__dl_clear_params()`/`switched_from_dl()`/`switched_to_dl()`）、deadline 0-lag 与 period 记录、以及自测 `deadline_bw_test`（47 用例，v14 扩展了 rebuild/hotplug/PI/参数变更用例）与 `deadline_switch_test`（5 用例）。

**今天给出的 v15 修订方案（按 Sashiko 指出的问题归类）**：

- **dl_release_params() 与 switched_from_dl() 的重复释放/残留 deadline**（patch 08/12/28/31）：`dl_release_params()` 在 `dl_runtime == 0` 时直接返回（任务已被释放）；`switched_from_dl()` 在调用 `task_non_contending()` 之前先测试 `dl_runtime`，识别「被 boost 进 class 但无自身参数」的任务；`sched_yield()` 结束的 throttled 任务在 0-lag 后离开、period 前回来会立即开新 period 的问题由新 selftest 用例 `reenter_yielded_in_gap` 覆盖（VM 20/20 复现）。
- **dl_bw 的数据竞争与 departed task list**（patch 09/10/36）：`dl_bw` 的读改用 `READ_ONCE()`、`__dl_clear_params()` 用 `WRITE_ONCE()`；v15 删除不再被读取的 departed task list，并把 `dl_add_task_root_domain()`、`dl_clear_root_domain()`、`dl_clear_root_domains()` 改为 static；把 `dl_locked` 重命名并更新注释；`dl_departed_lock` 只在改变记账的事件（boost 带回 departed task、departure、exit、0-lag 释放、admission）上获取，admission 仅对仍计入旧带宽的任务获取；enqueue/dequeue 不取。
- **departed task 在 rebuild / clear 中的竞态**（patch 10/12/36）：v15 在 `dl_task_unhash()` 无锁快读 `dl_bw`、为 0 即返回；`__sched_setscheduler()` 在接纳 deadline 任务时持有 `tasklist_lock` 读锁，`exit_notify()` 在 `release_task()` 前于写锁下设置 `exit_state`，因此接纳与 reap 不会与 0 读数交错；clear 对仍在 class 的任务按「walk 会选的 CPU」计数（不按 recorded CPU）；`dl_task_depart()` 补计当前 rebuild 遗漏的在列任务；作者给出 Spin 模型（2 root domain/3 CPU）在撤销 v15 三个修复时分别找到三个竞态、加入修复后零发现。
- **rebuild 遍历的锁/中断/抢占开销**（patch 09/10）：v15 在 cover 中明确 known limit——无 PREEMPT_RT 时遍历期间关抢占（64-vCPU guest、10000 线程实测 0.7–1.2 ms）；v7.4-rc2 用 `css_task_iter` 可按任务被抢占；`dl_clear_root_domains()` 在一次持锁、关中断下清空所有 root domain（另一 partition 的任务离开/死亡/admission 需等待整个 clear）。
- **patch 01 donor 生命周期与前置依赖**（patch 01）：`dl_replace_donor()` 的递归 rq lock 仅在 Tiny RCU（单 CPU、无抢占）且无 `CONFIG_RCU_DEFER`、中断落在 idle CPU、exited donor 最后引用在该中断释放时可能发生（单 CPU spinlock 不会真挂，只会 lockdep/DEBUG_SPINLOCK 报告）；v15 新增「rtmutex: Pass a deadline donor change down the chain」使 donor 变更沿链传到所有 owner，并让调用者在释放 rq lock 后再 put 旧 donor。
- **patch 02 的 Fixes 更正**：v15 把 `Fixes:` 指向 `6713c3aa7f63`（"sched: Remove superfluous resetting of the p->dl_throttled flag"），不再把 `dl_task_timer()` 忽略 boosted task 归功于 `feff2e65efd8`（该检查来自 `aee38ea95419`）。
- **自测与 warning 加固**（patch 13/14/16/26/28/31/33/35/36/37/38）：patch 13 在 kill 前先把任务切 SCHED_OTHER、main 清除 stale cg_p/cg_q、按最高 online CPU 分配 per-CPU 数组并在 P 不允许时 skip；patch 14/26 的 probe 错误改为失败、restore 每 period 重试至多 1s、`bw_of()` 统一、`task_from()` 检查任务迁移、父进程关 `ack[1]`、缓冲区边界与 `cpu < 0` 检查、容量不足则 skip；patch 33 先检查 `err`、拒绝时清 TID、-EBUSY 保持 failure 并注释、`params_swap_overload()` 同样失败、PI mutex 不可用则 skip、`rr_t()` 仅在 T 为 deadline 时记录、无 sched/debug 时 sleep 2s、四个等待合并为一个最多 10s；patch 35 对 `dl_fault_bw` 等普通 store 用 `WRITE_ONCE()`；patch 36 补充上述三竞态的 Spin 模型验证；patch 37 的「runqueue 保留 task 带宽」warning 仅在 `CONFIG_PROVE_LOCKING` 下检查，消息点名 `dl_release_params()`；patch 38 在 `set_deadline()` 后设 `w_tid`、必要时 skip、每轮 dmax 更新为本次写入时间、统计并打印检查轮数、W 已超时或读结束晚于最早 0-lag 的轮次 skip、让 R 跑在低编号 CPU。
- **保留的 known limit**：patch 08 之后，任务在 0-lag 后返回可能丢一段 runtime（最多一个 period，作者称 errs on the safe side）；被 boost 且带回的 departed task 在首次运行前按保留 deadline 排队；PI 下 donor deadline 更早时排序仍可能不准；patch 09 中 departed task 的 extra_bw 在 0-lag 前仍可能被 GRUB 看到并可被 RECLAIM 任务 reclaim 到最大；patch 35 的 `task_woken_dl()` 与 walk 交错窗口在 v15 仍存在，作者将在 cover 询问是否可接受。

## 版本演进与当前进展

*current_version: v14（2026-12-03，`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，39 补丁）*。

- 2026-11-21 → 2026-11-28：v10（40 补丁）→ v12（43 补丁）；Sashiko 多轮逐补丁复审，作者逐条回复。
- 2026-12-02：v13（36 补丁），Juri 给 patch 1–4 `Reviewed-by`；Sashiko 报 12 项。
- 2026-12-03：v14 发出（39 补丁），落实 Juri 对 patch 5 的简化与拆补丁要求；Sashiko 对 patch 01/02/08/09/10 报 15 项（patch 08 一项 High）。
- 2026-12-04：Sashiko 对 v14 的 12 个补丁报 51 项（1 High + 18 Medium + 32 Low），含 patch 36 `release_task()` 无条件 `task_rq_lock()`。
- 2026-12-05：patch 01/39 线程暴露 WARN 可构造、stale donor 致 deadline miss、Sashiko 递归锁；作者指出 v14 与删 WARN 均不能修 stale donor 问题。
- **2026-12-08（今天）**：Mathieu 连发 17 封回帖逐条答复 Sashiko 对 v14 全部相关补丁的复审，全部确认并给出 v15 修订计划（见上），新增 Spin 模型与测试数据；**v15 尚未发出，仍为 v14**。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：前期对 v13 的 patch 1–4 给 `Reviewed-by`（v14 patch 1 等保留）；对 v13 patch 5 的简化方案被 v14 采纳；12-03 后表示会在 14 号之后回来复审 v14。本日缓存未见 Juri 新回复。
- **Peter Zijlstra（sched 维护者）**：前期在 patch 01/39 线程质疑 `WARN_ON_ONCE()` 可被正确写者构造触发并指出 stale donor/top waiter 无参数导致 deadline miss（v14 无法修）；本日无新回复，待 v15 的 rtmutex 链修复与删 WARN 方案提交后复核。
- **Sebastian Andrzej Siewior（RT 维护者）**：前期提醒持 rq lock 的 printk 在非 nbcon console 下危险；本日无新回复。
- **Sashiko（AI review bot，非维护者）**：本轮 v14 复审共报 15 + 51 项问题；今天作者对 patch 01/02/08/09/10/12/13/14/16/26/28/31/33/35/36/37/38 逐条确认「Yes」并列出 v15 修复（`dl_release_params()`/`switched_from_dl()` 顺序、`READ_ONCE/WRITE_ONCE`、list 移除、`dl_task_unhash()` 快读、clear/depart 计数、`dl_locked` 重命名、自测加固、warning 限 `CONFIG_PROVE_LOCKING` 等）；patch 10 中「departed task list 不再被读取」被作者确认可用于简化实现；patch 36 的三竞态由 Spin 模型验证。
- **Mathieu Desnoyers（作者）**：承认并接受几乎全部 Sashiko 发现；对若干固有窗口选择保留并拟在 cover 列为 known limit（rebuild 遍历关抢占、`dl_clear_root_domains()` 关中断清空、0-lag 后返回丢失 period 内 runtime、PI 排序与 departed task extra_bw 窗口、`task_woken_dl()` 与 walk 交错窗口）。
- 未决点：v15 尚未提交；前日 patch 01 的删 WARN 与 rtmutex 链方案、stale donor/deadline miss 修复需在 v15 中体现；Juri 的后续复审与 Peter 对 patch 1/2 的 review 未获取到。

## 合入评估

*likelihood=medium*。v14 已有 Juri 对部分补丁的 R-b，且今天作者对 Sashiko 两轮共 66 项（15 + 51）发现逐条确认并给出具体 v15 修订（含 Spin 模型验证与测试复现数据），方向在收敛；但 v15 未发出，前日暴露的 stale donor/无参数 replenish 导致 deadline miss（作者明确 v14 与删 WARN 均不能修）、WARN 可触发/持锁 printk、部分 known limit 仍待解决或确认，且 Juri 需 14 号后复审、Peter 尚未 review patch 1/2。*blocking_issues*：① v15 尚未提交（需落地 Sashiko 的 66 项修复与删 WARN/rtmutex donor 链方案）；② stale donor / top waiter 无参数 fallback 导致 owner `deadline=now` 与错过截止期的根因修复未验证；③ 若干 known limit（关抢占遍历、关中断 clear、PI 排序与 0-lag 后 runtime 丢失、`task_woken_dl()` 窗口）需维护者接受；④ Juri 复审与 Peter 对 PI 补丁的 review 未获取到；⑤ patch 1 的递归 rq lock 风险在 Tiny RCU 极窄窗口仍未完全消除（v15 减少触发概率）。*next_action*：Mathieu 整理并发出 v15（补齐 17 个补丁的修复、新增 rtmutex 链补丁、更新 cover 的 known limit 列表与 Fixes/注释）；Juri 在可用窗口复审；Ingo/Peter 收取。

## 效果评估

- **Sashiko/模型/测试数据（今天）**：`reenter_yielded_in_gap` 新用例在 VM 中 20/20 复现旧问题（`sched_yield()` 结束的 throttled 任务在 0-lag 后离开并在新 period 前返回时立即获新 period）；Spin 模型（2 root domain、3 CPU、1–2 任务）在撤销 v15 三个修复时找到 patch 36 的全部三个竞态，加入后零发现（模型未检查「记录在错误 root domain」一项，作者称靠读码检查）；64-vCPU guest、10000 线程时 rebuild 遍历耗时 0.7–1.2 ms（无 `PREEMPT_RT` 时关抢占）；`task_woken_dl()` 与 walk 的交错窗口未能量化，作者将在 v15 cover 询问是否接受；Tiny RCU 递归锁窗口需要单 CPU、无抢占、无 `CONFIG_RCU_DEFER`、idle 中断、exited donor 最后引用在该中断释放五个条件，结果只是 lockdep/DEBUG_SPINLOCK 报告而非挂死。
- **前期数据（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261203-001</a> / 12-04-001 / 12-05-005）**：v14 自测 153 用例通过；patch 1 单 CPU 复现中 3 个 deadline job 有 2 个错过截止期（对照组 0 个）；若干测试在 v7.4-rc2/VM 上 20/20 或 8/8 复现失败。无吞吐 benchmark；以上均为正确性/延迟类证据。

## 我可以参与的点

- **testing**：在 QEMU/virtme-ng 单/多 CPU 上复跑 patch 1 的 PI futex 链场景（O/M SCHED_OTHER + A/B SCHED_DEADLINE + 第三个 deadline 负载），量化 v15（含 rtmutex donor 链补丁与删 WARN）下的 deadline miss 率与 donor/refill 日志；在 64+ vCPU、万级线程配置上测量 rebuild 遍历与 `dl_clear_root_domains()` 关中断时间，验证 known limit 的影响。
- **testing**：在 cgroup v1/v2、threaded cgroups、sched_ext server、不等容量 CPU、isolcpus=domain、开/关 PREEMPT_RT 下复跑 v15 的 `deadline_bw_test`（含新增 `reenter_yielded_in_gap` 与加固后的 rebuild/PI/params 用例）与 `deadline_switch_test`。
- **review**：审阅 v15 对 `dl_task_unhash()` 无锁快读 `dl_bw` 与 `__sched_setscheduler()`/`exit_notify()` 的 `tasklist_lock` 协议是否覆盖所有 admission/reap 交错；核对 `dl_clear_root_domains()` 一次性持锁关中断清空所有 root domain 的死锁/延迟边界，以及 `switched_from_dl()` 先测 `dl_runtime` 对正常 boost/deboost 路径的影响。
- **discussion**：对 v15 cover 拟列的 known limit（关抢占遍历、关中断 clear、0-lag 后 runtime 丢失、PI 排序、departed task extra_bw、`task_woken_dl()` 窗口）表态是否可接受，并协助把 stale donor/无参数 replenish 的修复方案与前置系列（first series 已合入）依赖理清。

## 参考链接

- v14 cover: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 01/39（今天）: https://lore.kernel.org/all/20261207220841.513911-1-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 02/39（今天）: https://lore.kernel.org/all/20261207220841.513911-2-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 08/39（今天）: https://lore.kernel.org/all/20261207220841.513911-3-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 09/39（今天）: https://lore.kernel.org/all/20261207220841.513911-4-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 10/39（今天）: https://lore.kernel.org/all/20261207220841.513911-5-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 12/39（今天）: https://lore.kernel.org/all/20261207220841.513911-6-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 13/39（今天）: https://lore.kernel.org/all/20261207220841.513911-7-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 14/39（今天）: https://lore.kernel.org/all/20261207220841.513911-8-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 16/39（今天）: https://lore.kernel.org/all/20261207220841.513911-9-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 26/39（今天）: https://lore.kernel.org/all/20261207220841.513911-10-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 28/39（今天）: https://lore.kernel.org/all/20261207220841.513911-11-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 31/39（今天）: https://lore.kernel.org/all/20261207220841.513911-12-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 33/39（今天）: https://lore.kernel.org/all/20261207220841.513911-13-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 35/39（今天）: https://lore.kernel.org/all/20261207220841.513911-14-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 36/39（今天）: https://lore.kernel.org/all/20261207220841.513911-15-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 37/39（今天）: https://lore.kernel.org/all/20261207220841.513911-16-mathieu.desnoyers@efficios.com/
- Mathieu 回复 patch 38/39（今天）: https://lore.kernel.org/all/20261207220841.513911-17-mathieu.desnoyers@efficios.com/
- tip-bot commit / stable backport: 未获取到
