---
id: sched-20261205-005
date: '2026-12-05'
subject: 'sched/deadline: Hold a reference on the deadline donor of a boosted task'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1796296313.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved:
- Peter Zijlstra
- Juri Lelli
- Sebastian Andrzej Siewior
current_version: v14
patch_series:
- version: v13
  msgid: <cover.1796146461.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-02'
  summary: 36 补丁：PI 部分拆出，Juri 点名的 1-5 排前，新增 31-35 修 departed task rebuild；Juri R-b
    patch 1-4
  review_outcome: Juri 对 patch 5 提替代设计与两项独立修复；sashiko 报 12 项
- version: v14
  msgid: <cover.1796296313.git.mathieu.desnoyers@efficios.com>
  date: '2026-12-03'
  summary: 39 补丁：按 Juri 评审新增 patch 5-8 并重写原 patch 5，patch 1 保持 R-b；今日讨论暴露 WARN 可构造、stale
    donor 致 deadline miss、sashiko 递归锁
  review_outcome: Peter 质疑 WARN；Mathieu 承认并计划删 WARN；Sebastian 警告持锁 printk；Mathieu
    复现指出 v14 与删 WARN 均不能修 stale donor 问题
upstream_commit: null
fixes_commit: 2279f540ea7d
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - stale donor / top waiter 无参数 fallback 导致 owner deadline=now 且无 runtime（实测 2/3
    错过截止期），v14 与删 WARN 均不能修
  - WARN_ON_ONCE 可被正确写者构造触发，且持 rq lock printk 在非 nbcon console 下危险
  - sashiko 报 dl_replace_donor() 中 put_task_struct() 递归 rq lock 未回应
  - v14 其余补丁仍待复审收取
  next_action: Mathieu 设计修复 stale donor 与无参数 replenish 的方案（可能涉及 rtmutex walk）并发出 v15，同时删
    WARN、更新 changelog 三处错误描述；Peter/Juri 复核后由 Ingo 收取
contribution_opportunities:
- kind: testing
  description: 在单/多 CPU QEMU 复跑 PI futex 链 + 第三个 deadline 负载场景，量化 v14/v15 的 deadline
    miss 率与 donor/refill 日志
- kind: review
  description: 审阅 stale donor 修复应改 rt_mutex_adjust_prio_chain 终止条件还是立即 deboost，以及
    dl_replace_donor 的锁顺序
- kind: discussion
  description: 回应 top waiter 无 deadline 参数时 replenish_dl_entity() 的行为应如何处理，并评估 stable
    依赖链
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 4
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
tags:
- deadline
- proxy_execution
- rt
title: 'sched/deadline: Hold a reference on the deadline donor of a boosted task'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a>：Mathieu Desnoyers 的 v2（21 补丁）在 Juri Lelli 此前 4 个 sched/urgent 修复之上再修 17 个 SCHED_DEADLINE 带宽记账 bug（其中 3 个可直接打死内核），带自测与 sched_debug；Ingo 要求「严格只含 -stable 可回退修复的子集」。
- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261106-001</a>、<a class="article-ref" href="/lkm/2026/11/07/sched-20261107-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261107-002</a>、<a class="article-ref" href="/lkm/2026/11/08/sched-20261108-003-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261108-003</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261109-001</a>、<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-009-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261110-009</a>：v3（24 补丁）→ v4（26）→ v5（29），Juri 持续评审，对 deadline boost 补丁存疑并给 bandaid 备选。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a>：拆分落地，地基子集独立成系列「first bandwidth accounting fixes and selftests」，一天内迭代 v1→v3（17 补丁）。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>：第二系列（33 补丁，v7 其余部分）一天内发出 v8 与 v9。v9 修正 Sashiko AI 对 v8 的复审发现并新增 4 个自测用例。本系列单独修 26 个 SCHED_DEADLINE bug，其中 1 个可直接打死内核（patch 13）、2 个让 rtmutex 链 walk 的 owner 持有可退出的 donor 从而读已释放内存（patch 20/21，UAF）。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：v10 发出（40 补丁，+11432/-531 行），覆盖 Sashiko AI 对 v9 的复审发现，新增 6 个修复与 14 个自测用例（累计修 32 个 bug）；sashiko-bot 当日对 v10 逐补丁复审并在 patch 35/38 提出新的 Medium/High 发现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审，对 patch 03/05/13/16/18/24/25/26/28/30/31/35/37/38/40 逐条答复「Yes」并列出 v11 计划修复点、新增用例；若干问题标记为 known limit。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-018-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261127-018</a>：v12 发出（43 补丁），同日 Mathieu 回帖答复 sashiko-bot 对 v11 的 13 条审阅意见并列出 v12 改动；v12 patch 01 又被 sashiko-bot 报 2 个 Medium 发现。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261128-001</a>：系列推进到 v12（43 补丁），本日缓存收到 sashiko-bot 对 v12 的 10 封逐补丁复审，共提出 19 项潜在问题（17 Medium + 2 Low），落在 deadline boost 状态机、departing constrained task 的 timer 与带宽释放、blocked/requeued deadline 任务的 period/deadline 初始化以及自测边界；Mathieu 当日尚未回帖。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：**v13 发出（36 补丁，+12478/-539）**。最大变化是按 Juri 要求把大部分 priority inheritance 改动拆到独立后续系列，只剩 patch 1/2（修 PI 相关后果）留在本系列；新增 patch 31–35 修 rebuild 期间离开 class / 死亡任务的带宽计数并加 warning；按 Juri 给的顺序把 5 个仅依赖 first series 的修复排在最前（1–5）。Mathieu 同时对 v12 的 sashiko 复审逐条回复；随后 sashiko-bot 对 v13 再审，在 9 个补丁上报出 12 项问题（Mathieu 当日回帖逐条确认并计划在 v14 修）；Juri 给 patch 1 与 patch 2/3/4 **Reviewed-by**，并对 patch 5 给出两条独立修复建议与一个更简洁的替代思路。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-005-sched-deadline-hold-a-reference-on-the-deadline-donor-of-a-b.html">sched-20261205-005</a>（今天）：**v14 已发出（39 补丁，01/39 即本补丁）**。本线程中 **Peter Zijlstra 质疑 `WARN_ON_ONCE()` 可被正确写者构造触发**（高频 `pthread_cancel()` + 高优先级 boost 链），**Mathieu 承认可触发**并计划下一版删掉 WARN、保留 8 次读取上限；**Sebastian Andrzej Siewior 提醒持 rq lock 的 printk 很危险**（console 非 nbcon 时）。**Mathieu 随后用单 CPU 复现揭示更严重问题**：donor 变更时链下 owner 保留旧 donor，top waiter 无 deadline 参数时 fallback 会让 owner 每 tick 得到 `deadline=now`、无 runtime，实测 3 个 deadline 任务中 2 个错过截止期，且此问题**v14 与「删 WARN」都不能修**。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a> 等 13 篇）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 记账边界缺陷，按 Ingo 的「修复在前、stable 可截取」原则拆分系列：地基修复已成独立 first series，本系列是其余部分，覆盖 root domain 重建/迁移带宽归属、cpuset 附着同步、partition/isolcpus=domain 语义、rtmutex 链 donor 生命周期、deadline boost 记账与参数变更。v13 定位了大量带宽记账 bug（3 个严重后果：rebuild 触发 `BUG_ON()`、owner 保留已退出任务作 donor 导致 refill 读已释放内存、任务可能永不运行），v14 在此基础上按 Juri 对 v13 patch 5 的评审拆出 patch 5–8、扩充到 39 补丁。

今日讨论的是 v14 patch 01/39 `Hold a reference on the deadline donor of a boosted task` 本身（前身即 v13 patch 1，已有 Juri 的 `Reviewed-by`）。该补丁要解决的背景：自 commit `2279f540ea7d ("sched/deadline: Fix priority inheritance with multiple scheduling classes")` 起，`rt_mutex_setprio()` 把 top waiter 的 donor 拷给 owner，链上每个 owner 都指向链头的 deadline 任务；`pi_top_task` 是普通指针，top waiter 已阻塞不能退出，但链上更靠后的 donor 没有此保证——当它停止等待时，由 chain walk 修正下面的 owner，而 walk 可能在发起者上下文被抢占，donor 可以在此之前退出：

```
P         O              M                          W

locks L3  locks L2       locks L1
          blocks on L3
                         blocks on L2
                                                    blocks on L1
                                                      M, O, P get W's parameters
                         times out on L2
                           O deboosted
                           walk from O: preempted
                                                    times out on L1
                                                      M not blocked: no walk
                                                    exits
runs out of runtime
  refill reads P->dl.pi_se:
    W's freed task_struct
```

P 会继续在已释放 task_struct 的参数上运行，直到 M 的 walk 到达它。设置 deadline 任务需要 CAP_SYS_NICE，但 `FUTEX_LOCK_PI` 超时不需要权限；此路径由读码发现，未复现。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a> 的 v13 方案）v13 为 36 补丁：1–5 仅依赖 first series（1 `Hold a reference on the deadline donor of a boosted task`、2 `Replenish a throttled task boosted while asleep`、3 64 位带宽除法、4 0-lag time 从下一 period 计、5 departing constrained task 保留到下一 period）；6–11 root domain 重建；12–17 cpuset attach；18–23 root domain 语义；24 extra_bw；25–30 参数变更；31–35 rebuild 期间 departed task 计数；36 自测 helper。

v14（39 补丁，基于 first series 并叠上其更新后的 patch 10）相对 v13 的改动（cover「Changes since v13」）：按 Juri 对 v13 patch 5 的评审新增 patch 5–8（5 `check_dl_overrun()` 无 rq lock 清 `dl_overrun`；6 `sched_dl_overflow()` 对 0-lag 前回归任务重复计旧带宽；7 `inactive_task_timer()` 不再动已回 class 且 active 的任务；8 按 Juri 建议重写为在 0-lag time 归还带宽、constrained task 保留 deadline 且无 runtime，去掉自重启 timer 与 `dl_inactive_pending`）；v13 的 6–36 变为 9–39；patch 21/22/23/25/26/31/33/34/35 等按 Juri 评审与 Sashiko 复审调整（如 patch 22 配合 proxy execution `Invoke migrate_task_rq() on proxy-migration` 保留 blocked 任务带宽在原 root domain；patch 34/35 用新 `dl_task_count_cpu()` 选 CPU）。patch 1（本线程 01/39）保持 Juri `Reviewed-by`。

**今日 patch 01/39 的机制细节**（v14 patch 正文）：

- 为每个 donor 是另一任务的 task 持有 donor 的引用；`dl_set_donor()` 把 top waiter 的 donor 赋给任务，`dl_clear_donor()` 结束 boost，两者转移引用。迟到的 walk 仍可能让 P 暂时跑在已退出 donor 的参数上，但现在读的是有效内存。
- 四个实现细节：(1) `dl_set_donor()` 不带 waiter 锁读 donor，其他 CPU 可同时改并放掉最后一个引用，因此用 `tryget_task_struct()`，失败就重读；(2) 失败意味着另一 CPU 存了更新 donor（前提是所有 `pi_se` 写者都持有新 donor 引用），为防写者破坏规则导致死 donor 在关中断下无限失败，读 8 次后停止、warn、改用 top waiter 自身作 donor（它阻塞不会退出）；(3) `dl_set_donor()` 可能对刚失去最后一个引用的 donor 调 `tryget_task_struct()`，所以持 rq lock 期间 task_struct 必须可读——`put_task_struct()` 自 v6.17 起经 `call_rcu()` 释放（commit `8671bad873eb`），更早 stable 需先回退该 commit，早于 v6.12 还需 `tryget_task_struct()`（commit `a8532fac7b5d`）；(4) `__dl_clear_params()` 不再 reset donor，`init_dl_entity()` 为新任务重置。
- 标签：`Fixes: 2279f540ea7d`、`Reviewed-by: Juri Lelli`、`Cc: stable@kernel.org # 6.16.x and older: 8671bad873eb: sched: Do not call __put_task_struct() on rt if pi_blocked_on is set`。

**今日讨论引出的修正方向**：删掉 `WARN_ON_ONCE()`、保留 8 次读取上限，并把注释/changelog 中的 fallback 描述为「罕见但正常路径」；但 Mathieu 后续复现表明真正的问题是 donor 变更时链下 owner 保留旧 donor，以及 top waiter 无参数时 fallback 产出的 `deadline=now`/无 runtime，需要另行修复（详见下节）。

## 版本演进与当前进展

*current_version: v14（2026-12-03，`<cover.1796296313.git.mathieu.desnoyers@efficios.com>`，39 补丁；本线程为 01/39 `<22d46c764dc269349e9d1cbb90c880d349974d2a.1796296313.git.mathieu.desnoyers@efficios.com>`）*。

- 2026-11-05 → 2026-11-28：v2 拆出 first series、v3–v12 迭代，Juri 逐版评审、sashiko-bot 逐补丁复审（各日详情见 TL;DR 所列旧文）。
- 2026-12-02：v13 发出（36 补丁），Juri 给 patch 1–4 `Reviewed-by`、对 patch 5 提两条独立修复与替代思路；sashiko 报 12 项；作者确认 v14 修（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>）。
- 2026-12-03：v14 发出（39 补丁）；同日 sashiko-bot 对 v14 01/39 报 Medium「recursive rq lock via put_task_struct() in dl_replace_donor()」。
- 2026-12-05（今天）：Peter 质疑 WARN 可构造；Mathieu 承认并计划删除 WARN；Sebastian 提醒持 rq lock printk 风险；Mathieu 进一步给出单 CPU 复现，指出 v14 与删 WARN 均不能修复 stale donor / `deadline=now` 问题，并指出 patch changelog 三处描述有误；无新版本补丁发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：质疑这个 WARN 可被正确写者构造触发——「All this takes is for a high frequency pthread_cancel() or somesuch... Create a ton of high prio tasks, get them involved in a boost chain and cancel them.」认为会触发 WARN 是坏事。
- **Mathieu Desnoyers（作者）**：承认「Correct writers can trigger it」——每次 `tryget_task_struct()` 失败都是一个被写者替换后退出 donor，足够多 donor 快速进出时 8 次读可连续失败；慢读者（如被抢占的 vCPU）更容易。说明 fallback 本身安全（top waiter 阻塞不能退出）。计划下一版删 `WARN_ON_ONCE()`、保留 8 次读上限。随后补充更严重发现：链上 top waiter 常是 boosted SCHED_OTHER、本身无 deadline 参数，fallback 后 `replenish_dl_entity()` 找不到参数，给 owner `deadline=now` 且无 runtime，每个 tick 如此，owner 会抢在 CPU 上所有 deadline 任务前运行；同样状态在无 fallback 时也会发生（blocked boosted 任务 donor 变更， owners below 保留旧 donor，blocked 任务 prio -1 且 `dl.deadline` 睡眠期间不变，`rt_mutex_adjust_prio_chain()` 在 step [3] 没看到变化就停止，走不到下面的 owner）。单 CPU 复现：O、M 为 SCHED_OTHER，A（10ms/100ms）与 B（20ms/200ms）为 SCHED_DEADLINE，L1/L2 为 PI futex；从 A 的 0-lag time 到 O 释放 L2，第三个 deadline 任务（每 50ms 跑 3ms、deadline 50ms）3 个 job 中有 2 个错过截止期；对照组 A 超时后仍存活则全部满足。debug printk 确认了 M/O 的 donor 与 O 的 refill。上游也在 M 处停止（本系列未改 rtmutex.c），上游 O 会读 A 的已释放 task_struct（仅读码，未运行）。patch 1 修掉了 UAF，但 changelog 三处不对：「for a while」（owner 会一直保留已退出 donor 直到释放锁）、「The boost is then only less accurate」（top waiter 无参数时不成立）、「it needs a walk preempted at the right step」（上述场景不需要）。结论：**v14 与删 WARN 都无法修复此问题**。
- **Sebastian Andrzej Siewior（RT 维护者）**：提醒「all printks with the RQ held can be deadly if the console is not nbcon」——支持不要在该路径保留 WARN/printk。
- **Juri Lelli**：本日未新发言；patch 1 仍带其此前 `Reviewed-by`。
- 分歧/未决：如何修 stale donor（owner 继续持有已退出 donor 直至释放锁）与 `replenish_dl_entity()` 无参数路径（是否改走 deboost/重读 donor walk，或需改 rtmutex.c 的 walk 终止条件）；sashiko 的递归 rq lock 报告亦未回应。

## 合入评估

*likelihood=medium*。v14 patch 1 有 Juri 的 `Reviewed-by` 且长期评审已收敛大部分补丁，但今日出现三层新问题：WARN 可被正常写者触发且持 rq lock printk 危险（相对易修）、更关键的 stale donor 导致 `deadline=now`/错过截止期（作者明确说 v14 与删 WARN 都无法修复，且上游同样存在）、sashiko 报的 `put_task_struct()` 递归 rq lock。*blocking_issues*：① stale donor / top waiter 无参数 fallback 的修复方案未定（作者认为 v14 与删 WARN 均不够）；② 需删 WARN 并说明 fallback 语义，同时处理持 rq lock printk 风险；③ sashiko Medium「recursive rq lock via put_task_struct() in dl_replace_donor()」未回复；④ v14 其余补丁仍待复审与收取。*next_action*：Mathieu 设计修复 stale donor 与无参数 replenish 的方案（可能涉及 rtmutex walk），发出 v15 并更新 changelog/注释；Peter/Juri 复核 UAF 修复与性能/正确性影响后由 Ingo 收取。

## 效果评估

作者今日给出单 CPU VM 复现数据（proxy execution 开与关均复现，v14）：A（10ms/100ms）持 L1 带超时，M 阻塞在 L2、O 阻塞在 L3，第三个 deadline 任务每 50ms 跑 3ms、deadline 50ms；从 A 的 0-lag time 到 O 释放 L2 期间，**3 个 job 中有 2 个错过 deadline**；对照组让 A 超时后存活，则**无 job 错过**。debug printk 确认了 M/O 的 donor 与 O 的 refill 行为。属正确性/延迟问题，无吞吐 benchmark；pthread_cancel 构造 WARN 为 Peter 的推测性分析（未见复现数据），8 次 tryget 失败为 Mathieu 的理论分析。

## 我可以参与的点

- **testing**：在单 CPU（及多 CPU）QEMU/virtme-ng 上复跑作者的 PI futex 链场景（O/M SCHED_OTHER + A/B SCHED_DEADLINE + 第三个 deadline 负载），量化 v14/v15 下 deadline miss 率与 donor/refill 日志，验证 stale donor 修复前后 2/3 miss 是否归零。
- **review**：审阅 stale donor 修复是否应改 `rt_mutex_adjust_prio_chain()` 的终止条件或让 owner 在 donor 退出时立即 deboost；并核对 `dl_set_donor()` 删除 WARN 后与 `put_task_struct()` 递归 rq lock（dl_replace_donor）的锁顺序。
- **discussion**：在列表回应作者关于「top waiter 无参数时 replenish_dl_entity() 给出 deadline=now 且无 runtime」应如何处理的开放问题，并评估 `Fixes: 2279f540ea7d` 与 `Cc: stable # 6.16.x and older` 的 stable 依赖链（8671bad873eb、a8532fac7b5d）。

## 参考链接

- v14 cover（含 Changes since v13）: https://lore.kernel.org/all/cover.1796296313.git.mathieu.desnoyers@efficios.com/
- v14 patch 01/39（本线程）: https://lore.kernel.org/all/22d46c764dc269349e9d1cbb90c880d349974d2a.1796296313.git.mathieu.desnoyers@efficios.com/
- v13 cover: https://lore.kernel.org/all/cover.1796146461.git.mathieu.desnoyers@efficios.com/
- sashiko 对 v14 01/39 的报告（Medium）: https://lore.kernel.org/all/sashiko-outbox-248140@kernel.org/
- Peter Zijlstra 质疑 WARN 可构造: https://lore.kernel.org/all/20261204172648.GY2668804@noisy.programming.kicks-ass.net/
- Mathieu 承认可触发并计划删 WARN: https://lore.kernel.org/all/3de69426-43c6-4fd0-9f21-d87df7463e2e@efficios.com/
- Sebastian 提醒持 rq lock printk 危险: https://lore.kernel.org/all/20261204182305.mcwMVU1F@linutronix.de
- Mathieu 单 CPU 复现与「v14 不能修」结论: https://lore.kernel.org/all/4ec655f5-d309-4db4-8544-f3600feff80a@efficios.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
