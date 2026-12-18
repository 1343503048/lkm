---
id: sched-20261130-015
date: '2026-11-30'
subject: 'sched_ext: sub: Don''t run ops.sub_caps_updated() in an SCX op context'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261125153353.1364467-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261130155148.2948874-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261125153353.1364467-1-jpiecuch@google.com>
  date: '2026-11-25'
  summary: RFC：SCX op 上下文的 sub_caps_updated 延迟到 per-CPU irq_work 投递；新增 sub_caps_ctx
    selftest
  review_outcome: Tejun 反对延迟投递、定性为文档问题并指向 ops.sub_ecaps_updated；11-30 作者撤回 RFC 改为文档
    + 加载时拒绝 kfunc
- version: v1
  msgid: <20261130155148.2948874-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 新方向：文档澄清 sub_caps_updated 上下文与用途 + 加载时拒绝 rq-lock-sensitive kfuncs，附 sub_caps_kfunc
    selftest
  review_outcome: Tejun 已支持拒绝思路并评出文档缺失条件；新补丁集与 selftest 尚无 review
upstream_commit: null
fixes_commit: 5f2a9a4c2e6c
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 文档补丁需按 Tejun 评审修订（in-flight 条件、任意祖先 revoke、seed caps 范围）
  - 新补丁集与 sub_caps_kfunc selftest 尚无 review/实测结果
  - 需确认新 kfunc 过滤不误伤其它 attach 类型的合法调用
  next_action: Kuba 更新文档补丁并等待 Tejun 评审新补丁集；测试者运行 sub_caps_kfunc 验证 7 个负向用例
contribution_opportunities:
- kind: testing
  description: 运行 sub_caps_kfunc selftest 验证 7 个负向用例 -EACCES 与 sub_ecaps_updated 正向用例
- kind: review
  description: 审阅 scx_kfunc_ids_no_sub_caps 与 scx_kfunc_context_filter 早返回的交叉过滤语义
- kind: discussion
  description: 确认并发 shard 更新折叠的观测方式与是否还有其它上下文敏感 kfunc 应列入拒绝集合
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 8
related_articles:
- sched-20261125-029
- sched-20261127-015
tags:
- sched_ext
title: 'sched_ext: sub: Don''t run ops.sub_caps_updated() in an SCX op context'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>：Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）解决子调度器 `ops.sub_caps_updated()` 回调继承父 scheduler 锁上下文的问题：`scx_bpf_sub_grant()/sub_revoke()` 可在任意 SCX op 中调用，而 `caps_updated_deliver()` 以 `locked_rq=NULL` 同步投递，`__SCX_CALL_OP()` 在 `locked_rq==NULL` 时不改 `scx_locked_rq_state`，于是该回调可能继承父的 rq 锁（如 `ops.enqueue()`/`sub_ecaps_updated()` 中调用），导致子调度器 kfunc 行为不一致（如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 报 "Invalid target CPU" 并中止子调度器）、父锁跨越整棵子树回调被长持有、以及从 `ops.dump*()` 调用时子调 `scx_bpf_dump()` 写入父的 dump。RFC 方案是当 grant/revoke 发生在 SCX op 上下文时把投递延迟到 per-CPU hard irq_work；patch 2 新增 `sub_caps_ctx` selftest。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>：**Tejun Heo 明确反对延迟投递方向**——同步投递是有意设计（deferred 后在多路竞争更新下语义不清）；`ops.sub_caps_updated()` 唯一职责是传播 grant/revoke，在 CPU 上真正生效后报告变化是 `ops.sub_ecaps_updated()` 的职责，像设置 cpuperf 这类对 caps 的后续操作应放后者；RFC 列出的失败模式都是自找的，反问「Isn't this more of a documentation problem than anything else?」。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261130-015</a>（今天）：**Kuba 认领并撤回延迟投递 RFC，改为「文档澄清 + 加载时拒绝 rq-lock-sensitive kfuncs」两条线**——Kuba 回复 Tejun 的方案说得通，承诺 drop RFC 并补文档，询问是否也该在加载时拒绝 rq-lock-sensitive kfuncs，Tejun 明确肯定「Oh yeah, if we can reject them, that'd be better」。Kuba 随即发 `sched_ext: Clarify ops.sub_caps_updated() context and intended use`（补丁 + 诚实声明由 AI 编码助手辅助写成），澄清回调同步继承父上下文或由 `scx_sub_seed_caps()` 无锁投递、仅用于记录/传播 caps、动作类操作归 `ops.sub_ecaps_updated()`；Tejun 评审指出文档漏了「该 shard 的投递已在飞行中时，变化仅折叠进缓冲、由正在投递的那个调用者从自己的上下文稍后报告」这一竞态条件，并纠正 `scx_bpf_sub_revoke()` 可被任意祖先调用、`scx_sub_seed_caps()` 的延迟投递不限于 `ops.sub_attach()`。Kuba 同日 23:53 发出新补丁集 `sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()`（2 补丁 + `sub_caps_kfunc` selftest），新增 `scx_kfunc_ids_no_sub_caps` 并在 `scx_kfunc_context_filter()` 中拒绝 `scx_bpf_cidperf_set`、`scx_bpf_locked_rq`、`scx_bpf_dsq_nr_queued`、`scx_bpf_dsq_reenq`、`scx_bpf_reenqueue_local___v2`、`bpf_iter_scx_dsq_destroy`（即 `bpf_for_each(scx_dsq, ...)`）与 `scx_bpf_dump_bstr`，带 7 个负向验证用例。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）`scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 在 `scx_kfunc_ids_any` 中，父 scheduler 可从任意 op 调用。它们在返回前通过 `caps_updated_deliver()` → `SCX_CALL_OP(sch, sub_caps_updated, NULL, ...)` 同步向受影响的子调度器投递 `ops.sub_caps_updated()`。`__SCX_CALL_OP()` 在 `locked_rq` 为 NULL 时不更新 `scx_locked_rq_state`，因此该回调会继承父调用时的上下文，带来三类问题：

1. **锁上下文不一致**：父从持 rq 锁的 op 调用时 `scx_locked_rq()` 仍指向父的 rq，`scx_kfunc_ids_any` 中的 kfunc 会查询 `scx_locked_rq()`，导致子调度器无安全方式探测自身状态（例如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 触发 `scx_error("Invalid target CPU 1")` 并中止子调度器）。
2. **父锁跨越子树级联的持有时间**：`ops.sub_caps_updated()` 需追踪持有的 shard caps 并向下级联传播，一次 grant/revoke 可同步扇出整棵子树，期间持有父的 rq 锁、`p->pi_lock`（来自 `ops.select_cpu()`）或 `scx_dump_lock`。
3. **dump 状态泄漏**：从 `ops.dump*()` 调用时 `scx_dump_data.cpu` 仍置位，子调度器调 `scx_bpf_dump()` 会写入父的 dump 而非失败。

Tejun 在 11-27 已明确这些是 misuse、正确用法应由 `ops.sub_ecaps_updated()` 承担；今天的推进把问题定性为「文档不准确 + 缺少加载时防护」，而不是需要改同步投递语义。

## 技术方案

**旧 RFC 方案（已撤回，仅作背景）**：新增 `caps_updated_deliver_or_defer()`，在调用者有 rq 锁、`kf_tasks[]` 置位、处于 `ops.select_cpu()` 或 dump 中时把 `to_deliver` 拼到全局 pending 列表并踢 per-CPU hard irq_work 投递；PM 中抑制 kick、`scx_free_pshards()` 释放前丢弃并 flush；配套 `sub_caps_ctx` selftest。作者今日撤回。

**今日新方案（与 Tejun 达成的共识）**：

1. **文档补丁 `sched_ext: Clarify ops.sub_caps_updated() context and intended use`**（`kernel/sched/ext/internal.h` +25 行、`sub.c` +7 行）：
   - `@sub_caps_updated` 文档：回调由父的 `scx_bpf_sub_grant()/scx_bpf_sub_revoke()` 在 shard lock 释放后同步投递，或在 `ops.sub_attach()` 播种 grant 时由 `scx_sub_seed_caps()` 无锁投递；因此继承父持有的锁上下文（如 rq 锁）或从无锁调用者运行，并可能在任何 CPU 生效前执行；只应用于跟踪持有的 caps 与向 children 传播 grant/revoke，不要在此执行对 caps 的动作（例如判断任务能否运行、调用 `scx_bpf_cidperf_set()` 等 rq-lock-sensitive kfunc），这些应放到持有 cid 的 rq 锁、生效后运行的 `ops.sub_ecaps_updated()`；
   - `struct scx_caps_updated` 注释把「deferred delivery」改为「accumulate under shard lock, deliver synchronously after release, before grant/revoke returns」；
   - `scx_bpf_sub_grant()`/`scx_bpf_sub_revoke()` 的 kernel-doc 补充投递上下文说明（原 `sub_attach` 时由 `scx_sub_seed_caps()` 解锁投递）。
   - Tejun 评审（`<3ff50fc71138b619629bf83af9618cbe@kernel.org>`）指出需补充：当该 shard 已有投递在飞行中时，`caps_updated_record()` 只把变化折叠进缓冲、kfunc 直接返回，实际由正在投递的调用者从自己的上下文（可能在 kfunc 返回后）报告——这只会在对同一 shard 的更新并发时发生，要求文档覆盖该条件（`@sub_caps_updated`、`struct scx_caps_updated` 与两个 kfunc 注释一致）；另外强调 `scx_bpf_sub_revoke()` 走整棵子树，调用者可为任意祖先而非只有 parent；`scx_sub_seed_caps()` 延迟投递不限于 `ops.sub_attach()`，而是任何在子 ops 就绪前的 grant/revoke。
2. **新补丁集 `sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()`**（`<20261130155148.2948874-1-jpiecuch@google.com>`，2 补丁，+331/-1 行）：
   - Patch 1（`<20261130155148.2948874-2-jpiecuch@google.com>`，`kernel/sched/ext/ext.c` +48/-1）：新增 `scx_kfunc_ids_no_sub_caps` 集合（成员保持同时在 `scx_kfunc_ids_any` 且带匹配 `KF_*` flags）：`scx_bpf_dsq_nr_queued`、`scx_bpf_dsq_reenq`、`scx_bpf_reenqueue_local___v2`、`bpf_iter_scx_dsq_destroy`（连带拒绝 `bpf_for_each(scx_dsq, ...)`）、`scx_bpf_dump_bstr`、`scx_bpf_cidperf_set`、`scx_bpf_locked_rq`。在 `scx_kfunc_context_filter()` 中若 `attach_st_ops_member_off == offsetof(struct sched_ext_ops, sub_caps_updated)` 且 kfunc 在 `scx_kfunc_ids_no_sub_caps` 中，返回 `-EACCES`。`scx_bpf_cpuperf_set()` 原本已因 `sub_caps_updated()` 仅挂在 `sched_ext_ops_cid`、被 `scx_kfunc_ids_cpu_only` 拒绝。带 `Fixes: 5f2a9a4c2e6c ("sched_ext: Add coalescing sub_caps_updated() notifier for sub-schedulers")`、`Cc: stable # v7.3+`、`Link` 指向 Tejun 肯定回复。
   - Patch 2（`<20261130155148.2948874-3-jpiecuch@google.com>`，+283 行）：新增 `sub_caps_kfunc` selftest——正向 cid-form 调度器验证 `ops.sub_caps_updated()` 仍可调用 `scx_bpf_sub_caps/grant/revoke/kill`、`scx_bpf_nr_cids`、`scx_bpf_kick_cid`、`scx_bpf_dsq_peek`、`scx_bpf_task_set_slice`、`scx_bpf_destroy_dsq`，且 `ops.sub_ecaps_updated()` 仍可调 `scx_bpf_cidperf_set`；7 个负向用例 `fail_cidperf`、`fail_locked_rq`、`fail_dsq_nr_queued`、`fail_dsq_reenq`、`fail_reenq_local`、`fail_dsq_iter`、`fail_dump` 验证 verifier 以 `-EACCES` 拒绝。无 patch 1 时测试报 `ERR: sub_caps_kfunc.c:91 fail_cidperf loaded when it should have been rejected`。

## 版本演进与当前进展

*current_version: v1（旧 RFC，2026-11-25，`<20261125153353.1364467-1-jpiecuch@google.com>`；新补丁集同日发布、未标版本号）*。

- 2026-11-25：旧 RFC 2 补丁发出（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-029-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261125-029</a>）。
- 2026-11-27：Tejun 反对延迟投递，定性为 documentation problem 并指向 `ops.sub_ecaps_updated()`（<a class="article-ref" href="/lkm/2026/11/27/sched-20261127-015-sched-ext-sub-don-t-run-ops-sub-caps-updated-in-an-scx-op-co.html">sched-20261127-015</a>）。
- **2026-11-30**：
  - 20:53 Kuba 回复同意 Tejun，宣布 drop RFC、改发文档补丁，并询问是否应加载时拒绝 rq-lock-sensitive kfuncs；22:39 Tejun 回「Oh yeah, if we can reject them, that'd be better.」
  - 20:55 Kuba 发出文档补丁 `sched_ext: Clarify ops.sub_caps_updated() context and intended use`；23:26 Tejun 评审指出 in-flight 竞态条件文档缺失、revoke 调用者可为任意祖先、seed caps 延迟不限于 sub_attach。
  - 23:53 Kuba 发出新补丁集 `sched_ext: Reject rq-lock-sensitive kfuncs from ops.sub_caps_updated()`（2 补丁 + selftest）；23:54 在旧 RFC 线程回帖指向新补丁集（`<20261130155432.3270436-1-jpiecuch@google.com>`）。新补丁集与文档补丁的更新版尚未见 review。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：坚持同步投递语义，反对把 `ops.sub_caps_updated()` 延迟到 irq_work；今日明确支持「加载时拒绝 rq-lock-sensitive kfuncs」（「if we can reject them, that'd be better」）；对文档补丁给出详细修正意见：必须文档化「同 shard 已有投递在飞行中时更新折叠、由在途投递者稍后从自身上下文报告」的条件；`scx_bpf_sub_revoke()` 调用者可任意祖先；`scx_sub_seed_caps()` 解锁投递不限于 `ops.sub_attach()`。
- **Kuba Piecuch（作者）**：完全接受 Tejun 的方向，撤回 RFC，与维护者就文档措辞往返并推出加载时拒绝补丁集；补丁声明使用 AI 编码助手辅助并被作者审阅验证。
- 无 NAK；未决点仅为文档补丁按 Tejun 三条意见修订、以及新补丁集/`sub_caps_kfunc` selftest 的 review。

## 合入评估

*likelihood=medium*。方向已由维护者明确认可——同步语义不改为文档化、并通过 BPF 加载时过滤从根上阻止 misuse，新补丁集小而聚焦（ext.c +48/-1、带 selftest 与 `Cc: stable`）；但新补丁集与文档补丁修订版均未获 review，新补丁集引入的 `scx_kfunc_ids_no_sub_caps` 与 `scx_kfunc_context_filter()` 早返回需要确认不影响既有 `SCX_KF_ALLOW_UNLOCKED` 等 allow-list 逻辑。*blocking_issues*：① 文档补丁需按 Tejun 评审修订（in-flight 条件、任意祖先 revoke、seed caps 范围）；② 新补丁集与 `sub_caps_kfunc` selftest 尚无 review/实测结果；③ 需确认新 kfunc 过滤不会误伤其它 attach 类型的合法 kfunc 调用。*next_action*：Kuba 更新文档补丁并等待 Tejun 评审新补丁集；测试者运行 `sub_caps_kfunc` 验证 7 个负向用例，随后由 sched_ext 树收取（`Cc: stable`）。

## 效果评估

无性能数据。可用复现证据（来自补丁说明）：无 patch 1 时 `sub_caps_kfunc` 的 `fail_cidperf` 程序被 verifier 接受（`ERR: sub_caps_kfunc.c:91 fail_cidperf loaded when it should have been rejected / not ok 1 sub_caps_kfunc`）；patch 1 后 7 个负向用例预期全部 `-EACCES`。文档补丁与旧 RFC 未给出运行时数据；旧 RFC 的 `sub_caps_ctx` selftest 场景（子调度器继承父 rq 锁时 `scx_bpf_cidperf_set()` 报 `Invalid target CPU`）现由加载时拒绝替代其部分防护。

## 我可以参与的点

- **testing**：运行新 `sub_caps_kfunc` selftest（含 7 个负向用例），记录各 kfunc 在 `ops.sub_caps_updated()` 中的验证结果；并验证正向用例里 `ops.sub_ecaps_updated()` 调用 `scx_bpf_cidperf_set()` 仍通过。
- **review**：审阅 `scx_kfunc_ids_no_sub_caps` 与 `scx_kfunc_context_filter()` 早返回位置是否只影响 `sub_caps_updated` 且不破坏 `scx_kfunc_ids_any`/`no_tracing`/`cpu_only` 的既有交叉检查；核对文档补丁是否覆盖 Tejun 提出的 in-flight 投递条件。
- **discussion**：在文档线程中确认「同 shard 并发更新折叠」在用户视角要如何观测（例如是否需要额外 trace/日志），以及是否还有其它对上下文敏感的 kfunc 应列入 `scx_kfunc_ids_no_sub_caps`。

## 参考链接

- 旧 RFC cover: https://lore.kernel.org/all/20261125153353.1364467-1-jpiecuch@google.com/
- 旧 RFC 1/2: https://lore.kernel.org/all/20261125153353.1364467-2-jpiecuch@google.com/
- 旧 RFC 2/2 selftest: https://lore.kernel.org/all/20261125153353.1364467-3-jpiecuch@google.com/
- Tejun 昨日反对延迟投递: https://lore.kernel.org/all/8e4043f995e96c0d4642287bc5009000@kernel.org/
- Kuba 回复（撤回 RFC，问是否拒绝 kfunc）: https://lore.kernel.org/all/20261130125254.1864040-1-jpiecuch@google.com/
- Tejun 赞成拒绝: https://lore.kernel.org/all/aw2KiAUML23tN-L3@slm.duckdns.org/
- 文档补丁: https://lore.kernel.org/all/20261130125422.3895514-1-jpiecuch@google.com/
- Tejun 评文档补丁: https://lore.kernel.org/all/3ff50fc71138b619629bf83af9618cbe@kernel.org/
- 新补丁集 cover: https://lore.kernel.org/all/20261130155148.2948874-1-jpiecuch@google.com/
- 新补丁 1/2（reject kfuncs）: https://lore.kernel.org/all/20261130155148.2948874-2-jpiecuch@google.com/
- 新补丁 2/2（selftest）: https://lore.kernel.org/all/20261130155148.2948874-3-jpiecuch@google.com/
- Kuba 在旧 RFC 线程的通知: https://lore.kernel.org/all/20261130155432.3270436-1-jpiecuch@google.com/
