# sched/isolation: Have housekeeping_any_cpu() use raw_smp_processor_id()

## TL;DR

Steven Rostedt 修复 `housekeeping_any_cpu()` 在未启用 isolation 且从可抢占上下文调用时触发 `WARN_ON` 的问题：该函数在没有 housekeeping cpumask 限制时直接返回 `smp_processor_id()`，而 `smp_processor_id()` 在 preemptible 上下文中会打印 `BUG: using smp_processor_id() in preemptible [00000000] code: ftracetest/21785`。由于函数语义本来就是「返回任意 housekeeping CPU」，不要求非抢占上下文，补丁改为 `raw_smp_processor_id()` 以消除警告。`Fixes: 7863406143d8b`，改动仅 `include/linux/sched/isolation.h` 与 `kernel/sched/isolation.c` 各一行；当日尚无维护者回帖。

## 背景与问题

`housekeeping_any_cpu(enum hk_type type)` 用于返回任意可用于 housekeeping 的 CPU。当 isolation 未启用时（`CONFIG_CPU_ISOLATION` 关闭的 inline 版本，或 isolation 未配置 housekeeping flags 时的常规实现），函数直接返回当前 CPU：

```c
static inline int housekeeping_any_cpu(enum hk_type type)
{
	return smp_processor_id();
}
```

在可抢占上下文中调用 `smp_processor_id()` 会触发调试检查并打印：

```
BUG: using smp_processor_id() in preemptible [00000000] code: ftracetest/21785
```

作者指出，该函数的目的是「返回任意一个用于 housekeeping 的 CPU」，结果本身就不保证是当前 CPU，因此没有理由要求它只能在不可抢占上下文调用。触发场景是 ftracetest 在可抢占上下文调用 `housekeeping_any_cpu()`（邮件只给出 WARN 记录的 comm 与 PID，未给出内核版本/架构等更多环境细节）。`Fixes: 7863406143d8b ("sched/isolation: Move housekeeping related code to its own file")`。

## 技术方案

将两处 `smp_processor_id()` 替换为 `raw_smp_processor_id()`（共 2 文件，每处 1 行改动）：

```diff
--- a/include/linux/sched/isolation.h
+++ b/include/linux/sched/isolation.h
@@ -50,7 +50,7 @@ extern void __init housekeeping_init(void);
 
 static inline int housekeeping_any_cpu(enum hk_type type)
 {
-	return smp_processor_id();
+	return raw_smp_processor_id();
 }
```

```diff
--- a/kernel/sched/isolation.c
+++ b/kernel/sched/isolation.c
@@ -99,7 +99,7 @@ int housekeeping_any_cpu(enum hk_type type)
 				     type != HK_TYPE_TIMER);
 		}
 	}
-	return smp_processor_id();
+	return raw_smp_processor_id();
 }
```

设计取舍：不改变函数返回「任意 housekeeping CPU」的语义，也不新增上下文约束，只把带调试检查的 `smp_processor_id()` 换成 `raw_smp_processor_id()` 以消除误报；在 isolation 已启用时会优先从 housekeeping cpumask 中选 CPU，只有未启用/无可用特殊 CPU 时才落到本地 CPU 返回路径。

## 版本演进与当前进展

*current_version: v1（2026-11-28，`<20261127171034.60e9de0c@gandalf.local.home>`，单补丁）*。v1 刚发出，暂无 review 意见；当日缓存无回帖。

## Maintainer 意见与讨论焦点

当日无维护者/社区回帖，无认可或反对意见；无 NAK。潜在关注点仅在于：是否有调用者依赖 `smp_processor_id()` 的抢占调试告警来发现错误的抢占上下文调用（本补丁有意放宽该检查，因为函数结果不依赖当前 CPU）。

## 合入评估

*likelihood=medium*。改动极小、带 `Fixes:` 指向 housekeeping 代码迁移 commit，问题现象明确（ftracetest 触发 WARN），逻辑上属于低风险日志噪音修复；但当日尚无 isolation/housekeeping 维护者 review 或 Ack。*blocking_issues*：无维护者 review。*next_action*：等待 Frederic Weisbecker 等维护者确认 `raw_smp_processor_id()` 在 `housekeeping_any_cpu()` 语义下可接受后收取。

## 效果评估

暂无效果数据与 benchmark；邮件只给出修复前可观察到的 WARN 日志（`BUG: using smp_processor_id() in preemptible [00000000] code: ftracetest/21785`），未提供修复后 ftracetest 的运行结果或回归测试。

## 我可以参与的点

- **testing**：在 `CONFIG_CPU_ISOLATION=n` 与 `CONFIG_CPU_ISOLATION=y` 但未启用 isolation flags 两种配置下运行 ftracetest（或构造 preemptible 上下文调用 `housekeeping_any_cpu()`），确认 WARN 消失且返回 CPU 合法。
- **review**：核对 `housekeeping_any_cpu()` 的所有调用点是否有人依赖返回值等于当前 CPU 或在不可抢占上下文中使用；确认改用 raw 版本不会掩盖真实的上下文错误。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261127171034.60e9de0c@gandalf.local.home/

---
id: sched-20261128-007
date: '2026-11-28'
subject: "sched/isolation: Have housekeeping_any_cpu() use raw_smp_processor_id()"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261127171034.60e9de0c@gandalf.local.home>"
lore_url: "https://lore.kernel.org/all/20261127171034.60e9de0c@gandalf.local.home/"
authors: [Steven Rostedt]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261127171034.60e9de0c@gandalf.local.home>"
    date: '2026-11-28'
    summary: "housekeeping_any_cpu() 两处 smp_processor_id() 改为 raw_smp_processor_id()，消除可抢占上下文 WARN"
    review_outcome: "刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "7863406143d8b"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无维护者 review/Ack"
  next_action: "等待 isolation/housekeeping 维护者确认后收取"
contribution_opportunities:
  - kind: testing
    description: "在 CONFIG_CPU_ISOLATION=n 与未启用 isolation flags 配置下运行 ftracetest，确认 WARN 消失"
  - kind: review
    description: "核对 housekeeping_any_cpu() 调用点是否依赖当前 CPU 或非抢占上下文语义"
generated_at: "2026-11-29T09:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [nohz, preempt]
---
