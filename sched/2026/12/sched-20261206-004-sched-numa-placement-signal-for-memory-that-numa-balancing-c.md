# sched/numa: Placement signal for memory that NUMA balancing cannot migrate

## TL;DR
Qiliang Yuan 的 8 补丁 RFC 系列为 NUMA balancing 增加「内存无法迁移」的放置信号：对 DMA pinned folio、hugetlb 与 DAX 内存，`task_numa_work()` 不再靠 hinting fault，而是直接采样其 accessed bits（patches 1–4，含 secondary MMU 测试），并在任务级统计「大多数 fault 落在不可迁移内存」时置 `numa_mem_stuck`（patch 5），据此在 NUMA placement（patch 6）与负载均衡（patch 7）中把任务限制在 preferred node 周围最低一级 NUMA domain 内，patch 8 再把采样在进程线程间共享。动机明确、设计完整、带相当丰富的 VM 实测数据（整系列使多线程 pointer-chase 中位数改善 -6% 至 -42%，最慢线程 -35% 至 -44%，on-package 比例由 31–62% 升至 92–96%，copy/hackbench 基本无回退），还记录了试过但放弃的方案。v1 刚发出，本日零回复、无 review。

## 背景与问题
NUMA balancing 通过 hinting faults 获知任务的内存位于哪个节点，因此对「从未通过 hinting fault 触达」的内存一无所知：

- DMA pinned folios（VFIO、RDMA、io_uring registered buffers）；
- hugetlb pages；
- DAX mappings。

使用这类内存的任务无法从中得到 preferred node，负载均衡器会把任务搬到有闲 CPU 的地方——常常是另一个 package；而内存无法跟着任务迁移，于是每次访问都保持远程。问题在多 NUMA node/package 的机器上最严重（每个 die 有自己的内存控制器，2 package × 4 die 的 SLIT 为 10/15/25/27），也最影响按设计就要 pin 或使用 hugetlb 的负载：hugetlb+VFIO 的 VM、RDMA 与 io_uring 用户、DAX。

相关背景：commit `03aa8e4f2732`（"mm: mprotect: always skip dma pinned folio in prot_numa_skip()"）说明 pinned folio 不应被 hinting fault 迁移；本系列保持该前提，只从 pinned/hugetlb/DAX 内存采样 accessed bits 而不安装 hinting PTE、不迁移任何页。

## 技术方案
8 个补丁（`base-commit: 19cc08c1a6a650f8e54c0461ff198be6448f425d`，7 files +400/-4；本次缓存含 0/8、5/8、6/8、7/8）：

1. **`sched/numa: Sample the accessed bits of pinned memory`**（patch 1）：在 `task_numa_work()` 中采样 pinned 内存的 accessed bits，不安装 hinting PTE、不迁移；被访问的页按其所在节点记为 fault，保留 `03aa8e4f2732` 跳过 dma pinned folio 的理由。
2. **`sched/numa: Cover hugetlb mappings with accessed-bit sampling`**（patch 2）：把 accessed-bit 采样扩展到 hugetlb 映射。
3. **`sched/numa: Extend accessed-bit sampling to DAX mappings`**（patch 3）：扩展到 DAX 映射；单任务在另一个节点的 pinned/hugetlb/DAX 内存（3–4 GiB）上 copy，每一轮都能收敛到该节点。
4. **`mm/mempolicy: consult secondary MMUs when sampling accessed bits`**（patch 4）：采样时**测试** secondary MMU 的 accessed bits 而不清除它们（对应 `mm/mempolicy.c` 改动）；nested guest 在其 hugetlb 内存位于另一 package 的部分上 copy 时，每一轮都能跟到该 package。
5. **`sched/numa: Track whether the memory of a task can follow it`**（patch 5）：新增 `TNF_UNMOVABLE` 标志（`include/linux/sched/numa_balancing.h`）；`task_numa_fault()` 把带 `TNF_MIGRATE_FAIL` 或 `TNF_UNMOVABLE` 的 fault 累加到 `p->numa_faults_stuck`；`task_numa_work()` 采样得到的 `node_pages[nid]` 以 `TNF_UNMOVABLE | (nid == task_node(p) ? TNF_FAULT_LOCAL : 0)` 记账。`update_task_scan_period()` 在每个 scan period 结束时像 `numa_faults` 一样做衰减平均：`numa_stuck_avg = numa_stuck_avg/2 + numa_faults_stuck`、`numa_total_avg = numa_total_avg/2 + numa_faults_locality[0] + numa_faults_locality[1]`，当 `numa_stuck_avg * 2 > numa_total_avg` 时置 `p->numa_mem_stuck = true`。之所以要跨 period 衰减而不是看单 period：period 计数器会在 placement 读取前被清零，采样又随 scan 到达，某些 period 会一个样本都没有而翻转结论。`task_numa_fault()` 的 NUMA 重置路径同时清零这些新字段。
6. **`sched/numa: Keep tasks near memory that cannot follow them`**（patch 6）：新增 `numa_node_nearby(pref_nid, nid)`——取 `pref_nid` 第一个 CPU 的 `per_cpu(sd_numa, cpu)`，判断 `nid` 是否落在该 `sd_numa` span 内（即 `sched_domains_numa_distance[]` 第一级远程距离覆盖的节点，在 multi-die package 的 SLIT 下就是一个 package）。`task_numa_migrate()` 对 `p->numa_mem_stuck` 的任务跳过 `pref_nid` 所在最低 NUMA domain 之外的候选节点；`task_numa_compare()` 中也不把这种任务 swap 出该 domain 以给别的任务腾位置。domain 内的节点仍正常用于分散任务，不会全挤在内存所在节点。
7. **`sched/fair: Avoid pulling tasks away from memory that cannot follow them`**（patch 7）：新增 `migrate_strands_memory(p, env)`（要求 `sched_numa_balancing` 静态键开启、`env->sd->flags & SD_NUMA`、`p->numa_mem_stuck`、`pref != NUMA_NO_NODE`；当源节点在 `pref` 的 nearby domain 内而目标节点在其外时返回 true；除非 `env->src_rq->cfs.h_nr_runnable <= 1` 或 `numa_nearby_cpu_idle(p, env->src_cpu)` 附近有 idle CPU 才放行）。该检查放在 `can_migrate_task()` 中 `LBF_ACTIVE_LB` 快捷判断之前，使 regular 与 active balancing 一致遵守 placement 侧约束；`sched_balance_rq()` 的 active balance 入口在发现 `busiest->curr` 会被拒绝时直接 `out_one_pinned`，不为注定失败的 active balance 唤醒 stopper。domain 内的迁移仍走常规规则。
8. **`sched/numa: Share sampled accesses between the threads of a process`**（patch 8，未入缓存）：把一个进程的采样在进程内各线程间共享，使所有线程都获得信号与保护，而不仅是执行 scan 的那个线程。

**试过并放弃的方案（作者记录，对判断合入有价值）**：

- 把这类任务 packing 到内存节点（允许 imbalance 到 `imb_numa_nr` 而非 `NUMA_IMBALANCE_MIN`）：在本系列之上，pointer chase 变化在 2% 内，但 copy loop 慢 10–19%。
- 清除 secondary MMU 的 accessed bits 而非测试：在 L1 内存由 huge pages 支撑时放置与 copy 时间相当（133ms vs 134ms），但 4K-backed L1 的 L2 guest copy round 约 285ms 变成每 2.5–4.8s 出现 406–841ms 坏轮次。
- 为设备内存映射（`VM_IO`/`VM_PFNMAP`，如 VFIO BAR）增加新的 `vm_operations_struct` 回调：已实现，未继续推进。

**设计交互**：与 cache-aware scheduling（`CONFIG_SCHED_CACHE`）在 `can_migrate_task()` 相遇，先检查 `migrate_strands_memory()`，再检查 `migrate_degrades_llc()`；两者关注点不同（前者是持有 DRAM 的 NUMA 节点，典型为 GB 级，后者按 CPU 时间把同进程线程聚到一个 LLC 并为超出 LLC 的进程让路）。

**作者自述限制**：仅在 AMD host 上的 VM 中测量（同 package 远程延迟比本地高 5–13%）；共享 pinned 内存的线程无法区分，样本被均分，若每个线程使用不同节点的内存，所有线程得到同一混合信号。

## 版本演进与当前进展
*current_version: v1（2026-12-06，`<20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>`，8 补丁）*。

- 2026-12-06：v1 首发；本次缓存含 0/8 cover 与 5/8、6/8、7/8 三个补丁（1–4 与 8 未入缓存，技术要点由 cover 描述）。当日无回复、无 review 意见。

## Maintainer 意见与讨论焦点
本日未获取到任何维护者或社区成员回复；v1 刚发出。可预期的讨论焦点：

- 跨子系统：patches 1–4 涉及 `mm/mempolicy.c` 与 `include/linux/mm*`（secondary MMU 访问位采样），需要 mm 维护者意见；patches 5–7 在 `kernel/sched/fair.c`，需要 sched/NUMA balancing 维护者审核。
- secondary MMU accessed bit **只测试不清除**的语义：作者记录清除方案在 4K-backed L2 guest 中造成严重尾延迟，测试方案的取舍需要 KVM/MMU notifier 维护者确认。
- `numa_mem_stuck` 基于衰减平均的启发式（一个 scan period 的多数 fault）在混合负载、线程共享 pinned 内存等场景的稳定性；patch 8 的跨线程共享如何避免把单线程信号过度扩散。
- 与 `CONFIG_SCHED_CACHE`、`can_migrate_task()` 现有规则的优先级与交互。
- 测试仅限 AMD VM：是否需要在更多拓扑/裸机上验证。

## 合入评估
*likelihood=medium*。方向清晰、解决真实且长期存在的迁移盲区，8 补丁自洽且包含 selftest 以外的实测数据与失败方案记录，属于质量较高的 RFC；但 v1 尚无任何 review，跨 mm 与 sched 两子系统，且 secondary MMU/共享线程等语义需多方确认。*blocking_issues*：① 零 review（v1 刚发出）；② patches 1–4 需 mm/mempolicy 与 KVM/secondary MMU 维护者审核；③ 测量仅在 AMD host 的 VM 内、规模有限；④ 共享 pinned 内存线程无法区分等已知限制需要评估是否影响核心用例；⑤ 与 cache-aware scheduling 的交互需确认。*next_action*：等 mm 与 sched 维护者评审；作者可补充裸机/其他架构拓扑数据、以及 patch 8 的详细实现说明（本次缓存未含）。

## 效果评估
作者在 VM（2 package × 4 node，每 node 8 vCPU 与 4 LLC，SLIT 10/15/25/27，guest 内存位于 host huge pages）中，交替运行主核与本系列，所有数字来自单次运行：

- 单任务在另一节点的 pinned、hugetlb 或 DAX 内存（3–4 GiB）上 copy（patches 1–3）：每一轮都在该节点稳定；6–9 轮中最慢一轮 copy 快 43–52%。
- nested guest 在其 hugetlb 内存位于另一 package 的部分上 copy（patch 4）：每一轮都能跟到该 package，copy 快 35%。
- 多线程场景（每线程在 node 0 pin 1 GiB 或 hugetlb 映射并做 2^20 次 dependent load，起始于 node 4）：cache-aware scheduling 关闭时，整系列中位数变化 -34%、-38%、-9%、-26%，最慢线程 -49%、-36%、-43%、-42%，on-package 时间占比由 31–62% 升至 92–96%（表格见 cover）；copy loop 变化 -14% 至 +0%；16 组 hackbench 为 0.957s 对 0.959s。cache-aware scheduling 打开时表格：

| threads | before chase (ms) | after chase (ms) | median change | worst change | on package before→after |
|---|---|---|---|---|---|
| pinned 4 | 211 (111-229) | 122 (117-130) | -42% | -43% | 31% → 96% |
| pinned 8 | 212 (122-231) | 142 (131-149) | -33% | -35% | 41% → 94% |
| hugetlb 4 | 126 (115-222) | 115 (113-125) | -9% | -44% | 62% → 96% |
| hugetlb 8 | 132 (116-223) | 124 (116-130) | -6% | -42% | 61% → 92% |

- 失败方案数据：packing 方案使 copy loop 慢 10–19%；清除 secondary MMU 访问位方案在 4K-backed L1 的 L2 guest 中，copy round 由约 285ms 退化为每 2.5–4.8s 出现 406–841ms。

## 我可以参与的点
- **testing**：在真实裸机（非 VM）与 Intel/AMD、其他拓扑（如 2 socket × 多 die、单 socket 多 NUMA）上复测 patches 1–3 的收敛与 patches 5–7 的 load-balance 行为；覆盖 VFIO/RDMA/io_uring/DAX 真实负载与共享 pinned 内存模式，补上作者「仅 AMD VM」的空白。
- **review**：重点审 patches 1–4 对 pinned/hugetlb/DAX 的 accessed-bit 采样（`task_numa_work()` 与 `mm/mempolicy.c` 的改动、secondary MMU 测试语义、是否与 `03aa8e4f2732` 冲突）；审 `numa_mem_stuck` 衰减平均阈值与 `migrate_strands_memory()` 在 `can_migrate_task()`/`sched_balance_rq()` 的放置是否会误伤非 stuck 任务。
- **extend**：评估把「不可迁移」信号扩展到其他无法迁移的映射类型或 cgroup/内存策略；设计更好的共享 pinned 内存线程区分信号（作者已列为限制）。
- **discussion**：就 secondary MMU accessed bits「测试 vs 清除」以及 patch 8 的跨线程样本共享策略在列表提供数据/意见。

## 参考链接
- v1 cover: https://lore.kernel.org/all/20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev/
- v1 5/8（Track whether the memory of a task can follow it）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-5-2af21ad24718@linux.dev/
- v1 6/8（Keep tasks near memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-6-2af21ad24718@linux.dev/
- v1 7/8（Avoid pulling tasks away from memory that cannot follow them）: https://lore.kernel.org/all/20261206-feat-numab-series-v1-7-2af21ad24718@linux.dev/
- v1 1/8–4/8、8/8 邮件正文: 未获取到（本次数据源只含 0/8 与 5/8–7/8）
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261206-004
date: '2026-12-06'
subject: "sched/numa: Placement signal for memory that NUMA balancing cannot migrate"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>"
lore_url: "https://lore.kernel.org/all/20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev/"
authors: [Qiliang Yuan]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261206-feat-numab-series-v1-0-2af21ad24718@linux.dev>"
    date: '2026-12-06'
    summary: "8 补丁：pinned/hugetlb/DAX accessed-bit 采样（patches 1-4）、numa_mem_stuck 统计（5）、placement 与 load balance 限制在 preferred node 周围最低 NUMA domain（6-7）、进程线程间共享样本（8）；附 VM 实测与放弃方案"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v1 尚无任何 review"
    - "patches 1-4 涉及 mm/mempolicy 与 secondary MMU 语义，需 mm 维护者审核"
    - "实测仅 AMD host 上的 VM，规模与拓扑覆盖有限"
    - "共享 pinned 内存的线程无法区分、与 cache-aware scheduling 的交互待确认"
  next_action: "等 mm 与 sched 维护者评审；作者补裸机/多拓扑数据与 patch 8 详细说明"
contribution_opportunities:
  - kind: testing
    description: "在裸机、Intel/AMD 多拓扑与 VFIO/RDMA/io_uring/DAX 真实负载复测并补数据"
  - kind: review
    description: "审 patches 1-4 的 accessed-bit 采样/secondary MMU 语义与 patches 5-7 的 numa_mem_stuck 启发式及迁移约束"
  - kind: extend
    description: "扩展不可迁移信号到更多映射类型或改进共享 pinned 内存线程的区分"
  - kind: discussion
    description: "就 secondary MMU 访问位测试/清除取舍与 patch 8 跨线程共享策略提供数据与意见"
generated_at: "2026-12-06T23:50:00+08:00"
source_email_count: 4
related_articles: []
tags: [numa_balancing, load_balance, perf]
---
