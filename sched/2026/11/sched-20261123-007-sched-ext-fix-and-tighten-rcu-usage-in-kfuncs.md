# sched_ext: Fix and tighten RCU usage in kfuncs

## TL;DR

Kuba Piecuch（Google）发 2 补丁修复 sched_ext kfunc 的 RCU 标注问题：`scx_bpf_dsq_peek()` 与 `scx_bpf_tid_to_task()` 依赖 `KF_RCU_PROTECTED` 而未自己持 `rcu_read_lock()`，从 `bpf_timer` 回调（由 hrtimer softirq 直接调用、无 trampoline）或 `bpf_preempt_disable()` 下的 sleepable 程序调用时，在 `CONFIG_PROVE_RCU` 内核上触发 suspicious RCU usage 警告（patch 1 加 `guard(rcu)()`）；patch 2 给三个 sub-cap kfunc（`scx_bpf_sub_grant/revoke/caps`）显式加 `guard(rcu)()`，避免未来在这些路径使用 plain `rcu_dereference()` 时重新报锁问题。纯修正 lockdep 误报与前瞻性加固，无功能变化，刚发出暂无 review。

## 背景与问题

多个 sched_ext kfunc 会解引用 RCU 保护的状态却不自己持 `rcu_read_lock()`，而依赖调用者上下文；但调用者上下文不总能满足 `rcu_read_lock_held()`。BPF verifier 把所有 non-sleepable 程序视作处于 RCU read-side section，`KF_RCU_PROTECTED` 也只检查这一点；但 `bpf_timer_cb()` 从 hrtimer softirq 直接调用回调，没有 trampoline 因而也没有 `rcu_read_lock()`：

```
  hrtimer softirq
    bpf_timer_cb()
      timer callback (BPF)
        scx_bpf_dsq_peek()
          rcu_dereference(dsq->first_task)   <- rcu_read_lock_held() == 0
```

在 `CONFIG_PROVE_RCU=y` 下触发警告：`kernel/sched/ext/ext.c:11170 suspicious rcu_dereference_check() usage!`，栈为 `lockdep_rcu_suspicious+0x11a/0x160` ← `scx_bpf_dsq_peek+0x7d/0xd0` ← `bpf_timer_cb+0xf9/0x130`；以及 `kernel/sched/ext/ext.c:11961 suspicious rcu_dereference_check() usage!`，栈 `scx_bpf_tid_to_task+0x2ae/0x2e0` ← `bpf_timer_cb+0xf9/0x130`。在 `bpf_preempt_disable()` 里的 sleepable 程序也命中同一检查。两个上下文实际都是 RCU reader，因此是 lockdep 误报、不是 use-after-free，但会让 PROVE_RCU 内核对任何在 timer 中 peek DSQ 或按 tid 查任务的调度器大量刷警告。

sub-cap kfunc（`scx_bpf_sub_grant()`、`scx_bpf_sub_revoke()`、`scx_bpf_sub_caps()`）可从同一类上下文到达：它们通过 `scx_prog_sched()`、`scx_find_sub_sched()` 查 sched、读 cid 表，并在 revoke 中遍历 `->children`，却只持 `guard(irqsave)()`。例如 `scx_qmap` 的 round-robin bpf_timer 回调会调用 `scx_bpf_sub_revoke()`/`grant()`，其中 `scx_sched_hash` 查找时 `rcu_read_lock_held()==0`。它们目前不出警告只是因为关中断，且路径上的 RCU 检查（`rcu_dereference_all()`、`bpf_rcu_lock_held()`、`rcu_read_lock_any_held()`）接受这种状态；未来若这些路径加入 plain `rcu_dereference()` 就会引入 splat。

## 技术方案

2 补丁（`base-commit: 2f7928516314f37d7cb334675656b4412edc8be3`）：

- **Patch 1 `sched_ext: Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs`**：给 `scx_bpf_dsq_peek()` 与 `scx_bpf_tid_to_task()` 加 `guard(rcu)()`，与 `scx_bpf_cpu_curr()`、`scx_bpf_cid_curr()` 的做法一致。`Fixes: 44f5c8ec5b9a ("sched_ext: Add lockless peek operation for DSQs")`、`Fixes: 41e3312861ea ("sched_ext: add p->scx.tid and SCX_OPS_TID_TO_TASK lookup")`。改动 `kernel/sched/ext/ext.c` +4。
- **Patch 2 `sched_ext: Take rcu_read_lock() explicitly in sub-cap kfuncs`**：给 `scx_bpf_sub_grant()`、`scx_bpf_sub_revoke()`、`scx_bpf_sub_caps()` 加 `guard(rcu)()`（在 `guard(irqsave)()` 之前），与 `scx_bpf_sub_dispatch()`、`scx_bpf_sub_kill_bstr()` 一致；使 RCU section 显式化。`kernel/sched/ext/sub.c` +3，无功能变化。

作者在 cover 中说明补丁用 AI 编码助手协助写成。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123145927.577162-1-jpiecuch@google.com>`，2 补丁）*。首版刚发出，暂无 review 意见。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回复。争议点预计很小：改动遵循现有 `scx_bpf_cpu_curr()`/`scx_bpf_cid_curr()` 与 sub_dispatch/sub_kill_bstr 的既定模式，且作者明确标注这两类上下文是 RCU reader、是 lockdep 误报。需要维护者确认的是 patch 1 的 `Fixes:` 与 patch 2 的前瞻加固是否都值得进 `sched_ext/for-7.4-fixes`。

## 合入评估

*likelihood=medium*。修复小而明确、带双 Fixes 标签与可复现警告栈；但刚发出无 review，且属 PROVE_RCU 警告噪音而非 UAF。*blocking_issues*：等 sched_ext 维护者（Tejun Heo 等）review/ack。*next_action*：维护者确认后收进 sched_ext/for-7.4-fixes。

## 效果评估

无性能数据。效果为消除 `CONFIG_PROVE_RCU=y` 下从 bpf_timer 回调/sleepable+bpf_preempt_disable 上下文调用 `scx_bpf_dsq_peek()`、`scx_bpf_tid_to_task()` 时的 suspicious RCU usage 警告；patch 2 无功能变化。作者未给量化数据（本来即为 lockdep 噪音修复）。

## 我可以参与的点

- **testing**：在 `CONFIG_PROVE_RCU=y` + 使用 bpf_timer 的 scx 调度器（如 scx_qmap）上验证 patch 1 后 `ext.c:11170/11961` 警告消失，且 timer 回调中 `scx_bpf_sub_revoke()/grant()` 无新 splat。
- **review**：核对 `guard(rcu)()` 与 `guard(irqsave)()` 的嵌套顺序在 IRQ-disabled 路径上是否安全、是否引入额外停顿；检查是否还有其它 `KF_RCU_PROTECTED` kfunc 漏加。

## 参考链接

- lore thread（cover）: https://lore.kernel.org/all/20261123145927.577162-1-jpiecuch@google.com/
- patch 1/2: https://lore.kernel.org/all/20261123145927.577162-2-jpiecuch@google.com/
- patch 2/2: https://lore.kernel.org/all/20261123145927.577162-3-jpiecuch@google.com/

---
id: sched-20261123-007
date: '2026-11-23'
subject: "sched_ext: Fix and tighten RCU usage in kfuncs"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261123145927.577162-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261123145927.577162-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123145927.577162-1-jpiecuch@google.com>"
    date: '2026-11-23'
    summary: "2 补丁：给 scx_bpf_dsq_peek/tid_to_task 与三个 sub-cap kfunc 显式加 guard(rcu)"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "44f5c8ec5b9a"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["等待 sched_ext 维护者 review/ack"]
  next_action: "维护者确认后收进 sched_ext/for-7.4-fixes"
contribution_opportunities:
  - kind: testing
    description: "在 CONFIG_PROVE_RCU=y + bpf_timer scx 调度器上验证警告消失且无新 splat"
  - kind: review
    description: "核对 guard(rcu)/guard(irqsave) 嵌套顺序与是否还有遗漏的 KF_RCU_PROTECTED kfunc"
generated_at: "2026-11-24T09:00:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, sched_debug]
---
