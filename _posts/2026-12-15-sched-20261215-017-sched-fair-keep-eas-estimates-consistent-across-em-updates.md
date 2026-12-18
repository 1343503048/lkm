---
id: sched-20261215-017
date: '2026-12-15'
subject: 'sched/fair: Keep EAS estimates consistent across EM updates'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261215150529.304774-1-lukasz.luba@arm.com>
lore_url: https://lore.kernel.org/all/20261215150529.304774-1-lukasz.luba@arm.com/
authors:
- Lukasz Luba
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261215150529.304774-1-lukasz.luba@arm.com>
  date: '2026-12-15'
  summary: 2 补丁：1/2 新增 em_perf_state_from_pd_all()，EAS 每个 PD 取一次 EM 表快照并贯穿 baseline/候选
    energy 估算（Fixes 977230d5d503，Cc stable）；2/2 为 EM 文档解释 EAS 能量估算与 performance state
    cost
  review_outcome: v1 刚发出，本日无其他 review；作者在 Vincent v4 18/20 评审中请求优先 review patch 1/2（bug
    fix）
upstream_commit: null
fixes_commit: 977230d5d503
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched/EAS 与 PM/EM 维护者 review
  - 未提供复现或测试数据（EM 运行时更新触发 feec 提前退出）
  - em_perf_state_from_pd_all() 的 RCU 读侧临界区假设需各调用点核实
  - 与 Vincent v4 系列（18/20 feec cost 重写）的先后与依赖需协调
  - 其它 em_cpu_energy() 调用点是否也需按 PD 快照未评估
  next_action: 请 EAS/EM 与 sched 维护者优先 review patch 1 并确认 RCU/调用点；作者补复现与测试数据；与 Vincent
    协调先于其 v5 合入
contribution_opportunities:
- kind: testing
  description: big.LITTLE EAS 平台触发运行时 EM 更新并跑唤醒负载，测 feec 提前退出与选核/能耗变化并回帖
- kind: review
  description: 核查 em_perf_state_from_pd_all 调用点 RCU 临界区、compute_energy/em_cpu_energy
    表传递与其它调用者
- kind: review
  description: 审阅 patch 2 文档移动与 EAS performance state cost 描述是否与代码一致
- kind: discussion
  description: 协调与 Vincent v4 系列先后关系，请维护者确认是否先收取 patch 1 与 stable 回退
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 2
related_articles: []
tags:
- load_balance
title: 'sched/fair: Keep EAS estimates consistent across EM updates'
layout: article
---

## TL;DR

Lukasz Luba 发 2 补丁系列修 EAS 在 Energy Model（EM）运行时更新期间能量估算不一致的 bug：`find_energy_efficient_cpu()` 对同一个 PD 分别计算「不含任务」的 baseline 与各候选放置的能量的过程中，每次 `em_cpu_energy()` 都独立查找 EM 表；并发 EM 更新可在两次估算之间替换表，若新表某性能态 cost 更低，则「含任务」的估算能量可能低于「不含任务」的 baseline，`find_energy_efficient_cpu()` 会误判为 CPU 利用率变化而提前停止评估候选。patch 1/2 新增 `em_perf_state_from_pd_all()` 并让每个 PD 只取一次 EM 表快照、同一表指针贯穿 baseline 与所有候选 cpu 的能量计算（wakeup 路径已有 RCU 读侧临界区保证表在比较期间有效）；patch 2/2 为文档（把能量估算推导从 `em_cpu_energy()` 移到 EM 文档并解释 EAS 如何使用各性能态 cost）。**只有 patch 1 面向 stable**（带 `Cc: <stable@vger.kernel.org>` 与 `Fixes: 977230d5d503`）。作者说明该问题是在评审 Vincent Guittot 的 v4 系列 18/20（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-002-sched-eevdf-reset-lag-at-wakeup-when-prev-cpu-has-been-idle.html">sched-20261215-002</a>）时发现，认为应先行合入作为其后续 EAS 改动的基础，并请优先 review patch 1/2（bug fix）。v1 刚发出，本日无 review。

## 背景与问题

Energy Aware Scheduling (EAS) 在任务唤醒时估计把任务放到各 CPU 的能量开销：对每个性能域（PD）比较「有唤醒任务」与「无唤醒任务」的能量。`find_energy_efficient_cpu()` 通过 `compute_energy()` → `em_cpu_energy()` 计算这些值，而每次调用 `em_cpu_energy()` 都会独立执行 `rcu_dereference_all(pd->em_table)` 获取 EM 表。

问题在于：RCU 只保证表在生命周期内不被释放，但并发的 EM 更新（`em_dev_update_perf_domain()` 等）可在同一 PD 的 baseline 估算与候选估算之间替换 `pd->em_table` 指向的新表。如果更新调低了某个性能态（performance state）的 cost，则「含任务」的估算能量可能低于此前算出的「不含任务」baseline——出现「加了任务反而更省电」的不一致结果。`find_energy_efficient_cpu()` 把这个差值当成 CPU 利用率变化（如 util 溢出/不一致）而提前退出候选评估，可能导致 EAS 选到次优 CPU 或漏掉更好的候选。

作者说明该问题是在 review Vincent Guittot 的 v4 EAS/EEVDF 改动（`sched/eevdf: Reset lag at wakeup when prev CPU has been idle` 等 20 补丁系列，含 18/20 feec cost 重写）时发现的；Vincent 的 v4 18/20 同样受 EM 数据不一致影响，Lukasz 认为本系列应先合入，为 Vincent 的改动提供一致 EM 快照基础。

## 技术方案

系列共 2 补丁，3 个文件 +102/−59（`Documentation/power/energy-model.rst` 53 行、`include/linux/energy_model.h` 88 行、`kernel/sched/fair.c` 20 行）：

**1/2 `sched/fair: Use one EM table per performance domain in EAS`**（`include/linux/energy_model.h` +43/−8 左右、`kernel/sched/fair.c` +20/−13；`Fixes: 977230d5d503 ("PM: EM: Introduce em_dev_update_perf_domain() for EM updates")`、`Cc: <stable@vger.kernel.org>`）：

- 新增 `em_perf_state_from_pd_all()`（类似 `em_perf_state_from_pd()`，但接受任意 RCU 读侧临界区，不强制显式 `rcu_read_lock()`）：

```c
static inline struct em_perf_state *
em_perf_state_from_pd_all(struct em_perf_domain *pd)
{
	struct em_perf_table *table;

	lockdep_assert(rcu_read_lock_any_held());

	table = rcu_dereference_all(pd->em_table);
	return table->state;
}
```

  注释说明只用于 CPU 设备、调用频繁、调用者必须在整个表访问期间保持在 RCU 读侧临界区；`!CONFIG_ENERGY_MODEL` 时提供返回 NULL 的 stub。
- `em_cpu_energy()` 签名增加 `struct em_perf_state *table` 参数（去掉内部的 `rcu_dereference_all(pd->em_table)`，改用传入表）；`em_pd_get_efficient_state(table, pd, max_util)` 与 `ps = &table[i]`。
- `compute_energy()` 增加 `table` 参数并传给 `em_cpu_energy()`。
- `find_energy_efficient_cpu()` 在每个 PD 的 baseline 计算前调用一次 `em_table = em_perf_state_from_pd_all(pd->em_pd);`，随后把同一 `em_table` 用于该 PD 的 baseline 与所有候选放置的 `compute_energy()`；wakeup 路径已有的 RCU 读侧临界区保证表在整个比较期间持续有效。
- 设计取舍：不在 `em_cpu_energy()` 内部做快照，而是由 EAS 调用方按 PD 取表一次并显式传递——避免每次估算重复表查找，同时让 baseline/candidate 使用同一代 EM 数据；只依赖已有 RCU 保护，不引入新锁。

**2/2 `Documentation: EM: Explain how EAS estimates energy`**（`Documentation/power/energy-model.rst` +53）：把能量估算推导从 `em_cpu_energy()` 的函数注释移到 EM 文档中，并解释 EAS 如何使用每个性能态（performance state）的 cost；不涉及代码行为。

**测试与稳定分支**：作者声明「Only patch 1 is intended for stable kernels」，patch 1 带 `Cc: stable` 与 `Fixes:`。本日缓存未提供实测数据。

## 版本演进与当前进展

*current_version: v1（2026-12-15，cover `<20261215150529.304774-1-lukasz.luba@arm.com>`，patch 1/2 `<20261215150529.304774-2-lukasz.luba@arm.com>`）*。

- v1（2026-12-15）：2 补丁系列首次发出（23:05 CST），cover 说明问题、两补丁分工与 stable 范围，并链接 Vincent 的 v4 系列；随后 Lukasz 在 23:17 回复 Vincent 的 18/20（`<1e1f863e-2173-4098-9057-b3fe995d6b53@arm.com>`），指出其 feec cost 重写「in general good」但同样受 EM 数据不一致影响，介绍本系列并称「my patch 1/2 is a bug fix, so it would need a priority in review, so I will be grateful for a review」，并说会继续 review Vincent 的 v4、有了他的小改动 Vincent 的 v5 的 EM 部分会更小。
- 本日无其他 review 回复、无新版本。

## Maintainer 意见与讨论焦点

- 本日缓存无维护者（EAS/EM 或 sched 维护者）回复；当前仅有作者 Lukasz Luba（EM 框架主要作者/维护者之一）自述与对 Vincent v4 的评审回复。
- **Lukasz Luba（作者）**：指出在 review Vincent v4 的 feec 重写时发现的 EM 运行时更新一致性既有问题；说明他的 patch 1/2 是 bug fix、应优先 review；并称其 `em_perf_state_from_pd_all()` 能让 Vincent 的 `find_pd_cost()` 在同一 PD 能量模拟中复用一致表，v5 的 EM 部分会「a bit smaller」。
- **Vincent Guittot（在另一线程作为被评审者）**：尚未在本日缓存中回复 Lukasz 的评审意见或本系列。
- **争议与未解决点**：① `find_energy_efficient_cpu()` 之外的 `em_cpu_energy()` 调用者（是否有其它 EAS/thermal/调度路径多次调用需要同样快照）未在 cover 讨论；② 依赖 wakeup 路径「已有 RCU 读侧临界区」的假设需在各调用点核实（`em_perf_state_from_pd_all()` 只有 `lockdep_assert(rcu_read_lock_any_held())`）；③ 具体复现与测试数据未在缓存中提供；④ 只是 patch 1 面向 stable，`Fixes` 与 `Cc: stable` 是否需同时覆盖后续依赖补丁未讨论；⑤ 缺 sched/EAS 维护者 review。

## 合入评估

*likelihood=medium*。问题真实（EM 运行时更新导致 baseline/candidate 能量估算不一致），方案小而清晰（按 PD 取一次表快照，复用现有 RCU 保护，仅 patch 1 为 bug fix 并面向 stable），且作者本身深耕 EM/EAS；但 v1 刚发出、无其他维护者 review，也无复现/测试数据；与 Vincent 的 v4 18/20 有依赖关系，需要协调先后。

*blocking_issues*：① 缺 sched/EAS 与 PM/EM 维护者 review；② 未提供复现或测试数据（EM 运行时更新触发 `find_energy_efficient_cpu()` 提前退出的场景）；③ RCU 读侧临界区假设需在各调用点核实；④ 与 Vincent v4 系列（18/20 feec cost 重写）的先后与依赖需协调；⑤ patch 2 文档改动与 patch 1 是否拆分/合并、stable 回退范围（仅 patch 1）需维护者确认；⑥ 是否有其它 `em_cpu_energy()` 调用点也需按 PD 快照未评估。*next_action*：请 EAS/EM 与 sched 维护者优先 review patch 1（bug fix）并确认 RCU/调用点；作者补充复现数据与多平台测试；与 Vincent 协调本系列先于其 v5 合入。

## 效果评估

本日无性能数据。作者描述的问题后果是 `find_energy_efficient_cpu()` 在 EM 并发更新时可能因「含任务能量 < 无任务 baseline」误判 CPU 利用率变化而提前停止候选评估，这属于正确性/一致性问题（可能选到次优 CPU），作者未附实测或性能影响数字；patch 1 的预期效果是让同一 PD 的 baseline 与所有候选估算使用同一 EM 表快照，消除该不一致；patch 2 为纯文档，无运行效果。

## 我可以参与的点

- **testing**：在 big.LITTLE 平台（含 EAS 启用）上通过 `em_dev_update_perf_domain()`/thermal OPP 更新或测试模块触发运行时 EM 更新，同时跑唤醒负载（如 `perf bench sched pipe`/schbench）验证 `find_energy_efficient_cpu()` 早期退出（可加 trace/dynamic debug）是否减少、选中 CPU 稳定性/能耗变化，并把数据回帖。
- **review**：核查 `em_perf_state_from_pd_all()` 的所有调用点是否确实在 RCU 读侧临界区内（`rq->lock`/preempt disabled 是否满足 `rcu_read_lock_any_held()`），检查 `find_energy_efficient_cpu()` 中 `em_table` 是否只在同一 PD 使用、`compute_energy()` 其它调用者（如 `compute_energy()` 在 feec 的多个入口）是否都传入正确表；评估是否需要把快照机制扩展到其它 `em_cpu_energy()` 调用者。
- **review**：审阅 patch 2 的文档移动是否与 `em_cpu_energy()` 函数注释/`Documentation/power/energy-model.rst` 现有内容一致，并检查 `Documentation/power/energy-model.rst` 对 EAS 使用 performance state cost 的描述是否与代码（feec/cost 重写）一致。
- **discussion**：在列表协调本系列与 Vincent v4 系列（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-002-sched-eevdf-reset-lag-at-wakeup-when-prev-cpu-has-been-idle.html">sched-20261215-002</a>）的先后关系，请维护者确认是否可先收取 patch 1（含 stable 回退）再继续 feec 重写评审。

## 参考链接

- cover: https://lore.kernel.org/all/20261215150529.304774-1-lukasz.luba@arm.com/
- patch 1/2: https://lore.kernel.org/all/20261215150529.304774-2-lukasz.luba@arm.com/
- Lukasz 对 Vincent v4 18/20 的回复（介绍本系列）: https://lore.kernel.org/all/1e1f863e-2173-4098-9057-b3fe995d6b53@arm.com/
- Vincent v4 系列 cover（关联）: https://lore.kernel.org/all/20261211141119.1442608-1-vincent.guittot@linaro.org/
- tip-bot commit / stable backport: 未获取到
