# sched_ext: sub: Don't run ops.sub_caps_updated() in an SCX op context

## TL;DR

Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）解决子调度器 `ops.sub_caps_updated()` 回调继承父 scheduler 锁上下文的问题：`scx_bpf_sub_grant()/sub_revoke()` 可在任意 SCX op 中调用，而 `caps_updated_deliver()` 以 `locked_rq=NULL` 同步投递，`__SCX_CALL_OP()` 在 `locked_rq==NULL` 时不改 `scx_locked_rq_state`，于是该回调可能继承父的 rq 锁（如 `ops.enqueue()`/`sub_ecaps_updated()` 中调用），导致子调度器 kfunc 行为不一致（如 `scx_bpf_cidperf_set()` 对父 rq 之外的 cid 报 "Invalid target CPU" 并中止子调度器）、父锁跨越整棵子树回调被长持有、以及从 `ops.dump*()` 调用时子调 `scx_bpf_dump()` 写入父的 dump。RFC 方案是当 grant/revoke 发生在 SCX op 上下文（持 rq 锁、`kf_tasks[]` 置位、`ops.select_cpu()` 或 dump 中）时把投递延迟到 per-CPU hard irq_work，使 `ops.sub_caps_updated()` 始终在无锁上下文运行；patch 2 新增 `sub_caps_ctx` selftest。属 RFC，无当日评审。

## 背景与问题

`scx_bpf_sub_grant()` 与 `scx_bpf_sub_revoke()` 在 `scx_kfunc_ids_any` 中，父 scheduler 可从任意 op 调用。它们在返回前通过 `caps_updated_deliver()` → `SCX_CALL_OP(sch, sub_caps_updated, NULL, cu->cmask_arena_out, caps)` 同步向受影响的子调度器投递 `ops.sub_caps_updated()`。`__SCX_CALL_OP()` 在 `locked_rq` 为 NULL 时不更新 `scx_locked_rq_state`，因此与其他「要么总是 unlocked、要么总是持已知 rq 锁」的 SCX op 不同，`ops.sub_caps_updated()` 会继承父调用时的上下文，带来三个问题：

1. **锁上下文不一致**：父从 `ops.sub_attach()` 或 BPF timer 调用时 `scx_locked_rq()` 为 NULL；从持 rq 锁的 op 调用时 `scx_locked_rq()` 仍指向父的 rq。例：`scx_qmap` 嵌套三层时，`ops.sub_ecaps_updated()` 在 `execute_partition() → apply_partition()` 处理 pending `PART_REDISTRIBUTE` 时，会让孙调度器的 `ops.sub_caps_updated()` 在中间 scheduler 的 rq 锁下运行。`ops.sub_caps_updated()` 没有 `scx_kf_allow_flags[]` 条目（只允许通用 any/idle/cid kfunc 集），但 `scx_kfunc_ids_any` 中的 kfunc 会查询 `scx_locked_rq()`，子调度器无安全方式探测自身状态：`scx_bpf_locked_rq()` 在 unlocked 时中止子；`scx_bpf_dsq_reenq()` 的 `SCX_DSQ_LOCAL` 与 `scx_bpf_dsq_nr_queued()` 解析为 `scx_locked_rq() ?: this_rq()`；`scx_bpf_cidperf_set()`（例如对已生效 `SCX_CAP_PERF` 的 cid）在 unlocked 下可跨所有 cid，但在父 rq 之外的任何 cid 上会中止子。邮件给出复现栈：`enqueue_task_scx(rq2, p)` 持 rq2 调父 `enqueue` → `scx_bpf_sub_grant(C, SCX_CAP_PERF, cids)` → 子 `sub_caps_updated()` 调 `scx_bpf_cidperf_set(CPU 1 的 cid)` → `scx_error("Invalid target CPU 1")`，子 scheduler 被 runtime error 禁用。
2. **父锁跨越子树级联的持有时间**：`ops.sub_caps_updated()` 需追踪持有的 shard caps 并向下级联传播 grant/revoke；一次 grant/revoke 可同步扇出整棵子树（最多 `SCX_SUB_MAX_DEPTH` 层、每层多子），期间持有父的 rq 锁、`p->pi_lock`（来自 `ops.select_cpu()`）或 `scx_dump_lock`（来自 `ops.dump*()`），延迟竞争这些锁的其他 CPU。
3. **dump 状态泄漏**：从 `ops.dump*()` 调用时 `scx_dump_data.cpu` 仍置位，子调度器调 `scx_bpf_dump()` 会通过 `scx_bpf_dump_bstr()` 的检查并写入父的 dump，而非失败。

## 技术方案

RFC 比较三个方向：

- **限制 `scx_bpf_sub_grant()/sub_revoke()` 只能在 unlocked op 中调用**：避免延迟投递，但会禁止从 rq-locked 回调（如 `scx_qmap` 的 `ops.sub_ecaps_updated()`）重新分配 caps。
- **保持同步投递**，单独处理 `scx_dump_data`（或在 dump 期间拒绝 grant/revoke），并在文档中说明 `ops.sub_caps_updated()` 继承调用者锁上下文：避免 irq_work，保持 kfunc 无死锁，但代价是锁上下文不一致、父锁跨越子树级联。
- **本系列：在 SCX op 上下文中延迟投递到 irq_work**：允许从任意 op 调用 grant/revoke，同时给 `ops.sub_caps_updated()` 一致的 unlocked 上下文，并在子树回调执行前释放父锁与 dump 状态；代价是额外 irq_work、hotplug、PM 与 teardown 机制。

具体补丁：

- **Patch 1 `sched_ext: sub: Defer ops.sub_caps_updated() out of SCX op contexts`**（`Fixes: 5f2a9a4c2e6c "sched_ext: Add coalescing sub_caps_updated() notifier for sub-schedulers"`，`Cc: stable # v7.3+`）：新增 `caps_updated_deliver_or_defer()`。当调用者有 rq 锁、`kf_tasks[]` 置位、处于 `ops.select_cpu()` 或正在 dump（新增 `scx_in_dump()` 检查 `READ_ONCE(scx_dump_data.cpu) == raw_smp_processor_id()`）时，把 `to_deliver` 列表拼到全局 pending 列表并踢本 CPU 的 per-CPU hard irq_work 投递（本 CPU offline 时踢一个 online CPU 的）；PM 进行中抑制 kick（`irq_work_queue()` 在 syscore 阶段可能异常），改由 `scx_sub_pm_end()` 踢出排队的投递；排队节点保持 in-flight 以便后续更新继续合并（coalesce）；`scx_free_pshards()` 释放调度器 pshards 前先丢弃该调度器排队条目并 flush 所有 CPU 的 irq_work。同时在 `struct sched_ext_ops` 文档中注明该回调即使父在 rq 锁/`ops.select_cpu()`/`ops.dump*()` 中调用也会 unlocked 运行；diff 3 文件 +139/-4（`ext.c` +6、`internal.h` +8、`sub.c` +129 增 4 删）。
- **Patch 2 `selftests/sched_ext: Test that ops.sub_caps_updated() runs unlocked`**：新增 `sub_caps_ctx` 测试——一个 cid-form root 调度器在 `ops.enqueue()`（`SCX_CAP_PERF`）与 `ops.select_cid()`（`SCX_CAP_PREEMPT`）中向子 sub-scheduler 反复 grant/revoke caps，子的 `ops.sub_caps_updated()` 对每个 cid 调 `scx_bpf_cidperf_set()`，若继承父的 rq 锁就会中止子；单 CPU 上跳过（唯一 cid 即父 rq）。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-25，`<20261125153353.1364467-1-jpiecuch@google.com>`）*。当日发出 RFC 2 补丁并说明三个备选方向的取舍，无评审回复。

## Maintainer 意见与讨论焦点

- 当日缓存无维护者或 reviewer 回帖；作者明确表示「Sending as an RFC because there is no obvious best way to resolve this」，列出三种方案及各自代价。
- 无 NAK；未决点是选择「限制 grant/revoke 到 unlocked op」「保持同步+文档/单独处理 dump」还是「op 上下文延迟投递」三条路线，以及延迟投递的 irq_work/hotplug/PM/teardown 复杂度。

## 合入评估

*likelihood=low*。方案问题分析详尽、有 selftest 复现路径与 Fixes/Cc stable 标签，但仍是 RFC，作者自认无最佳方案，三条路线需维护者（Tejun）定调；且延迟投递引入 per-CPU irq_work、PM 抑制/恢复与 pshard 释放同步等生命周期机制，复杂度较高。*blocking_issues*：① 需维护者选择方案方向；② irq_work 投递在 hotplug/PM/teardown 下的正确性待评审；③ 无实测数据。*next_action*：等待 Tejun/子调度器作者反馈，确定方向后转正式补丁。

## 效果评估

无性能数据。Patch 2 的 `sub_caps_ctx` selftest 提供了可复现的失败路径（子在 `ops.sub_caps_updated()` 继承父 rq 锁时 `scx_bpf_cidperf_set()` 对非父 rq 的 cid 触发 `scx_error("Invalid target CPU ...")` 并中止子）；邮件未给延迟/开销数字，延迟投递的额外 irq_work 开销作者仅定性提及。

## 我可以参与的点

- **testing**：在 SMP 多 cid 环境运行 `sub_caps_ctx` selftest，验证打补丁后子 `ops.sub_caps_updated()` 在无锁上下文对所有 cid 调 `scx_bpf_cidperf_set()` 成功、无中止；并压测多层 sub-scheduler grant/revoke 下无 irq_work 丢失或重复投递。
- **review**：审阅 `caps_updated_deliver_or_defer()` 的 irq_work/PM/hotplug 生命周期（`scx_sub_pm_end()`、`scx_free_pshards()` flush、in-flight 节点继续 coalesce）是否正确无 UAF。
- **discussion**：在三条备选路线中给出取舍意见（例如是否可在 dump 中直接拒绝 grant/revoke 而保留同步投递，以减少复杂度）。

## 参考链接

- RFC cover: https://lore.kernel.org/all/20261125153353.1364467-1-jpiecuch@google.com/
- RFC 1/2: https://lore.kernel.org/all/20261125153353.1364467-2-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125153353.1364467-3-jpiecuch@google.com/

---
id: sched-20261125-029
date: '2026-11-25'
subject: "sched_ext: sub: Don't run ops.sub_caps_updated() in an SCX op context"
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: "<20261125153353.1364467-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261125153353.1364467-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261125153353.1364467-1-jpiecuch@google.com>"
    date: '2026-11-25'
    summary: "SCX op 上下文的 sub_caps_updated 延迟到 per-CPU irq_work 投递，确保回调总是 unlocked；新增 sub_caps_ctx selftest"
    review_outcome: "RFC 刚发出，暂无评审"
upstream_commit: null
fixes_commit: "5f2a9a4c2e6c"
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "RFC 尚无维护者定调三条方案路线"
    - "延迟投递的 irq_work/PM/hotplug/teardown 生命周期正确性待评审"
    - "无实测数据"
  next_action: "等待 Tejun 等反馈确定方向，转正式补丁"
contribution_opportunities:
  - kind: testing
    description: "SMP 多 cid 跑 sub_caps_ctx 并压测多层 grant/revoke 的 irq_work 投递"
  - kind: review
    description: "审阅 caps_updated_deliver_or_defer 的 PM/hotplug/pshard 释放生命周期"
  - kind: discussion
    description: "在三条备选路线中给出取舍意见"
generated_at: "2026-11-26T01:06:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext]
---
