---
id: sched-20261123-012
date: '2026-11-23'
subject: '[linus:master] [virt/steal_governor]  1fb28c664a: WARNING:at_kernel/sched/core.c:#set_task_cpu'
subsystem: sched
type: bug
status: merged_tip
severity: medium
thread_root_msgid: <202611230353.1fedceba-lkp@intel.com>
lore_url: https://lore.kernel.org/all/202611230353.1fedceba-lkp@intel.com/
authors: []
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e
fixes_commit: null
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 TOCTOU 修复随 sched/urgent 进入主线并考虑 stable 回合，关注其余 preferred-CPU 路径
contribution_opportunities:
- kind: testing
  description: 在启用 CONFIG_PREFERRED_CPU/virt steal_governor 的其它架构配置上验证告警消除且推离功能正常
- kind: review
  description: 核对 steal_governor Kconfig 与其余 preferred-CPU 路径是否还有未覆盖迁移窗口
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 4
related_articles:
- sched-20261120-009
tags:
- affinity
- preempt
title: '[linus:master] [virt/steal_governor]  1fb28c664a: WARNING:at_kernel/sched/core.c:#set_task_cpu'
layout: article
---

## TL;DR

Intel 0day（kernel test robot）在 linus:master 上报告 `WARN_ON_ONCE` 风格告警 `is_migration_disabled(p)`：`WARNING: kernel/sched/core.c:3422 at set_task_cpu+0xb7/0x180, CPU#3: migration/3/33`，触发 commit 标为 `1fb28c664a19df8d45a6afa04d28d102b04ea680 ("virt/steal_governor: Enable the driver")`。报告的 LLM 附加分析指出该 commit 只是 Kconfig/Makefile 接线，真正效果是首次打开 `CONFIG_PREFERRED_CPU`，激活了 `sched/core.c` 中原 `#ifdef CONFIG_PREFERRED_CPU` 下从未可达的代码，应怪罪 `74699f56ebcf ("sched/core: Push current task from non preferred CPU")`。Shrikanth Hegde 判断症状与 tip 中已合入的 TOCTOU 修复（`sched_non_preferred_cpu_push_stop()` 在 `__migrate_task()` 前重检 `is_migration_disabled()`）相似，kernel test robot 验证打上该补丁后无法复现；Shrikanth 确认「with the patch in sched/urgent already, all is well!!」。

## 背景与问题

报告环境（均来自邮件正文）：

- 触发 commit：`1fb28c664a19df8d45a6afa04d28d102b04ea680 ("virt/steal_governor: Enable the driver")`（linus:master），`[test failed on linux-next/master 909ef7a9a30fa139e69e555e3606680f5cca7726]`。
- testcase：`trinity`，`trinity-i386-abe9de86-1_20230429`，runtime 300s，group-00，nr_groups 5。
- 配置/机器：`i386-randconfig-2105-20261109`，gcc-14，qemu-system-i386 `-enable-kvm -cpu Haswell-noTSX,enforce,lm=off -smp 4 -m 4G`；内核 `7.3.0-rc1-00053-g1fb28c664a19 #1 PREEMPT(full)`。
- 告警：`------------[ cut here ]------------` / `is_migration_disabled(p)` / `WARNING: kernel/sched/core.c:3422 at set_task_cpu+0xb7/0x180, CPU#3: migration/3/33`；`Stopper: sched_non_preferred_cpu_push_stop+0x0/0x120 <- sched_push_current_non_preferred_cpu (sched/core.c:11340)`；EIP `set_task_cpu (sched/core.c:3422)`。
- 栈：`move_queued_task (sched/core.c:2596)` ← `__migrate_task (sched/core.c:2644)` ← `sched_non_preferred_cpu_push_stop (sched/core.c:11292)` ← `cpu_stopper_thread` ← `smpboot_thread_fn` ← `kthread`（运行在 migration/3 stopper 线程）。

报告的附加分析说明：该 commit 仅增加 STEAL_GOVERNOR 驱动的 Kconfig/Makefile 接线，不含调度逻辑；其效果是首次使能 `CONFIG_PREFERRED_CPU`，从而激活 `kernel/sched/core.c` 中 `#ifdef CONFIG_PREFERRED_CPU` 下此前不可达的 preferred CPU 推离代码，应追责 `74699f56ebcf ("sched/core: Push current task from non preferred CPU")`。这正是当日在 tip/sched/urgent 合入的 `sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()`（Fushuai Wang）修复的同一竞态：`sched_push_current_non_preferred_cpu()` 在 IRQ 上下文中检查 `is_migration_disabled()` 后再排队 stopper，但 `migrate_disable()` 在 `preempt_disable()` 段内才设置 `p->migration_disabled = 1`，IRQ 可落在两者之间，导致 stopper 执行 `__migrate_task()` 时任务已经 migrate-disabled。

## 技术方案

本邮件为告警报告，无新补丁。解决路径来自已经在 tip/sched/urgent 中的 TOCTOU 修复：在 `sched_non_preferred_cpu_push_stop()` 中、`__migrate_task()` 之前重新检查 `!is_migration_disabled(p)`，若已 migrate-disabled 则跳过迁移。

今日讨论的推进：

- Shrikanth Hegde 回帖指出「Symptoms seems to be similar」，并给出现成补丁链接：`https://lore.kernel.org/all/179538776083.92412.4311246927428883759.tip-bot2@tip-bot2/`（tip-bot 合入 `sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()`，commit `caf089159ed2852e935f4481e6e20ab9fddb7609`）。
- kernel test robot 回复：「With this patch applied, issue cannot be reproduced.」
- Shrikanth Hegde 确认：「Thanks for confirming. With the patch in sched/urgent already, all is well!!」

## 版本演进与当前进展

*current_version: null（告警报告，无新补丁）*。11-23 报告发出；同日 Shrikanth 关联到 tip/sched/urgent 的 TOCTOU 修复，kernel test robot 验证补丁可消除复现，讨论收敛为「已被现有 sched/urgent 修复覆盖」。

## Maintainer 意见与讨论焦点

- **kernel test robot（0day，报告者/测试者）**：报告 trinity 触发 `set_task_cpu` 的 `is_migration_disabled(p)` 告警；确认套用已有 TOCTOU 修复后无法复现。
- **Shrikanth Hegde（IBM）**：识别出与 tip-bot 合入的 TOCTOU 修复同一症状并给出链接；确认 sched/urgent 已有该修复即一切正常。
- 无维护者在本线程新增分歧；报告中的 LLM 分析把责任 commit 指向 `74699f56ebcf` 而非 `1fb28c664a`，提醒维护者注意「enable 驱动」暴露了 preferred-CPU 路径的既有竞态。

## 合入评估

*likelihood=merged*。该告警由已合入 tip/sched/urgent 的 `sched/core: Fix a TOCTOU bug in sched_non_preferred_cpu_push_stop()` 修复（commit `f4eb2ace3efdd8b6e3b0946bbd316166edb1a51e`，初版 `caf089159ed2852e935f4481e6e20ab9fddb7609`），0day 已验证打补丁后不可复现。*blocking_issues*：无。*next_action*：无需新动作，等待该修复随 sched/urgent 进入主线并考虑 stable 回合；可关注 `virt/steal_governor` 启用后是否还有其它 preferred-CPU 路径问题。

## 效果评估

无性能数据。效果为消除 trinity 在 `i386-randconfig` + QEMU i386 下运行约 61 秒时触发的 `set_task_cpu` 告警（栈 `sched_non_preferred_cpu_push_stop` → `__migrate_task` → `move_queued_task` → `set_task_cpu`）；kernel test robot 确认打上 TOCTOU 修复后无法复现。

## 我可以参与的点

- **testing**：在启用 `CONFIG_PREFERRED_CPU`（含 `virt/steal_governor` 驱动）的其它架构/配置上跑 trinity 或高 migrate_disable 负载，确认同一告警不再出现且 preferred-CPU 推离功能正常。
- **review**：核对 `virt/steal_governor` 的 Kconfig 选择 `PREFERRED_CPU` 是否需要补充 Kconfig 依赖/说明，以及 `sched_non_preferred_cpu_push_stop()` 修复在其它 `#ifdef CONFIG_PREFERRED_CPU` 路径是否还有未覆盖的迁移窗口。

## 参考链接

- lore thread（0day 报告）: https://lore.kernel.org/all/202611230353.1fedceba-lkp@intel.com/
- Shrikanth 指向 TOCTOU tip-bot: https://lore.kernel.org/all/7446f558-5cbe-4efc-b6bb-686d0dca9f42@linux.ibm.com/
- kernel test robot 确认补丁后不可复现: https://lore.kernel.org/all/awPT3mE4ShWUTw7H@ly-workstation/
- Shrikanth 确认已修复: https://lore.kernel.org/all/ad8f4ed1-2b06-4bbf-8c4c-96043071bcf3@linux.ibm.com/
- TOCTOU 修复 tip-bot（初版）: https://lore.kernel.org/all/179538776083.92412.4311246927428883759.tip-bot2@tip-bot2/
