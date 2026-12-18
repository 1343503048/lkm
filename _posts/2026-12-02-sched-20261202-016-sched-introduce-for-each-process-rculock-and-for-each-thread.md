---
id: sched-20261202-016
date: '2026-12-02'
subject: 'sched: introduce for_each_process_rculock and for_each_thread_rculock'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20260921092101.89285-1-ye.liu@linux.dev>
lore_url: https://lore.kernel.org/all/20260921092101.89285-1-ye.liu@linux.dev/
authors:
- Ye Liu
maintainers_involved:
- Peter Zijlstra
current_version: v4
patch_series:
- version: v4
  msgid: <20260921092101.89285-1-ye.liu@linux.dev>
  date: '2026-09-21'
  summary: 15 补丁：新增 rculock 迭代宏并批量转换各子系统调用点；仅 patch 1/10 待 sched 树 review
  review_outcome: 多数子系统已 R-b/Ack；12-02 作者再次 ping Peter 看 patch 1/10
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 对 patch 1 与 patch 10 尚未 review
  - patch 1 被多子系统依赖，收取路径需确认
  next_action: 等待 Peter 回复；必要时把 patch 1 与 sched 调用点单独摘出或由其他子系统先行带上
contribution_opportunities:
- kind: review
  description: 核对 signal.h 宏展开与 kernel/sched 转换后的 RCU 读锁作用域等价性
- kind: testing
  description: 在 PREEMPT_RT/PROVE_RCU 下编译并跑 sched 遍历负载验证无 RCU 警告
- kind: discussion
  description: 推动确定 patch 1 的收取路径或请 Peter 给 Ack
generated_at: '2026-12-02T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20260907-004
- sched-20260911-012
- sched-20260921-002
- sched-20261012-026
tags:
- cfs
title: 'sched: introduce for_each_process_rculock and for_each_thread_rculock'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/07/sched-20260907-004-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260907-004</a>、<a class="article-ref" href="/lkm/2026/09/11/sched-20260911-012-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260911-012</a>、<a class="article-ref" href="/lkm/2026/09/21/sched-20260921-002-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260921-002</a>：Ye Liu 的进程/线程遍历 RCU 化系列发到 v4（15 补丁）——新增 `for_each_process_rculock()`/`for_each_thread_rculock()`/`for_each_process_thread_rculock()`，用 `scoped_guard(rcu)` 收敛 RCU 读锁作用域，并批量转换 mm/kernel/fs/lib/security 调用点；v3 已落实 Peter/Rostedt 的拆分要求。
- <a class="article-ref" href="/lkm/2026/10/12/sched-20261012-026-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20261012-026</a>：作者发友好 ping——v4 已发三周、之前 Peter 要求的按子系统拆分已在 v4 完成，请 Peter 确认是否在关注清单里。
- sched-20261202（今天）：**Ye Liu 再次友好 ping**（v4，15 补丁，9 月 21 日发出）：说明按 Peter 早先要求已把合并的 `kernel/` patch 拆成按子系统补丁，**只剩 sched 树需要注意的两块**——patch 1（在 `include/linux/sched/signal.h` 引入 `for_each_process_rculock()`/`for_each_thread_rculock()`）与 patch 10（转换 `kernel/sched/` 的 iterators）；其余均已获各子系统维护者/reviewer 背书（Oleg Nesterov、Paul E. McKenney、Steven Rostedt、Günther Noack、Michal Hocko、David Hildenbrand、Miaohe Lin），请 Peter 有空时看 patch 1 和 10。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/07/sched-20260907-004-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260907-004</a> 等）用 `scoped_guard(rcu)` 的迭代宏替换手写 `rcu_read_lock()/rcu_read_unlock()`，让 break/goto/return 退出时自动释放锁，降低泄漏风险并提升可读性。系列涉及多子系统，共 15 补丁；sched 相关的只是宏定义（signal.h）与 `kernel/sched/` 调用点转换。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/09/21/sched-20260921-002-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260921-002</a>）方案不变：引入 `for_each_process_rculock()`/`for_each_thread_rculock()` 及组合宏，使用 `scoped_guard(rcu)`；v4 已按子系统拆分。本日邮件未附新 diff，仅说明剩余需要 sched 树评审的 patch 1 与 patch 10，并列出各子系统已获得的标签。

## 版本演进与当前进展

*current_version: v4（2026-09-21，`<20260921092101.89285-1-ye.liu@linux.dev>`，15 补丁）*。

- v4（09-21）：按 Peter 要求拆分子系统补丁，其余子系统陆续 review（<a class="article-ref" href="/lkm/2026/09/21/sched-20260921-002-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20260921-002</a> / <a class="article-ref" href="/lkm/2026/10/12/sched-20261012-026-sched-introduce-for-each-process-rculock-and-for-each-thread.html">sched-20261012-026</a>）。
- 2026-10-12：第一次 ping Peter。
- 2026-12-02（今天）：第二次 ping，强调除 patch 1/10 外均已有 subsystem maintainer/reviewer 标签；无新版本或新 review。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前要求按子系统拆分（v4 已落实）；本日缓存未见其在两次 ping 后回复，patch 1/10 仍待其评审。
- **其他子系统维护者/reviewer（邮件列出的既有标签）**：`Reviewed-by: Oleg Nesterov`（mm、kernel、rcu、lib）、`Reviewed-by: Paul E. McKenney`（rcu）、`Acked-by: Steven Rostedt`（tracing/fgraph、unwind）、`Reviewed-by: Günther Noack`（landlock）、`Acked-by: Michal Hocko / David Hildenbrand / Miaohe Lin`（mm）。
- 无 NAK；唯一阻塞是 sched 侧尚未 review。

## 合入评估

*likelihood=medium*。拆分要求已完成、跨子系统标签充分，sched 只剩两个门面/调用点补丁；但 Peter 两次 ping 后仍未表态，且系列已等待两个多月，可能需维护者明确是排期 review 还是拆分收取。*blocking_issues*：① Peter 对 patch 1（signal.h 宏）与 patch 10（kernel/sched 转换）尚未 review；② 由于 patch 1 被多子系统依赖，需确认收取路径（sched 树 or 各子系统分别 pick 且先合 patch 1）。*next_action*：等待 Peter 回复；若长期无响应，可考虑把 patch 1 与 sched 调用点单独摘出重发/或由 mm 等子系统先行带上并注明依赖。

## 效果评估

无性能数字（无功能变化的 RCU 宏重构）。系列价值在锁作用域安全管理与代码可读性，无需 benchmark。

## 我可以参与的点

- **review**：逐条核对 `for_each_process_rculock()`/`for_each_thread_rculock()` 在 `include/linux/sched/signal.h` 中的宏展开（`scoped_guard(rcu)` 与 `break`/`continue`/`goto` 交互）以及 `kernel/sched/` 转换后的 RCU 读锁覆盖范围是否与原先手工锁等价。
- **testing**：在 PREEMPT_RT、PROVE_RCU/lockdep 下编译并跑 sched 相关测试与 `sched_setaffinity`/`/proc` 遍历负载，确认无 RCU 警告或语义变化后回帖。
- **discussion**：帮助推动收取路径——提议先由对应子系统收取依赖 patch 1，或在列表上请 Peter 给 Ack 以便 ReN 推进。

## 参考链接

- v4 cover: https://lore.kernel.org/all/20260921092101.89285-1-ye.liu@linux.dev/
- 前次作者 ping（被回复消息）: https://lore.kernel.org/all/7842535e-ae71-4de3-b16d-14d55b514df5@linux.dev/
- 今日作者 ping: https://lore.kernel.org/all/f1deab93-4259-402b-869b-50cedb555e2f@linux.dev/
