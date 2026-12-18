---
id: sched-20261123-014
date: '2026-11-23'
subject: 'sched/isolation: Forbid the boot CPU from being domain isolated'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261123041209.382726-3-longman@redhat.com>
lore_url: https://lore.kernel.org/all/20261123041209.382726-3-longman@redhat.com/
authors:
- Waiman Long
maintainers_involved:
- Frederic Weisbecker
current_version: v2
patch_series:
- version: v1
  msgid: <20261121031329.240177-3-longman@redhat.com>
  date: '2026-11-21'
  summary: PATCH-next 2/3：从 isolcpus 范围清除 boot CPU 并打印警告，更新文档
  review_outcome: 暂无 review；同系列 1/3 有 lkp 构建警告
- version: v2
  msgid: <20261123041209.382726-3-longman@redhat.com>
  date: '2026-11-23'
  summary: 细化 boot_cpu 变量与 domain 分支清除逻辑，明确需独立 isolcpus 参数保留 managed_irq/nohz
  review_outcome: 暂无新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 用户可见行为变更需维护者确认
  - 尚无对 v2 的 review 回复
  next_action: 维护者评审 v2 1/3+2/3，并在多配置验证后合入
contribution_opportunities:
- kind: testing
  description: 在含/不含 CONFIG_CPUSETS 与 PPC/非 PPC 上验证 isolcpus=domain,0 启动不 panic、suspend
    无回归
- kind: review
  description: 核对新增 domain 分支在 flags 未初始化/混合 flags 下的行为与 1/3 一致化配合
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-020
- sched-20261121-007
- sched-20261121-008
tags:
- topology
- nohz
- affinity
title: 'sched/isolation: Forbid the boot CPU from being domain isolated'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-007-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261121-007</a>：Waiman Long 发 PATCH-next 2/3，是 [BUG] select_fallback_rq 启动崩溃（isolcpus=domain 隔离 boot CPU）的正式修复：启动参数里若把 boot CPU 放进 isolcpus，就把它从隔离范围清除并打印警告，同时更新 kernel-parameters.txt。该改动属用户可见行为变更，需维护者确认取舍。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-008-bug-sched-bug-in-select-fallback-rq-at-boot-with-isolcpus-do.html">sched-20261121-008</a>：[BUG] 线程汇总——`isolcpus=domain` + boot CPU + `CONFIG_CPUSETS=n` 下 `select_fallback_rq()` BUG()；Mathieu 定性回归（`bf5b0c27fad2`），Frederic 表态「We should forbid that on all archs.」并堵上 ABI 顾虑（该配置已受支持、不能直接移除）；Waiman 补充 CPU 0 在 `tick_nohz_init()` 会自动清出 nohz_full，随后发出 PATCH-next 系列修复。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-014-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261123-014</a>（今天）：**v2 2/3 发出**——引入局部 `boot_cpu = smp_processor_id()`；在 `housekeeping_setup()` 中除原有「isolcpus 完全不含 present CPU 则强制保留 boot CPU」分支外，新增 `else if ((flags & HK_FLAG_DOMAIN) && cpumask_test_cpu(boot_cpu, non_housekeeping_mask))` 分支：打印 `Housekeeping: Boot CPU must not be domain isolated, clearing %d from isolcpus range`，把 boot CPU 放回 housekeeping 并从 non_housekeeping_mask 清除；代码注释明确若用户希望把 boot CPU 包含在 managed_irq/nohz 隔离列表中，必须用独立的 `isolcpus` 启动参数（不能把 domain 与其它 flag 混在同一条）。文档继续声明 boot CPU (cpu 0) 不能被域隔离。当日暂无 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-007-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261121-007</a>）`CONFIG_CPUSETS=n` 的内核以 `isolcpus=domain,0` 启动时，boot 时 CPU 0 是唯一 online CPU，unbound kworker 无法在域隔离的 CPU 上运行，`select_fallback_rq()` 触发 BUG() 致 panic（回归定性承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-020-bug-sched-bug-in-select-fallback-rq-at-boot-with-isolcpus-do.html">sched-20261120-020</a>，`bf5b0c27fad2`）。Sashiko 还报告域隔离 boot CPU 会破坏系统 suspend 并触发 BUG_ON()。多数子系统都不考虑 boot CPU 可被域隔离的情况。当前 housekeeping 规则要求 isolcpus 与 nohz_full 若同时给出须一致；既然 boot CPU 大概率被排除在 nohz_full 之外，也应禁止它在 isolcpus 中出现。

## 技术方案

v2 2/3 改动（`Documentation/admin-guide/kernel-parameters.txt`、`kernel/sched/isolation.c`，+22/-7）：

- `housekeeping_setup()` 中新增 `int boot_cpu = smp_processor_id();`，替换原先各处 `smp_processor_id()` 调用。
- 保留原分支：当 `first_cpu >= nr_cpu_ids || first_cpu >= setup_max_cpus`（即 isolcpus/nohz_full 范围里没有 present CPU）时，把 boot CPU 加入 `housekeeping_staging` 并从 `non_housekeeping_mask` 清除，若尚未初始化 flags 则打印 `Housekeeping: must include one present CPU, using boot CPU:%d`。
- 新增 `else if ((flags & HK_FLAG_DOMAIN) && cpumask_test_cpu(boot_cpu, non_housekeeping_mask))`：打印 `Housekeeping: Boot CPU must not be domain isolated, clearing %d from isolcpus range`，把 `boot_cpu` 设回 `housekeeping_staging` 并从 `non_housekeeping_mask` 清除。注释说明同一 `isolcpus` 若同时覆盖 domain 与 managed_irq/nohz，boot CPU 也会从 managed_irq/nohz 隔离列表移除，用户需为后者单独写 `isolcpus` 参数。
- `kernel-parameters.txt` 的 `isolcpus` 条目更新：`<cpu number>` 从 0 开始、最大为 CPU 数-1，但 boot CPU (cpu 0) 不能被域隔离，否则可能与某些内核子系统冲突。

这与前日「拒绝 + 打印 + 继续启动」的一致结论吻合，也配合同系列 1/3（`tick_nohz_full_mask` 与 `HK_TYPE_KERNEL_NOISE` 一致化）完成整套修复。

## 版本演进与当前进展

*current_version: v2（2026-11-23，`<20261123041209.382726-3-longman@redhat.com>`，PATCH-next v2 2/3）*。

- **v1**（`<20261121031329.240177-3-longman@redhat.com>`）：首版，当日无 review；同系列 1/3 已接 lkp 构建警告。
- **v2**（今天）：增加 `boot_cpu` 局部变量与独立的 domain 分支，细化清除逻辑与文档措辞；1/3 同步重发并去掉导出以消除构建警告。当日暂无 review。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（housekeeping/isolation 维护者，前情）**：同意所有架构上拒绝 boot CPU 域隔离，并提示隔离支持不能直接移除（ABI）。本日缓存未见其对 v2 的新回复。
- **Mathieu Desnoyers（前情）**：定性回归、支持拒绝 + 打印 + 继续启动。
- **Waiman Long（作者）**：补充 CPU 0 nohz_full 自动清除的对称性依据，并在 v2 中明确「若要在 managed_irq/nohz 隔离列表保留 boot CPU，需独立 isolcpus 参数」这一行为边界。
- 无 NAK；方向已获涉及方一致，仍需调度/housekeeping 维护者对 v2 落地评审（尤其用户可见行为变更的接受度）。

## 合入评估

*likelihood=medium*。方向获维护者一致同意、直接关闭一个启动崩溃，v2 进一步细化逻辑并修复同系列 1/3 的构建警告；但属用户可见行为变更（牺牲 `isolcpus=domain,0` 配置语义），仍待维护者明确确认并评审 v2 2/3。*blocking_issues*：① 行为变更需维护者确认（尤其同一参数混合 domain+managed_irq/nohz 时 boot CPU 会被一并移出隔离）；② 尚无对 v2 的 review 回复。*next_action*：维护者评审 v2 1/3+2/3；在 PPC/非 PPC、含/不含 CONFIG_CPUSETS 上验证后合入。

## 效果评估

无性能数据；修复收益为使 `isolcpus=domain,0` + `CONFIG_CPUSETS=n` 的内核不再启动期 BUG()/panic，改为从域隔离范围清除 boot CPU 并打印警告后继续启动；同时避免域隔离 boot CPU 导致的 suspend BUG_ON()（Sashiko 报告）。无量化数据。

## 我可以参与的点

- **testing**：在含/不含 `CONFIG_CPUSETS`、PPC 与非 PPC 上验证 `isolcpus=domain,0` 启动不再 panic、警告清晰、suspend 无回归；测试 `isolcpus=domain,nohz` 同时指定 boot CPU 时 v2 的独立参数语义。
- **review**：核对 v2 新增分支在 `housekeeping.flags` 尚未设置、以及 `HK_FLAG_DOMAIN` 与其它 flags 组合时的行为，并确认 boot CPU 清除时机（早于 housekeeping/nohz 初始化）与 1/3 的 mask 一致化正确配合。

## 参考链接

- lore thread（v2 2/3）: https://lore.kernel.org/all/20261123041209.382726-3-longman@redhat.com/
- v1 2/3: https://lore.kernel.org/all/20261121031329.240177-3-longman@redhat.com/
- 同系列 v2 1/3: https://lore.kernel.org/all/20261123041209.382726-2-longman@redhat.com/
- 前情 [BUG] 报告: https://lore.kernel.org/all/20261117144817.265109-1-mathieu.desnoyers@efficios.com/
