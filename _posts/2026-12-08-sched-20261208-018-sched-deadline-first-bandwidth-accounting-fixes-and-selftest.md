---
id: sched-20261208-018
date: '2026-12-08'
subject: 'sched/deadline: first bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: merged_tip
severity: critical
thread_root_msgid: <cover.1795115075.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1795115075.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
- Juri Lelli
- Andrea Parri
maintainers_involved:
- Juri Lelli
- Peter Zijlstra
- Ingo Molnar
current_version: v5
patch_series:
- version: v4
  msgid: <cover.1795103339.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-20'
  summary: 拆分后新一版；发信脚本问题导致 RESEND
  review_outcome: 作者自述发信脚本故障，重发
- version: v5
  msgid: <cover.1795115075.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-20'
  summary: 按 Juri 对 v4 意见修订（0-lag patch 10 收编与排序等），17 补丁=14 修复+1 sched_debug+2 selftests
  review_outcome: Juri 实测全绿并表态 starting to look good，0-lag patch 获 Reviewed-by；12-07
    合入 tip/sched/core（旧 hash）；12-08 tip-bot2 以新 hash 再次通知合入同一分支（Ingo Molnar committer）
upstream_commit: 9e86bd0f478d60044390850e632ca45545e57a81
fixes_commit: 209a0cbda7a0
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；将外部引用从 12-07 旧 hash 更新为 12-08 新 hash；跟踪 4 个 Cc
    stable 修复并推进 v14 第二系列
contribution_opportunities:
- kind: testing
  description: 在 cgroup v1、threaded cgroups、sched_ext server、不等容量 CPU、isolcpus=domain、PREEMPT_RT
    复跑 deadline_bw_test/deadline_switch_test 并验证 Cc stable 修复
- kind: review
  description: 核对 12-08 新 hash 与 12-07 旧 hash 内容一致性并审 Refuse SCHED_FLAG_KEEP_PARAMS
    中 sched_dl_overflow 后移路径
- kind: testing
  description: 按 DEADLINE_TEST_SYSRQ 在真机与不同 sysrq 配置验证 sysrq-n 并扩展 params_waking 覆盖
- kind: discussion
  description: 跟踪 v14 第二系列 review 进展与第一子集在 tip 中的后续变化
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
- sched-20261120-002
- sched-20261207-013
tags:
- deadline
- dl_server
- cgroup
- affinity
title: 'sched/deadline: first bandwidth accounting fixes and selftests'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a>：Mathieu Desnoyers 的 v2（21 补丁）在 Juri Lelli 此前 4 个 sched/urgent 修复之上再修 17 个 SCHED_DEADLINE 带宽记账 bug（其中 3 个可直接打死内核），带自测与 sched_debug；Ingo 要求「严格只含 -stable 可回退修复的子集」。
- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261106-001</a>、<a class="article-ref" href="/lkm/2026/11/07/sched-20261107-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261107-002</a>、<a class="article-ref" href="/lkm/2026/11/08/sched-20261108-003-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261108-003</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261109-001</a>、<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-009-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261110-009</a>：v3（24 补丁）→ v4（26）→ v5（29），Juri 持续评审，对 deadline boost 补丁存疑并给 bandaid 备选。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a>：拆分落地，地基子集独立成系列「first bandwidth accounting fixes and selftests」，一天内迭代 v1→v3（17 补丁=14 修复+1 sched_debug+2 selftests）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-002-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261120-002</a>：v4 因发信脚本问题 RESEND 后继续推到 v5（17 补丁）；Juri 实测 v5 全绿（`deadline_switch_test` 5/5、`deadline_bw_test` 46/47、sched_ext selftests 40/40、`test_cpuset_prs.sh` 过、lockdep 无 splat），并表态「starting to look good」；对 0-lag 溢出 patch 给 Reviewed-by 与可读性 nit。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>：**本系列 17 个补丁已全部由 tip-bot2 合入 `tip/sched/core`**——Committer Ingo Molnar，CommitterDate 2026-12-07 10:xx–11:33 +01:00，覆盖 14 个修复 + 1 个 sched_debug + 2 个 selftest（`deadline_bw_test` 47 用例与 `deadline_switch_test` 5 用例）；代表 hash 如 `sched/core: Refuse SCHED_FLAG_KEEP_PARAMS...` `9789c255d376`、`Do not admit bandwidth for parameters that are kept` `31a37c792da5`、`Do not divide by zero active CPUs of a root domain` `71dd99104e48` 等（共 17 枚）。本日无新 review；该第一子集先落地，39 补丁的第二系列（v14）仍在独立 review。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-018-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261208-018</a>（今天）：**tip-bot2 以新 commit hash 重新通知同一批 17 个提交合入 `tip/sched/core`**——Committer 仍为 Ingo Molnar，CommitterDate 变为 2026-12-08 14:53:51（`Refuse SCHED_FLAG_KEEP_PARAMS`）、14:57:12（`Do not admit bandwidth for parameters that are kept`）与 15:00:00–15:00:05 +01:00（其余 15 个），commit message 内容与 12-07 版本一致、只是 hash 全部更新；12-07 的旧 hash（`9789c255d376`、`fb8afe0dd703`、`31a37c792da5` 等）被取代。最终 hash 映射：`Refuse SCHED_FLAG_KEEP_PARAMS` `9e86bd0f478d`、`Do not admit bandwidth...` `c2aab16e38e4`、`Do not replenish a boost from cleared parameters` `630bfd48a4a8`、`Refuse dl_server debugfs writes` `bb6c9df77836`、`Let a task boosted...change its policy` `494676b24585`、`Do not divide by zero active CPUs` `a1c968bb8079`、`Do not lose a throttled task...` `78bb39f82062`、`Reset the deadline and the runtime` `dbb46475fc1e`、`Fix this_bw...remote wakeup` `7fe4ecb090fc`、`Fix an overflow of the 0-lag time` `155b9a1bced5`、`Check SCHED_DEADLINE affinity under the rq lock` `f7a9d6754821`、`Release the bandwidth...leaves the class asleep` `5582a6d907c9`、`Reject SCHED_DEADLINE on exited tasks` `5097501ac60e`、`sched/debug: Show the deadline bandwidth` `68690382d947`、`selftests: deadline_bw_test` `1b3e8ffb2f84`、`selftests: deadline_switch_test` `432d364be9e3`、`Take cpuset_mutex...only with PI` `7248945f11e4`。同日 13:43 还有 `[tip:sched:core] BUILD SUCCESS fb8afe0dd703...`（旧 selftest hash，重建前的构建通知）。本日无新 review/新版本，第一子集已进入 tip 分支，第二系列（v14）同步 review 中（见 <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-006-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261208-006</a> 等）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-002-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261120-002</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 `tip/sched/urgent` 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并按 Ingo 的「修复在前、stable 可截取」原则拆分。本「first」系列是 Juri 提议拆分后的地基：14 个修复（v7 编号 1–8、10、13、14、16、20、37）+ 1 个 sched_debug + 2 个 selftests，修复在前、`-stable` 可截取 patches 1–14。

据最终 commit message 与前期 cover，本系列修复的问题包括：

- **可直接打死内核**：root domain active CPU 数为 0 时的除零 oops（`dl_server_apply_params` 等路径）；从被清零参数 refill boost 导致 owner CPU lockup（`replenish_dl_entity()` 在 `dl_runtime=0` 上死循环且持 rq lock 关中断）。
- **永不运行/死锁**：throttled 任务切出再切回后永不再运行；`sysrq-n` 在 atomic context 取 `cpuset_mutex` 且不释放，导致后续 SCHED_DEADLINE 变更永久阻塞（sleeping function called from invalid context BUG）。
- **带宽泄漏/错记账**：任务在类外睡眠时离开 SCHED_DEADLINE 不释放带宽（反复操作填满 `total_bw` 导致 `sched_setattr(SCHED_DEADLINE)` 与 CPU offline `-EBUSY`）；对已退出 zombie 任务设 SCHED_DEADLINE 成功并计入 `total_bw` 但任务永不再运行，带宽无法释放；`SCHED_FLAG_KEEP_PARAMS` 请求会错误走 admission 或半改 policy/class 留下 `dl_bw=0` 的带宽泄漏；`this_bw` 在远程 wakeup 中途改参数时计错；`dl_server` debugfs 在 hotplug 窗口（CPU 仍 online 但位于 default root domain）仍可写入。
- **affinity/boost/参数一致性**：`sched_setaffinity()` 与 `sched_setattr()` 竞态可让 SCHED_DEADLINE 任务 affinity 窄于 root domain；被 deadline waiter boost 的任务无法通过 `sched_setattr()`/`sched_setscheduler()`/sysrq-n 改政策；长 period 下 `task_non_contending()` 的 0-lag 时间计算 64 位溢出（32 位还会截断/除零）导致带宽延迟数秒释放；任务离开 SCHED_DEADLINE 后 deadline/runtime 未随参数重置，重新入类可能沿用旧 deadline/runtime。

12-07 本系列 17 个提交已全部进入 `tip/sched/core`（详见 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>）。今天 tip-bot2 以新 hash 把同一批提交再次通知为合入 `tip/sched/core`（CommitterDate 更新为 12-08），commit message 内容与 12-07 相同，表明该批提交在 tip 分支中被重新应用/重构 hash；这不改变功能，但旧 commit hash 引用需更新。

## 技术方案

（承接 v5 结构，最终合入的 17 个提交）

**14 个修复**（每个 commit 都标出 `Fixes:`，部分带 `Cc: stable`；以下括号内为新 hash，旧 hash 见 12-07 记录）：

- **`sched/core: Refuse SCHED_FLAG_KEEP_PARAMS that would change the policy or the class`**（`9e86bd0f478d`，`Fixes: a509a7cd7974`）：`sched_setattr()` 带 `SCHED_FLAG_KEEP_PARAMS` 却请求另一 policy/class 时只应用一半并返回 0（如 DEADLINE→OTHER 设 `DEQUEUE_CLASS` 仍留类内释放正在用带宽；DEADLINE on other policy 预留带宽但 `dl_bw=0` 无法释放）。改为对 policy/class 变更以 `EINVAL` 拒绝，并把 `sched_dl_overflow()` 移到其后作为最后检查；Juri 发现 class 变更（来自 Tejun Heo 报告），Sashiko AI review 发现 policy 变更与 boosted 场景。
- **`sched/deadline: Do not admit bandwidth for parameters that are kept`**（`c2aab16e38e4`，`Fixes: a509a7cd7974`，`Reviewed-by: Juri Lelli`，`Cc: stable`）：`__sched_setscheduler()` 对 `SCHED_FLAG_KEEP_PARAMS` 请求仍跑 admission，但任务保留自身参数；`sys_sched_setattr()` 无锁复制任务参数后若另一调用改参数，`dl_param_changed()` 误判并让 `sched_dl_overflow()` 把 stale 带宽写入 `total_bw`/`this_bw`，释放时按自身 `dl_bw` 归还留下差值。改为对 `SCHED_FLAG_KEEP_PARAMS` 跳过 `sched_dl_overflow()`。
- **`sched/deadline: Take cpuset_mutex for a deadline policy change only with PI`**（`7248945f11e4`，`Fixes: 111cd11bbc54`）：`__sched_setscheduler()` 对涉及 SCHED_DEADLINE 的变更取 `cpuset_mutex`，仅 `pi` 置位时释放；sysrq-n 的 `normalize_rt_tasks()` 持 `tasklist_lock` 且 `pi` 未置位，取 mutex 从不释放，之后所有涉及 SCHED_DEADLINE 的变更永久阻塞。改为仅 `pi` 置位时才取 mutex，并在 rq lock 下重查 policy 后按需带 mutex 重试。
- **`sched/deadline: Do not replenish a boost from cleared parameters`**（`630bfd48a4a8`，`Fixes: a5e7be3b28a2`）：deadline waiter 退出 SCHED_DEADLINE 后其参数在 0-lag 时被清零，但 owner 仍通过 `dl.pi_se` 引用它；`replenish_dl_entity()` 在 `dl_runtime=0` 上死循环（持 rq lock、关中断）导致 CPU lockup。改为不从未清零参数 replenish boost（disable 该路径修复时 `sysrq_running_owner` guest 3/3 lockup）。
- **`sched/deadline: Refuse dl_server debugfs writes while the rq is offline`**（`bb6c9df77836`，`Fixes: d741f297bcea`，`Reviewed-by: Juri Lelli`，`Cc: stable`）：原 `cpu_online()` 检查在 hotplug 窗口（CPU 仍 online 但在 default root domain）放行写；改为检查 `rq->online` 与 `cpu_active()`，在 CPU 下线/上线过程中写入返回 `-EBUSY`。
- **`sched/deadline: Let a task boosted by a deadline waiter change its policy`**（`494676b24585`，`Fixes: 332ac17ef5bf`）：`sched_dl_overflow()` 用 `dl_task(p)`（检查 priority）而非 policy，导致被 boost 成 DEADLINE priority 的 SCHED_OTHER/FIFO 任务切 policy 时三 case 都不匹配返回 -1（EBUSY），sysrq-n 也不能复位。改为 `task_has_dl_policy()`，并在 `__setscheduler_dl_pi()` 任务离开类时丢弃 boost 引用（`sysrq_boosted_owner` 修复前跑 99–100ms、修复后 10–11ms）。
- **`sched/deadline: Do not divide by zero active CPUs of a root domain`**（`a1c968bb8079`，`Fixes: daec57983670`）：`__dl_sub()/__dl_add()` 用 `dl_bw_cpus()` 除，hotplug 时 default root domain 可为 0 active CPU；debugfs 写 runtime/period 等路径可除零 oops（reproducer 8-CPU VM 第一轮 offline/online 即崩）。改为 root domain 无 active CPU 时只改 `total_bw`；修复后 reproducer 20 轮无警告。
- **`sched/deadline: Do not lose a throttled task switched out and back`**（`78bb39f82062`，`Fixes: 209a0cbda7a0`）：任务在 throttled 时切出再在其 0-lag 前切回，若 replenishment timer 在其类外触发并什么都不做，任务回到类后 `enqueue_dl_entity()` 仍等该已触发的 timer，导致任务既不在任何 dl_rq 也无 pending timer、永不再运行（`throttled_round_trip` 在 v7.3/v7.4-rc2 8/8 失败，修复后通过）。改为 timer 发现任务在类外时仍 replenish，使任务返回时可被 enqueue。
- **`sched/deadline: Reset the deadline and the runtime with the parameters`**（`dbb46475fc1e`，`Fixes: 209a0cbda7a0`）：`__dl_clear_params()` 不清 deadline/runtime，任务在 0-lag 后回类可能沿用旧 deadline/runtime；被 boost 后保留 donor 的 deadline/runtime，甚至 v7.4-rc2 上 10ms/100ms 任务首个 period 跑 40ms。改为在 `__dl_clear_params()` 及 `switched_from_dl()` 对无自身参数任务的 deboost 时重置 deadline 与 runtime。
- **`sched/deadline: Fix this_bw when a task is changed during a remote wakeup`**（`7fe4ecb090fc`，`Fixes: 8fd27231c330`）：`try_to_wake_up()` 可能把 enqueue 留给目标 CPU 的 wake list 并先返回，此时 `task_cpu()` 已指向新 CPU 但旧 rq 已减 `this_bw`、新 rq 未加；窗口内改该任务参数会把 `this_bw` 算错（新旧 bw 叠加）。修复记录/恢复迁移中任务的带宽记账一致性。
- **`sched/deadline: Fix an overflow of the 0-lag time with long periods`**（`155b9a1bced5`，`Fixes: 209a0cbda7a0`）：`zerolag_time = deadline - runtime * dl_period / dl_runtime` 用 64 位乘后 `div64_long()`，4s period 下 runtime 余量 >2.3s 即溢出使 quota 变负、0-lag 落到 deadline 之后，带宽晚数秒释放（x86-64 guest 中任务等 5.95s 才拿到 EBUSY 释放）；32 位还会截断 `dl_runtime`、甚至除零。改用 `mul_u64_u64_div_u64()` 128 位计算并按 runtime 符号加减结果。
- **`sched/deadline: Check SCHED_DEADLINE affinity under the rq lock`**（`f7a9d6754821`，Andrea Parri，`Fixes: 332ac17ef5bf`）：`__sched_setaffinity()` 调 `dl_task_check_affinity()` 在 `__set_cpus_allowed_ptr()` 取 `task_rq_lock()` 之前，而 `__sched_setscheduler()` 的 admission+policy 切换在同一 `task_rq_lock()` 内，两调用可同时通过检查让 SCHED_DEADLINE 任务 affinity 窄于 root domain（1,000,000 轮中约 92–98 万次成功）；改为在 `__set_cpus_allowed_ptr_locked()` 内、同一把锁下检查（`SCA_DL_CHECK`）。
- **`sched/deadline: Release the bandwidth of a task that leaves the class asleep`**（`5582a6d907c9`，`Fixes: 209a0cbda7a0`）：任务在未排队状态下离开 SCHED_DEADLINE 时，若 timer 未 pending（0-lag 后阻塞、timer 在类内已触发、远程 wakeup 取消 timer、回类睡眠取消 timer 等），`total_bw` 无路径释放；反复填满后 `sched_setattr(SCHED_DEADLINE)` 与 CPU offlining EBUSY。改为 `switched_from_dl()` 对未排队且无 pending timer 的任务调用 `task_non_contending()`（按 0-lag 决定武装 timer 或立即释放并清参数）。
- **`sched/deadline: Reject SCHED_DEADLINE on exited tasks`**（`5097501ac60e`，Juri Lelli，`Fixes: 332ac17ef5bf`，`Cc: stable`）：对 zombie 任务 `sched_setattr(SCHED_DEADLINE)` 成功计入 `total_bw`，但任务已完成最后一次 schedule、不会释放；同时从该类退出切 policy 的死亡任务会让 cpuset 的 deadline 计数重复减一，重建 root domain 记账时跳过该 cpuset 及其任务带宽。改为对已退出任务返回 `-ESRCH`，并拒绝类内退出。`Reported-by: Weiheng Qiu`，Sashiko AI review 发现类离开路径。

**1 个 debug 补丁**：

- **`sched/debug: Show the deadline bandwidth of each runqueue`**（`68690382d947`）：`print_dl_rq()` 增加 `PU(running_bw)` 与 `PU(this_bw)`（此前每 CPU 只打印 root domain `dl_bw->bw`）；`this_bw` 是分配到该 CPU 的 deadline 任务带宽、`running_bw` 是其中活跃部分，GRUB reclaiming 依赖二者差值；`deadline_bw_test` 的 `params_waking` 用例读取 `this_bw` 验证恢复。`Tested-by: Marek Szyprowski`。

**2 个 selftests**（新建 `tools/testing/selftests/sched/deadline` 目标，`CONFIG_MAGIC_SYSRQ=y`）：

- **`selftests/sched: Add a test of SCHED_DEADLINE bandwidth accounting`**（`1b3e8ffb2f84`）：`deadline_bw_test` 含 47 个用例，多数统计 root domain 对「10ms 每 100ms」任务的接纳数量在用例任务消失并过 0-lag 前后是否相等；覆盖 priority inheritance/boost/deboost、参数变更（含 `SCHED_FLAG_KEEP_PARAMS`）、cpuset 移动、死亡/`sched_yield()`/runtime overrun、stopped task、带宽 reclaiming 与 deadline server 变更、CPU hotplug、远程 wake 期间改参数（`params_waking`）等；需要 root、deadline admission control、3 CPU，部分需 cgroup v2 cpuset、debugfs、CPU hotplug、4 CPU 或 `CONFIG_RT_GROUP_SCHED`；`move_cancelled` 与 `stopped_switched_out`/`pi_chain_two_owners` 参考 Juri Lelli 的 sched-deadline-tests 复现。
- **`selftests/sched: Add a test of SCHED_DEADLINE policy round trips`**（`432d364be9e3`）：`deadline_switch_test` 含 5 个用例——`throttled_round_trip`、`asleep_round_trip`、`sysrq_normalize`、`sysrq_boosted_owner`、`sysrq_running_owner`；在 v7.4-rc2 8-CPU VM 上 5 个用例有 3 个失败；启用 sysrq 用例需 `DEADLINE_TEST_SYSRQ`、root 与 `CONFIG_MAGIC_SYSRQ`；全系列在开/关 PREEMPT_RT 下 5 用例通过。

## 版本演进与当前进展

*current_version: v5（2026-11-20，`<cover.1795115075.git.mathieu.desnoyers@efficios.com>`，17 补丁；最终合入各 commit AuthorDate 2026-11-19/20，Link 指向 v5 系列）*。

- 2026-11-05 … 11-18：v2（21 补丁）→ v3（24）→ v4（26）→ v5（29）→ v7（40）；Juri 于 11-18 提议拆出地基子集。
- 2026-11-19：`first` 系列 v1→v3（17 补丁=14 修复+1 debug+2 selftests）。
- 2026-11-20：v4（发信脚本故障后 RESEND）→ v5；Juri 实测全绿并表态「starting to look good」，给 0-lag 补丁 Reviewed-by。
- 2026-12-07：tip-bot2 连续 17 封通知，全部以 Ingo Molnar 为 committer 合入 `tip/sched/core`（CommitterDate 2026-12-07 10:xx–11:33 +01:00），旧 hash 见 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>。
- **2026-12-08（今天）**：tip-bot2 再次通知同一 17 个提交合入 `tip/sched/core`，Committer 仍为 Ingo Molnar，CommitterDate 为 12-08 14:53:51–15:00:05 +01:00，**全部 hash 更新**（旧 hash 被取代）；同日 13:43 的 `[tip:sched:core] BUILD SUCCESS fb8afe0dd703...` 对应重建前 HEAD。commit message 内容与 12-07 相同；本日无新 review/新版本。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：11-19/11-20 已给出带完整测试矩阵的实测背书（`deadline_switch_test` 5/5、`deadline_bw_test` 46/47、sched_ext selftests 40/40、`test_cpuset_prs.sh` 通过、lockdep 无 splat）并表态「starting to look good」；对 0-lag 溢出 patch 给 Reviewed-by 与可读性 nit；最终多个 commit 记录其 `Reviewed-by`；本人也是 `sched/deadline: Reject SCHED_DEADLINE on exited tasks` 的作者。
- **Peter Zijlstra / Ingo Molnar（sched 维护者）**：Peter 作为多个 commit 的 Signed-off-by；Ingo Molnar 作为 committer 在 12-07 与 12-08 两次将 17 个提交放入 `tip/sched/core`（12-08 更新 hash/committer 时间）。
- **Waiman Long（cpuset 维护者，前期）**：曾被 cover 咨询 cpuset hotplug/offline 边界，近两日缓存无新回复。
- **Sashiko（AI review，非维护者）**：前期逐补丁复审，部分发现已被本系列修复吸收（如 `Refuse SCHED_FLAG_KEEP_PARAMS` 的 policy 变更与 boosted 场景由 Sashiko 发现；`Do not lose a throttled task...` 的 yield/constrained deadline 问题亦来自 Sashiko 对 v1 的复审）。
- 无 NAK；本第一子集已在 tip 分支；本日无新讨论。仍有讨论价值的是第二系列（v14）的后续评审（见 <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-006-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261208-006</a>）。

## 合入评估

*likelihood=merged*。本「first」系列 17 个提交已在 12-07 由 tip-bot2 通知合入 `tip/sched/core`，12-08 tip-bot2 又以新 hash 重新通知合入同一分支（`merged_branch=tip/sched/core`，Committer Ingo Molnar，CommitterDate 2026-12-08 14:53:51–15:00:05 +01:00）。代表提交可取 `9e86bd0f478d60044390850e632ca45545e57a81`（`sched/core: Refuse SCHED_FLAG_KEEP_PARAMS that would change the policy or the class`），其余 16 个新 hash 见 TL;DR/技术方案。*blocking_issues*：无（第一子集已合入 tip）。*next_action*：随 `sched/core` 合并窗口进入主线；将外部记录/测试引用从 12-07 旧 hash 更新为 12-08 新 hash；跟踪带 `Cc: stable` 的修复（`Refuse SCHED_FLAG_KEEP_PARAMS`、`Do not admit bandwidth for parameters that are kept`、`Refuse dl_server debugfs writes...`、`Reject SCHED_DEADLINE on exited tasks`）的 stable 回合；第二系列（v14，39 补丁）继续独立推进。

## 效果评估

正确性修复，无性能基准。可观测数字来自各 commit 与 selftest（与 12-07 记录一致，今天 commit 内容未变）：

- **`deadline_bw_test`**：47 个用例；在 v7.4-rc2 上 6 个用例在 16 个 guest 各失败、`overrun_caught` 在 3 个 guest 失败、`hotplug_server` 触发除零直接崩内核、`throttled_round_trip`/`asleep_round_trip` 失败、sysrq 用例因 cpuset_mutex 遗留无法运行；全系列下 25 个 guest 50 用例全过（v3 数据），Juri 实测 46/47（`move_cancelled` 因无 RT_GROUP_SCHED 跳过），sched_ext selftests 40/40。
- **`deadline_switch_test`**：5 用例；v7.4-rc2 8-CPU VM 上 `throttled_round_trip`、`asleep_round_trip`、`sysrq_normalize` 失败；`sysrq_boosted_owner` 无修复时首 period 跑 99–100ms（4 runs of 4），有修复后 10–11ms；`sysrq_running_owner` 关闭修复后 guest 3/3 lockup；全系列在开/关 PREEMPT_RT 下 5 用例通过。
- **具体修复复现数字**：`throttled_round_trip` 在 v7.3/v7.4-rc2 8/8 失败；`divide error` reproducer 8-CPU VM 首个 offline/online 即 oops，修复后 20 轮无警告；`dl_server` debugfs 写入窗口修复后 3 VM 各 20 轮无警告；`sysrq-n` + lockdep 触发 `BUG: sleeping function called from invalid context`；参数变更 + boost 在 1,000,000 轮中约 92–98 万次出现竞态成功；`sched_setattr(SCHED_DEADLINE)` on zombie/睡眠离开任务导致 `total_bw` 填满 EBUSY；长 period 溢出例子中第二任务等 5.95s 才获配额。
- 今天仅 tip-bot2 重新通知（hash 更新），无新增测试数据。

## 我可以参与的点

- **testing**：在更多配置（cgroup v1 cpusets、threaded cgroups、sched_ext server、不等容量 CPU、isolcpus=domain、PREEMPT_RT）复跑 `deadline_bw_test`（47 用例）与 `deadline_switch_test`（5 用例），把结果回帖；特别验证 4 个 `Cc: stable` 修复在旧 stable 树上可截取且行为一致。
- **review**：核对 12-08 重新通知的 17 个新 hash 与 12-07 旧 hash 的内容一致性（commit message 相同、仅 hash/committer date 变化），并更新内部索引/工具引用；审 `sched/core: Refuse SCHED_FLAG_KEEP_PARAMS...` 中 `sched_dl_overflow()` 后移后对错误返回路径的影响。
- **testing**：按 `deadline_switch_test` 的 `DEADLINE_TEST_SYSRQ` 用例在真机与不同 sysrq 配置上验证 sysrq-n 路径，并补充 `deadline_bw_test` 的 `params_waking` 对不同 CPU 数/拓扑的覆盖。
- **discussion**：继续跟踪第二系列（v14，39 补丁）的 review 进展（<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-006-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261208-006</a> 的 17 封 Sashiko 答复），判断第一子集在 tip 中的进一步变化与第二系列的收敛路径。

## 参考链接

- v5 cover: https://lore.kernel.org/all/cover.1795115075.git.mathieu.desnoyers@efficios.com/
- tip-bot2 Refuse KEEP_PARAMS（新 hash，今天）: https://lore.kernel.org/all/179673886920.2286038.6182114292801481810.tip-bot2@tip-bot2/
- tip-bot2 Do not admit bandwidth for kept params（今天）: https://lore.kernel.org/all/179673886725.2286038.12580766854270419280.tip-bot2@tip-bot2/
- tip-bot2 Reject SCHED_DEADLINE on exited tasks（今天）: https://lore.kernel.org/all/179673885077.2286038.18355897203104273721.tip-bot2@tip-bot2/
- tip-bot2 selftests bandwidth accounting（今天）: https://lore.kernel.org/all/179673884212.2286038.2937598229348657483.tip-bot2@tip-bot2/
- tip-bot2 selftests policy round trips（今天）: https://lore.kernel.org/all/179673884396.2286038.15026827543028500268.tip-bot2@tip-bot2/
- tip-bot2 sched/debug bandwidth（今天）: https://lore.kernel.org/all/179673884571.2286038.14873622693131535005.tip-bot2@tip-bot2/
- tip-bot2 Check affinity under rq lock（今天）: https://lore.kernel.org/all/179673884738.2286038.9522151864515285416.tip-bot2@tip-bot2/
- tip-bot2 Do not divide by zero（今天）: https://lore.kernel.org/all/179673886396.2286038.10191372214574011622.tip-bot2@tip-bot2/
- tip-bot2 Release bandwidth asleep（今天）: https://lore.kernel.org/all/179673885247.2286038.10289785641363827615.tip-bot2@tip-bot2/
- tip-bot2 旧合入通知（12-07，旧 hash 9789c255d376）: https://lore.kernel.org/all/179664013869.2286038.11981705249920676457.tip-bot2@tip-bot2/
- stable backport: 未获取到
