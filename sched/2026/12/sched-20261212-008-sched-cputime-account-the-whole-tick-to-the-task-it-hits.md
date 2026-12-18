# sched/cputime: Account the whole tick to the task it hits

## TL;DR

Keisuke Nishimura 的 RFC 2 补丁系列（patch 1/2 `sched/cputime: Account the whole tick to the task it hits`）试图把 tick 记账改为「整个 tick 都记到被 tick 命中的任务上」，同时避免 idle/irqtime overlap 被重复计入。今日 Stian Halseth 回帖给出 **sparc64（SPARC T4-1，HZ=100，NO_HZ_IDLE）与 x86 KVM guest（HZ=250，含/不含 IRQ_TIME_ACCOUNTING、paravirt steal、lockdep）的实测**：短突发任务的 `CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID` 比值从 0.53–0.94 提升到 0.99–1.01，guest 内 BSD accounting 也从 0.60–0.81 提升到 0.96–1.02，`/proc/stat` 总和与墙上时间误差 <0.1%，无 warning，并给 `Tested-by: Stian Halseth # sparc64, x86 KVM guest`；但他同时指出若干代码问题（陈旧注释、`p == this_rq()->idle` 与 `is_idle_task()`/`play_idle_precise()` 判定、irqtime + vCPU 任务在 softirq tick 的 stime/utime/gtime 归属、重复 `account_user_time()`/`account_guest_time()`/`account_system_index_time()` 的任务半边、非 irqtime 路径还会取 `irqtime` 运行时禁用后的 `tick_delta` 残留），并给出一个「反向实现」备选（保持整 tick 记账、在 `kernel_cpustat` 更新处扣 overlap，用 per-CPU 临时值），自认数字相同但不更小且有 hidden state。作者尚未回复，patch 2/2 未被 Stian 测试。

## 背景与问题

内核的 tick 记账（`account_process_tick()` 等路径）原本按 tick 命中时的上下文把时间拆成 user/system/guest/idle 等字段记到不同账户；对运行时间短、频繁睡眠的任务，`CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID`/ITIMER_PROF/BSD accounting 之间的结果偏差明显：Stian 的复现（pin 一个任务做短突发并随机睡眠）在 7.3.8 上 SPARC T4-1 测到比值从 0.94（0.5 ms 突发）一路降到 0.53（9 ms 突发），说明短突发场景有大量 tick 记账丢失或错误归属。Keisuke 的 RFC 补丁 1/2 以「把整个 tick 记到它命中的任务」为目标重新整理 tick 记账；补丁 2/2 的主题未在今日缓存中，未能获取。

Stian 的测试同时关注两个潜在回归：① idle 时间是否被重复计入（`/proc/stat` 各字段总和应与 wall time 一致）；② irqtime（IRQ_TIME_ACCOUNTING）与 paravirt steal time 路径下 overlap 的归属是否正确。核心矛盾在于：若把整个 tick 直接记给任务，irqtime/guest 的 overlap 部分需要在 `kernel_cpustat` 更新时扣除，否则会出现重复记账或把 softirq/guest 时间错记到任务 utime/stime。

## 技术方案

今日缓存只有 Stian 的评审回帖（原文 `Re: [RFC PATCH 1/2] ...`，引用 Keisuke 的 patch msgid），patch diff 未在今日缓存，以下为回帖中确认/指出的补丁内容：

- **patch 1/2 `sched/cputime: Account the whole tick to the task it hits`**：改为把整个 tick 记到被命中的任务；回帖指出「The comment above this function still describes the steps that move out of it here.」说明有若干记账步骤从原函数移出但注释未更新。
- **idle 判定**：tick 的剩余部分使用 `p == this_rq()->idle`，此处与 `irqtime_account_process_tick()` 均如此；Stian 指出 `is_idle_task()` 对 `play_idle_precise()` 中的 kthread 也为 true，建议统一使用同一判据（并询问「Can this use the same test?」）。
- **guest/irqtime 归属**：新函数重复了 `account_user_time()`、`account_guest_time()`、`account_system_index_time()` 的任务半边；Stian 指出 `irqtime_account_process_tick()` 只检查 `PF_VCPU`，在 irqtime 下，vCPU 任务上 softirq 中的 tick 会把 overlap 放进 stime、其余放进 utime 和 gtime。
- **非 irqtime/steal 路径**：没有 irqtime 时原路径走 `steal_account_process_time()`；补丁后还会把 `irqtime` 在运行时被禁用后 `irqtime->tick_delta` 的剩余值一并取走——Stian 认为行为可接受、但建议在 changelog 写明。
- **Stian 提出的备选实现**：反过来「像以前一样记整个 tick，在 `kernel_cpustat` 更新处（`task_group_account_field()` 与 `account_idle_time()`）把 overlap 扣掉」，用一个 per-CPU 值在 tick 前设置、tick 后清零；Stian 实现后发现测试得到相同数字，但代码没有更小且 per-CPU 值是 hidden state，他不确定是否更好，愿意在维护者需要对比时发出。

## 版本演进与当前进展

*current_version: v1（RFC 2 补丁之 1/2，patch msgid `<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>`）*。

- 2026-12-11：Keisuke Nishimura 发出 RFC PATCH 1/2（原始 patch 邮件不在今日缓存，msgid 来自 Stian 回复的 In-Reply-To）。
- **2026-12-12（今天）**：Stian Halseth 回帖《Re: [RFC PATCH 1/2] sched/cputime: Account the whole tick to the task it hits》，先对 Keisuke 指出的遗漏表示「You're right, I missed that. I only looked at /proc/stat. Thanks for finding it.」，随后给出 v1 的独立测试结果、`Tested-by: Stian Halseth # sparc64, x86 KVM guest`、一组代码 review 意见与备选实现思路，并明言「I have not tested 2/2」。本日无作者回复、无 v2。

## Maintainer 意见与讨论焦点

本日缓存中没有 sched 维护者（Ingo/Peter 等）的评审；重点是 reviewer/tester Stian Halseth 的意见：

- **功能验证**：在 7.3.8 上单独应用 patch 1 可行（有 offset）；SPARC T4-1 sparc64、HZ=100、NO_HZ_IDLE、tick accounting；x86 KVM guest、HZ=250、含/不含 `IRQ_TIME_ACCOUNTING`、paravirt steal time、lockdep，均无 warning。
- **记账正确性**：`/proc/stat` 各字段总和在 T4 每次运行中与 wall time 误差 <0.1%，也覆盖他此前用于 `96a494c9cfd8` 的两个测试，说明 idle time 没有被重复计算；但 guest 内 BSD accounting 对 0.5–5 ms 突发从 0.60–0.81 升到 0.96–1.02，说明短突发记账确有显著改善。
- **代码问题/未决点**：① 函数上方注释仍描述已移出的步骤，需更新；② 剩余 tick 用 `p == this_rq()->idle`，与 `irqtime_account_process_tick()` 保持一致，但 `is_idle_task()` 也会对 `play_idle_precise()` 的 kthread 为真，是否应改用同一判定；③ `irqtime_account_process_tick()` 只测 `PF_VCPU`，irqtime 下 vCPU 任务在 softirq 中被 tick 时 overlap 归 stime、其余归 utime/gtime，需确认是否符合预期；④ 重复了三处 `account_*_time()` 的任务半边代码，是否有更简洁的组织方式；⑤ 无 irqtime 路径现在也会吃掉 irqtime 运行时禁用后的 `tick_delta` 残留，建议写进 changelog；⑥ 备选实现（整 tick 记账 + 在 `kernel_cpustat` 更新处扣 overlap，per-CPU 临时值）测试结果相同但未更小、含 hidden state，供维护者比较。
- 没有 NAK；作者 Keisuke 需要回应这些 review 点，patch 2/2 尚未被测试。

## 合入评估

*likelihood=medium*。问题真实、收益有独立实测（短突发 `CPUCLOCK_PROF` 比值从低至 0.53 恢复到 ~1.00，guest BSD accounting 0.60–0.81→0.96–1.02，`/proc/stat` 不重复计 idle），且 Stian 给了 `Tested-by` 覆盖 sparc64 与 x86 KVM；但系列仍为 RFC：只有 patch 1/2 被测试、patch 2/2 未测，作者尚未回应 Stian 提出的注释/重复代码/idle 判定/irqtime 归属/`tick_delta` 残留等意见，且无任何 sched 维护者表态。*blocking_issues*：① 需 sched/cputime 维护者评审方向与备选实现取舍；② Stian 提出的 5 个代码问题需作者答复/修改；③ patch 2/2 未测试、细节未在缓存；④ 测试集中在 7.3.8、SPARC T4-1 与 x86 KVM，缺更多架构（arm64/powerpc）、PREEMPT_RT 与高频 HZ 数据；⑤ `tick_delta` 运行时禁用路径需 changelog 说明与边界确认。*next_action*：Keisuke 回应 Stian 的 review（更新注释、统一 idle 判据、处理 irqtime/PF_VCPU 与 `tick_delta`、决定是否采纳备选实现）并整理 RFC v2，补测 patch 2/2；等待维护者评审。

## 效果评估

Stian Halseth 在 7.3.8 上单独测试 patch 1/2（SPARC T4-1 sparc64，HZ=100，NO_HZ_IDLE，tick accounting；x86 KVM guest，HZ=250，with/without IRQ_TIME_ACCOUNTING，paravirt steal time，lockdep）。测试 pin 一个任务做随机睡眠间隔的短突发，比较进程 `CPUCLOCK_PROF` 时钟与 `CLOCK_PROCESS_CPUTIME_ID`，T4 每次 30 秒、两轮：

| 突发长度 | 7.3.8 | patched |
|---|---|---|
| 0.5 ms | 0.94 | 1.00 |
| 2 ms | 0.90 | 1.00 |
| 5 ms | 0.66 | 1.01 |
| 9 ms | 0.53 | 1.01 |
| 15 ms | 0.67 | 1.00 |
| 25 ms | 0.80 | 0.99 |

- `ITIMER_PROF` 得到相同比值。
- KVM guest 内 0.5–5 ms 突发的 BSD accounting 比值从 **0.60–0.81 提升到 0.96–1.02**。
- idle time 未被重复计算：T4 每次运行 `/proc/stat` 所有字段之和与 wall time 误差 **<0.1%**；无 warnings。
- 测试者标记 `Tested-by: Stian Halseth <stian@itx.no> # sparc64, x86 KVM guest`；**2/2 未测试**。补丁作者未给出其自身 benchmark 或其它数字（patch 正文不在今日缓存）。

## 我可以参与的点

- **testing**：在 arm64、powerpc 与 PREEMPT_RT、不同 HZ（100/250/1000）上复跑 Stian 的短突发测试（`CPUCLOCK_PROF` vs `CLOCK_PROCESS_CPUTIME_ID`、ITIMER_PROF、BSD accounting），并测试 `IRQ_TIME_ACCOUNTING` 关闭/开启、paravirt steal、`nohz_full` 场景，把比值与 `/proc/stat` 总和误差回帖。
- **review**：核对补丁对 `p == this_rq()->idle` vs `is_idle_task()`（含 `play_idle_precise()` kthread）的选择是否会漏记/重记 idle，以及在 `irqtime_account_process_tick()` 只测 `PF_VCPU` 的条件下 vCPU 任务的 softirq tick 归属（stime vs utime/gtime）是否符合 `account_system_time()` 语义。
- **review**：评估 Stian 的备选方案（整 tick 记账 + `task_group_account_field()`/`account_idle_time()` 扣 overlap + per-CPU 临时值）与当前方案的可读性/并发安全（per-CPU hidden state 在迁移、中断嵌套、PREEMPT_RT 下是否可靠）。
- **discussion**：在列表建议如何减少 `account_user_time()`/`account_guest_time()`/`account_system_index_time()` 任务半边代码重复，并确认 `irqtime` 运行时禁用后 `tick_delta` 残留的行为是否需写入 changelog/是否应清零。

## 参考链接

- Stian Halseth 评审与测试（今天）: https://lore.kernel.org/all/d373aedf05fecd2148a1d0905509b0b51bdf402c.camel@itx.no/
- 被回复的 RFC PATCH 1/2（msgid 来自 In-Reply-To，原文不在今日缓存）: https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/
- RFC PATCH 2/2: 未获取到
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261212-008
date: '2026-12-12'
subject: "sched/cputime: Account the whole tick to the task it hits"
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: "<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>"
    date: null
    summary: "RFC 2 补丁：tick 记账改为整 tick 记到命中任务，避免 idle/irqtime overlap 重复；patch 2/2 细节未在今日缓存"
    review_outcome: "Stian Halseth 实测 CPUCLOCK_PROF 比值全面恢复到 ~1.00（sparc64 + x86 KVM）并给 Tested-by，但指出注释、idle 判定、irqtime/PF_VCPU 归属、代码重复、tick_delta 残留等问题，提出备选实现；patch 2/2 未测"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "需 sched/cputime 维护者评审方向与备选实现"
    - "Stian 提出的注释/idle 判定/irqtime 归属/重复代码/tick_delta 残留等 5 点待作者答复修改"
    - "patch 2/2 未测试且细节未在缓存"
    - "测试集中在 7.3.8 sparc64 与 x86 KVM，缺 arm64/powerpc/PREEMPT_RT/其他 HZ"
    - "irqtime 运行时禁用后 tick_delta 残留行为需 changelog 与边界确认"
  next_action: "Keisuke 回应 Stian review 并整理 RFC v2、补测 2/2；等待 cputime 维护者评审"
contribution_opportunities:
  - kind: testing
    description: "在 arm64/powerpc/PREEMPT_RT/不同 HZ 上复跑短突发 CPUCLOCK_PROF 与 /proc/stat 测试"
  - kind: review
    description: "核对 p==this_rq()->idle vs is_idle_task（play_idle_precise）以及 irqtime 下 vCPU 任务 softirq tick 归属语义"
  - kind: review
    description: "评估整 tick 记账 + kernel_cpustat 扣 overlap 的 per-CPU 备选方案的并发/可读性"
  - kind: discussion
    description: "建议减少 account_*_time() 任务半边重复并确认 tick_delta 残留处理"
generated_at: "2026-12-12T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, x86]
---
