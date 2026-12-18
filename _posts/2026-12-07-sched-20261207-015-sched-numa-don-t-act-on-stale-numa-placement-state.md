---
id: sched-20261207-015
date: '2026-12-07'
subject: 'sched/numa: Don''t act on stale NUMA placement state'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261124070011.2498455-1-arighi@nvidia.com>
lore_url: https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/
authors:
- Andrea Righi
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261124070011.2498455-1-arighi@nvidia.com>
  date: '2026-11-24'
  summary: 3 补丁：static key gate 选核/fbq 分类并丢弃残留 fault；内存侧只在 NORMAL 下迁移并停掉过期 scan；swap
    partner 仅选 fair 任务
  review_outcome: 12-07 Peter Zijlstra 回复 Thanks!；尚无 tip-bot/commit 确认合入分支
upstream_commit: null
fixes_commit: fb13c7ee0ed3
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 未见 tip-bot 或 commit hash 确认合入分支
  - patch 1/2 的 static key/fbq 返回值语义未获显式 review 标签
  next_action: 等待维护者确认收取分支或 tip-bot 通知；必要时请 Vincent/Peter 确认 patch 1 语义边界
contribution_opportunities:
- kind: testing
  description: 多节点/内存分层 vng 环境复现运行时切换 numa_balancing 的页迁移行为
- kind: review
  description: 核对 fbq 分类返回值组合与 SD_NUMA 分支 static key 关闭时的亲和性
- kind: discussion
  description: 确认 Peter Thanks! 是否代表已收取，并评估非 fair 任务不参与 swap 的影响
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261124-012
tags:
- numa_balancing
- load_balance
title: 'sched/numa: Don''t act on stale NUMA placement state'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>：Andrea Righi 发 3 补丁系列，先清理 fair 类对「陈旧 NUMA placement 状态」的错误使用，作为后续 sched_ext NUMA balancing 支持的前置：`p->numa_preferred_nid`、NUMA fault 统计与由其派生的 cache-aware footprint 在运行时关闭 NUMA balancing 后从不重置，而 `find_idlest_group()` 与 load balancer 的 fbq 分类仍在使用它们；从 mode 1/3 切到 0/2 前已 armed 的 hinting fault PTE 仍会驱动任务/页迁移。patch 1 用 `sched_numa_balancing` static key gate 住选核与 fbq 分类并丢弃清理后的 top-tier fault，patch 2 在内存侧只在 `NUMA_BALANCING_NORMAL` 下迁移并让禁用后的 `task_numa_work()` 不再 arm 新 fault，patch 3 只让 fair 任务作为 `task_numa_compare()` 的 swap partner（避免搬动 RT/DL/sched_ext 任务）。作者在 2 节点 VM 上给出切换 `numa_balancing` 后 8 秒内迁移页数从 184158/114703 降到 0/0 的对照数据。当日刚发出，无 review。
- sched-20261207（今天）：Peter Zijlstra 在系列 cover（原 msgid `<20261124070011.2498455-1-arighi@nvidia.com>`）上简短回复「Thanks!」，显示维护者对系列持正面态度；但本日缓存没有对应 tip-bot 合入通知或 commit hash，也没有其他 review 讨论，无法确认具体收取分支/提交。系列本身无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>）作者在推进 sched_ext 的 NUMA balancing 支持时被 reviewer 指出：BPF 调度器会读到的 `p->numa_preferred_nid` 等状态可能过期——NUMA balancing 在运行时被关闭后停止更新但从不 reset，而 fair 类仍有部分路径在使用它；社区约定先做此清理、再在其上构建 sched_ext 支持（本系列不依赖 sched_ext）。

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

设计取舍：用既有 `sched_numa_balancing` static key 作为开关，不新增状态位；swap partner 采用「检查 fair 调度类」的通用判据而非特判 sched_ext（采纳 Peter 建议）。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124070011.2498455-1-arighi@nvidia.com>`，3 补丁）*。

- 2026-11-24：首版发出，当日无 review；作者说明该系列无 sched_ext 依赖、修好 fair 自身问题，后续 sched_ext 系列将基于它提交；附 git tree 与 vng/多节点复现命令。
- **2026-12-07（今天）**：Peter Zijlstra 回复「Thanks!」（msgid `<20261207121426.GP2668564@noisy.programming.kicks-ass.net>`），为系列目前唯一的维护者反馈；无 v2、无新 review 或 commit 确认。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：今日对 cover 回复「Thanks!」——可视为正面/接受性表态，但邮件极短，未明确说是否已应用、进入哪个分支；此前（系列讨论中）他建议 patch 3 直接检查 fair 调度类，已被采纳（`Suggested-by: Peter Zijlstra`）。
- **K Prateek Nayak（前期建议者）**：patch 1 的 `Suggested-by`。
- **Vladimir Vdovin（报告者）**：patch 3 的 `Reported-by`（sched_ext partial mode 命中问题）。
- 本日无 NAK、无争议；唯一未明是系列是否已被收取（缓存无 tip-bot/commit hash）。

## 合入评估

*likelihood=medium*。问题真实、方案与 Peter/社区前期结论一致，patch 3 采纳 Peter 的直接检查 fair 类方案，且今日 Peter 对 cover 回复「Thanks!」显示正面态度；但本日缓存缺少 tip-bot 合入通知或具体 commit hash，也未见 patch 1/2 的正式 review 标签，无法确认已进入哪个分支。*blocking_issues*：① 未见合入 commit/分支确认（可能尚未收取或通知未入缓存）；② patch 1/2 的 static key gating 与 fbq 分类返回值组合未在邮件中获显式确认。*next_action*：等待维护者确认收取分支或 tip-bot 通知；若需继续可请 Vincent Guittot 等确认 patch 1 语义边界。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>）作者自测（2 节点 VM / 3 节点 vng）：

- 2 节点 VM：单线程任务在 node 1，1GB 内存最初在 node 0 触碰，内存仍在迁移时把 `numa_balancing` 从 1 切到 0 或 2；切换后 8 秒内迁移的页数：`1 -> 0`：tip/sched/core 184158，本系列 0；`1 -> 2`：tip/sched/core 114703，本系列 0。
- 3 节点 vng（node 2 为较慢、无 CPU 的 memory tier，经 dax/kmem onlining）：`numa_balancing=2` 时 promoted folios 仍按原样喂养 placement 状态（preferred node 1、记录 fault 数与 tip/sched/core 相同）；`numa_balancing 3 -> 2` 后 10 秒：tip/sched/core 仍从 node 0 迁移约 40000 页，本系列 node 0 页数不变，两边 node 2 内存都继续 promotion；`numa_balancing=1` 时内存迁移行为不变。

本日无新增数据。

## 我可以参与的点

- **testing**：在多节点/内存分层的 vng 环境里复现「运行时切换 `numa_balancing`」场景，验证 0/2/3 模式与切换窗口内的页迁移行为，并回帖数据。
- **review**：核对 `fbq_classify_group()` 返回 `all` 与 `fbq_classify_rq()` 返回 `regular` 的语义组合、以及 `sched_balance_find_dst_group()` 在 static key 关闭时是否仍保持 NUMA 亲和性。
- **discussion**：确认 Peter 的「Thanks!」是否代表已收取（并补/确认 tip-bot 通知与 commit），以及评估 patch 3 把非 fair 任务视同 kthread 的影响（RT/DL/sched_ext 任务不再被 swap，但允许单独迁移）。

## 参考链接

- 本系列 v1 cover: https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/
- Peter Zijlstra 回复「Thanks!」（今天）: https://lore.kernel.org/all/20261207121426.GP2668564@noisy.programming.kicks-ass.net/
- patch 1/3: https://lore.kernel.org/all/20261124070011.2498455-2-arighi@nvidia.com/
- patch 2/3: https://lore.kernel.org/all/20261124070011.2498455-3-arighi@nvidia.com/
- patch 3/3: https://lore.kernel.org/all/20261124070011.2498455-4-arighi@nvidia.com/
- tip-bot commit: 未获取到
