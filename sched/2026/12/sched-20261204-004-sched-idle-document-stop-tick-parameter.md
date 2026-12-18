# sched/idle: Document stop_tick parameter

## TL;DR

Robin Müller 发出单行文档修复：`cpuidle_idle_call()` 新增的 `stop_tick` 参数没有写进 kernel-doc 注释，导致 `scripts/kernel-doc` 报 warning；补上一行 `@stop_tick` 说明。纯文档/告警修复，v1 刚发出、暂无 review。

## 背景与问题

commit message 原文：「`cpuidle_idle_call()` gained the stop_tick parameter without adding it to the kernel-doc comment. Document the parameter to fix the warning reported by scripts/kernel-doc.」即 `kernel/sched/idle.c` 里 `cpuidle_idle_call()` 的函数头注释缺少新增参数 `stop_tick`，`scripts/kernel-doc` 会对其报警告（`No description found for parameter 'stop_tick'` 类问题），影响文档构建/告警清零。

当前主线（`kernel/sched/idle.c`）该函数注释现状：

```
/**
 * cpuidle_idle_call - the main idle function
 *
 * NOTE: no locks or semaphores should be used here
```

## 技术方案

1 行改动，仅 `kernel/sched/idle.c` 的 kernel-doc 注释（`static void idle_call_stop_or_retain_tick(bool stop_tick)` 上方的 `cpuidle_idle_call` 注释块内）新增：

```
+ * @stop_tick: whether to stop the scheduler tick before entering idle
```

无任何行为变化，不涉及代码逻辑、签名或调用者。

## 版本演进与当前进展

*current_version: v1（2026-12-04 收到，`<20261203202058.3350182-1-robinmueller111@web.de>`，单补丁）*。v1 刚发出，当日缓存中无任何 review 意见。

## Maintainer 意见与讨论焦点

暂无维护者/资深成员表态（当日缓存仅含该补丁本身，未见 Peter Zijlstra、Ingo Molnar 或 Rafael Wysocki 回复）。无 NAK，无争议点。

## 合入评估

*likelihood=unknown*。改动为 1 行 kernel-doc 注释、明确修正 `scripts/kernel-doc` 告警、无行为风险；但刚发出、无任何 review 与 Acked-by/Reviewed-by，尚无法判断维护者是否直接顺路收取。*blocking_issues*：无实质技术阻塞，仅缺 review。*next_action*：等待 sched/idle 维护者收取（此类单行文档修复通常由维护者直接 apply），或作者在数日后 ping 一次。

## 效果评估

无性能数据。效果仅是把 `scripts/kernel-doc` 针对 `cpuidle_idle_call()` 缺 `@stop_tick` 描述的告警消除；邮件未附 `make htmldocs` 前后输出，属作者陈述（未见数据）。

## 我可以参与的点

- **review**：确认 `cpuidle_idle_call()` 的 kernel-doc 仅缺 `stop_tick` 一项（是否有其它参数也缺），并核对注释位置是否在 `idle_call_stop_or_retain_tick()` 与 `cpuidle_idle_call()` 之间被错误挂靠。
- **testing**：跑 `scripts/kernel-doc -Wall kernel/sched/idle.c` 或 `make htmldocs` 验证告警前后差异并回帖。

## 参考链接

- lore thread（v1）: https://lore.kernel.org/all/20261203202058.3350182-1-robinmueller111@web.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-004
date: '2026-12-04'
subject: "sched/idle: Document stop_tick parameter"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261203202058.3350182-1-robinmueller111@web.de>"
lore_url: "https://lore.kernel.org/all/20261203202058.3350182-1-robinmueller111@web.de/"
authors: [Robin Müller]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261203202058.3350182-1-robinmueller111@web.de>"
    date: '2026-12-04'
    summary: "kernel/sched/idle.c 的 cpuidle_idle_call() kernel-doc 补上 @stop_tick 参数说明（1 行）"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues: ["尚无 review/ack"]
  next_action: "等待 sched/idle 维护者收取或作者 ping"
contribution_opportunities:
  - kind: review
    description: "核对 cpuidle_idle_call() kernel-doc 是否仅缺 stop_tick 及注释挂靠位置是否正确"
  - kind: testing
    description: "运行 scripts/kernel-doc 或 make htmldocs 验证告警消除并回帖结果"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [idle]
---
