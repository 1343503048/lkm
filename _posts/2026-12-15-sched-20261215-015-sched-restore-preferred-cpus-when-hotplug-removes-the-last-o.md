---
id: sched-20261215-015
date: '2026-12-15'
subject: 'sched: restore preferred CPUs when hotplug removes the last one'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261215022449.1757605-1-ynorov@nvidia.com>
lore_url: https://lore.kernel.org/all/20261215022449.1757605-1-ynorov@nvidia.com/
authors:
- Yury Norov
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <20261113184257.621707-1-ynorov@nvidia.com>
  date: '2026-11-13'
  summary: 7 补丁系列：hotplug 移除最后一颗 preferred CPU 时恢复 preferred 集合（patch 2/7）
  review_outcome: Shrikanth 建议日志用 pr_warn；Yury 拒绝（notice 语义）
- version: v2
  msgid: <20261215022449.1757605-1-ynorov@nvidia.com>
  date: '2026-12-15'
  summary: 6 补丁系列；patch 2/6 在 sched_cpu_deactivate() 中 cpu_preferred_mask 为空时 reset_preferred_cpumask()
    + pr_notice，补 Fixes 4ee29b029058，不依赖 steal governor
  review_outcome: v2 刚发出（本日缓存仅 cover 与 patch 2/6），无 review 意见
upstream_commit: null
fixes_commit: 4ee29b029058
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 本日缓存缺系列其余 5 补丁与 v1->v2 完整 changelog
  - 无维护者 review
  - reset_preferred_cpumask 与 steal governor 对 mask 的并发管理/锁一致性未确认
  - 无 hotplug 复现测试与负载均衡回归数据
  - sched_cpu_deactivate 调用位置的锁/状态机顺序需复核
  next_action: 等待 sched 维护者评审；作者补齐系列上下文与 hotplug 复现测试，确认日志级别与 Fixes 后推进
contribution_opportunities:
- kind: testing
  description: 少量 preferred CPU 系统依次 offline 最后一颗，验证 mask 重置与 fair LB 恢复、dmesg notice；验证
    CONFIG_PREFERRED_CPU=n 无影响
- kind: testing
  description: 与 steal governor 交互（concurrent offline/online 与 governor 重启）确认 reset
    不竞争/重复
- kind: review
  description: 核对 sched_cpu_deactivate() 调用位置锁/状态机顺序与 reset_preferred_cpumask 在 hotplug
    上下文的安全性
- kind: discussion
  description: 确认 notice 日志级别是否满足维护者并请求补全系列上下文，讨论 governor 管理职责边界
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261119-011
- sched-20261120-019
tags:
- affinity
- topology
title: 'sched: restore preferred CPUs when hotplug removes the last one'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-011-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261119-011</a>：Yury Norov 的 7 补丁系列 patch 2/7 在 hotplug 移除最后一颗 preferred CPU 时恢复集合；Shrikanth Hegde 建议日志用 `pr_warn`。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a>：**Yury 拒绝 `pr_warn`**——「Warning 暗示需要用户调查的异常，Notice 才是值得注意但正常的事」；从调度视角这是完全可恢复情形，消息本就是描述它，没什么好 warn 的。
- sched-20261215（今天）：**v2 发出（系列缩为 6 补丁，本日缓存收到 patch 2/6 `<20261215022449.1757605-3-ynorov@nvidia.com>`，cover `<20261215022449.1757605-1-ynorov@nvidia.com>`）**——在 `sched_cpu_deactivate()` 路径中（`set_cpu_active(cpu, false)` 之后）新增：`#ifdef CONFIG_PREFERRED_CPU` 下若 `cpumask_empty(cpu_preferred_mask)` 则调用 `reset_preferred_cpumask()` 并 `pr_notice("sched: last preferred CPU%u offlined; make all active CPUs preferred\n", cpu)`，不再依赖 steal governor 在模块侧恢复；带 `Fixes: 4ee29b029058 ("sched/fair: Load balance only among preferred CPUs")`。作者说明动机：下线最后一颗 preferred CPU 会让 `cpu_preferred_mask` 为空、正常 fair 负载均衡停止，可能留下 idle CPU 而任务仍在排队；当前 steal governor 是唯一会修改该 mask 的模块，它会重置 mask 以镜像 active cpumask，但设计上允许其它 preferred cpumask 管理者，依赖可加载模块维护核心数据结构一致性一般不值得。v2 刚发出，本日缓存无 review 意见。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-011-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261119-011</a>、<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a>）preferred CPU（`cpu_preferred_mask`）是 fair 负载均衡的候选范围（`Fixes: 4ee29b029058 ("sched/fair: Load balance only among preferred CPUs")` 引入）：只在这些 preferred CPU 之间做正常 fair 负载均衡。当 CPU hotplug 把最后一颗 preferred CPU 下线后，`cpu_preferred_mask` 会为空，导致正常 fair 负载均衡停止——即使仍有任务排队、仍有活跃 CPU 空闲，调度器也无法在它们之间均衡。

目前唯一会修改该 mask 的模块是 steal governor（可加载模块），它会在这种情况下把 mask 重置为镜像 active cpumask；但作者指出设计上允许其它 preferred cpumask 管理者存在，让核心数据结构的一致性依赖一个可加载模块并不合理。v1（7 补丁）已在 patch 2/7 中尝试处理该情形，并就日志级别与 Shrikanth Hegde 有过一轮讨论（Yury 坚持用 notice 而非 warning）。

## 技术方案

**v2 patch 2/6（今天，`kernel/sched/core.c`，+8 行）**：

```c
 	set_cpu_active(cpu, false);
 
+#ifdef CONFIG_PREFERRED_CPU
+	if (cpumask_empty(cpu_preferred_mask)) {
+		reset_preferred_cpumask();
+		pr_notice("sched: last preferred CPU%u offlined; make all active CPUs preferred\n",
+			  cpu);
+	}
+#endif
+
 	/*
 	 * From this point forward, this CPU will refuse to run any task that
 	 * is not: migrate_disable() or KTHREAD_IS_PER_CPU, and will actively
```

- 在 `sched_cpu_deactivate()` 中 `set_cpu_active(cpu, false)` 之后检查 `cpu_preferred_mask` 是否为空，为空则 `reset_preferred_cpumask()` 把所有剩余活跃 CPU 重新设为 preferred；不依赖 steal governor 的恢复。
- 日志保持 `pr_notice`（延续 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a> 的结论：这是正常可恢复情形，不适合 `pr_warn`）。
- `Fixes: 4ee29b029058 ("sched/fair: Load balance only among preferred CPUs")`。
- 系列从 v1 的 7 补丁缩为 v2 的 6 补丁（本日缓存仅收到 patch 2/6 与 cover，其余补丁正文未获取到；v1 其余补丁细节也未在本日缓存中获取到）。

## 版本演进与当前进展

*current_version: v2（2026-12-15，cover `<20261215022449.1757605-1-ynorov@nvidia.com>`，6 补丁中的 patch 2/6 `<20261215022449.1757605-3-ynorov@nvidia.com>`）*。

- v1（2026-11-13，`<20261113184257.621707-1-ynorov@nvidia.com>`，7 补丁）：patch 2/7 在 hotplug 移除最后一颗 preferred CPU 时恢复集合；Shrikanth 建议日志用 `pr_warn`，Yury 拒绝、坚持 notice 语义（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-011-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261119-011</a>、<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a>）。
- **v2（2026-12-15，今天）**：系列缩为 6 补丁；patch 2/6 明确在 `sched_cpu_deactivate()` 中当 `cpu_preferred_mask` 为空时 `reset_preferred_cpumask()` 并打 notice，补 `Fixes:` tag；作者说明「不依赖 steal governor」的设计理由。本日缓存无 review 回复。

## Maintainer 意见与讨论焦点

- **本日缓存无维护者或评审者回复**。
- **历史意见（v1 轮次）**：Shrikanth Hegde 建议日志用 `pr_warn`（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-011-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261119-011</a>）；Yury 从语义上区分 warning（异常、可能需用户调查）与 notice（值得注意但正常），主张该 hotplug 恢复属后者，维持 notice（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-019-sched-restore-preferred-cpus-when-hotplug-removes-the-last-o.html">sched-20261120-019</a>）。v2 补丁仍为 `pr_notice`。
- **未解决/待讨论点**：① `CONFIG_PREFERRED_CPU` 下 `reset_preferred_cpumask()` 的语义与 steal governor 同时管理 mask 时的并发/一致性（两者都可能写 mask，是否有锁/是否重复恢复）；② 在 `sched_cpu_deactivate()` 中 `set_cpu_active` 之后调用是否符合 hotplug 状态机顺序（`cpu_active_mask` 尚未完全清除时的可见性）；③ 仅 patch 2/6 在本日缓存、系列其余 5 补丁与 v1→v2 的变化未在本日缓存中获取到；④ 无可用 hotplug 复现测试数据。

## 合入评估

*likelihood=unknown*。v2 patch 2/6 本身逻辑清晰（8 行、带 `Fixes:`），且延续了 v1 已讨论过的 notice 日志结论；但本日缓存仅有 cover 与 patch 2/6，系列其余补丁与 v1→v2 的完整改动未获取到，缺维护者 review，也缺复现/回归测试数据，因此无法给出高于 unknown 的判断。

*blocking_issues*：① 本日缓存缺系列其余 5 补丁与 v1→v2 完整 changelog；② 无维护者 review；③ `reset_preferred_cpumask()` 与 steal governor 对 mask 的并发管理/锁一致性未确认；④ 无 hotplug 复现测试与负载均衡回归数据；⑤ `CONFIG_PREFERRED_CPU` 启用时 `sched_cpu_deactivate()` 路径的锁/状态机顺序需维护者复核。*next_action*：等待 sched 维护者评审，作者补齐系列上下文与复现测试（最后一颗 preferred CPU offline 后 fair LB 在其他 CPU 间恢复）；确认日志级别与 `Fixes` tag 完整性后推进。

## 效果评估

本日无性能数据。补丁预期效果：最后一颗 preferred CPU offline 时，不再依赖 steal governor 模块，`cpu_preferred_mask` 会被重置为所有剩余 active CPU，从而恢复 fair 负载均衡，避免「CPU 空闲但有任务排队」的假性不平衡；这是设计预期（作者文字描述），本日缓存无复现/定量数据支撑。

## 我可以参与的点

- **testing**：构造只有少量 preferred CPU 的系统（或通过 preferred CPU 管理接口/steal governor 设置），依次 offline 最后一颗 preferred CPU，验证 `cpu_preferred_mask` 被重置为 active cpumask、fair LB 在其它 CPU 间恢复、不再出现任务排队而 CPU idle；同时验证 `CONFIG_PREFERRED_CPU=n` 时无影响。把 dmesg 中的 `sched: last preferred CPU%u offlined; make all active CPUs preferred` 与结果回帖。
- **testing**：在同时启用 steal governor 的场景下测试 hotplug 与 governor 的交互（重启 governor、concurrent offline/online），确认 `reset_preferred_cpumask()` 不会与模块侧恢复竞争或重复。
- **review**：核对 `sched_cpu_deactivate()` 中调用位置（`set_cpu_active` 之后、`migration_cpu_stop` 之前）的锁与 CPU hotplug 状态机顺序，以及 `reset_preferred_cpumask()` 在 hotplug 上下文中的实现安全性（是否需要 `cpus_read_lock`、是否用 `cpu_active_mask` 还是 `cpu_online_mask`）。
- **discussion**：在列表确认 notice 日志级别是否满足所有维护者（Shrikanth 此前倾向 warn），并请求补全系列其余补丁上下文（本日缓存只有 2/6）；如需要可建议把此修复与 steal governor 的管理职责边界写进文档。

## 参考链接

- v2 cover: https://lore.kernel.org/all/20261215022449.1757605-1-ynorov@nvidia.com/
- v2 patch 2/6: https://lore.kernel.org/all/20261215022449.1757605-3-ynorov@nvidia.com/
- v1 patch（旧）: https://lore.kernel.org/all/20261113184257.621707-1-ynorov@nvidia.com/
- tip-bot commit / stable backport: 未获取到
