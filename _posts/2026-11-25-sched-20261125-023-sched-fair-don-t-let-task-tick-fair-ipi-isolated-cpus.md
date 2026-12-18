---
id: sched-20261125-023
date: '2026-11-25'
subject: 'sched/fair: Don''t let task_tick_fair() IPI isolated CPUs'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261119203825.2732984-1-vschneid@redhat.com>
lore_url: https://lore.kernel.org/all/20261125105313.3874773-1-vschneid@redhat.com/
authors:
- Valentin Schneider
maintainers_involved:
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: <20261119203825.2732984-1-vschneid@redhat.com>
  date: '2026-11-19'
  summary: task_tick_cache() 识别远程 tick 并 bail，避免 IPI 打断 dyntick CPU
  review_outcome: Peter 质疑信号与 NUMA 路径区别对待，并给出替代 diff
- version: v2
  msgid: <20261125105313.3874773-1-vschneid@redhat.com>
  date: '2026-11-25'
  summary: task_tick_fair 对无 sched_domain 隔离 CPU 早退，覆盖 task_tick_numa；task_tick_core
    提前
  review_outcome: 采用 Peter 思路（Peter 撰写/Not-signed-off），当日无新回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 等待维护者确认 rcu_dereference_sched_domain 判据与 task_tick_core 提前无副作用
  next_action: 维护者评审 v2 并收取到 sched 相关分支
contribution_opportunities:
- kind: testing
  description: isolcpus/NOHZ_FULL 复现 ipi_send_cpu 调用链并验证 v2 消除，回归 NUMA/cache 记账
- kind: review
  description: 核对 task_tick_core 提前与 SD vs RD 判据差异
generated_at: '2026-11-26T00:48:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-005
tags:
- cfs
- nohz
- idle
title: 'sched/fair: Don''t let task_tick_fair() IPI isolated CPUs'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-005-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261120-005</a>：Valentin Schneider 发单补丁：在 NOHZ_FULL / isolcpus 场景下，housekeeping CPU 周期性地替 dyntick CPU 跑 `sched_tick_remote()`，从而触发 `task_tick_cache()` 的 `task_work_add()` 把纯用户态任务 IPI 踢出 userspace。补丁让 `task_tick_cache()` 识别「远程 tick」并直接 bail。Peter Zijlstra 连续追问「那 `task_tick_numa()` 怎么就不一样？」，Valentin 回应信号应是「任务在 NOHZ_FULL CPU 且 tick 已关」。方向仍在收敛。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-023-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261125-023</a>（今天）：**v2 发出**（由 Peter Zijlstra 撰写、Valentin Schneider 整理提交）——放弃 v1 的 `sched_tick_remote()` 逻辑，改为让 `task_tick_fair()` 识别「完全隔离的 CPU（无 sched_domain）」并早退，跳过 NUMA/cache/misfit/overutilized 等均衡相关逻辑；同时在 `task_tick_numa()` 内加 `sched_numa_balancing` static branch 早退，并把 `task_tick_core()` 提前。提交说明标注「Not-signed-off-by: Peter Zijlstra」「Switched from RD to SD check」。当日无新评审回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-005-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261120-005</a>）作者在测试 CPU isolation / NOHZ_FULL 时抓到 `ipi_send_cpu` 调用链：`task_tick_fair → task_work_add → kick_process` 由 `sched_tick_remote`（housekeeping CPU 替隔离 CPU 执行的周期性远程 tick）触发。此时隔离 CPU 上跑的单个纯 userspace SCHED_OTHER 任务被 `task_cache_work()` 踢出 userspace，破坏了 dyntick 隔离的初衷——本应充分利用 dynticks 的任务被反复打断。

v2 的复现栈进一步指出：CPU6 通过 `isolcpus=` 隔离、正执行单个纯用户态任务，本应完全利用 dynticks；但由于该任务是 SCHED_OTHER，housekeeping CPU 会周期性替它处理 `sched_tick_remote()`，并通过 `task_tick_fair()` → `task_work_add()` → `kick_process()` 把它踢出用户态运行 `task_cache_work()`。`task_tick_numa()` 也造成同样模式（取决于各自均衡周期时机）。

## 技术方案

v1（2026-11-19）：在 `task_tick_cache()` 里判断 `cpu_of(rq) != smp_processor_id()`（本次 tick 是远程执行）则直接返回；Peter 质疑为何只挡 cache 不挡 NUMA，并给出替代 diff（`task_tick_numa()` 加 `sched_numa_balancing` 早退、`!rq->rd` 早退、调整 `task_tick_fair()` 调用顺序）。

v2（今天，采用 Peter 的 diff 思路并改为 SD 检查）：

- `task_tick_numa()` 开头加 `if (!static_branch_unlikely(&sched_numa_balancing)) return;`；
- `task_tick_fair()` 中：先 `if (hrtick) return;`，然后**先调用 `task_tick_core(rq, curr)`**；随后 `/* If there is no SD; there is no balancing, and none of this matters */ if (!rcu_dereference_sched_domain(rq->sd)) return;` 早退；只有存在 `rq->sd` 时才继续 `task_tick_numa()`、`task_tick_cache()`、`update_misfit_status()`、`check_update_overutilized_status(task_rq(curr))`。
- 改动 `kernel/sched/fair.c` 13 行（+9/-4）。提交由 Peter Zijlstra 撰写（标注 `Not-signed-off-by: Peter Zijlstra`），Valentin Schneider 改判据为 SD 检查并 `Signed-off-by`；v1→v2 变更：丢弃 `sched_tick_remote()` 逻辑、把 `task_tick_numa()` 一并纳入。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125105313.3874773-1-vschneid@redhat.com>`）*。

- v1（2026-11-19，`<20261119203825.2732984-1-vschneid@redhat.com>`）：`task_tick_cache()` 识别远程 tick 早退；Peter 质疑信号与 NUMA 路径区别对待，未收敛。
- v2（今天）：改为在 `task_tick_fair()` 对无 sched_domain 的隔离 CPU 早退并覆盖 `task_tick_numa()`；当日缓存无新评审。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：前情（20261120-005）质疑 `sched_tick_remote()` 作为判据并给出替代 diff，指出「If you have a root domain with more than 1 CPU in it, you get balancing, deal with it.」；v2 实际以其替代思路（无 sched domain 早退 + 覆盖 NUMA）为基础定稿，但今日无新评论。
- **Valentin Schneider（作者/提交者）**：前情主张信号应是「任务在 NOHZ_FULL CPU 且 tick 已关」，v2 改为 SD 判据并写明 `[Switched from RD to SD check]`；无 NAK，前情分歧应已通过采用 Peter 方案化解。

## 合入评估

*likelihood=high*。v2 已按 Peter 在 v1 评审中的建议重构（覆盖 `task_tick_numa()`、避免按远程 tick 一刀切、改用 SD 判据），且提交作者含 Peter 本人思路，方向应无实质分歧；等待 Peter/Ingo 确认并收取。*blocking_issues*：无硬阻塞；当日无新评审确认（`rcu_dereference_sched_domain(rq->sd)` 判据与 `task_tick_core()` 提前是否影响 core scheduling 需确认）。*next_action*：维护者评审 v2 并收取到 tip/sched/urgent 或 sched/core。

## 效果评估

作者给出复现栈（`ipi_send_cpu` 由 `task_tick_fair` → `task_work_add` → `kick_process` 触发），未给出量化「被打断次数/开销」数据；v2 邮件亦无量化数据。属隔离/dyntick 正确性问题（避免隔离 CPU 上纯用户态任务被远程 tick kick）。

## 我可以参与的点

- **testing**：在 isolcpus/NOHZ_FULL 环境复现 `ipi_send_cpu` 调用链，验证 v2 后 dyntick CPU 上的纯用户态任务不再被 `task_work_add` IPI 打断，并确认无 sched_domain 的 CPU 上 NUMA/cache tick 相关记账行为无回归。
- **review**：核对把 `task_tick_core()` 提到早退之前是否在无 SD 的 core-sched/隔离 CPU 上仍需要，以及 `rcu_dereference_sched_domain(rq->sd)` 与 v1 Peter 建议的 `!rq->rd` 判据差异的影响。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261125105313.3874773-1-vschneid@redhat.com/
- v1 补丁: https://lore.kernel.org/all/20261119203825.2732984-1-vschneid@redhat.com/
