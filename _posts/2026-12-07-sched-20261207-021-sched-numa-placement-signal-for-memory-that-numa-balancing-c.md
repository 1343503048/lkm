---
id: sched-20261207-021
date: '2026-12-07'
subject: 'sched/numa: Placement signal for memory that NUMA balancing cannot migrate'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>
lore_url: https://lore.kernel.org/all/20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev/
authors:
- Qiliang Yuan
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>
  date: '2026-12-06'
  summary: 8 补丁：pinned/hugetlb/DAX accessed-bit 采样（1-4）、numa_mem_stuck 统计（5）、placement
    与 load balance 限制在 preferred node 周围最低 NUMA domain（6-7）、进程线程间共享样本（8）
  review_outcome: 12-06 v1 无 review；12-07 Zi Yan 提出关于 counted-as-faults 合理性与 placement
    语义的澄清问题，作者尚未回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需回应 Zi Yan 对 counted-as-faults 合理性与 NUMA placement 语义的提问
  - 仍无 sched/mm 维护者 review
  - patches 1-4 涉及 mm/mempolicy 与 secondary MMU 语义，需 mm/KVM 维护者审核
  - 实测仅 AMD host VM；patch 8 细节未在缓存中获取到
  next_action: 作者回应 Zi Yan 并澄清 fault 计数如何驱动 numa_mem_stuck/placement；补裸机/多拓扑与 patch
    8 说明，等待 mm 与 sched 维护者评审
contribution_opportunities:
- kind: discussion
  description: 协助作者回应 Zi Yan，澄清 counted-as-faults 与 numa_faults_stuck/numa_mem_stuck
    的对应及与普通 hinting fault 决策的区别
- kind: testing
  description: 在裸机、Intel/AMD 多拓扑与 VFIO/RDMA/io_uring/DAX 真实负载复测 patches 1-3 与 5-7
    并补数据
- kind: review
  description: 审 patches 1-4 accessed-bit 采样/secondary MMU 语义与 patches 5-7 numa_mem_stuck
    启发式及迁移约束
- kind: extend
  description: 扩展不可迁移信号到更多映射类型或改进共享 pinned 内存线程区分
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261206-004
tags:
- numa_balancing
- load_balance
- perf
title: 'sched/numa: Placement signal for memory that NUMA balancing cannot migrate'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a>：Qiliang Yuan 的 8 补丁系列 v1 为 NUMA balancing 增加「内存无法迁移」的放置信号：对 DMA pinned folio、hugetlb 与 DAX 内存，`task_numa_work()` 不再靠 hinting fault，而是直接采样其 accessed bits（patches 1–4，含 secondary MMU 测试），并在任务级统计「大多数 fault 落在不可迁移内存」时置 `numa_mem_stuck`（patch 5），据此在 NUMA placement（patch 6）与负载均衡（patch 7）中把任务限制在 preferred node 周围最低一级 NUMA domain 内，patch 8 再把采样在进程线程间共享。动机明确、设计完整、带相当丰富的 VM 实测数据（整系列使多线程 pointer-chase 中位数改善 -6% 至 -42%，最慢线程 -35% 至 -44%，on-package 比例由 31–62% 升至 92–96%，copy/hackbench 基本无回退），还记录了试过但放弃的方案。v1 刚发出，本日零回复、无 review。
- sched-20261207（今天）：**Zi Yan（NVIDIA）首次回复提出澄清问题**——他概括该系列「So this is about improving CPU placement for pinned memory?」，质疑「What is the rationality behind “counting accesses as faults”?」，认为不清楚这些「counted as faults」的访问如何指导 NUMA placement；他猜测该系列是想 ① 识别访问 DMA pinned memory 的任务、② 按 preferred node 放置这些任务，并问「Am I getting it right?」。作者今日尚未回复；无其他 review 或新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a>）NUMA balancing 通过 hinting faults 获知任务的内存位于哪个节点，因此对「从未通过 hinting fault 触达」的内存一无所知：

- DMA pinned folios（VFIO、RDMA、io_uring registered buffers）；
- hugetlb pages；
- DAX mappings。

使用这类内存的任务无法从中得到 preferred node，负载均衡器会把任务搬到有闲 CPU 的地方——常常是另一个 package；而内存无法跟着任务迁移，于是每次访问都保持远程。问题在多 NUMA node/package 的机器上最严重（每个 die 有自己的内存控制器，2 package × 4 die 的 SLIT 为 10/15/25/27），也最影响按设计就要 pin 或使用 hugetlb 的负载：hugetlb+VFIO 的 VM、RDMA 与 io_uring 用户、DAX。

相关背景：commit `03aa8e4f2732`（"mm: mprotect: always skip dma pinned folio in prot_numa_skip()"）说明 pinned folio 不应被 hinting fault 迁移；本系列保持该前提，只从 pinned/hugetlb/DAX 内存采样 accessed bits 而不安装 hinting PTE、不迁移任何页。今日 Zi Yan 的问题正是针对「把 accessed-bit 采样结果记为 fault 并据此放置任务」这一机制的语义：他是想确认作者是否用这些 counted-as-fault 访问来识别访问 DMA pinned memory 的任务，再按 preferred node 放置它们。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a>）8 个补丁（`base-commit: 19cc08c1a6a650f8e54c0461ff198be6448f425d`，7 files +400/-4）：

1. **`sched/numa: Sample the accessed bits of pinned memory`**：在 `task_numa_work()` 中采样 pinned 内存的 accessed bits，不安装 hinting PTE、不迁移；被访问的页按其所在节点记为 fault，保留 `03aa8e4f2732` 跳过 dma pinned folio 的理由。
2. **`sched/numa: Cover hugetlb mappings with accessed-bit sampling`**：把 accessed-bit 采样扩展到 hugetlb 映射。
3. **`sched/numa: Extend accessed-bit sampling to DAX mappings`**：扩展到 DAX 映射。
4. **`mm/mempolicy: consult secondary MMUs when sampling accessed bits`**：采样时**测试** secondary MMU 的 accessed bits 而不清除它们。
5. **`sched/numa: Track whether the memory of a task can follow it`**：新增 `TNF_UNMOVABLE` 标志（`include/linux/sched/numa_balancing.h`）；`task_numa_fault()` 把带 `TNF_MIGRATE_FAIL` 或 `TNF_UNMOVABLE` 的 fault 累加到 `p->numa_faults_stuck`；`task_numa_work()` 采样得到的 `node_pages[nid]` 以 `TNF_UNMOVABLE | (nid == task_node(p) ? TNF_FAULT_LOCAL : 0)` 记账。`update_task_scan_period()` 在每个 scan period 结束衰减平均：`numa_stuck_avg = numa_stuck_avg/2 + numa_faults_stuck`、`numa_total_avg = numa_total_avg/2 + numa_faults_locality[0] + numa_faults_locality[1]`，当 `numa_stuck_avg * 2 > numa_total_avg` 时置 `p->numa_mem_stuck = true`。
6. **`sched/numa: Keep tasks near memory that cannot follow them`**：新增 `numa_node_nearby(pref_nid, nid)`——取 `pref_nid` 第一个 CPU 的 `per_cpu(sd_numa, cpu)`，判断 `nid` 是否落在该 `sd_numa` span 内；`task_numa_migrate()` 对 `p->numa_mem_stuck` 的任务跳过 `pref_nid` 所在最低 NUMA domain 之外的候选节点；`task_numa_compare()` 也不把这种任务 swap 出该 domain。domain 内的节点仍正常用于分散任务。
7. **`sched/fair: Avoid pulling tasks away from memory that cannot follow them`**：新增 `migrate_strands_memory(p, env)`（要求 `sched_numa_balancing` static key 开启、`env->sd->flags & SD_NUMA`、`p->numa_mem_stuck`、`pref != NUMA_NO_NODE`；源节点在 `pref` 的 nearby domain 内而目标节点在其外时返回 true；除非 `env->src_rq->cfs.h_nr_runnable <= 1` 或 `numa_nearby_cpu_idle(p, env->src_cpu)` 附近有 idle CPU 才放行），置于 `can_migrate_task()` 的 `LBF_ACTIVE_LB` 快捷判断之前，使 regular 与 active balancing 一致遵守；`sched_balance_rq()` 的 active balance 入口在发现 `busiest->curr` 会被拒绝时直接 `out_one_pinned`。
8. **`sched/numa: Share sampled accesses between the threads of a process`**：把一个进程的采样在进程内各线程间共享，使所有线程都获得信号与保护，而不仅是执行 scan 的那个线程。

**试过并放弃的方案（作者记录）**：

- 把这类任务 packing 到内存节点（允许 imbalance 到 `imb_numa_nr` 而非 `NUMA_IMBALANCE_MIN`）：pointer chase 变化在 2% 内，但 copy loop 慢 10–19%。
- 清除 secondary MMU 的 accessed bits 而非测试：L1 内存由 huge pages 支撑时放置与 copy 时间相当（133ms vs 134ms），但 4K-backed L1 的 L2 guest copy round 约 285ms 变成每 2.5–4.8s 出现 406–841ms 坏轮次。
- 为设备内存映射（`VM_IO`/`VM_PFNMAP`，如 VFIO BAR）增加新的 `vm_operations_struct` 回调：已实现，未继续推进。

**设计交互**：与 cache-aware scheduling（`CONFIG_SCHED_CACHE`）在 `can_migrate_task()` 相遇，先检查 `migrate_strands_memory()`，再检查 `migrate_degrades_llc()`。

**作者自述限制**：仅在 AMD host 上的 VM 中测量（同 package 远程延迟比本地高 5–13%）；共享 pinned 内存的线程无法区分，样本被均分，若每个线程使用不同节点的内存，所有线程得到同一混合信号。

今日 Zi Yan 的澄清问题正指向 patch 5–7 的逻辑基础：把 accessed-bit 采样「counted as faults」用于判断任务是否受困于不可迁移内存；作者尚未回应这些 semantics 是否如 Zi Yan 所理解。

## 版本演进与当前进展

*current_version: v1（2026-12-06，`<20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>`，8 补丁）*。

- 2026-12-06：v1 首发；当日缓存含 0/8 cover 与 5/8、6/8、7/8 三个补丁，无回复、无 review。
- **2026-12-07（今天）**：Zi Yan 回复 v1 cover（msgid `<314B1CAB-97D6-4783-87A4-2069EC03A0D3@nvidia.com>`），提出关于 CPU placement for pinned memory、counting accesses as faults 的合理性、以及该信号是否用于识别 DMA pinned memory 访问任务并按 preferred node 放置的澄清问题；作者尚无回复，无 v2。

## Maintainer 意见与讨论焦点

- **Zi Yan（NVIDIA，社区 reviewer）**：本日唯一回复。他表示「So this is about improving CPU placement for pinned memory?」，质疑「What is the rationality behind “counting accesses as faults”?」，认为「It is unclear to me how these “counted as faults” accesses can guide NUMA placement.」并猜测设计意图是 ① 识别访问 DMA pinned memory 的任务，② 按 preferred node 放置任务，询问「Am I getting it right?」。这是语义/设计层面的提问，非 NAK。
- **Qiliang Yuan（作者）**：今日未回复。
- **维护者（sched/numa、mm）**：本日缓存未见表态；前期预期需要 mm/mempolicy 与 KVM/secondary MMU 维护者审核 patches 1–4。无 NAK。
- 未决焦点：Zi Yan 的语义澄清（counted-as-faults 如何指导 placement、是否用于识别 pinned-memory 用户）；secondary MMU 只测试不清除的语义；`numa_mem_stuck` 衰减平均阈值的稳健性；与 `CONFIG_SCHED_CACHE` 的交互；仅 AMD VM 测试的覆盖局限。

## 合入评估

*likelihood=medium*。方向清晰、解决真实且长期存在的迁移盲区，8 补丁自洽且带丰富 VM 实测与放弃方案记录，属质量较高的 RFC；但 v1 仅有 Zi Yan 的澄清问题、尚无任何维护者 review，跨 mm 与 sched 两子系统，且 secondary MMU/共享线程等语义需多方确认。*blocking_issues*：① 需回应 Zi Yan 对 counted-as-faults 合理性与 placement 语义的提问；② 仍无维护者 review；③ patches 1–4 需 mm/mempolicy 与 KVM/secondary MMU 维护者审核；④ 测量仅在 AMD host 的 VM 内；⑤ patch 8 实现细节未在 12-06/12-07 缓存中获取到。*next_action*：作者回应 Zi Yan 并澄清 fault 计数如何驱动 `numa_mem_stuck`/placement；补裸机/多拓扑数据与 patch 8 详细说明，等待 mm 与 sched 维护者评审。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a>）作者在 VM（2 package × 4 node，每 node 8 vCPU 与 4 LLC，SLIT 10/15/25/27，guest 内存位于 host huge pages）中交替运行主核与本系列，所有数字来自单次运行：

- 单任务在另一节点的 pinned、hugetlb 或 DAX 内存（3–4 GiB）上 copy（patches 1–3）：每一轮都在该节点稳定；6–9 轮中最慢一轮 copy 快 43–52%。
- nested guest 在其 hugetlb 内存位于另一 package 的部分上 copy（patch 4）：每一轮都能跟到该 package，copy 快 35%。
- 多线程场景（每线程在 node 0 pin 1 GiB 或 hugetlb 映射并做 2^20 次 dependent load，起始于 node 4）：cache-aware scheduling 打开时表格如下：

| threads | before chase (ms) | after chase (ms) | median change | worst change | on package before→after |
|---|---|---|---|---|---|
| pinned 4 | 211 (111-229) | 122 (117-130) | -42% | -43% | 31% → 96% |
| pinned 8 | 212 (122-231) | 142 (131-149) | -33% | -35% | 41% → 94% |
| hugetlb 4 | 126 (115-222) | 115 (113-125) | -9% | -44% | 62% → 96% |
| hugetlb 8 | 132 (116-223) | 124 (116-130) | -6% | -42% | 61% → 92% |

- 失败方案数据：packing 方案使 copy loop 慢 10–19%；清除 secondary MMU 访问位方案在 4K-backed L1 的 L2 guest 中，copy round 由约 285ms 退化为每 2.5–4.8s 出现 406–841ms。
- 本日 Zi Yan 回复未提供新数据。

## 我可以参与的点

- **discussion**：回应 Zi Yan 的问题或协助作者澄清「counted as faults」与 `p->numa_faults_stuck`/`numa_mem_stuck` 的对应关系，说明该信号如何区别于普通 hinting fault 的 placement 决策。
- **testing**：在真实裸机（非 VM）与 Intel/AMD 其他拓扑（2 socket × 多 die、单 socket 多 NUMA）复测 patches 1–3 的收敛与 patches 5–7 的 load-balance 行为；覆盖 VFIO/RDMA/io_uring/DAX 真实负载与共享 pinned 内存模式。
- **review**：重点审 patches 1–4 对 pinned/hugetlb/DAX 的 accessed-bit 采样（`task_numa_work()` 与 `mm/mempolicy.c`、secondary MMU 测试语义、与 `03aa8e4f2732` 的一致性）；审 `numa_mem_stuck` 衰减平均阈值与 `migrate_strands_memory()` 在 `can_migrate_task()`/`sched_balance_rq()` 的放置是否误伤非 stuck 任务。
- **extend**：评估把「不可迁移」信号扩展到其他无法迁移的映射类型，或改进共享 pinned 内存线程的区分信号。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev/
- Zi Yan 回复（今天）: https://lore.kernel.org/all/314B1CAB-97D6-4783-87A4-2069EC03A0D3@nvidia.com/
- v1 5/8（Track whether the memory of a task can follow it）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-5-2af21ad24718@linux.dev/
- v1 6/8（Keep tasks near memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-6-2af21ad24718@linux.dev/
- v1 7/8（Avoid pulling tasks away from memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-7-2af21ad24718@linux.dev/
- tip-bot commit / stable backport: 未获取到
