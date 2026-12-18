---
id: sched-20261128-010
date: '2026-11-28'
subject: 'sched/membarrier: Report only completed registrations'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261127185822.158216-1-mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/20261127185822.158216-1-mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261113131903.157186-3-mathieu.desnoyers@efficios.com>
  date: '2026-11-13'
  summary: GET_REGISTRATIONS 只上报 ready 位已置的注册，修正 sync core / rseq 的 PRIVATE_EXPEDITED
    误报
  review_outcome: RFC 刚发出，暂无回复
- version: v2
  msgid: <20261127185822.158216-3-mathieu.desnoyers@efficios.com>
  date: '2026-11-28'
  summary: 正式 PATCH v2 重发，补 Fixes 544a4f2ecd45 与 Cc stable，逻辑不变
  review_outcome: 当日无维护者回复
upstream_commit: null
fixes_commit: 544a4f2ecd45
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无维护者 review/Ack
  - 需随 16 补丁 v2 系列一并评审
  next_action: 等待 membarrier/调度维护者评审 v2 系列后收取
contribution_opportunities:
- kind: review
  description: 核对 ready_states 与 registration_cmds 四组命令一一对应及移除 WARN_ON_ONCE 后的边界
- kind: testing
  description: 用 CRIU checkpoint/restore 验证只注册 sync core/rseq 的进程掩码正确且覆盖 -ENOMEM 场景
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 2
related_articles:
- sched-20261113-004
tags:
- preempt
title: 'sched/membarrier: Report only completed registrations'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-004-sched-membarrier-report-only-completed-registrations.html">sched-20261113-004</a>：Mathieu Desnoyers 的 RFC 系列（16 补丁）修复之二：`MEMBARRIER_CMD_GET_REGISTRATIONS` 目前只要注册的任一状态位置位就上报，导致只注册了 sync core 或 rseq 的进程被误报为也注册了 `PRIVATE_EXPEDITED`（进而 `MEMBARRIER_CMD_PRIVATE_EXPEDITED` 返回 -EPERM），-ENOMEM 失败的注册也被同样上报。CRIU checkpoint/restore 会据此恢复出原进程从未发出过的注册。修复为只上报「ready」位已置的注册。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-010-sched-membarrier-report-only-completed-registrations.html">sched-20261128-010</a>（今天）：**该修复以正式 PATCH v2 系列（16 补丁）重发**——`[PATCH v2 02/16]` 补上 `Fixes: 544a4f2ecd45 ("sched/membarrier: Introduce MEMBARRIER_CMD_GET_REGISTRATIONS")` 与 `Cc: stable@vger.kernel.org`，改动仍为将状态数组改为只匹配各 `*_READY` 位并移除 `WARN_ON_ONCE(membarrier_state != 0)`；当日缓存未见维护者回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-004-sched-membarrier-report-only-completed-registrations.html">sched-20261113-004</a>）`MEMBARRIER_CMD_GET_REGISTRATIONS` 返回进程发出过的注册命令。每个注册有两个状态位：开始注册时置起一个，「ready」在完成时置起另一个。当前实现只要任一位置起就上报该注册。

sync core 与 rseq 注册也会置起 `MEMBARRIER_STATE_PRIVATE_EXPEDITED`（但**不置**其 ready 位）——因为它们需要与 `MEMBARRIER_CMD_PRIVATE_EXPEDITED` 相同的调度屏障。于是只发出过 `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED_RSEQ` 的进程，会被误报为也发出过 `MEMBARRIER_CMD_REGISTER_PRIVATE_EXPEDITED`，而该命令对它实际返回 -EPERM。一个因 -ENOMEM 失败的注册也会被同样上报。

用户态拿到错误的注册掩码。该命令是为 CRIU 加的：checkpoint 时保存进程注册、restore 时恢复；恢复出的进程会带着原进程从未发出的注册。信任该掩码的程序发 `MEMBARRIER_CMD_PRIVATE_EXPEDITED` 会拿到 -EPERM。

v2 正文再次明确：每个注册有「开始」与「ready」两个状态位，前者对 sync core / rseq 注册也置起 `MEMBARRIER_STATE_PRIVATE_EXPEDITED`；`MEMBARRIER_CMD_GET_REGISTRATIONS` 只应在 ready 位已置时上报，否则用户态拿到错误 mask（CRIU 场景会恢复出原进程未发出的注册，信任掩码的程序发 `MEMBARRIER_CMD_PRIVATE_EXPEDITED` 得 -EPERM）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-004-sched-membarrier-report-only-completed-registrations.html">sched-20261113-004</a>）只在该注册的「ready」位置起时才上报——把状态数组从「两个状态位 OR 后匹配」改为只匹配各 `*_READY` 位。行为变化：`MEMBARRIER_CMD_GET_REGISTRATIONS` 不再为只发过 sync core / rseq 注册的进程上报 `PRIVATE_EXPEDITED`；其余命令结果不变。

v2 具体 diff（`kernel/sched/membarrier.c`，+14/−15 行）：

```c
-	static const int states[] = {
-		MEMBARRIER_STATE_GLOBAL_EXPEDITED |
-			MEMBARRIER_STATE_GLOBAL_EXPEDITED_READY,
-		MEMBARRIER_STATE_PRIVATE_EXPEDITED |
-			MEMBARRIER_STATE_PRIVATE_EXPEDITED_READY,
-		MEMBARRIER_STATE_PRIVATE_EXPEDITED_SYNC_CORE |
-			MEMBARRIER_STATE_PRIVATE_EXPEDITED_SYNC_CORE_READY,
-		MEMBARRIER_STATE_PRIVATE_EXPEDITED_RSEQ |
-			MEMBARRIER_STATE_PRIVATE_EXPEDITED_RSEQ_READY
+	/*
+	 * Only the "ready" state tells that a registration command
+	 * completed. The other state of each pair is not specific to
+	 * one registration command: the sync core and rseq
+	 * registrations also set MEMBARRIER_STATE_PRIVATE_EXPEDITED.
+	 */
+	static const int ready_states[] = {
+		MEMBARRIER_STATE_GLOBAL_EXPEDITED_READY,
+		MEMBARRIER_STATE_PRIVATE_EXPEDITED_READY,
+		MEMBARRIER_STATE_PRIVATE_EXPEDITED_SYNC_CORE_READY,
+		MEMBARRIER_STATE_PRIVATE_EXPEDITED_RSEQ_READY
 	};
```

随后循环只检查 `membarrier_state & ready_states[i]`，并移除原来的 `membarrier_state &= ~states[i]` 与 `WARN_ON_ONCE(membarrier_state != 0)`。v2 带 `Fixes: 544a4f2ecd45`、`Cc: stable@vger.kernel.org`。

## 版本演进与当前进展

*current_version: v2（2026-11-28，`<20261127185822.158216-3-mathieu.desnoyers@efficios.com>`，16 补丁系列中的 02/16）*。

- **v1/RFC**（2026-11-13，`<20261113131903.157186-3-mathieu.desnoyers@efficios.com>`）：作为 RFC 系列 02/16 发出，只匹配 ready 位；当时以 RFC 形式发布，正文未含 Fixes/Cc stable 行。
- **v2**（2026-11-28，今天）：升为正式 `[PATCH v2 02/16]` 系列重发（系列共 16 补丁，本日缓存仅见 01/16 与 02/16 两封），补上 `Fixes: 544a4f2ecd45` 与 `Cc: stable`；当日无维护者回复。

## Maintainer 意见与讨论焦点

- 当日缓存无针对本补丁的维护者或社区回复，无认可/反对意见、无 NAK。
- 改动小、语义清晰（只上报完成的注册），带 CRIU 场景的实际影响说明，v2 已补 Fixes/Cc stable；待 membarrier/调度维护者评审。

## 合入评估

*likelihood=medium*。v2 已转为正式补丁并带 `Fixes:` 与 `Cc: stable`，逻辑低风险、用户态语义变化说明清晰（除 sync core / rseq 的 PRIVATE_EXPEDITED 误报被修正外其余命令结果不变）；但当日尚无维护者 review/Ack，需随 16 补丁系列一并评审。*blocking_issues*：尚无维护者评审（系列其余补丁需一并看）。*next_action*：等待维护者对 v2 系列评审后收取。

## 效果评估

正文未给 benchmark；影响为「用户态注册掩码行为改变」，属语义修复而非性能优化。作者说明：`MEMBARRIER_CMD_GET_REGISTRATIONS` 不再为只发过 sync core / rseq 注册的进程上报 `PRIVATE_EXPEDITED`，其他命令结果不变。

## 我可以参与的点

- **review**：核对 `ready_states` 数组与 `registration_cmds` 数组的一一对应是否覆盖全部四种注册命令，以及移除 `WARN_ON_ONCE` 后是否仍能发现异常状态位。
- **testing**：用 CRIU checkpoint/restore 验证只注册 sync core / rseq 的进程恢复后掩码正确、`PRIVATE_EXPEDITED` 不再被误报；同时覆盖 -ENOMEM 失败注册场景。

## 参考链接

- v2 补丁 02/16: https://lore.kernel.org/all/20261127185822.158216-3-mathieu.desnoyers@efficios.com/
- v1/RFC 02/16: https://lore.kernel.org/all/20261113131903.157186-3-mathieu.desnoyers@efficios.com/
