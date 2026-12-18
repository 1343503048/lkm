---
id: sched-20261128-002
date: '2026-11-28'
subject: 'sched_ext: Read exit_kind before flushing in scx_flush_disable_work()'
subsystem: sched
type: fix
status: merged_stable
severity: medium
thread_root_msgid: <20261125134541.3432982-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261125134541.3432982-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Sasha Levin
- Tejun Heo
current_version: 6.18.y
patch_series:
- version: mainline
  msgid: <20261104111449.3984318-1-jpiecuch@google.com>
  date: '2026-11-04'
  summary: scx_flush_disable_work 中先以 acquire 读 exit_kind 再 sync/flush，修复 UAF 竞态
  review_outcome: Tejun Applied 到 sched_ext/for-7.4-fixes，Andrea Righi Reviewed-by
- version: 6.18.y
  msgid: <20261125134541.3432982-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: cherry-pick 3133107d9805 到 6.18.y，适配 kernel/sched/ext.c 与 error_irq_work
  review_outcome: Sasha Levin 2026-11-28 回复 Queued for 6.18
upstream_commit: 3133107d98057595c0af39ff907c852134926912
fixes_commit: d99f7a32f09d
merged_branch: 6.18.y
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 等待 6.18.y 正式发布包含该 backport
contribution_opportunities:
- kind: testing
  description: 在 6.18.y 上复现 scx_vexit 与 detach 竞速，验证发布版无 UAF
- kind: review
  description: 核对 6.18.y backport 与主线 3133107d9805 的语义等价性
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-017
- sched-20261125-028
tags:
- sched_ext
title: 'sched_ext: Read exit_kind before flushing in scx_flush_disable_work()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-017-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261106-017</a>：jpiecuch@google.com 的 sched_ext for-7.4-fixes 修复（补丁本体系 11-04 发出、未在该日缓存内）：`scx_flush_disable_work()` 里应在 flush 之前读取任务的 exit_kind，避免禁用流程中读到已变化的状态。Tejun Heo 回复「Applied to sched_ext/for-7.4-fixes」，并补上 Andrea Righi 的 Reviewed-by——该修复已进 sched_ext 修复分支。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-028-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261125-028</a>：**6.18.y 稳定分支回合补丁发出**（`[PATCH 6.18.y]`，cherry-pick 自主线 commit `3133107d98057595c0af39ff907c852134926912`）——邮件给出完整根因与竞态时序：`scx_disable_workfn()` 在拆销毁前把 `exit_kind` 置为 `SCX_EXIT_DONE`，`scx_flush_disable_work()` 在 flush 之后才读 `exit_kind`，可能读到排在 flush 之后的 `disable_work` 设置的 DONE 并提前返回等，导致 `bpf_scx_unreg()` 返回后 struct_ops map 引用被释放、trampoline 被释放而 `scx_root_disable()` 仍在调用 BPF scheduler（如 `ops.exit()`）的 UAF。补丁改为在 sync/flush 之前用 acquire 语义读取 `exit_kind`（与 `scx_disable_workfn()` 的 `atomic_try_cmpxchg()` 配对）。`Fixes: d99f7a32f09d`、`Cc: stable # v7.1+`、`Reported-by: Sashiko`。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-002-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261128-002</a>（今天）：**Sasha Levin 回复「Queued for 6.18, thanks.」**——6.18.y 稳定分支回合已被 stable 队列接收排队，进入 6.18.y 待发布队列。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-017-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261106-017</a>）`scx_flush_disable_work()` 在禁用流程中需要等待 disable 工作完成；若 `exit_kind` 的读取在 flush 之后，可能观察到由「排在 flush 之后才入队的 disable_work」写入的 `SCX_EXIT_DONE`，从而在 teardown 尚未完成时提前返回。6.18.y 稳定分支补丁给出完整竞态时序：

```
CPU A                          CPU B
-----                          -----
scx_vexit()
  scx_claim_exit() -> true
                               bpf_struct_ops_map_link_detach()
                                 bpf_scx_unreg()
                                   scx_disable()
                                     scx_claim_exit() -> false
                                   scx_flush_disable_work()
                                     irq_work_sync()      // not queued
                                     kthread_flush_work() // not queued
  irq_work_queue()
scx_disable_irq_workfn()
  kthread_queue_work()
scx_disable_workfn()
  exit_kind = SCX_EXIT_DONE
  scx_root_disable()
                                     atomic_read() -> SCX_EXIT_DONE
                                 bpf_map_put()
```

一旦 `bpf_scx_unreg()` 返回，其调用者会丢掉 struct_ops map 引用，struct_ops trampoline 可在 `scx_root_disable()` 仍在运行、仍可能调用 BPF scheduler（例如 `ops.exit()`）时被释放，构成 use-after-free。`Fixes: d99f7a32f09d ("sched_ext: Fix scx_flush_disable_work() UAF race")`，`Cc: stable@vger.kernel.org # v7.1+`；`Reported-by: Sashiko`，`Closes: https://lore.kernel.org/all/sashiko-outbox-195908@kernel.org/`。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-017-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261106-017</a>）在 `scx_flush_disable_work()` 中先读 `exit_kind` 再做 sync/flush。6.18.y 补丁的具体 diff（适配旧路径 `kernel/sched/ext.c`，保留 `error_irq_work` 而非主线 `disable_irq_work`）：

```c
do {
	/*
	 * scx_disable_workfn() sets SCX_EXIT_DONE before tearing down. Read
	 * exit_kind with acquire ordering (paired with atomic_try_cmpxchg() in
	 * scx_disable_workfn()) before syncing and flushing so that, once DONE
	 * is seen, the following flush observes the queued work and waits for
	 * the teardown to finish.
	 */
	kind = atomic_read_acquire(&sch->exit_kind);
	irq_work_sync(&sch->error_irq_work);
	kthread_flush_work(&sch->disable_work);
} while (kind != SCX_EXIT_NONE && kind != SCX_EXIT_DONE);
```

即用 acquire 读与 `scx_disable_workfn()` 的 `atomic_try_cmpxchg()` 配对；由于 DONE 只会从 disable_work 设置，一旦读到 DONE，随后的 `kthread_flush_work()` 必然能看到已排队的工作并等待 teardown 完成。主线原 commit 为 `3133107d98057595c0af39ff907c852134926912`（由 Kuba 的 6.18.y 补丁 cherry-pick，保留 `error_irq_work`）。作者注明本补丁在 AI 编码助手协助下完成。今日邮件只有 Sasha 的队列确认，无代码变更。

## 版本演进与当前进展

*current_version: 6.18.y（2026-11-25，`<20261125134541.3432982-1-jpiecuch@google.com>`，主线修复 `3133107d98057595c0af39ff907c852134926912` 的 stable backport）*。

- 主线原补丁（2026-11-04）：Tejun 应用至 sched_ext/for-7.4-fixes 并补 Andrea Righi Reviewed-by（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-017-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261106-017</a>）。
- 6.18.y 回合（2026-11-25）：Kuba 发出 `[PATCH 6.18.y]`，适配旧版 `kernel/sched/ext.c` 路径。
- 2026-11-28（今天）：Sasha Levin 回复「Queued for 6.18, thanks.」，stable 队列已接收该 backport 并排队等待 6.18.y 发布。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：今日明确回复「Queued for 6.18, thanks.」，确认 6.18.y 回合进入 stable 队列。
- **Tejun Heo（sched_ext 维护者）**：主线阶段已应用该修复到 sched_ext/for-7.4-fixes（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-017-sched-ext-read-exit-kind-before-flushing-in-scx-flush-disabl.html">sched-20261106-017</a>）。
- **Andrea Righi**：对主线原补丁给出 Reviewed-by。
- 无 NAK、无争议。

## 合入评估

*likelihood=high*。主线修复已进 sched_ext/for-7.4-fixes（`3133107d9805`），6.18.y backport 今日被 Sasha Levin 确认「Queued for 6.18」，stable 队列已接收；状态可视为已进入稳定队列（*status=merged_stable*，*merged_branch=6.18.y*），尚待 6.18.y 正式发布。*blocking_issues*：无实质阻塞，仅等 6.18.y 发布流程。*next_action*：关注 6.18.y 正式 release 是否包含该 commit。

## 效果评估

无性能数据；属 UAF 正确性修复，消除 `bpf_scx_unreg()` 返回后 struct_ops trampoline 在 `scx_root_disable()` 仍访问 BPF scheduler 的 use-after-free 窗口。邮件中未给出测试数据。

## 我可以参与的点

- **testing**：在 6.18.y + CONFIG_SCHED_CLASS_EXT 内核上复现 Sashiko 报告的 `scx_flush_disable_work()`/`bpf_scx_unreg()` 并发场景（如 `scx_vexit()` 与 `bpf_struct_ops_map_link_detach()` 竞速），验证 backport 发布版无 UAF。
- **review**：核对 6.18.y 版本与主线 `3133107d9805` 的差异（`error_irq_work` 命名、`kernel/sched/ext.c` 路径、`scx_sched` 结构）是否保持语义等价；该 backport 已入队列，可做发布前最后检查。

## 参考链接

- 6.18.y 补丁: https://lore.kernel.org/all/20261125134541.3432982-1-jpiecuch@google.com/
- Sasha Levin 队列确认: https://lore.kernel.org/all/2026-11-26-1-daily-reply-0016@kernel.org/
- 主线原补丁: https://lore.kernel.org/all/20261104111449.3984318-1-jpiecuch@google.com/
- Sashiko 报告: https://lore.kernel.org/all/sashiko-outbox-195908@kernel.org/
