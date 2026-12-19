---
id: sched-20261218-023
date: 2026-12-18
subject: 'sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261120085135.40368-1-dennylin0707@gmail.com>
lore_url: https://lore.kernel.org/all/20261120085135.40368-1-dennylin0707@gmail.com/
authors:
- Hungyu Lin
maintainers_involved: []
current_version: v2
patch_series:
- version: v2
  msgid: <20261120085135.40368-1-dennylin0707@gmail.com>
  date: 2026-11-20
  summary: 'v1 代码不变，收集 Reported/Tested/Reviewed tag；Fixes + Cc: stable'
  review_outcome: Mickaël Salaün Reviewed-by；12-04 与 12-18 两次 gentle ping 均无 PSI 维护者回应
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Johannes Weiner / Suren Baghdasaryan 零回应（stalled 风险）
  - 收取归属未明确
  next_action: 再 ping 或转 Cc 调度树维护者经 tip/sched/core 收取
contribution_opportunities:
- kind: discussion
  description: 帮失联补丁重新定向（建议走 sched 树），使其脱离停滞
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261204-014
tags:
- psi
title: 'sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261106-013</a>：Hungyu Lin 修 PSI trigger 权限检查回归（`cap_raised()` 替换 `capable()` 丢失 userns 检查与 LSM hook）。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a>：获 LSM 维护者 Mickaël Salaün 与报告者 Sieun Yang 的 `Reviewed-by`/`Tested-by`。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-010-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261120-010</a>：v2 发出——无代码改动，收集 `Reported-by`/`Tested-by`/`Reviewed-by` tag；`Fixes` + `Cc: stable` 齐全。
- <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-014-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261204-014</a>：作者第一次 gentle ping（强调已有 tag、仍可干净 apply）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-023-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261218-023</a>（今天）：**第二次 gentle ping**——PSI/sched 维护者（Johannes Weiner、Suren Baghdasaryan）仍无回应；补丁带 Mickaël 的 `Reviewed-by`，且已验证可干净 apply 到 `next-20261217`。恳请收取。

## 背景与问题

PSI trigger 写入（`/proc/pressure/*` 的 trigger 接口）的权限检查在某次重构中把 `capable(CAP_SYS_RESOURCE)` 换成了 `cap_raised(current_cred(), ...)` 之类的直接位测试，丢失了「在初始 user namespace 中检查」与 LSM hook（`security_capable()`）两个语义——非初始 userns 的 root 可绕过、LSM 策略失效。属安全/权限回归修复（`Fixes:` 指向引入 commit，`Cc: stable`）。

## 技术方案

单补丁：在 PSI trigger 权限检查处恢复「初始 user namespace 的 capability 检查 + LSM hook」语义（v2 与 v1 代码一致，仅 tag 收集）。报告者 Sieun Yang 提供复现；LSM 维护者 Mickaël Salaün 给 `Reviewed-by`。

## 版本演进与当前进展

*current_version: v2（2026-11-20 发出；12-18 第二次催促）*

- 12-04 首次 ping → 12-18 第二次 ping（apply 基线更新到 next-20261217）。两次均无维护者回应。

## Maintainer 意见与讨论焦点

- 无维护者回应（Johannes Weiner、Suren Baghdasaryan 两次 ping 均未回）。
- 已有表态：Mickaël Salaün（LSM 维护者，`Reviewed-by`）、Sieun Yang（报告者，`Tested-by`）。
- 未解决：收取归属（PSI 的 MAINTAINERS 条目为 Suren + Peter R-b；实际由谁拉走不明确）。

## 合入评估

*likelihood=medium*。补丁本身无争议（回归修复、`Fixes`+stable、LSM 维护者已 R-b），风险低；但目标维护者两周以上零回应，处于事实上的 stalled 状态。*blocking_issues*：Johannes/Suren 无回应；收取人未明确。*next_action*：再 ping 或转 Cc Peter Zijlstra（MAINTAINERS 的 R 角色）/经由 sched 树收取。*status=under_review*（带 stalled 风险）。

## 效果评估

无性能影响（权限检查路径修复）。功能验证：报告者复现 + `Tested-by`（见 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a> 脉络）。

## 我可以参与的点

- kind: discussion — 维护者失联的补丁，社区惯用做法是 Cc 调度树维护者（Peter）或在 sched 邮件请求拉取；替作者把补丁重新定向（如回复建议走 tip/sched/core）可帮其脱离停滞。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261120085135.40368-1-dennylin0707@gmail.com/
- 12-18 的 ping: https://lore.kernel.org/all/CAGEkeHfD3Wh3ZacCKA0zWN2XD14MByV-KRQh0W343My7pLnvpw@mail.gmail.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-014-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261204-014</a>
- tip-bot commit: 未获取到
