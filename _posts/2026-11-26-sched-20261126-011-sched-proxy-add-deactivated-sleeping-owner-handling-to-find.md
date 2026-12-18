---
id: sched-20261126-011
date: '2026-11-26'
subject: 'sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261023220431.1106611-1-jstultz@google.com>
lore_url: https://lore.kernel.org/all/CANDhNCrZZAOnuNHjzDSGFDZq97twR9XkbJH77fP10hP4EcYaHw@mail.gmail.com/
authors:
- John Stultz
maintainers_involved: []
current_version: v33
patch_series:
- version: v33
  msgid: <20261023220431.1106611-8-jstultz@google.com>
  date: '2026-10-23'
  summary: 7/7：find_proxy_task() 处理 deactivated（sleeping）owner；作者预告下一版会在 proxy_set_task_cpu()
    下游调用 migrate_task_rq() 并放宽 migrate_task_rq_dl() 检查
  review_outcome: K Prateek 确认 !task_on_migrating(p) && p->is_blocked 覆盖所有 case；John
    11-26 表示将补 migrate_task_rq() 与调整 migrate_task_rq_dl()
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 下一版 patchset 未发出
  - migrate_task_rq_dl() 放宽检查的新补丁未 review
  - 7/7 的 DL 带宽/状态竞态未在代码中闭环
  next_action: 作者发出含 migrate_task_rq() 调用与 migrate_task_rq_dl() 调整的下一版，Juri/K Prateek
    评审
contribution_opportunities:
- kind: review
  description: 审阅 proxy_set_task_cpu() 下游调用 migrate_task_rq() 的时机与锁要求
- kind: review
  description: 审阅 migrate_task_rq_dl() 放宽检查后对 DL 带宽记账的影响
- kind: testing
  description: 用 proxy-exec + SCHED_DEADLINE 混合负载测试 sleeping-owner 迁移路径
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 1
related_articles:
- sched-20261024-001
- sched-20261025-010
- sched-20261026-006
- sched-20261027-010
- sched-20261029-009
- sched-20261030-020
tags:
- proxy_execution
- deadline
title: 'sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>：John Stultz 的 proxy execution 第 5 阶段「Sleeping Owner Handling」v33（7 补丁），聚合 PSI 状态、远程 tick 改用 `rq->donor`、无 owner 激活 blocked donor、proxy 链循环检测等修复；Peter Zijlstra、Andrea Righi、Kayra Cizmeci 密集 review，仍属 RFC。
- <a class="article-ref" href="/lkm/2026/10/25/sched-20261025-010-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261025-010</a>：Kayra 对 5/7（链循环停用）补问是否缺 `Fixes` 标签（建议 `7de9d4f94638`）。
- <a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>：K Prateek Nayak 密集 review 1/3/4/7 补丁；核心新问题：7/7 sleeping-owner 处理在 `rq_lock`+RCU 下 get/put 是否必要、`TASK_WAKING` 与激活间的竞态、DL 带宽用 `dl_non_contending` 判断残留带宽是否充分。
- <a class="article-ref" href="/lkm/2026/10/27/sched-20261027-010-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261027-010</a>：Kayra 再提 7/7 是否也需覆盖 `sched_delayed` 任务（给出 `proxy_enqueue_on_owner()` → `block_task()` → `dequeue_task_fair()` 可能只置 `sched_delayed` 的链路）。
- <a class="article-ref" href="/lkm/2026/10/29/sched-20261029-009-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261029-009</a>：K Prateek 回 Juri Lelli：ACK `!task_on_migrating(p) && p->is_blocked` 应已覆盖所有 case，并指出 `dl_task_offline_migration()` 迁移被节流任务的方式值得留意。
- <a class="article-ref" href="/lkm/2026/10/30/sched-20261030-020-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261030-020</a>：Tejun Heo 对 1/7（PSI 标志保留）给出 `Tested-by` 并证实该补丁还修掉一个不依赖 proxy-exec 即可触发的 PSI 告警路径。
- sched-20261126（今天）：John Stultz 回复 Juri Lelli 与 K Prateek Nayak（为其缺席讨论致歉）——他正在做的下一版 patchset 中会有一处改动在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，部分回应 Andrea 最初的关切；并准备再加一枚补丁放宽 `migrate_task_rq_dl()` 的检查，避免因 `p->is_blocked && !task_on_rq_migrating(p)` 提前 bail out（按 Juri/K Prateek 的建议）。当日无新版本发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a> → 20261026-006 → 20261029-009）proxy execution 第 5 阶段处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：需在 owner 唤醒时重新激活挂在它上面的 waiter 树，waiter 还可嵌套、需额外列表规避级联递归。7/7 补丁给 `find_proxy_task()` 加入 deactivated（sleeping）owner 的查找处理。此前开放的讨论包括：Kayra 担心 delayed 任务的覆盖、K Prateek 质疑 `rq_lock`+RCU 下 get/put 的必要性与 `TASK_WAKING` 竞态、以及 DL 带宽记账（用 `dl_non_contending` 判断残留带宽是否充分）——后者延伸出「`migrate_task_rq_dl()` 在 `p->is_blocked && !task_on_rq_migrating(p)` 时提前退出」这一具体点，Andrea 最早提出关切。

## 技术方案

（承接 v33 的 7/7 补丁）7/7 `sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()`：在 `find_proxy_task()` 中处理已停用的睡眠 owner（owner 唤醒时重新激活 waiter 树）。今日无代码变更，进展是作者对后续版本计划的口头说明：

- 正在编写的下一版 patchset 里有一处改动，会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`（部分回应 Andrea 最初的关切）；
- 将再加一枚补丁，放宽 `migrate_task_rq_dl()` 的检查，不再因 `p->is_blocked && !task_on_rq_migrating(p)` 提前 bail out（按 Juri Lelli 与 K Prateek Nayak 的建议）。

## 版本演进与当前进展

*current_version: v33（2026-10-23，`<20261023220431.1106611-8-jstultz@google.com>`，7 补丁）*。

- 10-24 至 10-30：v33 经历 Peter/Andrea/Kayra/K Prateek/Tejun 多轮 review；1/7 获 Tejun `Tested-by`；7/7 的 `sched_delayed` 覆盖疑问经 K Prateek 的 `!task_on_migrating(p) && p->is_blocked` 确认收敛。
- 11-26（今天）：作者 John Stultz 回帖说明下一版将补 `migrate_task_rq()` 调用并新增放宽 `migrate_task_rq_dl()` 检查的补丁；下一版尚未发出。

## Maintainer 意见与讨论焦点

- **John Stultz（作者）**：致歉缺席前轮讨论；表示将把 Juri/K Prateek 对 `migrate_task_rq_dl()` 的建议写进下一版，并称 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 可部分回应 Andrea 的原始关切。
- 今日无维护者新回复（Juri Lelli、K Prateek Nayak 均为被致意对象，未在缓存中发声）。
- 此前未解决/延续的焦点：DL 带宽记账与 `migrate_task_rq_dl()` 的提前退出条件（`p->is_blocked && !task_on_rq_migrating(p)`）；WAITING 状态迁移时的状态处理。

## 合入评估

*likelihood=medium*。v33 已获多位评审者深度 review 与部分 `Tested-by`，作者正在准备包含 `migrate_task_rq()` 调用的下一版；但该版尚未发出、新增 `migrate_task_rq_dl()` 放宽补丁未评审，且整体仍属 RFC 阶段、proxy execution 尚未接近合入。

*blocking_issues*：① 下一版 patchset 未发出；② `migrate_task_rq_dl()` 放宽检查的新补丁未 review；③ 7/7 的 DL 带宽/状态竞态问题未在代码中闭环。

*next_action*：作者发出含 `migrate_task_rq()` 调用与 `migrate_task_rq_dl()` 调整的下一版；Juri/K Prateek 评审。

## 效果评估

- 无性能数据；此前 Tejun 对 1/7（PSI 标志保留）的 `Tested-by` 属功能验证——无该补丁 10/10 次 boot 一秒内复现 `psi: inconsistent task state!`，仅应用 1/7 后 0/10 次复现（并发来 reproducer）。今日无新增测试数据。

## 我可以参与的点

- **review**：审阅下一版中 `proxy_set_task_cpu()` 下游调用 `migrate_task_rq()` 的时机与锁要求（`rq_lock`/`p->pi_lock`）。
- **review**：审阅 `migrate_task_rq_dl()` 放宽 `p->is_blocked && !task_on_rq_migrating(p)` 检查后对 DL 带宽记账的影响，验证不会重复计数或泄漏带宽。
- **testing**：用 proxy-exec + SCHED_DEADLINE 混合负载测试 sleeping-owner 的迁移路径，回帖 trace/结果。

## 参考链接

- John 今日回复: https://lore.kernel.org/all/CANDhNCrZZAOnuNHjzDSGFDZq97twR9XkbJH77fP10hP4EcYaHw@mail.gmail.com/
- v33 7/7: https://lore.kernel.org/all/20261023220431.1106611-8-jstultz@google.com/
- v33 cover: https://lore.kernel.org/all/20261023220431.1106611-1-jstultz@google.com/
- 前几日文章: <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>、<a class="article-ref" href="/lkm/2026/10/25/sched-20261025-010-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261025-010</a>、<a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>、<a class="article-ref" href="/lkm/2026/10/27/sched-20261027-010-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261027-010</a>、<a class="article-ref" href="/lkm/2026/10/29/sched-20261029-009-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261029-009</a>、<a class="article-ref" href="/lkm/2026/10/30/sched-20261030-020-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261030-020</a>
