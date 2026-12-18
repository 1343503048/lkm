---
id: sched-20261201-006
date: '2026-12-01'
subject: 'sched_ext: Clarify ops.sub_caps_updated() context and intended use'
subsystem: sched
type: fix
status: merged_tip
severity: low
thread_root_msgid: <20261130125422.3895514-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130173531.340393-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261130125422.3895514-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 把 ops.sub_caps_updated() 的上下文与用途改为纯文档澄清（从 RFC 延迟投递方向转向）
  review_outcome: Tejun 提出若干点（在途合并投递、祖先 revoke 调用者、scx_sub_seed_caps），作者全部接受并改入 v2
- version: v2
  msgid: <20261130173531.340393-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 补齐 sub_caps_updated/struct scx_caps_updated/sub_grant/sub_revoke 文档：同步投递继承调用者锁上下文、in-flight
    合并、scx_sub_seed_caps；只传播不做动作
  review_outcome: Tejun Heo Applied to sched_ext/for-7.5
upstream_commit: null
fixes_commit: null
merged_branch: sched_ext/for-7.5
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 sched_ext/for-7.5 进入上游树并确认与运行时拒绝 patchset 一致
contribution_opportunities:
- kind: review
  description: 核对 sub_caps_updated/sub_ecaps_updated、sub_grant/sub_revoke 与 scx_caps_updated
    文档描述与实现一致
- kind: testing
  description: 验证 ops.sub_caps_updated() 中 rq-lock-sensitive kfunc 被拒绝、ops.sub_ecaps_updated()
    中成功
- kind: discussion
  description: 提议为 misuse 增加更明确提示，并同步 sub-scheduler 文档
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261125-029
- sched-20261127-015
tags:
- sched_ext
title: 'sched_ext: Clarify ops.sub_caps_updated() context and intended use'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）解决子调度器 `ops.sub_caps_updated()` 回调继承父 scheduler 锁上下文的问题：`scx_bpf_sub_grant()/sub_revoke()` 可在任意 SCX op 中调用，而 `caps_updated_deliver()` 以 `locked_rq=NULL` 同步投递，`__SCX_CALL_OP()` 在 `locked_rq==NULL` 时不改 `scx_locked_rq_state`，于是该回调可能继承父的 rq 锁（如 `ops.enqueue()`/`sub_ecaps_updated()` 中调用），导致子调度器 kfunc 行为不一致（如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 报 "Invalid target CPU" 并中止子调度器）、父锁跨越整棵子树回调被长持有、以及从 `ops.dump*()` 调用时子调 `scx_bpf_dump()` 写入父的 dump。RFC 方案是当 grant/revoke 发生在 SCX op 上下文（持 rq 锁、`kf_tasks[]` 置位、`ops.select_cpu()` 或 dump 中）时把投递延迟到 per-CPU hard irq_work，使 `ops.sub_caps_updated()` 始终在无锁上下文运行；patch 2 新增 `sub_caps_ctx` selftest。属 RFC，无当日评审。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>：**Tejun Heo 明确反对延迟投递方向**——同步投递是有意设计（deferred 后在多路竞争更新下语义不清）；`ops.sub_caps_updated()` 的唯一职责是把 grant/revoke 传播给子调度器，而「在 CPU 上真正生效后报告变化」是 `ops.sub_ecaps_updated()` 的职责（在持 rq 锁下运行），因此像设置 cpuperf 这类对 caps 的后续操作应放在后者；RFC 列出的失败模式都是自找的（如子调度器在 `ops.sub_caps_updated()` 中调 `scx_bpf_cidperf_set()`，或父在 `ops.dump*()` 中 grant），且都不 critical；Tejun 反问「Isn't this more of a documentation problem than anything else?」。
- sched-20261201（今天）：路线由 RFC 改为**文档澄清补丁**。v1（2026-11-30，`<20261130125422.3895514-1-jpiecuch@google.com>`）经 Tejun 评审后，作者回复「Good catch, thanks. Agreed, thanks. Makes sense -- will address all of the above in v2.」并发出 **v2**（`<20261130173531.340393-1-jpiecuch@google.com>`）：在 `@sub_caps_updated`、`struct scx_caps_updated`、`scx_bpf_sub_grant()`、`scx_bpf_sub_revoke()` 的文档注释中澄清——同步投递在释放 shard lock 后发生并继承调用者锁上下文；并发更新合并到 in-flight 投递、由 in-flight 调用者以上下文投递；`scx_sub_seed_caps()` 投递 ops ready 前的更新；该回调只用于追踪持有 caps 与向子传播，动作（如 `scx_bpf_cidperf_set()`）应放 `ops.sub_ecaps_updated()`。**Tejun 随后回复「Applied to sched_ext/for-7.5」**（注意是 for-7.5 分支）。同作者另发 patchset `sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()` 并进 for-7.4-fixes，在运行时强制该约束。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）`scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 在 `scx_kfunc_ids_any` 中，父 scheduler 可从任意 op 调用。它们在返回前通过 `caps_updated_deliver()` → `SCX_CALL_OP(sch, sub_caps_updated, NULL, ...)` 同步向受影响的子调度器投递 `ops.sub_caps_updated()`。`__SCX_CALL_OP()` 在 `locked_rq` 为 NULL 时不更新 `scx_locked_rq_state`，因此 `ops.sub_caps_updated()` 会继承父调用时的上下文，带来三个问题：

1. **锁上下文不一致**：父从持 rq 锁的 op 调用时 `scx_locked_rq()` 仍指向父的 rq；`scx_kfunc_ids_any` 中的 kfunc 会查询 `scx_locked_rq()`，导致子调度器无安全方式探测自身状态（例如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 触发 `scx_error("Invalid target CPU 1")` 并中止子调度器）。
2. **父锁跨越子树级联的持有时间**：`ops.sub_caps_updated()` 需追踪持有的 shard caps 并向下级联传播，一次 grant/revoke 可同步扇出整棵子树，期间持有父的 rq 锁、`p->pi_lock`（来自 `ops.select_cpu()`）或 `scx_dump_lock`（来自 `ops.dump*()`）。
3. **dump 状态泄漏**：从 `ops.dump*()` 调用时 `scx_dump_data.cpu` 仍置位，子调度器调 `scx_bpf_dump()` 会写入父的 dump 而非失败。

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）Tejun 否定 RFC 的延迟投递方案，认为同步投递是 intentional（延迟后在 competing updates 下语义不清），`ops.sub_caps_updated()` 只用于传播，实际生效后的动作应放 `ops.sub_ecaps_updated()`；现有失败模式都是 misuse，问题更接近文档缺失。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）原 RFC 的代码方案（**已被放弃**）：新增 `caps_updated_deliver_or_defer()`，在调用者持 rq 锁、`kf_tasks[]` 置位、处于 `ops.select_cpu()` 或 dump 中时，把投递延迟到 per-CPU hard irq_work；PM 进行中抑制 kick 改由 `scx_sub_pm_end()` 踢出；`scx_free_pshards()` 释放前丢弃排队条目并 flush 所有 CPU 的 irq_work；patch 2 新增 `sub_caps_ctx` selftest。

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）Tejun 的方向：保留同步语义，明确回调职责与用法；实际动作放 `ops.sub_ecaps_updated()`。

**今日 v1 → v2 方案（纯文档注释补丁，`kernel/sched/ext/internal.h`、`kernel/sched/ext/sub.c`，+34/-9）**：

- `struct sched_ext_ops::sub_caps_updated` 文档改为：回调由父的 `scx_bpf_sub_grant()` 或祖先的 `scx_bpf_sub_revoke()` 在 shard lock 释放后**同步**投递；它继承该调用者持有的锁上下文（如 rq 锁，或从 unlocked 调用者来的 unlocked），并可能在该变化于某 CPU 生效之前运行；若该 shard 已有 in-flight 投递，并发更新会折入其缓冲区，由 in-flight 调用者从自己的上下文投递（可能在竞争 kfunc 返回之后）；子 ops 就绪前的更新由 `scx_sub_seed_caps()` 以 unlocked 方式投递。
- 明确「Use this only to track held caps and propagate grants and revokes to children via `scx_bpf_sub_grant()` / `scx_bpf_sub_revoke()`. Do not act on caps here (e.g. deciding if a task can run on a cpu or calling rq-lock-sensitive kfuncs such as `scx_bpf_cidperf_set()`). Acting on caps belongs in `ops.sub_ecaps_updated()`, which runs with the cid's rq lock held once the change is in effect on the cpu.」
- `struct scx_caps_updated` 注释把「(3) leads to deferred delivery」改为「(3) leads to delivering outside the shard lock」：事件在 shard lock 内累积、释放后同步投递（在 grant/revoke 返回前）；若该 shard 已有 in-flight 投递，竞争 grant/revoke 仅折入并返回，由 in-flight 调用者从自己的上下文投递。
- `scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 的 kernel-doc 增加同样语义的说明（包括 `scx_sub_seed_caps()` 处理 pre-ready 更新、祖先调用者上的 `sub_caps_updated()` 行为）。
- patch 说明作者注明使用了 AI 编码助手并已 review 代码与测试。

## 版本演进与当前进展
*current_version: v2（2026-11-30，`<20261130173531.340393-1-jpiecuch@google.com>`）*。

- 2026-11-25：RFC 2 补丁发出（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>），无 review。
- 2026-11-27：Tejun 否定延迟投递方向，指向文档化与 `ops.sub_ecaps_updated()` 职责划分（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）。
- 2026-11-30：作者按 Tejun 方向改发文档补丁 v1（`<20261130125422.3895514-1-jpiecuch@google.com>`）；Tejun 评审提出若干点，作者回复「Good catch, thanks. Agreed, thanks. Makes sense -- will address all of the above in v2.」并迅速发出 v2（覆盖在途合并投递、祖先 revoke 调用者、`scx_sub_seed_caps()` 处理 pre-ready grant/revoke）。
- 2026-12-01（今天）：Tejun 回复 v2「Applied to sched_ext/for-7.5.」（`<3989d0ff243e75c315cdadbce82b3a19@kernel.org>`），补丁已合入 for-7.5 分支。作者未再发言。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：前一日明确路线——反对延迟投递、同步投递是 intentional、回调只做传播、实际动作放 `ops.sub_ecaps_updated()`、本质是文档问题（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）。今日对 v1 提出评审（邮件正文未在缓存中获取到，v2 changelog 注明三点：在途合并投递由 in-flight 调用者从其上下文交付、`scx_bpf_sub_revoke()` 的祖先调用者、`scx_sub_seed_caps()` 处理任何 pre-ready grant/revoke），并在 v2 上直接合入：「Applied to sched_ext/for-7.5.」。
- **Kuba Piecuch（作者）**：完全接受 Tejun 的方向与评审意见，从 RFC 的延迟投递转向纯文档补丁；v2 补齐三点文档澄清。
- 讨论焦点已收敛：不再修改投递语义；文档明确边界并配合运行时拒绝 patchset（`sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()`，已进 sched_ext/for-7.4-fixes）。无 NAK、无未决分歧。

## 合入评估
*likelihood=merged*。*status=merged_tip*，*merged_branch=sched_ext/for-7.5*。文档澄清补丁 v2 已获 Tejun Heo 合入；配套的运行时拒绝 patchset 也已进 sched_ext/for-7.4-fixes。*blocking_issues*：无。*next_action*：等待 sched_ext/for-7.5 进入上游树；关注文档语义与运行时拒绝行为在后续 sub-scheduler 使用中是否一致。

## 效果评估
属文档/接口语义澄清，无性能数据。实际行为变化体现在配套 patchset（拒绝 rq-lock-sensitive kfunc）；本补丁确保 `ops.sub_caps_updated()` 的锁上下文继承、in-flight 合并投递、`scx_sub_seed_caps()` 行为与「只传播、不做动作」规则被清晰记录。暂无实测数据。

## 我可以参与的点
- **review**：核对文档对 `sub_caps_updated`/`sub_ecaps_updated`、`scx_bpf_sub_grant()/sub_revoke()`、`struct scx_caps_updated` 的描述与实现一致，尤其是 in-flight 合并投递与 `scx_sub_seed_caps()` 的时序表述。
- **testing**：编写/运行 sub-scheduler 场景验证「在 `ops.sub_caps_updated()` 中调用 rq-lock-sensitive kfunc 被拒绝、在 `ops.sub_ecaps_updated()` 中调用成功」，与文档相符。
- **discussion**：在列表提议为 `ops.sub_caps_updated()` 的 misuse 增加更明确的 WARN/错误提示（配合 for-7.4-fixes 的拒绝机制），并确认 sub-scheduler 文档页是否需要同步更新。

## 参考链接
- v2 补丁: https://lore.kernel.org/all/20261130173531.340393-1-jpiecuch@google.com/
- v1 补丁: https://lore.kernel.org/all/20261130125422.3895514-1-jpiecuch@google.com/
- Tejun Heo 评审（被 v2 回应的邮件）: https://lore.kernel.org/all/3ff50fc71138b619629bf83af9618cbe@kernel.org/
- Kuba 回复将改入 v2: https://lore.kernel.org/all/20261130172049.3953897-1-jpiecuch@google.com/
- Tejun 合入通知: https://lore.kernel.org/all/3989d0ff243e75c315cdadbce82b3a19@kernel.org/
- 早期讨论（Tejun 定调文档问题）: https://lore.kernel.org/all/8e4043f995e96c0d4642287bc5009000@kernel.org/
