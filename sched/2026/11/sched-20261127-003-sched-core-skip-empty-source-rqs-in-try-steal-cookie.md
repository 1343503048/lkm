# sched/core: Skip empty source rqs in try_steal_cookie()

## TL;DR

Kuba Piecuch 发单补丁优化 core scheduling 的 forced-idle 负载均衡：`try_steal_cookie()` 在 `src->core_tree` 为空时仍会关中断并 `double_rq_lock()`，大机器上一轮 forced-idle balance 会有大量无意义的 IRQ-off 锁竞争；补丁在关中断与加锁前用 `data_race(RB_EMPTY_ROOT(&src->core_tree))` 无锁探测，空则直接返回。Peter Zijlstra 对「AI 写单行补丁」感慨后认可逻辑「seems sane enough」并致谢，未提修改要求。

## 背景与问题

`sched_core_balance()` 为 forced-idle CPU 遍历其 sched domain 的每个 CPU，通过 `steal_cookie_task()` → `try_steal_cookie()` 寻找同 cookie 任务，直到偷到任务或 `need_resched()` 置位。现有实现先关中断并 `double_rq_lock(dst, src)` 再检查 `src->core_tree`，即使 `src->core_tree` 为空、根本无任务可偷也要付出一次 IRQ-off 双 rq 锁与远程锁竞争。作者指出在大机器上一次 forced-idle balance 会因此做很多轮无谓的 IRQ-off `double_rq_lock()`。

## 技术方案

补丁（`kernel/sched/core.c`，+7 行；作者注明在 AI 编码助手协助下完成并已自行 review/验证测试）：

```c
 	unsigned long cookie;
 	bool success = false;
 
+	/*
+	 * Lockless hint: a missed concurrent enqueue is like arriving after
+	 * unlock; a concurrent dequeue is caught under double_rq_lock().
+	 */
+	if (data_race(RB_EMPTY_ROOT(&src->core_tree)))
+		return false;
+
 	guard(irq)();
 	guard(double_rq_lock)(dst, src);
```

设计取舍：用无锁 `data_race()` 读 `core_tree` 根作为 hint——若 peek 后刚好有任务入队而被漏掉，作者认为等价于释放锁之后才入队的任务；并发 dequeue 的竞态仍会在 `double_rq_lock()` 下的原有检查中捕获，所有剩余检查保持不变。

## 版本演进与当前进展

*current_version: v1（2026-11-27，`<20261126182255.4146389-1-jpiecuch@google.com>`，单补丁）*。当日发出并获 Peter Zijlstra 评审回复，无 v2。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：先是对单行补丁也要 AI 代笔表示无奈（「*sigh*, so we need AI to write effectively single line patches these days :-(」），随后认可补丁逻辑「Anyway, the whole thing seems sane enough. Thanks!」，未提出具体修改要求。
- 无 NAK，无明显争议点。

## 合入评估

*likelihood=high*。改动极小、语义保守（无锁 hint 只跳过不可能有任务的空 `core_tree`，漏看入队等价于解锁后到达），维护者已明确认可逻辑。*blocking_issues*：无实质阻塞；若需要更严格可补充 perf 数据说明大机器 forced-idle balance 的开销改善。*next_action*：等待 sched/core 维护者收取（可顺带补 benchmark 说明）。

## 效果评估

邮件未给出具体 benchmark 数字；作者仅定性说明「On large machines, a forced-idle balance pass incurs many IRQ-off double_rq_lock() rounds and remote rq lock contention for nothing」。属作者主观判断/逻辑推理，未见量化测试数据。

## 我可以参与的点

- **testing**：在大核数机器上构造 forced-idle + core scheduling 负载（如 SMT 下 cookie 争用），用 perf/ftrace 对比补丁前后 `try_steal_cookie()` 调用次数、IRQ-off 时长与 `double_rq_lock()` 竞争，补充量化数据。
- **review**：核对 `RB_EMPTY_ROOT(&src->core_tree)` 的并发语义（`core_tree` 由哪些锁保护、无锁读是否可能出现误判非空而多走一次慢路径——即使误判也只退化为旧行为）以及 `data_race()` 标注是否合适。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261126182255.4146389-1-jpiecuch@google.com/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261127094840.GR49833@noisy.programming.kicks-ass.net/

---
id: sched-20261127-003
date: '2026-11-27'
subject: "sched/core: Skip empty source rqs in try_steal_cookie()"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261126182255.4146389-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261126182255.4146389-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126182255.4146389-1-jpiecuch@google.com>"
    date: '2026-11-27'
    summary: "try_steal_cookie() 在关中断加锁前用 data_race 无锁检查 core_tree 为空即返回"
    review_outcome: "Peter 认可逻辑 sane enough，未提修改要求"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "维护者收取；可选补大机器 forced-idle balance 的量化数据"
contribution_opportunities:
  - kind: testing
    description: "大核数 SMT forced-idle 负载下对比补丁前后 try_steal_cookie/double_rq_lock 开销"
  - kind: review
    description: "核对 core_tree 无锁 RB_EMPTY_ROOT 读取的并发语义与 data_race 标注"
generated_at: "2026-11-27T09:00:00+08:00"
source_email_count: 2
related_articles: []
tags: [core_sched, perf]
---
