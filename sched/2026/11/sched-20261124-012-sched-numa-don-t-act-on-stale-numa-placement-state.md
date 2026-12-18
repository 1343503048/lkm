# sched/numa: Don't act on stale NUMA placement state

## TL;DR

Andrea Righi 发 3 补丁系列，先清理 fair 类对「陈旧 NUMA placement 状态」的错误使用，作为后续 sched_ext NUMA balancing 支持的前置：`p->numa_preferred_nid`、NUMA fault 统计与由其派生的 cache-aware footprint 在运行时关闭 NUMA balancing 后从不重置，而 `find_idlest_group()` 与 load balancer 的 fbq 分类仍在使用它们；从 mode 1/3 切到 0/2 前已 armed 的 hinting fault PTE 仍会驱动任务/页迁移。patch 1 用 `sched_numa_balancing` static key gate 住选核与 fbq 分类并丢弃清理后的 top-tier fault，patch 2 在内存侧只在 `NUMA_BALANCING_NORMAL` 下迁移并让禁用后的 `task_numa_work()` 不再 arm 新 fault，patch 3 只让 fair 任务作为 `task_numa_compare()` 的 swap partner（避免搬动 RT/DL/sched_ext 任务）。作者在 2 节点 VM 上给出切换 `numa_balancing` 后 8 秒内迁移页数从 184158/114703 降到 0/0 的对照数据。当日刚发出，无 review。

## 背景与问题

作者在推进 sched_ext 的 NUMA balancing 支持时被 reviewer 指出：BPF 调度器会读到的 `p->numa_preferred_nid` 等状态可能过期——NUMA balancing 在运行时被关闭后停止更新但从不 reset，而 fair 类仍有部分路径在使用它；社区约定先做此清理、再在其上构建 sched_ext 支持（本系列不依赖 sched_ext）。

具体问题：

- `numa_balancing=1` 与 `3`（`NUMA_BALANCING_NORMAL` 置位）时所有被扫描内存都喂给 placement 状态；`numa_balancing=2`（仅 memory tiering）时只有从慢层 promoted 的 folios 会。
- 运行时切换 `numa_balancing` 不会重置状态：
  - 关闭时状态不再更新，但 `find_idlest_group()`（慢唤醒路径在 NUMA 层有 spare capacity 时把任务导向 preferred node）与 load balancer 基于 `rq->nr_numa_running`/`nr_preferred_running` 的 fbq 分类仍使用 preferred node（不检查 NUMA balancing 是否启用）；
  - 从 1 或 3 切到 0 或 2 之前 armed 的 PTE 可能很久以后才 fault，仍会按旧状态更新 placement、迁移任务、在 top-tier 节点间迁移 folio，仿佛 `NUMA_BALANCING_NORMAL` 仍置位。
- patch 3 的问题：NUMA balancing 迁移 fair 任务时，`task_numa_compare()` 把目标 CPU 上当前运行的任务当 swap partner，若选中则 `migrate_swap()` 把它换到源 CPU；但该任务可能是 RT、deadline 或 sched_ext partial mode 下的 BPF 任务——①其放置由自己的调度类决定，fair 不应覆盖；②swap 以 `task_h_load(cur)` 衡量，而非 fair 任务（含 sched_ext 任务）的 load avg 不会更新，决策基于陈旧负载。Vladimir Vdovin 在 sched_ext partial mode 下命中此问题，Peter Zijlstra 建议直接检查 fair 调度类而非特判 sched_ext。

## 技术方案

3 补丁（kernel/sched/fair.c，+50/-7）：

- **patch 1 `sched/numa: Ignore stale task placement state`**（Suggested-by K Prateek Nayak）：在 `fbq_classify_group()`/`fbq_classify_rq()` 与 `sched_balance_find_dst_group()` 的 `SD_NUMA` 分支用 `static_branch_likely(&sched_numa_balancing)` gate 住，关闭时返回 `!CONFIG_NUMA_BALANCING` stub 同款值（group 返回 `all`、rq 返回 `regular`）；static key 在同一次平衡过程里变化只会让「rt > fbq_type」跳过更不常发生，不会错误跳过 rq；`nr_numa_running`/`nr_preferred_running` 仍在 enqueue/dequeue 无条件更新（防止跨 static key 切换导致计数失衡）。`task_numa_fault()` 新增：当 `!(sysctl_numa_balancing_mode & NUMA_BALANCING_NORMAL) && !migrated` 时直接返回，丢弃切换前 armed 的 top-tier fault、保留 promotion 产生的 fault。
- **patch 2 `sched/numa: Don't migrate memory on stale placement state`**：`should_numa_migrate_memory()` 在 promotion（慢层 folio）路径之后加 `if (!(sysctl_numa_balancing_mode & NUMA_BALANCING_NORMAL)) return false;`，使残留 hinting fault 只恢复映射不迁移；`task_numa_work()` 在 `!static_branch_likely(&sched_numa_balancing)` 时直接返回（在重新 arm work 之前），不再 arm 新 fault，memory tiering mode 仍可推进 promotion。
- **patch 3 `sched/numa: Only pick a fair task as a swap partner`**（`Fixes: fb13c7ee0ed3`，Suggested-by Peter Zijlstra，Reported-by Vladimir Vdovin）：`task_numa_compare()` 的 `cur` 过滤条件增加 `cur->sched_class != &fair_sched_class`，非 fair 任务视同 kthread：不 swap，但仍允许迁移任务单独移动到目标 CPU。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124070011.2498455-1-arighi@nvidia.com>`，3 补丁）*。首版发出，当日无 review。作者说明该系列无 sched_ext 依赖、修好 fair 自身问题，后续 sched_ext 系列将基于它提交；补丁给出 git tree 与完整 vng/多节点复现命令。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。方向源自前期与 Peter Zijlstra 的评审约定（cover 引用多条 lore 讨论链接）：先清理 stale placement state，再在其上做 sched_ext NUMA 支持；patch 3 的实现方式直接采纳 Peter 的建议（检查 `fair_sched_class` 而非特判 sched_ext）。潜在讨论点：`fbq_classify_group()` 返回 `all` 与 `fbq_classify_rq()` 返回 `regular` 的不对称是否会引起额外 skip；以及 static key 在 `sched_balance_find_dst_group()` 与 `task_numa_fault()` 的热路径可用性。

## 合入评估

*likelihood=medium*。问题真实、方案与 Peter/社区前期结论一致，带清晰的前后对照数据与复现步骤；但当日无任何正式 review，且改动涉及唤醒快路径（`sched_balance_find_dst_group()`）的 static key 检查与 swap partner 选择语义。*blocking_issues*：无 review 表态；patch 1 的 static key gating 与 fbq 分类返回值变化需 Vincent/Peter 确认。*next_action*：等 sched/fair 维护者（Peter Zijlstra、Vincent Guittot、K Prateek Nayak）评审 3 个补丁。

## 效果评估

cover 给出作者自测（均为 2 节点 VM / 3 节点 vng）：

- 2 节点 VM：单线程任务在 node 1，1GB 内存最初在 node 0 触碰，内存仍在迁移时把 `numa_balancing` 从 1 切到 0 或 2；切换后 8 秒内迁移的页数：
  - `1 -> 0`：tip/sched/core 184158，本系列 0；
  - `1 -> 2`：tip/sched/core 114703，本系列 0。
- 3 节点 vng（node 2 为较慢、无 CPU 的 memory tier，经 dax/kmem onlining）：`numa_balancing=2` 时 promoted folios 仍按原样喂养 placement 状态（preferred node 1、记录 fault 数与 tip/sched/core 相同）；`numa_balancing 3 -> 2`（一半内存 node 0、一半 node 2，切换时 node 0 内存仍在迁移）后 10 秒：tip/sched/core 仍从 node 0 迁移约 40000 页，本系列 node 0 页数不变，两边 node 2 内存都继续 promotion；`numa_balancing=1` 时内存迁移行为不变。

## 我可以参与的点

- **testing**：在多节点/内存分层的 vng 环境里复现「运行时切换 `numa_balancing`」场景，验证 0/2/3 模式与切换窗口内的页迁移行为，并回帖数据。
- **review**：核对 `fbq_classify_group()` 返回 `all` 与 `fbq_classify_rq()` 返回 `regular` 的语义组合、以及 `sched_balance_find_dst_group()` 在 static key 关闭时是否仍保持 NUMA 亲和性。
- **discussion**：评估 patch 3 把非 fair 任务视同 kthread 的市场影响（RT/DL/sched_ext 任务不再被 swap，但允许单独迁移）。

## 参考链接

- cover: https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/
- patch 1/3: https://lore.kernel.org/all/20261124070011.2498455-2-arighi@nvidia.com/
- patch 2/3: https://lore.kernel.org/all/20261124070011.2498455-3-arighi@nvidia.com/
- patch 3/3: https://lore.kernel.org/all/20261124070011.2498455-4-arighi@nvidia.com/

---
id: sched-20261124-012
date: '2026-11-24'
subject: "sched/numa: Don't act on stale NUMA placement state"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261124070011.2498455-1-arighi@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/"
authors: [Andrea Righi]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261124070011.2498455-1-arighi@nvidia.com>"
    date: '2026-11-24'
    summary: "3 补丁：static key gate 选核/fbq 分类并丢弃残留 fault；内存侧只在 NORMAL 下迁移并停掉过期 scan；swap partner 仅选 fair 任务"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "fb13c7ee0ed3"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["无 review 表态", "static key gating 与 fbq 返回值语义待维护者确认"]
  next_action: "等 Peter Zijlstra / Vincent Guittot / K Prateek Nayak 评审 3 个补丁"
contribution_opportunities:
  - kind: testing
    description: "多节点/内存分层 vng 环境复现运行时切换 numa_balancing 的页迁移行为"
  - kind: review
    description: "核对 fbq 分类返回值组合与 SD_NUMA 分支 static key 关闭时的亲和性"
  - kind: discussion
    description: "评估非 fair 任务视同 kthread 不参与 swap 的影响"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 4
related_articles: []
tags: [numa_balancing, load_balance]
---
