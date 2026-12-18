---
id: sched-20261207-011
date: '2026-12-07'
subject: 'sched/fair: Don''t let task_tick_fair() IPI isolated CPUs'
subsystem: sched
type: fix
status: merged_tip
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
  review_outcome: 采用 Peter 思路定稿；12-07 tip-bot 合入 tip/sched/core（e8bd8d4e6b31）；Valentin
    建议清理 commit message 的 Not-signed-off-by 行
upstream_commit: e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；关注维护者是否清理 commit message 的 Not-signed-off-by
    行
contribution_opportunities:
- kind: testing
  description: isolcpus/NOHZ_FULL 复现 ipi_send_cpu 调用链并验证合入版消除，回归 NUMA/cache 记账
- kind: review
  description: 核对 task_tick_core 提前与 SD vs RD 判据差异
- kind: discussion
  description: 在 tip-bot 通知线程确认是否清理 Not-signed-off-by 行并讨论量化数据补充
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261120-005
- sched-20261125-023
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
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-023-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261125-023</a>：**v2 发出**（由 Peter Zijlstra 撰写、Valentin Schneider 整理提交）——放弃 v1 的 `sched_tick_remote()` 逻辑，改为让 `task_tick_fair()` 识别「完全隔离的 CPU（无 sched_domain）」并早退，跳过 NUMA/cache/misfit/overutilized 等均衡相关逻辑；同时在 `task_tick_numa()` 内加 `sched_numa_balancing` static branch 早退，并把 `task_tick_core()` 提前。提交说明标注「Not-signed-off-by: Peter Zijlstra」「Switched from RD to SD check」。当日无新评审回复。
- sched-20261207（今天）：**补丁已由 tip-bot2 合入 `tip/sched/core`**——commit `e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4`（Author Peter Zijlstra，AuthorDate 2026-11-25 11:53:13 +01:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:42 +01:00），diff `kernel/sched/fair.c` +9/−4；commit message 复述 `isolcpus=` 隔离 CPU 上 SCHED_OTHER 纯用户态任务被 `sched_tick_remote()` → `task_tick_fair()` → `task_work_add()` → `kick_process()` 踢出 userspace 的调用栈，并说明修法。合入后 Valentin Schneider 回复 tip-bot 通知：「You may want to strip that one :-)」，指向 commit message 中仍保留的 `Not-signed-off-by: Peter Zijlstra` 一行，建议将其删除。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-005-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261120-005</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-023-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261125-023</a>）作者在测试 CPU isolation / NOHZ_FULL 时抓到 `ipi_send_cpu` 调用链：

```
kworker/u289:5-241489 [001] d..3. 2963.728734: ipi_send_cpu: cpu=6 callsite=task_work_add+0x84 callback=0x0
=> kick_process
=> task_work_add
=> task_tick_fair
=> sched_tick_remote
=> process_one_work
=> worker_thread
=> kthread
=> ret_from_fork
```

CPU6 通过 `isolcpus=` 隔离、正执行单个纯用户态任务，本应完全利用 dynticks；但由于该任务是 SCHED_OTHER，housekeeping CPU 会周期性替它处理 `sched_tick_remote()`，并通过 `task_tick_fair()` → `task_work_add()` → `kick_process()` 把它踢出用户态运行 `task_cache_work()`。`task_tick_numa()` 也造成同样模式（取决于各自均衡周期的时机）。

## 技术方案

v2（最终合入版，`kernel/sched/fair.c` +9/−4）：

- `task_tick_numa()` 开头加 `if (!static_branch_unlikely(&sched_numa_balancing)) return;`；
- `task_tick_fair()` 中：先 `if (hrtick) return;`，然后**先调用 `task_tick_core(rq, curr)`**；随后 `/* If there is no SD; there is no balancing, and none of this matters */ if (!rcu_dereference_sched_domain(rq->sd)) return;` 早退；只有存在 `rq->sd` 时才继续 `task_tick_numa()`、`task_tick_cache()`、`update_misfit_status()`、`check_update_overutilized_status(task_rq(curr))`。
- 提交由 Peter Zijlstra 撰写（commit Author 为 Peter Zijlstra，同时含 `Not-signed-off-by: Peter Zijlstra` 一行），Valentin Schneider 改判据为 SD 检查并 `Signed-off-by`；v1→v2 变更：丢弃 `sched_tick_remote()` 逻辑、把 `task_tick_numa()` 一并纳入、改用 SD 判据。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125105313.3874773-1-vschneid@redhat.com>`）*。

- v1（2026-11-19，`<20261119203825.2732984-1-vschneid@redhat.com>`）：`task_tick_cache()` 识别远程 tick 早退；Peter 质疑信号与 NUMA 路径区别对待，未收敛。
- v2（2026-11-25）：改为在 `task_tick_fair()` 对无 sched_domain 的隔离 CPU 早退并覆盖 `task_tick_numa()`；当日无新评审。
- **2026-12-07（今天）**：tip-bot2 通知 commit `e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4` 合入 `tip/sched/core`（CommitterDate 2026-12-07 11:00:42 +01:00）。合入后 Valentin 指出 commit message 中的 `Not-signed-off-by: Peter Zijlstra` 应 strip；无新版本补丁，无需功能改动。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v1 时质疑 `sched_tick_remote()` 作为判据并给出替代 diff，指出「If you have a root domain with more than 1 CPU in it, you get balancing, deal with it.」；v2 以其替代思路为基础定稿，作为 commit Author 与 committer 于今日合入 `tip/sched/core`。
- **Valentin Schneider（作者/提交者）**：前情主张信号应是「任务在 NOHZ_FULL CPU 且 tick 已关」，v2 改为 SD 判据并写明 `[Switched from RD to SD check]`；今天对合入的 commit message 提出清理意见：「You may want to strip that one :-)」，即删除 `Not-signed-off-by: Peter Zijlstra` 这一行（属提交信息清理，不影响代码）。
- 无 NAK、无未决技术分歧；仅剩提交信息中 `Not-signed-off-by` 行是否清理的 nit。

## 合入评估

*likelihood=merged*。补丁已以 commit `e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4` 合入 `tip/sched/core`（`merged_branch=tip/sched/core`）。*blocking_issues*：无技术阻塞；唯一 nit 是 commit message 里的 `Not-signed-off-by: Peter Zijlstra` 行（Valentin 已在 tip-bot 通知上建议 strip，需由维护者决定是否 amend/后续处理）。*next_action*：随 `sched/core` 合并窗口进入主线；可关注维护者是否清理 commit message。

## 效果评估

作者给出复现栈（`ipi_send_cpu` 由 `task_tick_fair` → `task_work_add` → `kick_process` 触发），未给出量化「被打断次数/开销」数据；v2 邮件与本日 commit message 亦无量化数据。属隔离/dyntick 正确性问题（避免隔离 CPU 上纯用户态 SCHED_OTHER 任务被远程 tick kick）。

## 我可以参与的点

- **testing**：在 isolcpus/NOHZ_FULL 环境复现 `ipi_send_cpu` 调用链，验证合入版后 dyntick CPU 上的纯用户态 SCHED_OTHER 任务不再被 `task_work_add` IPI 打断，并确认无 sched_domain 的 CPU 上 NUMA/cache tick 相关记账行为无回归。
- **review**：核对把 `task_tick_core()` 提到早退之前是否在无 SD 的 core-sched/隔离 CPU 上仍需要，以及 `rcu_dereference_sched_domain(rq->sd)` 与 v1 Peter 建议的 `!rq->rd` 判据差异的影响。
- **discussion**：在 tip-bot 通知线程确认维护者是否清理 `Not-signed-off-by` 行（Valentin 的建议），以及是否需要补充量化数据说明隔离 CPU 的唤醒/中断改善。

## 参考链接

- tip-bot2 合入通知（sched/core）: https://lore.kernel.org/all/179663845669.2286038.13096121462168001157.tip-bot2@tip-bot2/
- v2 补丁: https://lore.kernel.org/all/20261125105313.3874773-1-vschneid@redhat.com/
- v1 补丁: https://lore.kernel.org/all/20261119203825.2732984-1-vschneid@redhat.com/
- Valentin Schneider 对 commit message 的清理建议（今天）: https://lore.kernel.org/all/xhsmha4mhrvcc.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- tip Gitweb: https://git.kernel.org/tip/e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4
- stable backport: 未获取到
