---
id: sched-20261123-005
date: '2026-11-23'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261121041507.39582-2-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved: []
current_version: v6
patch_series:
- version: v5
  msgid: <20261103005953.56271-1-qyousef@layalina.io>
  date: '2026-11-03'
  summary: 4 补丁：竞态修复 + UCLAMP_FLAG_IDLE wrapper + RFC revert RT nr_running 越界 + 移出
    core.c 配对
  review_outcome: 无外部 review
- version: v6
  msgid: <20261121041507.39582-2-qyousef@layalina.io>
  date: '2026-11-21'
  summary: 3 补丁：进 idle 校正竞态、wrapper 化、uclamp_rq_{inc,dec} 移出 core.c 与 nr_running 配对；删
    RFC RT revert
  review_outcome: 2/3 获 Kayra Cizmeci Reviewed-by；11-23 Christian Loehle 对 1/3 提替代实现与
    WRITE_ONCE 建议
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 1/3 是否采纳 Christian 的 uclamp_se.active + WRITE_ONCE 方案待回应
  - 无调度维护者 review
  - RT group 节流遗留未闭环
  next_action: Qais 回应 Christian 并可能发 v7；等待 Peter/相关维护者 review 1/3 与 3/3
contribution_opportunities:
- kind: review
  description: 评估按 p->uclamp_se.active 无条件 decrement 是否与 inc 对称，核对 init_uclamp_rq
    写 .value 的 WRITE_ONCE 配对
- kind: testing
  description: 在 uclamp + RT/CFS 带宽节流负载验证计数不再失衡、无 idle 回归
- kind: discussion
  description: 审计 3/3 是否覆盖所有绕过 core 的 enqueue/dequeue 路径（尤其 RT group 节流）
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261102-021
- sched-20261103-016
- sched-20261121-009
tags:
- uclamp
- rt
- cgroup
title: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/25/sched-20261025-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261025-001</a>：Qais Yousef 修 uclamp static key 非原子翻转导致的 rq 计数失衡竞态。
- <a class="article-ref" href="/lkm/2026/10/26/sched-20261026-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261026-002</a>（v2）：修链接错误、idle 检测改 WARN_ON。
- <a class="article-ref" href="/lkm/2026/10/29/sched-20261029-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261029-001</a>（v4）：拆 1/2（竞态）+2/2（wrapper）；Christian 指出 CFS 带宽节流不调 `uclamp_rq_dec()`。
- <a class="article-ref" href="/lkm/2026/10/30/sched-20261030-004-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261030-004</a>：上升为 CFS/RT 带宽节流 partial-dequeue 绕过 core {en,de}queue 的问题；Peter 提议节流路径自补 `uclamp_rq_{dec,inc}`。
- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a>：Qais 给出新方案——把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对，RT 侧部分 revert `f4ebcbc0d7e00`。
- <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>（v5）：扩为 4 补丁（含 RFC revert RT nr_running 越界管理），暂无外部 review。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：**v6 收敛为 3 补丁**——1/3 竞态修复（进 idle 时校正）、2/3 UCLAMP_FLAG_IDLE wrapper（已获 Kayra Cizmeci Reviewed-by）、3/3 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对；**不再含 v5 的 RFC RT revert**，RT group 节流明确「留待后续（有提案标记其 broken）」不处理。仍无调度维护者 review。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261123-005</a>（今天）：**Christian Loehle 对 v6 1/3 给出设计反馈**——若只需要 decrement 正常工作，可以依赖 `p->uclamp_se.active` 在无论 `uclamp_is_used()` 与否时都 decrement（附了一个补丁）；认为把这些路径写清楚会更好；并提醒 `init_uclamp_rq()` 至少可能需要对 `.value` 用 `WRITE_ONCE()`。无维护者复核，v6 未更新。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> … <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v5 起方案从「事后纠错」升级为「结构性配对」。v6 保持 3 补丁，其中 1/3 的核心是接受 static key 翻转的非原子性、在进入 idle 时做校正；今日 Christian 的反馈指出另一条更简单的实现路线，并质疑竞态/同步注释与 `WRITE_ONCE()` 细节。

## 技术方案

v6（3 补丁）：

- **1/3**：接受 static key 翻转的非原子性，改在**进入 idle 时**做校正动作，保证该瞬态只在 `sched_uclamp_used` 使能后短暂存在（`init_uclamp_rq()` 改为非 static 供 idle 路径调用）。
- **2/3**：用 `uclamp_rq_is_idle()/set_idle()/clear_idle()` wrapper 替换 `UCLAMP_FLAG_IDLE` 的 open coding（可读性）。
- **3/3**：把 `uclamp_rq_{inc,dec}()` 从 core.c 移出并与 `{add,sub}_nr_running()` 配对——每个关心 uclamp 的类在更新 nr_running 时同步更新 rq uclamp 状态；RT 侧用 `{inc,dec}_tasks()`；RT group 节流因「不真正 dequeue、只对 nr_running 撒谎」留待后续（有提案标记其 broken）；顺带删掉 `sched_delayed` 守卫与 `flags` 参数（现已在恰当时机做操作）。

**今日 Christian Loehle 的建议（针对 1/3）**：若只需要 decrement 正常工作，可以依赖 `p->uclamp_se.active`、在不管 `uclamp_is_used()` 的情况下都执行 decrement 并「call it a day」（邮件附了一个补丁，但缓存中未包含附件正文）；同时表示「把这些路径写出来会更好（It wouldn't hurt spelling these paths out IMO）」，并猜测 `init_uclamp_rq()` 至少需要对 `.value` 使用 `WRITE_ONCE()`。

## 版本演进与当前进展

*current_version: v6（2026-11-21，`<20261121041507.39582-2-qyousef@layalina.io>`，3 补丁）*。v5（4 补丁）→ v6（3 补丁）：删 RFC RT revert，1/3 改为 idle 进入时校正，2/3 已获 Reviewed-by。今日无新版本，仅为 Christian Loehle 对 1/3 的实现建议与 `WRITE_ONCE()` 提问。

## Maintainer 意见与讨论焦点

- **Christian Loehle（Arm，uclamp/能量感知调度长期评审者）**：今日针对 1/3 提出替代实现思路（用 `p->uclamp_se.active` 决定是否 decrement，不依赖 `uclamp_is_used()`），并建议把路径写清楚、`init_uclamp_rq()` 用 `WRITE_ONCE()` 写 `.value`。这属于实现层面的实质商榷，不是反对修复方向。
- **Kayra Cizmeci（reviewer）**：此前对 2/3 wrapper 化给 Reviewed-by。
- 此前 Peter Zijlstra 的方向性建议（节流路径自补 uclamp 计数）在 3/3 的配对中体现；但 1/3 的「idle 校正」与 3/3 的「与 nr_running 配对」仍无调度维护者（Peter 等）正式评审结论；RT group 节流遗留未闭环。今日 Christian 的新建议使 1/3 的实现出现可选更简化路线，需作者回应。

## 合入评估

*likelihood=medium*。v6 结构收敛、2/3 已有 Reviewed-by；但 1/3 正在被 Christian 挑战是否可更简单、3/3 的覆盖范围尚无维护者确认，且 RT group 节流遗留未解决。*blocking_issues*：① 1/3 是否采纳 Christian 的 `uclamp_se.active` + `WRITE_ONCE()` 方案待作者回应；② 无调度维护者（Peter 等）review；③ RT group 节流遗留未闭环。*next_action*：Qais 回应 Christian、可能发 v7；等待 Peter/相关维护者对 1/3 与 3/3 表态。

## 效果评估

无量化性能数据；属正确性修复（uclamp 计数失衡、节流 bypass）。v6 1/3 注释称竞态「unlikely but ensure uclamp_rq state 在每次进 idle 时被校正」。Christian 今日未提供性能数据，仅给出实现建议。

## 我可以参与的点

- **review**：评估 Christian 的思路（按 `p->uclamp_se.active` 无条件 decrement）是否在所有路径上与 inc 对称，特别是 static key 翻转窗口；核对 `init_uclamp_rq()` 写 `.value` 是否真的缺少 `WRITE_ONCE()` 与读侧配对。
- **testing**：在开启 uclamp + RT/CFS 带宽节流的负载上验证计数不再失衡、无 idle 路径回归；测试 `sched_uclamp_used` 翻转窗口的竞态。
- **discussion**：就 3/3 是否覆盖所有绕过 core 的 enqueue/dequeue 路径（尤其 RT group 节流）提供审计结果。

## 参考链接

- lore thread（v6 1/3）: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
- v5 cover: https://lore.kernel.org/all/20261103005953.56271-1-qyousef@layalina.io/
- Christian Loehle 回复: https://lore.kernel.org/all/282a3922-91da-4145-94b6-d1a6459b6da6@arm.com/
