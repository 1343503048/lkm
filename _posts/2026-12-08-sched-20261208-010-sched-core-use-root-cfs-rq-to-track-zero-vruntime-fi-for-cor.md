---
id: sched-20261208-010
date: '2026-12-08'
subject: 'sched/core: Use root cfs_rq to track zero_vruntime_fi for core-wide pick'
subsystem: sched
type: regression
status: merged_tip
severity: high
thread_root_msgid: <20260605105513.354837583@infradead.org>
lore_url: https://lore.kernel.org/all/20260605105513.354837583@infradead.org/
authors:
- K Prateek Nayak
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <62eceff0-a653-4511-b87a-6df547c78ef5@amd.com>
  date: '2026-12-08'
  summary: se_fi_update() 改为 cfs_rq_fi_update() 直接更新 rq->cfs.zero_vruntime_fi，并在 cfs_prio_less()
    中恢复丢失的 zero_vruntime_fi 更新；附 cyclictest tail latency 数据，Fixes 85570f10a4c6
  review_outcome: Mihail 指出注释旧名 nit；Peter 回复 Fixed, thanks!；12-08 合入 tip/sched/core（ff8007b7c4a1，Ingo
    Molnar committer）
upstream_commit: ff8007b7c4a1c44253b9768ad665192e34254a63
fixes_commit: 85570f10a4c6
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 进入主线；确认回归跟踪 issue 关闭，并视需要评估 stable/长期支持版本回移
contribution_opportunities:
- kind: testing
  description: 在多 SMT 拓扑、PREEMPT_LAZY/非 lazy、开/关 cookie 与 coresched stress 下复测 cyclictest
    tail latency
- kind: review
  description: 核对 cfs_prio_less enqueue 路径的 forceidle_seq/in_fi 取值与所有 zero_vruntime_fi
    读取点的一致性
- kind: discussion
  description: 确认 regzbot 状态与 Closes 报告关闭，评估 85570f10a4c6 之后版本的 stable 回移
- kind: extend
  description: 排查单 rq 转换是否遗漏其它 per-cfs_rq 状态并补测试
generated_at: '2026-12-08T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261207-016
tags:
- core_sched
- eevdf
- regression
- perf
title: 'sched/core: Use root cfs_rq to track zero_vruntime_fi for core-wide pick'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-016-core-scheduling-latency-with-idle-load.html">sched-20261207-016</a>：Thorsten Leemhuis（regressions 跟踪）向 Prateek、Mihail 追问「core scheduling latency with idle load」这个回归是否曾被合入或以其他方式修复，注意到一些针对 culprit 中 bug 的改动看起来并不相同；Peter Zijlstra 随后明确回答「It has not; Prateek, can you write a proper Changelog to go with it?」——即修复尚未应用，需要 Prateek 补写正式 changelog。当日缓存只有这两封短回复，未包含原始回归报告、culprit commit、补丁正文或复现条件；可见状态是修复自 2026-06 起长期搁置且缺少 changelog，合入可能性低。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-010-sched-core-use-root-cfs-rq-to-track-zero-vruntime-fi-for-cor.html">sched-20261208-010</a>（今天）：**K Prateek Nayak 发出正式修复补丁并获 Peter Zijlstra 接受、当日合入 `tip/sched/core`**。补丁 `sched/core: Use root cfs_rq to track zero_vruntime_fi for core-wide pick` 基于 `tip:sched/urgent`（`c8d7d8951baa`）：在 flattened/单 rq cgroup pick 之后，vruntime 追踪只在 root cfs_rq，`zero_vruntime_fi` 也应由 root 跟踪；补丁把 `se_fi_update()` 重命名为 `cfs_rq_fi_update()` 直接更新 `rq->cfs.zero_vruntime_fi`，并在转换中丢失的 `cfs_prio_less()` 内重新加入 `zero_vruntime_fi` 更新（该函数在任务 enqueue 入 rbtree 时经 `rb_sched_core_less() → __sched_core_less() → prio_less() → __prio_less() → cfs_prio_less()` 被调用），保证首次 enqueue 到 idle CPU 时在 wakeup/migration 不能立刻抢占 core-wide pick 的情况下 `zero_vruntime_fi` 仍正确反映。K Prateek 给出 cyclictest tail latency：**i7-1185G7（4C/8T，PREEMPT_LAZY，HZ=300）** v7.4-rc3 cookie 3290 → 54（no cookie 53 不变）；**第四代 AMD EPYC（PREEMPT_LAZY，HZ=250，HRTICK）** v7.4-rc6 cookie 3160 → 64（no cookie 63 不变）；并称已在带 sched-messaging coresched stress 的机器上运行数小时正常。补丁带 `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`、`Closes` 回归链接、`Debugged-by`/`Tested-by: Mihail Mihov`。Mihail 指出 `se_fi_update()` 名称和「in a CFS hierarchy」注释未更新（`cfs_prio_less()` 注释也仍提旧名）；Peter Zijlstra 回复「Fixed, thanks!」；约一小时后 tip-bot2 通知 commit `ff8007b7c4a1c44253b9768ad665192e34254a63` 已由 Ingo Molnar 合入 `tip/sched/core`（CommitterDate 2026-12-08 14:04:44 +01:00），commit 中注释已同步改为 `cfs_rq_fi_update`/`cfs_rq->zero_vruntime_fi`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-016-core-scheduling-latency-with-idle-load.html">sched-20261207-016</a>）该讨论是一个名为「core scheduling latency with idle load」的回归线程，最早消息为 `<20260605105513.354837583@infradead.org>` 与 `<20260605124052.227463677@infradead.org>`（2026-06-05 前后），随后有 `<avt_mdiPQ5gwAisa@lima-fedora>`、`<add0d6ee-c28d-4274-b8d1-58638abac47a@amd.com>` 等讨论。Thorsten 作为 regression 跟踪者询问修复状态，Peter 12-07 确认「It has not」并要求补写 proper Changelog。

今天补丁正文补全了根因：在引入 flat cgroup pick 之前，每个有 queued entity 的 cfs_rq 都会在 force-idle 序列跟踪自己的 `zero_vruntime`（`zero_vruntime_fi`），由共同 cgroup 祖先处的该信息用于 fair 任务间的 core-wide pick。转换为 flattened pick 后，所有 vruntime 追踪只发生在 root cfs_rq，`rq->cfs` 也是 core-wide pick 其它决策的唯一依据，因此只有 root cfs_rq 应追踪 `zero_vruntime_fi`。但在转为单 rq（`85570f10a4c6 "sched/eevdf: Move to a single runqueue"`）时，`cfs_prio_less()` 里的 `zero_vruntime_fi` 更新被丢掉了；而 `cfs_prio_less()` 会在任务 enqueue 路径被调用（新任务经 `rb_sched_core_less()` 插入 rbtree 时），因此一个 wakeup/迁移到 idle CPU 的任务若未立即抢占 core-wide pick，`zero_vruntime_fi` 未更新会导致 core scheduling forced-idle 下的错误选核与巨大延迟（回归中 cookie 模式 cyclictest 延迟从几十微秒恶化到 3ms 级）。

原回归线程的完整原始报告/复现条件未在 12-07 缓存中获取到；今天 K Prateek 提供了完整 commit message、diff、culprit `Fixes` 与 cyclictest 数据，并注明在 `tip:sched/urgent`（`c8d7d8951baa`）上运行带 sched-messaging coresched stress 数小时无异常。

## 技术方案

单补丁（`kernel/sched/fair.c`，+11/−17，最终合入版 +? 见 commit）：

- 将 `se_fi_update(const struct sched_entity *se, unsigned int fi_seq, bool forceidle)` 重命名/改写为 `cfs_rq_fi_update(struct cfs_rq *cfs_rq, unsigned int fi_seq, bool forceidle)`：不再用 `for_each_sched_entity()` 遍历 CFS 层级，直接对 root cfs_rq 操作——若 `forceidle && cfs_rq->forceidle_seq == fi_seq` 返回；否则设置 `cfs_rq->forceidle_seq = fi_seq` 并 `cfs_rq->zero_vruntime_fi = cfs_rq->zero_vruntime`。
- `task_vruntime_update()` 改为调用 `cfs_rq_fi_update(&rq->cfs, rq->core->core_forceidle_seq, in_fi)`（仍先检查 `p->sched_class != &fair_sched_class` 则返回）。
- 在 `cfs_prio_less()` 取得 `cfs_rqa = &task_rq(a)->cfs`、`cfs_rqb = &task_rq(b)->cfs` 后，新增对两者调用 `cfs_rq_fi_update(cfs_rqa, rq->core->core_forceidle_seq, in_fi)` 与 `cfs_rq_fi_update(cfs_rqb, rq->core->core_forceidle_seq, in_fi)`，再计算 `se->vruntime` 与 cfs_rq 的 `zero_vruntime_fi` 归一化后的 `delta`；这恢复了转换中丢失的 enqueue 路径（`rb_sched_core_less()` 期间 `cfs_prio_less()`）的 `zero_vruntime_fi` 更新。
- 注释同步更新：函数注释改为「`cfs_rq_fi_update` - Update the cfs_rq->zero_vruntime_fi in a CFS hierarchy if needed.」，`cfs_prio_less()` 内注释的 `se_fi_update()` 改为 `cfs_rq_fi_update()`（回应 Mihail 的 review nit，在最终 commit 中已修正）。
- `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`；`Closes: https://lore.kernel.org/lkml/avt_mdiPQ5gwAisa@lima-fedora/`；`Debugged-by: Mihail Mihov`、`Tested-by: Mihail Mihov`。

设计取舍：不再为多层级 cfs_rq 维护 `zero_vruntime_fi`，统一收敛到 root `rq->cfs`，与 flattened pick 后所有 vruntime 追踪只在 root cfs_rq 的设计一致；同时不引入新状态，只恢复 `se_fi_update()` 到 `cfs_rq_fi_update()` 的语义并把更新补回 `cfs_prio_less()`。

## 版本演进与当前进展

*current_version: v1（2026-12-08，`<62eceff0-a653-4511-b87a-6df547c78ef5@amd.com>`，单补丁 inline 发出）*。

- 2026-06-05：回归线程早期消息（`<20260605105513.354837583@infradead.org>` 等，细节未在近两日缓存中获取到）。
- 2026-12-07：Thorsten Leemhuis 追问回归是否已应用或另法解决；Peter Zijlstra 回答「It has not; Prateek, can you write a proper Changelog to go with it?」（<a class="article-ref" href="/lkm/2026/12/07/sched-20261207-016-core-scheduling-latency-with-idle-load.html">sched-20261207-016</a>）。
- **2026-12-08（今天）**：K Prateek Nayak 发出补丁（12:04 +08:00，基于 `tip:sched/urgent` `c8d7d8951baa`），附 cyclictest 数据与 `Fixes`/`Closes`；Mihail Mihov 指出注释/命名旧称 nit；Peter Zijlstra 回复「Fixed, thanks!」；tip-bot2 21:14 通知 commit `ff8007b7c4a1c44253b9768ad665192e34254a63` 已合入 `tip/sched/core`（Ingo Molnar committer，CommitterDate 2026-12-08 14:04:44 +01:00）。同一分支另有 `[tip:sched:core] BUILD SUCCESS fb8afe0dd703...`（13:43）等构建通知，与本补丁无关。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：前日要求 Prateek 补写 proper Changelog；今天补丁发出后，对 Mihail 指出的注释旧名问题回复「Fixed, thanks!」，随后补丁以 Peter 与 Ingo Molnar 的 Signed-off-by 进入 `tip/sched/core`。无技术异议。
- **Mihail Mihov（回归测试/复现者）**：补丁 `Debugged-by` 与 `Tested-by`，并给出 i7-1185G7 的 cyclictest 数据（credits）；今天提出 review nit：`se_fi_update()` 上方注释仍用旧名、仍写「in a CFS hierarchy」，`cfs_prio_less()` 内注释也提到 `se_fi_update()`，建议更新（后续 Peter/作者在合入版中修正）。
- **Thorsten Leemhuis（regressions 跟踪）**：前日负责追问回归状态；今天无新回复。
- **Ingo Molnar（sched 维护者）**：作为 committer 于 12-08 14:04 +01:00 将补丁合入 `tip/sched/core`。
- 无 NAK；技术讨论已收敛，唯一 nit 已被「Fixed, thanks!」。

## 合入评估

*likelihood=merged*。补丁已由 tip-bot2 通知合入 `tip/sched/core`（`merged_branch=tip/sched/core`，commit `ff8007b7c4a1c44253b9768ad665192e34254a63`，Committer Ingo Molnar，CommitterDate 2026-12-08 14:04:44 +01:00），作者 Signed-off-by，Peter Zijlstra 以「Fixed, thanks!」确认注释 nit 修正。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线；核对回归跟踪（Thorsten/Prateek）把 `Closes` 对应 issue 标记解决；可补充在更多 core-scheduling（cookie/非 cookie、不同 SMT 拓扑）场景下的验证数据。

## 效果评估

今天补丁/commit message 给出 cyclictest tail latency 结果（单位未在邮件中显式标注，按数值应为 us 级；原文表格如下）：

```
o i7-1185G7 (4C/8T) (PREEMPT_LAZY, HZ=300) credits to Mihail:

  kernel              no cookie  cookie
  v7.4-rc3            53         3290
  v7.4-rc3 + patch    53         54

o 4th Generation AMD EPYC (PREEMPT_LAZY, HZ=250, HRTICK):

  kernel              no cookie cookie
  v7.4-rc6            63        3160
  v7.4-rc6 + patch    63        64
```

即启用 core scheduling cookie 时 tail latency 从 3290/3160 降到 54/64（与 no cookie 的 53/63 基本持平），修复前相对 no cookie 约 62x/50x 的退化被消除。作者称补丁在 `tip:sched/urgent` 上带 sched-messaging coresched stress 与日常负载运行数小时表现正常；属作者与 Mihail 的测试数据，未见其它平台编号。

## 我可以参与的点

- **testing**：在不同 SMT/核心拓扑（2-way/4-way SMT、多 socket、AMD/Intel）、`PREEMPT_LAZY`/非 lazy、开/关 core scheduling cookie 与 `sched-messaging`/cyclictest 负载下复测 tail latency，确认 `cfs_rq_fi_update()` 修复对 forced-idle 选核与延迟的普适性，并把数据回帖。
- **review**：核对 `cfs_prio_less()` 在 enqueue 路径被调用时 `rq->core->core_forceidle_seq` 与 `in_fi` 的取值是否正确，以及 `cfs_rq_fi_update()` 从多层遍历收敛到 `rq->cfs` 后与其它读取 `zero_vruntime_fi` 的位置（core-wide pick、`task_vruntime_update()`）是否完全一致。
- **discussion**：在回归线程确认 Thorsten 的 regzbot 状态、`Closes` 链接对应报告是否关闭，并评估是否需要把该修复回移到触发回归的长期支持版本（`85570f10a4c6` 之后的内核）。
- **extend**：检查是否还有其它从多层 cfs_rq 迁移到单 rq 过程中遗漏的 per-cfs_rq 状态（如 forceidle seq/zero_vruntime 相关字段）可顺手清理或补充测试。

## 参考链接

- 线程根（2026-06-05，被引用消息）: https://lore.kernel.org/all/20260605105513.354837583@infradead.org/
- 线程早期消息（被引用）: https://lore.kernel.org/all/20260605124052.227463677@infradead.org/
- Thorsten Leemhuis 前日追问: https://lore.kernel.org/all/741c53b8-b0bf-4d5f-9cbf-3a94fd5b6abe@leemhuis.info/
- Peter Zijlstra 前日回复（要求 proper Changelog）: https://lore.kernel.org/all/20261207144704.GR2668564@noisy.programming.kicks-ass.net/
- K Prateek Nayak 补丁（今天）: https://lore.kernel.org/all/62eceff0-a653-4511-b87a-6df547c78ef5@amd.com/
- Mihail Mihov review nit（今天）: https://lore.kernel.org/all/axfvE38cSESrMvtc@lima-fedora/
- Peter Zijlstra「Fixed, thanks!」（今天）: https://lore.kernel.org/all/20261208122126.GY2668564@noisy.programming.kicks-ass.net/
- tip-bot2 合入通知（今天）: https://lore.kernel.org/all/179673567001.2286038.16037034777480898236.tip-bot2@tip-bot2/
- tip Gitweb: https://git.kernel.org/tip/ff8007b7c4a1c44253b9768ad665192e34254a63
- stable backport: 未获取到
