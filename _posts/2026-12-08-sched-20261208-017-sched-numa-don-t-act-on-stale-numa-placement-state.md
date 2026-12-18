---
id: sched-20261208-017
date: '2026-12-08'
subject: 'sched/numa: Don''t act on stale NUMA placement state'
subsystem: sched
type: fix
status: merged_tip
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
  review_outcome: 12-07 Peter Zijlstra 回复 Thanks!；12-08 tip-bot2 两轮通知 3 提交合入 tip/sched/core，最终
    hash e1aca2da0b1c/a22db8286eea/af472be82873
upstream_commit: e1aca2da0b1c5864d1a0cab194e8b6db2d0f83ed
fixes_commit: fb13c7ee0ed3
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；更新引用为最终 hash 并评估是否需要 stable 回移
contribution_opportunities:
- kind: testing
  description: 多节点/内存分层 vng 复现 numa_balancing 切换窗口，并在 sched_ext partial mode 验证非 fair
    任务不被 swap
- kind: review
  description: 核对 fbq 返回值组合、SD_NUMA 亲和性与 task_numa_fault migrated 判定边界
- kind: extend
  description: 为 static key 切换/stale fault 丢弃补测试，并基于本系列推进 sched_ext NUMA balancing
    支持
- kind: discussion
  description: 确认最终 hash、外部引用更新与 stable 回移需求
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 6
related_articles:
- sched-20261124-012
- sched-20261207-015
tags:
- numa_balancing
- load_balance
title: 'sched/numa: Don''t act on stale NUMA placement state'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>：Andrea Righi 发 3 补丁系列，先清理 fair 类对「陈旧 NUMA placement 状态」的错误使用，作为后续 sched_ext NUMA balancing 支持的前置：`p->numa_preferred_nid`、NUMA fault 统计与由其派生的 cache-aware footprint 在运行时关闭 NUMA balancing 后从不重置，而 `find_idlest_group()` 与 load balancer 的 fbq 分类仍在使用它们；从 mode 1/3 切到 0/2 前已 armed 的 hinting fault PTE 仍会驱动任务/页迁移。patch 1 用 `sched_numa_balancing` static key gate 住选核与 fbq 分类并丢弃清理后的 top-tier fault，patch 2 在内存侧只在 `NUMA_BALANCING_NORMAL` 下迁移并让禁用后的 `task_numa_work()` 不再 arm 新 fault，patch 3 只让 fair 任务作为 `task_numa_compare()` 的 swap partner（避免搬动 RT/DL/sched_ext 任务）。作者在 2 节点 VM 上给出切换 `numa_balancing` 后 8 秒内迁移页数从 184158/114703 降到 0/0 的对照数据。当日刚发出，无 review。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-015-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261207-015</a>：Peter Zijlstra 在系列 cover（`<20261124070011.2498455-1-arighi@nvidia.com>`）上简短回复「Thanks!」，显示维护者对系列持正面态度；但当日缓存没有对应 tip-bot 合入通知或 commit hash，也没有其他 review 讨论，无法确认具体收取分支/提交。系列本身无新版本。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-017-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261208-017</a>（今天）：**3 个提交已由 tip-bot2 通知合入 `tip/sched/core`**（Committer Ingo Molnar）。tip-bot2 当天发了两轮通知：21:32 第一轮（CommitterDate 2026-12-08 14:23 +01:00，hash：`Ignore stale task placement state` `3bab953996d3612d88379eda5a01d34234747f77`、`Don't migrate memory on stale placement state` `e05dc0731e7665ca241b1b9196c60382808d28f0`、`Only pick a fair task as a swap partner` `f8f53e3d250249d178e5e087781eca4b3780aa7d`），22:07 第二轮（CommitterDate 15:00:05 +01:00，**最终 hash**：`Ignore stale task placement state` `e1aca2da0b1c5864d1a0cab194e8b6db2d0f83ed`、`Don't migrate memory on stale placement state` `a22db8286eea835fc08fdeb26e1b95abfd973082`、`Only pick a fair task as a swap partner` `af472be82873f9e0f184a44ec22aabb3a88c9577`），旧 hash 被取代。三个 commit 的 Author 均为 Andrea Righi（AuthorDate 2026-11-24 07:59:07/08/09 +01:00），Signed-off-by 链含 Peter Zijlstra (Intel) 与 Ingo Molnar；patch 3 带 `Fixes: fb13c7ee0ed3`、`Reported-by: Vladimir Vdovin`、`Suggested-by: Peter Zijlstra`、`Acked-by: Balbir Singh`、旧报告 `Link: 20261002124559.10367-1-deliran@verdict.gg`（msgid 形式，未获取到 lore 链接）。本日无新版本、无新增 review 讨论。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-015-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261207-015</a>）作者在推进 sched_ext 的 NUMA balancing 支持时被 reviewer 指出：BPF 调度器会读到的 `p->numa_preferred_nid` 等状态可能过期——NUMA balancing 在运行时被关闭后停止更新但从不 reset，而 fair 类仍有部分路径在使用它；社区约定先做此清理、再在其上构建 sched_ext 支持（本系列不依赖 sched_ext）。

具体问题：

- `numa_balancing=1` 与 `3`（`NUMA_BALANCING_NORMAL` 置位）时所有被扫描内存都喂给 placement 状态；`numa_balancing=2`（仅 memory tiering）时只有从慢层 promoted 的 folios 会。
- 运行时切换 `numa_balancing` 不会重置状态：
  - 关闭时状态不再更新，但 `find_idlest_group()`（慢唤醒路径在 NUMA 层有 spare capacity 时把任务导向 preferred node）与 load balancer 基于 `rq->nr_numa_running`/`nr_preferred_running` 的 fbq 分类仍使用 preferred node（不检查 NUMA balancing 是否启用）；
  - 从 1 或 3 切到 0 或 2 之前 armed 的 PTE 可能很久以后才 fault，仍会按旧状态更新 placement、迁移任务、在 top-tier 节点间迁移 folio，仿佛 `NUMA_BALANCING_NORMAL` 仍置位。
- patch 3 的问题：NUMA balancing 迁移 fair 任务时，`task_numa_compare()` 把目标 CPU 上当前运行的任务当 swap partner，若选中则 `migrate_swap()` 把它换到源 CPU；但该任务可能是 RT、deadline 或 sched_ext partial mode 下的 BPF 任务——① 其放置由自己的调度类决定，fair 不应覆盖；② swap 以 `task_h_load(cur)` 衡量，而非 fair 任务（含 sched_ext 任务）的 load avg 不会更新，决策基于陈旧负载。Vladimir Vdovin 在 sched_ext partial mode 下命中此问题，Peter Zijlstra 建议直接检查 fair 调度类而非特判 sched_ext。

12-07 维护者 Peter Zijlstra 回复「Thanks!」后，今天 tip-bot2 正式确认 3 个提交已合入 `tip/sched/core`，将前述清理落地；合入 commit message 完整保留了各补丁的问题说明（见「技术方案」）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a> / <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-015-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261207-015</a>）3 补丁（`kernel/sched/fair.c`，+50/−7）：

- **patch 1 `sched/numa: Ignore stale task placement state`**（最终 commit `e1aca2da0b1c5864d1a0cab194e8b6db2d0f83ed`，Suggested-by K Prateek Nayak）：在 `fbq_classify_group()`/`fbq_classify_rq()` 与 `sched_balance_find_dst_group()` 的 `SD_NUMA` 分支用 `static_branch_likely(&sched_numa_balancing)` gate 住，关闭时返回 `!CONFIG_NUMA_BALANCING` stub 同款值（group 返回 `all`、rq 返回 `regular`）；static key 在同一次平衡过程里变化只会让「rt > fbq_type」跳过更不常发生，不会错误跳过 rq；`nr_numa_running`/`nr_preferred_running` 仍在 enqueue/dequeue 无条件更新（防止跨 static key 切换导致计数失衡）。`task_numa_fault()` 新增：当 `!(sysctl_numa_balancing_mode & NUMA_BALANCING_NORMAL) && !migrated` 时直接返回，丢弃切换前 armed 的 top-tier fault、保留 promotion 产生的 fault。
- **patch 2 `sched/numa: Don't migrate memory on stale placement state`**（最终 commit `a22db8286eea835fc08fdeb26e1b95abfd973082`）：`should_numa_migrate_memory()` 在 promotion（慢层 folio）路径之后加 `if (!(sysctl_numa_balancing_mode & NUMA_BALANCING_NORMAL)) return false;`，使残留 hinting fault 只恢复映射不迁移；`task_numa_work()` 在 `!static_branch_likely(&sched_numa_balancing)` 时直接返回（在重新 arm work 之前），不再 arm 新 fault，memory tiering mode 仍可推进 promotion。
- **patch 3 `sched/numa: Only pick a fair task as a swap partner`**（最终 commit `af472be82873f9e0f184a44ec22aabb3a88c9577`，`Fixes: fb13c7ee0ed3`，Suggested-by Peter Zijlstra，Reported-by Vladimir Vdovin，Acked-by Balbir Singh）：`task_numa_compare()` 的 `cur` 过滤条件增加 `cur->sched_class != &fair_sched_class`，非 fair 任务视同 kthread：不 swap，但仍允许迁移任务单独移动到目标 CPU；commit message 给出的 diff 为：

```c
 	if (cur && ((cur->flags & (PF_EXITING | PF_KTHREAD)) ||
-		    !cur->mm))
+		    !cur->mm || cur->sched_class != &fair_sched_class))
 		cur = NULL;
```

设计取舍：用既有 `sched_numa_balancing` static key 作为开关，不新增状态位；swap partner 采用「检查 fair 调度类」的通用判据而非特判 sched_ext（采纳 Peter 建议）。

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124070011.2498455-1-arighi@nvidia.com>`，3 补丁）*。

- 2026-11-24：首版发出，当日无 review；作者说明该系列无 sched_ext 依赖、修好 fair 自身问题，后续 sched_ext 系列将基于它提交；附 git tree 与 vng/多节点复现命令（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>）。
- 2026-12-07：Peter Zijlstra 回复「Thanks!」；无 tip-bot/commit 确认（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-015-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261207-015</a>）。
- **2026-12-08（今天）**：tip-bot2 两轮通知 3 个提交合入 `tip/sched/core`（Committer Ingo Molnar）；最终 hash 为 22:07 通知的 `e1aca2da0b1c`、`a22db8286eea`、`af472be82873`（取代 21:32 的 `3bab953996d3`、`e05dc0731e76`、`f8f53e3d2502`）；commit 保留完整问题说明与 tags。无 v2、无新讨论。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：前期回复「Thanks!」并在 patch 3 中作为 `Suggested-by`（建议直接检查 fair 调度类而非特判 sched_ext），合入 commit 的 Signed-off-by 包含 Peter Zijlstra (Intel) 与 Ingo Molnar；今天无新邮件，但通过 tip-bot2 通知确认已收取。
- **Ingo Molnar（sched 维护者）**：作为 committer 于 2026-12-08 14:23/15:00 +01:00 将 3 个提交合入 `tip/sched/core`。
- **K Prateek Nayak**：patch 1 的 `Suggested-by`（static key gating 与 fbq 返回语义）。
- **Vladimir Vdovin**：patch 3 的 `Reported-by`（sched_ext partial mode 命中问题）。
- **Balbir Singh**：patch 3 的 `Acked-by`。
- 无 NAK、无争议；系列已合入 tip 分支。

## 合入评估

*likelihood=merged*。3 个提交已由 tip-bot2 通知合入 `tip/sched/core`（`merged_branch=tip/sched/core`，Committer Ingo Molnar，CommitterDate 2026-12-08 14:23/15:00 +01:00）。最终 commit hash：patch 1 `e1aca2da0b1c5864d1a0cab194e8b6db2d0f83ed`、patch 2 `a22db8286eea835fc08fdeb26e1b95abfd973082`、patch 3 `af472be82873f9e0f184a44ec22aabb3a88c9577`（早一轮 `3bab953996d3`/`e05dc0731e76`/`f8f53e3d2502` 已被取代）。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线；外部引用/测试记录需更新为最终 hash；关注后续基于本系列的 sched_ext NUMA balancing 支持系列，以及是否需要针对 stale placement 清理加回归测试（本系列无 Cc stable 标记）。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-012-sched-numa-don-t-act-on-stale-numa-placement-state.html">sched-20261124-012</a>）作者自测（2 节点 VM / 3 节点 vng）：

- 2 节点 VM：单线程任务在 node 1，1GB 内存最初在 node 0 触碰，内存仍在迁移时把 `numa_balancing` 从 1 切到 0 或 2；切换后 8 秒内迁移的页数：`1 -> 0`：tip/sched/core 184158，本系列 0；`1 -> 2`：tip/sched/core 114703，本系列 0。
- 3 节点 vng（node 2 为较慢、无 CPU 的 memory tier，经 dax/kmem onlining）：`numa_balancing=2` 时 promoted folios 仍按原样喂养 placement 状态（preferred node 1、记录 fault 数与 tip/sched/core 相同）；`numa_balancing 3 -> 2` 后 10 秒：tip/sched/core 仍从 node 0 迁移约 40000 页，本系列 node 0 页数不变，两边 node 2 内存都继续 promotion；`numa_balancing=1` 时内存迁移行为不变。

今天合入通知无新增数据，但 commit message 确认了上述设计（static key gating、丢弃未迁移 top-tier fault、只允许 fair task 作 swap partner）。

## 我可以参与的点

- **testing**：在多节点/内存分层 vng 环境复现运行时切换 `numa_balancing`（0/2/3 模式与切换窗口）的页迁移行为，验证合入后的最终 hash 与作者数据一致；在 sched_ext partial mode 负载下验证 RT/DL/BPF 任务不再被 `migrate_swap()` 搬动，并回归 fair 任务的 NUMA 迁移性能。
- **review**：核对 `fbq_classify_group()` 返回 `all` 与 `fbq_classify_rq()` 返回 `regular` 的语义组合、`sched_balance_find_dst_group()` 在 static key 关闭时的亲和性，以及 `task_numa_fault()` 对 `migrated` 的判定在 `numa_balancing=2`/禁用时的边界。
- **extend**：为 static key 切换与 stale fault 丢弃补充 selftest/kunit 或 trace 检查；基于该系列推进 sched_ext 的 NUMA balancing 支持并对比 `p->numa_preferred_nid` 等状态在禁用/重启用后的行为。
- **discussion**：在列表确认最终 hash 与是否需要 stable 回移（该系列无 `Cc: stable`，但影响 NUMA 放置正确性），并更新先前引用旧 hash 的文档/工具。

## 参考链接

- 本系列 v1 cover: https://lore.kernel.org/all/20261124070011.2498455-1-arighi@nvidia.com/
- Peter Zijlstra 前日回复「Thanks!」: https://lore.kernel.org/all/20261207121426.GP2668564@noisy.programming.kicks-ass.net/
- tip-bot2 patch 1（最终轮，今天）: https://lore.kernel.org/all/179673884041.2286038.15157831053067454319.tip-bot2@tip-bot2/
- tip-bot2 patch 2（最终轮，今天）: https://lore.kernel.org/all/179673883868.2286038.2964124251643118606.tip-bot2@tip-bot2/
- tip-bot2 patch 3（最终轮，今天）: https://lore.kernel.org/all/179673883629.2286038.5797297398153684717.tip-bot2@tip-bot2/
- tip-bot2 第一轮 patch 1: https://lore.kernel.org/all/179673675114.2286038.3894239325453584125.tip-bot2@tip-bot2/
- tip-bot2 第一轮 patch 2: https://lore.kernel.org/all/179673674952.2286038.4455840170306103221.tip-bot2@tip-bot2/
- tip-bot2 第一轮 patch 3: https://lore.kernel.org/all/179673674765.2286038.16228818224738299015.tip-bot2@tip-bot2/
- patch 1/3: https://lore.kernel.org/all/20261124070011.2498455-2-arighi@nvidia.com/
- patch 2/3: https://lore.kernel.org/all/20261124070011.2498455-3-arighi@nvidia.com/
- patch 3/3: https://lore.kernel.org/all/20261124070011.2498455-4-arighi@nvidia.com/
- stable backport: 未获取到
