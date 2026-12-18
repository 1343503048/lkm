---
id: sched-20261124-009
date: '2026-11-24'
subject: 'tick/sched: Make tick_nohz_full_mask and HK_TYPE_KERNEL_NOISE cpumask consistent'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261121031329.240177-2-longman@redhat.com>
lore_url: https://lore.kernel.org/all/20261124042802.532633-2-longman@redhat.com/
authors:
- Waiman Long
maintainers_involved:
- Frederic Weisbecker
current_version: v3
patch_series:
- version: v1
  msgid: <20261121031329.240177-2-longman@redhat.com>
  date: '2026-11-21'
  summary: PATCH-next 1/3：统一 tick_nohz_full_mask 与 HK_TYPE_KERNEL_NOISE，多次 nohz_full
    参数与 boot CPU 清除均同步
  review_outcome: lkp 报 EXPORT_SYMBOL/__init 冲突
- version: v2
  msgid: <20261123041209.382726-2-longman@redhat.com>
  date: '2026-11-23'
  summary: 修正符号/初始化问题，聚焦 boot CPU 清除后的 nohz_full_mask 与 HK_TYPE_KERNEL_NOISE 同步
  review_outcome: Frederic 给 Reviewed-by 并建议后续移除 tick_nohz_full_mask；Guopeng Acked/Tested；Ridong
    Reviewed
- version: v3
  msgid: <20261124042802.532633-2-longman@redhat.com>
  date: '2026-11-24'
  summary: 新增 __init housekeeping_set_cpu() 并在 tick_nohz_init() 调用；nohz_full=0 清空时同步置
    running=false；Fixes 6f1982fedd59
  review_outcome: 带三项 Reviewed/Acked/Tested 重发；arch_irq_work_has_interrupt 边界待议
upstream_commit: null
fixes_commit: 6f1982fedd59
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - arch_irq_work_has_interrupt()==false 边界处理未定（作者声明不在本 patch）
  next_action: 由 Frederic Weisbecker 收取 v3 1/3
contribution_opportunities:
- kind: discussion
  description: 就 arch_irq_work_has_interrupt()==false 时禁止 nohz_full 或允许 mask 分歧给出架构影响分析
- kind: review
  description: 确认 housekeeping_set_cpu 的生效条件与 nohz_full=0 提前返回路径的正确性
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 6
related_articles:
- sched-20261121-006
tags:
- nohz
- affinity
title: 'tick/sched: Make tick_nohz_full_mask and HK_TYPE_KERNEL_NOISE cpumask consistent'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-006-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261121-006</a>：Waiman Long 的 3 补丁系列（PATCH-next）之一：修 `tick_nohz_full_mask` 与 `HK_TYPE_KERNEL_NOISE` 两个 cpumask 长期不一致的问题，属于其修复「boot CPU 被域隔离导致启动 BUG()」的前置一致化。当日 kernel test robot 报出构建警告：`EXPORT_SYMBOL used for init symbol 'housekeeping_set_cpu'`（powerpc W=1），需小改后重发。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-009-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261124-009</a>（今天）：**v2 获三方背书、v3 随即发出**——Frederic Weisbecker 对 v2 1/3 给 `Reviewed-by` 并建议后续可移除 `tick_nohz_full_mask` 改依赖 housekeeping mask（Waiman 认为属更大改动、留待以后）；Guopeng Zhang 在 32-vCPU x86-64 VM（`CONFIG_NO_HZ_FULL=y` + `CONFIG_PM_SLEEP_SMP=y`，`nohz_full=0,8-31`）验证 CPU0 被排除出 nohz_full 且加入 `HK_TYPE_KERNEL_NOISE`、cpuset selftest 通过，给 Acked-by/Tested-by；Ridong Chen 给 `Reviewed-by`。**v3 1/3 发出**：新增 `__init housekeeping_set_cpu(cpu, type)` 并在 `tick_nohz_init()` 清 boot CPU 时调用；`nohz_full=0` 且清空后同步把 `tick_nohz_full_running` 置 false 提前返回；`Fixes: 6f1982fedd59`。作者同时承认 `arch_irq_work_has_interrupt()==false` 时清 mask 的边界尚未处理，向列表征询处理方式。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-006-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261121-006</a>）`nohz_full` 启动参数先被传给 `tick_nohz_full_setup()` 建立 `tick_nohz_full_mask`，随后 `HK_TYPE_KERNEL_NOISE` cpumask 被设为给定 CPU 列表的补集。timer 与 RCU 的一部分代码直接用 `tick_nohz_full_mask`，另一部分 timer、调度器与其它子系统用 `HK_TYPE_KERNEL_NOISE`。两处不一致的根源有二：① 命令行出现多个 `nohz_full=` 时，只有第一个传给 `tick_nohz_full_setup()`，而 `HK_TYPE_KERNEL_NOISE` 由最后一个 `nohz_full` 参数控制；② `CONFIG_PM_SLEEP_SMP && !CONFIG_PM_SLEEP_SMP_NONZERO_CPU`（PC 上 PowerPC 之外常见默认）下 boot CPU 会被从 `tick_nohz_full_mask` 清除（维护 timekeeping），但对应的 `HK_TYPE_KERNEL_NOISE` 不动。这与 Waiman 在 [BUG] select_fallback_rq 线程里的观察一致（CPU 0 在 `tick_nohz_init()` 被自动清出 nohz_full）。

v3 聚焦第②类不一致：`nohz_full` 文档已说明 boot CPU 会被强制排除在范围外以维护 timekeeping，因此 `HK_TYPE_KERNEL_NOISE` 也应同步修改。另有一处待议边界：`arch_irq_work_has_interrupt()` 返回 false 时 `tick_nohz_init()` 会清空 `tick_nohz_full_mask` 并把 `tick_nohz_full_running` 置回 false。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-006-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261121-006</a>）v1 曾尝试：每次出现 `nohz_full` 参数都调用 `tick_nohz_full_setup()`（而非仅第一次）；并同步维护 boot CPU 清除后的 `HK_TYPE_KERNEL_NOISE`；顺带 `EXPORT_SYMBOL` 导出 `housekeeping_set_cpu`（该符号被声明为 `__init`，触发 lkp 构建警告）。

v3 1/3（`include/linux/sched/isolation.h`、`kernel/sched/isolation.c`、`kernel/time/tick-sched.c`，+19 行）收窄为单点修复：

- 在 isolation.c 新增 `void __init housekeeping_set_cpu(int cpu, enum hk_type type)`（仅支持 `HK_TYPE_KERNEL_NOISE`：当 `housekeeping_overridden` 且 flags 置位时 `cpumask_set_cpu(cpu, housekeeping_cpumask_dereference(type))`），并在头文件提供 `!CONFIG_CPU_ISOLATION` 的 empty stub；
- `tick_nohz_init()` 在 `CONFIG_PM_SLEEP_SMP && !CONFIG_PM_SLEEP_SMP_NONZERO_CPU` 路径把 boot CPU 从 `tick_nohz_full_mask` 清除后，调用 `housekeeping_set_cpu(cpu, HK_TYPE_KERNEL_NOISE)`；若 `cpumask_empty(tick_nohz_full_mask)`（如 `nohz_full=0`），同步置 `tick_nohz_full_running = false` 并返回，避免激活无用的 housekeeping 路径。

## 版本演进与当前进展

*current_version: v3（2026-11-24，`<20261124042802.532633-2-longman@redhat.com>`，PATCH-next 1/3）*。

- v1（2026-11-21，`<20261121031329.240177-2-longman@redhat.com>`）：首版，接 lkp 构建警告。
- v2（2026-11-23，`<20261123041209.382726-2-longman@redhat.com>`）：修正 `housekeeping_set_cpu` 导出/`__init` 问题并进入评审，今日获 Frederic `Reviewed-by`、Guopeng Acked-by/Tested-by、Ridong `Reviewed-by`。
- v3（今天）：带齐上述 Reviewed-by/Acked-by/Tested-by 与 `Fixes: 6f1982fedd59`，并补充 `cpumask_empty()` 提前返回的处理；作者同时在回帖中抛出 `arch_irq_work_has_interrupt()==false` 的未决问题。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（NO_HZ/隔离方向维护者）**：给 `Reviewed-by: Frederic Weisbecker`；并建议「If you like, it would be nice to remove `tick_nohz_full_mask` and rely on the housekeeping mask instead.」
- **Guopeng Zhang**：在 32-vCPU x86-64 VM 上构建并启动测试 v2 系列（`CONFIG_NO_HZ_FULL=y` + `CONFIG_PM_SLEEP_SMP=y`，`nohz_full=0,8-31`），确认 CPU 0 被排除出 nohz_full 并加入 `HK_TYPE_KERNEL_NOISE`，cpuset selftest 通过；给 `Acked-by`/`Tested-by`。
- **Ridong Chen**：回复「Thanks.」并对 v2 系列审阅；在 2/3 上另给 Reviewed-by。
- **Waiman Long（作者）**：拒绝在当前提交里做 Frederic 提议的更大清理——「That will be a bigger change. It can be done later on. For this fix commit, I want to make it simpler.」；并转述 Sashiko 指出的 `arch_irq_work_has_interrupt()==false` 边界：是先禁止该配置下设置 `nohz_full`，还是允许两 mask 分歧？征询列表意见。
- 无 NAK；方向与实现均获认可，唯一开放项是该罕见配置边界。

## 合入评估

*likelihood=high*。已有 Frederic 的 Reviewed-by（并主动提出后续简化建议）、Guopeng 的 Acked-by/Tested-by、Ridong 的 Reviewed-by，带 `Fixes` 标签、改动收敛（+19 行）。*blocking_issues*：`arch_irq_work_has_interrupt()==false` 时是否禁止 `nohz_full` 或允许两 mask 分歧尚无结论（作者已声明不在本 patch 处理）。*next_action*：由隔离/计时维护者（Frederic）收取 v3 1/3；收到边界问题意见后再定是否加补丁或文档说明。

## 效果评估

无性能数据。Guopeng 的启动测试验证：`nohz_full=0,8-31` 下 CPU 0 不在 `tick_nohz_full_mask` 且在 `HK_TYPE_KERNEL_NOISE` 中，cpuset selftest 通过（32-vCPU x86-64 VM，`CONFIG_PM_SLEEP_SMP=y`）。正确性收益是两个 cpumask 在 boot CPU 被清出后保持一致，为「禁止 boot CPU 域隔离」（同系列 2/3）铺路。

## 我可以参与的点

- **discussion**：就 `arch_irq_work_has_interrupt()==false` 时 `tick_nohz_init()` 清空 mask 是否应禁止 `nohz_full` 或允许两 mask 分歧，给出架构侧影响分析并回帖。
- **review**：确认 `housekeeping_set_cpu()` 仅在 `housekeeping_overridden` 且 `HK_TYPE_KERNEL_NOISE` flags 置位时生效，在 `nohz_full=0` 提前返回路径不破坏后续 housekeeping 状态。

## 参考链接

- v3 1/3: https://lore.kernel.org/all/20261124042802.532633-2-longman@redhat.com/
- v2 1/3: https://lore.kernel.org/all/20261123041209.382726-2-longman@redhat.com/
- v1 1/3: https://lore.kernel.org/all/20261121031329.240177-2-longman@redhat.com/
- Frederic Reviewed-by: https://lore.kernel.org/all/awSvBOgM9WSj-1hH@pavilion.home/
- Guopeng 测试/Ack: https://lore.kernel.org/all/76951771-cbe5-4518-a118-b06a30353d88@linux.dev/
- 作者询问 arch_irq_work 边界: https://lore.kernel.org/all/407316d0-24b6-44a3-b4c7-90a4b3695fae@redhat.com/
