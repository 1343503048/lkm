---
id: sched-20261214-004
date: '2026-12-14'
subject: 'sched/rt: Do not account migrate-disabled tasks as pushable'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <20261113160655.2909479-1-mgorman@techsingularity.net>
lore_url: https://lore.kernel.org/all/20261113160655.2909479-1-mgorman@techsingularity.net/
authors:
- Mel Gorman
maintainers_involved: []
current_version: v3
patch_series:
- version: v1
  msgid: <20261110232057.4144723-2-mgorman@techsingularity.net>
  date: '2026-11-10'
  summary: 单补丁修正 migrate-disabled 任务被计入 RT pushable 导致无效 pull IPI；尝试改 nr_cpus_allowed
    语义
  review_outcome: Peter 定位到 2020 重构遗留错误并认为改 nr_cpus_allowed 不 trivial，改为撒 is_migration_disabled()
- version: v3
  msgid: <20261113160655.2909479-1-mgorman@techsingularity.net>
  date: '2026-11-13'
  summary: 按保留 RT_PUSH_IPI + 多撒 is_migration_disabled() 方向收敛，保留 !RT_PUSH_IPI pull
    路径
  review_outcome: 12-14 Austin Schuh 实测 PREEMPT_RT 下 v3 未消除 stall（318/314/313 vs tip
    303/319/305），IPI 大降但 fallback 缺失，建议与 Josh 2/2 一起看
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v3 在 RT_PUSH_IPI（PREEMPT_RT 默认）下不解决 stall，需与 Josh 2/2 fallback 方案合并或说明
  - 无条件 is_migration_disabled() 检查会破坏 !RT_PUSH_IPI 路径当前 0 stalls 行为
  - 缺 maintainer 对实测数据的回应；v3 与 Josh 系列需协调
  next_action: Mel/Peter/Steven 对 Austin 数据表态，决定采用/合并 Josh 的 PUSH_IPI fallback 方案或在
    v4 中区分配置
contribution_opportunities:
- kind: testing
  description: 在 PREEMPT_RT（RT_PUSH_IPI）与 NO_RT_PUSH_IPI 下复跑 Austin reproducer，对比
    v3、Josh 2/2 单独/组合的 stalls/CAL/stopper
- kind: testing
  description: 验证 NO_RT_PUSH_IPI 上无条件加 is_migration_disabled() 是否复现 stall
- kind: review
  description: 评估 v3 与 Josh pick_next_pushable_task(pull) 方案的合并及 equal-priority loop
    回归风险
- kind: discussion
  description: 推动把 RT_PUSH_IPI 缺失 fallback 作为主问题，统一两条路径
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261111-002
- sched-20261112-009
- sched-20261113-017
- sched-20261118-006
- sched-20261119-002
- sched-20261120-016
tags:
- rt
- preempt
- regression
- arm64
- x86
title: 'sched/rt: Do not account migrate-disabled tasks as pushable'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-002-sched-rt-do-not-account-migrate-disabled-tasks-as-pushable.html">sched-20261111-002</a>：Mel Gorman 发补丁修 RT 类 pushable 记账缺陷（migrate-disabled 任务被计入 pushable → 其它 CPU 的 pull IPI 只找到推不动的任务）。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-009-sched-rt-do-not-account-migrate-disabled-tasks-as-pushable.html">sched-20261112-009</a> … <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-002-sched-rt-do-not-account-migrate-disabled-tasks-as-pushable.html">sched-20261119-002</a>：v2 单补丁，Peter Zijlstra 追根溯源定位到 2020 年 migrate-disable 重构里 `nr_cpus_allowed` 停止更新的 commit，表态「we got it wrong」；Mel 用 `WARN_ON_ONCE` 实测坐实。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-016-sched-rt-do-not-account-migrate-disabled-tasks-as-pushable.html">sched-20261120-016</a>：**修复方案收窄**——Peter 认为改 `nr_cpus_allowed` 语义需处理 `set_cpus_allowed_ptr()` 并发、不 trivial，「眼下最简单是到处撒 `is_migration_disabled()`」；Mel 长篇论证 `RT_PUSH_IPI` 检查必须保留（deadline 根本没有 PUSH_IPI），改 `nr_cpus_allowed` 语义会波及 `mm_init_cid`/`update_misfit_status`/`is_per_cpu_kthread` 等多处。
- sched-20261214（今天）：**Austin Schuh 给出 PREEMPT_RT 实测数据与 reproducer，强烈质疑 v3 在 `RT_PUSH_IPI` 下的有效性**——在 PREEMPT_RT（Jetson Orin，6.18.59-rt + 6.18.53 backport 的 `dae5c0292080`）上，spinlock_t 临界区被抢占的 FIFO 5 任务成为 migrate-disabled，`RT_PUSH_IPI`（PREEMPT_RT 默认）路径因 `dae5c0292080` 跳过 pinned 候选，只剩 `!RT_PUSH_IPI` 的 pull 路径能推走 `rq->curr`；结果 6 核中 2 核空闲时该任务仍最多等 133 ms，34 次测试 15 次超过 10 ms（revert `dae5c0292080` 后 0/10）。x86_64 4-CPU PREEMPT_RT QEMU（tip/sched/urgent da4a6f99fd04，20 秒运行）三组数据：tip 303/319/305 次 >5ms stall（最长 15.1 ms）、+v3 318/314/313（最长 15.4 ms，无改善）、`NO_RT_PUSH_IPI` / revert / Josh Lafleur 2/2 均 0 stalls；**v3 只把 x86 CAL push IPI 从 14568/14473 降到 1345/1208，没消除 stall**；Josh 的 2/2 同时消除 stalls 与大部分 IPI，且不复发 equal-priority loop； Austin 认为「`enqueue_pushable_task()` 里无条件加 `is_migration_disabled()` 会把同样 stall 带到 `!RT_PUSH_IPI` 路径」，建议把 v3 与 Josh 的系列放在一起看。无 Mel/Peter 回复。

## 背景与问题

migrate-disabled 任务仍被计入 RT pushable/rto_mask，其它 CPU 的 pull IPI 可能只找到推不动的任务。问题根源已查清：2020 年 migrate-disable 重构让 `nr_cpus_allowed` 在该路径停止更新，属历史遗留错误。讨论从「是否错」转入「怎么修才安全」：Peter 主张多撒 `is_migration_disabled()`，Mel 强调 `RT_PUSH_IPI` 检查必须保留（deadline 没有 PUSH_IPI）。

今天 Austin Schuh 补上 PREEMPT_RT 的实测视角：RT 场景下任务在 `spinlock_t` 临界区内被抢占即 migrate-disabled，而 PREEMPT_RT 默认启用 `RT_PUSH_IPI`；自 `dae5c0292080 ("sched/rt,dl: Skip migrate-disabled tasks when picking a push candidate")` 起 PUSH_IPI 路径跳过 pinned 候选，原本 `!RT_PUSH_IPI` pull 路径 + stopper 推走 `rq->curr` 的 fallback 成为唯一让 pinned 任务运行的手段，但在 PREEMPT_RT 默认配置下这条 fallback 已经不可用——pinned 任务要等 `rq->curr` 主动睡眠。问题在 Jetson Orin 的 6.18.59-rt 上可稳定复现（FIFO 6 CPU hog 以 15 ms 突发运行、FIFO 5 受害者经 loopback 发 UDP、每核 FIFO 1 ticker 模拟 IRQ 线程）：6 核中 2 核空闲，受害者仍等待至多 133 ms；15/34 次运行超过 10 ms，而 revert `dae5c0292080` 后 0/10。对应的 equal-priority loop（"seiji" 模式）也可复现，`dae5c0292080` 被 revert 后等待/卡住并伴随大量 stopper/IPI。由此引出的核心争议是：以「减少无效 push IPI」为目标的 `dae5c0292080` 与只修 pushable 记账的 v3，是否会以 RT 延迟恶化/无法推走 pinned 任务为代价。

## 技术方案

- **此前方案（v3 前）**：在 pushable 记账与候选选择中点名 `is_migration_disabled()` 任务，避免无效 pull IPI；Mel 单补丁 v1/v2 尝试直接改 `nr_cpus_allowed` 语义但被 Peter 判定不 trivial，最终收窄为保留 `RT_PUSH_IPI` 并到处加 `is_migration_disabled()` 检查。v3（2026-11-13）按此方向发出，同时在 `!RT_PUSH_IPI` 下保留 pull 路径（可从 Austin 描述「The !RT_PUSH_IPI pull path you kept」得知）。
- **Austin Schuh 今天的分析与系列对照**（`enqueue_pushable_task()` 加 `is_migration_disabled()` 后的行为）：
  - **PREEMPT_RT / `RT_PUSH_IPI`（默认）**：`dae5c0292080` 让 PUSH_IPI 选候选时跳过 pinned 任务，v3 未改变该行为 → migrate-disabled 受害者要等 `rq->curr` 睡眠，其它 CPU 空闲也帮不上；**v3 不解决 PREEMPT_RT 上的 stall**。
  - **`!RT_PUSH_IPI`**：pull 路径可找到 migrate-disabled 候选并触发 stopper 推走 hog（对应此前你看到的 WARN 在此配置下触发）。Austin 推断：若在 `enqueue_pushable_task()` 里**无条件** 加 `is_migration_disabled()`，会把同样的 stall 带到 `!RT_PUSH_IPI` 路径（该路径下 0 stalls 目前正依赖 pinned 任务留在 pushable 列表中）。
  - **Josh Lafleur 的 2/2 (`sched/rt: Restore the PUSH_IPI fallback for migration disabled next_task`, 2026-11-23)**：对 PUSH_IPI 路径保留 pinned 候选并允许 queued stopper 目标通过 head 检查，实测 `stalls` 0/281、0/298，CAL 4492/4612、stopper 281/302，且不复发 `dae5c0292080` 的 equal-priority loop；Austin 建议把 v3 与 Josh 的两补丁放在一起评估。
  - **实测汇总（x86_64 4-CPU PREEMPT_RT QEMU，tip/sched/urgent da4a6f99fd04，20s）**：受害者 >5ms stall：tip 303/319/305（最长 15.1 ms）、+v3 318/314/313（最长 15.4 ms）、tip + `NO_RT_PUSH_IPI` 0/0/0（最长 2.7 ms）、+v3 + `NO_RT_PUSH_IPI` 0/0/0（最长 3.0 ms）、+revert `dae5c0292080` 0/0/0（最长 2.2 ms）、+Josh 2/2 0/0/0（最长 1.5 ms）。IPIs/stopper：tip 298/299 stalls、CAL 14568/14473、stopper 192/200；+v3 288/308 stalls、CAL 1345/1208、stopper 208/185；`NO_RT_PUSH_IPI` 0 stalls、CAL 1485/1777、stopper 850/868；revert 0 stalls、CAL 2497/2631、stopper 869/833；Josh 2/2 0 stalls、CAL 2664/2325、stopper 886/849。equal-priority loop（"seiji"）：tip waited-out/stuck 313/314、330/331，CAL 17417/18114，stopper 1/2；+v3 310/311、316/317，CAL 1486/1474，stopper 4/2；revert 325/326、311/312，CAL 17744/17003，stopper 14296/13626；Josh 2/2 0/281、0/298，CAL 4492/4612，stopper 281/302。

## 版本演进与当前进展

*current_version: v3（2026-11-13，`<20261113160655.2909479-1-mgorman@techsingularity.net>`）*。

- v1/v2（2026-11-11/12）：Mel 提出 migrate-disabled 任务被计入 pushable 的问题，Peter 追根溯源确认历史错误；讨论收窄为保留 `RT_PUSH_IPI` + 加 `is_migration_disabled()` 检查。
- v3（2026-11-13）：按收窄方向发出；11-18/11-19 有少量讨论（Peter/Mel）。
- **2026-12-14（今天）**：Austin Schuh 在 v3 线程回复（回复 Mel 11-20 的 `<av9x3iMaKhtByVzM@techsingularity.net>`），给出 PREEMPT_RT 实测、reproducer 与 v3/Josh 2/2/`NO_RT_PUSH_IPI`/revert 的对照数据，指出 v3 在默认 `RT_PUSH_IPI` 的 PREEMPT_RT 上无效且无条件检查会伤及 `!RT_PUSH_IPI`；无新版本、无作者/维护者回复。

## Maintainer 意见与讨论焦点

- **Austin Schuh（PREEMPT_RT 用户/测试者）**：今天给出完整数据与论证——v3 未改善 PREEMPT_RT 下的 stall（甚至略增），根因是 `dae5c0292080` 在 `RT_PUSH_IPI` 路径跳过 pinned 候选；建议与 Josh Lafleur 的 2/2 一起看（Josh 同时消除 stall 与大部分 IPI 且不复发 loop）；提醒不要无条件在 `enqueue_pushable_task()` 加 `is_migration_disabled()`，否则 `!RT_PUSH_IPI` 路径的 0 stalls 会丢失；认为两条路径需统一考虑。其分析与 reproducer 由 LLM coding agent（Claude）辅助完成并经本人 review，Orin 数字来自自有硬件。
- **Mel Gorman（作者，技术方向原提议者）**：本日缓存无回复；此前坚持 `RT_PUSH_IPI` 检查必须保留（deadline 无 PUSH_IPI）并反对改 `nr_cpus_allowed` 语义。
- **Peter Zijlstra（RT/调度维护者）**：本日缓存无新表态；此前主张「多撒 `is_migration_disabled()`」并认为改 `nr_cpus_allowed` 不 trivial。此前 11-19 在 `RT_PUSH_IPI` 配置下观察到 WARN，与 Austin 的「NO_RT_PUSH_IPI 下 stopper 推走 hog 才会触发该 WARN」解释一致。
- **Josh Lafleur（Zipline，另一系列作者）**：其 2 补丁系列（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-008-sched-rt-restore-the-push-ipi-fallback-for-migration-disable.html">sched-20261124-008</a>）在 Austin 的数据中表现最好；两系列尚未合并讨论。
- 无 NAK；核心未决分歧：是否应恢复/保留 PUSH_IPI 对 pinned 候选的 fallback（Josh 路线），而不是仅从 pushable 记账中排除 migrate-disabled 任务（Mel/v3 路线）；以及无条件 `is_migration_disabled()` 检查对 `!RT_PUSH_IPI` 的反作用。

## 合入评估

*likelihood=medium*。问题本身（migrate-disabled 任务被计入 pushable 导致无效 IPI）早已被 Peter/Mel 确认，v3 方向（撒 `is_migration_disabled()` 并保留 `RT_PUSH_IPI`）在减少 IPI 上有效（CAL 14568→1345），但今日 PREEMPT_RT 实测显示它并未修复 RT 延迟：在默认 `RT_PUSH_IPI` 下 pinned FIFO 任务仍被 hog 阻塞至多 133 ms，甚至 stall 次数与 tip 相当；而 Josh Lafleur 的 2/2 与 revert `dae5c0292080` 均能让 stall 归零，说明真正的问题是 PUSH_IPI 路径丢失了对 pinned 候选的 fallback。社区可能要求 v3 与 Josh 的系列合并或由后者取代。*blocking_issues*：① v3 在 `RT_PUSH_IPI`（PREEMPT_RT 默认）下不解决 stall，需说明是否接受或与 Josh 系列合并；② 无条件 `is_migration_disabled()` 会破坏 `!RT_PUSH_IPI` 路径当前 0 stalls 的行为；③ 无 maintainer 对 v3 与实测数据的回应；④ 两系列（v3 与 Josh 2/2）需协调统一。*next_action*：Mel/Peter/Steven Rostedt 对 Austin 的数据给出表态，决定是采用 Josh 的 PUSH_IPI fallback 路线、合并两系列，还是在 v4 中区分 `RT_PUSH_IPI`/`!RT_PUSH_IPI` 配置并保留 stop fallback。

## 效果评估

今天有完整的实测数据（x86_64 4-CPU PREEMPT_RT QEMU、tip/sched/urgent `da4a6f99fd04`、20 秒运行；另 Jetson Orin 6.18.59-rt）：受害者 >5ms stall 次数 tip 303/319/305、+v3 318/314/313、`NO_RT_PUSH_IPI` 0/0/0、+v3+`NO_RT_PUSH_IPI` 0/0/0、revert `dae5c0292080` 0/0/0、Josh 2/2 0/0/0；x86 CAL push IPI tip 14568/14473、+v3 1345/1208、`NO_RT_PUSH_IPI` 1485/1777、revert 2497/2631、Josh 2/2 2664/2325；stopper runs 见技术方案表。Orin 上 15/34 次运行 >10 ms（最长 133 ms），revert 后 0/10。equal-priority loop（"seiji"）数据见技术方案表。结论：v3 显著减少 IPI 但不消除 stall；Josh 2/2 与 revert 同时消除 stall 且不复发 loop。

## 我可以参与的点

- **testing**：在 PREEMPT_RT（`RT_PUSH_IPI` 默认）与 `NO_RT_PUSH_IPI` 两种配置下分别复跑 Austin 的 reproducer（FIFO 5 受害者 + FIFO 6 hog 15ms 突发 + 每核 FIFO 1 ticker），验证 v3 与 Josh 2/2 单独/组合的 stalls、CAL、stopper 数据，并把结果回帖。
- **testing**：验证 Austin 的推断「无条件 `enqueue_pushable_task()` 加 `is_migration_disabled()` 会把 stall 带到 `!RT_PUSH_IPI`」——在 `NO_RT_PUSH_IPI` 上构造可运行的检查补丁并实测。
- **review**：评审 v3 与 Josh 2/2 能否合并：评估 `pick_next_pushable_task(pull)` 的 pull 参数方案与 `is_migration_disabled()` 记账方案的语义边界（deadline 无 PUSH_IPI、equal-priority loop 回归）。
- **discussion**：在列表推动把 `dae5c0292080` 在 `RT_PUSH_IPI` 下的 fallback 缺失作为主问题处理，明确 `!RT_PUSH_IPI` 与 `RT_PUSH_IPI` 两条路径应统一。

## 参考链接

- Austin Schuh 的 PREEMPT_RT 实测与大表（今天）: https://lore.kernel.org/all/20261214074515.3753383-1-austin.linux@gmail.com/
- Mel Gorman 被回复邮件（11-20）: https://lore.kernel.org/all/av9x3iMaKhtByVzM@techsingularity.net/
- v3（被回复的系列）: https://lore.kernel.org/all/20261113160655.2909479-1-mgorman@techsingularity.net/
- Josh Lafleur 的 2 补丁系列 cover（11-23）: https://lore.kernel.org/all/20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com/
- v2 线程中 Peter 的根因分析: https://lore.kernel.org/all/20261112153120.GU1779021@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
