# sched/cputime: Account for softirq preemption on PREEMPT_RT

## TL;DR

Yiyang Chen 发单补丁修 PREEMPT_RT 上 CPU 时间记账错误：IRQ time accounting 用 per-CPU 时间戳并假设正在服务 softirq 的任务不会被调度出去，但 PREEMPT_RT 上 softirq 执行可被抢占，另一个任务可能在无 irqtime 更新时运行，导致时间被错误记到 `CPUTIME_SOFTIRQ` 或丢失。补丁在 `__schedule()` 进入调度前（`update_rq_clock()` 读取 IRQ time 总量之前）结算已流逝的 softirq 时间，并在恢复 softirq 任务、重新使能本地中断前推进时间戳（即使调度器选中同一任务也做），`Fixes: 8b1c04acad08 ("softirq: Make softirq control and processing RT aware")`。当日无 review。

## 背景与问题

IRQ time accounting 使用 per-CPU 时间戳，假定「正在服务 softirq 的任务不会被 schedule out」。在 PREEMPT_RT 上 softirq 执行是可抢占的（softirq 线程/`local_bh_enable()` 处理的 softirq 可能被更高优先级任务抢占），因此另一个任务可在没有中间 irqtime 更新的情况下在 CPU 上运行：

- 若 softirq 任务恢复时中间没有 hardirq 或 softirq：其他任务运行的时间被错误计入 `CPUTIME_SOFTIRQ`。
- 反之，若其他任务运行期间来了 hardirq：IRQ entry 看到被中断的任务并非 serving softirq，推进时间戳但不记 `CPUTIME_SOFTIRQ`，导致之前的 softirq 时间丢失。

该问题仅影响 PREEMPT_RT 配置下的 `sched/cputime` 统计准确性。`Fixes: 8b1c04acad08 ("softirq: Make softirq control and processing RT aware")`。

## 技术方案

补丁（`include/linux/vtime.h` + `kernel/sched/core.c`，+20/-0）：

- `include/linux/vtime.h`：新增 `CONFIG_PREEMPT_RT` 专用 inline helper：
  ```c
  #ifdef CONFIG_PREEMPT_RT
  static inline void account_softirq_sched_out(void)
  {
      if (unlikely(in_serving_softirq()))
          account_softirq_exit(current);
  }
  static inline void account_softirq_sched_in(void)
  {
      if (unlikely(in_serving_softirq()))
          account_softirq_enter(current);
  }
  #else
  static inline void account_softirq_sched_out(void) { }
  static inline void account_softirq_sched_in(void) { }
  #endif
  ```
- `kernel/sched/core.c`：在 `__schedule()` 的 `local_irq_disable();` 之后、`update_rq_clock()` 读取 IRQ time total 之前调用 `account_softirq_sched_out()`；在 `finish_task_switch()` 末尾 `tick_nohz_task_switch()` 之后调用 `account_softirq_sched_in()`；在 `__schedule()` 的 else 分支（不切换任务的快速路径，`rq_unpin_lock` 之后）也调用 `account_softirq_sched_in()`，使调度器即使选中同一任务也把选任务耗费的时间排除在 softirq 时间之外。

设计取舍：只在 `CONFIG_PREEMPT_RT` 启用记账，非 RT 保持零开销空內联；不改变 irqtime 核心数据结构，仅在调度边界结算/重新武装。

## 版本演进与当前进展

*current_version: v1（2026-12-02，`<61e7928eb0fd6d946528fd3d067e6a0446fd2b78.1796148059.git.cyyzero16@gmail.com>`，单补丁）*。

v1 刚发出，暂无 review 意见；无 v2。

## Maintainer 意见与讨论焦点

当日无维护者回帖。补丁直接 Cc PREEMPT_RT 与 sched 相关社区（从邮件可见仅作者提交，未见 Thomas Gleixner/Peter Zijlstra/Sebastian Andrzej Siewior 等回复）。可能的 review 焦点：`account_softirq_exit/enter(current)` 在 `in_serving_softirq()` 下对 `current` 的时钟推进是否与 irqtime locking 一致、在调度器持 rq lock/关中断上下文中调用的安全性、以及 `__schedule()` else 分支（同任务选中）是否确有必要。

## 合入评估

*likelihood=medium*。问题描述清晰且给出精确触发机理，改动小（+20 行）并限定在 `CONFIG_PREEMPT_RT`；但属 PREEMPT_RT 专门路径，影响面涉及 irqtime 记账与调度核心，尚无任何 review/测试数据。*blocking_issues*：① 无 maintainer review（尤其 RT 与 sched 双方）；② 未给出 reproducer/测试数据验证记账纠正效果；③ 需确认在 `__schedule()` 快速路径与 `finish_task_switch()` 中调用 `account_softirq_enter()` 的锁/上下文约束。*next_action*：等待 PREEMPT_RT/sched 维护者 review；作者可补一个软中断被抢占场景的实测（如读数 `/proc/stat` 的 softirq 与 task cputime 对比）以增强说服力。

## 效果评估

暂无效果数据。补丁未提供 benchmark 或 reproducer 数字，仅给出机制分析（错误计入 `CPUTIME_SOFTIRQ` 与丢失 softirq 时间两种方向）。需实测数据确认修正行为。

## 我可以参与的点

- **testing**：在 PREEMPT_RT 内核上构造 softirq 被高优先级任务抢占的负载，读取 `/proc/stat` 的 `softirq`、`irq` 与进程 cputime，对比补丁前后的偏差并回帖数据。
- **review**：检查 `account_softirq_sched_out/in()` 在 `__schedule()` 各处调用的上下文（`local_irq_disable()` 后、`finish_task_switch()` 中、不切换任务分支）及与 irqtime 时间戳一致性；评估是否能将逻辑收进 irqtime 核心而非散落调度路径。
- **discussion**：在列表上指出是否需要为 PREEMPT_RT 的 `ksoftirqd`/`local_bh_enable()` 路径分别覆盖，以及是否需补 selftest。

## 参考链接

- 补丁: https://lore.kernel.org/all/61e7928eb0fd6d946528fd3d067e6a0446fd2b78.1796148059.git.cyyzero16@gmail.com/

---
id: sched-20261202-013
date: '2026-12-02'
subject: "sched/cputime: Account for softirq preemption on PREEMPT_RT"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<61e7928eb0fd6d946528fd3d067e6a0446fd2b78.1796148059.git.cyyzero16@gmail.com>"
lore_url: "https://lore.kernel.org/all/61e7928eb0fd6d946528fd3d067e6a0446fd2b78.1796148059.git.cyyzero16@gmail.com/"
authors: [Yiyang Chen]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<61e7928eb0fd6d946528fd3d067e6a0446fd2b78.1796148059.git.cyyzero16@gmail.com>"
    date: '2026-12-02'
    summary: "PREEMPT_RT 下在 __schedule()/finish_task_switch() 边界结算与重武装 softirq 时间记账"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "8b1c04acad08"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 maintainer review（RT 与 sched 双方）"
    - "缺 reproducer/测试数据"
    - "需确认调度快速路径与 finish_task_switch 中调用的上下文约束"
  next_action: "等待 PREEMPT_RT/sched 维护者 review；作者补实测数据"
contribution_opportunities:
  - kind: testing
    description: "在 PREEMPT_RT 构造 softirq 被抢占负载，对比 /proc/stat softirq 与 cputime 偏差并回帖数据"
  - kind: review
    description: "检查 account_softirq_sched_out/in 在 __schedule 各路径的上下文与 irqtime 一致性"
  - kind: discussion
    description: "讨论 ksoftirqd/local_bh_enable 路径覆盖与是否需 selftest"
generated_at: "2026-12-02T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [preempt, rt]
---
