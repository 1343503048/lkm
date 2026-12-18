---
id: sched-20261203-006
date: '2026-12-03'
subject: 'cpufreq: schedutil: Allow use on UP kernels'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261129201053.80590-1-christian.loehle@arm.com>
lore_url: https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/
authors:
- Christian Loehle
maintainers_involved:
- Vincent Guittot
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261129201053.80590-1-christian.loehle@arm.com>
  date: '2026-11-30'
  summary: 删除 schedutil Kconfig 的 depends on SMP，ARM UP 保持 performance 默认但允许 UP 构建/选择
    schedutil
  review_outcome: K Prateek 给 R-b+T-b；Vincent Acked-by；Zhongqiu 提 UP 上 avg_rt/avg_dl
    不衰减疑问；12-03 Peter 给草案，Vincent/Prateek 倾向改为触发 softirq，Peter 等 v2
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 v2：UP 上 blocked load 更新改为触发 softirq 的方案待定稿
  - Rafael/Viresh 对 cpufreq Kconfig 部分的 review/收取未获取到
  - avg_rt/avg_dl 不衰减/频率卡高是否被 softirq 路线完全解决待确认
  next_action: 作者（或 Vincent/Prateek）发包含 softirq 触发方案的 v2；补 UP 频率曲线数据；Rafael/Viresh
    与 Vincent 评审收取
contribution_opportunities:
- kind: testing
  description: UP 内核启用 schedutil 跑 RT/DL 与 CFS 负载，记录频率曲线验证 softirq 方案是否解决卡高
- kind: review
  description: 核对触发 softirq 的过滤条件、UP/NO_HZ 路径与与 periodic update 的重复开销
- kind: review
  description: 核对各架构组合下 Kconfig 默认 governor 选择矩阵，确保 ARM UP 仍默认 performance
generated_at: '2026-12-03T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261130-003
tags:
- cpufreq
- cfs
title: 'cpufreq: schedutil: Allow use on UP kernels'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>：Christian Loehle 的单补丁放宽 `CPU_FREQ_GOV_SCHEDUTIL` 与 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 的 `depends on SMP`，使 `CONFIG_SMP=n` 内核也能编译、选择并把 schedutil 作为默认 governor（ARM UP 仍默认 performance，仅 SMP 上自动选 schedutil）。背景是 `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 已在 UP 上启用 PELT 记账，但 schedutil 的 Kconfig 限制未同步移除。补丁获 K Prateek Nayak `Reviewed-by` + `Tested-by`、Vincent Guittot `Acked-by` 并 CC 了 Rafael/Viresh；Zhongqiu Han 提出一个待讨论问题：单 CPU 上 `rq->sd` 为 NULL，blocked load 更新不运行，`rq->avg_rt/avg_dl` 要等下一个 RT/DL 任务才衰减，是否会让频率卡在高位。
- sched-20261203（今天）：**Peter Zijlstra 参与讨论并催 v2**。争论点在 UP（`rq->sd == NULL`）下 `sched_balance_trigger()` 的 blocked load 更新：Peter 前一日给出的补丁草案在 `on_null_domain(rq) || !cpu_active()` 分支中直接调用 `sched_balance_update_blocked_averages()`；**Vincent Guittot 认为应直接触发 softirq**（「Why not simply trigger the softirq ? We already have the periodic update filtering in place」），K Prateek Nayak 回复「Ack! That should work too. I was overthinking this.」；Peter 最终回复「I'll await v2 of this?」。本日无新版本发出，等待作者 Vincent/Prateek 侧（或 Christian）产出 v2。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）schedutil 原先在调度器不向 UP 提供 utilization 数据时被 Kconfig 限制为仅 SMP 可用。commit `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 使 PELT 记账在 UP 上运行，schedutil 已有可用利用率数据，但 `drivers/cpufreq/Kconfig` 中两处 `depends on SMP` 与 ARM 的默认 governor 选择仍保留：

- `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `CPU_FREQ_GOV_SCHEDUTIL` 都 `depends on SMP`；
- `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 未按 SMP 条件化。

这导致 UP 内核既编不出 schedutil，也不能将其设为默认 governor；而单核嵌入式/UP 场景正是作者想覆盖的对象。

前日 Zhongqiu Han 指出的遗留问题是：UP 单 CPU 上 `rq->sd == NULL`，blocked load 更新（依赖负载均衡路径）不运行，`rq->avg_rt/avg_dl` 直到有 RT/DL 任务运行才衰减，可能导致频率卡在高位。今天的讨论就是围绕该问题的修法：在 `sched_balance_trigger()` 的 null-domain/inactive 分支补一次 blocked load 更新，是直接调用 `sched_balance_update_blocked_averages()`，还是仅触发 softirq 由已有 periodic update 过滤处理。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）原补丁为单补丁（`drivers/cpufreq/Kconfig`，+1/-3）：

- 删除 `config CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `config CPU_FREQ_GOV_SCHEDUTIL` 下的 `depends on SMP`；
- 默认 governor 选择从 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 改为 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if (ARM64 || ARM) && SMP`，保留 ARM UP 的 performance 默认，同时允许 UP 内核显式选择 schedutil；
- `X86_INTEL_PSTATE || X86_AMD_PSTATE` 的默认选择原本已带 `&& SMP`，不变。

**今天讨论中的补充改动方向（Peter Zijlstra 草案，见邮件引用）**：

```c
@@ -15073,8 +15082,11 @@ void sched_balance_trigger(struct rq *rq)
 	 * Don't need to rebalance while attached to NULL domain or
 	 * runqueue CPU is not active
 	 */
-	if (unlikely(on_null_domain(rq) || !cpu_active(cpu_of(rq))))
+	if (unlikely(on_null_domain(rq) || !cpu_active(cpu_of(rq)))) {
+		if (rq->has_blocked_load)
+			sched_balance_update_blocked_averages(cpu_of(rq));
```

Vincent Guittot 认为不必要直接调用 `sched_balance_update_blocked_averages()`，改建议「Why not simply trigger the softirq ? We already have the periodic update filtering in place」——利用现有 softirq 周期更新与过滤机制即可；K Prateek Nayak 同意「Ack! That should work too. I was overthinking this.」。今天尚无最终代码定稿。

## 版本演进与当前进展

*current_version: v1（2026-11-30，`<20261129201053.80590-1-christian.loehle@arm.com>`，单补丁）*。

- 2026-11-30：Christian Loehle 发出 v1；K Prateek 给 `Reviewed-by` + `Tested-by`；Vincent `Acked-by` 并 CC Rafael/Viresh；Zhongqiu Han 提出 UP 上 `avg_rt/avg_dl` 不衰减/频率可能卡高的问题（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）。
- **2026-12-03（今天）**：Peter Zijlstra 参与该问题讨论，给出在 `sched_balance_trigger()` null-domain 分支更新 blocked load 的草案；Vincent 主张改为直接触发 softirq（依赖现有 periodic update 过滤），K Prateek 同意；Peter 回复「I'll await v2 of this?」。本日无 v2、无新测试数据。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：前日 `Acked-by` 原 Kconfig 补丁；今日针对 UP blocked load 问题，明确反对在 `sched_balance_trigger()` 分支直接调用 `sched_balance_update_blocked_averages()`，建议直接触发 softirq，理由是以往的 periodic update 过滤已存在（「Why not simply trigger the softirq ? We already have the periodic update filtering in place」）。
- **Peter Zijlstra（sched 维护者）**：今日给出草案 diff 并接受 Vincent 的简化方向，回复「I'll await v2 of this?」，表示等下一版补丁。
- **K Prateek Nayak（reviewer/tester）**：前日 `Reviewed-by`/`Tested-by`；今日认同 Vincent——触发 softirq 同样可行，自认之前想复杂了（「I was overthinking this.」）。
- **Christian Loehle（作者）**：本日缓存未见其回复；Zhongqiu Han 前日问题仍在等作者/维护者结论。
- **Rafael / Viresh（cpufreq 维护者）**：已被 CC，本日缓存仍未见回复；无 NAK。

## 合入评估

*likelihood=medium*。原 Kconfig 补丁本身极小且已获 K Prateek R-b/T-b 与 Vincent Ack；今日讨论把 Zhongqiu 提出的 UP blocked load 问题推进到具体方案层（Vincent 与 Peter 都同意用触发 softirq 的简化路线），但需要形成 v2 才能合入，且该改动实际触及 `kernel/sched/fair.c` 的 `sched_balance_trigger()`，应由 sched 维护者收取而非仅 cpufreq；另外 cpufreq 维护者 Rafael/Viresh 仍未表态。

*blocking_issues*：
- 等 v2（将 UP 上 blocked load 的 softirq 触发纳入或单列补丁）；
- Rafael/Viresh 对 cpufreq Kconfig 部分的 review/收取未获取到；
- Zhongqiu 关注的 `avg_rt/avg_dl` 不衰减/频率卡高是否被 softirq 路线完全解决，待 v2 代码与数据确认。

*next_action*：作者（或 Vincent/Prateek）发出包含 softirq 触发方案的 v2；补充 UP 上频率曲线测试数据；Rafael/Viresh 与 Vincent 评审后由对应维护者收取。

## 效果评估

本日无性能数据。前日功能验证：K Prateek Nayak 在 UP 服务器上确认「schedutil running with all its glory」并给 `Tested-by`。Zhongqiu 的担心为代码路径分析（`rq->sd == NULL` 时 blocked load 更新不执行、`avg_rt/avg_dl` 仅在有 RT/DL 任务运行时衰减），今日 Vincent/Peter 的方案也仅为静态分析，未见实测频率曲线或功耗数据。

## 我可以参与的点

- **testing**：在 UP 内核启用 schedutil，跑 RT/DL 混合与纯 CFS 负载，记录频率随时间曲线，验证 softirq 触发方案下 `avg_rt/avg_dl` 能否及时衰减、频率是否还会卡高，并把数据回帖到 v2 线程。
- **review**：核对 v2 中「触发 softirq」改动的过滤条件（`rq->has_blocked_load`、`on_null_domain()`/`!cpu_active()` 分支、softirq 在 UP/NO_HZ 下的调度路径），确认不会引入额外开销或与 periodic update 重复。
- **review**：核对 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 在 ARM64/ARM/x86 各组合下的 Kconfig 默认选择矩阵，确保 ARM UP 仍默认 performance。

## 参考链接

- 补丁 v1: https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/
- K Prateek Nayak Reviewed-by/Tested-by: https://lore.kernel.org/all/0411e39f-4561-4cda-84f9-0bd48f0c489d@amd.com/
- Vincent Guittot Acked-by: https://lore.kernel.org/all/CAKfTPtDLD9EpwKWATHKGk4Uh_Ag7q7o_U8JAcdsvS+Cy_EmiBg@mail.gmail.com/
- Zhongqiu Han 关于 avg_rt/avg_dl 衰减的问题: https://lore.kernel.org/all/80895dfb-a8d0-4ac5-af0d-8641ff8d3a93@oss.qualcomm.com/
- Peter Zijlstra 回应并催 v2（今天）: https://lore.kernel.org/all/20261203152649.GE677025@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
