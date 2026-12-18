---
id: sched-20261215-002
date: '2026-12-15'
subject: 'sched/eevdf: Reset lag at wakeup when prev CPU has been idle'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261211141119.1442608-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261211141119.1442608-1-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved:
- Peter Zijlstra
current_version: v4
patch_series:
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁改进短 slice 延迟：正 lag 衰减、选 CPU 考虑 slice、fair push 回调、feec cost+slice、修复同时唤醒堆叠
  review_outcome: Kayra/Peter/K Prateek/Li kunyu 多轮评审；WRITE_ONCE、min_slice 初值、push
    走 hot path、sched_class_above、12/20 nios2 warning 等
- version: v4
  msgid: <20261211141119.1442608-1-vincent.guittot@linaro.org>
  date: '2026-12-11'
  summary: 20 补丁：exec_start、记账清理、wakeup lag 重置（03/04/05）、per-CPU min_slice、非 wakeup
    select_task_rq/feec 支持、push 机制及 trylock 优化、短 slice/misfit/force push、feec cost
    重写、EAS 考虑 slice
  review_outcome: 12-11 无 review；12-12 Tim 提 idle_seq 两问、Hillf 质疑 07、lkp 报 11/15 W=1
    锁 warning、zhidao 指出 12 cpu_active 竞态、Kayra 要求 01 Fixes；12-15 Peter 逐补丁评审 11-16
    并质疑 force/misfit push，Kayra/zhidao/Vincent 讨论 03/05 lag/throttle 边界，Lukasz 评审
    18 feec cost 重写
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 对 15/20 force push 重造 active balance 与 16/20 misfit 重复 + CONFIG_HZ 依赖的质疑未解决
  - 03/20 idle_seq 递增条件（RT/DL、DEQUEUE_SAVE vs DEQUEUE_CLASS）与 05/20 rq->curr==rq->idle
    在 unthrottle、同 CPU 睡眠任务、RT-only rq 等边界有复现缺陷未修
  - Kayra/zhidao su 提议的 tg_unthrottle_up 修法与 flag 方案未获作者确认
  - 12-12 lkp 报 11/20（3 条）与 15/20（2 条）W=1 thread-safety-analysis warning 是否已修未获取到
  - 18/20 feec cost 重写依赖 Lukasz 的 EM 一致性系列（patch 1/2 需先审）
  - 07/20 slice 判据缺设计依据说明
  - 20 补丁大系列需分批评审与复测
  next_action: Vincent 回应 Peter 对 14/15/16 的定位质疑，给出 03/05 lag/throttle 边界的新修法，合并 11/12/13
    已同意的小改并修 lkp warning，结合 EM 一致性系列发 v5；Peter 与 Kayra/zhidao 确认 push 机制定位与 lag 语义
contribution_opportunities:
- kind: testing
  description: QEMU 复现 03/05 throttle/unthrottle、setpriority 丢 lag、cgroup move/class
    change 路径，验证 DEQUEUE_SAVE|DEQUEUE_CLASS 条件
- kind: testing
  description: arm64 大小核/EAS 与 x86 上对比 HZ=100 vs 1000 的 misfit push 频率与能耗，复跑 rb5 短任务唤醒与
    hackbench
- kind: review
  description: 审阅 15/20 tick_push_task/active_load_balance_cpu_stop 复用与锁序、11/20 cfs_tasks
    新条件对 sched_ext/core-sched 的影响
- kind: discussion
  description: 汇总 03/05 各边界期望语义并推动作者与 Peter/Kayra/zhidao 收敛统一条件，协调 18/20 与 EM 系列先后
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 36
related_articles:
- sched-20261106-002
- sched-20261107-004
- sched-20261109-002
- sched-20261110-010
- sched-20261111-009
- sched-20261112-015
- sched-20261113-011
- sched-20261120-011
- sched-20261211-013
- sched-20261212-011
tags:
- eevdf
- cfs
- load_balance
- perf
title: 'sched/eevdf: Reset lag at wakeup when prev CPU has been idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修复多任务同时醒来堆叠同一 idle CPU；dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%，cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-004-improving-latency-of-short-slice-tasks.html">sched-20261107-004</a>：Kayra Cizmeci 评审 patch 02–06/20，对 03/04/05 给 Reviewed-by，对 02/20 指出需 WRITE_ONCE 与 03/20 READ_ONCE 配对，对 06/20 提出 min slice 选 CPU 可能选到有 RT 任务在跑的 CPU 的担忧并给 diff。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：Peter Zijlstra 评审——08/20 质疑「为何新增列表 + plist」并建议限界，02/20 判定无 WRITE_ONCE 可行但会 KCSAN 告警，06/20 指出 READ_ONCE 应为 rcu_dereference。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-010-improving-latency-of-short-slice-tasks.html">sched-20261110-010</a>：Vincent 逐条回应——02 补注释并实测 WRITE_ONCE 代价、06 顺带修 `set_idle_cores`、08 解释坚持独立小列表 + 复用 plist 的动机。
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-009-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261111-009</a>：Peter 继续对 08/20 提限界建议（学 `detach_one_task()` 只考虑尾部第一个合适任务，且 plist 对 fair/DL 无意义）；K Prateek Nayak 补问 02/20 是否遗漏 `DEQUEUE_CLASS` 路径。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>：Kayra 密集评审 patch 02–06 并给 R-b；Peter 提议把 `cfs_tasks` 做成 RB-tree 或按 `{slice, exec_start}` 排序的 augmented list；Vincent 回应可用 RB 树并愿下一版加 slice 排序。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>：Li kunyu 追问 08/20 与 13/20 的类比较应为 `sched_class_above()` 语义、以及 push 是否应移入 load balance 路径；Vincent 逐条回应（push 是按任务即时响应、LB 不合适）；lkp 报 12/20 在 nios2 allnoconfig W=1 下 warning。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>：Vincent 单独发出 `sched/fair: Always clear se->exec_start when migrated` v1：把迁移清 `se->exec_start` 从 `enqueue_entity()` 上移到 `enqueue_task_fair()` 入口，覆盖迁移到 throttled cfs_rq 时被提前返回跳过的路径；Kayra 追问 `Fixes` tag 与更明确 changelog。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-013-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261211-013</a>：**v4 发出（20 补丁系列，12-11 缓存收到 18/20，缺 17/20 与 19/20）**，覆盖：迁移时总清 `se->exec_start`（01）、任务记账清理（02）、EEVDF wakeup lag 重置（03/04/05）、per-CPU 缓存 `min_slice`（06）与选核 min slice 检查（07）、为 push 情形准备 `select_task_rq_fair()`/`select_idle_sibling()`/`feec()`（08/09/10）、fair push 任务机制（11）及其 trylock 优化（12）、短 slice 任务 push（13）、tick 参数加 rq flags（14）、单独运行任务的 tick force push（15）、misfit 任务 push（16）、feec() 改用 cost 而非 spare capacity（18）、EAS 同 cost 时考虑 slice（20）；本日无评审回复。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>：针对 v4 出现 6 封回复——Tim Chen 对 03/20 提 `idle_seq` 的两个边界（RT/DL 占用时 CPU 变 idle 不更新 `idle_seq`；v4 不再跳过 `DEQUEUE_SAVE`）、Hillf Danton 质疑 07/20「优先 slice 更长 CPU」缺依据、lkp 报 11/20（3 条）与 15/20（2 条）W=1 thread-safety-analysis warning、zhidao su 指出 12/20 `p->pi_lock` 保不住 `cpu_active` 的 TOCTOU、Kayra 对 01/20 要求 `Fixes:` 并给带场景的 `Reviewed-by`。
- sched-20261215（今天）：**v4 收到大规模 review**：**Peter Zijlstra 逐补丁点评 11/12/13/14/15/16 并回复 03 上 Tim 与 Prateek 的两个问题**——对 11/20 要求把 `nr_cpus_allowed > 1` 的检查合入 `cfs_tasks` 管理（Vincent 同意）、建议 `fair_push_task()` 解锁 rq 前改用 `lockdep_assert(pi_lock || rq lock)` 而非硬依赖 pi_lock；对 13/20 只给 nit；对 14/20 质疑 hrtick 是否该迁移任务、并要求补 changelog 说明动机；对 15/20 质疑「alone 时何为更好的 CPU」、条件重复、以及已有 active balance 为何再造一套；对 16/20 指出 misfit 逻辑与现有 misfit 重复，并担心重新引入 CONFIG_HZ 依赖（HZ=1000 比 HZ=100 更频繁 balance，且此前讨论过把 LB softirq 迁到 (hr)timer）。Kayra Cizmeci、zhidao su（Xiaomi）与 Vincent 就 03/20/05/20 的 lag 重置与 `idle_seq`、throttle 路径展开多轮讨论（含 QEMU 复现数据与修正建议）；Lukasz Luba 评审 18/20 feec cost 重写，指出 EM 表数据不一致问题并指向自己新发的 `sched/fair: Keep EAS estimates consistent across EM updates` 系列。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>）短 slice 任务在 EEVDF 下因 slice 短、lag 与调度延迟叠加而排不上队，多任务同时醒来会堆叠同一 idle CPU。Vincent Guittot 的 v3（20 补丁）用「正 lag 衰减 + 选 CPU 考虑 slice + fair 类 push 回调 + feec 按 cost/slice + 修复同时唤醒堆叠」应对；经 Peter/Kayra/K Prateek/Li kunyu 多轮评审在 v3 内收敛了 WRITE_ONCE、min_slice 初值、RT 竞争、push 限界/数据结构、DEQUEUE_CLASS 与 sched_class_above 语义、push 应放 hot path 等问题，10-20 单独发出的 exec_start 修复也被要求补 Fixes 并并入主系列。

v4（20 补丁）把上述修复与新增 push 机制、EEVDF lag/min-slice/EAS 改造合并为一个系列；12-11 缓存缺 cover/17/19 补丁；12-12 出现 6 封 review（Tim/Hillf/lkp/zhidao/Kayra），问题集中在：① patch 01 throttled-migration 路径未清 `exec_start`；② patch 03 的 `idle_seq` 递增条件对 RT/DL 与 DEQUEUE_SAVE 的处理；③ patch 07 的「优先 slice 更长 CPU」依据缺少说明；④ patch 11/12/15 的 push/force-push 线程安全注解与 `cpu_active` 防护；⑤ kbuild 在 W=1 线程安全分析下报错（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）。

今天（12-15）的讨论焦点转向：

- **lag 重置（03/20 + 05/20）在 throttle / 迁移 / 同一 CPU 上睡眠任务等边界**：Kayra 与 zhidao su 各自给出 QEMU 复现，指出「`tg_unthrottle_up()` 里把 `vlag_seq` 设成 `idle_seq`」只修了 Kayra 的跨 CPU 计数器比较问题，漏掉 05/20 在 `clear_entity_local_lag()` 最前面检查 `rq->curr == rq->idle` 的捷径（被 throttle 的唯一 fair 负载在 throttle 期间 CPU 进入 idle，unthrottle 时 lag 仍被清零）；zhidao su 另指出 v4 在 `__dequeue_task()` 不再跳过 `DEQUEUE_SAVE`，唯一运行 fair 任务做 `setpriority()` 也会 bump `idle_seq`，导致同 CPU 上睡眠任务丢失 lag（Peter 起初误读，随后承认「Yes you're quite right」）；Kayra 补充单独跳过 `DEQUEUE_SAVE` 不够，class change 也用 `DEQUEUE_SAVE` 且此时确实该 bump。
- **push / force push / misfit push 的定位与设计**：Peter 质疑 15/20 重新实现 active balance 的动机、16/20 与现有 misfit 机制重复且会重新引入 CONFIG_HZ 依赖，13/14/11/12 为具体代码/注释改进意见。
- **feec() cost 重写（18/20）**：Lukasz Luba 指出 EM 运行时修改会造成能量估算数据不一致，并提供自己刚发的 2 补丁系列（`em_perf_state_from_pd_all()` 每个 PD 取一次表快照）作为前置。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）

- **v3 的 20 补丁骨架**：正 lag 衰减、把 slice 纳入选 CPU（EEVDF `min_slice` 缓存与比较）、为 fair 类新增 `push_task` 回调（`fair_push_tasks()`、`tick_push_task()`、`fair_push_task()`、force push 机制）、`select_idle_sibling()` 支持非 wakeup 场景、feec()/EAS 按 cost 与 slice 选择 CPU、短 slice 任务唤醒未选中后的补救迁移；v3 评审已确定 push 走 hot path（按任务即时响应，不放 load balance）、用 `sched_class_above()` 语义、对 push 列表设遍历上界。
- **01/20 `Always clear se->exec_start when migrated`**：把迁移清 `se->exec_start` 从 `enqueue_entity()` 上移到 `enqueue_task_fair()` 入口，覆盖 throttled cfs_rq 迁移路径；Kayra 要求加 `Fixes:` tag 并给出 TA pin 场景（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）。
- **02/20 `Cleanup task accounting`**：拆分 `account_entity_en/dequeue`，把任务相关记账（`account_numa_enqueue`、`account_llc_enqueue`、`list_add` 等）移到 `en/dequeue_task_fair` 的 `account_task_enqueue/dequeue`，不再放在 `en/dequeue_hierarchy`。
- **06/20 `Add per cpu cached min_slice`**：在 `struct rq` 增加 `min_slice`，`__update_rq_min_slice()` 在 en/dequeue 后根据 `cfs_rq_min_slice()` 更新（无任务入队时置 0）；`get_rq_min_slice()` 读取缓存值；`Reviewed-by: Kayra Cizmeci`。
- **07/20 `Add min slice check when selecting CPU`**：`select_task_rq_fair()` 在找不到 idle CPU 时新增一层比较 `p->se.slice < get_rq_min_slice(rq)`（`choose_sched_slice_rq()`），优先选择「任务能最先运行」的 CPU，而非已有相同或更短 slice 任务在跑的 CPU；修改 `__select_idle_cpu()`/`select_idle_core()` 等传递 `slice_cpu`。
- **08/20 `Prepare select_task_rq_fair() to be called for new cases`**：允许 `select_task_rq_fair()` 在 wakeup/exec/fork 之外被调用（例如把 runnable 任务 push 到更好的 CPU）；新增 `sync_task_load_avg()`（任务不在 rq 上时同步 load_avg 而不锁旧 rq），替换 `sched_balance_find_dst_cpu()`/`select_idle_sibling()` 中的 `sync_entity_load_avg()`，并确保不干扰现有三类场景、仍走 EAS 与 fast-path。
- **09/20 `Support not wakeup case in select_idle_sibling`**：考虑任务已 enqueued 的 push 情形；新增 `choose_idle_rq_without()`/`idle_rq_without` 支持「rq 上只有该任务自身」时选择它，并移动 `cfs_h_nr_delayed()` 定义以便复用。
- **10/20 `Support not wakeup case in feec()`**：`cpu_util()` 中按 `add_task`/`sub_task` 处理已入队任务：`if (add_task || (dst_cpu == cpu && likely(!task_on_rq_queued(p)))) util_est += _task_util_est(p); else if (sub_task && unlikely(task_on_rq_queued(p) || current == p)) lsub_positive(&util_est, _task_util_est(p));`。
- **03/20 `sched/eevdf: Reset lag at wakeup when prev CPU has been idle`**：`struct sched_entity` 新增 `u32 vlag_seq`；`update_entity_lag()` 记录 `cfs_rq->idle_seq`；`__dequeue_task()` 在 `!rq->nr_running` 时递增 `cfs_rq->idle_seq`；任务睡眠时保存 CPU idle phase，入队（未迁移）时若 CPU 在睡眠期间进入过 idle 则 `clear_entity_local_lag()` 清除正 lag。
- **04/20 `Reset lag at wakeup when migrating and prev has been idle`**：`migrate_task_rq_fair()` 中 `clear_entity_remote_lag(p)` 对 `TASK_WAKING` 且 `se->vlag != 0` 的任务比较 `se->vlag_seq != rq->cfs.idle_seq` 后清 lag。
- **05/20 `Reset lag when waking up on idle cpu`**：`clear_entity_local_lag()` 中若 `rq->curr == rq->idle` 直接 `se->vlag = 0`，解决多个任务同时唤醒到 idle CPU 时 vlag 取决于 enqueue 顺序的问题（TA vlag 0ms、TB vlag 5ms 同时唤醒示例）；`Reviewed-by: Kayra Cizmeci`。
- **11/20 `sched/fair: Add push task mechanism for fair`**：新增 `__check_pushable_fair_task()`（runnable、`nr_cpus_allowed > 1`、非 migration disabled、非 blocked/throttled、非 current donor/current）、`fair_push_task()` 与 `fair_push_tasks()`，导出 `move_queued_task()`，`sched_feat(PUSH_FAIR)`。
- **12/20 `sched/fair: Optimize push task mechanism for fair`**：改为 `raw_spin_trylock(&p->pi_lock)` 简化锁序，失败跳过 push；`move_queued_task()` 恢复为 static。
- **13/20 `sched/eevdf: Try to push short slice task on a better CPU`**：`check_pushable_short_task()`（`h_nr_runnable > 1`、`entity_eligible()`、`pse->slice < cfs_rq_max_slice()`）。
- **14/20 `sched/core: Add rq flag to tick parameters`**：`task_tick()` 回调新增 `struct rq_flags *rf`（`hrtick()`/`sched_tick()` 传 `&rf`，`sched_tick_remote()` 传 NULL），为 tick 内强制迁移解锁 rq 做准备。
- **15/20 `sched/fair: Add force push task mechanism for fair`**：`tick_push_task()` 在 tick 中检查单独运行的任务并通过 `active_load_balance_cpu_stop` 强制迁移；条件含 `sched_feat(PUSH_FAIR)`、`rf` 非 NULL、`np->nr_cpus_allowed > 1`、`current_donor`、`rq->nr_running - cfs_h_nr_delayed(rq) == 1`、`fair_check_pushable_task()`。
- **16/20 `sched/eevdf: Try to push misfit task on a better CPU`**：`check_pushable_misfit_task()`（`sched_asym_cpucap_active()`、`arch_scale_cpu_capacity(cpu) != p->max_allowed_capacity`、`!task_fits_cpu(p, cpu)`）。
- **18/20 `sched/fair: Rework feec() to use cost instead of spare capacity`**：PD 内先找最低 OPP cost，再在同 cost CPU 中选性能最好的；PD 之间仍按 cost。
- **20/20 `Take slice into account in EAS`**：energy cost 相同时比较任务 slice 与目标 rq 的 `min_slice`。

**今天（12-15）基于回复可确认的修改方向与讨论方案**：

- **03/20 的 throttle 路径（Kayra 提出、zhidao su 复现）**：Kayra 建议在 `tg_unthrottle_up()` 中设置 `p->se.vlag_seq = rq->cfs.idle_seq;`（在 `p->throttled = false;` 之后），使被 throttle 的任务在 unthrottle 时不被 `clear_entity_local_lag()` 清掉 lag——因为 throttle 期间任务一直在等 CPU，即使 CPU 曾 idle 也不该丢 lag。zhidao su 在单 vCPU QEMU（`cpu.max=10ms/100ms`）复现：该任务 unthrottle 时 `rq->curr == rq->idle`，05/20 的 `rq->curr == rq->idle` 捷径先于 `vlag_seq` 检查执行，lag 仍被清零（`vlag=0` 尽管 `vlag_seq == idle_seq`）；建议要么让 idle 捷径豁免 unthrottle enqueue（或新 flag / 在 `tg_unthrottle_up()` 清 `p->throttled` 前先传入该信息），要么让 `clear_entity_local_lag()` 知道任务是被 throttle 而非睡眠。
- **`idle_seq` 递增位置（Tim 的两问在 v4 上的讨论，Peter/Vincent/zhidao 回应）**：Peter 认为 lag 只关乎 fair 内部竞争、其他调度类不应影响（回应 Tim 的 RT/DL 占用期间 CPU 变 idle 不 bump 的担心）；对 `DEQUEUE_SAVE` 则先称单个 fair 任务按定义无 lag、bump 为 no-op，被 zhidao su 用「同一 CPU 上有睡眠任务持旧 `vlag_seq`」的 QEMU 复现反驳后承认「Yes you're quite right」。Vincent 解释把 bump 放在 dequeue（`!rq->nr_running`）是因为最简单，同时能覆盖 sched_ext 任务在跑、CFS 视角 idle 的场景（此时不会跑 idle task）；认为把 bump 移到「设置 idle 为 running task」也许可接受但会漏 scx 情况。zhidao su 给出测试过的条件：`if (!rq->nr_running && (!(flags & DEQUEUE_SAVE) || (flags & DEQUEUE_CLASS)))`，在 v4 上实测：唯一任务 `setpriority()`（`DEQUEUE_SAVE|DEQUEUE_NOCLOCK`）不再 bump、睡眠的 `pr/ttyS0` 保住 vlag=19612；fair→RT 换类（含 `DEQUEUE_CLASS`）正常 bump；cgroup group move（`DEQUEUE_SAVE|DEQUEUE_MOVE|DEQUEUE_NOCLOCK`）不 bump。Kayra 回应说只看 `DEQUEUE_SAVE` 不够（class change 也用它且需要 bump），表示新的 flag 可能需要。
- **05/20 的 `rq->curr == rq->idle` 条件**：Kayra 问是否应改为「rq 上没有 fair 任务」（举例 CPU0 只有 RT 任务 TB 时 TA 唤醒，`rq->curr` 不是 idle 却应重置 lag）；Vincent 解释该改动真正有用的是多个任务同时唤醒并排队、第二个 fair 任务在第一个唤醒入队后、sched switch 前入队时 rq 上已有 cfs 任务；Kayra 接受解释但仍认为上述 RT-only 场景不重置 lag 是错的，并自嘲连续 review 漏点。
- **11/12/13/14/15/16 Peter 的评审意见**：
  - 11/20：Peter 建议在 `account_task_enqueue()` 中对 `p->nr_cpus_allowed > 1` 才 `list_add(&se->group_node, &rq->cfs_tasks)`，并在 `set_next_task_fair()` 中加 `!list_empty(&se->group_node)` 保护；Vincent 答复「Yes, will add it」。对 `fair_push_task()` 释放 rq lock 的做法，Peter 指出真正需要的是 `->cpus_ptr` 稳定（`pi_lock || rq lock`），建议用 `lockdep_assert(lockdep_is_held(&p->pi_lock) || lockdep_is_held(__rq_lockp(rq)))`（同 `set_task_cpu()`）；Vincent 同意更新。
  - 12/20：Peter 对于「pi_lock 不覆盖 cpu_active」的担忧回应：`sched_cpu_deactivate()` 本就有 `synchronize_rcu()`，因此 pi_lock/rq lock 已足够（回应 zhidao 之前的 TOCTOU 论点）。
  - 13/20：仅 nit——`check_pushable_short_task()` 末段可写成 `return pse->slice < cfs_rq_max_slice(cfs_rq);`，Vincent 同意。
  - 14/20：Peter 问 `hrtick()` 是否真要允许迁移任务（是否应传 NULL）；并批评 changelog 过于稀疏「Why do we want to go do this?」。Vincent 解释：任务单独在 CPU 且位置不佳（如 misfit）时永远没机会被 push，改为不等 periodic load balance 立即 push；对 EAS 还能避免 CPU 被置 overutilized 而关闭 EAS。
  - 15/20：Peter 问「alone 时什么是更好的 CPU」→ Vincent：「更大的 CPU（如 EAS），也可扩展到 cache awareness」；Peter 指出条件列表与早先的 `__fair_check_pushable_fair_task()` 重复、维护性差（Vincent 解释后者是 balance callback 路径的通用检查，前者是 tick 路径额外约束）；Peter 指出「已经在做 active balance 了，为何再造一遍」→ Vincent：「不想等 periodic load balance」。
  - 16/20：Peter 指出与现有 misfit 机制重复；Vincent 认为新检查更快、无需等 periodic LB 且避免 overutilized；Peter 反问这会重新引入 CONFIG_HZ 依赖（HZ=1000 比 HZ=100 更频繁 balance），并称原意是减少 tick 上的工作、此前还讨论过把 LB softirq 触发搬到 (hr)timer；Vincent 回应称 Qais 在讨论把 arm64 默认改为 HZ=1000 时也提过此点。
- **18/20 feec 重写的 EM 一致性**：Lukasz Luba 说 Vincent 的 feec 重写「in general good」，但同样受 EM 运行时修改导致数据不一致之害；他提供刚发的 `sched/fair: Keep EAS estimates consistent across EM updates`（`<20261215150529.304774-1-lukasz.luba@arm.com>`）：新增 `em_perf_state_from_pd_all()` 允许每个 PD 取一次 EM ps 表并多次使用，`find_pd_cost()` 在 PD 能量模拟期间得到一致的 EM 数据；他的 patch 1/2 是 bug fix，希望优先 review；称 Vincent 的 v5 会因此「a bit smaller (for the EM part at least)」。

## 版本演进与当前进展

*current_version: v4（2026-12-11，`<20261211141119.1442608-1-vincent.guittot@linaro.org>`，20 补丁）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`，20 补丁）：连续经过 Kayra、Peter、K Prateek、Li kunyu 的评审，核心争议为 08/20 的 push 列表数据结构/限界、02/20 的 idle_seq 与 DEQUEUE_CLASS、13/20 的类判断与 push 放置位置；lkp 报 12/20 构建 warning（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）。
- **v4（2026-12-11，`<20261211141119.1442608-1-vincent.guittot@linaro.org>`）**：22:10–22:11 发出 20 补丁；12-11 缓存收到 18/20（缺 17/20、19/20），无 review（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-013-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261211-013</a>）；12-12 收到 6 封 review/CI 回复（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）；**12-15（今天）** 收到 36 封回复：Peter Zijlstra 逐补丁评审 11/12/13/14/15/16 并回复 03 上 Tim/Prateek 问题，Kayra/zhidao su/Vincent 就 03/05 lag 重置与 throttle 路径多轮讨论，Lukasz Luba 评审 18/20 并发布前置 EM 一致性系列；Vincent 对 11/12/13 的小改表示同意，对 14/15/16 给出设计解释但尚未形成新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：
  - 03/20：坚持 lag 只关乎 fair 内部竞争，RT/DL 不应影响（回应 Tim 的 RT/DL 占用期间 idle 不 bump）；先称 `DEQUEUE_SAVE` 的 bump 对单 fair 任务为 no-op，被 zhidao 用睡眠任务 vlag 的复现说服后承认「Yes you're quite right」，但未给出最终修法。
  - 对 Prateek 的「preserve lag across throttle」持肯定态度：throttle 本质上是冻结 cgroup 内的竞争，保留 lag 合理；但未对 Kayra 的 `tg_unthrottle_up()` 具体补丁表态。
  - 11/20：要求把 `nr_cpus_allowed > 1` 的筛选落到 `cfs_tasks` 列表管理（`account_task_enqueue`/`set_next_task_fair`），并建议 `fair_push_task()` 用 `lockdep_assert(pi_lock || rq lock)` 代替解锁 rq；Vincent 接受。
  - 12/20：指出 `sched_cpu_deactivate()` 的 `synchronize_rcu()` 已覆盖 pi_lock 下的 cpu_active 语义。
  - 13/20：仅 nit，无实质反对。
  - 14/20：质疑 hrtick 是否应启动迁移任务，并要求补全 changelog 动机；对 Vincent 的解释未表态。
  - 15/20：质疑「更好的 CPU」定义、条件重复，以及为何在已有 active balance 之外再造强制 push；Vincent 答复「不想等 periodic LB」，Peter 未明确接受。
  - 16/20：认为 misfit push 与现有 misfit 重复，且重新引入 CONFIG_HZ 依赖、与此前「减少 tick 上工作、LB 迁到 (hr)timer」的方向相悖；这是今天最明确的设计性质疑。
- **Kayra Cizmeci（reviewer）**：在 03/05 上给出具体代码建议（`tg_unthrottle_up()` 设 `vlag_seq = idle_seq`；idle 捷径需豁免 unthrottle 或引入新 flag；质疑只用 `rq->curr == rq->idle` 而非「无 fair 任务」），并给出自己的「漏点」自省；在 01/20 上曾要求补 `Fixes:` tag 并给出场景：TA 限 CPU0/CPU1、TB 在 CPU1，同 cgroup 两者都被 throttle 后 TA 被 pin 到 CPU1（cgroup 仍 throttled），TA 在 `enqueue_task_fair()` 快路径离开未重置 `exec_start`；之后 TA 被 unthrottle/unpin，从 unthrottle 到再次被选中运行间的窗口若 migrate TA，`task_hot()` 可能读到陈旧错误的 `exec_start`；Kayra 当时称自己发烧未测、凭阅读给出 `Reviewed-by`（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）。
- **zhidao su（Xiaomi）**：用单 vCPU QEMU 复现给出 `cpu.max=10ms/100ms` 的 `rq->curr == rq->idle` unthrottle 丢 lag、以及三个 `setpriority()` 令睡眠 `pr/ttyS0` 丢失 vlag=19612 的数据（含 `DBG idle_seq_bump`/`DBG clear_local` 记录），并提出 `!(flags & DEQUEUE_SAVE) || (flags & DEQUEUE_CLASS)` 条件；与 Peter 在 `DEQUEUE_SAVE` 上达成一致经验事实。此前（12-12）他指出 12/20 `p->pi_lock` 不保 `cpu_active`，今日 Peter 以 `synchronize_rcu()` 回应。
- **Lukasz Luba（EAS/EM 方向维护者/评审者）**：认可 18/20 方向，但指出 EM 运行时更新导致 baseline 与 candidate 估算不一致的既有问题，要求优先 review 他新发的 2 补丁系列（见 <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-017-sched-fair-keep-eas-estimates-consistent-across-em-updates.html">sched-20261215-017</a>），并表示会继续 review v4 其余补丁。
- **Vincent Guittot（作者/fair 维护者）**：对 11/12/13 的具体建议均接受（将改）；解释 `idle_seq` bump 放 dequeue 的动机（简单 + 覆盖 scx 任务运行中 CFS 视角 idle 的场景）；解释 14/15/16 的设计意图（不等 periodic LB、避免 overutilized、未来可扩展 cache awareness），但面对 Peter 对 HZ 依赖的质疑仅补充「Qais 也提过」，未形成共识；对 lag/throttle 边界问题尚无具体新补丁回复。
- **无 NAK**，但 Peter 对 15/16 的定位质疑、以及 03/05 多组竞态/边界问题构成当前主要未解决分歧；此前 12-12 lkp 报的 11/15 号 W=1 thread-safety-analysis warning 在今日讨论中未被提及是否已修。

## 合入评估

*likelihood=medium*。作者本人是 sched/fair 维护者、系列 v3 评审以来无 NAK，且 12/13 多项修改建议已获 Vincent 同意；但今天 Peter 对 15/20（force push 重造 active balance）与 16/20（misfit 重复 + CONFIG_HZ 依赖）提出实质设计质疑，03/05 的 lag 重置在 throttle、跨 CPU 迁移、DEQUEUE_SAVE、RT-only rq 等边界仍有多组复现出的缺陷等待作者给出修法，外加 12-12 的 lkp 构建 warning 与 07/20 依据不足问题。

*blocking_issues*：① Peter 对 15/20 force push 与 16/20 misfit push 的「重复现有机制 / CONFIG_HZ 依赖」质疑未解决；② 03/20 `idle_seq` 递增条件（RT/DL、DEQUEUE_SAVE vs DEQUEUE_CLASS）与 05/20 `rq->curr == rq->idle` 判据在 unthrottle、同 CPU 睡眠任务、RT-only rq 等场景的修复方案尚未落地；③ Kayra/zhidao su 提议的 `tg_unthrottle_up()` 修法与 flag 方案未获作者确认；④ 12-12 lkp 报 11/20（3 条）与 15/20（2 条）W=1 thread-safety-analysis warning 是否已修未获取到；⑤ 18/20 feec 重写依赖 Lukasz 的 EM 一致性系列（patch 1/2 需先审）；⑥ 07/20 缺设计依据说明；⑦ 20 补丁大系列体量与分批/复测策略。*next_action*：Vincent 回应 Peter 对 14/15/16 的设计质疑（或收敛范围）、给出 03/05 lag/throttle 边界的新修法，合并 11/12/13 已同意的小改，修复 lkp warning，并结合 EM 一致性系列重发 v5；需要 Peter 对 push 机制整体定位与 Kayra/zhidao 对 lag 语义的最终确认。

## 效果评估

本日回复邮件未附新的 benchmark 数据；此前系列数据（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 与 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）：dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%，cyclictest 99.9 分位略回退。今天只见 zhidao su 的 QEMU 单 vCPU 调试数据（`cpu.max=10ms/100ms` 丢 lag；`setpriority()` 三次使 `pr/ttyS0` 的 vlag=19612 丢失；改为 `!(DEQUEUE_SAVE) || DEQUEUE_CLASS` 后保住 vlag=19612）与 Kayra 的类似复现，属于功能性验证而非性能数据；18/20 feec cost 重写、13/15/16 push 的性能/能效影响仍无实测数字，属设计预期。

## 我可以参与的点

- **testing**：在单 vCPU QEMU 复现 03/05 的 throttle 路径（`cpu.max` 分组 throttle、unthrottle 时 `rq->curr == rq->idle`）与同 CPU 睡眠任务在 `setpriority()` 后的 lag 保留，并验证 zhidao 的 `!(DEQUEUE_SAVE) || DEQUEUE_CLASS` 条件在 cgroup move、affinity migration、class change 各路径的行为，将结果回帖。
- **testing**：在 arm64 大小核/EAS 平台与 x86 上对比 HZ=100 vs HZ=1000 下 16/20 misfit push 的触发频率与能耗/吞吐，用数据回应 Peter 的 CONFIG_HZ 依赖担忧；在 rb5 上复测短任务唤醒与 hackbench pipe，确认 push 改动未回退。
- **review**：审阅 15/20 `tick_push_task()`/`active_load_balance_cpu_stop` 复用路径与原 active balance 的交互（rq->active_balance 复用、锁序、`rq_flags` 解锁/repin），以及 11/20 新 `cfs_tasks` 条件对 sched_ext、core scheduling、migration disabled 任务的影响；检查 05/20 将 `rq->curr == rq->idle` 改为「无 fair 任务」或新 flag 的正确性。
- **discussion**：在列表汇总 03/05 各边界场景的期望语义（throttle 冻结竞争 vs CPU idle 不配得 lag vs class change），推动作者与 Peter/Kayra/zhidao 收敛为一套统一条件；并建议把 18/20 与 Lukasz 的 EM 系列协调先后顺序。

## 参考链接

- v4 cover: https://lore.kernel.org/all/20261211141119.1442608-1-vincent.guittot@linaro.org/
- v3 cover（旧）: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- Peter 对 11/20 的评审: https://lore.kernel.org/all/20261215111355.GC1925483@noisy.programming.kicks-ass.net/
- Peter 对 15/20 的评审（active balance 质疑）: https://lore.kernel.org/all/20261215113227.GK1925483@noisy.programming.kicks-ass.net/
- Peter 对 16/20 的评审（misfit 重复/CONFIG_HZ）: https://lore.kernel.org/all/20261215135657.GC2160990@noisy.programming.kicks-ass.net/
- Peter 对 03/20 的回复（单 fair 任务无 lag）: https://lore.kernel.org/all/20261215103723.GA1925483@noisy.programming.kicks-ass.net/
- Kayra 在 03/20 提出 `tg_unthrottle_up()` 修法: https://lore.kernel.org/all/ayAUZrRcVaOU1I3L@scheduler.schedules/
- zhidao su 的 `setpriority()` 复现: https://lore.kernel.org/all/179733908188.2077884.4981915008191500893@mi-HP-ProDesk-680-G6-PCI-Microtower-PC/
- Lukasz 对 18/20 的评审: https://lore.kernel.org/all/1e1f863e-2173-4098-9057-b3fe995d6b53@arm.com/
- Lukasz 新系列（EM 一致性）: https://lore.kernel.org/all/20261215150529.304774-1-lukasz.luba@arm.com/
- tip-bot commit / stable backport: 未获取到
