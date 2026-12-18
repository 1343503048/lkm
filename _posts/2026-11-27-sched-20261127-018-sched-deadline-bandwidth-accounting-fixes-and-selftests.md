---
id: sched-20261127-018
date: '2026-11-27'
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
- Waiman Long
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
  summary: 40 补丁：修 32 个 bug，新增 6 修复与 14 用例，消化 Sashiko AI 对 v9 的复审
  review_outcome: sashiko-bot 对 v10 逐补丁复审；Mathieu 11-23 逐条回复并给出 v11 计划
- version: v11
  msgid: <cover.1795646914.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-26'
  summary: 43 补丁：收敛 v10 遗留与 sashiko 发现，主题分组带完整 selftest
  review_outcome: sashiko-bot 逐补丁复审；Mathieu 11-27 逐条回复 13 封并落入 v12
- version: v12
  msgid: <cover.1795771147.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-27'
  summary: 43 补丁（35 修复+8 自测/helper）：按 v11 sashiko 复审修改 patch 15/16/17/21/25/26/28/31/32/37/38/39/42
  review_outcome: sashiko-bot 对 v12 patch 01 报 2 个 Medium 发现；Juri/Waiman 尚未新回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v12 patch 01 的 2 个 Medium sashiko 发现需处理
  - Juri 对 v12（尤其 patch 38 与 known limits）确认
  - cpuset offline 顺序边界待 Waiman 确认
  next_action: Mathieu 处理 v12 patch 01 发现并回应 Juri；Juri 复审、Waiman 确认后由 Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 v12 对 patch 37/38/28/31/32 的修改及 patch 01 的 2 个 Medium 发现
- kind: testing
  description: 在 PREEMPT_RT/CONFIG_CPUSETS=n/isolcpus/sched_ext 复跑 deadline_bw_test
    与 deadline_rebuild_test
- kind: discussion
  description: 分析 cpuset offline 边界与 known limits，回应 cover 向 Juri 的提问
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 53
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
- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261106-001</a> … 20261110-009：v3（24 补丁）→ v4（26）→ v5（29），Juri 持续评审，对 deadline boost 补丁存疑并给 bandaid 备选。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a>：拆分落地，地基子集独立成系列「first bandwidth accounting fixes and selftests」，一天内迭代 v1→v3（17 补丁）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>：第二系列（33 补丁，v7 其余部分）一天内发出 v8 与 v9。v9 修正 Sashiko AI 对 v8 的复审发现并新增 4 个自测用例。本系列单独修 26 个 SCHED_DEADLINE bug，其中 1 个可直接打死内核（patch 13）、2 个让 rtmutex 链 walk 的 owner 持有可退出的 donor 从而读已释放内存（patch 20/21，UAF）。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：**v10 发出（40 补丁，+11432/-531 行）**。覆盖前一版遗留 + Sashiko AI 对 v9 的复审发现，新增 6 个修复与 14 个自测用例（累计修 32 个 bug）；sashiko-bot 当日对 v10 逐补丁复审，在 patch 35/38 上提出新的 Medium/High 发现，指向还需一轮收敛（v11）。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：**Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审**，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例如 `hotplug_asleep_setattr`、`hotplug_first_sibling_refused`、`hotplug_nested_partition_refused`、`hotplug_isolated_child_refused`、`deadline_widened_asleep`、`deadline_grows_running`、`period_shrunk_throttled`、`pi_owner_held_new_params`、`pi_owner_held_long`、`pi_owner_throttled_rival` 等；若干问题标记为 known limit（如 patch 25 对非 rt_mutex 睡眠任务失去部分 period、patch 28 过期 deadline waiter）并称会在 cover letter 向 Juri 提问。v11 尚未发出。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>（今天）：**v12 发出（43 补丁，35 修复 + 8 自测/helper，+15285/-606）**，同日 Mathieu 回帖答复 sashiko-bot 对 v11 的 13 条审阅意见并列出 v12 改动（patch 15/16/17/21/25/26/28/31/32/37/38/39/42）。v12 与 v11 同为 43 补丁、subject 不变；改动主要来自对 v11 的 Sashiko AI review：如 patch 15 让睡眠 deadline 任务保留 wakeup CPU、patch 17 消除 v11 的一个 known limit、patch 28 不再对非 rt_mutex 睡眠任务启动 period、patch 31 入队时无 runtime（未到 deadline）立即节流、patch 32 在 `task_blocks_on_rt_mutex()` 再次调用 `dl_proxy_block()`、patch 37/38 重写参数变更与 boost 持有语义。v12 patch 01 又被 sashiko-bot 报 2 个 Medium 发现（departed bw misattributed in `dl_clear_root_domains()`；departed bw not discounted under lock in `sched_dl_overflow()`）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基修复已成「first」独立系列，本系列是 v7 其余部分，叠放在地基系列之上，覆盖更难的单向问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v12 cover 强调：多数 bug 在带宽记账，令 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 错误，root domain 因此超额接纳 deadline 任务或拒绝本可容纳的任务；其余 bug 给任务超出 reservation 的 runtime，或令 rt_mutex waiter 排序错误，deadline 任务可因此错过截止期。三个更严重后果是读码发现的（非复现）：rebuild 触发 BUG_ON（patch 13）；rt_mutex owner 把已退出任务保留为 deadline donor，下次 refill 读已释放内存（patch 21–23）；任务永不运行（patch 27）。patch 21/22 同时修掉 first 系列 patch 11 描述的 chain walk bug。patch 3 取代 Juri 的 fix 1/4（已被 Ingo 从 sched/urgent 移除），改为记录 root domain 中「计数该任务带宽的 CPU」而非取 mask 里第一个 active CPU。

## 技术方案

（承接 v10/v11）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **root domain 重建（1-6）**：保留退出任务带宽、从 task list 重建、记录持有某任务带宽的 root domain、重建时排除已释放带宽的 dying 任务；patch 3 在 `move_became_deadline_no_room` 中把 move 后的变更失败从 EPERM 改 EBUSY。
- **cpuset 附着（7-12）**：带宽只在 attach 腾空间处迁移、attach 完成前等待、policy/affinity 变更等待进行中的 attach；patch 16 在「offline 使 sibling partition 失效」时也拒绝。
- **root domain 语义（13-18）**：patch 15 让 offline 迁移先保持在 root domain 内再 WARN；patch 16/17 拒绝让 deadline 任务在计数 domain 内失去 CPU 的 offline / cpuset 变更。
- **extra_bw（19-20）**：patch 20 修 32 位截断——带宽和在 `__dl_add/sub()` 里可能越过 S32_MAX。
- **rtmutex 链 walk（21-24）**：patch 22 移除第二个提前终止点；patch 23 让 boosted 任务持有 donor 引用（`dl_set_donor()` 用 `tryget_task_struct()`，修复链 walk 被抢占时 donor 可退出的 UAF）。
- **deadline boost（25-31）**：patch 25 deboost 取消 refill 武装的 inactive timer；patch 28 从 `dl_set_donor()` 装入的 donor 检测新 donor；patch 30 `task_blocks_on_rt_mutex()` 刷新 FUTEX_CMP_REQUEUE_PI requeue 任务的 deadline。
- **参数变更（32-39）**：patch 35 `rt_mutex_setprio()` 先 deboost 再比较；patch 36/37/38 分别「重调度入队即被节流的运行任务」「跨 dl_deadline 变更保持 period 起点（新字段 period_start）」「boost 无法在自身 reservation 上运行的 owner」；patch 40 共享 deadline 自测 helper。

**v12 相对 v11 的改动（cover「Changes since v11」，主要来自对 v11 的 Sashiko AI review，43 补丁 subject 不变）**：

- **15**：睡眠 deadline 任务若 wakeup CPU 仍被允许且在其 root domain 内，则保留 wakeup CPU；fallback CPU 优先选择离开 CPU 所在 node。
- **16**：cgroup v1 下 `cpuset_cpus_allowed_without()` 在最近的有 active CPU 的祖先停止；hotplug 更新把任务移到那里。v11 还要求一个任务可用的 CPU。
- **17**：isolated partition root 的变更检查计入变更后 root 拥有的 CPU（rebuild 会把它们给 default root domain），消除了 v11 的一个 known limit；无任务持有 deadline 带宽或未启用 admission control 时跳过遍历。
- **21**：commit message 的 known limit 重述，在两层锁链上也成立。
- **25/26/28/37**：尚未有 period 的任务 deadline 视为 0；0-lag time、constrained gap、boost 首次 refill 不再把 0 当作 boot 时的 deadline。
- **26**：`switched_to_dl()` 可能漏掉自重启的 `inactive_task_timer()`，下一次 `task_non_contending()` 现在会取消它，否则会立刻释放带宽。
- **28**：deboost 不再对「睡在非 rt_mutex 上」的任务节流（除非 boost 前已被节流），也不为其启动 period；其 wakeup 会节流或启动下一 period；无自身 parameters 的任务把 cleared donor 参数的 refill 记为首次 refill。
- **31**：在 deadline 前入队且无 runtime 的任务立即被节流（否则会跑到下一 tick）。
- **32**：`task_blocks_on_rt_mutex()` 在 pi_lock 下再次调用 `dl_proxy_block()`，以看到期间的 `sched_setattr()`；被 boost 的 requeued 任务若 runtime 溢出也获得新 period。
- **37**：保持 dl_bw 不变的变更会从新 period 重新武装睡眠任务的 inactive timer；离开 class 的 boosted 任务被 fit 而不继续 job、也不节流；持有 boost 的首次 refill 的 fit 把 deadline 之后剩余的 runtime 视为未用。
- **38**：owner 无 deadline policy 时，不再被以 owner 自身为 donor 的 waiter boost；对 waiter donor 只读一次同时决定 class 与 donor；resumed donor period 的 deadline 与 runtime cap 取自当前 donor；deboost 保留 owner 自身 runtime 的 overrun，若 `sched_setattr()` 在 boost 期间给了 owner runtime 则解除旧 throttle；持有 boost 且保留自身 runtime 的 owner 只有更早 deadline 的 waiter 才能 boost；无 runtime 的 owner 像被节流的 owner 一样被 boost。
- **39**：patch 31 在 enqueue 加的 throttle 也请求 boost。
- **42**：`pi_owner_throttled_rival` 等待 rival 成为 deadline 任务再继续（否则坏内核也可能通过）；`reenter_runnable_in_gap` 先等任务的 0-lag time 再测带宽。

补丁结构（v12 diffstat）：23 文件 +15285/-606；新增 `tools/testing/selftests/sched/deadline/deadline_rebuild_test.c`（501 行）与 `deadline_util.h`（106 行），`deadline_bw_test.c` 增至 10875 行；涉及 `deadline.c`（+2642）、`cpuset.c`（+830）、`rtmutex.c`（+84）等。Backport 说明：修复带 `Cc: stable`；patch 1–17 需成组；patch 21–23 成组；patch 28 引入 held boost（`dl_hold_refilled_boost()`、`dl_end_held_boost()`、`dl_deboost()`），patch 31/37/38/41 依赖它；patch 23/39 在 v6.17 之前的 stable 需要 commit `8671bad873eb`。

## 版本演进与当前进展

*current_version: v12（2026-11-27，`<cover.1795771147.git.mathieu.desnoyers@efficios.com>`，43 补丁）*。

- **v9**（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁，修 26 bug，回应 Sashiko AI 对 v8 的复审。
- **v10**（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`）：40 补丁、修 32 bug；新增 6 修复与 14 用例，消化对 v9 的复审与遗留清单；sashiko-bot 当日逐补丁复审。
- **v11**（2026-11-26，`<cover.1795646914.git.mathieu.desnoyers@efficios.com>`）：43 补丁；当日 sashiko-bot 对 v11 逐补丁复审，Mathieu 今日（11-27）发出 13 封回帖逐条答复。
- **v12**（今天）：43 补丁（35 修复 + 8 自测/helper 相关），subject 不变；收敛 v11 的 sashiko 发现并更新测试（patch 5/6/12/18/24/33/42 等测试用例数分别为 7/24/32/2/10/39 个 theme 用例）；同日 sashiko-bot 对 v12 patch 01 又提出 2 个 Medium 发现，指向可能还需 v13。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：历史评审中持续关注 root domain / cpuset 顺序、deadline boost 语义与地基拆分，曾表态「starting to look good」；v12 cover 明确响应 Juri 的两项要求（patch 3 取代其被 Ingo 移除的 fix 1/4；按主题分组、每组带自测）。今日缓存未见 Juri 对 v11/v12 的新回复；cover 中仍向 Juri/Ingo 提问/说明若干 known limits（如「a task that comes back to the class while it waits」的过期 deadline waiter）。
- **Waiman Long（cpuset 维护者）**：前期待确认 cpuset offline 顺序边界；今日未见新回复。v12 的 patch 16/17 已按 v11 反馈调整 cpuset v1 祖先停止逻辑并消除 isolated partition 的 known limit。
- **sashiko-bot（AI review 机器人，非维护者）**：对 v11 逐补丁复审后 Mathieu 今日逐条答复并落实到 v12；v12 patch 01 又被报 2 个 Medium：`dl_clear_root_domains()` 中 departed 带宽归属错误、`sched_dl_overflow()` 中 departed 带宽未在锁下扣减。
- 无 NAK。剩余焦点：v12 对 patch 15/16/17/28/31/32/37/38 的实质修改是否自洽、v12 patch 01 的 2 个新 Medium 发现如何处理、以及 known limits（patch 21 两层锁链、patch 28/30 等）能否被 Juri 接受。

## 合入评估

*likelihood=high*。系列已按 Ingo/Juri 期望拆成「地基先行 + 本系列随上」两段，地基获 Juri 实测背书；从 v10 到 v12 已系统消化 sashiko 两轮复审（v11 的 13 条发现全部落入 v12，含 10 多个新 selftest 用例）。*blocking_issues*：① v12 patch 01 新报的 2 个 Medium 发现需处理（可能需 v13）；② Juri 对 v12（尤其 patch 38 boost 语义与 known limits）的确认；③ cpuset offline 顺序边界仍需 Waiman/cpuset 侧确认。*next_action*：Mathieu 处理 sashiko 对 v12 patch 01 的发现并回应 Juri；Juri 复审 v12，Waiman 确认 cpuset 边界后由 Ingo 收取。

## 效果评估

正确性修复，无性能基准。v10 cover 的可观测数字：141 个用例在 20 个 QEMU guest（4-8 vCPU）全过、lockdep 无警告；3 个 kmemleak guest 无泄漏；40 补丁各自独立可编译。v12 cover 强调测试组织：patch 5 新增 `deadline_rebuild_test`，patch 6/12/18/24/33/42 分别加入 7/24/32/2/10/39 个 `deadline_bw_test` 用例（patch 25/26 的用例在 patch 42），patch 43 抽出三个 deadline selftest 共享 helper 到 `deadline_util.h`。v12 的改动说明多来自 sashiko 复审的自洽性/边界问题，未给新的性能数字；今日 v11 回帖亦无新量化数据。

## 我可以参与的点

- **review**：重点核对 v12 对 patch 38（boost 持有/恢复/再 throttle 与单次读取 waiter donor）、patch 37（参数变更与 period/debt）、patch 28/31/32 的修改是否自洽；以及 v12 patch 01 被 sashiko 报出的两个 Medium 问题（`dl_clear_root_domains()` 归属、`sched_dl_overflow()` 锁下扣减）。
- **testing**：在 PREEMPT_RT、`CONFIG_CPUSETS=n`、isolcpus=domain、sched_ext/服务器场景等组合上复跑 `deadline_bw_test`/`deadline_rebuild_test`；重点验证 patch 13（打内核 BUG_ON）、patch 21-23（rtmutex 链 walk donor UAF）、patch 15/16/17（root domain/cpuset）与 patch 37/38/42 的新用例。
- **discussion**：就 cpuset offline 顺序与 `dl_task_admit_cpu()` 边界、以及 known limits（patch 21 两层锁链、过期 deadline waiter）提供分析，回应 cover 中向 Juri 提出的问题。

## 参考链接

- v12 cover: https://lore.kernel.org/all/cover.1795771147.git.mathieu.desnoyers@efficios.com/
- v11 cover: https://lore.kernel.org/all/cover.1795646914.git.mathieu.desnoyers@efficios.com/
- v10 cover: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- v12 patch 01（sashiko 发现所在）: https://lore.kernel.org/all/fca1ab7a541ea78376d27e327b472acff2ab6fb3.1795771147.git.mathieu.desnoyers@efficios.com/
- sashiko-bot 对 v12 patch 01 的复审: https://lore.kernel.org/all/sashiko-outbox-237715@kernel.org/
- Mathieu 回复 v11 15/43: https://lore.kernel.org/all/20261127134846.114774-1-mathieu.desnoyers@efficios.com/
- Mathieu 回复 v11 38/43: https://lore.kernel.org/all/20261127134846.114774-13-mathieu.desnoyers@efficios.com/
- Mathieu 回复 v11 37/43: https://lore.kernel.org/all/20261127134846.114774-12-mathieu.desnoyers@efficios.com/
