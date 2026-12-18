---
id: sched-20261123-019
date: '2026-11-23'
subject: 'sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261120051742.50358-1-fushuai.wang@linux.dev>
lore_url: https://lore.kernel.org/all/20261120051742.50358-1-fushuai.wang@linux.dev/
authors:
- Fushuai Wang
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: v3
patch_series:
- version: v1
  msgid: null
  date: '2026-11-09'
  summary: stopper 里重检 is_migration_disabled 后再 __migrate_task
  review_outcome: Shrikanth 追问复现
- version: v2
  msgid: <20261118065921.98260-1-fushuai.wang@linux.dev>
  date: '2026-11-18'
  summary: 补全竞态时序与 WARNING 栈
  review_outcome: Shrikanth Reviewed-by
- version: v3
  msgid: <20261120051742.50358-1-fushuai.wang@linux.dev>
  date: '2026-11-20'
  summary: 无代码改动，仅加注释；Suggested-by Peter
  review_outcome: 11-23 合入 tip/sched/urgent（f4eb2ace3efd），KTR Tested-by
upstream_commit: f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e
fixes_commit: 74699f56ebcf
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待随 sched/urgent 进入主线并考虑回合 stable
contribution_opportunities:
- kind: review
  description: 核对重检时序覆盖全部竞态窗口并检查其它 preferred-CPU 迁移窗口
- kind: testing
  description: 在 CONFIG_PREFERRED_CPU/virt steal_governor 其它架构跑 trinity 验证无告警
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 4
related_articles:
- sched-20261109-011
- sched-20261118-008
- sched-20261119-003
- sched-20261120-009
tags:
- core_sched
- preempt
title: 'sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-011-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-pu.html">sched-20261109-011</a>：Fushuai Wang 发 v1 修 `sched_non_preferred_cpu_push_stop()` 的 TOCTOU 竞态；Shrikanth 追问复现。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-008-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-pu.html">sched-20261118-008</a>：v2 发出，补全竞态时序与 WARNING 栈，Shrikanth 给 Reviewed-by。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-003-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-push.html">sched-20261119-003</a>：v3 评审/收敛。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-009-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-push.html">sched-20261120-009</a>：**v3 发出**——v2→v3 无代码改动，仅按建议给新增检查加注释；带 `Suggested-by: Peter Zijlstra`、`Reviewed-by: Shrikanth Hegde`、`Fixes: 74699f56ebcf`。处于可收取状态。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-019-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-push.html">sched-20261123-019</a>（今天）：**补丁已合入 tip/sched/urgent**——tip-bot 两次发合入通知（06:49 初版 commit `caf089159ed2852e935f4481e6e20ab9fddb7609`，17:44 rebase 后 commit `f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e`）。同日 kernel test robot（Lai, Yi）给出 `Tested-by: kernel test robot`「After this patch applied, the call trace cannot be reproduced.」；kernel test robot 另在 trinity 中报告 `is_migration_disabled(p)` 告警于 `set_task_cpu`（触发 commit `1fb28c664a` "virt/steal_governor: Enable the driver" 首次打开 CONFIG_PREFERRED_CPU），Shrikanth Hegde 指出症状与本修复一致，KTR 验证打上本补丁后无法复现，Shrikanth 确认「with the patch in sched/urgent already, all is well!!」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-011-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-pu.html">sched-20261109-011</a> / <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-008-sched-core-fix-a-toctou-bug-in-sched-non-preferred-cpu-pu.html">sched-20261118-008</a>）`sched_push_current_non_preferred_cpu()` 在 irq 上下文先查 `is_migration_disabled()` 再排队 stopper，而 `migrate_disable()` 在 `preempt_disable()` 段内才设 `p->migration_disabled = 1`，irq 可落在两者之间——排队时读到「尚未 migrate-disabled」的旧值，stopper 执行时任务却已 migrate-disabled，若仍 `__migrate_task()` 就触发 `set_task_cpu` 的 WARNING（复现栈见 v2：`set_task_cpu` ← `move_queued_task` ← `sched_non_preferred_cpu_push_stop`）。

今日新增的独立触发证据：kernel test robot 在 linus:master 的 trinity 测试（`i386-randconfig-2105-20261109`，QEMU i386 `-enable-kvm -cpu Haswell-noTSX,enforce,lm=off -smp 4 -m 4G`，`7.3.0-rc1-00053-g1fb28c664a19 #1 PREEMPT(full)`）中报出 `WARNING: kernel/sched/core.c:3422 at set_task_cpu+0xb7/0x180, CPU#3: migration/3/33`，栈为 `move_queued_task` → `__migrate_task` → `sched_non_preferred_cpu_push_stop`；报告附加分析指出直接触发 commit `1fb28c664a19df8d45a6afa04d28d102b04ea680 ("virt/steal_governor: Enable the driver")` 只是 Kconfig/Makefile 接线，真正效果是首次使能 `CONFIG_PREFERRED_CPU`，激活 `sched/core.c` 中原 `#ifdef CONFIG_PREFERRED_CPU` 下从未可达的位，应追责 `74699f56ebcf ("sched/core: Push current task from non preferred CPU")`。

## 技术方案

在 `sched_non_preferred_cpu_push_stop()` 里、`__migrate_task()` 之前重检 `!is_migration_disabled(p)`，使 migrate-disabled 任务不再进入迁移路径。v3 与 v2 相同（`kernel/sched/core.c` +7/-1），仅给该检查补说明竞态缘由的注释。今日合入的 tip-bot commit 正文同样描述：

```
    task context:                       IRQ context:
    migrate_disable()
        preempt_disable()
                                        is_migration_disabled()
        migration_disabled = 1
        preempt_enable()
```

因此需在 stopper 的 `sched_non_preferred_cpu_push_stop()` 中重新检查 `is_migration_disabled()`。本轮无新代码，为 v3 的合入落定。

## 版本演进与当前进展

*current_version: v3（2026-11-20，`<20261120051742.50358-1-fushuai.wang@linux.dev>`，单补丁）*。

- **v1**（`<20261109013952.71400-1-fushuai.wang@linux.dev>`）：stopper 里重检 `is_migration_disabled()` 后再 `__migrate_task()`；Shrikanth 追问复现。
- **v2**（`<20261118065921.98260-1-fushuai.wang@linux.dev>`）：补全竞态时序与 WARNING 栈；Shrikanth Reviewed-by。
- **v3**（`<20261120051742.50358-1-fushuai.wang@linux.dev>`）：无代码改动，仅加注释；Suggested-by Peter Zijlstra。
- **2026-11-23（今天）**：合入 `tip/sched/urgent`（初版 `caf089159ed2852e935f4481e6e20ab9fddb7609`，rebased `f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e`），获 KTR Tested-by（调用栈不可复现），并确认覆盖 `virt/steal_governor` 启用后 trinity 触发的 `set_task_cpu` 告警。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：`Suggested-by`（提出重检方案），并在 tip 中 Signed-off-by；**Ingo Molnar** 将其合入 sched/urgent 分支。
- **Shrikanth Hegde（IBM，评审）**：此前 `Reviewed-by`；今日把新的 trinity `set_task_cpu` 告警关联到本修复并确认 sched/urgent 已有补丁即全部正常。
- **kernel test robot（0day）**：给出 `Tested-by: kernel test robot`，确认打补丁后 call trace 不再复现；并在 `virt/steal_governor` 告警线程验证同一结论。
- 无 NAK、无未决分歧。

## 合入评估

*likelihood=merged*。补丁已进入 `tip/sched/urgent`（rebased 后 commit `f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e`），带 Peter Suggested-by、Shrikanth Reviewed-by、KTR Tested-by，并关闭了 trinity 在启用 `CONFIG_PREFERRED_CPU` 后的 `set_task_cpu` 告警。*blocking_issues*：无。*next_action*：等待其随 sched/urgent 进入 Linus 主线并考虑回合 stable（`Fixes: 74699f56ebcf`）。

## 效果评估

正确性修复；测试证据：

- v3 作者给出的 v7.4.0-rc1 上的 WARNING 复用栈作为复现证据。
- kernel test robot：`After this patch applied, the call trace cannot be reproduced.`（`Tested-by: kernel test robot`）。
- trinity i386 QEMU 告警（`set_task_cpu` 的 `is_migration_disabled(p)`，sched/core.c:3422）：打上本补丁后无法复现。
- 无量化性能数据。

## 我可以参与的点

- **review**：核对重检 `is_migration_disabled()` 的时序是否覆盖「排队后、stopper 前」的全部竞态窗口，以及注释准确性；检查 `#ifdef CONFIG_PREFERRED_CPU` 下是否还有其它类似迁移窗口。
- **testing**：在启用 `CONFIG_PREFERRED_CPU`（含 virt/steal_governor）的其它架构上跑 trinity/高 migrate_disable 负载，确认无 `set_task_cpu` 告警；并在 stable 分支回归。

## 参考链接

- lore thread（v3）: https://lore.kernel.org/all/20261120051742.50358-1-fushuai.wang@linux.dev/
- tip-bot（初版合并）: https://lore.kernel.org/all/179538776083.92412.4311246927428883759.tip-bot2@tip-bot2/
- tip-bot（rebased 合并）: https://lore.kernel.org/all/179542706288.92412.84584826758213671.tip-bot2@tip-bot2/
- kernel test robot Tested-by: https://lore.kernel.org/all/awPYLifFxp2EnSHx@ly-workstation/
- trinity set_task_cpu 告警报告: https://lore.kernel.org/all/202611230353.1fedceba-lkp@intel.com/
