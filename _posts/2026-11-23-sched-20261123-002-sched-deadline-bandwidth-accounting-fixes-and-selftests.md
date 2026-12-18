---
id: sched-20261123-002
date: '2026-11-23'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1795207232.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Juri Lelli
- Waiman Long
current_version: v10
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
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v11 尚未发出，patch 37/38/30/26 的修改需代码验证
  - Juri 尚未对 v11 计划（尤其 patch 28 known limit）确认
  - cpuset offline 顺序边界待 Waiman 确认
  next_action: Mathieu 发出 v11 及新增 selftests；Juri 复审、Waiman 确认 cpuset 边界后由 Ingo 收取
contribution_opportunities:
- kind: review
  description: 核对 v11 对 patch 37/38/26/30 的修改是否自洽，审阅 patch 25/28 known limit
- kind: testing
  description: 在 PREEMPT_RT/CONFIG_CPUSETS=n/isolcpus/sched_ext 等组合复跑 deadline_bw_test
    与 deadline_rebuild_test
- kind: discussion
  description: 就 cpuset offline 顺序、patch 28 过期 deadline waiter 问题向 Juri/Mathieu 提供分析
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 16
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>（今天）：**Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审**，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例如 `hotplug_asleep_setattr`、`hotplug_first_sibling_refused`、`hotplug_nested_partition_refused`、`hotplug_isolated_child_refused`、`deadline_widened_asleep`、`deadline_grows_running`、`period_shrunk_throttled`、`pi_owner_held_new_params`、`pi_owner_held_long`、`pi_owner_throttled_rival` 等；若干问题标记为 known limit（如 patch 25 对非 rt_mutex 睡眠任务失去部分 period、patch 28 过期 deadline waiter）并称会在 cover letter 向 Juri 提问。v11 尚未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a> … <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，并把系列按 Ingo 的「修复在前、stable 可截取」原则拆分：地基 14 修复已独立成「first」系列（2026-11-19 已拆分为独立系列「first bandwidth accounting fixes and selftests」），本系列是 v7 其余部分，叠放在地基系列之上，覆盖更难的单向问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition / isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

v10 精简为「修 32 个 bug」：patch 13 可直接打死内核；patch 21-23 让 rtmutex 链 walk 中 owner 持有可退出的 donor 从而读已释放内存（UAF）；patch 26 会留下永不运行的任务；其余多数使 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 记错。v10 由 LLM 编码助手在作者指导与评审下写成，作者请熟悉 SCHED_DEADLINE 的人仔细读码。今日的增量是 sashiko-bot 对 v10 的逐补丁复审结束后，Mathieu 逐条回答并给出 v11 的收敛计划。

## 技术方案

（承接 v10）按主题分组（每组末尾是 `deadline_bw_test` 自测用例）：

- **root domain 重建（1-6）**：保留退出任务带宽、从 task list 重建、记录持有某任务带宽的 root domain、重建时排除已释放带宽的 dying 任务；patch 3 在 `move_became_deadline_no_room` 中把 move 后的变更失败从 EPERM 改 EBUSY。
- **cpuset 附着（7-12）**：带宽只在 attach 腾空间处迁移、attach 完成前等待、policy/affinity 变更等待进行中的 attach；patch 16 在「offline 使 sibling partition 失效」时也拒绝。
- **root domain 语义（13-18）**：patch 15 让 offline 迁移先保持在 root domain 内再 WARN；patch 16/17 拒绝让 deadline 任务在计数 domain 内失去 CPU 的 offline / cpuset 变更。
- **extra_bw（19-20）**：patch 20 修 32 位截断——带宽和在 `__dl_add/sub()` 里可能越过 S32_MAX。
- **rtmutex 链 walk（21-24）**：patch 22 移除第二个提前终止点；patch 23 让 boosted 任务持有 donor 引用（`dl_set_donor()` 用 `tryget_task_struct()`，修复链 walk 被抢占时 donor 可退出的 UAF）。
- **deadline boost（25-31）**：patch 25 deboost 取消 refill 武装的 inactive timer；patch 28 从 `dl_set_donor()` 装入的 donor 检测新 donor；patch 30 `task_blocks_on_rt_mutex()` 刷新 FUTEX_CMP_REQUEUE_PI requeue 任务的 deadline。
- **参数变更（32-39）**：patch 35 `rt_mutex_setprio()` 先 deboost 再比较；patch 36/37/38 分别「重调度入队即被节流的运行任务」「跨 dl_deadline 变更保持 period 起点（新字段 period_start）」「boost 无法在自身 reservation 上运行的 owner」；patch 40 共享 deadline 自测 helper。

**今日 Mathieu 公布的 v11 收敛计划（按 patch 摘录）**：

- **patch 03（记录持有带宽的 root domain）**：v11 在 `task_cpu()` 不在线时回退到 mask 中 active CPU；新增用例 `hotplug_asleep_setattr`（deadline 任务睡在已 offline CPU 上，无修复 `sched_setattr()` 返回 EBUSY）；对睡眠任务按 `dl_task_admit_cpu()` 检查，该场景带宽四舍五入为 0，故不写测试。
- **patch 05（root domain rebuild 自测）**：v11 的 `deadline_rebuild_test` 只在未隔离的 online CPU 上运行。
- **patch 13（rebuild 按实际运行 root domain 计数）**：v11 把「无 active CPU」检查排在 departed task 检查之后、在 `dl_departed_lock` 下；departed 任务记在随它记录的 CPU 上。
- **patch 16（最后 CPU 留在 root domain）**：v11 不再模拟 cpuset hotplug 遍历顺序，改为对留下任务却无 CPU 的 partition 向上找无自有 CPU 的最顶层 partition，若其任一 cpuset 中有 deadline 任务则拒绝 offline；新增 `hotplug_first_sibling_refused`、`hotplug_nested_partition_refused`、`hotplug_isolated_child_refused`。保留一个 known limit：检查只看 offline 时存在的任务，之后新进入的 deadline 任务仍可能被后续 hotplug 搬到别处而无空间检查；另增 `dl_task_holds_bw()` 跳过不被任何 root domain 计费的带宽（schedutil 场景），并修正注释/消息中「the same CPUs」的表述。
- **patch 18（自测）**：v11 传 0、按需 skip、设置相应字段。
- **patch 24（rtmutex 链 walk 自测）**：v11 在 `SCHED_FIFO` 被 EPERM 拒绝时跳过 `pi_chain_top_moves_rt`。
- **patch 25（deboost 重置 donor runtime）**：承认部分场景（睡在非 rt_mutex 上）会损失一部分 period、永不多得；把 period 搬到 wakeup 需要独立设计，v11 列为 known limit。
- **patch 26（睡眠中被 boost 的 throttled 任务 replenish）**：v11 对任何 boosted entity 记录 donor refill；deboost 启动任务自身 period；boost throttled owner 时立刻启动 donor period；deboost 恢复 owner 保存值并在 runtime 用尽时重新 throttle。
- **patch 28（进入 class 时 blocked 的 period 起点）**：过期 deadline waiter 为既有问题（v9 已发现，v7.4-rc2 同样排序）；v11 列为 known limit 并在 cover letter 向 Juri 提问。
- **patch 30（requeue 到 rt_mutex 的任务）**：v11 在 `__rt_mutex_start_proxy_lock()` trylock 前调用 `dl_proxy_block()`，对 deadline 为 0 或已过期的 boosted 任务启动 period，按 wakeup 规则调用 `update_dl_entity()`，并对 deadline 为 0 启动新 period。
- **patch 31（boost 自测）**：v11 在两条路径都 post `aslp_read_done`；错误路径用 `FUTEX_CMP_REQUEUE_PI` 唤醒 W 获得 `rq_pi`，并设置 `rq_cond`。
- **patch 35（参数变更时的 runtime 检查）**：v11 `dl_proxy_block()` 清除标记并用 `update_dl_entity()` 检查剩余 runtime；任务即使带相同参数进入 deadline policy 也获得该标记；重申 boost 从不把 waiter 的 deadline 给 owner。
- **patch 37（跨 dl_deadline 变更保留 period 起点）**：v11 `sched_setattr()` 保留进行中 period 的结束点，并把 deadline 移到 `period_start + 新 dl_deadline`；新增 `deadline_widened_asleep`（无修复时任务在 period 内拿到 10ms 而非剩余 2ms）；循环内对非 boosted entity 也把 deadline 置为 `period_start + dl_deadline`；新增 `deadline_grows_running`（无修复时 wakeup 后跑 69ms）与 `period_shrunk_throttled`（否则 refill 会打印 `DL replenish lagged too much`）。
- **patch 38（boost 无法在自身 reservation 上运行的 owner）**：v11 在 boost 时为 donor 启动 period（waiter 节点拿到该 deadline）；deboost 时重新 throttle 到自身下一 period 并在运行中 reschedule；恢复保存值；自身保存 period 结束后再启动自身 period；新增 `pi_owner_held_new_params`（无修复 waiter 103ms 才拿到锁而非 60ms 前）、`pi_owner_held_long`（无修复打印 replenish lagged too much）、`pi_owner_throttled_rival`（两 deadline 之间的 deadline 任务先跑，waiter 53ms 才拿到锁而非 35ms 前）。
- **patch 40（共享 selftest helper）**：v11 把新 header 加到 `LOCAL_HDRS`、删注释并用 `thread_time_ns()`。

## 版本演进与当前进展

*current_version: v10（2026-11-21，`<cover.1795207232.git.mathieu.desnoyers@efficios.com>`，40 补丁）*。

- **v9**（`<cover.1795181240.git.mathieu.desnoyers@efficios.com>`）：33 补丁，修 26 bug，回应 Sashiko AI 对 v8 的复审。
- **v10**（2026-11-21）：扩到 40 补丁、修 32 bug；新增 6 修复（patch 20/23/30/36/37/38）与 14 个用例，逐条消化 Sashiko AI 对 v9 的复审与 v9 遗留清单。当日 sashiko-bot 对 v10 逐补丁复审并在 patch 35/38 提出新发现。
- **2026-11-23（今天）**：Mathieu 发出 16 封回帖（对应 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 等）,逐条接受 sashiko-bot 的发现并说明 v11 改动与新增测试；v11 尚未正式发出。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：历史评审中持续关注 root domain / cpuset 顺序、deadline boost 语义与地基拆分，曾表态「starting to look good」；今日缓存未见 Juri 对 v10/v11 计划的新回复，Mathieu 明确将在 v11 cover letter 中就 patch 28 的过期 deadline waiter 问题向 Juri 提问。
- **Waiman Long（cpuset 维护者）**：前期待确认 cpuset offline 顺序边界；今日缓存未见新回复。Mathieu 在 patch 16 的 v11 计划中改为「向上找最顶层无 CPU partition 并拒绝 offline」，并在 `dl_task_holds_bw()` 等细节上进一步收敛。
- **sashiko-bot（AI review 机器人，非维护者）**：对 v10 逐补丁复审后，在 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 上提出问题；Mathieu 今日逐条答复，确认哪些将在 v11 修、哪些划为 known limit（patch 25/28）。
- 无 NAK。剩余焦点是 v11 对 patch 37/38 的实质修改（period_start / donor period / owner throttle 回溯）以及两个 known limit 是否可被 Juri 接受。

## 合入评估

*likelihood=high*。系列已按 Ingo/Juri 期望拆为「地基先行 + 本系列随上」两段，地基获 Juri 实测背书；v10 已系统性消化 AI 复审，今日 Mathieu 又把 sashiko-bot 对 v10 的剩余发现逐条落到 v11 计划（含 10 多个新 selftest 用例）。*blocking_issues*：① v11 尚未发出，patch 37/38/30/26 的修改需实际代码验证；② Juri 对 v11（尤其 patch 28 known limit / patch 38 boost 语义）的确认；③ cpuset offline 顺序边界仍需 Waiman/cpuset 侧确认。*next_action*：Mathieu 发出 v11 并附新增测试；Juri 复审（含 cover letter 问题），Waiman 确认 cpuset 边界后由 Ingo 收取。

## 效果评估

正确性修复，无性能基准。可观测数字来自测试矩阵（v10 cover）：141 个用例在 20 个 QEMU guest（4-8 vCPU）全过、lockdep 无警告；3 个 kmemleak guest 无泄漏；40 补丁各自独立可编译。今日 v11 计划中给出若干新用例的「无修复」失败数值：`deadline_widened_asleep` 10ms vs 剩余 2ms；`deadline_grows_running` wakeup 后跑 69ms；`pi_owner_held_new_params` waiter 103ms 拿锁（期望 <60ms）；`pi_owner_throttled_rival` 53ms 拿锁（期望 <35ms）。均为作者/复审方自测数据，非第三方独立复现。

## 我可以参与的点

- **review**：重点核对 v11 对 patch 37（`period_start` 与 `dl_deadline` 变更）、patch 38（donor period 启动/恢复与 re-throttle）以及 patch 26/30 的修改是否自洽；审阅两个 known limit（patch 25/28）是否可接受。
- **testing**：在 PREEMPT_RT、CONFIG_CPUSETS=n、isolcpus=domain、sched_ext/服务器场景等组合上复跑 `deadline_bw_test`/`deadline_rebuild_test`，重点验证 patch 13（打内核）、patch 21-23（rtmutex 链 walk donor UAF）、patch 37/38 的新用例。
- **discussion**：提供 cpuset offline 顺序与 `dl_task_admit_cpu()` 边界判断，回答 Mathieu 在 patch 16/03 计划中的疑问；对 patch 28 过期 deadline waiter 给 Juri 的 cover letter 问题提供分析。

## 参考链接

- lore thread（v10 cover）: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- v9 cover: https://lore.kernel.org/all/cover.1795181240.git.mathieu.desnoyers@efficios.com/
- patch 03 回复: https://lore.kernel.org/all/08e953d4-9960-4855-a1fb-1a6127b993e5@efficios.com/
- patch 16 回复: https://lore.kernel.org/all/20fa7629-357d-424a-b054-9206fd486315@efficios.com/
- patch 37 回复: https://lore.kernel.org/all/8c0ef611-4037-4797-9c73-ab12edc8cc3b@efficios.com/
- patch 38 回复: https://lore.kernel.org/all/6a09b614-b136-4fff-931a-f169a530ae5f@efficios.com/
- patch 30 回复: https://lore.kernel.org/all/1ae1a1ad-7b1f-4d5b-82ec-873815f6009e@efficios.com/
- patch 40 回复: https://lore.kernel.org/all/811dd17c-6f92-4efd-ab97-6b65e468c600@efficios.com/
