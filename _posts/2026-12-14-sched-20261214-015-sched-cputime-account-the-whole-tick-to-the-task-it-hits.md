---
id: sched-20261214-015
date: '2026-12-14'
subject: 'sched/cputime: Account the whole tick to the task it hits'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>
  date: '2026-12-11'
  summary: RFC 2 补丁系列 patch 1/2：整个 tick 记到被命中的任务，需处理 idle/irqtime overlap；patch 2/2
    内容未获取到
  review_outcome: 12-12 Stian Halseth 实测 sparc64/x86 KVM 比值 0.53-0.94→0.99-1.01、BSD
    0.60-0.81→0.96-1.02 并给 Tested-by，指出 idle 判定/overlap 归属/注释/残留 tick_delta 等问题并提出反向实现备选；12-14
    作者称逐条处理、对备选感兴趣，计划拆分 1/2 与 2/2 发送
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需按 Stian 意见修 idle 判定统一、irqtime/vCPU overlap 归属、注释与 changelog 说明
  - 需在作者整 tick 方案与 Stian 反向实现间做选择/对比
  - 无 sched/cputime/timekeeping 维护者 review
  - patch 2/2 内容与状态未获取到、未测试
  next_action: 作者修订 patch 1/2（可能先于 2/2 单独发送），补充两方案对比并回应 Stian，争取维护者反馈
contribution_opportunities:
- kind: testing
  description: 在 arm64/x86 裸机/HZ 100-1000/IRQ_TIME_ACCOUNTING y/n/PREEMPT_RT/steal
    复测短突发比值与 /proc/stat 守恒，对比两方案
- kind: review
  description: 审修订后 idle 判定与 irqtime/vCPU softirq tick 的 stime/utime/gtime overlap
    归属是否正确
- kind: review
  description: 核对非 irqtime 路径 irqtime->tick_delta 残留处理与记账函数重复代码收敛
- kind: discussion
  description: 请维护者对整 tick vs 反向扣 overlap 两方案表态，推动 patch 2/2 说明与测试
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261212-008
tags:
- cfs
- x86
title: 'sched/cputime: Account the whole tick to the task it hits'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>：Keisuke Nishimura 的 RFC 2 补丁系列（patch 1/2 `sched/cputime: Account the whole tick to the task it hits`）试图把 tick 记账改为「整个 tick 都记到被 tick 命中的任务上」，同时避免 idle/irqtime overlap 被重复计入。今日 Stian Halseth 回帖给出 **sparc64（SPARC T4-1，HZ=100，NO_HZ_IDLE）与 x86 KVM guest（HZ=250，含/不含 IRQ_TIME_ACCOUNTING、paravirt steal、lockdep）的实测**：短突发任务的 `CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID` 比值从 0.53–0.94 提升到 0.99–1.01，guest 内 BSD accounting 也从 0.60–0.81 提升到 0.96–1.02，`/proc/stat` 总和与墙上时间误差 <0.1%，无 warning，并给 `Tested-by: Stian Halseth # sparc64, x86 KVM guest`；但他同时指出若干代码问题（陈旧注释、`p == this_rq()->idle` 与 `is_idle_task()`/`play_idle_precise()` 判定、irqtime + vCPU 任务在 softirq tick 的 stime/utime/gtime 归属、重复 `account_user_time()`/`account_guest_time()`/`account_system_index_time()` 的任务半边、非 irqtime 路径还会取 `irqtime` 运行时禁用后的 `tick_delta` 残留），并给出一个「反向实现」备选（保持整 tick 记账、在 `kernel_cpustat` 更新处扣 overlap，用 per-CPU 临时值），自认数字相同但不更小且有 hidden state。作者尚未回复，patch 2/2 未被 Stian 测试。
- sched-20261214（今天）：**作者 Keisuke Nishimura 回复 Stian**——表示正在逐条阅读其意见，并对 Stian 提出的备选（反向）实现很感兴趣（「I'm also interested in seeing your alternative implementation」）；修订完成后，下一版可能会与 2/2 分开单独发送（「Once revised, I will probably send the next version separately from 2/2.」）。本日无新版本、无 patch 2/2 进展。

## 背景与问题

内核的 tick 记账（`account_process_tick()` 等路径）原本按 tick 命中时的上下文把时间拆成 user/system/guest/idle 等字段记到不同账户；对运行时间短、频繁睡眠的任务，`CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID`/ITIMER_PROF/BSD accounting 之间的结果偏差明显：Stian 的复现（pin 一个任务做短突发并随机睡眠）在 7.3.8 上 SPARC T4-1 测到比值从 0.94（0.5 ms 突发）一路降到 0.53（9 ms 突发），说明短突发场景有大量 tick 记账丢失或错误归属。Keisuke 的 RFC 补丁 1/2 以「把整个 tick 记到它命中的任务」为目标重新整理 tick 记账；补丁 2/2 的主题未在缓存中，未获取到。

Stian 的测试同时关注两个潜在回归：① idle 时间是否被重复计入（`/proc/stat` 各字段总和应与 wall time 一致）；② irqtime（IRQ_TIME_ACCOUNTING）与 paravirt steal time 路径下 overlap 的归属是否正确。核心矛盾在于：若把整个 tick 直接记给任务，irqtime/guest 的 overlap 部分需要在 `kernel_cpustat` 更新时扣除，否则会出现重复记账或把 softirq/guest 时间错记到任务 utime/stime。

今天的更新是作者确认收到并接受这些评审方向（将逐条处理、并对反向实现备选感兴趣），但尚未提交修订版；因此「整 tick 记账」与「stime/utime/gtime overlap 如何归属」「idle 判定统一」的设计仍未定稿。

## 技术方案

12-12 缓存只有 Stian 的评审回帖（原文 `Re: [RFC PATCH 1/2] ...`，引用 Keisuke 的 patch msgid），patch diff 未在 12-12 缓存，以下为回帖中确认/指出的补丁内容：

- **patch 1/2 `sched/cputime: Account the whole tick to the task it hits`**：改为把整个 tick 记到被命中的任务；回帖指出「The comment above this function still describes the steps that move out of it here.」说明有若干记账步骤从原函数移出但注释未更新。
- **idle 判定**：tick 的剩余部分使用 `p == this_rq()->idle`，此处与 `irqtime_account_process_tick()` 均如此；Stian 指出 `is_idle_task()` 对 `play_idle_precise()` 中的 kthread 也为 true，建议统一使用同一判据（并询问「Can this use the same test?」）。
- **guest/irqtime 归属**：新函数重复了 `account_user_time()`、`account_guest_time()`、`account_system_index_time()` 的任务半边；Stian 指出 `irqtime_account_process_tick()` 只检查 `PF_VCPU`，在 irqtime 下，vCPU 任务上 softirq 中的 tick 会把 overlap 放进 stime、其余放进 utime 和 gtime。
- **非 irqtime/steal 路径**：没有 irqtime 时原路径走 `steal_account_process_time()`；补丁后还会把 `irqtime` 在运行时被禁用后 `irqtime->tick_delta` 的剩余值一并取走——Stian 认为行为可接受、但建议在 changelog 写明。
- **Stian 提出的备选实现**：反过来「像以前一样记整个 tick，在 `kernel_cpustat` 更新处（`task_group_account_field()` 与 `account_idle_time()`）把 overlap 扣掉」，用一个 per-CPU 值在 tick 前设置、tick 后清零；Stian 实现后发现测试得到相同数字，但代码没有更小且 per-CPU 值是 hidden state，他不确定是否更好，愿意在维护者需要对比时发出。

**今天作者回复后的方向**：Keisuke 表示会逐条过这些意见，并有意看 Stian 的反向实现；下一版 patch 1/2 计划与 2/2 拆开发送。目前尚未给出修订后的实现细节或是否改用 Stian 方案。

## 版本演进与当前进展

*current_version: v1（RFC，2026-12-11 左右发出，`<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>`；patch 2/2 未获取到）*。

- v1 RFC（2026-12-11 时间段）：patch 1/2《Account the whole tick to the task it hits》与 patch 2/2 发出；12-12 Stian Halseth 给出 sparc64/x86 实测与多项代码意见（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>）。
- **2026-12-14（今天）**：Keisuke 回复 Stian，确认正在逐条处理其意见、对反向实现备选感兴趣，并计划修订后将 patch 1/2 与 2/2 分开发送；无新版本。

## Maintainer 意见与讨论焦点

- **Stian Halseth（测试者/评审者）**：12-12 给出实测 `Tested-by: Stian Halseth # sparc64, x86 KVM guest`，同时指出 5 类代码问题（陈旧注释；`p == this_rq()->idle` vs `is_idle_task()`/`play_idle_precise()` 的判定不一致；irqtime + vCPU softirq tick 的 stime/utime/gtime 归属；任务半边记账函数重复；非 irqtime 路径取走 `irqtime->tick_delta` 残留需写入 changelog），并给出「在 `kernel_cpustat` 更新处扣 overlap」的反向实现备选（自认数字相同但代码不更小且有 per-CPU hidden state）。今日缓存无 Stian 新回复。
- **Keisuke Nishimura（作者）**：今天回复 Stian，表示正在逐条过意见、对 Stian 的备选实现很感兴趣，修订后会把下一版与 2/2 分开单独发送；尚未明确是否采纳备选方案。非维护者。
- **维护者（sched/cputime、timekeeping 相关）**：本日缓存无维护者发言；此前亦无维护者 review 记录。
- 无 NAK；未决焦点是方案方向：继续「整 tick 记给任务 + 自行扣除 overlap」还是改用 Stian 的「整 tick + 在 `kernel_cpustat` 扣 overlap」；以及 idle 判定统一、注释/changelog 更新、2/2 是否保留。

## 合入评估

*likelihood=medium*（或偏低）。系列仍为 RFC v1：有 Stian 的跨架构（sparc64、x86 KVM）实测支持（比值 0.53–0.94→0.99–1.01、BSD accounting 0.60–0.81→0.96–1.02、`/proc/stat` 与 wall time 误差 <0.1%、无 warning），说明问题真实、方向收益明确；但尚无维护者（Ingo/Peter/Frederic 等）review，Stian 指出的 5 类实现问题（尤其 irqtime/vCPU overlap 归属与 idle 判定）尚未修订，且存在一个与作者方案并行的备选实现，需要先定方案方向。作者今天刚表示要逐条处理并可能拆开 1/2 与 2/2 发送，短期不会合入。*blocking_issues*：① 需按 Stian 意见修实现问题（idle 判定统一、overlap 归属、陈旧注释、changelog 说明 `tick_delta` 残留）；② 需在作者方案与 Stian 反向实现间做选择/对比；③ 无 sched/cputime 或维护者 review；④ patch 2/2 内容与状态未获取到、Stian 未测试。*next_action*：作者修订 patch 1/2（可能先于 2/2 单独发送），补充对比两方案的说明并回应 Stian 意见，争取维护者对方案的反馈。

## 效果评估

12-12 的实测（今日无新增）：Stian Halseth 在 sparc64（SPARC T4-1，HZ=100，NO_HZ_IDLE）与 x86 KVM guest（HZ=250，含/不含 IRQ_TIME_ACCOUNTING、paravirt steal、lockdep）上测得——短突发任务 `CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID` 比值从基线 0.53–0.94 提升到 0.99–1.01；guest 内 BSD accounting 从 0.60–0.81 提升到 0.96–1.02；`/proc/stat` 各字段总和与墙上时间误差 <0.1%；无 warning。Stian 称其备选实现测得相同数字但代码不更小。作者未提供其它基准；今日无新增数据。

## 我可以参与的点

- **testing**：在更多架构/配置（arm64、x86 裸机、HZ=100/250/1000、IRQ_TIME_ACCOUNTING=y/n、PREEMPT_RT、paravirt steal）复跑短突发任务的 `CPUCLOCK_PROF`/`CLOCK_PROCESS_CPUTIME_ID` 比值与 `/proc/stat` 守恒测试，对比作者方案与 Stian 备选实现的数字。
- **review**：审阅修订后的 patch 1/2 中 idle 判定是否统一（`p == this_rq()->idle` vs `is_idle_task()`/`play_idle_precise()`），以及 irqtime/vCPU softirq tick 的 stime/utime/gtime overlap 归属是否正确、不重复记账。
- **review**：核对非 irqtime 路径对 `irqtime->tick_delta` 残留的处理是否符合预期（Stian 认为可接受但需 changelog 记录），并检查任务半边记账函数的重复代码能否收敛复用。
- **discussion**：在列表请维护者（sched/cputime、timekeeping）对「整 tick 记给任务」vs「反向在 kernel_cpustat 扣 overlap」两种方案给出偏好，并推动 patch 2/2 的说明与测试。

## 参考链接

- Keisuke 回复 Stian（今天）: https://lore.kernel.org/all/8a2a5d9d-c929-46cd-bc0e-5896cb7954f0@inria.fr/
- Stian Halseth 的评审回帖（12-12）: https://lore.kernel.org/all/d373aedf05fecd2148a1d0905509b0b51bdf402c.camel@itx.no/
- RFC patch 1/2（被回复）: https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/
- patch 2/2: 未获取到
- tip-bot commit / stable backport: 未获取到
