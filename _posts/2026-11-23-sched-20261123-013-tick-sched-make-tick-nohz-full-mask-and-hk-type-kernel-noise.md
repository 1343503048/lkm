---
id: sched-20261123-013
date: '2026-11-23'
subject: 'tick/sched: Make tick_nohz_full_mask and HK_TYPE_KERNEL_NOISE cpumask consistent'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261123041209.382726-2-longman@redhat.com>
lore_url: https://lore.kernel.org/all/20261123041209.382726-2-longman@redhat.com/
authors:
- Waiman Long
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261121031329.240177-2-longman@redhat.com>
  date: '2026-11-21'
  summary: PATCH-next 1/3：统一 tick_nohz_full_mask 与 HK_TYPE_KERNEL_NOISE，含多 nohz_full
    参数与 boot CPU 清除
  review_outcome: lkp 报 EXPORT_SYMBOL/__init 冲突
- version: v2
  msgid: <20261123041209.382726-2-longman@redhat.com>
  date: '2026-11-23'
  summary: 收敛为 boot CPU 清除时同步 HK_TYPE_KERNEL_NOISE，housekeeping_set_cpu 保持 __init
    且不导出
  review_outcome: 暂无新 review；构建警告预期消除
upstream_commit: null
fixes_commit: 6f1982fedd59
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无维护者 review
  - 需与同系列 2/3 行为变更一起确认
  next_action: 维护者评审 v2 1/3 与 2/3，确认 housekeeping_set_cpu 调用时机
contribution_opportunities:
- kind: review
  description: 核对 housekeeping_set_cpu 的 static branch/flags 行为及多 nohz_full 参数是否仍需单独修
- kind: testing
  description: 在 nohz_full 含 CPU0 的 PPC/非 PPC 内核验证两 cpumask 一致且启动无回归
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-013-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261123-013</a>（今天）：**v2 发出（1/3）**——把范围收敛为只修「boot CPU 被 `tick_nohz_init()` 从 `tick_nohz_full_mask` 清除时同步 `HK_TYPE_KERNEL_NOISE`」这一处：新增 `housekeeping_set_cpu(cpu, HK_TYPE_KERNEL_NOISE)` 并声明为 `__init`、不再 `EXPORT_SYMBOL`（消除 lkp 的 EXPORT_SYMBOL/`__init` 冲突警告），只在 `tick_nohz_init()` 清除 boot CPU 后调用；v1 里「多次 `nohz_full=` 参数时每次调用 `tick_nohz_full_setup()`」的部分不再包含在 v2 diff 中。同系列 2/3 同步更新，1/3 当日暂无新 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-006-tick-sched-make-tick-nohz-full-mask-and-hk-type-kernel-noise.html">sched-20261121-006</a>）`nohz_full` 启动参数先被传给 `tick_nohz_full_setup()` 建立 `tick_nohz_full_mask`，随后 `HK_TYPE_KERNEL_NOISE` cpumask 被设为给定 CPU 列表的补集。timer 与 RCU 的一部分代码直接用 `tick_nohz_full_mask`，另一部分 timer、调度器与其它子系统用 `HK_TYPE_KERNEL_NOISE`。两处不一致的根源：①（v1 提到）命令行出现多个 `nohz_full=` 时，只有第一个传给 `tick_nohz_full_setup()`，而 `HK_TYPE_KERNEL_NOISE` 由最后一个参数控制；② `CONFIG_PM_SLEEP_SMP && !CONFIG_PM_SLEEP_SMP_NONZERO_CPU`（PC 上 PowerPC 之外常见默认）下 boot CPU 会被从 `tick_nohz_full_mask` 清除（维护 timekeeping），但对应的 `HK_TYPE_KERNEL_NOISE` 不动。`PM_SLEEP_SMP_NONZERO_CPU` 依赖仅 PowerPC 可设的 `ARCH_SUSPEND_NONZERO_CPU`，加上 `CONFIG_PM_SLEEP_SMP` 默认开启，意味着大多数内核不允许 CPU 0 留在 `tick_nohz_full_mask`，故它应被设进 `HK_TYPE_KERNEL_NOISE`。本补丁即修第②点；这与 Waiman 在 [BUG] select_fallback_rq 线程里的观察一致（CPU 0 在 `tick_nohz_init()` 被自动清出 nohz_full）。

## 技术方案

v2 1/3 改动（`include/linux/sched/isolation.h`、`kernel/sched/isolation.c`、`kernel/time/tick-sched.c`，+15/-0）：

- 在 `isolation.h` 声明 `extern void __init housekeeping_set_cpu(int cpu, enum hk_type type);`（`CONFIG_CPU_ISOLATION=n` 时给空 inline）。
- 在 `isolation.c` 实现 `void __init housekeeping_set_cpu()`：目前只支持 `HK_TYPE_KERNEL_NOISE`；若 `static_branch_unlikely(&housekeeping_overridden)` 且 `READ_ONCE(housekeeping.flags) & BIT(type)`，则 `cpumask_set_cpu(cpu, housekeeping_cpumask_dereference(type))`。函数为 `__init` 且无 `EXPORT_SYMBOL`，修复 v1 的 modpost 警告。
- 在 `tick-sched.c` 的 `tick_nohz_init()` 中，原本 `cpumask_clear_cpu(cpu, tick_nohz_full_mask)` 之后补 `housekeeping_set_cpu(cpu, HK_TYPE_KERNEL_NOISE);`（并 include `linux/sched/isolation.h`）。
- `Fixes: 6f1982fedd59 ("sched/isolation: Handle the nohz_full= parameter")`。

相对 v1：v1 还试图在每次解析 `nohz_full=` 时调用 `tick_nohz_full_setup()` 以修多参数问题、且（导致 lkp 警告地）导出了 `housekeeping_set_cpu`；v2 精简为只处理 boot CPU 清除场景，并去掉导出以通过构建。

## 版本演进与当前进展

*current_version: v2（2026-11-23，`<20261123041209.382726-2-longman@redhat.com>`，PATCH-next v2 1/3）*。

- **v1**（`<20261121031329.240177-2-longman@redhat.com>`）：首版，当日收到 kernel test robot 构建警告（`EXPORT_SYMBOL used for init symbol 'housekeeping_set_cpu'`，powerpc-akebono_defconfig W=1 clang）。
- **v2**（今天）：收敛范围到 boot CPU 清除问题的同步，去掉 `EXPORT_SYMBOL` 消除警告；与同系列 v2 2/3（sched/isolation boot CPU）一起重发。当日暂无新 review。

## Maintainer 意见与讨论焦点

- **kernel test robot（0day CI，非维护者）**：v1 报 `modpost: vmlinux: EXPORT_SYMBOL used for init symbol 'housekeeping_set_cpu'. Remove __init or EXPORT_SYMBOL.`；v2 已去掉导出，预期警告消失（尚未见到新的 lkp 回帖确认）。
- 暂无人类维护者对 v2 1/3 表态；无 NAK。需要确认的点：`housekeeping_set_cpu()` 的调用时机（`tick_nohz_init()` 中清除 boot CPU 后）与 `housekeeping_overridden`/flags 状态是否总已就绪。

## 合入评估

*likelihood=medium*。方向清晰、直接支撑 boot CPU 隔离修复的对称性；v2 修掉 v1 的构建警告并收敛范围。*blocking_issues*：尚无维护者 review；同系列 2/3 仍需与行为变更一起评审。*next_action*：维护者（Frederic/Thomas 等）评审 v2 1/3 与 2/3，并确认 `housekeeping_set_cpu()` 时机；若需要可补回多 `nohz_full=` 参数的修法另行提交。

## 效果评估

无性能数据；属正确性/一致化修复。收益为使 `nohz_full=` 下 boot CPU 被清出 `tick_nohz_full_mask` 时，`HK_TYPE_KERNEL_NOISE` 同步包含该 CPU，消除 timer/RCU/调度器看到两个不一致 mask 的隐患（承接同系列 2/3 对启动 BUG() 的修复）。

## 我可以参与的点

- **review**：核对 `housekeeping_set_cpu()` 在 `static_branch_unlikely(&housekeeping_overridden)` 与 flags 位未置位时的行为，以及多 `nohz_full=` 参数问题是否还需单独修复。
- **testing**：在带 `nohz_full=0`（或包含 CPU0）且 `CONFIG_PM_SLEEP_SMP && !CONFIG_PM_SLEEP_SMP_NONZERO_CPU` 的 PPC/非 PPC 内核上验证两个 cpumask 最终一致、启动无回归。

## 参考链接

- lore thread（v2 1/3）: https://lore.kernel.org/all/20261123041209.382726-2-longman@redhat.com/
- v1 1/3: https://lore.kernel.org/all/20261121031329.240177-2-longman@redhat.com/
- 同系列 v2 2/3: https://lore.kernel.org/all/20261123041209.382726-3-longman@redhat.com/
