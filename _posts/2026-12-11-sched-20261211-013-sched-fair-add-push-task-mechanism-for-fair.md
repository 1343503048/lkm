---
id: sched-20261211-013
date: '2026-12-11'
subject: 'sched/fair: Add push task mechanism for fair'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved:
- Peter Zijlstra
current_version: v4
patch_series:
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁：正 lag 衰减 + slice 选 CPU + fair push 回调 + feec cost+slice 选核
  review_outcome: Kayra 给 03-06 Reviewed-by；Peter 要求 push 限界/数据结构（RB-tree 或 augmented
    list）；K Prateek 提 DEQUEUE_CLASS；Li kunyu 提 sched_class_above 与 push 放置；lkp 报 12/20
    warning
- version: v4
  msgid: null
  date: '2026-12-11'
  summary: 20 补丁 v4：清 exec_start、记账清理、wakeup lag 重置、per-CPU min_slice 选核、非 wakeup
    select_task_rq 支持、push 机制及 trylock 优化、短 slice/misfit/force push、feec cost 重写、EAS
    考虑 slice；本日缓存收到 18/20（缺 17/20、19/20）
  review_outcome: 本日无评审回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v4 尚无新 review，Peter 对 push 候选实现/限界是否满意未确认
  - 此前 lkp 12/20 nios2 allnoconfig W=1 构建 warning 是否修复未获取到
  - 本日缓存缺 17/20、19/20，系列完整性未评估
  - 20 补丁大系列需分批收取策略与性能复测
  next_action: 等待 Peter/Kayra/Li 等 review v4；作者回应构建 warning 与 push 候选结构；补看 17/19 补丁与
    cover
contribution_opportunities:
- kind: testing
  description: rb5/大小核平台复跑短任务唤醒与 hackbench，验证 min_slice、push、feec cost 重写效果与能效
- kind: review
  description: 审阅 push 机制锁序/trylock 失败路径、已入队任务调用 select_task_rq 等语义安全
- kind: testing
  description: nios2 allnoconfig W=1 复现构建 warning；arm64 大小核验证 misfit push 与 EAS slice
- kind: discussion
  description: 补充 v4 与 Peter RB-tree 建议的对照，询问 17/19 缺失补丁角色
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 18
related_articles:
- sched-20261106-002
- sched-20261107-004
- sched-20261109-002
- sched-20261110-010
- sched-20261111-009
- sched-20261112-015
- sched-20261113-011
tags:
- cfs
- eevdf
- load_balance
- perf
title: 'sched/fair: Add push task mechanism for fair'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修复多任务同时醒来堆叠同一 idle CPU。dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us。
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-004-improving-latency-of-short-slice-tasks.html">sched-20261107-004</a>：Kayra Cizmeci 评审 patch 02–06/20，对 03/04/05 给 Reviewed-by。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：Peter Zijlstra 评审——08/20 质疑「为何新增列表 + plist」，02/20 判定「无 WRITE_ONCE 可行但 KCSAN 告警」，06/20 指出 `READ_ONCE` 应为 `rcu_dereference_all()`。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-010-improving-latency-of-short-slice-tasks.html">sched-20261110-010</a>：Vincent 逐条收口——02 补注释并实测 WRITE_ONCE 代价、06 顺带修 `set_idle_cores`、08 解释坚持独立小列表 + 复用 plist 的动机。
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-009-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261111-009</a>：**Peter 继续对 08/20 提出限界建议**——「最坏情况下大量任务被唤醒后全进这个列表，得全遍历一遍；要限界不如学 `detach_one_task()`，只考虑从尾部第一个合适的任务」；并明确「plist 对 RT 有意义，对 fair/DL 没意义（DL 用的是 RB 树），从尾部取一个就停」。K Prateek Nayak 对 02/20 追问「是否还要考虑 `DEQUEUE_CLASS`（任务换类离开 fair、rq 变 idle 的情况）」。Peter 对 02/20 的 WRITE_ONCE 补一句「它只是挡了编译器优化，这里本来就要 store，不影响」。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>：**Peter 提议把 `cfs_tasks` 直接做成 RB-tree 或 augmented list（按 `{slice, exec_start}` 排序）**，Vincent 回应「可以用 RB 树、只是最初想复用 exclusive 的 pushable_tasks」并解释要「选一个 meaningful 任务而非随机」；**02/20 的 DEQUEUE_CLASS 问题被 Vincent 确认**——需在 `DEQUEUE_SLEEP`/`DEQUEUE_CLASS` 时更新 `idle_seq`。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>：**Li kunyu 追问 08/20 与 13/20 里的类比较应为 `sched_class_above()` 语义、以及 push 是否应移入 load balance 路径**，Vincent 逐条回应；**kernel test robot（lkp）报 12/20 在 nios2 allnoconfig W=1 构建下出 warning**。
- sched-20261211（今天）：**v4 发出（20 补丁系列，本日缓存收到 18/20，缺 17/20 与 19/20）**。补丁于 22:10–22:11 连续发出，覆盖：迁移时总清 `se->exec_start`（含 throttled，01）、任务记账清理（02）、EEVDF wakeup lag 重置（03/04/05，其中 05 处理在 idle CPU 同时醒来时 vlag 依赖 enqueue 顺序的问题）、per-CPU 缓存 `min_slice`（06）与选核 min slice 检查（07）、为 push 情形准备 `select_task_rq_fair()`/`select_idle_sibling()`/`feec()`（08/09/10）、fair push 任务机制（11）及其 trylock 优化（12）、短 slice 任务 push（13）、tick 参数加 rq flags（14）、单独运行任务的 tick force push（15）、misfit 任务 push（16）、feec() 改用 cost 而非 spare capacity（18）、EAS 同 cost 时考虑 slice（20）。本日无评审回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> … <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）短 slice 任务在 EEVDF 下因 slice 短、lag 反复累积排不上队，多任务同时醒来堆叠同一 idle CPU。Vincent 的 v3 用「正 lag 衰减 + 选 CPU 考虑 slice + fair 类 push 回调」解决；v3 评审过程中逐步收口了 push 候选的数据结构、lag 重置的边界与 push 放置位置：

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：v3 20 补丁首次整体提出，dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%；
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-004-improving-latency-of-short-slice-tasks.html">sched-20261107-004</a>：Kayra 对 03/04/05 给 Reviewed-by；
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a> / 20261110-010：Peter 质疑 08/20 的新增列表 + plist、02/20 的 WRITE_ONCE 与 06/20 的 READ_ONCE；Vincent 逐条解释并实测 WRITE_ONCE 代价；
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-009-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261111-009</a>：Peter 要求 08/20 限界（仿 `detach_one_task()` 只取尾部第一个）并指出 plist 对 fair/DL 无意义；K Prateek 指出 02/20 需覆盖 `DEQUEUE_CLASS`；
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>：Peter 提议把 `cfs_tasks` 做成 RB-tree/augmented list 按 `{slice, exec_start}` 排序；Vincent 接受可在 v4 加 slice 排序，确认 02/20 需在 `DEQUEUE_SLEEP`/`DEQUEUE_CLASS` 更新 `idle_seq`；
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>：Li kunyu 质疑 08/20 类比较应用 `sched_class_above()`、13/20 push 是否应移到 load balance 路径；Vincent 解释 LB 周期长于调度约束、EAS 关闭 LB、periodic LB 只看 CPU 不逐任务，push 必须按任务即时响应；lkp 报 12/20 在 nios2 allnoconfig W=1 构建 warning。

今天的 v4 对上述问题的落地观察（依据本日缓存收到的补丁正文）：push 候选实现改为在 fair push 时直接 trylock 任务 `pi_lock`（12），不再总是释放本地 rq 再双锁；`select_task_rq_fair()` 被扩展到非 wakeup/exec/fork 的 push 情形（08），配合同步 load_avg 的 `sync_task_load_avg()`；`feec()` 重写为按 cost 选 CPU（18）；`min_slice` 缓存与选核检查落地（06/07）；tick 携带 `rq_flags` 以支持单个运行任务的 force push（14/15）。17/20、19/20 未在本日缓存中获取到，无法确认其具体内容；v4 是否完全覆盖 Peter 的 `cfs_tasks` RB-tree 提议，需结合缺失补丁或 cover 确认（补丁 06 使用了 `RB_AUG(slice, min_slice, min)` 等宏，说明已有 slice 相关的 RB 增强基础）。

## 技术方案

### 此前版本的技术要点（承接旧文）

- **v3 20 补丁总体方案**（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 及后续评审）：正 lag 衰减（`Reset lag at wakeup when prev CPU has been idle` 等）、选 CPU 考虑 slice（`Add per cpu cached min_slice` / `Add min slice check when selecting CPU`）、fair 类新增 push 回调（`Add push task mechanism for fair` / `Try to push short slice task on a better CPU`）、`feec()` 按 cost+slice 选 CPU、修复多任务同时醒来堆叠同一 idle CPU。
- **push 候选数据结构与限界**（<a class="article-ref" href="/lkm/2026/11/11/sched-20261111-009-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261111-009</a> / 20261112-015）：Peter 指出 `cfs_tasks` 本身就是 pushable 列表，建议限界（仿 `detach_one_task()` 只取尾部一个）或把 `cfs_tasks` 改为按 `{slice, exec_start}` 排序的 RB-tree/augmented list；Vincent 回应可用 RB 树、强调要选「meaningful 而非随机」任务，并说明 push 主场景是任务被放回 runnable 列表时周期性找另一 CPU；patch 20 中多个短任务选中同一 CPU 也需 push 机制。
- **lag 重置的 `DEQUEUE_CLASS` 覆盖**（<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>）：Vincent 确认需在 `DEQUEUE_SLEEP`/`DEQUEUE_CLASS` 更新 `idle_seq`。
- **类判断与放置位置**（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）：Li kunyu 提出 `next->sched_class != &fair_sched_class` 应改为 `sched_class_above(next->sched_class, &fair_sched_class)`（仅在 next 类严格高于 fair 时才 push）；Vincent 回应存在 sched_ext 的 dl server 抢占 fair 任务等情形，且 push 不应移入 load balance（LB 周期长于调度约束、EAS 关闭 LB、periodic LB 不逐任务）。

### v4（今天，缓存可见 18/20 补丁）的技术方案

1. **01/20 `Always clear se->exec_start when migrated`**：把 `ENQUEUE_MIGRATED` 时清 `se->exec_start = 0` 从 `enqueue_entity()` 移到 `enqueue_task_fair()` 入口，使 throttled 任务迁移时也总能清除。
2. **02/20 `Cleanup task accounting`**：拆分 `account_entity_en/dequeue`，把任务相关记账（`account_numa_enqueue`、`account_llc_enqueue`、`list_add` 等）移到 `en/dequeue_task_fair` 的 `account_task_enqueue/dequeue`，不再放在 `en/dequeue_hierarchy`。
3. **03/20 `Reset lag at wakeup when prev CPU has been idle`**：`struct sched_entity` 新增 `u32 vlag_seq`；`update_entity_lag()` 记录 `cfs_rq->idle_seq`；任务睡眠时保存 CPU idle phase，入队（未迁移）时若 CPU 在睡眠期间进入过 idle 则清除正 lag（`clear_entity_local_lag()`；迁移任务交给迁移路径处理）。`Suggested-by: Peter Zijlstra`。
4. **04/20 `Reset lag at wakeup when migrating and prev has been idle`**：在 `migrate_task_rq_fair()` 中新增 `clear_entity_remote_lag(p)`，对 `TASK_WAKING` 且 `se->vlag != 0` 的任务检查 `se->vlag_seq != rq->cfs.idle_seq`，不等则清 `se->vlag = 0`。
5. **05/20 `Reset lag when waking up on idle cpu`**：`clear_entity_local_lag()` 中若 `rq->curr == rq->idle` 则直接清 `se->vlag = 0`，解决多个任务同时唤醒到 idle CPU 时 vlag 取决于 enqueue 顺序的问题（示例：TA vlag 0ms、TB vlag 5ms 同时唤醒，先入队者不同会导致最终 TB 是否保留正 lag 不同）。`Reviewed-by: Kayra Cizmeci`。
6. **06/20 `Add per cpu cached min_slice`**：在 `struct rq` 增加 `min_slice`，`__update_rq_min_slice()` 在 en/dequeue 后根据 `cfs_rq_min_slice()` 更新（无任务入队时置 0）；`get_rq_min_slice()` 读取缓存值。`Reviewed-by: Kayra Cizmeci`。
7. **07/20 `Add min slice check when selecting CPU`**：`select_task_rq_fair()` 在找不到 idle CPU 时新增一层比较 `p->se.slice < get_rq_min_slice(rq)`（`choose_sched_slice_rq()`），优先选择「任务能最先运行」的 CPU，而非已有相同或更短 slice 任务在跑的 CPU；修改 `__select_idle_cpu()`/`select_idle_core()` 等传递 `slice_cpu`。
8. **08/20 `Prepare select_task_rq_fair() to be called for new cases`**：允许 `select_task_rq_fair()` 在 wakeup/exec/fork 之外被调用（例如把 runnable 任务 push 到更好的 CPU）；新增 `sync_task_load_avg()`（任务不在 rq 上时同步 load_avg 而不锁旧 rq），替换 `sched_balance_find_dst_cpu()`/`select_idle_sibling()` 中的 `sync_entity_load_avg()`，并确保不干扰现有三类场景、仍走 EAS 与 fast-path。
9. **09/20 `Support not wakeup case in select_idle_sibling`**：考虑任务已 enqueued 的 push 情形；新增 `choose_idle_rq_without()`/`idle_rq_without` 支持「rq 上只有该任务自身」时选择它，并移动 `cfs_h_nr_delayed()` 定义以便复用。
10. **10/20 `Support not wakeup case in feec()`**：`cpu_util()` 中按 `add_task`/`sub_task` 处理已入队任务：`if (add_task || (dst_cpu == cpu && likely(!task_on_rq_queued(p)))) util_est += _task_util_est(p); else if (sub_task && unlikely(task_on_rq_queued(p) || current == p)) lsub_positive(&util_est, _task_util_est(p));`。
11. **11/20 `Add push task mechanism for fair`**：新增 fair 类 push 任务机制，让 fair scheduler 主动把 runnable 任务 push 到更好的 CPU，而非等待 CPU 周期性 pull；因为 push 针对任务，可考虑任务特性（slice、misfit 等）；EAS 依赖 wakeup 事件，但对不再有 wakeup 或 wakeup 频率过低的任务，可在任务被放回 enqueued 列表时检查是否应 push。导出 `move_queued_task()`；`kernel/sched/fair.c` 增 129 行，`sched/features.h` 增 `PUSH_FAIR` 等 feature。
12. **12/20 `Optimize push task mechanism for fair`**：不再总是释放本地 rq 锁以按安全顺序锁 task 与 rq，改为直接 `raw_spin_trylock(&p->pi_lock)`；若任务已被别的锁持有说明状态正在变化、入 pushable 列表条件大概不再成立，跳过 push 即可；`move_queued_task()` 恢复为 static。
13. **13/20 `Try to push short slice task on a better CPU`**：`check_pushable_short_task()`：`cfs_rq->h_nr_runnable > 1`、`entity_eligible(cfs_rq, pse)` 且 `pse->slice < cfs_rq_max_slice(cfs_rq)` 时视为可 push；`fair_check_pushable_task()` 据此判断。任务被放回 runnable 列表时（fair 被更高类抢占或被另一 fair 任务抢占）尝试 push。
14. **14/20 `Add rq flag to tick parameters`**：`task_tick()` 回调新增 `struct rq_flags *rf` 参数（`hrtick()`/`sched_tick()` 传 `&rf`，`sched_tick_remote()` 传 NULL），为 tick 中强制迁移时解锁 rq 做准备。
15. **15/20 `Add force push task mechanism for fair`**：当任务独自在 CPU 上运行时无法被普通 push；新增 `tick_push_task()` 在 tick 中检查并尝试 push 当前运行任务：需 `rf` 非 NULL、`task_current_donor(rq, p)`、`nr_cpus_allowed > 1`、非 migration disabled、`rq->nr_running - cfs_h_nr_delayed(rq) == 1`、`fair_check_pushable_task()` 为真、trylock `p->pi_lock` 后 `select_task_rq_fair()` 找到新 CPU，再用 active balance 完成迁移（`active_load_balance_cpu_stop`）。
16. **16/20 `Try to push misfit task on a better CPU`**：`check_pushable_misfit_task()`：`sched_asym_cpucap_active()` 且 `arch_scale_cpu_capacity(cpu) != p->max_allowed_capacity` 且 `!task_fits_cpu(p, cpu)` 时返回 true，接入 `fair_check_pushable_task()`。
17. **17/20、19/20**：本日缓存未获取到补丁正文，具体内容未获取到。
18. **18/20 `Rework feec() to use cost instead of spare capacity`**：feec() 原先在同一 PD 内选 spare capacity 最高的 CPU（假设其对能效最有利），但该策略会过滤掉与新 OPP cost 相同的 CPU；实际上真正关心的是处理唤醒任务所需的新 OPP cost。重写为在 PD 内先找最低 cost，再在同 cost 的 CPU 中选性能最好的；PD 之间仍以 OPP cost 为第一判据（`kernel/sched/fair.c` 261 行新增/大改）。
19. **20/20 `Take slice into account in EAS`**：`update_best_cpu()` 在 energy cost 相同时比较 `task_slice = p->se.slice` 与 `get_rq_min_slice(cpu_rq(target->cpu))`，优先选择任务能先运行（`target_first`/`min_first`）的 CPU。

## 版本演进与当前进展

*current_version: v4（2026-12-11，补丁邮件 `20261211141119.1442608-*@vincent.guittot@linaro.org`；cover 未在本日缓存中，v4 系列为 20 补丁）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`，20 补丁）：连续经过 Kayra、Peter、K Prateek、Li kunyu 的评审，核心争议为 08/20 的 push 列表数据结构/限界、02/20 的 idle_seq 与 DEQUEUE_CLASS、13/20 的类判断与 push 放置位置；lkp 报 12/20 构建 warning（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）。
- **v4（今天）**：22:10–22:11 Vincent Guittot 连续发出 `[PATCH 01/20 v4]` 至 `[PATCH 20/20 v4]`；本日缓存收到 18 枚（缺 17/20、19/20）。可见的响应包括：05/20 用 `rq->curr == rq->idle` 时直接清 lag 来解决同时唤醒的 enqueue 顺序依赖；06/20 缓存 per-CPU min_slice 与 RB 增强宏；08/09/10 支持非 wakeup 调用；12/20 用 trylock 简化 push 锁序（对应此前对 push 机制开销/锁序的关切）；14/15 用 tick+rq_flags 支持单独任务 force push；18/20 按 Peter 之前「用 cost 而非 spare capacity」的方向重写 feec()（见补丁说明）。本日无 review 回复。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前（v3 评审）对 push 机制的候选列表与限界提出多点意见——08/20 应仿 `detach_one_task()` 限界、plist 对 fair 无意义、建议将 `cfs_tasks` 改为按 `{slice, exec_start}` 排序的 RB-tree 或 augmented list；对 02/20 判定 WRITE_ONCE 仅为编译器屏障、影响可忽略；对 06/20 要求 `READ_ONCE` 改 `rcu_dereference_all()`（<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a> 至 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>）。本日缓存未见 Peter 对 v4 的新回复。
- **Kayra Cizmeci（reviewer）**：v3 阶段对 03/04/05/06 给 Reviewed-by；本日 v4 的 05/20、06/20 仍带 `Reviewed-by: Kayra Cizmeci`。
- **Li kunyu（外部评审）**：v3 阶段追问 `sched_class_above()` 语义与 push 是否应入 load balance；Vincent 回应 LB 不合适（LB 周期长、EAS 关 LB、periodic LB 不逐任务），并补充 sched_ext 的 dl server 抢占 fair 场景（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）。本日缓存未见 Li kunyu 对 v4 回复。
- **Vincent Guittot（作者/fair 维护者）**：v4 继续推进并在 05/06/07/12/14/15/16/18/20 等补丁上体现此前评审诉求；本日无新的争议表态。
- 无 NAK。焦点：v4 是否满足 Peter 对 push 候选 RB-tree/限界的要求、lkp 的 12/20 nios2 构建 warning 是否已消除，以及缺失的 17/20、19/20 内容。

## 合入评估

*likelihood=medium*。作者本身是 sched/fair 维护者、系列方向此前无 NAK，v4 已把 v3 评审要点落成代码（lag 重置、min_slice、push 机制 trylock 优化、tick force push、feec cost 重写等），并已有 Kayra 对部分补丁的 Reviewed-by；但 v4 刚发出、本日无任何新 review，且 20 补丁体量大、覆盖 EEVDF 记账/选核/EAS/push 多个核心路径，仍需 Peter 等对 RB-tree 候选结构/限界与构建 warning 的最终确认。*blocking_issues*：① v4 尚无人 review，Peter 对 push 候选实现/限界是否满意未确认；② 此前 lkp 报的 12/20 nios2 allnoconfig W=1 构建 warning 是否已在 v4 修复未获取到；③ 本日缓存缺 17/20、19/20，无法评估整系列完整性；④ 20 补丁大系列需要拆解/分批收取策略与性能复测。*next_action*：等待 Peter Zijlstra、Kayra Cizmeci、Li kunyu 等对 v4 的 review；作者回应构建 warning 与 push 候选结构问题；必要时补看 17/19 补丁与 cover。

## 效果评估

本日 v4 补丁邮件未附新的 benchmark 数据；此前系列数据（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）：dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%。v4 的 18/20 改用 cost 选 CPU、EAS 考虑 slice、tick force push 等预计对短 slice 任务延迟与能效有影响，但本日无实测数字支撑，属于设计预期而非已验证结论。

## 我可以参与的点

- **testing**：在 dragonboard rb5 或 x86 大小核平台复跑系列既有短任务同时唤醒场景与 hackbench pipe，记录 v4 相对 v3 的延迟/吞吐变化，重点验证 06/07 的 min_slice 选核、13/15/16 的 push（含单独任务 tick force push、misfit push）以及 18/20 feec cost 重写是否引入能效回退。
- **review**：重点审阅 11/12/15 的 push 机制锁序与 `trylock p->pi_lock` 的失败路径、`fair_check_pushable_task()` 判定条件，以及 08/09/10 在任务已入队时调用 `select_task_rq_fair()`/`select_idle_sibling()`/`feec()` 的语义是否在所有调用点安全（`sync_task_load_avg` 无锁读 load_avg）。
- **testing**：在 nios2 allnoconfig W=1 下复现此前 12/20 的构建 warning，确认 v4 是否已消除；并在 arm64 大小核上验证 16/20 misfit push 与 18/20 feec cost 重写。
- **discussion**：在列表上补充 v4 与 Peter 建议的 RB-tree/augmented list 对照（06 的 `RB_AUG(slice, min_slice, min)` 是否即对应方案），并询问缺失的 17/19 补丁角色。

## 参考链接

- v3 cover（旧系列）: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- v4 patch 01/20（今天）: https://lore.kernel.org/all/20261211141119.1442608-2-vincent.guittot@linaro.org/
- v4 patch 11/20（今天）: https://lore.kernel.org/all/20261211141119.1442608-12-vincent.guittot@linaro.org/
- Peter 的 RB-tree 提议（旧）: https://lore.kernel.org/all/20261112121933.GW1813469@noisy.programming.kicks-ass.net/
- Vincent 对「meaningful 任务」的解释（旧）: https://lore.kernel.org/all/CAKfTPtBfQd5nD9jNdayGbEW_P2bDMvOm=GZ3Q-gu+O6KkQmKbA@mail.gmail.com/
- Peter 对 08/20 的限界建议（旧）: https://lore.kernel.org/all/20261111090155.GF2668564@noisy.programming.kicks-ass.net/
- lkp 12/20 构建 warning（旧）: https://lore.kernel.org/all/202611131321.iXTrhEmV-lkp@intel.com/
- v4 17/20、19/20 与 cover: 未获取到（不在本日缓存）
- tip-bot commit / stable backport: 未获取到
