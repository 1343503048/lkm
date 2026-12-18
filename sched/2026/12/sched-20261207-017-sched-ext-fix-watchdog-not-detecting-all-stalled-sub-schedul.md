# sched_ext: Fix watchdog not detecting all stalled sub-schedulers

## TL;DR

Masoud Aghasi 发出针对 `sched_ext/for-7.4-fixes` 的单补丁：stall watchdog 在找到第一个超时的 runnable task 后就停止扫描——`check_rq_for_timeouts()` 提前 break 出 runnable-list 遍历，`scx_watchdog_workfn()` 随后也 break 出 online-CPU 遍历，导致一次 watchdog pass 无法同时检测多个 stalled scheduler；在 sub-scheduler 层级中，一个 scheduler 的 stall task 会延迟其他独立 stalled scheduler 的检测与退出。补丁在请求 scheduler exit 后继续扫描剩余 runnable tasks 与 online CPUs。带 `Fixes: 2c91169377f4 ("sched_ext: Blame the DSQ's owning scheduler for a runnable stall")` 与 AI 辅助的 selftest（三个 CID-form child scheduler 各自 stall 并以 `SCX_EXIT_ERROR_STALL` 退出、root 保持启用）。补丁今日刚发出，缓存中无任何 review 回复。

## 背景与问题

（据补丁正文）sched_ext 的 stall watchdog 会在一次 pass 中找到第一个 timed-out runnable task 后提前退出：

- `check_rq_for_timeouts()` 在 runnable-list 遍历中 break；
- `scx_watchdog_workfn()` 在 online-CPU 遍历中 break。

因此在 sub-scheduler 层级（root scheduler 下挂多个 child scheduler）中，一个属于某 scheduler 的 stalled task 会阻止同一次 pass 继续检查其他 CPU / 其他 runnable tasks，使其他独立 stalled scheduler 的检测与退出被推迟到后续 watchdog pass。问题由 `Fixes: 2c91169377f4 ("sched_ext: Blame the DSQ's owning scheduler for a runnable stall")` 所引入的代码路径相关；延迟检测会让独立 stalled scheduler 的退出时机不可控，在多个子调度器同时故障时延长异常状态。

## 技术方案

单补丁（`sched_ext` watchdog 路径）：在发现超时 runnable task 并请求对应 scheduler exit 后，不再 break，而是继续扫描剩余 runnable tasks 与 online CPUs，使同一 watchdog pass 可以检测多个独立 stalled 的 scheduler。

补丁作者给出一个 AI 辅助编写的复现 selftest（`sub_sched_stall_exit.c`，邮件附完整源码）：

- 使用 CID-form root scheduler 与三个 CID-form child scheduler；
- root 把 CPU 1 委托给第一个 child scheduler，把 CPU 2 委托给另外两个 child scheduler；
- 每个 child 有各自 cgroup 与 CPU 上的 userspace worker task；worker 初始阻塞在 pipe 上，允许 userspace 先配置 cgroup 并把它们切到 `SCHED_EXT` 再释放；
- 每个 child 的 enqueue callback 故意不 dispatch 其 worker，使 child scheduler 的 runnable-task watchdog 检测到 stall；
- 测试验证三个 child scheduler 最终都以 `SCX_EXIT_ERROR_STALL` 退出，同时 root scheduler 保持 enabled。

作者明确说明测试**不完全确定性**：worker 按顺序释放，其 enqueue callback 与 runnable 时间戳不一定同时发生；第一个 worker 触发 watchdog 的可用时间可能比最后一个短；watchdog 执行与 scheduler teardown 是异步的，时序会随系统负载变化。

## 版本演进与当前进展

*current_version: v1（2026-12-07，`<20261207124356.3756630-1-maghasi@disroot.org>`，单补丁）*。首版今日发出，带 `Fixes:` 标签与复现 selftest；本日缓存无 review 回复、无 v2。

## Maintainer 意见与讨论焦点

本日缓存中无维护者或社区成员回复（未获取到任何 review 意见）。无 NAK；也无对补丁方向、循环继续扫描的边界（如是否需要限制一次 pass 请求的 exit 数量/顺序、继续扫描是否会改变退出通知顺序）的讨论。潜在讨论点：继续扫描所有 runnable tasks/online CPUs 后，多个 scheduler 同时 exit 时的通知/清理顺序与 root scheduler 的稳定性；测试非确定性是否影响 CI 采用。

## 合入评估

*likelihood=medium*。问题与修复点清晰（两个提前 break 导致单次 watchdog pass 只处理一个 stalled scheduler），带 `Fixes:` 指向引入提交并附可运行 reproducer；但补丁刚发出，尚无 sched_ext 维护者（Tejun Heo、Andrea Righi 等）review，测试本身也非完全确定性。*blocking_issues*：① 缺 sched_ext 维护者技术 review；② selftest 非确定性需说明/改进或在 CI 中控制；③ 需确认继续扫描对多 scheduler 同时 exit 的顺序/通知无副作用。*next_action*：等待 Tejun/Andrea 等维护者 review；作者按反馈调整循环逻辑与 selftest 稳定性，必要时发 v2。

## 效果评估

补丁邮件未给出性能数字，仅给出复现 selftest 的定性结果：三个 child scheduler 各自 stall 后都应在同一/最终 pass 中检测到并以 `SCX_EXIT_ERROR_STALL` 退出、root 保持启用；未修复时独立 stalled scheduler 的检测与退出会被推迟到后续 watchdog pass。作者注明测试非完全确定性，未给出失败率/重复次数等量化数据。属作者主观/功能验证，未见第三方复现。

## 我可以参与的点

- **testing**：在多 CPU（至少 3 CPU）环境运行作者附带的 `sub_sched_stall_exit.c` selftest 多次，统计未修复/修复后的检测轮次与退出延迟，并尝试把非确定性复现整理成更稳定的回归测试。
- **review**：审阅 `check_rq_for_timeouts()` 与 `scx_watchdog_workfn()` 改动，确认继续扫描时对已请求 exit 的 scheduler/DSQ 状态访问安全，以及多 scheduler 同时 exit 时的顺序与 root scheduler 的行为。
- **discussion**：在列表确认是否应把该 selftest 纳入 `tools/testing/selftests/sched_ext/`，并讨论测试非确定性的处理方式。

## 参考链接

- 补丁（含 reproducer selftest）: https://lore.kernel.org/all/20261207124356.3756630-1-maghasi@disroot.org/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261207-017
date: '2026-12-07'
subject: "sched_ext: Fix watchdog not detecting all stalled sub-schedulers"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261207124356.3756630-1-maghasi@disroot.org>"
lore_url: "https://lore.kernel.org/all/20261207124356.3756630-1-maghasi@disroot.org/"
authors: [Masoud Aghasi]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261207124356.3756630-1-maghasi@disroot.org>"
    date: '2026-12-07'
    summary: "watchdog 发现第一个超时 runnable task 后继续扫描剩余 runnable tasks/online CPUs，使同一 pass 检测多个独立 stalled sub-scheduler；附 AI 辅助 selftest"
    review_outcome: "今日刚发出，暂无 review"
upstream_commit: null
fixes_commit: "2c91169377f4"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched_ext 维护者技术 review"
    - "selftest 非完全确定性，需说明或改进稳定性"
    - "需确认继续扫描对多 scheduler 同时 exit 顺序/通知无副作用"
  next_action: "等待 Tejun Heo/Andrea Righi 等维护者 review；作者按反馈调整并考虑发 v2"
contribution_opportunities:
  - kind: testing
    description: "多次运行 sub_sched_stall_exit selftest 统计检测轮次/退出延迟，并改进非确定性复现"
  - kind: review
    description: "审阅两个提前 break 的改动对已请求 exit 的 scheduler/DSQ 访问安全与 root scheduler 行为"
  - kind: discussion
    description: "讨论是否纳入 sched_ext selftests 及处理测试非确定性"
generated_at: "2026-12-07T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext]
---
