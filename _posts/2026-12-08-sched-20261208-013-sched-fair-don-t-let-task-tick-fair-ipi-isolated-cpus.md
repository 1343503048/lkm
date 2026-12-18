---
id: sched-20261208-013
date: '2026-12-08'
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
  review_outcome: 采用 Peter 思路定稿；12-07 合入 tip/sched/core（旧 hash e8bd8d4e6b31）；12-08
    Peter 按其意见 rebase 清理 Not-signed-off-by 行，新 commit 458264ed20fe 合入
upstream_commit: 458264ed20fed9548141a379360ba2528b8959b9
fixes_commit: null
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；更新引用中的旧 hash e8bd8d4e6b31 为新 hash 458264ed20fed9
contribution_opportunities:
- kind: testing
  description: isolcpus/NOHZ_FULL 复现 ipi_send_cpu 调用链并验证消除，补打断频率量化数据
- kind: review
  description: 核对 task_tick_core 提前与 SD vs RD 判据差异，以及 rq->sd rcu 解引用边界
- kind: discussion
  description: 确认 12-08 新 hash 已替换旧 hash 并在 tip 通知线程反馈
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261120-005
- sched-20261125-023
- sched-20261207-011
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
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-011-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261207-011</a>：补丁已由 tip-bot2 合入 `tip/sched/core`——commit `e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4`（Author Peter Zijlstra，AuthorDate 2026-11-25 11:53:13 +01:00，Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:42 +01:00），diff `kernel/sched/fair.c` +9/−4；commit message 复述 `isolcpus=` 隔离 CPU 上 SCHED_OTHER 纯用户态任务被 `sched_tick_remote()` → `task_tick_fair()` → `task_work_add()` → `kick_process()` 踢出 userspace 的调用栈并说明修法。合入后 Valentin Schneider 回复 tip-bot 通知：「You may want to strip that one :-)」，指向 commit message 中仍保留的 `Not-signed-off-by: Peter Zijlstra` 一行，建议将其删除。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-013-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261208-013</a>（今天）：**Peter Zijlstra 回复 Valentin「Doh.. Let me go rebase :-)」并在 12-08 重整提交，tip-bot2 以新 hash 重新通知合入**——新 commit `458264ed20fed9548141a379360ba2528b8959b9`（Author Peter Zijlstra，AuthorDate 2026-11-25 11:53:13 +01:00，Committer Ingo Molnar，CommitterDate 2026-12-08 14:53:20 +01:00，仍为 `tip/sched/core` 分支），commit message 已清理：不再有 `Not-signed-off-by: Peter Zijlstra` 行，Signed-off-by 为 Peter Zijlstra、Valentin Schneider、Ingo Molnar，diff 仍为 `kernel/sched/fair.c` +9/−4；旧 commit `e8bd8d4e6b31` 被新 hash 取代。本日无新版本补丁、无功能改动。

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

12-07 合入后 Valentin 指出 commit message 仍带着 `Not-signed-off-by: Peter Zijlstra`（v2 邮件中该行未被清理），提醒维护者处理。今天的增量正是维护者响应：Peter 承认「Doh.. Let me go rebase :-)」，通过 rebase 产出新 commit（新 hash `458264ed`，Committer 为 Ingo Molnar，committer 时间 12-08 14:53 +01:00），消息中已去掉 `Not-signed-off-by` 行；代码逻辑与 diff 内容不变。

## 技术方案

v2（最终合入版，`kernel/sched/fair.c` +9/−4）：

- `task_tick_numa()` 开头加 `if (!static_branch_unlikely(&sched_numa_balancing)) return;`；
- `task_tick_fair()` 中：先 `if (hrtick) return;`，然后**先调用 `task_tick_core(rq, curr)`**；随后 `/* If there is no SD; there is no balancing, and none of this matters */ if (!rcu_dereference_sched_domain(rq->sd)) return;` 早退；只有存在 `rq->sd` 时才继续 `task_tick_numa()`、`task_tick_cache()`、`update_misfit_status()`、`check_update_overutilized_status(task_rq(curr))`。
- 提交由 Peter Zijlstra 撰写（commit Author 为 Peter Zijlstra），Valentin Schneider 改判据为 SD 检查并 `Signed-off-by`；v1→v2 变更：丢弃 `sched_tick_remote()` 逻辑、把 `task_tick_numa()` 一并纳入、改用 SD 判据。12-08 的新 commit 只清理提交信息（删除 `Not-signed-off-by: Peter Zijlstra` 行），代码 hunk 不变。

## 版本演进与当前进展

*current_version: v2（2026-11-25，`<20261125105313.3874773-1-vschneid@redhat.com>`）*。

- v1（2026-11-19，`<20261119203825.2732984-1-vschneid@redhat.com>`）：`task_tick_cache()` 识别远程 tick 早退；Peter 质疑信号与 NUMA 路径区别对待，未收敛。
- v2（2026-11-25）：改为在 `task_tick_fair()` 对无 sched_domain 的隔离 CPU 早退并覆盖 `task_tick_numa()`；当日无新评审。
- 2026-12-07：tip-bot2 通知 commit `e8bd8d4e6b31c40508cb51c2f71d4befa044a8e4` 合入 `tip/sched/core`（CommitterDate 2026-12-07 11:00:42 +01:00）；Valentin 指出 commit message 中 `Not-signed-off-by: Peter Zijlstra` 应 strip（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-011-sched-fair-don-t-let-task-tick-fair-ipi-isolated-cpus.html">sched-20261207-011</a>）。
- **2026-12-08（今天）**：Peter Zijlstra 回复 Valentin「Doh.. Let me go rebase :-)」；tip-bot2 通知新 commit `458264ed20fed9548141a379360ba2528b8959b9` 合入 `tip/sched/core`（Committer Ingo Molnar，CommitterDate 2026-12-08 14:53:20 +01:00），commit message 已清理 `Not-signed-off-by` 行。旧 hash 被取代，代码不变。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v1 时质疑 `sched_tick_remote()` 作为判据并给出替代 diff，指出「If you have a root domain with more than 1 CPU in it, you get balancing, deal with it.」；v2 以其思路定稿，作为 commit Author 于 12-07 合入 `tip/sched/core`；今天对 Valentin 的清理意见回复「Doh.. Let me go rebase :-)」，随后重整提交（新 commit `458264ed`，Ingo Molnar committer）并去掉 `Not-signed-off-by` 行。
- **Valentin Schneider（作者/提交者）**：前情主张信号应是「任务在 NOHZ_FULL CPU 且 tick 已关」，v2 改为 SD 判据并写明 `[Switched from RD to SD check]`；12-07 对合入 commit message 提出清理建议「You may want to strip that one :-)」；今天 Peter 已按此 rebase 清理，无其他新意见。
- **Ingo Molnar（sched 维护者）**：作为 committer 于 12-08 14:53 +01:00 重新应用该提交到 `tip/sched/core`。
- 无 NAK、无未决技术分歧；`Not-signed-off-by` 行清理已完成。

## 合入评估

*likelihood=merged*。补丁已在 `tip/sched/core` 中，12-08 以清理后的 commit `458264ed20fed9548141a379360ba2528b8959b9`（Ingo Molnar committer）重新通知合入，替换 12-07 的旧 hash `e8bd8d4e6b31`；代码逻辑不变、commit message 的 `Not-signed-off-by` 行已删除。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线；外部工具/引用若缓存了旧 hash `e8bd8d4e6b31`，应更新为新 hash `458264ed20fed9`。

## 效果评估

作者给出复现栈（`ipi_send_cpu` 由 `task_tick_fair` → `task_work_add` → `kick_process` 触发），未给出量化「被打断次数/开销」数据；v2 邮件、12-07 与 12-08 commit message 亦无量化数据。属隔离/dyntick 正确性问题（避免隔离 CPU 上纯用户态 SCHED_OTHER 任务被远程 tick kick）。本日无新增测试数据。

## 我可以参与的点

- **testing**：在 isolcpus/NOHZ_FULL 环境复现 `ipi_send_cpu` 调用链，验证合入版后 dyntick CPU 上的纯用户态 SCHED_OTHER 任务不再被 `task_work_add` IPI 打断，并确认无 sched_domain 的 CPU 上 NUMA/cache tick 相关记账行为无回归；补充被打断频率的量化数据。
- **review**：核对把 `task_tick_core()` 提到早退之前是否在无 SD 的 core-sched/隔离 CPU 上仍需要，以及 `rcu_dereference_sched_domain(rq->sd)` 与 v1 Peter 建议的 `!rq->rd` 判据差异的影响。
- **discussion**：确认 12-08 新 hash `458264ed` 已在各分支/CI 引用中替换旧 `e8bd8d4e`，并在 tip 通知线程反馈清理结果。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261125105313.3874773-1-vschneid@redhat.com/
- v1 补丁: https://lore.kernel.org/all/20261119203825.2732984-1-vschneid@redhat.com/
- Valentin Schneider 对 commit message 的清理建议（前日）: https://lore.kernel.org/all/xhsmha4mhrvcc.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
- Peter Zijlstra「Doh.. Let me go rebase :-)」（今天）: https://lore.kernel.org/all/20261208073822.GS2668564@noisy.programming.kicks-ass.net/
- 前日 tip-bot2 通知（旧 hash）: https://lore.kernel.org/all/179663845669.2286038.13096121462168001157.tip-bot2@tip-bot2/
- 今天 tip-bot2 通知（新 hash）: https://lore.kernel.org/all/179673887620.2286038.12993439942659093513.tip-bot2@tip-bot2/
- tip Gitweb（新 hash）: https://git.kernel.org/tip/458264ed20fed9548141a379360ba2528b8959b9
- stable backport: 未获取到
