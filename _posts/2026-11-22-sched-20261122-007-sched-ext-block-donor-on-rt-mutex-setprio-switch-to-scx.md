---
id: sched-20261122-007
date: '2026-11-22'
subject: 'sched_ext: Block donor on rt_mutex_setprio() switch to SCX'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261122042605.2996910-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261122042605.2996910-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261122042605.2996910-1-penghuang@google.com>
  date: '2026-11-22'
  summary: rt_mutex_setprio 切向 ext 类前经 scx_prepare_class_switch 阻断 retained donor
  review_outcome: 暂无 review
upstream_commit: null
fixes_commit: be8be8acb268
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 历史同路径曾被 Peter NAK，需确认本方案满足「别乱撒钩子」
  next_action: 等待 Peter/Tejun review，必要时说明与 __setscheduler_class() 方案的取舍
contribution_opportunities:
- kind: review
  description: 评估 scx_prepare_class_switch hook 是否回应 Peter 此前异议，或提类切换处统一处理替代方案
generated_at: '2026-11-23T01:00:00+08:00'
source_email_count: 1
related_articles: []
tags:
- sched_ext
- proxy_execution
title: 'sched_ext: Block donor on rt_mutex_setprio() switch to SCX'
layout: article
---

## TL;DR

Peng Huang 补 sched_ext 代理 donor 清理的一处遗漏：`scx_prepare_setscheduler()` 和 `scx_root_enable_workfn()` 都会在进入 sched_ext 前阻断 retained proxy donor，但 `rt_mutex_setprio()` 在 PI deboost 把受阻 RT/DL donor 交回 `ext_sched_class` 时漏掉了这一步。修复把 `scx_block_proxy_donor()` 经 `scx_prepare_class_switch()` 暴露，并在 `rt_mutex_setprio()` 切向 ext 类时调用（`Fixes: be8be8acb268`）。

## 背景与问题

sched_ext 既有的约定是不把 blocked task 未经 sched_ext 准入就跨调度类携带。`scx_prepare_setscheduler()` 与 `scx_root_enable_workfn()` 都在进入 sched_ext 前阻断 retained proxy donor；但 `rt_mutex_setprio()` 在 PI 优先级提升后的 deboost 把一个仍处于 blocked 状态的 RT/DL donor 交回 `ext_sched_class` 时，缺了这次清理，会把这个「queued+blocked」的 donor 直接交给 BPF 调度器。

## 技术方案

在 ext.h 里通过 `scx_prepare_class_switch()` 暴露 `scx_block_proxy_donor()`，并在 `rt_mutex_setprio()` 里、`sched_change` 之前将任务切换到 `ext_sched_class` 时调用它。因 `rt_mutex_setprio()` 已更新过 `rq->clock`，直接调 `scx_block_proxy_donor()` 与 `scx_prepare_setscheduler()` 对齐，避免重复时钟更新。并在 `scx_block_proxy_donor()` 上补 `lockdep_assert_held(&p->pi_lock)` / `lockdep_assert_rq_held(rq)` 断言。

## 版本演进与当前进展

*current_version: v1（2026-11-22，`<20261122042605.2996910-1-penghuang@google.com>`）*。当日发出，暂无 review。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。值得注意的是，该补丁与 11-12 Tao Cui 的同路径补丁（"sched_ext: Block a retained donor before PI deboost routes it back to sched_ext"，`Fixes` 同为 be8be8acb268，见 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-001-sched-ext-fix-entry-path-contract-breaks-in-core-c.html">sched-20261112-001</a>）针对同一 `rt_mutex_setprio()` 遗漏；Peter Zijlstra 对后者曾明确 NAK（「sprinkling magic hooks…So no」），因两者同样在 `rt_mutex_setprio()` 里加钩子，本补丁是否会遭遇相似质疑有待观察。

## 合入评估

*likelihood=medium*。定位正确且带 `Fixes:`，但当日无 review；且该路径此前有维护者 NAK 的历史（Peter 主张改 `__setscheduler_class()` 修根因），本次改法虽有 `scx_prepare_class_switch()` 收拢，仍可能面临「是否应在类切换处统一处理」的追问。*blocking_issues*：无当日 review；历史上同路径曾被 Peter NAK，需确认本方案是否满足其「别乱撒钩子」的要求。*next_action*：等待 Peter/Tejun 评review，必要时说明与 `__setscheduler_class()` 方案的取舍。

## 效果评估

无量化数据；属正确性修复（阻断 PI deboost 交回 sched_ext 的 retained donor），作者未附测试数据。

## 我可以参与的点

- **review**：评估本补丁的 `scx_prepare_class_switch()` hook 是否足以回应 Peter 此前「不要在 `rt_mutex_setprio()` 撒钩子、应修 `__setscheduler_class()`」的异议；若否，可协助提出在类切换处统一处理的替代方案。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261122042605.2996910-1-penghuang@google.com/
