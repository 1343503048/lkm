---
id: sched-20261211-007
date: '2026-12-11'
subject: 'cpufreq: schedutil: Allow use on UP kernels'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261211100907.680042-1-christian.loehle@arm.com>
lore_url: https://lore.kernel.org/all/20261211100907.680042-1-christian.loehle@arm.com/
authors:
- Christian Loehle
maintainers_involved:
- Vincent Guittot
current_version: v3
patch_series:
- version: v1
  msgid: <20261129201053.80590-1-christian.loehle@arm.com>
  date: '2026-11-30'
  summary: 删除 schedutil Kconfig 的 depends on SMP，ARM UP 保持 performance 默认但允许 UP 构建/选择
    schedutil
  review_outcome: K Prateek 给 R-b+T-b；Vincent Acked-by；Zhongqiu 提 UP 上 avg_rt/avg_dl
    不衰减疑问
- version: v2
  msgid: null
  date: null
  summary: 新增 blocked PELT 调度侧修复（v2 patch 邮件未在本日缓存）；Sashiko 指出需排除非 housekeeping CPU
  review_outcome: Peter/Vincent/Kayra 讨论 softirq 方案；Sashiko 要求非 hk CPU bail out；Kayra
    要求补 SMP Fixes
- version: v3
  msgid: <20261211100907.680042-1-christian.loehle@arm.com>
  date: '2026-12-11'
  summary: 2 补丁：NULL-domain 活跃 housekeeping CPU 按 PELT period raise SCHED_SOFTIRQ
    更新 blocked averages；Kconfig 放开 UP schedutil
  review_outcome: Vincent R-b（建议 cpu_is_isolated/tick_nohz_full_cpu）；Kayra R-b 但追问
    isolcpus 覆盖与 Fixes 标签格式
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - isolcpus 上 blocked PELT/stale utilization 是否纳入或另做 follow-up 未定
  - 两条 Fixes 标签格式被质疑
  - 是否按 Vincent 建议改用 cpu_is_isolated()/tick_nohz_full_cpu() 待定
  - Rafael/Viresh 对 cpufreq Kconfig 部分的 review/收取未获取到
  next_action: Christian 回复 isolcpus 范围问题与 helper 建议，必要时发 v4；cpufreq 维护者评审；sched 维护者收取调度侧补丁
contribution_opportunities:
- kind: testing
  description: UP 内核 nohz on/off 下启用 schedutil，记录频率曲线、SCHED_SOFTIRQ 频率与 isolcpus 场景
- kind: review
  description: 核对 cpu_is_isolated/tick_nohz_full_cpu 与 housekeeping mask 覆盖关系及 rq->next_balance
    借用
- kind: review
  description: 核对两条 Fixes 标签格式与 Kconfig 默认 governor 矩阵
- kind: discussion
  description: 回应 isolcpus 范围问题或提供复现数据
generated_at: '2026-12-11T23:59:00+08:00'
source_email_count: 7
related_articles:
- sched-20261130-003
- sched-20261203-006
tags:
- cpufreq
- cfs
title: 'cpufreq: schedutil: Allow use on UP kernels'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>：Christian Loehle 的单补丁放宽 `CPU_FREQ_GOV_SCHEDUTIL` 与 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 的 `depends on SMP`，使 `CONFIG_SMP=n` 内核也能编译、选择并把 schedutil 作为默认 governor（ARM UP 仍默认 performance，仅 SMP 上自动选 schedutil）。背景是 `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 已在 UP 上启用 PELT 记账，但 schedutil 的 Kconfig 限制未同步移除。补丁获 K Prateek Nayak `Reviewed-by` + `Tested-by`、Vincent Guittot `Acked-by` 并 CC 了 Rafael/Viresh；Zhongqiu Han 提出一个待讨论问题：单 CPU 上 `rq->sd` 为 NULL，blocked load 更新不运行，`rq->avg_rt/avg_dl` 要等下一个 RT/DL 任务才衰减，是否会让频率卡在高位。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>：**Peter Zijlstra 参与讨论并催 v2**。争论点在 UP（`rq->sd == NULL`）下 `sched_balance_trigger()` 的 blocked load 更新：Peter 前一日给出的补丁草案在 `on_null_domain(rq) || !cpu_active()` 分支中直接调用 `sched_balance_update_blocked_averages()`；**Vincent Guittot 认为应直接触发 softirq**（「Why not simply trigger the softirq ? We already have the periodic update filtering in place」），K Prateek Nayak 回复「Ack! That should work too. I was overthinking this.」；Peter 最终回复「I'll await v2 of this?」。本日无新版本发出，等待作者 Vincent/Prateek 侧（或 Christian）产出 v2。
- sched-20261211（今天）：**v3 发出，改为 2 补丁系列 `sched: Make schedutil available on UP kernels`**（cover `<20261211100907.680042-1-christian.loehle@arm.com>`）：① `sched/fair: Update blocked PELT on CPUs without balance domains`（`<20261211110402.701512-1-christian.loehle@arm.com>`）在 active 且 NULL domain 的 CPU 上按 `LOAD_AVG_PERIOD` 周期 raise `SCHED_SOFTIRQ` 更新 blocked averages，并排除不在 domain/kernel-noise housekeeping mask 的 CPU；带两条 Fixes（UP: `cac5cefbade9`，SMP: `9ee474f55664`）与 Vincent 的 `Suggested-by`。② `cpufreq: schedutil: Allow use on UP kernels` Kconfig 改动同 v1。v3 变化：相对 v2 排除 isolated CPU（回应 Sashiko）、为既有 SMP 场景追加 Fixes（回应 Kayra）；相对 v1 新增调度侧 blocked PELT 修复。**Vincent Guittot 给 `Reviewed-by`** 并建议改用 `cpu_is_isolated()` 与 `tick_nohz_full_cpu()`；**Kayra Cizmeci 给 `Reviewed-by`**，同时追问 isolcpus 上问题仍在是否超出本补丁范围，并质疑两条 Fixes 标签格式。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a> 与 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）

schedutil 原先在调度器不向 UP 提供 utilization 数据时被 Kconfig 限制为仅 SMP 可用。commit `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 使 PELT 记账在 UP 上运行，schedutil 已有可用利用率数据，但 `drivers/cpufreq/Kconfig` 中两处 `depends on SMP` 与 ARM 的默认 governor 选择仍保留：

- `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `CPU_FREQ_GOV_SCHEDUTIL` 都 `depends on SMP`；
- `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 未按 SMP 条件化。

这导致 UP 内核既编不出 schedutil，也不能将其设为默认 governor；而单核嵌入式/UP 场景正是作者想覆盖的对象。

前日 Zhongqiu Han 指出的遗留问题：UP 单 CPU 上 `rq->sd == NULL`，blocked load 更新（依赖负载均衡路径）不运行，`rq->avg_rt/avg_dl` 直到有 RT/DL 任务运行才衰减，可能导致频率卡在高位。12-03 的讨论围绕该问题修法——在 `sched_balance_trigger()` 的 null-domain/inactive 分支补 blocked load 更新，是直接调用 `sched_balance_update_blocked_averages()` 还是仅触发 softirq。v3 cover 进一步指出相同问题也影响 SMP 上没有 sched_domain 的 CPU：当 runqueue 没有 sched_domain 时 `sched_balance_trigger()` 会在 raise `SCHED_SOFTIRQ` 前返回，导致 blocked PELT 平均值无法周期性衰减。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a> 与 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）

原 v1 单补丁（`drivers/cpufreq/Kconfig`，+1/-3）：

- 删除 `config CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `config CPU_FREQ_GOV_SCHEDUTIL` 下的 `depends on SMP`；
- 默认 governor 选择从 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 改为 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if (ARM64 || ARM) && SMP`，保留 ARM UP 的 performance 默认，同时允许 UP 内核显式选择 schedutil；
- `X86_INTEL_PSTATE || X86_AMD_PSTATE` 的默认选择原本已带 `&& SMP`，不变。

12-03 讨论中的 Peter Zijlstra 草案方向（在 `sched_balance_trigger()` null-domain 分支处理 blocked load），Vincent 主张简化为直接触发 softirq，利用已有的 periodic update 过滤。

**v3（今天）的 2 补丁方案**：

- **patch 1/2 `sched/fair: Update blocked PELT on CPUs without balance domains`**（`kernel/sched/fair.c` +14/-6）：

```c
 void sched_balance_trigger(struct rq *rq)
 {
-	/*
-	 * Don't need to rebalance while attached to NULL domain or
-	 * runqueue CPU is not active
-	 */
-	if (unlikely(on_null_domain(rq) || !cpu_active(cpu_of(rq))))
+	if (unlikely(!cpu_active(cpu_of(rq))))
 		return;
 
+	if (unlikely(on_null_domain(rq))) {
+		if (!housekeeping_cpu(cpu_of(rq), HK_TYPE_DOMAIN) ||
+		    !housekeeping_cpu(cpu_of(rq), HK_TYPE_KERNEL_NOISE))
+			return;
+
+		if (time_after_eq(jiffies, rq->next_balance)) {
+			rq->next_balance = jiffies + msecs_to_jiffies(LOAD_AVG_PERIOD);
+			raise_softirq(SCHED_SOFTIRQ);
+		}
+		return;
+	}
```

说明：active NULL-domain CPU 上 raise `SCHED_SOFTIRQ`，由 handler 在正常 runqueue locking 下更新 blocked averages；由于 `sched_balance_domains()` 没有 domain 无法推进 `rq->next_balance`，在 trigger 中把下次 deadline 设为 `LOAD_AVG_PERIOD`，避免每个 tick 都触发 softirq，也覆盖 `rq->has_blocked_load` 不维护的 `HZ_PERIODIC` 内核。排除 domain/kernel-noise housekeeping mask 之外的 CPU 以避免在 isolated CPU 上产生周期性 softirq；在带运行 tick 的 housekeeping NULL-domain CPU 上（包括 `nohz=off` 的 idle UP），即使没有 blocked load 也会每 PELT period 触发一次 softirq，抑制 tick 即可停止周期触发。补丁带两条 Fixes：`cac5cefbade9 ("sched/smp: Make SMP unconditional") # UP` 与 `9ee474f55664 ("sched: Maintain the load contribution of blocked entities") # SMP`，并标 `Suggested-by: Vincent Guittot`。

- **patch 2/2 `cpufreq: schedutil: Allow use on UP kernels`**（`drivers/cpufreq/Kconfig` +1/-3）：与 v1 相同的 Kconfig 修改（去掉两处 `depends on SMP`，ARM 默认选择加 `&& SMP`）。

v3 cover 列出的变更：since v2 排除 isolated CPU 的 NULL-domain softirq 触发（Sashiko）、为既有 SMP 场景添加 Fixes 标签（Kayra）；since v1 加入 blocked PELT 调度侧修复与 NULL-domain 的 PELT-period deadline（Vincent）。

## 版本演进与当前进展

*current_version: v3（2026-12-11，cover `<20261211100907.680042-1-christian.loehle@arm.com>`，2 补丁）*。

- v1（2026-11-30，`<20261129201053.80590-1-christian.loehle@arm.com>`，单补丁）：K Prateek 给 R-b + T-b；Vincent Ack 并 CC Rafael/Viresh；Zhongqiu 提出 UP 上 `avg_rt/avg_dl` 不衰减问题（<a class="article-ref" href="/lkm/2026/11/30/sched-20261130-003-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261130-003</a>）。
- v2 讨论（12-03 至 12-11 早）：Peter 给草案、Vincent/Prateek 倾向直接触发 softirq（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-006-cpufreq-schedutil-allow-use-on-up-kernels.html">sched-20261203-006</a>）；12-11 08:04 Christian 回复 v2 评审（`<ff6001fb-ea3b-4218-997b-6fd00debaa11@arm.com>`）：会为 SMP 场景也携带 `Fixes: 9ee474f55664`，承认 Sashiko 关于必须在 `HK_TYPE_DOMAIN` 与 `HK_TYPE_KERNEL_NOISE` 非 housekeeping CPU 上 bail out 的意见正确，请 Kayra 再审 v3；16:29 Kayra 回应将再审 v3（`<axuo2FLQ9KnlupZt@scheduler.schedules>`）。
- **v3（今天 18:09–19:04）**：cover `<20261211100907.680042-1-christian.loehle@arm.com>`、patch 2/2 `<20261211100907.680042-3-christian.loehle@arm.com>`、patch 1/2 `<20261211110402.701512-1-christian.loehle@arm.com>` 发出。
- 今天 22:53–23:32：Kayra Cizmeci 表示除 Fixes 标签格式与 isolcpus 覆盖问题外「everything looks correct to me」，给 `Reviewed-by`（`<axvjEAcbwgLBtIJ7@scheduler.schedules>`）；Vincent Guittot 建议用 `cpu_is_isolated(cpu_of(rq))` 与 `tick_nohz_full_cpu(cpu_of(rq))`，并给 `Reviewed-by`（`<CAKfTPtBHNkqixwO+aTwkP6cFXE2oCJVd9pMEo9E1kRJLYUNd9Q@mail.gmail.com>`）。尚无 v4。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：v3 给 `Reviewed-by`；针对 NULL-domain 过滤条件建议「maybe using `cpu_is_isolated(cpu_of(rq))` would make is easier to get and `tick_nohz_full_cpu(cpu_of(rq))`」——暗示可用现成 helper 简化 housekeeping mask 判断。此前还给出 `Suggested-by` 与 PELT-period deadline 设计。
- **Kayra Cizmeci（reviewer）**：v3 给 `Reviewed-by`，但提出两点保留意见：① 怀疑两条 `Fixes:` 标签的格式（「IDK if there is a format like this on Fixes tags... Sashiko says it's a problem」）；② 指出 isolcpus 上要解决的问题仍然存在（「Well now the problem that we are trying to solve is still there on isolcpus, no? Is it out of scope for this patch? If so, what is the plan for it?」）。
- **Christian Loehle（作者）**：本日发出 v3 并回应 v2 的 Sashiko/Fixes 意见；尚未在缓存中回复 Vincent 的 helper 建议与 Kayra 的 isolcpus 问题。
- **Rafael / Viresh（cpufreq 维护者）**：本日缓存仍未见回复；无 NAK。

## 合入评估

*likelihood=medium*。v3 已有 Vincent Guittot 与 Kayra Cizmeci 两个 `Reviewed-by`，并补齐了 SMP 的 Fixes 与 isolated CPU 排除，核心调度侧修复方向获认可；但 Kayra 提出的 isolcpus 覆盖问题尚无答复、两条 Fixes 标签格式待确认，Vincent 的 helper 简化建议预示可能还要 v4，且 cpufreq Kconfig 部分仍需 Rafael/Viresh 收取/表态。*blocking_issues*：① isolcpus 上 NULL-domain blocked PELT 问题是否纳入本补丁或另做 follow-up 未定；② 两条 `Fixes:` 标签格式（Sashiko 质疑）；③ 是否改用 `cpu_is_isolated()`/`tick_nohz_full_cpu()` 简化过滤；④ Rafael/Viresh 对 cpufreq Kconfig 部分的 review/收取未获取到。*next_action*：Christian 回复 isolcpus 范围问题并决定是否按 Vincent 建议发 v4；cpufreq 维护者评审 Kconfig 部分；sched 维护者收取调度侧补丁。

## 效果评估

本日无新增性能数据。此前功能验证：K Prateek Nayak 在 UP 服务器上确认「schedutil running with all its glory」并给 `Tested-by`（v1）。Zhongqiu 的担心为代码路径分析（`rq->sd == NULL` 时 blocked load 更新不执行、`avg_rt/avg_dl` 仅在有 RT/DL 任务运行时衰减）；v3 cover 对代价的描述为代码/路径分析：带运行 tick 的 housekeeping NULL-domain CPU 上即使无 blocked load 或未用 schedutil 也会每 PELT period 触发一次 SCHED_SOFTIRQ，抑制 tick 可停止；未见实测频率曲线、功耗或 softirq 开销数字。

## 我可以参与的点

- **testing**：在 UP 内核（`nohz=off` 与 `nohz=on`）启用 schedutil，跑 RT/DL 混合与纯 CFS 负载，记录频率随时间曲线和 SCHED_SOFTIRQ 触发频率，验证 blocked PELT 周期衰减效果、isolcpus 场景是否仍有 stale utilization，以及周期 softirq 的额外开销。
- **review**：核对 `cpu_is_isolated()` / `tick_nohz_full_cpu()` 与 `housekeeping_cpu(..., HK_TYPE_DOMAIN/KERNEL_NOISE)` 的覆盖关系，确认新过滤条件不会漏掉 housekeeping CPU 或误触 isolated CPU；检查 `rq->next_balance` 在 NULL-domain 下的初始化与借用是否有副作用。
- **review**：核对 v3 中两条 `Fixes:` 标签写法（一条带 `# UP`/`# SMP` 注释）是否符合维护者习惯，并复核 Kconfig 默认矩阵（ARM UP 仍默认 performance）。
- **discussion**：在列表上回应 Kayra 的 isolcpus 范围问题（提供 isolcpus 上 stale utilization 的复现数据或明确 follow-up 计划），帮助推进 v3/v4。

## 参考链接

- v3 cover（今天）: https://lore.kernel.org/all/20261211100907.680042-1-christian.loehle@arm.com/
- v3 patch 1/2 sched/fair（今天）: https://lore.kernel.org/all/20261211110402.701512-1-christian.loehle@arm.com/
- v3 patch 2/2 cpufreq Kconfig（今天）: https://lore.kernel.org/all/20261211100907.680042-3-christian.loehle@arm.com/
- Christian 回复 v2 评审（今天）: https://lore.kernel.org/all/ff6001fb-ea3b-4218-997b-6fd00debaa11@arm.com/
- Kayra Cizmeci 对 v3 的 Reviewed-by/意见（今天）: https://lore.kernel.org/all/axvjEAcbwgLBtIJ7@scheduler.schedules/
- Vincent Guittot 对 v3 的 Reviewed-by/建议（今天）: https://lore.kernel.org/all/CAKfTPtBHNkqixwO+aTwkP6cFXE2oCJVd9pMEo9E1kRJLYUNd9Q@mail.gmail.com/
- v1 补丁（2026-11-30）: https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/
- Peter Zijlstra 12-03 回应并催 v2: https://lore.kernel.org/all/20261203152649.GE677025@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
