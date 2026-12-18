---
id: sched-20261208-009
date: '2026-12-08'
subject: 'sched_ext: Fix watchdog not detecting all stalled sub-schedulers'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261207124356.3756630-1-maghasi@disroot.org>
lore_url: https://lore.kernel.org/all/20261207124356.3756630-1-maghasi@disroot.org/
authors:
- Masoud Aghasi
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261207124356.3756630-1-maghasi@disroot.org>
  date: '2026-12-07'
  summary: watchdog 发现第一个超时 runnable task 后继续扫描剩余 runnable tasks/online CPUs，使同一 pass
    检测多个独立 stalled sub-scheduler；附 AI 辅助 selftest
  review_outcome: 12-07 无 review；12-08 Tejun 质疑一次触发多个检测的必要性与机器开销，作者以错误路径范围、lockup
    handler 盲区与 31 child 约 8 分钟延迟回应并提出 aborting 跳过/dump 限制等折中
upstream_commit: null
fixes_commit: 2c91169377f4
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Tejun 对一次 pass 触发多个 exit 的疑虑未消除，需实测数据或采用折中限制
  - selftest 非完全确定性，需说明或改进稳定性
  - 多 scheduler 同时 exit 的顺序/通知与 scx_dump_state() 开销需确认
  - 无 v2
  next_action: 作者补实测延迟/开销数据并按 Tejun 意见修订（如跳过 aborting、root abort 即停、单 pass 上限、dump_all_tasks=false）发
    v2
contribution_opportunities:
- kind: testing
  description: 多 CPU/多 child 同时 stall 场景精确测量检测延迟与 scx_dump_state 开销，并对比各折中方案
- kind: review
  description: 审继续扫描对已请求 exit 的 scheduler/DSQ 访问安全与多 scheduler 通知/清理顺序
- kind: discussion
  description: 设计确定性回归测试并推动 selftest 是否纳入 sched_ext selftests
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261207-017
tags:
- sched_ext
title: 'sched_ext: Fix watchdog not detecting all stalled sub-schedulers'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-017-sched-ext-fix-watchdog-not-detecting-all-stalled-sub-schedul.html">sched-20261207-017</a>：Masoud Aghasi 发出针对 `sched_ext/for-7.4-fixes` 的单补丁：stall watchdog 在找到第一个超时的 runnable task 后就停止扫描——`check_rq_for_timeouts()` 提前 break 出 runnable-list 遍历，`scx_watchdog_workfn()` 随后也 break 出 online-CPU 遍历，导致一次 watchdog pass 无法同时检测多个 stalled scheduler；在 sub-scheduler 层级中，一个 scheduler 的 stall task 会延迟其他独立 stalled scheduler 的检测与退出。补丁在请求 scheduler exit 后继续扫描剩余 runnable tasks 与 online CPUs。带 `Fixes: 2c91169377f4 ("sched_ext: Blame the DSQ's owning scheduler for a runnable stall")` 与 AI 辅助的 selftest（三个 CID-form child scheduler 各自 stall 并以 `SCX_EXIT_ERROR_STALL` 退出、root 保持启用）。补丁当日刚发出，缓存中无任何 review 回复。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-009-sched-ext-fix-watchdog-not-detecting-all-stalled-sub-schedul.html">sched-20261208-009</a>（今天）：**Tejun Heo 提出置疑**——认为 watchdog 不应一次触发多次：「A sched that's missed in one pass gets caught by a later one, and if things get bad enough in the meantime, the lockup handlers kick in anyway. We also don't want to overwhelm the machine with these detections.」并问「Is there a practical case where this makes an impactful difference?」。**作者 Masoud Aghasi 详细回应**：① 改动只影响已经检测到 buggy scheduler 后的错误路径，正常路径无影响，额外开销只在 stalled scheduler 处理时发生，换来更早检测与处理；② sched_ext lockup handler 主要针对 CPU livelock，但若 CPU 上有 runnable task 而 child scheduler 从不 dispatch，CPU 仍可执行其它任务（含 idle loop、处理中断），lockup detector 不会帮忙，这正是 runnable-task watchdog 要覆盖的情形；③ 举例 32-CPU 系统上 1 root + 31 child scheduler，默认 30s watchdog timeout 与 15s 间隔，若所有 child 同时 stall 且每 pass 只处理一个，最后一个 child 可能约 8 分钟才被发现（30s 到首次检测 + 最多 30 个 15s 间隔），并称已测试观察到预期延迟；④ 同意一次触发多个 exit 会增加 `scx_dump_state()` 开销，提出可考虑：跳过已在 aborting 的 scheduler、当 root 开始 abort 时停止扫描、限制单 pass 处理的 stalled scheduler 数量、child scheduler stall 退出用 `dump_all_tasks=false`（root 错误保留全系统 dump）、让 `scx_dump_state()` CPU-aware 只收集相关 CPU 状态；对常见配置（root + 0/1/2 child）跳过 aborting 与 root abort 即停即可限制额外工作。作者最后问 Tejun 的看法；本日无维护者进一步回复、无 v2。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-017-sched-ext-fix-watchdog-not-detecting-all-stalled-sub-schedul.html">sched-20261207-017</a>）sched_ext 的 stall watchdog 会在一次 pass 中找到第一个 timed-out runnable task 后提前退出：`check_rq_for_timeouts()` 在 runnable-list 遍历中 break，`scx_watchdog_workfn()` 在 online-CPU 遍历中 break。因此在 sub-scheduler 层级（root scheduler 下挂多个 child scheduler）中，一个属于某 scheduler 的 stalled task 会阻止同一次 pass 继续检查其他 CPU/runnable tasks，使其他独立 stalled scheduler 的检测与退出被推迟到后续 watchdog pass；问题由 `Fixes: 2c91169377f4 ("sched_ext: Blame the DSQ's owning scheduler for a runnable stall")` 引入。

今天讨论的核心是「一次 pass 检测多个 stalled scheduler 是否值得」：Tejun 担心同时多次触发造成机器过载、认为延迟到后续 pass 或依靠 lockup handler 已足够；作者从错误路径范围、lockup handler 覆盖盲区与多 child 同时 stall 的延迟上界（约 8 分钟）说明影响，并提出按 aborting 状态/数量上限/dump 范围降低开销的折中思路。

## 技术方案

单补丁（`sched_ext` watchdog 路径）：在发现超时 runnable task 并请求对应 scheduler exit 后，不再 break，而是继续扫描剩余 runnable tasks 与 online CPUs，使同一 watchdog pass 可以检测多个独立 stalled 的 scheduler。

作者给出一个 AI 辅助编写的复现 selftest（`sub_sched_stall_exit.c`）：使用 CID-form root scheduler 与三个 CID-form child scheduler；root 把 CPU 1 委托给第一个 child scheduler，把 CPU 2 委托给另外两个 child scheduler；每个 child 有各自 cgroup 与 CPU 上的 userspace worker task；worker 初始阻塞在 pipe 上，允许 userspace 先配置 cgroup 并把它们切到 `SCHED_EXT` 再释放；每个 child 的 enqueue callback 故意不 dispatch 其 worker，使 child scheduler 的 runnable-task watchdog 检测到 stall；测试验证三个 child scheduler 最终都以 `SCX_EXIT_ERROR_STALL` 退出，同时 root scheduler 保持 enabled。作者注明测试不完全确定性（worker 顺序释放、enqueue callback 与 runnable 时间戳不一定同时发生、watchdog 与 teardown 异步，时序随系统负载变化）。

**今天作者提出的降开销备选**（尚未形成代码/v2）：跳过已经在 aborting 的 scheduler，并在 root scheduler 开始 abort 时停止扫描；为单次 watchdog pass 能处理的 stalled scheduler 数量设上限（若需要）；child scheduler stall exit 使用 `dump_all_tasks=false`，仅 root 错误和其它错误保留当前全系统 dump；进一步可把 `scx_dump_state()` 做成 CPU-aware，使 child scheduler 的 dump 只采集与该 scheduler 相关的 CPU 状态而非所有 possible CPUs。作者认为对更常见配置（root 无 child 或仅 1–2 个 child），「跳过 aborting + root abort 即停」已足以限制额外工作。

## 版本演进与当前进展

*current_version: v1（2026-12-07，`<20261207124356.3756630-1-maghasi@disroot.org>`，单补丁）*。

- 2026-12-07：v1 发出，带 `Fixes:` 标签与复现 selftest；当日无 review（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-017-sched-ext-fix-watchdog-not-detecting-all-stalled-sub-schedul.html">sched-20261207-017</a>）。
- **2026-12-08（今天）**：Tejun Heo 质疑同时触发多个检测的必要性并要求给出有实际影响的场景；作者逐条回应（仅错误路径、lockup handler 无法覆盖 runnable 任务不被 dispatch 的 stall、31 child 同时 stall 可延迟约 8 分钟、并提出 aborting 跳过/数量上限/dump 范围等折中）；尚无 v2，也无 Tejun 对答复的再回复。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：对「一次 pass 触发多个 exit」持疑虑——「I'm not sure the watchdog should trigger multiple times at once. A sched that's missed in one pass gets caught by a later one, and if things get bad enough in the meantime, the lockup handlers kick in anyway. We also don't want to overwhelm the machine with these detections.」；要求作者说明「Is there a practical case where this makes an impactful difference?」。
- **Masoud Aghasi（作者）**：主张改动只影响错误路径且正常路径不受影响；sub-scheduler 常共享同一实现故同时 stall 概率不低；lockup handler 只恢复 CPU livelock，CPU 仍有 runnable 任务不被 dispatch 时不会触发，需要 runnable-task watchdog；给出 32-CPU/31 child、30s timeout、15s interval 下最后 child 可被延迟约 8 分钟的计算与已观察到的测试现象；对开销问题同意并给出跳过 aborting、root abort 即停、限制单 pass 数量、`dump_all_tasks=false`、CPU-aware dump 等可接受折中。
- **社区/其他维护者**：本日缓存未见回复；无 NAK。
- 未决焦点：Tejun 是否接受「继续扫描」的主方案或要求加入上述限制/改用更保守策略；selftest 的非确定性如何改造成稳定测试；一次 pass 多个 exit 时的通知/清理顺序与机器负载影响。

## 合入评估

*likelihood=medium*。问题与修复点清晰（两个提前 break 导致单 pass 只处理一个 stalled scheduler），作者今天对维护者关于「实际影响」的追问给出了场景分析（31 child 同时 stall 约 8 分钟延迟）与开销缓解方案；但 Tejun 明确表达「not sure the watchdog should trigger multiple times at once」并强调不想让检测压垮机器，尚未认可至少一次触发多个 exit，也未见其他维护者支持，且 selftest 非确定性未解决。*blocking_issues*：① Tejun 对一次 pass 触发多个 exit 的疑虑未消除，需作者用实测数据证明影响或采纳其折中（跳过 aborting/root abort 即停/限制数量/dump 限制）；② selftest 非确定性需说明或改进；③ 需确认继续扫描对多 scheduler 同时 exit 的顺序/通知与 `scx_dump_state()` 开销无副作用；④ 无 v2。*next_action*：作者补充实测延迟/开销数据并按 Tejun 意见修订（可先提出 aborting 跳过与单 pass 上限的 v2），等待 Tejun/Andrea 等维护者确认。

## 效果评估

补丁邮件未给出性能数字，仅给出复现 selftest 的定性结果：三个 child scheduler 各自 stall 后都应在同一/最终 pass 中检测到并以 `SCX_EXIT_ERROR_STALL` 退出、root 保持启用；作者注明测试非完全确定性，未给失败率/重复次数等量化数据。今天作者给出的是计算/测试观察：32-CPU 系统中 1 root + 31 child、默认 30s timeout 与 15s interval 下，若每 pass 只处理一个，最后一个 child 可能约 8 分钟才被检测（30s + 最多 30×15s），他称「I tested this scenario and observed the expected delay」，但未提供完整计时数据；同时承认多次 exit 会增加 `scx_dump_state()` 开销，未量化。属作者主观/功能验证，未见第三方复现。

## 我可以参与的点

- **testing**：在多 CPU（至少 32 CPU 或可构造多 child）环境复跑 `sub_sched_stall_exit.c` 及「1 root + 多 child 同时 stall」场景，精确测量当前 v1/修订版下各 child 的检测时间与 `scx_dump_state()` 开销，为 Tejun 关心的「是否有实际影响」提供可比较数据。
- **testing**：对比「继续扫描」与作者建议的「跳过 aborting + root abort 即停 + `dump_all_tasks=false` / 单 pass 数量上限」在 1–2 child 常见配置与 31 child 极端配置下的延迟与机器负载。
- **review**：审阅继续扫描改动对已请求 exit 的 scheduler/DSQ 状态访问安全性，以及多 scheduler 同时 exit 的通知与清理顺序、root scheduler 稳定性。
- **discussion**：在列表上帮助设计稳定的自动化回归测试（确定化各 child 的 stall 时序）并推动是否把 `sub_sched_stall_exit` 纳入 `tools/testing/selftests/sched_ext/`。

## 参考链接

- 补丁（含 reproducer selftest）: https://lore.kernel.org/all/20261207124356.3756630-1-maghasi@disroot.org/
- Tejun Heo 置疑（今天）: https://lore.kernel.org/all/90637c4072ae2acea9574e77aaaf8256@kernel.org/
- Masoud Aghasi 回复（今天）: https://lore.kernel.org/all/338ae81b-49ab-4f30-81a1-5b753c24923c@disroot.org/
- tip-bot commit / stable backport: 未获取到
