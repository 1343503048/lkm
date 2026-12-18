# sched_ext: Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs

## TL;DR

Kuba Piecuch 修 sched_ext 两个 kfunc 的 lockdep 误报：`scx_bpf_dsq_peek()` 与 `scx_bpf_tid_to_task()` 用 `rcu_dereference()` 但没显式 `rcu_read_lock()`，依赖 `KF_RCU_PROTECTED`；而 verifier 把每个非 sleepable 程序都视为处于 RCU 读侧临界区（包括 `bpf_timer` 回调），`bpf_timer_cb()` 从 hrtimer softirq 运行且未取 `rcu_read_lock()`，因此从 bpf_timer 回调调用这两个 kfunc 会触发 `WARNING: suspicious RCU usage kernel/sched/ext/ext.c:11170`，在 `bpf_preempt_disable()` 内的 sleepable 程序也一样——这是 lockdep false positive，不是 UAF。v2（单补丁）改为在两个 kfunc 中使用 `rcu_dereference_all()`（匹配 `scx_prog_sched()`、`rhashtable_lookup()`），并顺带把 `scx_bpf_cpu_curr()`/`scx_bpf_cid_curr()` 从 `guard(rcu)()+rcu_dereference()` 改为 `rcu_dereference_all()`，去掉每次调用的 RCU 读侧加/解锁开销；原 patch 2 按 Andrea 意见 drop。Andrea Righi 给 `Reviewed-by`，Tejun Heo 已将其合入 `sched_ext/for-7.4-fixes`。

## 背景与问题

`scx_bpf_dsq_peek()` 与 `scx_bpf_tid_to_task()` 在没有 `rcu_read_lock()` 的情况下调用 `rcu_dereference()`，靠 `KF_RCU_PROTECTED` 标注获得 RCU 保护。但 BPF verifier 把所有非 sleepable 程序都当成在 RCU read-side section 内（包括 `bpf_timer` 回调），而 `bpf_timer_cb()` 从 hrtimer softirq 运行、并没有 `rcu_read_lock()`；因此在这些上下文里调用任一 kfunc 会触发：

```
WARNING: suspicious RCU usage
kernel/sched/ext/ext.c:11170 suspicious rcu_dereference_check() usage!
...
 scx_bpf_dsq_peek+0x7d/0xd0
 bpf_timer_cb+0xf9/0x130
```

在 sleepable 程序里套 `bpf_preempt_disable()` 调用也会触发同样警告。作者指出这两种上下文（关中断 softirq / `bpf_preempt_disable()`）本身都是 RCU 读者，所以是 lockdep 误报、并非 use-after-free；`KF_RCU_PROTECTED` 接受的所有上下文都满足 `rcu_read_lock_any_held()`。

## 技术方案

v2 单补丁（kernel/sched/ext/ext.c，+4/-8）：

- `scx_bpf_dsq_peek()`：`rcu_dereference(dsq->first_task)` → `rcu_dereference_all(dsq->first_task)`；
- `scx_bpf_tid_to_task()`：`rcu_dereference(scx_root)` → `rcu_dereference_all(scx_root)`；
- `scx_bpf_cpu_curr()` 与 `scx_bpf_cid_curr()`：去掉 `guard(rcu)()`，把 `rcu_dereference(cpu_rq(cpu)->donor)` 改为 `rcu_dereference_all(cpu_rq(cpu)->donor)`，避免每次调用都做多余的 RCU read-side lock/unlock 记账（既然调用上下文已保证满足 `rcu_read_lock_any_held()`）；
- `Fixes: 44f5c8ec5b9a`（Add lockless peek operation for DSQs）与 `Fixes: 41e3312861ea`（add p->scx.tid and SCX_OPS_TID_TO_TASK lookup）；注明由 AI 编码助手协助编写。

v1 原为 2 补丁，其中 patch 2「sched_ext: Take rcu_read_lock() explicitly in sub-cap kfuncs」按 Andrea 意见在 v2 中删除。

## 版本演进与当前进展

*current_version: v2（2026-11-24，`<20261124103043.339553-1-jpiecuch@google.com>`，单补丁）*。

- v1（`<20261123145927.577162-1-jpiecuch@google.com>`，2 补丁）：对每个调用加显式 RCU lock 保护（patch 2）；Andrea 评审建议「express the existing protection in the dereference checks instead of adding an RCU lock/unlock pair to every call」，具体改用 `rcu_dereference_all()` 并 drop patch 2。
- v2（今天）：按 Andrea 意见改为 `rcu_dereference_all()` 并扩展覆盖 `scx_bpf_cpu_curr()/scx_bpf_cid_curr()`、drop patch 2；Andrea 随即 `Reviewed-by`；Tejun 回复「Applied to sched_ext/for-7.4-fixes with the following tags added: Reviewed-by: Andrea Righi」。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 共同维护者）**：反对在每个 kfunc 调用上加 RCU lock/unlock 对——「Can we express the existing protection in the dereference checks instead of adding an RCU lock/unlock pair to every call?」建议 `rcu_dereference_all(dsq->first_task)`/`rcu_dereference_all(scx_root)`，它接受显式 RCU 读者以及 preempt/softirq/irq disabled 提供的隐式保护，同时保留 pointer-access ordering 与 lockdep 检查；并明确「I'd drop this patch」对于 patch 2（IRQ-disabled 区域已提供所需生命周期保护、现有检查能识别；未来若新增解引用应使用适当的 check，不要为可能性在每个调用上增加 RCU 读侧簿记）。v2 后给 `Reviewed-by: Andrea Righi`。
- **Tejun Heo（sched_ext 维护者）**：`Applied to sched_ext/for-7.4-fixes with the following tags added: Reviewed-by: Andrea Righi`——已合入。
- **Kuba Piecuch（作者）**：接受全部意见，v2 同时转换 `scx_bpf_cpu_curr()`/`scx_bpf_cid_curr()` 以保持一致并去掉 `guard(rcu)()`。
- 无 NAK；已被收取。

## 合入评估

*likelihood=merged*。Tejun 已合入 `sched_ext/for-7.4-fixes` 并加 Reviewed-by 标签；未给 upstream commit hash（邮件未提供）。*blocking_issues*：无。*next_action*：关注 sched_ext/for-7.4-fixes 进入 mainline 的落地；无需额外动作。

## 效果评估

无性能数据；修复的是 lockdep 误报（`WARNING: suspicious RCU usage`）并去掉 `scx_bpf_cpu_curr()`/`scx_bpf_cid_curr()` 每次调用的 RCU lock/unlock 开销（定性）。正确性不变：`KF_RCU_PROTECTED` 的各上下文均满足 `rcu_read_lock_any_held()`，不会引入 UAF。

## 我可以参与的点

当前阶段暂无明显参与空间（已合入 sched_ext/for-7.4-fixes），可持续观察后续版本。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261124103043.339553-1-jpiecuch@google.com/
- v1: https://lore.kernel.org/all/20261123145927.577162-1-jpiecuch@google.com/
- Andrea 评审 patch 1: https://lore.kernel.org/all/awVEFDoGl0ZqiHN_@gpd4/
- Andrea 评审 patch 2: https://lore.kernel.org/all/awVEqEZdHReap399@gpd4/
- Andrea Reviewed-by: https://lore.kernel.org/all/awV1fKEL2vbN8tf1@gpd4/
- Tejun Applied: https://lore.kernel.org/all/6a0ed81b224fe5e2f09fb1415b3c4b07@kernel.org/

---
id: sched-20261124-017
date: '2026-11-24'
subject: "sched_ext: Fix suspicious RCU usage in KF_RCU_PROTECTED kfuncs"
subsystem: sched
type: fix
status: merged_tip
severity: low
thread_root_msgid: "<20261123145927.577162-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261124103043.339553-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: [Tejun Heo, Andrea Righi]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261123145927.577162-1-jpiecuch@google.com>"
    date: '2026-11-23'
    summary: "2 补丁：用显式 RCU lock 修 suspicious RCU 警告；sub-cap kfunc 显式 rcu_read_lock()"
    review_outcome: "Andrea 要求改用 rcu_dereference_all() 并 drop patch 2"
  - version: v2
    msgid: "<20261124103043.339553-1-jpiecuch@google.com>"
    date: '2026-11-24'
    summary: "单补丁：scx_bpf_dsq_peek/tid_to_task 改用 rcu_dereference_all()，并转换 cpu_curr/cid_curr，去掉 guard(rcu)()"
    review_outcome: "Andrea Reviewed-by；Tejun 合入 sched_ext/for-7.4-fixes"
upstream_commit: null
fixes_commit: "44f5c8ec5b9a"
merged_branch: "sched_ext/for-7.4-fixes"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "已合入 sched_ext/for-7.4-fixes，关注进入 mainline"
contribution_opportunities: []
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 7
related_articles: []
tags: [sched_ext]
---
