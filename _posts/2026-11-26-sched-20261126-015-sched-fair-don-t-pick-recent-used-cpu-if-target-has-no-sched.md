---
id: sched-20261126-015
date: '2026-11-26'
subject: 'sched/fair: Don''t pick recent_used_cpu if target has no sched domain'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261125003653.1264087-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/CAKfTPtDyFQ=dnSDiJZvoN46QioSfx2esHAjqScOOMrRevU+vGw@mail.gmail.com/
authors:
- Keisuke Nishimura
maintainers_involved:
- Vincent Guittot
current_version: v2
patch_series:
- version: v1
  msgid: <20261124155107.358643-1-keisuke.nishimura@inria.fr>
  date: '2026-11-24'
  summary: 以 sd_llc 判空，避免隔离 CPU 间经 recent_used_cpu 误迁移
  review_outcome: Vincent 反馈后改判 cpu_rq(target)->sd
- version: v2
  msgid: <20261125003653.1264087-1-keisuke.nishimura@inria.fr>
  date: '2026-11-25'
  summary: select_idle_sibling() 开头检查 cpu_rq(target)->sd，为 NULL 则返回 target
  review_outcome: Vincent 要求上移到 select_task_rq_fair() 开头并指出运行时隔离仍可被 recent_used_cpu
    命中；作者接受上移、追问 rq->sd 状态
upstream_commit: null
fixes_commit: 32e839dda3ba
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - v3 未发出（检查上移到 select_task_rq_fair() 开头）
  - 运行时隔离下 llc_id 仍有效，recent_used_cpu 仍可命中隔离 CPU
  - 作者关于运行时隔离下 rq->sd 是否 NULL 的疑问未获明确答复
  next_action: 作者发 v3 处理运行时隔离；Vincent 澄清 rq->sd 状态或给出推荐判据
contribution_opportunities:
- kind: testing
  description: 在 cgroup cpuset 运行时隔离场景复现误迁移并验证 v3，提供 sched_domain/llc_id dump
- kind: review
  description: 审阅 select_task_rq_fair() 早退对 WF_TTWU/WF_SYNC、record_wakee()、NUMA/EAS
    路径影响
- kind: discussion
  description: 讨论运行时隔离为何保留 llc_id 及如何校验候选 CPU 是否隔离
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 4
related_articles:
- sched-20261124-021
- sched-20261125-006
tags:
- cfs
- load_balance
- affinity
- cgroup
title: 'sched/fair: Don''t pick recent_used_cpu if target has no sched domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-021-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-llc-d.html">sched-20261124-021</a>：Keisuke Nishimura 发单补丁修隔离 CPU 间的错误迁移——`select_idle_sibling()` 在 prev/`recent_used_cpu` 空闲且 `cpus_share_cache()` 为真时直接返回它们，但对孤立（isolated）CPU `sd_llc_id` 从未设置、保持初值，`cpus_share_cache()` 对任意两个孤立 CPU 都返回 true，于是 `isolcpus=1,2` 下任务会被 `recent_used_cpu` 挪到另一个隔离 CPU。v1 在 `select_idle_sibling()`/`select_task_rq_fair()` 处检查 `per_cpu(sd_llc, target)` 非 NULL；`Fixes: 32e839dda3ba`，由 Frama-C 形式化验证辅助发现。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-006-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-sched.html">sched-20261125-006</a>：**v2 发出**——Vincent Guittot 反馈后改为检查 `cpu_rq(target)->sd`（主题改为「has no sched domain」），在 `select_idle_sibling()` 开头 `if (!rcu_dereference_all(cpu_rq(target)->sd)) return target;`，同时覆盖 isolcpus 启动参数与 cgroup 隔离，且不误伤「有非对称 capacity 域但没有 LLC 域」的 CPU；改动 `kernel/sched/fair.c` 4 行。
- sched-20261126（今天）：**Vincent Guittot 提议把检查再上移一层**——「After more thought, you have to move this check one level up at the beg of `select_task_rq_fair()`」，并给出示意：在 `lockdep_assert_held(&p->pi_lock)` 后 `if (!rcu_dereference_sched_domain(cpu_rq(target)->sd)) return target;`；随后补充**该做法仍不能覆盖运行时隔离的 CPU**：运行时隔离时 `llc_id` 已被设置，任务里保存的 `recent_used_cpu` 指向新隔离的 CPU、唤醒在共享同一 `llc_id` 的非隔离 CPU 上时，仍能通过 `cpus_share_cache()` 测试并被 `select_idle_sibling()` 返回。Keisuke 回应「把检查移到 `select_task_rq_fair()` 合理」，但反问运行时隔离下 `rq->sd` 不也应为 NULL；Vincent 的解释即上述 `llc_id` 已设置、`recent_used_cpu` 仍能匹配的问题。v3 尚未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-021-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-llc-d.html">sched-20261124-021</a> / 20261125-006）`select_idle_sibling()` 可在 `prev` 或 `recent_used_cpu` 空闲且与 target 共享 LLC（`cpus_share_cache()`）时直接返回它，但没有检查 target 是否是「调度器本不应向其中迁移任务」的隔离 CPU。复现场景：`isolcpus=1,2`、`recent_used_cpu=1`、`target=prev=2`、affinity=1,2、CPU1 空闲而 CPU2 忙——`select_idle_sibling()` 会返回 CPU1，使任务在隔离 CPU 间搬移，违背 isolcpus 用户的隔离意图。v2 已把判据从 `sd_llc` 改为 target 的 `sd`。

今天的增量来自 Vincent 的两点审查意见：① 早退检查应放到 `select_task_rq_fair()` 开头（而非 `select_idle_sibling()`）；② 单靠 `rq->sd` 判空覆盖不了运行时隔离（cgroup cpuset 隔离）——因为运行时隔离后 `llc_id` 仍然存在，`recent_used_cpu` 仍能通过 `cpus_share_cache()` 命中新隔离的 CPU。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-006-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-sched.html">sched-20261125-006</a> 的 v2）v2 在 `select_idle_sibling()` 开头：

```c
/* Do not search for idle CPUs if target has no sched domain. */
if (!rcu_dereference_all(cpu_rq(target)->sd))
	return target;
```

今日 Vincent 的建议（供 v3 参考）：

```c
/* Do not search for a CPU if prev has no sched domain. */
if (!rcu_dereference_sched_domain(cpu_rq(target)->sd))
	return;
```

即把判断上移到 `select_task_rq_fair()` 开头、`lockdep_assert_held(&p->pi_lock);` 之后（并据此调整返回语义），使整个选 CPU 流程在 target 无 sched domain 时直接返回 target，而不是只在 `select_idle_sibling()` 内早退。

对「运行时隔离」的补充说明（Vincent）：运行时隔离的 CPU `llc_id` 已经被设置；任何保存了这颗新隔离 CPU 的引用（如任务里的 `p->recent_used_cpu`）在共享同一 `llc_id` 的非隔离 CPU 上唤醒时，仍可通过 `cpus_share_cache()` 测试并被 `select_idle_sibling()` 返回——因此仅检查 `rq->sd`（在运行时隔离下是否及时清空仍存疑）不足以保证隔离 CPU 不会被选中，需要进一步设计（例如在 `select_idle_sibling()` 中额外校验候选 CPU 的在线/隔离状态，或让运行时隔离同时更新 `llc_id`/`sd`）。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125003653.1264087-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- v1（11-24）：基于 `sd_llc` 判空，加在 `select_idle_sibling()`。
- v2（11-25）：改判 `cpu_rq(target)->sd`，在 `select_idle_sibling()` 开头返回 target。
- 11-26（今天）：Vincent 提议上移到 `select_task_rq_fair()` 开头，并指出仍未覆盖运行时隔离；Keisuke 接受上移、但请 Vincent 澄清运行时隔离下 `rq->sd` 为何不为 NULL；Vincent 以 `llc_id` 与 `recent_used_cpu` 解释。v3 未发出。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：
  - 明确要求把检查再上移一层到 `select_task_rq_fair()` 开头（给出示意代码）；
  - 指出该修改「still doesn't fix the case when cpus are isolated at runtime」：运行时隔离时 `llc_id` 已设置，`p->recent_used_cpu` 指向新隔离 CPU 且唤醒在共享同一 `llc_id` 的非隔离 CPU 时，仍能匹配 `cpus_share_cache()` 而被 `select_idle_sibling()` 返回。
- **Keisuke Nishimura（作者）**：接受把检查移到 `select_task_rq_fair()`（「makes sense」）；对运行时隔离场景提出疑问：他预期 `rq->sd` 在该情况下也应为 NULL——**这一点尚未被 Vincent 的回答直接回应，是当前未闭环的疑问**（Vincent 解释的是 `llc_id` 而非 `rq->sd` 的取值时机）。
- 无 NAK；分歧在于 v2 的检查位置与是否足以覆盖运行时隔离。

## 合入评估

*likelihood=medium*。维护者已认可问题与此前的判据选择，但仍要求调整位置并指出一个未覆盖场景（运行时隔离）；需要作者发出 v3 解决 runtime isolation 的情况、并回应 `rq->sd` 何时清空的疑问。

*blocking_issues*：① v3 未发出（检查上移到 `select_task_rq_fair()` 开头）；② 运行时隔离下 `llc_id` 仍有效导致的 `recent_used_cpu` 误选问题未解决；③ 作者对运行时隔离下 `rq->sd` 是否 NULL 的疑问未获明确答复。

*next_action*：作者发 v3（上移检查 + 处理运行时隔离）；Vincent 澄清 `rq->sd` 在运行时隔离下的状态或给出推荐判据。

## 效果评估

- 无性能数据；正确性修复。问题由 Frama-C 形式化验证辅助发现；未提供实测。

## 我可以参与的点

- **testing**：在 cgroup cpuset 运行时隔离（而非仅 `isolcpus=` 启动参数）场景下复现该误迁移，验证 v3 是否修复；提供 `sched_domain`/`llc_id` dump。
- **review**：审阅 v3 中 `select_task_rq_fair()` 早退返回 target 的语义对 `wake_flags`（如 `WF_TTWU`、`WF_SYNC`）、`record_wakee()`、NUMA 与 EAS 路径的影响。
- **discussion**：就「运行时隔离为何保留 `llc_id`」及应如何校验候选 CPU 是否被隔离给出方案建议（例如在候选校验时结合 cpuset/isolated mask）。

## 参考链接

- Vincent 今日提议（上移检查）: https://lore.kernel.org/all/CAKfTPtBY=U5voby+_6=JErmsHoaXFqxYLFib6ESKFmO_pmGZyg@mail.gmail.com/
- Vincent 今日补充（运行时隔离）: https://lore.kernel.org/all/CAKfTPtCaWVApT+6WAreKapk2wRCrXCngZPLt8oayuZT9cB1k+Q@mail.gmail.com/
- Keisuke 今日回复: https://lore.kernel.org/all/8e3f3ce6-2194-489a-9f30-91eb71f5e33f@inria.fr/
- Vincent 今日解释 llc_id: https://lore.kernel.org/all/CAKfTPtDyFQ=dnSDiJZvoN46QioSfx2esHAjqScOOMrRevU+vGw@mail.gmail.com/
- v2 补丁: https://lore.kernel.org/all/20261125003653.1264087-1-keisuke.nishimura@inria.fr/
- 前两日文章: <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-021-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-llc-d.html">sched-20261124-021</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-006-sched-fair-don-t-pick-recent-used-cpu-if-target-has-no-sched.html">sched-20261125-006</a>
