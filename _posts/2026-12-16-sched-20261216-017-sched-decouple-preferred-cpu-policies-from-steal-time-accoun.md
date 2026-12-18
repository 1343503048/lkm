---
id: sched-20261216-017
date: '2026-12-16'
subject: 'sched: decouple preferred CPU policies from steal-time accounting'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261216040428.1945148-1-ynorov@nvidia.com>
lore_url: https://lore.kernel.org/all/20261216040428.1945148-1-ynorov@nvidia.com/
authors:
- Yury Norov
maintainers_involved: []
current_version: v2
patch_series:
- version: v2
  msgid: <20261216040428.1945148-1-ynorov@nvidia.com>
  date: '2026-12-16'
  summary: 5 补丁 v2：preferred CPU 策略从 steal-time/paravirt 解耦，PREFERRED_CPU 仅依赖 SMP；新增加
    thermald 温度控制文档与实测
  review_outcome: 本日缓存仅收到 patch 4/5 与 5/5，无 review/维护者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched/cpufreq/thermal 维护者 review
  - 系列 patches 1/5-3/5 未在本日缓存，解耦对既有 paravirt/steal governor 行为影响无法完整评估
  - 与另一 v2 6 补丁 preferred CPU/hotplug 系列的关系需协调
  next_action: 作者回应 review，等待维护者确认 ABI/Kconfig 变更与 thermald 文档
contribution_opportunities:
- kind: testing
  description: 在真实 thermal/SMT/hotplug 场景验证 thermald 驱动 preferred CPU 的行为与回滞
- kind: review
  description: 核对 Kconfig 解耦、sysfs ABI 变更与 thermald XML 配置说明
- kind: discussion
  description: 就 preferred CPU 与 offlining/cgroup 策略关系提供用户侧反馈
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
related_articles: []
tags:
- thermal
- affinity
- cpufreq
title: 'sched: decouple preferred CPU policies from steal-time accounting'
layout: article
---

## TL;DR
Yury Norov 的 [PATCH v2 4/5] 与 5/5 把 preferred CPU 机制从 steal-time/paravirt 解耦：`PREFERRED_CPU` 改为仅依赖 `SMP`（不再要求 `HAVE_CPUTIME_STEAL`），sysfs ABI 描述改为通用的 "preferred for fair task placement"；5/5 新增 thermald 温度驱动示例文档，并在 8-vCPU virtme/KVM 客户机（Intel Core Ultra 7 268V）上验证 CPU0 保持 preferred、CPU1 在 80°C 取消、75°C 以下恢复，无 host thermal throttling。本日无 review。

## 背景与问题
此前 preferred CPU 机制绑定在 paravirtualized 环境的 steal governor 上：`CONFIG_PREFERRED_CPU` 依赖 `HAVE_CPUTIME_STEAL`，sysfs `preferred` 文档写明仅适用于 PV 环境、由 steal governor 根据 steal time 动态调整。作者指出在 PV 之外也有价值：例如 thermald 可随温度升高缩减 preferred CPU 集合、降温后恢复，使 fair 任务集中到更少 CPU 而不改 affinity、也不 offline CPU。部分 Qualcomm Android 设备（含 Nexus 6P）曾使用温度驱动 CPU offlining；preferred CPU 提供较弱但保留 affinity、避免 hotplug 转换的替代方案；若 pinned 任务或非 fair 任务导致 CPU 无法空闲，热策略仍可使用 CPU offlining 等更强控制。

## 技术方案
patch 4/5（`Documentation/ABI/testing/sysfs-devices-system-cpu`、`kernel/Kconfig.preempt`，+2/−8）：
- `/sys/devices/system/cpu/preferred` ABI 描述从「仅适用于 paravirtualized 环境、由 steal governor 根据 steal time 调整、在非 preferred CPU 上调度可能因底层物理 CPU 争抢而性能下降」简化为 `(RO) the list of CPUs preferred for fair task placement.`；
- `config PREFERRED_CPU` 依赖从 `depends on SMP && HAVE_CPUTIME_STEAL` 改为 `depends on SMP`；help 改为让用户空间或 kernel governor（如 steal governor）为 fair task placement 选择 preferred CPUs。
patch 5/5（新增 `Documentation/scheduler/preferred-cpu-thermal.rst` 并加入 `Documentation/scheduler/index.rst`，+89 行）：给出 thermald XML 配置示例——CPU0 保持 preferred（MinState=MaxState=1，无 trip），CPU1 冷却态反转（MinState=1 正常 preferred、MaxState=0 冷却态），package temperature 达 80°C 时 TargetState=0 清除 CPU1 preferred 状态，hysteresis 5°C，低于 75°C 恢复 MinState=1；说明如何运行 thermald（`--ignore-default-control --poll-interval=1 --config-file=...`）、SMT 系统应成对控制 core 的 siblings、CPU hotplug 会独立改变 preferred mask，以及 pinned/非 fair 任务下可用 CPU offlining 兜底。

## 版本演进与当前进展
*current_version: v2（2026-12-16，<20261216040428.1945148-1-ynorov@nvidia.com>）*。

- v2 系列 5 补丁；本日缓存仅收到 patch 4/5 与 patch 5/5，cover 与 patches 1-3/5 正文未获取到。
- 本日无 review 或维护者回帖，patch 4/5、5/5 带作者 Signed-off-by 与测试说明。

## Maintainer 意见与讨论焦点
- 本日缓存无维护者（sched/cpufreq/thermal）表态，也无 Reviewed-by/Acked-by 或 NAK。
- 潜在讨论点：把 `PREFERRED_CPU` 从 `HAVE_CPUTIME_STEAL` 解耦是否会改变既有 PV/steal governor 行为；sysfs ABI 文本/依赖变更需要 ABI 维护者确认；thermald 作为用户空间策略的边界（pinned/非 fair 任务需 offlining）。

## 合入评估
*likelihood=medium*。方向清晰且有完整文档与实测日志，但尚缺维护者 review，且缓存缺少系列大部分补丁。*blocking_issues*：① 缺 sched/cpufreq/thermal 维护者 review；② 系列 patches 1/5-3/5 未在本日缓存，解耦对既有 paravirt/steal governor 行为的影响无法完整评估；③ 与另一条 v2（6 补丁）preferred CPU/hotplug 系列的关系需协调。*next_action*：作者回应可能的 review，等待维护者确认 ABI/Kconfig 变更及 thermald 文档，并补齐系列其他补丁上下文。

## 效果评估
patch 5/5 给出 thermald 2.5.11 在八 vCPU virtme/KVM 客户机（Intel Core Ultra 7 268V，每个 vCPU 绑定独立 host CPU）的测试：thermald 使用转发的 host package temperature，staggered trip 46–58°C、2°C hysteresis，CPU0 全程 preferred，无 host thermal throttling。示例事件记录（时间/温度/ preferred CPUs）：
- ON t0 42°C → 0-7；ON t1 57°C → 0,7；ON t2 52°C → 0,6-7；ON t13 56°C → 0,7；ON t30 58°C → 0；
- OFF t90 49°C → 0,4-7；OFF t93 47°C → 0,3-7；OFF t102 45°C → 0,2-7；OFF t106 50°C → 0,4-7；OFF t107 45°C → 0,2-7。
这是功能/控制路径验证，未给出吞吐/延迟数字。

## 我可以参与的点
- **testing**：在真实笔记本/服务器热管理场景（不同 thermal sensor、SMT core、CPU hotplug 并发）验证 thermald 驱动 preferred CPU 的行为与温度回滞。
- **review**：核对 Kconfig 解耦、sysfs ABI 描述变更及文档中 thermald XML 配置的语义（尤其 MaxState/MinState 反转说明）。
- **discussion**：就 preferred CPU 与 CPU offlining、cgroup 策略的关系提供用户侧/发行版反馈。

## 参考链接
- patch 4/5: https://lore.kernel.org/all/20261216040428.1945148-5-ynorov@nvidia.com/
- patch 5/5: https://lore.kernel.org/all/20261216040428.1945148-6-ynorov@nvidia.com/
- v2 cover: https://lore.kernel.org/all/20261216040428.1945148-1-ynorov@nvidia.com/
