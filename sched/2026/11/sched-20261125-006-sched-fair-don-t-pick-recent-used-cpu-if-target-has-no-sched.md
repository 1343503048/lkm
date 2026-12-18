# sched/fair: Don't pick recent_used_cpu if target has no sched domain

## TL;DR

Keisuke Nishimura 修 `select_idle_sibling()` 在目标 CPU 被隔离（`isolcpus`/cgroup 隔离、无 sched domain）时仍可能把任务迁到 `recent_used_cpu` 的问题：`isolcpus=1,2`、`recent_used_cpu=1`、`target=prev=2` 时，若 CPU1 idle、CPU2 busy，`select_idle_sibling()` 会返回 CPU1，导致任务在隔离 CPU 之间迁移。v1 基于 `sd_llc` 判空，Vincent Guittot 反馈后 v2 改为在 `select_idle_sibling()` 开头检查 `cpu_rq(target)->sd` 为空即直接返回 target，同时覆盖 boot 参数与 cgroup 隔离且不误伤仅有非对称 capacity 域、没有 LLC 域的 CPU。问题由 Frama-C 验证辅助发现，带 `Fixes:`，等待维护者确认。

## 背景与问题

`select_idle_sibling()` 可在 `recent_used_cpu` 空闲且与 target 共享 LLC 时直接返回它，但没有检查 target 是否是「调度器本不应向其中迁移任务」的隔离 CPU。复现场景：

- `isolcpus=1,2`；
- `recent_used_cpu=1`；
- `target=prev=2`；
- 任务亲和性为 `1,2`；
- CPU1 空闲、CPU2 正忙。

此时 `select_idle_sibling()` 会返回 `recent_used_cpu`（CPU1），使任务被在隔离 CPU 之间搬来搬去。`Fixes: 32e839dda3ba ("sched/fair: Use a recently used CPU as an idle candidate and the basis for SIS")`。作者注明该 bug 是在 Frama-C 形式化验证辅助下发现的。

## 技术方案

v2 在 `select_idle_sibling()` 开头加入早退：

```c
/* Do not search for idle CPUs if target has no sched domain. */
if (!rcu_dereference_all(cpu_rq(target)->sd))
	return target;
```

设计取舍（相对 v1 的变化）：

- v1 用 `per_cpu(sd_llc, target)` 判空（主题为「has no LLC domain」）；评审确认问题既有 `sd_llc_id` 从未设置、保持初值的情况，也有同一 `llc_mask` 下共用同一个 `sd_llc_id` 的情况，且 cgroup 隔离下同样会出问题。
- v2 改用 `cpu_rq(target)->sd`：一个 CPU 可能处在非对称 capacity 域但不在 LLC 域中，若仅按 LLC 域判空会错过运行 `select_idle_capacity()` 的机会；用 target 的 `sd` 同时覆盖 `isolcpus` 启动参数与 cgroup 隔离，并把说明改写为「target 无 sched domain 就不搜索 idle CPU」。
- 改动仅 `kernel/sched/fair.c` 4 行新增。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125003653.1264087-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-11-24，`<20261124155107.358643-1-keisuke.nishimura@inria.fr>`）：以 target 无 LLC 域为条件阻止选择 `recent_used_cpu`；Vincent Guittot 提出关于 `sd_llc_id` 初值/共用与「直接为隔离 CPU 设置专用 `sd_llc_id`」「`sd_lls == NULL` 时是不是该直接返回」的疑问。
- v2（今天）：按反馈把检查前移到 `select_idle_sibling()` 开头、改用 `cpu_rq(target)->sd`，重写 changelog 说明 `sd_llc` 不再是主要出发点，并回应「检查 `sd_llc` 已同时覆盖 boot 参数与 cgroup 隔离，是否可在该函数保留此修复」。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v1 评审提出三点——要确认是否真是 `sd_llc_id` 从未设置保持初值，还是同 LLC mask 共用 `sd_llc_id`；认为为隔离 CPU 设置专用 `sd_llc_id` 是正确选项；并问 `sd_lls` 为 NULL 时是否可直接返回（无共享 LLC）。v2 以 `cpu_rq(target)->sd` 早退回应了「无域直接返回」的思路，并澄清 `sd_llc` 初值/共用两种情形。
- 作者回应说明 cgroup 隔离下问题也存在、仅删 `sd_llc` 检查不足，v2 保留了函数内修复。
- 无 NAK；v2 尚未获维护者最终 ack。

## 合入评估

*likelihood=medium*。修复小、根因清晰、带 `Fixes:`，且 v2 已回应维护者对 `sd_llc` 语义的追问；但需要 Vincent/Peter 确认 `rcu_dereference_all(cpu_rq(target)->sd)` 早退是否影响非隔离 CPU 的 `select_idle_capacity()`/非对称域路径，以及是否还需为隔离 CPU 单独处理 `sd_llc_id`。*blocking_issues*：等待维护者对 v2 的确认；`sd_llc_id` 是否应给隔离 CPU 独立设置仍需定论。*next_action*：维护者评审 v2，若同意即可收取；必要时补 cgroup 隔离的说明或测试。

## 效果评估

暂无性能数据；属正确性修复，避免调度器在隔离 CPU 间迁移任务。邮件中未给出修后测试数据。

## 我可以参与的点

- **testing**：按作者场景（`isolcpus=1,2`、亲和性 `1,2`、CPU1 idle/CPU2 busy，以及 cgroup cpuset 隔离）验证 v2 不再把任务从 CPU2 迁到 CPU1，同时确认非隔离的非对称容量平台仍能走到 `select_idle_capacity()`。
- **review**：核对 `rcu_dereference_all(cpu_rq(target)->sd)` 在 `select_idle_sibling()` 早退后对 `recent_used_cpu`、`prev_aff` 等逻辑无负面影响，以及 `sd_llc_id` 方案与早退方案是否应并存。

## 参考链接

- v1 线程: https://lore.kernel.org/all/20261124155107.358643-1-keisuke.nishimura@inria.fr/
- v2 补丁: https://lore.kernel.org/all/20261125003653.1264087-1-keisuke.nishimura@inria.fr/
- Vincent Guittot 评审: https://lore.kernel.org/all/CAKfTPtARqb5VW0LBxDjGK6cZV7+6Ba4EsjchEMjqO6L2PkiHHg@mail.gmail.com/
- Keisuke 回复: https://lore.kernel.org/all/1939197c-ef2d-43e5-8243-3c6e6217d7ba@inria.fr/

---
id: sched-20261125-006
date: '2026-11-25'
subject: "sched/fair: Don't pick recent_used_cpu if target has no sched domain"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261124155107.358643-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261125003653.1264087-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: [Vincent Guittot]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261124155107.358643-1-keisuke.nishimura@inria.fr>"
    date: '2026-11-24'
    summary: "target 无 LLC 域时不选 recent_used_cpu，防止隔离 CPU 间迁移"
    review_outcome: "Vincent 追问 sd_llc_id 初值/共用问题，建议隔离 CPU 专用 sd_llc_id 或 sd_lls 为空直接返回"
  - version: v2
    msgid: "<20261125003653.1264087-1-keisuke.nishimura@inria.fr>"
    date: '2026-11-25'
    summary: "select_idle_sibling 开头检查 cpu_rq(target)->sd，无 sched domain 直接返回 target"
    review_outcome: "回应 Vincent 质疑，等待维护者确认"
upstream_commit: null
fixes_commit: "32e839dda3ba"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "等待 Vincent/Peter 确认 cpu_rq(target)->sd 早退对非对称容量域无副作用"
    - "隔离 CPU 是否应单独设置 sd_llc_id 未定论"
  next_action: "维护者评审 v2；必要时补充 sd_llc_id 或 cgroup 隔离测试"
contribution_opportunities:
  - kind: testing
    description: "验证 isolcpus 与 cgroup 隔离下不再跨隔离 CPU 迁移，并回归非对称容量路径"
  - kind: review
    description: "审阅 rcu_dereference_all(cpu_rq(target)->sd) 早退对 select_idle_sibling 后续逻辑的影响"
generated_at: "2026-11-26T00:00:00+08:00"
source_email_count: 4
related_articles: []
tags: [cfs, affinity]
---
