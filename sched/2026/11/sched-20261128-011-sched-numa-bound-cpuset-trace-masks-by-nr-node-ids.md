# sched/numa: bound cpuset trace masks by nr_node_ids

## TL;DR

Yury Norov 的 nodemask 系列 patch 10/11：kernel 正在把 nodemask API 切到运行期 `nr_node_ids`，超出该边界直到 `MAX_NUMNODES` 的位可能处于未定义状态，并会出现在 `sched_skip_cpuset_numa` 等 trace 事件的原始记录中。补丁保留固定大小的 trace record，改用 `nodes_copy_and_extend()` 只复制运行期范围并把其余所有位（含最后一个复制 word 的 padding）清零，打印时只输出 `nr_node_ids` 范围。当日无 review；系列 cover 与其余 10 个补丁未在本日缓存中。

## 背景与问题

kernel 正在把 nodemask API 切换到运行期 `nr_node_ids`：节点掩码只有前 `nr_node_ids` 位有效，超过该边界到 `MAX_NUMNODES` 的位可能处于未定义状态。`include/trace/events/sched.h` 中的 `sched_skip_cpuset_numa` 事件此前用 `memcpy()` 按 `sizeof(__entry->mem_allowed)`（固定按 `MAX_NUMNODES` 大小）整块复制 `mem_allowed_ptr->bits`，于是未定义/越界位会出现在 raw trace record 中；同时 `TP_printk` 按 `MAX_NUMNODES` 位宽打印，可能输出本不属于运行期节点范围的位。这不是具体崩溃报告，而是 nodemask API 迁移带来的 trace 数据正确性问题；触发需要启用 `CONFIG_NUMA_BALANCING` 的 `sched_skip_cpuset_numa` tracepoint 并读取原始 trace 记录。

## 技术方案

改动仅 `include/trace/events/sched.h`（+4/−3 行），在 `TRACE_EVENT(sched_skip_cpuset_numa)` 中：

```diff
@@ -793,8 +793,9 @@ TRACE_EVENT(sched_skip_cpuset_numa,
 		__entry->ngid		 = task_numa_group_id(tsk);
 		BUILD_BUG_ON(sizeof(nodemask_t) != \
 			     BITS_TO_LONGS(MAX_NUMNODES) * sizeof(long));
-		memcpy(__entry->mem_allowed, mem_allowed_ptr->bits,
-		       sizeof(__entry->mem_allowed));
+		/* Clear unused bits in the fixed-size trace field. */
+		nodes_copy_and_extend(*(nodemask_t *)__entry->mem_allowed,
+				      *mem_allowed_ptr);
 	),
 
 	TP_printk("comm=%s pid=%d tgid=%d ngid=%d mem_nodes_allowed=%*pbl",
@@ -802,7 +803,7 @@ TRACE_EVENT(sched_skip_cpuset_numa,
 		  __entry->pid,
 		  __entry->tgid,
 		  __entry->ngid,
-		  MAX_NUMNODES, __entry->mem_allowed)
+		  nr_node_ids, __entry->mem_allowed)
 );
```

设计取舍：

- 保持 trace record 为固定大小（不随运行期 `nr_node_ids` 改变 ABI/记录布局），仍保留 `BUILD_BUG_ON(sizeof(nodemask_t) != BITS_TO_LONGS(MAX_NUMNODES) * sizeof(long))` 约束。
- 用 `nodes_copy_and_extend()` 复制运行期范围并清零剩余所有位（包括最后一个 word 的 padding），确保 raw trace record 不泄漏未定义位。
- `TP_printk` 只打印 `nr_node_ids` 宽度。

该补丁依赖「把 nodemask API 切换为运行期 `nr_node_ids`」的前置改动及 `nodes_copy_and_extend()` 辅助函数（后者未在本日缓存中给出定义）；本日缓存仅见 patch 10/11，系列 cover 与 patch 1–9、11 未获取到。

## 版本演进与当前进展

*current_version: v1（2026-11-28，`<20261127230128.111933-11-ynorov@nvidia.com>`，系列 patch 10/11）*。v1 刚发出，当日无 review 意见；封面与系列其余补丁未在本日缓存中（`in_reply_to` 指向 `<20261127230128.111933-1-ynorov@nvidia.com>`，但 cover 正文未获取到）。

## Maintainer 意见与讨论焦点

当日无维护者或社区回帖，无认可/反对意见、无 NAK。潜在关注点：`nodes_copy_and_extend()` 的语义与可用性、以及该 trace 事件是否还应同步调整其它按 `MAX_NUMNODES` 处理的 sched trace 点。

## 合入评估

*likelihood=unknown*。补丁本身改动小、目标明确（避免 trace record 泄漏未定义节点位并只打印运行期范围），但它属于 11 补丁 nodemask 迁移系列的第 10 个，依赖前置 API 切换与 `nodes_copy_and_extend()`，且本日缓存未包含系列 cover、其余补丁及任何维护者评审意见，证据不足以判断整体合入进度。*blocking_issues*：① 系列其余补丁/cover 未获取到；② 尚无维护者 review；③ 依赖前置 nodemask API 迁移落地。*next_action*：等待系列完整提交与维护者 review（尤其 trace/sched 维护者确认固定 record 布局与打印宽度）。

## 效果评估

暂无效果数据与 benchmark；属 trace 数据正确性修复（避免 raw trace 中出现未定义节点位、打印范围与运行期 `nr_node_ids` 一致），邮件未给出测试结果。

## 我可以参与的点

- **testing**：在 `CONFIG_NUMA_BALANCING=y`、不同 `nr_node_ids < MAX_NUMNODES` 的机器/VM 上触发 `sched_skip_cpuset_numa`，检查 raw trace record 中超出 `nr_node_ids` 的位全为 0，且 `perf trace`/`trace-cmd` 打印范围正确。
- **review**：核对 `nodes_copy_and_extend()` 对固定大小 `nodemask_t` trace 字段的 padding 清零行为，以及系列中其它按 `MAX_NUMNODES` 处理的 sched trace 点是否需要同样处理。
- **discussion**：确认该 trace ABI 是否允许保持固定 `MAX_NUMNODES` 大小而仅改变打印范围，或需要与 trace 工具/ABI 约定同步。

## 参考链接

- 本邮件（patch 10/11）: https://lore.kernel.org/all/20261127230128.111933-11-ynorov@nvidia.com/
- 系列 cover（正文未获取到）: https://lore.kernel.org/all/20261127230128.111933-1-ynorov@nvidia.com/

---
id: sched-20261128-011
date: '2026-11-28'
subject: "sched/numa: bound cpuset trace masks by nr_node_ids"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261127230128.111933-1-ynorov@nvidia.com>"
lore_url: "https://lore.kernel.org/all/20261127230128.111933-11-ynorov@nvidia.com/"
authors: [Yury Norov]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261127230128.111933-11-ynorov@nvidia.com>"
    date: '2026-11-28'
    summary: "sched_skip_cpuset_numa trace record 改用 nodes_copy_and_extend() 清零未用位，打印宽度从 MAX_NUMNODES 改为 nr_node_ids"
    review_outcome: "刚发出，暂无 review 意见；系列 cover/其余补丁未在本日缓存中"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "仅见 patch 10/11，系列 cover 与其余补丁未在本日缓存中"
    - "尚无维护者 review"
    - "依赖前置 nodemask API 切换到运行期 nr_node_ids 及 nodes_copy_and_extend()"
  next_action: "等待完整系列与维护者评审，确认固定 trace record 布局与打印宽度可接受"
contribution_opportunities:
  - kind: testing
    description: "在 nr_node_ids < MAX_NUMNODES 环境触发 sched_skip_cpuset_numa，验证 raw trace 高位清零与打印范围正确"
  - kind: review
    description: "核对 nodes_copy_and_extend 的 padding 清零语义及系列中其它按 MAX_NUMNODES 处理的 sched trace 点"
  - kind: discussion
    description: "确认 trace ABI 是否保持固定 MAX_NUMNODES 大小而只改打印范围"
generated_at: "2026-11-29T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing, cgroup]
---
