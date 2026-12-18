---
id: sched-20261127-015
date: '2026-11-27'
subject: 'sched_ext: sub: Don''t run ops.sub_caps_updated() in an SCX op context'
subsystem: sched
type: fix
status: stalled
severity: medium
thread_root_msgid: <20261125153353.1364467-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261125153353.1364467-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261125153353.1364467-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: SCX op 上下文的 sub_caps_updated 延迟到 per-CPU irq_work 投递；新增 sub_caps_ctx selftest
  review_outcome: Tejun 反对延迟投递，认为同步投递是刻意设计、属文档问题，建议用 ops.sub_ecaps_updated
upstream_commit: null
fixes_commit: 5f2a9a4c2e6c
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Tejun 反对延迟投递路线
  - 需转向文档/用法约束或提出保留同步语义的替代
  - 作者尚未回应
  next_action: 作者回应 Tejun，考虑撤回 RFC 改为文档补丁或提出新方案
contribution_opportunities:
- kind: discussion
  description: 整理文档应明确的 sub_caps_updated 用法规则，评估文档+提示是否足够
- kind: review
  description: 若改文档补丁核对文档与 selftest 一致性；若新方案审竞争更新语义
- kind: testing
  description: 运行 sub_caps_ctx selftest 记录 misuse 错误输出
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-029
tags:
- sched_ext
title: 'sched_ext: sub: Don''t run ops.sub_caps_updated() in an SCX op context'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）解决子调度器 `ops.sub_caps_updated()` 回调继承父 scheduler 锁上下文的问题：`scx_bpf_sub_grant()/sub_revoke()` 可在任意 SCX op 中调用，而 `caps_updated_deliver()` 以 `locked_rq=NULL` 同步投递，`__SCX_CALL_OP()` 在 `locked_rq==NULL` 时不改 `scx_locked_rq_state`，于是该回调可能继承父的 rq 锁（如 `ops.enqueue()`/`sub_ecaps_updated()` 中调用），导致子调度器 kfunc 行为不一致（如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 报 "Invalid target CPU" 并中止子调度器）、父锁跨越整棵子树回调被长持有、以及从 `ops.dump*()` 调用时子调 `scx_bpf_dump()` 写入父的 dump。RFC 方案是当 grant/revoke 发生在 SCX op 上下文（持 rq 锁、`kf_tasks[]` 置位、`ops.select_cpu()` 或 dump 中）时把投递延迟到 per-CPU hard irq_work，使 `ops.sub_caps_updated()` 始终在无锁上下文运行；patch 2 新增 `sub_caps_ctx` selftest。属 RFC，无当日评审。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>（今天）：**Tejun Heo 明确反对延迟投递方向**——同步投递是有意设计（deferred 后在多路竞争更新下语义不清）；`ops.sub_caps_updated()` 的唯一职责是把 grant/revoke 传播给子调度器，而「在 CPU 上真正生效后报告变化」是 `ops.sub_ecaps_updated()` 的职责（在持 rq 锁下运行），因此像设置 cpuperf 这类对 caps 的后续操作应放在后者；RFC 列出的失败模式都是自找的（如子调度器在 `ops.sub_caps_updated()` 中调 `scx_bpf_cidperf_set()`，或父在 `ops.dump*()` 中 grant），且都不 critical；Tejun 反问「Isn't this more of a documentation problem than anything else?」。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）`scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 在 `scx_kfunc_ids_any` 中，父 scheduler 可从任意 op 调用。它们在返回前通过 `caps_updated_deliver()` → `SCX_CALL_OP(sch, sub_caps_updated, NULL, ...)` 同步向受影响的子调度器投递 `ops.sub_caps_updated()`。`__SCX_CALL_OP()` 在 `locked_rq` 为 NULL 时不更新 `scx_locked_rq_state`，因此 `ops.sub_caps_updated()` 会继承父调用时的上下文，带来三个问题：

1. **锁上下文不一致**：父从持 rq 锁的 op 调用时 `scx_locked_rq()` 仍指向父的 rq；`scx_kfunc_ids_any` 中的 kfunc 会查询 `scx_locked_rq()`，导致子调度器无安全方式探测自身状态（例如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 触发 `scx_error("Invalid target CPU 1")` 并中止子调度器）。
2. **父锁跨越子树级联的持有时间**：`ops.sub_caps_updated()` 需追踪持有的 shard caps 并向下级联传播，一次 grant/revoke 可同步扇出整棵子树，期间持有父的 rq 锁、`p->pi_lock`（来自 `ops.select_cpu()`）或 `scx_dump_lock`（来自 `ops.dump*()`）。
3. **dump 状态泄漏**：从 `ops.dump*()` 调用时 `scx_dump_data.cpu` 仍置位，子调度器调 `scx_bpf_dump()` 会写入父的 dump 而非失败。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）RFC 比较三个方向：限制 `sub_grant()/sub_revoke()` 只能在 unlocked op 中调用；保持同步投递并单独处理 dump/文档说明；或在 SCX op 上下文延迟投递到 per-CPU irq_work。RFC 选择第三种：

- **Patch 1 `sched_ext: sub: Defer ops.sub_caps_updated() out of SCX op contexts`**（`Fixes: 5f2a9a4c2e6c`，`Cc: stable # v7.3+`）：新增 `caps_updated_deliver_or_defer()`，当调用者有 rq 锁、`kf_tasks[]` 置位、处于 `ops.select_cpu()` 或正在 dump 时，把 `to_deliver` 列表拼到全局 pending 列表并踢本 CPU 的 per-CPU hard irq_work 投递；PM 进行中抑制 kick 改由 `scx_sub_pm_end()` 踢出；`scx_free_pshards()` 释放前先丢弃排队条目并 flush 所有 CPU 的 irq_work；并在 `struct sched_ext_ops` 文档中注明该回调始终 unlocked 运行。
- **Patch 2 `selftests/sched_ext: Test that ops.sub_caps_updated() runs unlocked`**：新增 `sub_caps_ctx` 测试——cid-form root scheduler 在 `ops.enqueue()` 与 `ops.select_cid()` 中反复 grant/revoke caps，子的 `ops.sub_caps_updated()` 对每个 cid 调 `scx_bpf_cidperf_set()`；若继承父 rq 锁就会中止子。

**今日 Tejun 的回应**（否定延迟路线）：同步投递是 intentional——一旦延迟，在竞争更新（competing updates）下语义变得不清；`ops.sub_caps_updated()` 仅用于子调度器把 grants/revokes 传播给自己的 children，「It isn't the place for any other operation」；`ops.sub_ecaps_updated()` 才是在某 CPU 上真正生效后报告变化的回调、且持 rq 锁运行，因此任何对 caps 的后续操作（例如设置 cpuperf）应放在那里；RFC 列出的失败模式都是自找的（子调度器从 `ops.sub_caps_updated()` 调用 `scx_bpf_cidperf_set()` 或父从 `ops.dump*()` grant），且都不 critical；这更像文档问题。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-25，`<20261125153353.1364467-1-jpiecuch@google.com>`）*。

- 2026-11-25：RFC 2 补丁发出，无评审。
- 2026-11-27（今天）：Tejun Heo 回复否定延迟投递方向，指向文档化 + 明确 `ops.sub_ecaps_updated()` 的职责划分；作者尚未回应，无新版本。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：反对把 `ops.sub_caps_updated()` 延迟到 irq_work，认为同步投递是刻意设计（延迟后 competing updates 语义不清）；强调回调职责仅为向下传播，实际生效后的动作属于 `ops.sub_ecaps_updated()`（持 rq 锁）；认为所列失败模式都是 misuse（self-inflicted）且不 critical；反问是否本质上是 documentation problem。
- 作者 Kuba Piecuch 今日尚未回应；RFC 中的三条备选方向未获维护者支持第三种。
- 无其他评审；属维护者对 RFC 方向的明确保留/否定，基本阻断当前方案。

## 合入评估

*likelihood=low*。Tejun 作为 sched_ext 维护者直接质疑 RFC 的前提（同步投递是 intentional），并指出正确用法在 `ops.sub_ecaps_updated()`、问题主要是文档缺口；当前延迟投递方案不太可能被接受。*blocking_issues*：① 维护者反对延迟投递路线；② 需按 Tejun 意见转向文档/用法约束（或证明存在不可 through 文档解决的实质问题）；③ 作者尚未回应。*next_action*：作者回应 Tejun，决定是否撤回 RFC 改为文档补丁，或提出不破坏同步语义的替代方案。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）无性能数据。`sub_caps_ctx` selftest 提供可复现失败路径（子在 `ops.sub_caps_updated()` 继承父 rq 锁时 `scx_bpf_cidperf_set()` 触发 `scx_error("Invalid target CPU ...")` 并中止子）；今日 Tejun 认为这些场景属于自找的 misuse，不构成必须改同步投递的缺陷。延迟投递开销亦无量化数据。

## 我可以参与的点

- **discussion**：回应 Tejun 的「documentation problem」判断，整理文档需明确的规则（`ops.sub_caps_updated()` 只做传播、不要调 `scx_bpf_cidperf_set()` 等；父不要在 `ops.dump*()` 中 grant），评估是否用文档 + 可能的 WARN 提示即可解决。
- **review**：若作者改为文档补丁，核对 `struct sched_ext_ops` 文档、kfunc 注释与 `sub_caps_ctx` selftest 是否一致；若作者提出新方案，重点审阅 competing updates 下的语义。
- **testing**：运行 `sub_caps_ctx` selftest 记录 misuse 场景的实际错误信息，帮助判断是否值得在 kfunc 层加更明确的提示而无需改变投递语义。

## 参考链接

- RFC cover: https://lore.kernel.org/all/20261125153353.1364467-1-jpiecuch@google.com/
- RFC 1/2: https://lore.kernel.org/all/20261125153353.1364467-2-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125153353.1364467-3-jpiecuch@google.com/
- Tejun Heo 评审: https://lore.kernel.org/all/8e4043f995e96c0d4642287bc5009000@kernel.org/
