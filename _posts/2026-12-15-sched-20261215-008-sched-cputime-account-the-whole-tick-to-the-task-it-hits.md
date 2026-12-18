---
id: sched-20261215-008
date: '2026-12-15'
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
  summary: RFC 2 补丁：tick 记账改为整 tick 记到命中任务，只从 /proc/stat 扣 idle/irqtime overlap；patch
    1/2 account_task_tick_overlap；patch 2/2 细节未在本日缓存
  review_outcome: Stian 给 sparc64+x86 KVM Tested-by（比值 0.99-1.01）并指出注释、idle 判定、irqtime/PF_VCPU
    归属、重复任务半边、tick_delta 残留等问题 + 备选实现；12-15 作者称逐条处理，Stian 贴出 per-CPU cpustat_tick_skip
    备选 diff（0.96-1.01，KVM host 未测）；无维护者 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 cputime 维护者评审实现路线
  - Stian 的 5 点意见（陈旧注释、idle 判定、irqtime/vCPU 归属、重复任务半边、tick_delta 残留）待作者逐项答复
  - patch 2/2 细节不在本日缓存且未测试
  - 测试缺 arm64/powerpc/PREEMPT_RT/不同 HZ，KVM host guest time 未测
  - 两条实现路线（overlap 写回任务 vs kernel_cpustat 扣 skip）未裁决
  next_action: Keisuke 逐条回应 Stian 意见并评估备选实现、整理 RFC v2 并补测更多架构/HZ；维护者选定实现路线并评审
contribution_opportunities:
- kind: testing
  description: arm64/powerpc/PREEMPT_RT/不同 HZ 上复跑短突发 CPUCLOCK_PROF 与 /proc/stat 总和，补测
    KVM host/guest time
- kind: review
  description: 核对 Keisuke account_task_tick_overlap 与 Stian cpustat_tick_skip 两方案语义（idle/guest/play_idle_precise/tick之外为零）
- kind: review
  description: 检查 account_*_time 任务半边重复、irqtime 禁用后 tick_delta 残留与 changelog
- kind: discussion
  description: 请 cputime 维护者在两条实现路线间裁决，并推动补齐 patch 2/2 细节与测试
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261211-014
- sched-20261212-008
tags:
- cfs
- x86
title: 'sched/cputime: Account the whole tick to the task it hits'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-014-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261211-014</a>：Keisuke Nishimura（INRIA）发 RFC 系列（2 补丁，本日缓存收到 1/2）修 tick-based CPU 时间记账偏差：自 commit `96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")` 起，dyntick-idle 之后第一个 tick 会把它周期中已由 precise idle accounting 记账的部分从 tick idle 中剔除（对 `/proc/stat` 正确），但执行任务的记账路径也一并丢掉这部分时间，造成任务 CPU 时间系统性偏低，影响 ITIMER_PROF、RLIMIT_CPU、taskstats、BSD process accounting 等使用原始值的接口。patch 1/2 改为把整个 tick 周期记到被 tick 命中的任务上，只从 `/proc/stat` 的 CPU time 中剔掉 overlap（`kernel/sched/cputime.c` +46/−24，`account_task_tick_overlap()`）；QEMU/KVM（HZ=250、NO_HZ_IDLE、TICK_CPU_ACCOUNTING、IRQ_TIME_ACCOUNTING）上 stress-ng 短 burst 实测 BSD process accounting 任务 CPU 时间从 8.45s 恢复到 12.05s，与 cgroup v2 `cpu.stat` 的 12.11s 匹配，吞吐基本不变（22115 vs 21758 bogo ops）；patch 2/2 为 RFC，不在当日缓存中。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>：Stian Halseth 回帖给出 **sparc64（SPARC T4-1，HZ=100，NO_HZ_IDLE）与 x86 KVM guest（HZ=250，含/不含 IRQ_TIME_ACCOUNTING、paravirt steal、lockdep）的实测**：短突发任务的 `CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID` 比值从 0.53–0.94 提升到 0.99–1.01，guest 内 BSD accounting 也从 0.60–0.81 提升到 0.96–1.02，`/proc/stat` 总和与墙上时间误差 <0.1%，无 warning，并给 `Tested-by: Stian Halseth # sparc64, x86 KVM guest`；但同时指出若干代码问题（陈旧注释、`p == this_rq()->idle` 与 `is_idle_task()`/`play_idle_precise()` 判定、irqtime + vCPU 任务在 softirq tick 的 stime/utime/gtime 归属、重复 `account_*_time()` 任务半边、非 irqtime 路径还会取 `irqtime` 运行时禁用后的 `tick_delta` 残留），并给出一个「在 kernel_cpustat 更新处扣 overlap」的备选实现；作者尚未回复，patch 2/2 未被 Stian 测试。
- sched-20261215（今天）：**作者 Keisuke 回复感谢 Stian 的测试（包括 sparc 机器），并说明正在逐条处理其意见、也希望看到其备选实现**；**Stian Halseth 随即贴出完整的备选实现 diff**（基于 7.4-rc7，仅 `kernel/sched/cputime.c` +44/−17，供对比参考）：tick 把 overlap 放进 per-CPU 变量 `cpustat_tick_skip`，任务侧 account 函数不变，`task_group_account_field()` 与 `account_idle_time()` 把 overlap 排除出 `kernel_cpustat`（变量在 tick 之外为零，其它调用者看不到差异）；与 Keisuke 补丁的两点不同：idle task 与 `play_idle_precise()` 中的 kthread 重新拿到整个 tick（因为没有任何地方测试它们），steal 与 IRQ 时间仍在原处扣除。Stian 在 x86 guest（含 IRQ_TIME_ACCOUNTING 与 lockdep）复测：任务得到其 runtime 的 **0.96 到 1.01**；**未在 KVM host 上测试，因此 guest time 部分未验证**。本日无维护者 review、无 patch 2/2。

## 背景与问题

在采用 tick-based CPU 时间记账的 CPU 上，tick 会把整个周期记到它命中的任务上。自 commit `96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")` 之后，dyntick-idle 之后的第一个 tick 会把其周期中已由 dyntick-idle 期间 precise idle accounting 记过的部分剔除——这对 `/proc/stat` 的 CPU time 是必要的，但任务也因此丢了那部分时间。

这会引入「任务 CPU 时间偏少」的偏差：

- 仅有 tick sampling 时，任务与 idle 的采样误差可相互抵消；
- 剔除 precise idle time 后只去掉了一个方向的误差，导致任务时间系统性偏低。

多数接口（`/proc/<pid>/stat`、`getrusage()`、cgroup `cpu.stat`）会把任务 CPU 时间按 `sum_exec_runtime` 缩放，掩盖了偏差（用户态/内核态拆分除外）；但 ITIMER_PROF、RLIMIT_CPU、taskstats 和 BSD process accounting 使用原始值，偏差会直接可见。原邮件用三个时间轴示意（P1/P2/P3）说明仅 tick sampling 时误差可抵消，而 P3 在 dyntick-idle 后 precise idle 记了 A、随后任务运行 B，最终任务 cputime 只记 B，漏掉其应得的整个 tick 周期部分。该问题在短于 tick 周期的 CPU burst 负载上预期更明显。

Stian 的实测（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>）确认了短突发场景大量 tick 记账丢失或错误归属（SPARC T4-1 上比值从 0.94（0.5ms 突发）一路降到 0.53（9ms 突发）），并关注两个潜在回归：idle 时间是否被重复计入（`/proc/stat` 各字段总和与 wall time 一致）；irqtime（IRQ_TIME_ACCOUNTING）与 paravirt steal 路径下 overlap 的归属是否正确。今天 Stian 给出自己的备选实现并说明其与 Keisuke 版本的语义差异（idle task/`play_idle_precise()` kthread 重新拿整 tick；steal/IRQ 仍在原处扣除）与覆盖边界（KVM host 的 guest time 未测）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-014-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261211-014</a> 与 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>）

**Keisuke 的 patch 1/2 `sched/cputime: Account the whole tick to the task it hits`**（`kernel/sched/cputime.c`，+46/−24，`Fixes: 96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")`）：

- 把整个 tick 周期重新记给被 tick 命中的任务；
- 只从 `/proc/stat` 的 CPU time（而非任务时间）中剔除 precise idle overlap；
- 新增 `account_task_tick_overlap()`（注释「The overlap is left out only from the CPU time, not from the task.」），按 `user_tick`/`task_nice(p) > 0` 等路径把 overlap 加回 `p->utime`/`p->stime` 与 group 记账（idle task 直接返回；guest 等情况另行处理），同时 `irqtime_account_process_tick()` 不再把 `other`（`account_other_time()` 得到的 IRQ/steal/softirq 等）在任务记账中预先扣除；
- 局限（作者列出）：任务仍不会记入 tick 减掉的 IRQ 与 steal time（除已被 precise idle accounting 消耗的 overlap），与此前行为一致；patch 1/2 不依赖 patch 2/2。
- patch 2/2 为 RFC，正文未在缓存中获取到；Stian 未对其测试。

**Stian Halseth 今天给出的备选实现**（基于 7.4-rc7，`kernel/sched/cputime.c` +44/−17，作者自称「only for comparison. Take from it what you find useful」）：

```c
/*
 * Part of the current tick's period that the dyntick-idle accounting has
 * already accounted. The task still gets the whole tick. Only kernel_cpustat
 * leaves this part out.
 */
static DEFINE_PER_CPU(u64, cpustat_tick_skip);

static inline u64 cpustat_tick_cputime(u64 cputime)
{
	u64 skip = min(__this_cpu_read(cpustat_tick_skip), cputime);

	__this_cpu_sub(cpustat_tick_skip, skip);
	return cputime - skip;
}

/* Returns the time added to kernel_cpustat. */
static inline u64 task_group_account_field(struct task_struct *p, int index,
					   u64 tmp)
{
	u64 stat = cpustat_tick_cputime(tmp);

	__this_cpu_add(kernel_cpustat.cpustat[index], stat);
	cgroup_account_cputime_field(p, index, tmp);
	return stat;
}
```

- 思路：tick 把 overlap 放进 per-CPU `cpustat_tick_skip`；任务侧的 account 函数（`account_user_time()`/`account_guest_time()`/`account_system_index_time()` 等）保持不变、仍把整个 tick 记给任务；`task_group_account_field()` 与 `account_idle_time()` 在更新 `kernel_cpustat` 时把 overlap 扣掉；该变量在 tick 之外为零，因此其它调用者看不到差异。`account_guest_time()` 相应取得 `stat` 后再加 `kernel_cpustat`（diff 中同步修改）。
- 与 Keisuke 版本的差异（Stian 明确列出两点）：① idle task 与 `play_idle_precise()` 中的 kthread 重新拿到整个 tick（因为没有任何地方对它们做测试/排除）；② steal time 与 IRQ time 仍在原来的地方扣除，不像 Keisuke 版那样在 `irqtime_account_process_tick()` 中调整 `other` 的任务记账。
- 已知代价：Stian 此前指出该方案「数字相同但不更小，且 per-CPU 值是 hidden state」，不确定是否更好，仅在维护者需要对比时提供。

## 版本演进与当前进展

*current_version: v1（RFC，`<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>`，2 补丁；本日未发 v2）*。

- v1（RFC，2 补丁）：patch 1/2 `sched/cputime: Account the whole tick to the task it hits` 发出（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-014-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261211-014</a>）；patch 2/2 为 RFC，未在缓存中获取到。
- 2026-12-12：Stian Halseth 给完整测试数据与 `Tested-by`（sparc64 + x86 KVM guest）并提出 5 点代码意见与一个备选实现（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>）。
- **2026-12-15（今天）**：作者回复「Thank you for the testing (even on the sparc machine)!」并说「I am going through your comments now, and I'm also interested in seeing your alternative implementation.」；Stian 随即贴出完整的 per-CPU `cpustat_tick_skip` 备选实现 diff，并在 x86 guest（含 IRQ_TIME_ACCOUNTING 与 lockdep）复测得到 0.96–1.01，注明未在 KVM host 上测试、guest time 部分未验证。无维护者回复，无 v2。

## Maintainer 意见与讨论焦点

- **本日缓存无 cputime 子系统维护者回复**；当前讨论主要在作者 Keisuke Nishimura 与测试/评审者 Stian Halseth 之间。
- **Stian Halseth（测试者/评审者）**：
  - 此前（12-12）给 `Tested-by` 并指出 5 类问题：陈旧注释；`p == this_rq()->idle` 与 `is_idle_task()`（对 `play_idle_precise()` kthread 也为 true）判据不一致；irqtime 下 vCPU 任务在 softirq tick 的 stime/utime/gtime 归属；`account_*_time()` 任务半边重复；非 irqtime/steal 路径会取走 `irqtime` 运行时禁用后 `tick_delta` 残留（建议 changelog 写明）。
  - 今天给出备选实现并复述与 Keisuke 方案的语义差异，自评「数字相同但不更小且有 hidden state」，并明确 guest time 部分未验证；态度是提供对比参考而非主张替换。
- **Keisuke Nishimura（作者）**：确认正在逐条处理 Stian 的意见，并主动希望看到备选实现；尚未发布 v2 或回应每个具体问题。
- **争议与未解决点**：① 两条实现路线（Keisuke：整 tick 记任务 + `account_task_tick_overlap()` 把 overlap 加回任务；Stian：任务记账不变 + `kernel_cpustat` 更新时扣 skip）尚未由维护者选择；② idle/`play_idle_precise()` 判定语义未统一；③ irqtime/vCPU softirq tick 的 stime/utime/gtime 归属与 `tick_delta` 残留待 changelog/代码处理；④ patch 2/2 内容不在缓存、未被测试；⑤ 测试覆盖缺 arm64/powerpc/PREEMPT_RT/不同 HZ，KVM host/guest time 未测。

## 合入评估

*likelihood=medium*。问题真实且被两套环境（sparc64、x86 KVM guest）实测确认，patch 1/2 在 sparc64/x86 上已有 `Tested-by` 且数据一致；但系列仍是 RFC（2 补丁，patch 2/2 细节与测试缺失），没有 cputime 维护者对实现路线的评审，Stian 提出的 5 点以上代码问题都还未在代码中看到答复/修正，两条实现路线也需要维护者拍板。

*blocking_issues*：① 缺 cputime 维护者评审方向（整 tick 记任务 + overlap 归还是否成立、Stian 备选方案是否更好）；② Stian 的 5 点意见（陈旧注释、idle 判定、irqtime/vCPU 归属、重复任务半边、`tick_delta` 残留）待作者逐项答复/修改；③ patch 2/2 细节不在本日缓存且未测试；④ 测试集中在 sparc64 与 x86 KVM guest，缺 arm64/powerpc/PREEMPT_RT/不同 HZ，KVM host guest time 未测；⑤ irqtime 运行时禁用后 `tick_delta` 残留行为需 changelog 与边界确认；⑥ 两条实现路线未裁决。*next_action*：Keisuke 逐条回应 Stian 意见并评估/采纳其备选实现的哪些部分，整理 RFC v2（含 patch 2/2）并补测更多架构/HZ；维护者选定实现路线并评审。

## 效果评估

- Keisuke 原始数据（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-014-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261211-014</a>）：QEMU/KVM（HZ=250、NO_HZ_IDLE、TICK_CPU_ACCOUNTING、IRQ_TIME_ACCOUNTING）stress-ng 短 burst，BSD process accounting 任务 CPU 时间 **8.45s → 12.05s**，与 cgroup v2 `cpu.stat` 的 12.11s 匹配，吞吐 22115 vs 21758 bogo ops（基本不变）。
- Stian 对 Keisuke patch 1/2 的测试（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261212-008</a>）：SPARC T4-1（HZ=100、NO_HZ_IDLE）与 x86 KVM guest（HZ=250，含/不含 IRQ_TIME_ACCOUNTING、paravirt steal、lockdep）短突发 `CPUCLOCK_PROF` 与 `CLOCK_PROCESS_CPUTIME_ID` 比值 **0.53–0.94 → 0.99–1.01**；guest 内 BSD accounting **0.60–0.81 → 0.96–1.02**；`/proc/stat` 总和与 wall time 误差 **<0.1%**，无 warning。
- Stian 今天对其备选实现的测试：x86 guest（含 IRQ_TIME_ACCOUNTING 与 lockdep）任务得到 runtime 的 **0.96–1.01**；KVM host 未测、guest time 未验证。

## 我可以参与的点

- **testing**：在 arm64、powerpc、PREEMPT_RT、不同 HZ（100/250/1000）上复跑短突发 CPUCLOCK_PROF 与 `/proc/stat` 总和测试，并补测 KVM host/guest time 路径（Stian 明言未测）。
- **review**：核对两种实现的关键语义——Keisuke 版 `account_task_tick_overlap()` 对 idle task、guest、`task_nice(p) > 0` 与 irqtime `other` 的处理；Stian 版 `cpustat_tick_skip` 在 tick 之外是否为 0、嵌套/中断路径与 `account_idle_time()` 扣减是否一一对应、`play_idle_precise()` kthread 重拿整 tick 是否可接受。
- **review**：检查 `account_user_time()`/`account_guest_time()`/`account_system_index_time()` 的任务半边重复能否收敛为公共 helper，以及 `irqtime` 运行时禁用后 `tick_delta` 残留的处理与 changelog 说明。
- **discussion**：在列表请 cputime 维护者明确倾向于「overlap 写回任务」还是「kernel_cpustat 扣 skip」两条路线，并推动把 patch 2/2 的细节/测试补齐。

## 参考链接

- patch 1/2 线程原帖: https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/
- Stian 12-12 的测试与 review: https://lore.kernel.org/all/d373aedf05fecd2148a1d0905509b0b51bdf402c.camel@itx.no/
- Stian 今天贴出的备选实现: https://lore.kernel.org/all/d7da7ae209dfbf88b3519756e9a53ef02d8367df.camel@itx.no/
- tip-bot commit / stable backport: 未获取到
