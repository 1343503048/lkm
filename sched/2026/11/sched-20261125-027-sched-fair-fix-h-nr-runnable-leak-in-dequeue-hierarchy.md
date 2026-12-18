# sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()

## TL;DR

Prabhakar Mahadev Lad 的补丁修 `dequeue_hierarchy()` 中 `h_nr_runnable` 计数泄漏。Vlad Poenaru 当日报告该泄漏在 Meta 的 v7.4-rc4 基线内核上可导致机器崩溃：176-CPU x86_64 机器跑 1 小时 stress-ng soak，16 台里 15 台触发 `Oops: divide error`（`RIP: update_load_avg+0x267/0x800`，调用链 `task_tick_fair → hrtick → __hrtimer_run_queues → hrtimer_interrupt`），v7.4-rc3 基线则 0 台崩溃；泄漏使 `tg->runnable_avg >> 10` 超过 `INT_MAX`、`tg_tasks()` 返回负值，最终令 `update_tg_cfs_load()` 的 u32 除数变成 0。Vlad 手动把同一处单行改动套到崩溃的 v7.4-rc4 内核上，一次 200 轮 soak 无崩溃，并认为应在 v7.4 发布前走 sched/urgent。作者回复感谢测试并向 Ingo 询问应 rebase 到哪个分支。

## 背景与问题

`dequeue_hierarchy()` 中对 `h_nr_runnable` 的维护存在泄漏，导致 `tg->runnable_avg` 持续累积。Vlad Poenaru 给出崩溃链条与影响：

- 在 Meta 内部基于 v7.4-rc4 的内核上，176-CPU x86_64 机器跑 1 小时 stress-ng soak 时出现 `Oops: divide error: 0000 [#1] SMP NOPTI`，`RIP: 0010:update_load_avg+0x267/0x800`，调用栈为 `task_tick_fair` → `hrtick` → `__hrtimer_run_queues` → `hrtimer_interrupt`。
- 16 台跑 soak 的机器中 15 台以此方式崩溃，余下 1 台无崩溃记录；基于 v7.4-rc3 的内核跑同样 soak 均未崩溃。
- 机理：`update_tg_cfs_load()` 的除数是 `scale_load_down(gcfs_rq->load.weight)` 截断为 u32；当时该 weight 为 `0xfff8000000000000`，截断后 u32 除数为 0。泄漏的计数把 `tg->runnable_avg >> 10` 推过 `INT_MAX`，`tg_tasks()` 因此返回负 int，`calc_concur_shares()` 把负值传给 `clamp_t()` 作为 upper bound，进而变成 group entity 的 weight，最终在 `update_load_avg` 触发除零。

## 技术方案

补丁为针对 `dequeue_hierarchy()` 中 `h_nr_runnable` 泄漏的修复（单行改动；完整 diff 未在当日缓存中，Vlad 描述为「one-line change」）。Vlad 说明上下文差异：该补丁基于 sched/core，不能直接应用到 sched/urgent 或 Linus 的树——在那些树中 `486c3d06b902 ("sched/fair: Avoid transient double accounting for delayed tasks")` 已在 v7.4-rc4 中，导致 `h_nr_runnable` 那一行位于 `h_nr_idle` 行之前（顺序不同）。他将同一处单行改动手动套到崩溃的 v7.4-rc4 基线内核上验证。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>`）*。

- 原补丁 2026-11-23 发出（基于 sched/core）。
- 今天（2026-11-25）：Vlad 报告崩溃复现、机理与测试结果（Tested-by）；作者 Prabhakar 回复感谢并询问 Ingo「on which branch should I rebase this patch」。尚无新版本。

## Maintainer 意见与讨论焦点

- **Vlad Poenaru（报告/测试者）**：认为这是会崩溃的严重泄漏，应作为紧急修复走 sched/urgent 在 v7.4 发布前合入；已给出 v7.4-rc4 上的手工验证（一次 200 轮 soak 无崩溃）与详细除零机理。
- **Prabhakar Mahadev Lad（作者）**：感谢测试，向 Ingo Molnar 询问应基于哪个分支 rebase（因 sched/core 与 sched/urgent/Linus 树上下文不同）。
- 当日缓存中 Ingo Molnar/Peter Zijlstra 尚未回帖；无 NAK。

## 合入评估

*likelihood=high*。缺陷可导致大规模机器（15/16）崩溃，已有明确根因、单行修复与 v7.4-rc4 手工验证，严重度高；但补丁上下文需按 Ingo 指示 rebase 到 sched/urgent 以进入 v7.4 修复窗口，且目前只跑了 1 次 200 轮 soak 验证。*blocking_issues*：① 等待 Ingo 明确目标分支并 rebase（sched/core 版本无法直接 apply 到含 `486c3d06b902` 的 sched/urgent/Linus 树）；② 验证轮次有限（1 次 soak 完成 200 轮）。*next_action*：作者按 Ingo 指定分支 rebase 重发，维护者尽快收取进 sched/urgent 并考虑 stable 回合。

## 效果评估

Vlad Poenaru 的实测结果：

- v7.4-rc4 基线内核（176-CPU x86_64，1 小时 stress-ng soak）：16 台中 15 台 `Oops: divide error`，RIP `update_load_avg+0x267/0x800`；v7.4-rc3 基线 0 台崩溃。
- 手工应用同一单行改动到 v7.4-rc4 基线内核后：一次 soak 完成全部 200 轮无崩溃。

属崩溃复现与修复验证数据，非性能数据。

## 我可以参与的点

- **testing**：在 v7.4-rc4 / sched/urgent 基线上应用 rebase 后的补丁，跑多轮 stress-ng soak 与 `hrtick` 相关负载，验证 `h_nr_runnable`/`tg->runnable_avg` 不再泄漏、无除零崩溃。
- **review**：核对 `dequeue_hierarchy()` 中 `h_nr_runnable` 与 `h_nr_idle` 行的上下文差异（含 `486c3d06b902` 后的顺序），确保 rebase 后的单行修复在各分支语义等价。
- **testing**：构造 `tg->runnable_avg` 累积到接近 `INT_MAX` 的边界测试，验证 `tg_tasks()`/`calc_concur_shares()` 不会返回负值。

## 参考链接

- 原补丁: https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/
- Vlad Poenaru 报告与 Tested-by: https://lore.kernel.org/all/20261125142729.3161777-1-vlad.wing@gmail.com/
- Prabhakar 回复: https://lore.kernel.org/all/TY4PR01MB4439291AF94A62433D8B56E932AA432@TY4PR01MB443929.jpnprd01.prod.outlook.com/

---
id: sched-20261125-027
date: '2026-11-25'
subject: "sched/fair: Fix h_nr_runnable leak in dequeue_hierarchy()"
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: "<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>"
lore_url: "https://lore.kernel.org/all/20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com/"
authors: [Prabhakar Mahadev Lad]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123001213.7609-1-prabhakar.mahadev-lad.rj@bp.renesas.com>"
    date: '2026-11-23'
    summary: "修 dequeue_hierarchy() 中 h_nr_runnable 泄漏（单行改动），防止 runnable_avg 溢出导致除零崩溃"
    review_outcome: "Vlad 报告 15/16 机器崩溃并手工验证单行修复；作者问 Ingo 应 rebase 分支"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "等待 Ingo 明确目标分支并 rebase（sched/core 版本无法直接 apply 到含 486c3d06b902 的 sched/urgent/Linus 树）"
    - "验证仅 1 次 200 轮 soak"
  next_action: "作者按 Ingo 指定分支 rebase 重发，争取 v7.4 前进 sched/urgent"
contribution_opportunities:
  - kind: testing
    description: "rebase 后在 v7.4-rc4/sched/urgent 跑多轮 stress-ng soak 验证无除零崩溃与计数泄漏"
  - kind: review
    description: "核对 h_nr_runnable/h_nr_idle 上下文差异与 rebase 后语义等价性"
  - kind: testing
    description: "构造 tg->runnable_avg 接近 INT_MAX 的边界测试验证无负值"
generated_at: "2026-11-26T01:00:00+08:00"
source_email_count: 2
related_articles: []
tags: [cfs, crash]
---
