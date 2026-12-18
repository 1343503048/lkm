# sched/fair: Use the task's cfs_rq for PELT on delayed wakeup

## TL;DR

Chuyi Zhou（ByteDance）发 1 行修复：`requeue_delayed_entity()` 对 delayed-dequeued 任务唤醒时把 **root cfs_rq** 传给 `update_load_avg()`，在 CFS bandwidth 控制的组曾被节流时，root PELT 时钟可能把任务的 `last_update_time` 推到组时钟之前，使下次组时钟更新出现负 delta 并直接重置时间戳而不累计负载；改为传任务自己的 `cfs_rq_of(se)`。带 `Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`，刚发出，暂无 review。

## 背景与问题

任务的 PELT 平均值记在其所属 cgroup 的 `cfs_rq` 上。开启 CFS bandwidth 控制后，该 runqueue 的 PELT 时钟不包含被 throttle 的时间（组时钟在 throttle 期间停滞）；而 root cfs_rq 的时钟一直前进。

一个被标记 delayed dequeue 的任务唤醒时，`requeue_delayed_entity()` 为本轮 EEVDF 放置本来就要用 root cfs_rq，但它同时把这个 root cfs_rq 也传给了 `update_load_avg()`：

- 若该组之前处于 throttled，root 时钟会比组时钟走得远；
- `update_load_avg(root_cfs_rq, se, 0)` 会把 `se->avg.last_update_time` 推进到 root 时钟值，超过组时钟；
- 之后在组时钟上做下一次更新时，`now - last_update_time` 可能为负，PELT 代码于是重置时间戳而不累计这段负载（运行时间/负载统计丢更新）。

因此需要把 PELT 记账使用的 rq 换回任务自己的 cfs_rq（其 `clock_pelt` 与节流语义一致），EEVDF 放置部分仍用 root cfs_rq（该 commit 起 EEVDF 已改为单一 runqueue 语义）。

引入该调用方式的提交：`Fixes: 85570f10a4c6 ("sched/eevdf: Move to a single runqueue")`。

## 技术方案

单点 1 行修改（`kernel/sched/fair.c`，`requeue_delayed_entity()`）：

```c
-	update_load_avg(cfs_rq, se, 0);
+	update_load_avg(cfs_rq_of(se), se, 0);
 	clear_delayed(se);
```

要点：

- 只改 PELT 更新用的 cfs_rq（`cfs_rq_of(se)` 即任务所属组的 cfs_rq），EEVDF 放置（`place_entity()` 等）仍沿用 `requeue_delayed_entity()` 传入的 root `cfs_rq`，符合 85570f10a4c6 的单一 runqueue 设计；
- 对不在 throttled 组、或未开启 bandwidth 控制的场景无行为变化（此时 `cfs_rq_of(se)` 与 root cfs_rq 一致或时钟同步前进）；
- 未引入额外锁或状态，是纯口径修正。

## 版本演进与当前进展

*current_version: v1（2026-12-04，`<20261204122046.2745532-1-zhouchuyi@bytedance.com>`，单补丁）*。v1 刚发出，当日缓存无任何 review 意见，也无 v2。

## Maintainer 意见与讨论焦点

暂无维护者/资深成员表态（本日缓存仅含该补丁，未见 Peter Zijlstra、Vincent Guittot、Ingo Molnar 回复）。无 NAK，无已暴露分歧。

## 合入评估

*likelihood=unknown*。修复点明确（`update_load_avg()` 用错 cfs_rq）、1 行、有 `Fixes:` 指向单一 runqueue 改动，方向与 EEVDF 单一 runqueue 设计一致；但完全无 review，且 commit message 未附复现条件（具体如何触发「组曾被 throttle + delayed wakeup + 负 delta」）与量化影响。*blocking_issues*：① 无 review；② 缺少可复现的触发路径/测试（例如 cgroup v2 `cpu.max` 节流 + 任务 delayed dequeue 后唤醒的脚本或 selftest）；③ 需确认 `cfs_rq_of(se)` 在 `se` 属于 root 时的路径与 `update_load_avg()` 对 `cfs_rq->curr`/`se->on_rq` 假设无冲突。*next_action*：等 sched/fair 维护者评审；作者可补触发条件与 PELT 前后对比（如 `sched_debug` 的 `se->avg` 或 `cpu.stat` throttled 统计）。

## 效果评估

暂无效果数据。邮件只给出机制推理（负 delta 导致时间戳重置、负载不累计），未附任何 benchmark、trace 或 `sched_debug` 输出；属正确性问题、影响 CFS bandwidth 组内任务的 PELT 统计准确性（可能进而影响负载均衡、选核与频率决策的输入），但幅度未量化。

## 我可以参与的点

- **testing**：构造复现——cgroup v2 下设置紧的 `cpu.max` 让组被 throttle，组内任务经过 delayed dequeue 后在唤醒时观测其 `se->avg.last_update_time` 与组 `cfs_rq` 时钟关系（可用 `sched_debug`/tracepoint `pelt_*`），验证负 delta 路径存在与修复后的差异，并把结果回帖。
- **review**：核对 `requeue_delayed_entity()` 中 EEVDF 放置（用 root cfs_rq）与 PELT 更新（改用 `cfs_rq_of(se)`）分离后，`se->avg` 与 `cfs_rq->avg` 的层级传播（`update_load_avg()` 会沿 `rq_of(cfs_rq)` 向上传播）是否正确，以及是否也需要检查 `update_curr()` 附近其它以 root cfs_rq 调用的 PELT 路径。
- **new_patch**：为该 bug 补一个针对 CFS bandwidth + delayed dequeue 的 selftest/回归用例（目前似乎没有现成覆盖）。

## 参考链接

- lore thread（v1）: https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-011
date: '2026-12-04'
subject: "sched/fair: Use the task's cfs_rq for PELT on delayed wakeup"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261204122046.2745532-1-zhouchuyi@bytedance.com>"
lore_url: "https://lore.kernel.org/all/20261204122046.2745532-1-zhouchuyi@bytedance.com/"
authors: [Chuyi Zhou]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261204122046.2745532-1-zhouchuyi@bytedance.com>"
    date: '2026-12-04'
    summary: "requeue_delayed_entity() 的 update_load_avg() 改传 cfs_rq_of(se) 而非 root cfs_rq（1 行）"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: "85570f10a4c6"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "尚无 review"
    - "缺少可复现触发路径与前后对比数据"
    - "需确认改传 cfs_rq_of(se) 后层级传播与 update_load_avg() 假设无冲突"
  next_action: "等 sched/fair 维护者评审；作者补 throttle + delayed wakeup 复现与 PELT 数据"
contribution_opportunities:
  - kind: testing
    description: "构造 cgroup v2 cpu.max 节流 + delayed dequeue 唤醒场景，观测 se->avg.last_update_time 与组时钟的负 delta 并验证修复"
  - kind: review
    description: "核对 EEVDF 放置与 PELT 更新 rq 分离后，update_load_avg() 的层级传播及其它 root cfs_rq 调用点"
  - kind: new_patch
    description: "补一个覆盖 CFS bandwidth + delayed dequeue 的 selftest/回归用例"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, eevdf, cgroup]
---
