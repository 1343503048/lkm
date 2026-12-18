---
id: sched-20261201-005
date: '2026-12-01'
subject: 'sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261130155148.2948874-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130155148.2948874-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261130155148.2948874-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 2 补丁 patchset：在 ops.sub_caps_updated() 中拒绝 rq-lock-sensitive kfunc 调用
  review_outcome: Tejun Heo Applied 1-2 to sched_ext/for-7.4-fixes
upstream_commit: null
fixes_commit: null
merged_branch: sched_ext/for-7.4-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 sched_ext/for-7.4-fixes 进入上游树及 stable 回合评估
contribution_opportunities:
- kind: testing
  description: 构造父持 rq 锁 grant、子在 ops.sub_caps_updated() 调 rq-lock-sensitive kfunc
    的场景，验证拒绝且不误中止子调度器
- kind: review
  description: 核对拒绝机制不影响合法 grant/revoke 传播，且与 for-7.5 文档补丁语义一致
- kind: discussion
  description: 确认是否需在文档列出被拒绝 kfunc 清单或增加运行时提示
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- sched_ext
title: 'sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()'
layout: article
---

## TL;DR
Kuba Piecuch 的 2 补丁 patchset 收紧 `ops.sub_caps_updated()` 的调用约束：拒绝在该回调中调用 rq 锁敏感的 kfunc。Tejun Heo 于 2026-12-01 回复「Applied 1-2 to sched_ext/for-7.4-fixes」，**补丁集已进入 sched_ext/for-7.4-fixes**。该工作与同作者把 `ops.sub_caps_updated()` 上下文与预期用途文档化的补丁（`sched_ext: Clarify ops.sub_caps_updated() context and intended use`，已进 sched_ext/for-7.5）配套：前者在运行时强制，后者在文档中明确「只做传播、不要做别的」。

## 背景与问题
`ops.sub_caps_updated()` 是 sub-scheduler 的 caps 变更通知回调。此前列表讨论（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>、<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）已确认：`scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 在返回前同步投递该回调，并且该回调会继承调用者的锁上下文——若父调度器在持 rq 锁的 SCX op 中调用 grant/revoke，子调度器的 `ops.sub_caps_updated()` 会在该 rq 锁下运行。维护者 Tejun Heo 已明确同步投递是刻意设计、该回调只用于追踪持有的 caps 并向下传播，真正「在 CPU 上生效后对 caps 动手」应放在 `ops.sub_ecaps_updated()`。

在这一前提下，若子调度器的 `ops.sub_caps_updated()` 调用 rq 锁敏感的 kfunc（例如依赖当前 rq 锁的 kfunc、或 `scx_bpf_cidperf_set()` 类操作），会出现上下文不对齐问题。本 patchset 的目的即从运行时拒绝此类调用，把「不要在 `ops.sub_caps_updated()` 中做 rq-lock-sensitive 操作」从文档约束升级为强制检查。

今日缓存仅包含 Tejun 的合入通知，未获取到 patchset 的 cover 与两枚补丁正文；具体拒绝机制（kfunc 集合/flag 检查位置与报错方式）在缓存中未获取到。

## 技术方案
今日缓存未获取到补丁正文，只能从 patchset 标题与合入通知确认范围：

- 目标：在 `ops.sub_caps_updated()` 回调执行上下文中拒绝 rq-lock-sensitive kfunc 调用（patch 1-2，共 2 枚）。
- 与文档补丁（`sched_ext: Clarify ops.sub_caps_updated() context and intended use`，v2 已 `Applied to sched_ext/for-7.5`）互补：文档补丁明确该回调「Delivered synchronously from the parent's scx_bpf_sub_grant() or an ancestor's scx_bpf_sub_revoke() after the shard lock is released. It inherits whatever locking context that caller holds... Use this only to track held caps and propagate grants and revokes to children... Do not act on caps here (e.g. ... calling rq-lock-sensitive kfuncs such as scx_bpf_cidperf_set())」；本 patchset 则在 kfunc 调用点做拒绝。
- 具体代码改动、拒绝的 kfunc 清单与错误路径：未获取到（当日缓存仅有合入邮件）。

## 版本演进与当前进展
*current_version: v1（2026-11-30，`<20261130155148.2948874-1-jpiecuch@google.com>`，2 补丁 patchset）*。

- 2026-11-30：Kuba Piecuch 发出 patchset（2 补丁，sched_ext/for-7.4-fixes 方向），缓存中未获取到补丁正文与评审过程。
- 2026-12-01（今天）：Tejun Heo 回复「Applied 1-2 to sched_ext/for-7.4-fixes.」（`<a42d3cd8429def15460dfdfc6f456d9a@kernel.org>`），两枚补丁均被收取。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：直接合入，「Applied 1-2 to sched_ext/for-7.4-fixes.」。此前在 `ops.sub_caps_updated()` 上下文问题上已定调：同步投递是有意设计，回调只应追踪/传播 caps，应使用 `ops.sub_ecaps_updated()` 做实际生效后的动作（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）。
- 当日缓存未见其它 reviewer 或作者的讨论；无 NAK、无分歧记录。

## 合入评估
*likelihood=merged*。*status=merged_tip*，*merged_branch=sched_ext/for-7.4-fixes*。两枚补丁均已由 Tejun Heo 合入。*blocking_issues*：无。*next_action*：等待 sched_ext/for-7.4-fixes 进入上游树及后续 stable 回合评估。

## 效果评估
暂无效果数据。属正确性/安全性收紧：防止 `ops.sub_caps_updated()` 在其继承的调用者锁上下文中误用 rq 锁敏感 kfunc，避免子调度器被错误中止或上下文不一致。邮件未给出性能或复现数据。

## 我可以参与的点
- **testing**：在 `CONFIG_SCHED_EXT` 与 sub-scheduler（含 cid-form 根调度器、嵌套子调度器）场景下构造父在 `ops.enqueue()`/`ops.sub_ecaps_updated()` 中 `scx_bpf_sub_grant()`、子在 `ops.sub_caps_updated()` 中调用 rq-lock-sensitive kfunc 的用例，验证被正确拒绝且不会错误中止子调度器。
- **review**：核对拒绝机制是否只覆盖 rq-lock-sensitive kfunc 而不影响 `scx_bpf_sub_grant()/sub_revoke()` 的合法传播调用，并确认与文档补丁（for-7.5）语义一致。
- **discussion**：在列表确认是否还需在文档中列出被拒绝的 kfunc 清单或给出更明确的运行时提示信息。

## 参考链接
- Tejun Heo 合入通知: https://lore.kernel.org/all/a42d3cd8429def15460dfdfc6f456d9a@kernel.org/
- patchset 首封（由 In-Reply-To 指向）: https://lore.kernel.org/all/20261130155148.2948874-1-jpiecuch@google.com/
- 相关讨论（sub_caps_updated 上下文/用途澄清）: https://lore.kernel.org/all/8e4043f995e96c0d4642287bc5009000@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
