---
id: sched-20261127-002
date: '2026-11-27'
subject: 'sched/fair: Don''t pick recent_used_cpu if it has no sched domain'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261124155107.358643-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261126165341.96436-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Vincent Guittot
current_version: v3
patch_series:
- version: v1
  msgid: <20261124155107.358643-1-keisuke.nishimura@inria.fr>
  date: '2026-11-24'
  summary: 以 target 无 LLC domain 阻止选择 recent_used_cpu/prev
  review_outcome: Vincent 追问 sd_llc 初值/共用语义及是否应直接返回
- version: v2
  msgid: <20261125003653.1264087-1-keisuke.nishimura@inria.fr>
  date: '2026-11-25'
  summary: 改为在 select_idle_sibling() 开头检查 cpu_rq(target)->sd 为空直接返回
  review_outcome: Vincent 要求 early return 移到 select_task_rq_fair() 并检查 prev_cpu
- version: v3
  msgid: <20261126165341.96436-1-keisuke.nishimura@inria.fr>
  date: '2026-11-27'
  summary: 抽出复用 on_null_domain()；early return 移到 select_task_rq_fair() 检查 prev_cpu；recent_used_cpu
    自身检查 sched domain
  review_outcome: 当日无新 review
upstream_commit: null
fixes_commit: 32e839dda3ba
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v3 尚待维护者确认
  - on_null_domain 早退绕过 record_wakee 等路径的边界需复核
  next_action: 维护者评审 v3，无异议即可收取
contribution_opportunities:
- kind: testing
  description: 在 isolcpus / cpuset 隔离 / 运行期隔离场景验证任务不再被 recent_used_cpu 迁到隔离 CPU，并确认非对称非隔离路径正常
- kind: review
  description: 核对 select_task_rq_fair() 早退位置与 rq->sd RCU 读取的边界
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261124-021
- sched-20261125-006
tags:
- cfs
- idle
- affinity
title: 'sched/fair: Don''t pick recent_used_cpu if it has no sched domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-021-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-llc-d.html">sched-20261124-021</a>：Keisuke Nishimura 发单补丁修一个隔离 CPU 间的错误迁移：`select_idle_sibling()` 在 prev/recent_used_cpu 空闲且与 target 共享 LLC（`cpus_share_cache()`）时可直接返回它们；但对孤立（isolated）CPU，`sd_llc_id` 从未设置、保持初始值，`cpus_share_cache()` 对任意两个孤立 CPU 都返回 true，于是任务会在 `isolcpus=1,2` 这类配置下被 `recent_used_cpu` 挪到另一个隔离 CPU。修复为检查 target 是否有 LLC domain（`per_cpu(sd_llc, target)` 非 NULL）后才采用 prev/recent_used_cpu 路径；prev 路径因 target 孤立时 `target == prev` 本不受影响，但为一致也加同样检查。`Fixes: 32e839dda3ba`；作者用 Frama-C 形式化验证发现。当日刚发出，无 review。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-006-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-sched.html">sched-20261125-006</a>：Keisuke Nishimura 修 `select_idle_sibling()` 在目标 CPU 被隔离（`isolcpus`/cgroup 隔离、无 sched domain）时仍可能把任务迁到 `recent_used_cpu` 的问题：`isolcpus=1,2`、`recent_used_cpu=1`、`target=prev=2` 时，若 CPU1 idle、CPU2 busy，`select_idle_sibling()` 会返回 CPU1，导致任务在隔离 CPU 之间迁移。v1 基于 `sd_llc` 判空，Vincent Guittot 反馈后 v2 改为在 `select_idle_sibling()` 开头检查 `cpu_rq(target)->sd` 为空即直接返回 target，同时覆盖 boot 参数与 cgroup 隔离且不误伤仅有非对称 capacity 域、没有 LLC 域的 CPU。问题由 Frama-C 验证辅助发现，带 `Fixes:`，等待维护者确认。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-002-sched-fair-don-t-pick-recent-used-cpu-if-it-has-no-sched-dom.html">sched-20261127-002</a>（今天）：**v3 发出**——按 Vincent Guittot 要求把 early return 从 `select_idle_sibling()` 上移到 `select_task_rq_fair()` 并检查 `prev_cpu`；新增 `on_null_domain(rq)` 辅助函数并搬到文件更前处复用，同时在 `recent_used_cpu` 的选取条件中加入 `!on_null_domain(cpu_rq(recent_used_cpu))` 检查，从而也覆盖运行期才被隔离的 CPU。当日无新 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-021-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-llc-d.html">sched-20261124-021</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-006-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-sched.html">sched-20261125-006</a>）`select_idle_sibling()` 可以返回 `prev` 或 `recent_used_cpu`（若它们空闲并与 target 共享 LLC）。然而 `cpus_share_cache()` 对任意两个 isolcpus 隔离的 CPU 都返回 true，因为它们的 `sd_llc_id` 从未被设置、保持初始值。作者给出具体场景：

- `isolcpus=1,2`
- `recent_used_cpu=1`
- `target=prev=2`
- 任务 affinity=1,2

当 CPU 1 空闲而 CPU 2 忙时，`select_idle_sibling()` 会返回 `recent_used_cpu`（CPU 1），把任务从隔离的 CPU 2 迁到另一个隔离的 CPU 1——违背 isolcpus 用户的隔离意图。`Fixes: 32e839dda3ba ("sched/fair: Use a recently used CPU as an idle candidate and the basis for SIS")`。作者注明该 bug 是在 Frama-C 形式化验证辅助下发现的。v2 中还补充了场景：同一 `llc_mask` 下共用同一个 `sd_llc_id` 的情况，以及 `recent_used_cpu` 在运行期被隔离而 `prev_cpu` 仍未隔离的情况。

## 技术方案

（承接 v1/v2）v1 以 `per_cpu(sd_llc, target)` 判空；v2 改为在 `select_idle_sibling()` 开头用 `cpu_rq(target)->sd` 判空后直接返回 target。

今日 v3（`kernel/sched/fair.c`，+11/-5）进一步调整：

```c
+static inline int on_null_domain(struct rq *rq)
+{
+	return unlikely(!rcu_dereference_sched(rq->sd));
+}
```

- 在 `select_idle_sibling()` 的 `recent_used_cpu` 路径条件中加入 `!on_null_domain(cpu_rq(recent_used_cpu)) &&`，直接检查 `recent_used_cpu` 是否有 sched domain；
- 删除 v2 在 `select_idle_sibling()` 开头的早退，改在 `select_task_rq_fair()` 中检查 `prev_cpu`：

```c
+	/* Keep the task on prev_cpu if it has no sched domain. */
+	if (on_null_domain(cpu_rq(prev_cpu)))
+		return prev_cpu;
```

- `on_null_domain()` 上移并复用到别处（v3 说明「Move on_null_domain() up and reuse it」）。

设计取舍：从「target 无域直接不搜索」改为「prev 无域直接沿用 prev + recent_used_cpu 无域则跳过」，能覆盖运行期才变为隔离的 CPU，同时避免把对整个 `select_idle_sibling()` 的早退引入到非隔离但无 LLC 域的用法中。

## 版本演进与当前进展

*current_version: v3（2026-11-27，`<20261126165341.96436-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-11-24，`<20261124155107.358643-1-keisuke.nishimura@inria.fr>`）：以 target 无 LLC 域为条件阻止选择 `recent_used_cpu`；Vincent Guittot 提出 `sd_llc_id` 初值/共用与是否直接返回等疑问。
- v2（2026-11-25，`<20261125003653.1264087-1-keisuke.nishimura@inria.fr>`）：检查前移到 `select_idle_sibling()` 开头、改用 `cpu_rq(target)->sd`，重写 changelog。
- v3（今天）：按 Vincent 意见把 early return 移到 `select_task_rq_fair()` 并检查 `prev_cpu`；`recent_used_cpu` 改为检查其自身无 sched domain，覆盖运行期隔离；抽出并复用 `on_null_domain()`。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v1 提出 `sd_llc_id` 语义（未设置 vs 同 LLC mask 共用）与「是否直接返回」的疑问；v2 后进一步要求把 early return 移到 `select_task_rq_fair()` 并检查 `prev_cpu`（v3 的 Changes 中明确标注「(Vincent) Move the early return to select_task_rq_fair() and check prev_cpu」）。
- 今日缓存无维护者新回帖；v3 尚未获最终 ack。
- 讨论焦点：`on_null_domain()` 对 `rq->sd` 的检查是否同时覆盖 isolcpus、cgroup 隔离与运行期隔离；以及 `prev_cpu` 无域时直接返回 `prev_cpu` 是否影响非隔离的非对称 capacity 路径。

## 合入评估

*likelihood=medium*。修复小、根因清晰、带 `Fixes:`，v3 已准确回应 Vincent 的两条具体修改要求（early return 上移检查 prev、检查 recent_used_cpu 自身 domain）；但 v3 仍待维护者确认，且 `on_null_domain()` 复用到其它调用点的边界条件需复核。*blocking_issues*：等待 Vincent/Peter 对 v3 的确认；确认 `select_task_rq_fair()` 早退在 `WF_TTWU`/`record_wakee()` 之前不会影响唤醒统计与非隔离路径。*next_action*：维护者评审 v3，若无异议即可收取（并可考虑 Cc stable）。

## 效果评估

暂无性能数据；属正确性/隔离语义修复。作者给出逻辑复现条件（`isolcpus=1,2`、`recent_used_cpu=1`、`target=prev=2`、affinity=1,2，CPU1 idle/CPU2 busy），并注明由 Frama-C 验证发现；未见运行期测量。

## 我可以参与的点

- **testing**：按作者场景（`isolcpus=1,2`、亲和性 `1,2`、CPU1 idle/CPU2 busy，以及 cgroup cpuset 隔离与运行期隔离）验证 v3 不再把任务从 CPU2 迁到 CPU1，同时确认非隔离的非对称容量平台仍能走到 `select_idle_capacity()`。
- **review**：核对 `on_null_domain(cpu_rq(prev_cpu))` 早退在 `select_task_rq_fair()` 中的位置是否绕过 `record_wakee()` 等唤醒路径逻辑，以及 `rcu_dereference_sched(rq->sd)` 在调用上下文中的 RCU 安全性。

## 参考链接

- v1 线程: https://lore.kernel.org/all/20261124155107.358643-1-keisuke.nishimura@inria.fr/
- v2 补丁: https://lore.kernel.org/all/20261125003653.1264087-1-keisuke.nishimura@inria.fr/
- v3 补丁: https://lore.kernel.org/all/20261126165341.96436-1-keisuke.nishimura@inria.fr/
