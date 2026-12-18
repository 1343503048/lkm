---
id: sched-20261126-028
date: '2026-11-26'
subject: 'sched: Move CPUHP_AP_SCHED_STARTING to post stop_machine()'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261125222230.22508-1-frederic@kernel.org>
lore_url: https://lore.kernel.org/all/20261125222230.22508-4-frederic@kernel.org/
authors:
- Frederic Weisbecker
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261125222230.22508-4-frederic@kernel.org>
  date: '2026-11-26'
  summary: CPUHP_AP_SCHED_STARTING teardown 回调从 stop_machine 主阶段移到 post function（IRQ
    禁、其它 CPU 已可退出）
  review_outcome: 带 Michael Kelley Tested-by；当日无 review 讨论
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需整套 47 补丁 CPU hotplug 重构系列的评审
  - 今日无维护者表态/ack
  next_action: hotplug 维护者评审整套系列；确认 03/47 是否可独立先行
contribution_opportunities:
- kind: review
  description: 审阅 post stop_machine 阶段 dl server/hrtimer/calc_load/update_max_interval
    的并发安全性论证
- kind: testing
  description: 在 RT/isolated/nohz_full 机器上做 CPU 热插拔压力测试
- kind: discussion
  description: 讨论 stop machine post function 机制的通用性
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-020
tags:
- nohz
- topology
- dl_server
title: 'sched: Move CPUHP_AP_SCHED_STARTING to post stop_machine()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-020-sched-move-cpuhp-ap-sched-starting-to-post-stop-machine.html">sched-20261106-020</a>：Frederic Weisbecker 的 CPU hotplug 重构系列（47 补丁）中的 03/47——把 `CPUHP_AP_SCHED_STARTING` 这个 teardown 回调从「stop_machine 主阶段」挪到新引入的「stop machine post function」（IRQ 仍禁、但其它 CPU 已可退出 stop_machine），目的是从全局 stop_machine 平滑过渡到更细粒度的 teardown 同步；改动仅在 `kernel/cpu.c`（`take_cpu_down`/`take_cpu_down_post` 的目标状态调整），作者逐条论证了调度 teardown 回调在 post 阶段、其它 CPU 并发时依然安全。
- sched-20261126（今天）：该系列（仍为 47 补丁）再次出现在邮件列表，**03/47 内容与 11-06 相同**——`take_cpu_down()` 的 target 从 `CPUHP_AP_CACHECTRL_STARTING` 提到 `CPUHP_AP_SCHED_STARTING`，`take_cpu_down_post()` 的 `WARN_ON` 断言同步改为 `st->state != CPUHP_AP_SCHED_STARTING`；同批还可见 05/47（`cpuidle: Move CPUHP_AP_CPU_PM_STARTING post stop_machine()`，本日不作为调度内容单列）。两处补丁均带 `Tested-by: Michael Kelley`。当日无 review 讨论。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-020-sched-move-cpuhp-ap-sched-starting-to-post-stop-machine.html">sched-20261106-020</a>）CPU 下线阶段，`CPUHP_TEARDOWN_CPU` 到 `CPUHP_AP_OFFLINE` 之间 `stop_machine` 会停住系统里所有 CPU 执行 teardown 回调，这与正在运行的 RT 任务、isolated 任务「混不好」。作者的方向是从全局 stop_machine 过渡到「teardown 回调与其它 CPU 之间更细粒度的同步」——为此引入一个 post function：在主 stop_machine 之后、IRQ 仍禁用的状态下执行，而此时其它 CPU 已可退出 stop_machine。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-020-sched-move-cpuhp-ap-sched-starting-to-post-stop-machine.html">sched-20261106-020</a>）在 `kernel/cpu.c` 中：

- `take_cpu_down()` 的 `target = max((int)st->target, CPUHP_AP_CACHECTRL_STARTING)` 改为 `CPUHP_AP_SCHED_STARTING`；
- `take_cpu_down_post()` 的 `WARN_ON(st->state != CPUHP_AP_CACHECTRL_STARTING)` 改为 `WARN_ON(st->state != CPUHP_AP_SCHED_STARTING)`（并删去多余空行）。

作者逐条论证调度 teardown 回调在 post 阶段、其它 CPU 并发时安全：nohz_full 远程 tick 可安全关闭；离线时更新 RQ clock 没问题；CPU 已视为 offline、不会再有任务远程入队；dl server 停止用 rq 锁同步（`hrtimer_try_to_cancel()` 即便变 racy 也会 early return）；`calc_load_migrate()` 只是把本地负载并进全局；`update_max_interval()` 只依赖在线 CPU 数（该阶段稳定）；`hrtick_clear()` 处理纯本地 timer；`sched_core_cpu_dying()` 无竞态。

今日无代码变化；同样收录了 05/47（cpuidle 的 `CPUHP_AP_CPU_PM_STARTING` 移到 post stop_machine，理由是该 teardown 只碰本地数据与本地 power device 并持其 power lock），两者都带 `Tested-by: Michael Kelley`。

## 版本演进与当前进展

*current_version: v1（2026-11-05/11-06 系列，`<20261105163045.38862-4-frederic@kernel.org>`；今日重发版本为 `<20261125222230.22508-4-frederic@kernel.org>`，03/47）*。

- 11-06：03/47 首次分析（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-020-sched-move-cpuhp-ap-sched-starting-to-post-stop-machine.html">sched-20261106-020</a>）。
- 11-26（今天）：同系列（47 补丁）以新 Message-ID 重发，03/47 内容一致并带 `Tested-by`；无 review 讨论。

## Maintainer 意见与讨论焦点

- 今日无维护者/评审者回帖；无 NAK。
- 作者在 cover/补丁中自述的论证点（见技术方案）是当前主要讨论内容；`Tested-by: Michael Kelley` 表明有测试者验证（含 05/47 的 cpuidle 对应修改）。注意力需放在 post 阶段并发安全性（尤其 dl server、hrtimer 取消 racy 的边界）。

## 合入评估

*likelihood=medium*。补丁小且有逐条安全性论证与 `Tested-by`，但它是 47 补丁 CPU hotplug 重构系列的一部分，其合入取决于整套（尤其新 stop machine post function 机制）被 hotplug 维护者接受；今日无新 review。

*blocking_issues*：① 需整套 47 补丁的系列评审（尤其 post stop_machine 通用机制）；② 今日无维护者表态/ack。

*next_action*：hotplug/RCU 等维护者评审整套系列；如需拆分，确认 03/47 是否可独立先行。

## 效果评估

- 无性能数据；作者给出的是一致性/并发安全性论证（逐条列出各 teardown 回调为何可安全地在 post 阶段运行），并有 `Tested-by: Michael Kelley`。

## 我可以参与的点

- **review**：审阅 post stop_machine 阶段运行各调度 teardown 回调的安全性论证，特别关注 dl server、hrtimer 取消（racy 时 early return 的前提）、`calc_load_migrate()` 与 `update_max_interval()` 在并发 CPU 下的取值稳定性。
- **testing**：在带 RT/isolated 任务（尤其 nohz_full/isolcpus）的机器上做 CPU 热插拔压力测试，验证迁移到 post 阶段后无任务丢失、无 tick 残留、无警告。
- **discussion**：讨论新 stop machine post function 机制（IRQ 仍禁但其它 CPU 已恢复）的通用性与是否需要额外同步原语。

## 参考链接

- 今日 03/47: https://lore.kernel.org/all/20261125222230.22508-4-frederic@kernel.org/
- 今日 05/47（同批 cpuidle）: https://lore.kernel.org/all/20261125222230.22508-6-frederic@kernel.org/
- 今日系列 root: https://lore.kernel.org/all/20261125222230.22508-1-frederic@kernel.org/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-020-sched-move-cpuhp-ap-sched-starting-to-post-stop-machine.html">sched-20261106-020</a>
