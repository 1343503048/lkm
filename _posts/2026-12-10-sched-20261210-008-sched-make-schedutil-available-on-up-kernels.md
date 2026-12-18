---
id: sched-20261210-008
date: '2026-12-10'
subject: 'sched: Make schedutil available on UP kernels'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261129201053.80590-1-christian.loehle@arm.com>
lore_url: https://lore.kernel.org/all/20261210112251.143643-1-christian.loehle@arm.com/
authors:
- Christian Loehle
maintainers_involved:
- Vincent Guittot
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: <20261129201053.80590-1-christian.loehle@arm.com>
  date: '2026-11-30'
  summary: 删除 schedutil Kconfig 的 depends on SMP，ARM UP 保持 performance 默认但允许 UP 构建/选择
    schedutil
  review_outcome: K Prateek 给 R-b+T-b；Vincent Acked-by；Zhongqiu 提 UP 上 avg_rt/avg_dl
    不衰减疑问；12-03 Peter 给草案，Vincent/Prateek 倾向改触发 softirq，Peter 等 v2
- version: v2
  msgid: <20261210112251.143643-1-christian.loehle@arm.com>
  date: '2026-12-10'
  summary: 2 补丁：patch 1 在 sched_balance_trigger() 对 NULL-domain active CPU 按 LOAD_AVG_PERIOD
    设 next_balance 并触发 SCHED_SOFTIRQ；patch 2 移除 schedutil Kconfig 的 depends on SMP
  review_outcome: Kayra Cizmeci 对 patch 1 给 Reviewed-by；作者说明周期 softirq 开销与 HAVE_SCHED_AVG_IRQ
    未纳入；无维护者新回复
upstream_commit: null
fixes_commit: cac5cefbade9
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 Peter Zijlstra / Vincent Guittot 对 v2 的明确确认
  - 缺 cpufreq 维护者 Rafael/Viresh 对 Kconfig 部分的 review/收取
  - 周期 SCHED_SOFTIRQ（约 32ms）开销未量化，HZ_PERIODIC 无 has_blocked_load 门控需定夺
  - HAVE_SCHED_AVG_IRQ 是否同步放开 UP 未决
  next_action: 作者收集 v2 反馈并补 UP 频率/开销数据；Rafael/Viresh 评审收取 patch 2；等待 sched 维护者确认
contribution_opportunities:
- kind: testing
  description: 在 UP 内核启用 schedutil 跑 RT/DL/CFS/空闲负载，测频率曲线与每 32ms SCHED_SOFTIRQ 开销（HZ_PERIODIC
    与 NO_HZ_IDLE）
- kind: review
  description: 核对 sched_balance_trigger 的 NULL-domain next_balance 与 domain 热插拔/非
    NULL 路径交互，及 LOAD_AVG_PERIOD 取整边界
- kind: discussion
  description: 讨论是否放开 UP 的 HAVE_SCHED_AVG_IRQ 以及用 has_blocked_load 减少无谓 softirq
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 5
related_articles:
- sched-20261130-003
- sched-20261203-006
tags:
- cpufreq
- cfs
title: 'sched: Make schedutil available on UP kernels'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>：Christian Loehle 的单补丁放宽 `CPU_FREQ_GOV_SCHEDUTIL` 与 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 的 `depends on SMP`，使 `CONFIG_SMP=n` 内核也能编译、选择并把 schedutil 作为默认 governor（ARM UP 仍默认 performance，仅 SMP 上自动选 schedutil）。背景是 `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 已在 UP 上启用 PELT 记账，但 schedutil 的 Kconfig 限制未同步移除。补丁获 K Prateek Nayak `Reviewed-by` + `Tested-by`、Vincent Guittot `Acked-by` 并 CC 了 Rafael/Viresh；Zhongqiu Han 提出一个待讨论问题：单 CPU 上 `rq->sd` 为 NULL，blocked load 更新不运行，`rq->avg_rt/avg_dl` 要等下一个 RT/DL 任务才衰减，是否会让频率卡在高位。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>：**Peter Zijlstra 参与讨论并催 v2**。争论点在 UP（`rq->sd == NULL`）下 `sched_balance_trigger()` 的 blocked load 更新：Peter 前一日给出的补丁草案在 `on_null_domain(rq) || !cpu_active()` 分支中直接调用 `sched_balance_update_blocked_averages()`；**Vincent Guittot 认为应直接触发 softirq**（「Why not simply trigger the softirq ? We already have the periodic update filtering in place」），K Prateek Nayak 回复「Ack! That should work too. I was overthinking this.」；Peter 最终回复「I'll await v2 of this?」。本日无新版本发出。
- sched-20261210（今天）：**v2（2 补丁）发出**，主题改为「sched: Make schedutil available on UP kernels」：patch 1 `sched/fair: Update blocked PELT on CPUs without balance domains` 按 Vincent 建议在 `sched_balance_trigger()` 中对 NULL domain 的 active CPU 按 `LOAD_AVG_PERIOD`（约 32ms，按 tick 取整）设置 `rq->next_balance` 并触发 `SCHED_SOFTIRQ`（`Fixes: cac5cefbade9`，`Suggested-by: Vincent Guittot`）；patch 2 `cpufreq: schedutil: Allow use on UP kernels` 移除两处 `depends on SMP` 并把 ARM 默认 governor 条件改为 `(ARM64 || ARM) && SMP`。**Kayra Cizmeci 对 patch 1 给 `Reviewed-by`**，认可 next_balance 在 NULL domain 下确实不会正常更新，认为方向合理；Christian 附注 `HAVE_SCHED_AVG_IRQ` 在 UP 技术上也可开但认为 academic、未纳入。cover 说明代价：ticking CPU 无 sched_domain 时每约 32ms 加一次 `SCHED_SOFTIRQ`，即使不用 schedutil 或 blocked load 已衰减；`HZ_PERIODIC` 不维护 `rq->has_blocked_load` 以门控该更新。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）schedutil 原先在调度器不向 UP 提供 utilization 数据时被 Kconfig 限制为仅 SMP 可用。commit `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 使 PELT 记账在 UP 上运行，schedutil 已有可用利用率数据，但 `drivers/cpufreq/Kconfig` 中两处 `depends on SMP` 与 ARM 的默认 governor 选择仍保留：

- `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `CPU_FREQ_GOV_SCHEDUTIL` 都 `depends on SMP`；
- `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 未按 SMP 条件化。

这导致 UP 内核既编不出 schedutil，也不能将其设为默认 governor；单核嵌入式/UP 场景正是作者想覆盖的对象。

前日 Zhongqiu Han 指出的遗留问题：UP 单 CPU 上 `rq->sd == NULL`，blocked load 更新（依赖负载均衡路径）不运行，`rq->avg_rt/avg_dl` 直到有 RT/DL 任务运行才衰减，可能导致频率卡在高位。`sched_balance_trigger()` 在 `on_null_domain(rq)` 时直接返回，不 raise `SCHED_SOFTIRQ`；`sched_balance_domains()` 也因无 domain 不能推进 `rq->next_balance`。<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a> 的讨论已把方案定到「触发 softirq」路线，v2 按此实现。v2 也指出 `HZ_PERIODIC` 内核不维护 `rq->has_blocked_load`，因此需要独立的 `next_balance` 定时来节流。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a> / <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）v1 单补丁（`drivers/cpufreq/Kconfig`，+1/-3）：删两处 `depends on SMP`，ARM 默认 governor 条件化 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if (ARM64 || ARM) && SMP`，保留 ARM UP 的 performance 默认。Peter 的草案是 `if (rq->has_blocked_load) sched_balance_update_blocked_averages(cpu_of(rq));`；Vincent 主张「Why not simply trigger the softirq ? We already have the periodic update filtering in place」，K Prateek 同意。

**v2（今天，2 补丁 +11/−9）**：

- **patch 1/2 `sched/fair: Update blocked PELT on CPUs without balance domains`**（`kernel/sched/fair.c`，+10/−6）：

  ```c
  void sched_balance_trigger(struct rq *rq)
  {
  -	if (unlikely(on_null_domain(rq) || !cpu_active(cpu_of(rq))))
  +	if (unlikely(!cpu_active(cpu_of(rq))))
  		return;
  +
  +	if (unlikely(on_null_domain(rq))) {
  +		if (time_after_eq(jiffies, rq->next_balance)) {
  +			rq->next_balance = jiffies + msecs_to_jiffies(LOAD_AVG_PERIOD);
  +			raise_softirq(SCHED_SOFTIRQ);
  +		}
  +		return;
  +	}
  ```

  目的：让 `sched_balance_softirq()` 在通常的 rq lock 下更新 blocked PELT 平均值；通过设置 `rq->next_balance` 避免每 tick 都 raise softirq，也覆盖不维护 `rq->has_blocked_load` 的 `HZ_PERIODIC` 内核。`Fixes: cac5cefbade9 ("sched/smp: Make SMP unconditional")`，`Suggested-by: Vincent Guittot`。作者在 cover 明确代价：对没有 sched domain 的 ticking CPU，即使 schedutil 未使用或 blocked load 已衰减，也会约每 32ms（取整到 tick）多一次 `SCHED_SOFTIRQ`。
- **patch 2/2 `cpufreq: schedutil: Allow use on UP kernels`**（`drivers/cpufreq/Kconfig`，+1/−3）：从 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `CPU_FREQ_GOV_SCHEDUTIL` 删除 `depends on SMP`；`default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if (ARM64 || ARM)` 改为 `if (ARM64 || ARM) && SMP`，保留 ARM UP 默认 performance，同时允许 UP 显式选择 schedutil。`X86_INTEL_PSTATE || X86_AMD_PSTATE` 的原默认条件已带 `&& SMP` 不变。
- **附注**：Christian 在 cover 后补一句「Technically there is also HAVE_SCHED_AVG_IRQ for UP. I've left it out as I guess it's a bit academic, but there isn't any blocker either.」说明未同步放开 `HAVE_SCHED_AVG_IRQ` 的 UP 支持，但认为无阻塞。

## 版本演进与当前进展

*current_version: v2（2026-12-10，`<20261210112251.143643-1-christian.loehle@arm.com>`，2 补丁）*。

- 2026-11-30：v1 发出（`<20261129201053.80590-1-christian.loehle@arm.com>`，单补丁 Kconfig）；K Prateek R-b+T-b、Vincent Acked-by 并 CC Rafael/Viresh；Zhongqiu 提出 UP blocked load/`avg_rt/avg_dl` 不衰减问题（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）。
- 2026-12-03：Peter 给草案 diff 并接受 Vincent 的 softirq 简化方向，回复「I'll await v2 of this?」（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）。
- **2026-12-10（今天）**：v2 2 补丁发出（主题改为 `sched: Make schedutil available on UP kernels`），落实 softirq 路线并保持 Kconfig 改动；Kayra Cizmeci 对 patch 1 给 `Reviewed-by`；Christian 附注 `HAVE_SCHED_AVG_IRQ`。无 v3。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v1 `Acked-by`；12-03 明确主张用触发 softirq 替代直接调用 `sched_balance_update_blocked_averages()`，并作为 v2 patch 1 的 `Suggested-by`；今日缓存未见对 v2 的新回复。
- **Peter Zijlstra（sched 维护者）**：12-03 给草案并回复「I'll await v2 of this?」；v2 已按他等待的方向发出，今日缓存未见其确认。
- **K Prateek Nayak（reviewer/tester）**：v1 `Reviewed-by`/`Tested-by`；12-03 认同 Vincent 的 softirq 路线（「I was overthinking this.」）；今日缓存未见新回复。
- **Kayra Cizmeci（reviewer）**：今天对 patch 1 给 `Reviewed-by`，并指出「This tag covers the UP part of the fix. But on SMP it was wrong even before this, no?」——认同 NULL domain 下 `next_balance` 正常不会更新，认为「makes sense to me」。
- **Rafael / Viresh（cpufreq 维护者）**：已在 v1 被 CC，今日缓存仍未见 reply；无 NAK。
- **Zhongqiu Han（reviewer）**：前日提出 UP 上 `avg_rt/avg_dl` 不衰减/频率卡高问题，v2 通过周期 softirq 更新 blocked PELT 直接回应其问题；本日缓存未见其确认是否完全解决。
- 未决点：v2 的周期 `SCHED_SOFTIRQ` 开销（每约 32ms）是否可接受、`HAVE_SCHED_AVG_IRQ` 是否也应放开、cpufreq Kconfig 部分的维护者收取；无技术性反对。

## 合入评估

*likelihood=medium*。技术方向在 12-03 已由 Vincent 与 Peter 收敛到触发 softirq，v2 按此实现并获 Kayra `Reviewed-by`，原 Kconfig 补丁已获 K Prateek R-b/T-b 与 Vincent Ack；主要剩余是 cpufreq 维护者（Rafael/Viresh）对 Kconfig 部分的收取、sched 维护者对 v2 的确认，以及作者自述的周期 softirq 开销与 `HAVE_SCHED_AVG_IRQ` 范围取舍。

*blocking_issues*：
- 缺 Peter Zijlstra / Vincent Guittot 对 v2 的明确确认（虽方向由二人提出/同意）；
- 缺 cpufreq 维护者 Rafael/Viresh 对 Kconfig 改动的 review/收取；
- 周期 `SCHED_SOFTIRQ`（约每 32ms，即使不用 schedutil/blocked load 已衰减）的开销未有量化数据；
- `HZ_PERIODIC` 下以 `next_balance` 定时替代 `has_blocked_load` 门控是否可接受需维护者定夺。

*next_action*：作者收集 v2 反馈（尤其是 Peter/Vincent 对 softirq 开销与 next_balance 方案的意见），补充 UP 频率曲线/功耗数据；Rafael/Viresh 评审收取 patch 2。

## 效果评估

功能/正确性修复，本日无性能或功耗数据。v1 有 K Prateek 在 UP 服务器上「schedutil running with all its glory」的 `Tested-by`（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）；Zhongqiu 的担心为代码路径分析（`rq->sd == NULL` 时 blocked load 更新不执行、`avg_rt/avg_dl` 仅在有 RT/DL 任务运行时衰减），未见实测频率曲线。v2 cover 给出定性开销说明：ticking CPUs without sched domain 约每 32ms（按 tick 取整）增加一次 `SCHED_SOFTIRQ`，即使不使用 schedutil 或 blocked load 已衰减，`HZ_PERIODIC` 不维护 `rq->has_blocked_load` 无法门控；未给出 CPU 占用百分比。

## 我可以参与的点

- **testing**：在 UP 内核启用 schedutil 跑 RT/DL 与纯 CFS/空闲负载，测量频率随时间曲线与每约 32ms `SCHED_SOFTIRQ` 的实际 CPU 开销（尤其 `HZ_PERIODIC` 与 `NO_HZ_IDLE` 配置），验证 Zhongqiu 的「频率卡高」是否被 v2 修复，把数据回帖。
- **review**：核对 `sched_balance_trigger()` 对 `on_null_domain` 的 `next_balance` 定时与 `sched_balance_domains()` 在非 NULL domain 路径是否互不干扰（例如 domain 从无到有/热插拔、`rq->next_balance` 被共享），以及 `LOAD_AVG_PERIOD` 32ms 在低 HZ 内核取整到 tick 的边界。
- **discussion**：在列表上讨论是否应同时放开 UP 的 `HAVE_SCHED_AVG_IRQ`，以及是否值得用 `rq->has_blocked_load` 在非 `HZ_PERIODIC` 内核上减少无谓 softirq。

## 参考链接

- v2 cover（今天）: https://lore.kernel.org/all/20261210112251.143643-1-christian.loehle@arm.com/
- v2 patch 1/2: https://lore.kernel.org/all/20261210112251.143643-2-christian.loehle@arm.com/
- v2 patch 2/2: https://lore.kernel.org/all/20261210112251.143643-3-christian.loehle@arm.com/
- Christian 补充 HAVE_SCHED_AVG_IRQ 说明: https://lore.kernel.org/all/ee83c27d-5ce9-4afc-9592-92412131a913@arm.com/
- Kayra Cizmeci Reviewed-by patch 1: https://lore.kernel.org/all/axqddIjTGs99yfIw@scheduler.schedules/
- v1 补丁（历史）: https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/
- Vincent Guittot Acked-by（历史）: https://lore.kernel.org/all/CAKfTPtDLD9EpwKWATHKGk4Uh_Ag7q7o_U8JAcdsvS+Cy_EmiBg@mail.gmail.com/
- Zhongqiu Han 问题（历史）: https://lore.kernel.org/all/80895dfb-a8d0-4ac5-af0d-8641ff8d3a93@oss.qualcomm.com/
- Peter Zijlstra 12-03 回复（历史）: https://lore.kernel.org/all/20261203152649.GE677025@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
