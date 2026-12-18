---
id: sched-20261217-027
date: '2026-12-17'
subject: 'sched/fair: Stop core-scheduled siblings trading rescheduling IPIs'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261109194827.87349-1-sieberf@amazon.com>
lore_url: https://lore.kernel.org/all/20261217133022.37910-1-sieberf@amazon.com/
authors:
- Fernand Sieber
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261109194827.87349-1-sieberf@amazon.com>
  date: '2026-11-10'
  summary: patch 1 在 repick 时续期 slice 保护；patch 2 新增 core scheduling rescheduling IPI
    selftest（>1000 IPIs/CPU/s 判失败）
  review_outcome: 当日无 review；今日作者 gentle ping，无维护者回复
upstream_commit: null
fixes_commit: 0b9ca2dcabc3
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 1 repick 续期语义需 sched/fair 维护者确认
  - selftest 阈值是否合理
  - 需 rebase 到 tip/sched/core 并补齐 Cc stable
  - 至今无维护者 review
  next_action: 作者按反馈 rebase 到 tip/sched/core 并带 Cc stable 重发；维护者评审语义
contribution_opportunities:
- kind: testing
  description: 在真实 SMT + core scheduling（含 PREEMPT_LAZY 变体）复测 repick 续期是否引入新调度差异
- kind: review
  description: 评估 patch 1 与 0b9ca2dcabc3 初衷的冲突及 selftest 阈值合理性
- kind: testing
  description: 在 stable 候选树验证回归与 Fixes 适用性，为 Cc stable 提供依据
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261110-006
tags:
- cfs
- core_sched
- regression
- hyperthreading
title: 'sched/fair: Stop core-scheduled siblings trading rescheduling IPIs'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-006-sched-fair-stop-core-scheduled-siblings-trading-rescheduling.html">sched-20261110-006</a>：Fernand Sieber（Amazon）发 2 补丁系列修复 core scheduling 下两个 SMT 兄弟互相发 rescheduling IPI 的回归：自 v6.17 起 commit `0b9ca2dcabc3` 让 `update_curr()` 在保护 slice 过期后每次都要 reschedule，而 `set_protect_slice()` 只在 fresh pick（SNT_PICK）时重新武装；被再次 pick 的实体保留过期的 vprot，之后每次 `update_curr()` 都再要一次 reschedule——core scheduling 下这个「要 reschedule」是跨核远程动作，两兄弟互相 IPI、各自 re-pick 同一个实体、什么都没 renew、又 IPI 回去。patch 1 在 repick 时续期保护，patch 2 加一个 selftest 复现并设阈值（>1000 IPIs/CPU/s 判失败）。补丁含复现数据：4 vCPU QEMU 客户机里无 patch 1 时 7 次运行 6 次失败（808-2123 IPIs/CPU/s），打补丁后 7 次全部通过（224-271）。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-027-sched-fair-stop-core-scheduled-siblings-trading-rescheduling.html">sched-20261217-027</a>（今天）：**作者发出 gentle ping**（`<20261217133022.37910-1-sieberf@amazon.com>`，回复 11-09 v1 cover）给 Peter、Vincent，重述问题：自 `0b9ca2dcabc3`（"sched/fair: Always trigger resched at the end of a protected period"）后，core-scheduled SMT siblings 每 CPU 每秒可互换数千次 rescheduling IPI，而双方一直运行同一任务——repicked entity 保留过期的 protected period，core-wide pick 在 sibling 上的 `update_curr()` 每次都要求 reschedule；patch 1 在 repick 时 renew protection，patch 2 加复现 selftest。作者表示**愿意 rebase 到 `tip/sched/core` 并带 `Cc: stable` 重发**。截至今日缓存无维护者回复，系列仍处于等待 review 状态。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-006-sched-fair-stop-core-scheduled-siblings-trading-rescheduling.html">sched-20261110-006</a>）`set_protect_slice()` 只在 fresh pick（`SNT_PICK`）时重新武装保护期，所以一个被「再次 pick」的实体保留了已过期的 vprot，之后每次 `update_curr()` 对它的调用都会再问一次 reschedule。在 core scheduling 下，core-wide 的 pick 会调用每个兄弟 runqueue 的 `pick_task()`——也就是 `update_curr()`——所以每个兄弟都向对方 IPI，对方 schedule、重新 pick 同一个实体、什么都不 renew、又 IPI 回来，形成数万次/秒的空转 IPI。作者定位起点为 `0b9ca2dcabc3 ("sched/fair: Always trigger resched at the end of a protected period")`。

今日作者补充背景：在 core-scheduled SMT siblings 双方各自一直运行同一任务时，这种 IPI 交换可达每 CPU 每秒数千次；问题根因与 11-10 一致（repick 不续期 protected period），补丁与 selftest 已就绪但缺少维护者 review。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-006-sched-fair-stop-core-scheduled-siblings-trading-rescheduling.html">sched-20261110-006</a>）2 补丁系列：

- **patch 1 `sched/fair: Renew slice protection when current is picked again`**：在 repick（current 被再次选中）时续期 slice 保护，让后续 `update_curr()` 不再反复要求 reschedule。
- **patch 2 `selftests/sched: Add a core scheduling rescheduling IPI test`**：新增 `cs_resched_ipi_test.c`（377 行），用 cookie 标记一个 SMT 对、在每兄弟上跑两个 spinners，超过 1000 rescheduling IPIs/CPU/s 即判失败。作者交代整个系列（含 changelog）在 AI 编码辅助下准备、已全部人工评审与测试。

今日作者提出：愿意 rebase 到 `tip/sched/core`、加 `Cc: stable`（因是明确回归）后重发，等待 Peter/Vincent 指示。

## 版本演进与当前进展
*current_version: v1（2026-11-10，`<20261109194827.87349-1-sieberf@amazon.com>`，2 补丁）*。

- 2026-11-10：v1 发出，当日无评审回复（<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-006-sched-fair-stop-core-scheduled-siblings-trading-rescheduling.html">sched-20261110-006</a>）。
- 2026-12-17（今天）：作者向 Peter、Vincent 发 gentle ping，重述问题与两个补丁内容，提议 rebase 到 `tip/sched/core` 并带 `Cc: stable` 重发；无新版本，无维护者回复。

## Maintainer 意见与讨论焦点
- **Fernand Sieber（作者，Amazon）**：ping Peter Zijlstra 与 Vincent Guittot，说明回归仍存在、愿意按 `tip/sched/core` 基线 + `Cc: stable` 重发。
- **Peter Zijlstra / Vincent Guittot（sched/fair 维护者）**：今日缓存未见回复；11-10 时亦无回复。
- 无 NAK；核心未决点是「repick 也续期保护期」对 EEVDF vprot 语义（尤其 protected period 结束应触发 resched 的设计初衷）是否无副作用，以及 selftest 的阈值（1000 IPIs/CPU/s）是否合理。

## 合入评估
*likelihood=medium*。修复针对明确回归（`Fixes:` + 复现 + selftest + 数据），作者也愿意 rebase 并 Cc stable；但两次 ping 之间一个多月仍无维护者 review，补丁 semantics 需 sched/fair 维护者确认。*blocking_issues*：① patch 1 repick 续期语义需维护者确认；② selftest 阈值合理性；③ 需按 `tip/sched/core` rebase；④ 需维护者 review（至今零回复）。*next_action*：作者视反馈 rebase 到 `tip/sched/core` 并带 `Cc: stable` 重发；维护者评审 repick 续期语义。

## 效果评估
作者给出 QEMU（`-smp 4,sockets=1,cores=2,threads=2`）复现数据：`CONFIG_SCHED_CORE=y`、`CONFIG_PREEMPT_LAZY=n` 下，无 patch 1 时 7 次运行 6 次失败、IPI 808-2123/CPU/s；打补丁后 7 次全部通过、224-271/CPU/s。今日无新数据。

## 我可以参与的点
- **testing**：在真实 SMT + core scheduling 环境复测（尤其 `CONFIG_PREEMPT_LAZY=y` 变体与不同负载），验证 repick 续期不引入新的调度行为差异。
- **review**：评估 patch 1「repick 也重武装保护期」与 `0b9ca2dcabc3` 初衷（protected period 结束要 resched）是否冲突，以及 selftest 阈值是否合适。
- **testing**：在 stable 候选树上验证该回归与 `Fixes:` 适用性，为 `Cc: stable` 提供依据。

## 参考链接
- 今日 gentle ping: https://lore.kernel.org/all/20261217133022.37910-1-sieberf@amazon.com/
- v1 cover: https://lore.kernel.org/all/20261109194827.87349-1-sieberf@amazon.com/
- 相关回归 commit 来源（邮件正文给出）: 未获取到其邮件 msgid（正文给出 `0b9ca2dcabc3`）
- tip-bot commit: 未获取到
- stable backport: 未获取到
