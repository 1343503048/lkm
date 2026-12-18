---
id: sched-20261208-019
date: '2026-12-08'
subject: 'sched: Fix load accounting and improve imbalance calculation'
subsystem: sched
type: fix
status: merged_tip
severity: low
thread_root_msgid: <20261120014946.1355234-5-srikar@linux.ibm.com>
lore_url: https://lore.kernel.org/all/20261120014946.1355234-5-srikar@linux.ibm.com/
authors:
- Srikar Dronamraju
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: v1
patch_series:
- version: v1
  msgid: <20261120014946.1355234-5-srikar@linux.ibm.com>
  date: '2026-11-20'
  summary: 3 补丁：排除 delayed-dequeued 任务出 sum_nr_running、不对称组改用 runnable imbalance、清理
    cache_nice_tries 初始化
  review_outcome: Peter 对 patch 1 提出 h_nr_runnable/h_nr_queued 口径疑问；12-04 作者 ping
    无回复；12-07 合入 tip/sched/core（旧 hash 9c43e164 等），12-08 以新 hash 02846e7c 等重新通知合入（Ingo
    Molnar committer）
upstream_commit: 02846e7c35c5fa7700da2a55f517d477f4a0d1d4
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；更新旧 hash 引用；可补非对称拓扑性能数据验证
contribution_opportunities:
- kind: testing
  description: 在不对称拓扑与对称机上对比补丁前后 sum_nr_running、imbalance 决策、迁移次数，并回归负载均衡、核对两次 tip
    合入一致性
- kind: review
  description: 核对 cfs_h_nr_delayed 排除与 group_runnable/h_nr_runnable 口径一致性及 patch 2
    边界
- kind: discussion
  description: 补充组规模不等场景实测数据验证 patch 2 收益并更新旧 hash 引用
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261120-004
- sched-20261204-016
- sched-20261207-012
tags:
- cfs
- load_balance
title: 'sched: Fix load accounting and improve imbalance calculation'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>：Srikar Dronamraju（IBM）发 3 补丁系列：patch 1 把 delayed-dequeued 任务从 `sum_nr_running` 剔除（修正调度组负载统计高估），patch 2 对「组内 core 数不同」的域改用可运行任务分布计算 imbalance，patch 3 清理 `cache_nice_tries` 初始化。Peter Zijlstra 对 patch 1 指出 `h_nr_runnable` 已排除 delayed、含 delayed 的是 `h_nr_queued`。刚发出，处于澄清阶段。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-016-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261204-016</a>：作者发出 gentle ping，请 Ingo Molnar、Peter Zijlstra 给意见并询问是否有 objection，同时强调如需修改「updates that I need to fix」随时可做；当日缓存无维护者回复，无 v2，系列仍停在 v1 的澄清阶段。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-012-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261207-012</a>：**3 个补丁已全部由 tip-bot2 合入 `tip/sched/core`**——`sched/fair: Exclude delayed-dequeued tasks from sum_nr_running`（`9c43e16434b2`，AuthorDate 2026-11-20 07:19:48 +05:30）、`sched/fair: Use runnable task imbalance for asymmetric groups`（`9e6c48298b59`，07:19:49）、`sched/topology: Simplify cache_nice_tries initialization`（`63eb60d84ef1`，07:19:50），Committer 均为 Peter Zijlstra（CommitterDate 2026-12-07 11:00:42–43 +01:00）。patch 1 最终通过 `cfs_h_nr_delayed()` 把 delayed-dequeued 任务从 `sum_nr_running` 排除，commit message 说明 `group_runnable` 与 `h_nr_runnable` 本已只关注 runnable 工作，这样统计口径一致；patch 2 以「Group A 2 cores/1 runnable vs Group B 4 cores/4 runnable」为例说明 idle CPU 计数在组规模不等时会误导，改按 runnable 任务分布计算 imbalance；patch 3 为纯初始化简化（默认 1，仅 `SD_SHARE_CPUCAPABILITY` 覆盖为 0、`SD_NUMA` 覆盖为 2，无功能变化）。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-019-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261208-019</a>（今天）：**tip-bot2 以新 commit hash 重新通知同一批 3 个提交合入 `tip/sched/core`**——Committer 改为 Ingo Molnar，CommitterDate 为 2026-12-08 14:53:32–43 +01:00，最终 hash：`sched/fair: Exclude delayed-dequeued tasks from sum_nr_running` `02846e7c35c5fa7700da2a55f517d477f4a0d1d4`、`sched/fair: Use runnable task imbalance for asymmetric groups` `305ff902a21e35fcf199088dde3f4f6c7375fa7c`、`sched/topology: Simplify cache_nice_tries initialization` `3115c36860633602bf0b9e99e74dd5c83d0e457d`；12-07 的旧 hash（`9c43e16434b2`、`9e6c48298b59`、`63eb60d84ef1`）被取代。commit message 内容不变，本日无新讨论、无 v2。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a> / <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-016-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261204-016</a>）delayed dequeue 会让睡眠任务在偿还其累计 lag 之前仍留在 CFS runqueue 上（`rq->nr_running` 中可见），但它已不可运行、没有资格消耗 CPU 时间。`update_sg_lb_stats()` 目前用 `rq->nr_running` 计算 `sum_nr_running`，导致 delayed-dequeued 任务也计入调度组负载统计，抬高组的表观负载并影响负载均衡决策；而同一函数收集的 `group_runnable`、`h_nr_runnable` 等指标已只关注 runnable 工作，`sum_nr_running` 与其余统计不一致。

patch 2 的问题是：当 `SD_PREFER_SIBLING` 未置位时，负载均衡用 idle CPU 数估算 imbalance；在组内 core 数不同的调度域里这会误导——更大的组天然有更多 idle CPU，即便其负载按比例更重。例如：

```
Group A: 2 cores, 1 runnable task
Group B: 4 cores, 4 runnable tasks
```

Group B 明显更忙，却可能因为 core 更多而报告更多 idle CPU，基于 idle CPU 数的均衡决策会偏向把更多工作拉向大组。patch 3 是 `cache_nice_tries` 初始化的纯清理：当前从 0 开始再按 domain 类型重写，多数域最终为 1，只有 `SD_SHARE_CPUCAPACITY` 保留 0、`SD_NUMA` 用 2。

12-07 三个提交已合入 `tip/sched/core`（旧 hash 见 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-012-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261207-012</a>）。今天 tip-bot2 以新 hash 重新通知同一批提交合入 `tip/sched/core`，Committer 从 Peter Zijlstra 变为 Ingo Molnar、CommitterDate 更新为 12-08；功能与 commit message 不变。作者此前在 12-04 ping 中说明如需修改随时可做，最终合入版已用 `cfs_h_nr_delayed()` 明确口径并回应 Peter 的疑问。

## 技术方案

最终合入的 3 个提交（今天重新通知的最终 hash）：

- **`sched/fair: Exclude delayed-dequeued tasks from sum_nr_running`**（`02846e7c35c5fa7700da2a55f517d477f4a0d1d4`，`kernel/sched/fair.c` +1/−1）：在 `update_sg_lb_stats()` 计算 `sum_nr_running` 时用 `cfs_h_nr_delayed()` 排除 delayed-dequeued 任务，使 `sum_nr_running` 只反映 runnable 任务，与 `group_runnable`/`h_nr_runnable` 口径一致；commit message 解释 delayed dequeue 保留睡眠任务在 CFS rq 上直到 lag 还清，期间其不再可运行、不应计入组负载。
- **`sched/fair: Use runnable task imbalance for asymmetric groups`**（`305ff902a21e35fcf199088dde3f4f6c7375fa7c`，`kernel/sched/fair.c` +2/−1）：对组内 core 数不同的调度域，用可运行任务分布（runnable task imbalance）替代 idle CPU 数计算 imbalance；`scheduler` 在 `SD_PREFER_SIBLING` 启用时已使用 runnable 任务分布，这里把同一方法扩展到组规模不等的域，避免高估大组可用容量。
- **`sched/topology: Simplify cache_nice_tries initialization`**（`3115c36860633602bf0b9e99e74dd5c83d0e457d`，`kernel/sched/topology.c` +2/−7）：把 `cache_nice_tries` 默认初始化为 1，仅对特殊类型覆盖（`SD_SHARE_CPUCAPACITY` → 0、`SD_NUMA` → 2），减少 `sd_init()` 中的赋值并让配置更易读，结果保持不变：

```
SD_SHARE_CPUCAPACITY : 0
SD_SHARE_LLC         : 1
other non-NUMA       : 1
SD_NUMA              : 2
```

设计取舍：patch 1 没有改变 delayed dequeue 保留任务的机制，只修正 `sum_nr_running` 的口径（最终以 `cfs_h_nr_delayed()` 明确排除）；patch 2 复用 `SD_PREFER_SIBLING` 已在用的 runnable 分布思路，不引入新算法。

## 版本演进与当前进展

*current_version: v1（2026-11-20，`<20261120014946.1355234-5-srikar@linux.ibm.com>`，3 补丁）*。

- 2026-11-20：首版发出，Peter 对 patch 1 提出 `h_nr_runnable`/`h_nr_queued` 口径疑问（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-004-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261120-004</a>）。
- 2026-12-04：作者 gentle ping Ingo/Peter 询问是否有 objection 并邀修改；当日无维护者回复（<a class="article-ref" href="/lkm/2026/12/04/sched-20261204-016-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261204-016</a>）。最终合入版以 `cfs_h_nr_delayed()` 明确排除 delayed-dequeued 任务。
- 2026-12-07：三个提交由 tip-bot2 通知合入 `tip/sched/core`（旧 hash `9c43e16434b2`、`9e6c48298b59`、`63eb60d84ef1`，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:42–43 +01:00）（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-012-sched-fix-load-accounting-and-improve-imbalance-calculation.html">sched-20261207-012</a>）。
- **2026-12-08（今天）**：tip-bot2 再次通知 3 个提交合入 `tip/sched/core`，Committer Ingo Molnar，CommitterDate 2026-12-08 14:53:32–43 +01:00，hash 更新为 `02846e7c35c5`、`305ff902a21e`、`3115c3686063`；旧 hash 被取代。无新讨论、无 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：2026-11-20 对 patch 1 提示 `sum_nr_running` 与 `h_nr_runnable`/`h_nr_queued` 的延迟任务口径关系；最终版本通过 `cfs_h_nr_delayed()` 明确排除 delayed-dequeued 任务；12-07 作为 committer 合入 `tip/sched/core`；本日无新邮件，12-08 的重新通知以 Ingo Molnar 为 committer。
- **Ingo Molnar（sched 维护者）**：12-08 作为 committer 将三个提交重新放入 `tip/sched/core`（CommiterDate 14:53:32–43 +01:00），hash 全部更新。
- **Srikar Dronamraju（作者）**：12-04 ping 后未见进一步回复；系列已合入。
- 本日无其他社区讨论、无 NAK；结论是 patch 1 的统计口径疑问已解决并被收取，patch 2/3 随同进入 tip。

## 合入评估

*likelihood=merged*。3 个提交已于 12-07 由 tip-bot2 通知合入 `tip/sched/core`，12-08 又以新 hash 重新通知合入同一分支（`merged_branch=tip/sched/core`，Committer Ingo Molnar，CommitterDate 2026-12-08 14:53:32–43 +01:00）。最终 commit hash：`02846e7c35c5fa7700da2a55f517d477f4a0d1d4`、`305ff902a21e35fcf199088dde3f4f6c7375fa7c`、`3115c36860633602bf0b9e99e74dd5c83d0e457d`（12-07 旧 hash `9c43e16434b2`、`9e6c48298b59`、`63eb60d84ef1` 已被取代）。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线；更新命中旧 hash 的引用/测试记录；可补充非对称拓扑（Power 等）性能数据作为后续验证。

## 效果评估

作者未给出具体性能/统计数据，邮件与 commit message 仅说明 patch 1 修正 `sum_nr_running` 高估、patch 2 改进不对称组 imbalance 计算；patch 3 明示「No functional change is intended」。属正确性修复与可维护性清理，效果为逻辑推理，未见量化数据。本日仅 tip-bot2 重新通知（hash 更新），无新增测试数据。

## 我可以参与的点

- **testing**：在不对称拓扑（不同核心数分组，如 Power 或模拟非对称拓扑）上构造延迟任务与负载均衡场景，对比补丁前后 `sum_nr_running`、imbalance 决策与任务迁移次数；在对称机回归无负载均衡回退，并对比 12-07 与 12-08 两次 tip 合入的代码一致性（仅 hash 更新）。
- **review**：核对 `cfs_h_nr_delayed()` 在 `update_sg_lb_stats()` 中的排除是否与 `group_runnable`、`h_nr_runnable` 全部口径一致，以及 patch 2 对「组 core 数不同」判定的边界与 `SD_PREFER_SIBLING` 路径的交互。
- **discussion**：补充大/小核组规模不等场景的实测数据，验证 patch 2 在真实业务负载上的收益；更新引用 12-07 旧 hash 的文档/工具。

## 参考链接

- tip-bot2 patch 1（今天，新 hash）: https://lore.kernel.org/all/179673887446.2286038.16609300549571289468.tip-bot2@tip-bot2/
- tip-bot2 patch 2（今天，新 hash）: https://lore.kernel.org/all/179673887276.2286038.10105335628298524897.tip-bot2@tip-bot2/
- tip-bot2 patch 3（今天，新 hash）: https://lore.kernel.org/all/179673887104.2286038.5078735831225599678.tip-bot2@tip-bot2/
- tip-bot2 patch 1（12-07，旧 hash 9c43e16434b2）: https://lore.kernel.org/all/179663845503.2286038.17590532439199518039.tip-bot2@tip-bot2/
- 原始系列 (0/3): https://lore.kernel.org/all/20261120014946.1355234-5-srikar@linux.ibm.com/
- stable backport: 未获取到
