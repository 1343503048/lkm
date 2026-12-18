# sched/rt: Restore the PUSH_IPI fallback for migration disabled next_task

## TL;DR

Josh Lafleur (Zipline) 发 2 补丁修复 migrate-disabled RT 任务长期滞留在 pushable 列表、push 失败导致 RT 延迟与 IPI 风暴的问题：当前 PUSH_IPI 路径因 `dae5c0292080` 在选候选时跳过 pinned（migrate-disabled）任务，且 `690e47d1403e` 在重新获取源 rq 锁后的 pushable-head 检查会拒绝已入队的 stopper 目标，使 `a7c81556ec4d` 引入的「stopper push 搬走正在运行的任务、让 pinned 任务本地运行」的 fallback 无法生效。patch 1 允许 queued stopper 目标绕过 head 比较，patch 2 只在 PUSH_IPI（pull）路径选 pinned 候选；作者在 PREEMPT_RT 环境用自建 4 任务场景测得最坏完成时间从 >10ms 降到约 6ms、缺失 deadline 10/1200→0/1200、每周期最大 IPI 190→64。现状：v1 刚发出，暂无 review。

## 背景与问题

- `a7c81556ec4d`（"sched: Fix migrate_disable() vs rt/dl balancing"）为「RT 平衡时无法 push migrate-disabled 任务」增加了 stopper push：搬走正在运行的任务，让 pinned 任务可在本 CPU 运行；PUSH_IPI 路径在选到 pinned 候选时也可触发同一 fallback。
- `690e47d1403e`（"sched/rt: Fix race in push_rt_task"）在 `find_lock_lowest_rq()` 释放并重取源 rq 锁后加了 `pick_next_pushable_task()` 的 head 检查，本意保护普通 push，但当另一个任务仍排在 stopper 目标之前时会拒绝 queued stopper 目标，stopper 随即放弃移动任务。
- `dae5c0292080`（"sched/rt,dl: Skip migrate-disabled tasks when picking a push candidate"）让 RT 候选选择跳过 pinned 任务，减少无效普通 push，但也让 PUSH_IPI 路径永远够不到上述 fallback。

结果是：migrate-disabled 的 RT 任务留在 pushable 列表却无法迁移，在其它核可同时运行当前任务与下一任务时造成 RT 延迟升高与高频失败迁移 IPI。

## 技术方案

2 补丁（kernel/sched/rt.c，+15/-7）：

- **patch 1/2 `sched/rt: Allow queued stopper targets past the pushable-head check`**（`Fixes: 690e47d1403e`）：在 `find_lock_lowest_rq()` 重取锁后计算 `stopper_push = rq->push_busy && (rq->curr == rq->stop) && (task_rq(task) == rq) && task_on_rq_queued(task)`，允许此类 queued stopper 目标在不是 `pick_next_pushable_task(rq)` 时通过 head 比较；仍保留 `is_migration_disabled()` 与 `cpus_mask` 亲和检查，普通 push 仍保留 head 比较。作者论证 stopper push 场景下 rq 正主动拥有最后运行任务且 `push_busy`，可确信任务在 `push_rt_task()` 到 stopper handler 之间不会迁移。
- **patch 2/2 `sched/rt: Restore pinned candidates for PUSH_IPI balancing`**（`Fixes: dae5c0292080`）：`pick_next_pushable_task()` 增加 `bool pull` 参数，仅 PUSH_IPI（`pull=true`）路径允许选 `is_migration_disabled()` 候选，普通 push（`pull=false`）继续跳过 pinned 任务从而能触达其后的可迁移任务；`push_rt_task()` 的首次选择与重试都用 `pull` 模式，`find_lock_lowest_rq()` 的 head 重检仍用 `false`。

作者在 cover 中主动指出一个 caveat：可能出现短窗口优先级反转——运行在核 N 上的 Task A（其后排着低优先级 B）被 push 到正在运行 Task C 的 CPU，而 C 的优先级介于 A、B 之间；作者提出可预检 `push_rt_task()` 路径要求 next_task 优先级高于远端 `rq->curr`，但认为需讨论（远端 rq 在 push→handler 序列间仍可能并发重排）。声明把 DL 调度器的相关问题排除在本 changeset 之外；测试模块与 ftrace 后处理有 Codex 协助。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com>`，2 补丁）*。首版发出，当日无 review。作者在 cover 中说明其测试最初在 PREEMPT_RT LTS（不含 `dae5c0292080`）上完成，之后应用 `dae5c0292080` 复测仍看到类似的 deadline miss（共 15 次）与 IPI 硬中断率改善，但仅打 `dae5c0292080` 时 A/B 最坏完成时间仍 >10ms。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。作者引用的前情：与 Mel Gorman 的「migrate-disabled 任务被计入 pushable」线程（`20261113160655.2909479-1-mgorman@techsingularity.net`）以及 Peter Zijlstra 的相关 tip-bot 讨论有关联，但本系列是独立实现，等待 Steven Rostedt / Peter Zijlstra 等 RT 维护者评审。潜在争议点是 cover 自己指出的短窗口优先级反转与是否增加 next_task 优先级预检。

## 合入评估

*likelihood=medium*。问题定位有 commit 级因果链与量化数据，改动集中在 `kernel/sched/rt.c` 15 行，符合 `a7c81556ec4d` 原设计的恢复；但当日无任何 review，且作者主动提出短窗口优先级反转的开放问题。*blocking_issues*：无维护者 review；优先级反转 caveat 是否需预检未定；与 Mel Gorman 修复方向（撒 `is_migration_disabled()` 还是保留 RT_PUSH_IPI 检查）的交互待确认。*next_action*：等 Steven Rostedt/Peter 评审 patch 1 的 stopper 判定与 patch 2 的 pull 参数语义，作者视意见决定是否加 next_task 优先级预检。

## 效果评估

作者自测（cover；任务集：A、B、1 个 per-cpu 高频周期任务、busy worker 在 3 核上可运行；A/B 每 50Hz 且 10% 时间在 rt mutex 的 non-migrateable 区段，A/B/Busy 各 5ms 工作、高频任务 1ms、周期任务 4kHz × 25us）：

- PREEMPT_RT LTS（不含 `dae5c0292080`）：缺失 deadline 从 10/1200 降到 0/1200；每周期最大 IPI 从 190 降到 64；约 1% 运行中出现最坏完成时间 >10ms；打补丁后「we reduced rt completion latency by ~40% due it no longer being stuck in the runqueue」。
- 完成时间统计（mean±SD / max，unfixed → fixed）：A 5.088±0.264ms → 5.937±0.303ms，max 10.546 → 6.065ms；B 5.982±0.485ms → 5.096±0.179ms，max 10.549 → 6.069ms；High priority 1.037±0.021 → 1.036±0.002ms，max 1.541 → 1.064ms；Busy 5.133±0.293 → 5.130±0.289ms，max 6.057 → 6.056ms。
- 仅打 `dae5c0292080` 时 deadline miss 约 15 次，IPI 硬中断率改善相近，但 A/B 最坏完成时间仍 >10ms。

为作者自测，未见第三方复现；作者注明结果对任务首轮落核有一定 quasi 依赖。

## 我可以参与的点

- **review**：核对 patch 1 的 `stopper_push` 条件（`rq->push_busy && rq->curr == rq->stop && task_rq(task)==rq && task_on_rq_queued`）在并发迁移/优先级变化下是否充分，以及 patch 2 对普通 push 与 PUSH_IPI 的候选选择区分。
- **testing**：在真机 PREEMPT_RT（含/不含 `RT_PUSH_IPI`）复测该 4 任务场景，并验证作者提到的短窗口优先级反转是否可观测。
- **discussion**：就 cover 提出的「预检 next_task 优先级高于远端 `rq->curr`」是否值得纳入本系列给出评估。

## 参考链接

- cover: https://lore.kernel.org/all/20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com/
- patch 1/2: https://lore.kernel.org/all/20261123-migrate-on-ipi-v1-1-eacfe7e4b808@outlook.com/
- patch 2/2: https://lore.kernel.org/all/20261123-migrate-on-ipi-v1-2-eacfe7e4b808@outlook.com/
- 前情 Mel Gorman 线程: https://lore.kernel.org/all/20261113160655.2909479-1-mgorman@techsingularity.net/

---
id: sched-20261124-008
date: '2026-11-24'
subject: "sched/rt: Restore the PUSH_IPI fallback for migration disabled next_task"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com>"
lore_url: "https://lore.kernel.org/all/20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com/"
authors: [Josh Lafleur]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123-migrate-on-ipi-v1-0-eacfe7e4b808@outlook.com>"
    date: '2026-11-24'
    summary: "2 补丁：允许 queued stopper 目标过 pushable-head 检查；仅 PUSH_IPI 路径选 pinned 候选恢复 stopper fallback"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "690e47d1403e"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["无维护者 review", "cover 自述短窗口优先级反转 caveat 待讨论"]
  next_action: "等 Steven Rostedt / Peter Zijlstra 评审两个 patch，视意见决定是否加 next_task 优先级预检"
contribution_opportunities:
  - kind: review
    description: "核对 stopper_push 条件与 pull 参数语义在并发迁移下的充分性"
  - kind: testing
    description: "真机 PREEMPT_RT（RT_PUSH_IPI on/off）复测 4 任务场景并观察短窗口优先级反转"
  - kind: discussion
    description: "评估是否需预检 next_task 优先级高于远端 rq->curr"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 3
related_articles: []
tags: [rt, preempt]
---
