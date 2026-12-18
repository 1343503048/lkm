---
id: sched-20261204-014
date: '2026-12-04'
subject: 'sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261120085135.40368-1-dennylin0707@gmail.com>
lore_url: https://lore.kernel.org/all/20261120085135.40368-1-dennylin0707@gmail.com/
authors:
- Hungyu Lin
maintainers_involved:
- Mickaël Salaün
current_version: v2
patch_series:
- version: v1
  msgid: <20261106120004.90041-1-dennylin0707@gmail.com>
  date: '2026-11-06'
  summary: cap_raised 改 file_ns_capable，找回 userns 检查与 LSM mediation
  review_outcome: Mickaël/Sieun 给 Reviewed-by/Tested-by
- version: v2
  msgid: <20261120085135.40368-1-dennylin0707@gmail.com>
  date: '2026-11-20'
  summary: 无代码改动，仅收集 Reported-by/Tested-by/Reviewed-by tag
  review_outcome: 待维护者收取；12-04 作者 ping Johannes/Suren
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: PSI/sched 维护者收取并进入 stable 回退；无响应时可向 Ingo/Peter 提 tip 流程
contribution_opportunities: []
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-013
- sched-20261110-013
- sched-20261120-010
tags:
- psi
title: 'sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261106-013</a>：Hungyu Lin 修复 PSI trigger 权限检查回归（`cap_raised()` 替换 `capable()` 丢失 userns 检查与 LSM hook）。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a>：获 LSM 维护者 Mickaël Salaün 与报告者 Sieun Yang 的 Reviewed-by/Tested-by。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-010-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261120-010</a>：**v2 发出**——无代码改动，仅收集 Reported-by/Tested-by/Reviewed-by tag；`Fixes` + `Cc: stable` 齐全。
- sched-20261204（今天）：作者发出 gentle ping 催促 PSI/sched 维护者收取——强调已有 Mickaël 的 Reviewed-by 以及 Mickaël 与 Sieun 的 Tested-by，且仍能干净 apply 到 `tip/sched/core`；Johannes、Suren 当日未回复，无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261106-013</a> / <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-010-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261120-010</a>）commit `d82caa273565` 把 `/proc/pressure/*` 的 CAP_SYS_RESOURCE 检查从 open() 挪到 `psi_trigger_create()` 时，用 `cap_raised(file->f_cred->cap_effective, ...)` 替换 `capable()`：既不做 initial user namespace 检查、也不走 LSM capable hook，导致「建了 user namespace 的非特权用户」拿到特权 trigger（非 2s 整数倍窗口、由 SCHED_FIFO psimon kthread 服务），LSM 的 CAP_SYS_RESOURCE 拒绝策略也被绕过。v7.4-rc1 + Landlock ABI 12 下可复现。

v2 之后（11-20 至 12-04）该问题本身无变化，唯一进展是维护者收取进度：补丁已具备 `Fixes:` 与 `Cc: stable`，并有 LSM 维护者与报告者的双 Tested-by，但仍未进入 `tip/sched/core`。作者因此于 12-04 向 PSI 维护者发 ping（「Johannes, Suren, gentle ping. … Could you take a look?」）。

## 技术方案

判定从 `cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE)` 改为 `file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)`——通过 `security_capable()` 找回 initial user namespace 检查与 LSM mediation。1 行改动（v2 无代码变化，仅拼接 tag）。今日无任何代码或补丁内容变更。

## 版本演进与当前进展

*current_version: v2（2026-11-20，`<20261120085135.40368-1-dennylin0707@gmail.com>`，单补丁）*。

- v1（2026-11-06，`<20261106120004.90041-1-dennylin0707@gmail.com>`）：`cap_raised` 改 `file_ns_capable`，找回 userns 检查与 LSM mediation。
- v2（2026-11-20）：无代码改动，仅收集 Reported-by/Tested-by/Reviewed-by tag。
- 2026-12-04（今天）：作者 Hungyu Lin 发 gentle ping 给 Johannes、Suren，列出已有 tag（Mickaël 的 Reviewed-by，Mickaël 与 Sieun 的 Tested-by）并确认仍能干净 apply 到 `tip/sched/core`，请求收取。本日缓存中无维护者回复、无 v3。

## Maintainer 意见与讨论焦点

- **Mickaël Salaün（LSM/Landlock maintainer）**：此前给出 Reviewed-by + Tested-by（见 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a>）。
- **Sieun Yang（报告者）**：此前给出 Reported-by + Tested-by。
- **Johannes Weiner、Suren Baghdasaryan（PSI 维护者）**：今日被 ping，但本日缓存未见回复（未表态）。
- 无 NAK；无未决技术问题，唯一焦点是维护者收取与 stable 回退。

## 合入评估

*likelihood=high*。安全回归修复、1 行改动、LSM 维护者与报告者双 Tested-by，`Fixes: d82caa273565` 与 `Cc: stable` 齐全，作者今日确认仍干净 apply 到 `tip/sched/core`。*blocking_issues*：无实质阻塞，仅待 PSI/sched 维护者（Johannes/Suren 或 Peter/Ingo）收取并标 stable。*next_action*：维护者收取并进入 stable 回退；如再过一段时间无响应，作者可考虑转而向 Ingo/Peter 提交或按 tip 流程提醒。

## 效果评估

无性能数据；价值在权限正确性——修复后无真实 CAP_SYS_RESOURCE 的用户无法创建特权 trigger、LSM 拒绝策略重新生效（Mickaël 与 Sieun 均已实测确认，见 <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-013-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261110-013</a>）。今日无新增数据。

## 我可以参与的点

- 当前阶段补丁已获双 Tested-by、tag 齐全且能干净 apply，暂无明显参与空间，可持续观察维护者收取与 stable 回退；如需推动，可在邮件列表以 Acked-by 形式表态支持（不改变技术结论）。

## 参考链接

- v2 补丁（本日 ping 所在线程）: https://lore.kernel.org/all/20261120085135.40368-1-dennylin0707@gmail.com/
- 作者本日 ping: https://lore.kernel.org/all/CAGEkeHcWN-gpMszvS2srcsSN4yVjdP=5S1f1Fhwzt7NLYgyn8w@mail.gmail.com/
- v1 补丁: https://lore.kernel.org/all/20261106120004.90041-1-dennylin0707@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
