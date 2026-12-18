---
id: sched-20261208-001
date: '2026-12-08'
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
  review_outcome: 12-06 无 review；12-07 Zi Yan 质疑 counted-as-faults 语义；12-08 Gregory
    Price 认可读法但担忧回归，Zi Yan 提出放宽 03aa8e4f2732，作者逐条答复并给回退数据；无 v2
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Sashiko/社区批评采样实现效率：每 PTE 成本偏高，patch 4 在 PTL 下调用 mmu_notifier_test_young()
  - Gregory Price 担忧放宽 pinned/DAX fault 与调度侧会引入大范围性能回归
  - 仍无 sched/mm 维护者 review；patches 1-4 需 mm/mempolicy 与 secondary MMU 维护者审核
  - 测试仅 AMD host VM；patch 8 细节未在缓存中获取到
  next_action: 作者优化采样路径或补效率/回归数据，回应放宽 03aa8e4f2732 的取舍，补裸机多拓扑结果，等待 mm 与 sched 维护者评审
contribution_opportunities:
- kind: testing
  description: 裸机与 Intel/AMD 多拓扑、VFIO/RDMA/io_uring/DAX 真实负载复测，并实测 hinting fault 变体与当前实现的对比
- kind: review
  description: 审 patches 1-4 accessed-bit 采样效率（PTL 下 mmu_notifier_test_young）与 patches
    5-7 numa_mem_stuck 启发式及迁移约束
- kind: extend
  description: 扩展不可迁移信号到更多映射类型，或设计批量/更高效的 accessed-bit 采样与更细的共享线程区分
- kind: discussion
  description: 就 accessed-bit 采样 vs 放宽 03aa8e4f2732 复用 hinting fault 及 DAX 延迟约束提供数据与意见
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261206-004
- sched-20261207-021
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
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-021-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261207-021</a>：Zi Yan（NVIDIA）首次回复提出澄清问题——他概括该系列「So this is about improving CPU placement for pinned memory?」，质疑「What is the rationality behind “counting accesses as faults”?」，认为不清楚这些「counted as faults」的访问如何指导 NUMA placement；他猜测该系列是想 ① 识别访问 DMA pinned memory 的任务、② 按 preferred node 放置这些任务，并问「Am I getting it right?」。作者当日未回复；无其他 review 或新版本。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-001-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261208-001</a>（今天）：**讨论转向「是否改用现有 hinting fault 机制」与回归风险评估**——Gregory Price 认为作者的读法成立（被忽略的页让 preferred node 成为任务默认放置，若这些页走 fault 会因访问集中而迁移任务），「this seems... reasonable」，但认同不少 Sashiko 反馈本质上是「this is a highly inefficient way of doing this」；Zi Yan 确认理解一致，提出「Maybe we can relax commit 03aa8e4f2732 to still allow faults on these DMA pinned memory and use the faults only for task placement」；Gregory 回应他也考虑过同样方案以及 DAX 映射，但担心「might cause other performance regressions」「There's a lot of space to introduce huge regressions here」。作者 Qiliang Yuan 逐条答复：系列只读 accessed bits（不设 PROT_NONE、不 fault、不迁移），采样结果像 hinting fault 一样计入 `numa_faults[]` 以驱动 `task_numa_placement()`，patches 5–7 再据此把任务留在 preferred node 周围的最低 NUMA domain；他承认采样 walk 每 PTE 开销偏高（patch 4 在 PTL 下调用 `mmu_notifier_test_young()` 尤其如此），并分析放宽 pinned 匿名内存 fault 原理可行但每扫描周期仍会对永不迁移的页触发 hinting fault；对 hugetlb 与 DAX 则不可行（hugetlb 无 prot_numa 路径；DAX 被 `vma_migratable()` 有意拒绝，正是 Gregory 担心的回归来源）。作者给出 cover 实测：对这类内存的 copy loop 变化 -14% 至 +0%，hackbench 0.957s 对 0.959s。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-021-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261207-021</a>）NUMA balancing 通过 hinting faults 获知任务的内存位于哪个节点，因此对「从未通过 hinting fault 触达」的内存一无所知：DMA pinned folios（VFIO、RDMA、io_uring registered buffers）、hugetlb pages、DAX mappings。使用这类内存的任务无法得到 preferred node，负载均衡器会把任务搬到有闲 CPU 的地方（常常是另一个 package），而内存无法跟着任务迁移，每次访问都保持远程。问题在多 NUMA node/package 机器上最严重（2 package × 4 die 的 SLIT 为 10/15/25/27），也最影响按设计就要 pin 或使用 hugetlb 的负载：hugetlb+VFIO 的 VM、RDMA 与 io_uring 用户、DAX。commit `03aa8e4f2732`（"mm: mprotect: always skip dma pinned folio in prot_numa_skip()"）说明 pinned folio 不应被 hinting fault 迁移；本系列保持该前提，只从 pinned/hugetlb/DAX 内存采样 accessed bits 而不安装 hinting PTE、不迁移任何页。

昨日 Zi Yan 质疑「counted as faults」的合理性；今天的增量是三方围绕该语义的进一步澄清：Gregory Price 从调度器视角确认「preferred node 成为默认放置」读得通，但提醒 Sashiko 的批评指向实现效率；Zi Yan 与 Gregory 进而讨论能否放宽 `03aa8e4f2732` 让 pinned 内存继续走 hinting fault、只用 fault 做任务放置，以及 DAX 映射同类方案的风险。作者回复明确本系列不做 PTE 改动与迁移、只把 accessed-bit 采样结果计入 fault 计数以复用现有 placement 逻辑，并对比了 fault 变体与 hugetlb/DAX 的限制。作者同时确认 patches 5–7 的放置限制只作用于「样本多数落在不可迁移内存」的任务，但承认这些样本会像 hinting fault 一样影响任何触达此类内存任务的 preferred node。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-021-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261207-021</a>）8 个补丁（`base-commit: 19cc08c1a6a650f8e54c0461ff198be6448f425d`，7 files +400/-4）：

1. **`sched/numa: Sample the accessed bits of pinned memory`**：在 `task_numa_work()` 中采样 pinned 内存的 accessed bits，不安装 hinting PTE、不迁移；被访问的页按其所在节点记为 fault，保留 `03aa8e4f2732` 跳过 dma pinned folio 的理由。
2. **`sched/numa: Cover hugetlb mappings with accessed-bit sampling`**：把 accessed-bit 采样扩展到 hugetlb 映射。
3. **`sched/numa: Extend accessed-bit sampling to DAX mappings`**：扩展到 DAX 映射。
4. **`mm/mempolicy: consult secondary MMUs when sampling accessed bits`**：采样时**测试** secondary MMU 的 accessed bits 而不清除它们。
5. **`sched/numa: Track whether the memory of a task can follow it`**：新增 `TNF_UNMOVABLE` 标志；`task_numa_fault()` 把带 `TNF_MIGRATE_FAIL` 或 `TNF_UNMOVABLE` 的 fault 累加到 `p->numa_faults_stuck`；`task_numa_work()` 采样得到的 `node_pages[nid]` 以 `TNF_UNMOVABLE | (nid == task_node(p) ? TNF_FAULT_LOCAL : 0)` 记账。`update_task_scan_period()` 在每个 scan period 结束衰减平均：`numa_stuck_avg = numa_stuck_avg/2 + numa_faults_stuck`、`numa_total_avg = numa_total_avg/2 + numa_faults_locality[0] + numa_faults_locality[1]`，当 `numa_stuck_avg * 2 > numa_total_avg` 时置 `p->numa_mem_stuck = true`。
6. **`sched/numa: Keep tasks near memory that cannot follow them`**：新增 `numa_node_nearby(pref_nid, nid)`（取 `pref_nid` 第一个 CPU 的 `per_cpu(sd_numa, cpu)`，判断 `nid` 是否落在其 span 内）；`task_numa_migrate()` 对 `p->numa_mem_stuck` 任务跳过 `pref_nid` 所在最低 NUMA domain 之外的候选节点；`task_numa_compare()` 也不把这种任务 swap 出该 domain，domain 内仍正常分散。
7. **`sched/fair: Avoid pulling tasks away from memory that cannot follow them`**：新增 `migrate_strands_memory(p, env)`（要求 `sched_numa_balancing` 静态键开启、`env->sd->flags & SD_NUMA`、`p->numa_mem_stuck`、`pref != NUMA_NO_NODE`；源节点在 `pref` 的 nearby domain 内而目标在其外时返回 true；除非 `env->src_rq->cfs.h_nr_runnable <= 1` 或 `numa_nearby_cpu_idle(p, env->src_cpu)` 附近有 idle CPU 才放行），置于 `can_migrate_task()` 的 `LBF_ACTIVE_LB` 快捷判断之前；`sched_balance_rq()` 的 active balance 入口在发现 `busiest->curr` 会被拒绝时直接 `out_one_pinned`。
8. **`sched/numa: Share sampled accesses between the threads of a process`**：把一个进程的采样在进程内各线程间共享，使所有线程都获得信号与保护，而不仅是执行 scan 的那个线程。

**今天的技术澄清与备选方案讨论**：

- 作者确认采样结果「Counted into numa_faults[] like hinting faults」，于是 `task_numa_placement()` 会把 pinned/hugetlb/DAX 内存所在节点选为 preferred node，现有 preferred-node 迁移与 `numa_group` 代码无需改动即可复用；patches 5–7 只对「样本多数命中不可迁移内存」的任务禁止被移出 preferred node 周围最低 NUMA domain，且「Yes, it is about CPU placement only; nothing is migrated.」
- 对 pinned 匿名内存，放弃的备选是放宽 `03aa8e4f2732`（去掉 `folio_can_map_prot_numa()` 的 `folio_maybe_dma_pinned()` 检查并在 `do_numa_page()` 跳过迁移尝试）：能省掉 03aa8e4f2732 针对的无效迁移周期，但每个 scan period 任务仍会对每个扫描页触发一次永不会迁移的 hinting fault；作者指出从 `task_numa_work()` 直接测试 accessed bits 能得到相同的 per-node 计数，且不改 PTE、不 fault；作者**未测试** fault 变体（「I have not measured the fault variant」）。
- 该 fault 变体无法扩展到 hugetlb（`task_numa_work()` 跳过 hugetlb VMAs，且 hugetlb 没有 prot_numa 路径，`hugetlb_change_protection()` 与 `hugetlb_fault()` 都需新增 NUMA hinting 支持）和 DAX（`vma_migratable()` 有意拒绝 DAX，理由为「DAX device mappings require predictable access latency, so avoid incurring periodic faults」）。
- 作者同意采样路径效率可改进：每个 PTE 的工作比需要的多，patch 4 在 PTE 锁（PTL）下调用 `mmu_notifier_test_young()` 是最突出的一处。
- 先前记录但放弃的方案保持不变：把任务 packing 到内存节点（copy loop 慢 10–19%）；清除 secondary MMU accessed bits 而非测试（4K-backed L1 的 L2 guest 出现 406–841ms 坏轮次）；为 `VM_IO`/`VM_PFNMAP` 增加新的 `vm_operations_struct` 回调。

## 版本演进与当前进展

*current_version: v1（2026-12-06，`<20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>`，8 补丁）*。

- 2026-12-06：v1 首发；缓存含 0/8 cover 与 5/8–7/8 三个补丁；当日零回复。
- 2026-12-07：Zi Yan 提问 counted-as-faults 语义与 placement 合理性；作者未回复。
- **2026-12-08（今天）**：Gregory Price 两封（00:20、02:55）认可作者对 preferred node 的解释并表达回归担忧；Zi Yan（01:34）确认理解并提出放宽 `03aa8e4f2732` 的备选；作者 Qiliang Yuan 两封（10:30、10:33）逐条回复采样/fault 语义、效率批评、pinned/hugetlb/DAX 可行性与实测回退数据。无 v2、无代码改动、无维护者 review。

## Maintainer 意见与讨论焦点

- **Zi Yan（NVIDIA，社区 reviewer）**：先确认自己的理解为「these accesses are used to identify tasks for your NUMA placement policy」；今天在作者/ Gregory 解释后表示「OK, it matches my understanding.」，并提出备选「Maybe we can relax commit 03aa8e4f2732 to still allow faults on these DMA pinned memory and use the faults only for task placement.」。未见明确 NAK。
- **Gregory Price（Meta，社区 reviewer）**：认为「since these pages are ignored, the preferred node becomes the default placement for the task. If these pages had incurred faults, it would have migrated the tasks because the accesses are highly concentrated there. this seems... reasonable.」；同时提醒「a lot of the sashiko feedback is essentially 'this is a highly inefficient way of doing this'，which a brief look at the code seems to reinforce」；对放宽 `03aa8e4f2732` 的想法回应「I'd considered the same, along with DAX mappings. Although that might cause other performance regressions. There's a lot of space to introduce huge regressions here.」
- **Qiliang Yuan（作者）**：澄清只做 CPU placement、不迁移任何页；解释 samples 同时完成「选择 preferred node」与「标记 stuck 任务」两步；承认采样 walk 每 PTE 开销过高（尤其是 patch 4 在 PTL 下调用 `mmu_notifier_test_young()`）；比较 fault 变体（pinned 匿名内存可行但每周期仍有 wasted hinting fault，未实测；hugetlb 需补 NUMA hinting 支持；DAX 与 `vma_migratable()` 的延迟可预测性设计冲突）；强调新限制只作用于样本多数命中不可迁移内存的任务，且 domain 内仍正常负载均衡。
- **调度/NUMA 维护者（Peter Zijlstra、Ingo Molnar、Vincent Guittot 等）与 mm/KVM 维护者**：本日缓存未见表态。
- 主要未决点：Sashiko 批评的实现效率（PTE 级采样与 `mmu_notifier_test_young()` 的 PTL 成本）；是否应放宽 `03aa8e4f2732` 复用 hinting fault；DAX/一般任务的回归风险（作者称 copy loop 变化 -14% 至 +0%，但 Gregory 担心大范围回归）；patches 1–4 的 mm/secondary MMU 语义仍无 mm 维护者 review。

## 合入评估

*likelihood=medium*。方向获两位社区 reviewer 理解与部分认可（Zi Yan 确认语义、Gregory 认为「reasonable」），作者对效率质疑与替代方案给出了具体对比，且只读 accessed bits 的设计避免了 PTE 与迁移风险；但仍无任何维护者 review，跨 mm 与 sched 两子系统，采样效率与回归担忧尚未收敛。*blocking_issues*：① 实现效率批评（每 PTE 采样成本、patch 4 在 PTL 下调用 `mmu_notifier_test_young()`）待优化或论证；② Gregory 对放宽 pinned/DAX fault 及调度侧回归的担忧待评估；③ patches 1–4 需 mm/mempolicy 与 KVM/secondary MMU 维护者审核；④ 测试仅 AMD host 上的 VM；⑤ 仍无 sched 维护者评审与 v2。*next_action*：作者优化采样路径或给出更充分的性能/回归数据，补裸机与多拓扑结果及 patch 8 细节，回应 Zi Yan/Gregory 关于放宽 `03aa8e4f2732` 的取舍，等待 mm 与 sched 维护者评审。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-004-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261206-004</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-021-sched-numa-placement-signal-for-memory-that-numa-balancing-c.html">sched-20261207-021</a>）作者 VM 测试（2 package × 4 node，每 node 8 vCPU 与 4 LLC，SLIT 10/15/25/27，guest 内存位于 host huge pages）：

- 单任务在另一节点的 pinned、hugetlb 或 DAX 内存（3–4 GiB）上 copy（patches 1–3）：每轮稳定留在该节点，6–9 轮中最慢一轮 copy 快 43–52%。
- nested guest 在其 hugetlb 内存位于另一 package 的部分上 copy（patch 4）：每轮跟到该 package，copy 快 35%。
- 多线程场景（每线程在 node 0 pin 1 GiB 或 hugetlb 映射并做 2^20 次 dependent load，起始 node 4），cache-aware scheduling 打开时：

| threads | before chase (ms) | after chase (ms) | median change | worst change | on package before→after |
|---|---|---|---|---|---|
| pinned 4 | 211 (111-229) | 122 (117-130) | -42% | -43% | 31% → 96% |
| pinned 8 | 212 (122-231) | 142 (131-149) | -33% | -35% | 41% → 94% |
| hugetlb 4 | 126 (115-222) | 115 (113-125) | -9% | -44% | 62% → 96% |
| hugetlb 8 | 132 (116-223) | 124 (116-130) | -6% | -42% | 61% → 92% |

- 今天作者补充的 cover 回退数据：对这类内存的 copy loop（追求带宽而非 locality）变化 -14% 至 +0%；hackbench 0.957s 对 0.959s。
- 失败方案数据（前日）：packing 方案使 copy loop 慢 10–19%；清除 secondary MMU 访问位方案在 4K-backed L1 的 L2 guest 中，copy round 由约 285ms 退化为每 2.5–4.8s 出现 406–841ms。作者明确表示 fault 变体「I have not measured」。

## 我可以参与的点

- **testing**：在真实裸机（非 VM）与 Intel/AMD 多拓扑（2 socket × 多 die、单 socket 多 NUMA）复测 patches 1–3 的收敛与 patches 5–7 的 load-balance 行为；覆盖 VFIO/RDMA/io_uring/DAX 真实负载与共享 pinned 内存模式，并实测 Zi Yan/Gregory 提出的 hinting fault 变体与当前实现的开销/回归对比。
- **review**：重点审 patches 1–4 的 accessed-bit 采样实现，尤其 `task_numa_work()` 的每 PTE 成本与 patch 4 在 PTL 下调用 `mmu_notifier_test_young()` 的开销，以及 `03aa8e4f2732` 放宽后 `do_numa_page()` 跳过迁移的可行性；审 `numa_mem_stuck` 衰减平均阈值与 `migrate_strands_memory()` 在 `can_migrate_task()`/`sched_balance_rq()` 的放置是否误伤非 stuck 任务。
- **extend**：评估把「不可迁移」信号扩展到更多映射类型，或设计更高效的采样方式（避免每 PTE mmu_notifier 测试、批量读 accessed bits）；改进共享 pinned 内存线程的区分信号。
- **discussion**：就「直接读 accessed bits」与「放宽 `03aa8e4f2732` 复用 hinting fault」的取舍、以及 DAX 延迟可预测性约束在列表上提供数据与意见。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev/
- Zi Yan 前日澄清问题: https://lore.kernel.org/all/314B1CAB-97D6-4783-87A4-2069EC03A0D3@nvidia.com/
- Gregory Price 回复（今天）: https://lore.kernel.org/all/179666043235.2841792.13416252302668729373.b4-reply@b4/
- Zi Yan 再回复（今天）: https://lore.kernel.org/all/CE04EB11-F03F-4C45-A5BC-F6950AD2B9C0@nvidia.com/
- Gregory Price 再回复（今天）: https://lore.kernel.org/all/179666974051.2841792.680661504294918838.b4-reply@b4/
- Qiliang Yuan 回复其一（今天）: https://lore.kernel.org/all/20261208023029.3779574-1-qiliang.yuan@linux.dev/
- Qiliang Yuan 回复其二（今天）: https://lore.kernel.org/all/20261208023356.3798598-1-qiliang.yuan@linux.dev/
- v1 5/8（Track whether the memory of a task can follow it）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-5-2af21ad24718@linux.dev/
- v1 6/8（Keep tasks near memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-6-2af21ad24718@linux.dev/
- v1 7/8（Avoid pulling tasks away from memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-7-2af21ad24718@linux.dev/
- tip-bot commit: 未获取到
- stable backport: 未获取到
