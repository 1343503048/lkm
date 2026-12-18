# cpufreq: schedutil: Allow use on UP kernels

## TL;DR

Christian Loehle 的单补丁放宽 `CPU_FREQ_GOV_SCHEDUTIL` 与 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 的 `depends on SMP`，使 `CONFIG_SMP=n` 内核也能编译、选择并把 schedutil 作为默认 governor（ARM UP 仍默认 performance，仅 SMP 上自动选 schedutil）。背景是 `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 已在 UP 上启用 PELT 记账，但 schedutil 的 Kconfig 限制未同步移除。补丁获 K Prateek Nayak `Reviewed-by` + `Tested-by`、Vincent Guittot `Acked-by` 并 CC 了 Rafael/Viresh；Zhongqiu Han 提出一个待讨论问题：单 CPU 上 `rq->sd` 为 NULL，blocked load 更新不运行，`rq->avg_rt/avg_dl` 要等下一个 RT/DL 任务才衰减，是否会让频率卡在高位。

## 背景与问题

schedutil 原先在调度器不向 UP 提供 utilization 数据时被 Kconfig 限制为仅 SMP 可用。commit `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 使 PELT 记账在 UP 上运行，schedutil 已有可用利用率数据，但 `drivers/cpufreq/Kconfig` 中两处 `depends on SMP` 与 ARM 的默认 governor 选择仍保留：

- `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `CPU_FREQ_GOV_SCHEDUTIL` 都 `depends on SMP`；
- `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 未按 SMP 条件化。

这导致 UP 内核既编不出 schedutil，也不能将其设为默认 governor；而单核嵌入式/UP 场景正是作者想覆盖的对象。

## 技术方案

单补丁（`drivers/cpufreq/Kconfig`，+1/-3）：

- 删除 `config CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 与 `config CPU_FREQ_GOV_SCHEDUTIL` 下的 `depends on SMP`；
- 默认 governor 选择从 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if ARM64 || ARM` 改为 `default CPU_FREQ_DEFAULT_GOV_SCHEDUTIL if (ARM64 || ARM) && SMP`，保留 ARM UP 的 performance 默认，同时允许 UP 内核显式选择 schedutil；
- `X86_INTEL_PSTATE || X86_AMD_PSTATE` 的默认选择原本已带 `&& SMP`，不变。

设计取舍：不改变 SMP 上的默认行为，只在 UP 上开放构建与手动选择。没有备选方案记录。

## 版本演进与当前进展

*current_version: v1（2026-11-30，`<20261129201053.80590-1-christian.loehle@arm.com>`，单补丁）*。

- 2026-11-30 04:10：Christian Loehle 发出补丁。
- 11:46：K Prateek Nayak 回复「I can see schedutil running with all its glory on my UP server :-)」，给出 `Reviewed-by` 与 `Tested-by`。
- 21:36：Vincent Guittot `Acked-by`，并 CC Rafael 与 Viresh（cpufreq 维护者）。
- 21:44：Zhongqiu Han 认可 Kconfig 改动，同时 CC Rafael/Viresh/linux-pm，提出单 CPU 下 `rq->sd == NULL` 导致 blocked load 更新不跑、`rq->avg_rt/avg_dl` 不衰减、频率可能卡高的问题，建议 NULL-domain CPU 像 `scx_tick()` 那样从 tick 衰减。
- 本日未获取到 Rafael/Viresh 的正式表态，也无 v2。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：`Acked-by: Vincent Guittot <vincent.guittot@linaro.org>`，并提醒 CC cpufreq 维护者 Rafael 和 Viresh。
- **K Prateek Nayak（reviewer/tester）**：在 UP 服务器上实测 schedutil 可运行，给 `Reviewed-by` 与 `Tested-by`。
- **Zhongqiu Han（reviewer）**：认可 Kconfig 改动，但提出潜在功能问题——单 CPU 上 `rq->sd` 为 NULL，schedutil 的 blocked load 更新（依赖负载均衡路径）不会运行，`rq->avg_rt/avg_dl` 直到有 RT/DL 任务运行才衰减，可能导致频率卡在高位；建议对 NULL-domain CPU 从 tick 衰减这些平均值（类比 `scx_tick()`）。此问题尚未得到作者/维护者回应。
- **Rafael / Viresh（cpufreq 维护者）**：已被 CC，但本日缓存未见回复；无 NAK。

## 合入评估

*likelihood=medium*。补丁极小、方向与 `cac5cefbade9` 后续一致，且已有 K Prateek 的 R-b/T-b 与 Vincent 的 Ack；但该改动属 cpufreq Kconfig，需 Rafael/Viresh 收取，且 Zhongqiu Han 提出的 UP 上 `avg_rt/avg_dl` 不衰减/频率卡高问题还没有结论——若确认成立，可能需要先补 tick 衰减或明确接受该限制。*blocking_issues*：① 缺 cpufreq 维护者 Rafael/Viresh 的 review/收取；② UP 单 CPU `rq->sd == NULL` 时 blocked load 与 `avg_rt/avg_dl` 不衰减的行为待作者/维护者回应。*next_action*：作者回应 Zhongqiu 的问题（说明是否接受或补 tick 衰减）；Rafael/Viresh 评审并收取。

## 效果评估

本日无性能数据。功能验证：K Prateek Nayak 在 UP 服务器上确认「schedutil running with all its glory」并给 `Tested-by`。Zhongqiu 的担心为代码路径分析（`rq->sd == NULL` 时 blocked load 更新不执行、`avg_rt/avg_dl` 仅在有 RT/DL 任务运行时衰减），未见实测频率曲线或功耗数据。

## 我可以参与的点

- **testing**：在 UP 内核上启用 schedutil，跑 RT/DL 混合负载与纯 CFS 负载，记录频率随时间曲线，验证 Zhongqiu 担心的「频率卡高」是否实际发生、幅度多大。
- **new_patch**：若问题成立，可基于 Zhongqiu 的建议提交 NULL-domain CPU 从 tick 衰减 `avg_rt/avg_dl` 的后续补丁（参考 `scx_tick()` 实现）。
- **review**：核对 `CPU_FREQ_DEFAULT_GOV_SCHEDUTIL` 在 ARM64/ARM/x86 各组合下的 Kconfig 默认选择矩阵，确保 ARM UP 仍默认 performance。

## 参考链接

- 补丁 v1: https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/
- K Prateek Nayak Reviewed-by/Tested-by: https://lore.kernel.org/all/0411e39f-4561-4cda-84f9-0bd48f0c489d@amd.com/
- Vincent Guittot Acked-by: https://lore.kernel.org/all/CAKfTPtDLD9EpwKWATHKGk4Uh_Ag7q7o_U8JAcdsvS+Cy_EmiBg@mail.gmail.com/
- Zhongqiu Han 关于 avg_rt/avg_dl 衰减的问题: https://lore.kernel.org/all/80895dfb-a8d0-4ac5-af0d-8641ff8d3a93@oss.qualcomm.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261130-003
date: '2026-11-30'
subject: "cpufreq: schedutil: Allow use on UP kernels"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261129201053.80590-1-christian.loehle@arm.com>"
lore_url: "https://lore.kernel.org/all/20261129201053.80590-1-christian.loehle@arm.com/"
authors: [Christian Loehle]
maintainers_involved: [Vincent Guittot]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261129201053.80590-1-christian.loehle@arm.com>"
    date: '2026-11-30'
    summary: "删除 schedutil Kconfig 的 depends on SMP，ARM UP 保持 performance 默认但允许 UP 构建/选择 schedutil"
    review_outcome: "K Prateek 给 Reviewed-by+Tested-by；Vincent 给 Acked-by；Zhongqiu 提出 UP 上 avg_rt/avg_dl 不衰减致频率卡高的疑问"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 cpufreq 维护者 Rafael/Viresh 的 review/收取"
    - "UP 单 CPU rq->sd==NULL 时 blocked load 与 avg_rt/avg_dl 不衰减是否导致频率卡高待回应"
  next_action: "作者回应 Zhongqiu 的问题；Rafael/Viresh 评审并收取"
contribution_opportunities:
  - kind: testing
    description: "UP 内核启用 schedutil 跑 RT/DL 与纯 CFS 负载，记录频率曲线验证是否卡高"
  - kind: new_patch
    description: "若问题成立，提交 NULL-domain CPU 从 tick 衰减 avg_rt/avg_dl 的后续补丁"
  - kind: review
    description: "核对各架构/AMP 组合下 Kconfig 默认 governor 选择矩阵"
generated_at: "2026-11-30T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [cpufreq, cfs]
---
