# sched/deadline: Do not register offline runqueues in cpupri/cpudl

## TL;DR

Keisuke Nishimura 发单补丁修 SCHED_DEADLINE 在 CPU 离线 rq 上错误更新 cpupri/cpudl 的问题：CPU 下线时 `set_rq_offline()` 把其 cpupri 设为 `CPUPRI_INVALID`，但之后 DL 任务（如 fair server）仍可能在该 rq 上 enqueue/dequeue，`inc_dl_deadline()`/`dec_dl_deadline()` 未检查 `rq->online` 就覆盖 `CPUPRI_INVALID`；当该 rq 之后切换到其他 root domain 时，`rq_attach_root()` 只在 CPU 当时 online 才清理旧 root domain，导致 stale cpupri 值留在旧 root domain，任务可能被错误放到已在旧 domain 中离线的 CPU 上。补丁按 RT 侧 `inc_rt_prio_smp()`/`dec_rt_prio_smp()` 的做法，仅在 `rq->online` 时更新 cpupri/cpudl。带 `Fixes: b13772f81356 ("sched/cpupri: Add CPUPRI_HIGHER")`，作者说明问题由 QEMU 随机测试发现、用 coding agents 辅助编写；今日刚发出，暂无 review。

## 背景与问题

（据补丁正文）DL 任务 enqueue 时会把其 CPU 在 root domain 中的 cpupri 设为 `CPUPRI_HIGHER`，dequeue 时设为剩余任务中的最高优先级。CPU 下线时 `set_rq_offline()` 把该 rq 的 cpupri 设为 `CPUPRI_INVALID`。然而 DL 任务（例如 fair server）之后仍可能在 rq 上 enqueue/dequeue，`inc_dl_deadline()` 与 `dec_dl_deadline()` 可能不检查 `rq->online` 就覆盖 `CPUPRI_INVALID`。

stale 值会在 rq 移到其他 root domain 后留在旧 root domain（因为 `rq_attach_root()` 只在 CPU 当时 online 才清理旧 root domain），旧 root domain 中的任务于是可能被放到该 CPU 上。补丁给出的场景（`isolcpus=1`）：CPU 2 下线，一个 DL entity 在其上 enqueue 又 dequeue，然后 CPU 2 上线（`def` 为 `def_root_domain`）：

```
                     initially       CPU 2 offline     CPU 2 online
                     def  other      def    other      def    other
  CPUs               1    0,2,3      1,2    0,3        1      0,2,3
  valid in cpupri    1    0,2,3      1,2    0,3        1,2    0,2,3
```

CPU 2 上线后，`def_root_domain` 的 cpupri 仍把 CPU 2 记为有效；在 CPU 1 上唤醒一个 affinity 包含 CPU 2 的 RT 任务时，它可能被放到 CPU 2。类似更新也运行在 cpudl 上，但作者表示尚未观察到由 cpudl 引起的问题。

## 技术方案

单补丁（`kernel/sched/deadline.c`，+13/−7）：在 `inc_dl_deadline()` 与 `dec_dl_deadline()` 更新 cpupri/cpudl 时增加 `rq->online` 检查，使离线 rq 不再写入 cpupri/cpudl，与 RT 侧 `inc_rt_prio_smp()`/`dec_rt_prio_smp()` 保持一致：

- `inc_dl_deadline()`：仅当 `rq->online` 时执行 `cpupri_set(&rd->cpupri, rq->cpu, CPUPRI_HIGHER)`（当 `earliest_dl.curr == 0` 时）与 `cpudl_set(&rd->cpudl, rq->cpu, deadline)`；`dl_rq->earliest_dl.curr` 仍照常更新。
- `dec_dl_deadline()`：`cpupri_set(...)` 仅在 `rq->online` 时执行；`cpudl_set(...)`（非空分支）也在 `rq->online` 时执行；`cpudl_clear(...)` 原本已传 `rq->online`，保持。

设计取舍：不改变 `set_rq_offline()`/`rq_attach_root()` 的清理逻辑，只在 DL enqueue/dequeue 侧阻止对离线 rq 写入 cpupri/cpudl，使两个数据结构保持一致。`Fixes: b13772f81356 ("sched/cpupri: Add CPUPRI_HIGHER")`。

## 版本演进与当前进展

*current_version: v1（2026-12-07，`<20261207144641.295484-1-keisuke.nishimura@inria.fr>`，单补丁）*。首版今日刚发出，暂无 review、无 v2。

## Maintainer 意见与讨论焦点

本日缓存无维护者/社区回复（未获取到 review 意见）；无 NAK。潜在关注点：只保护 DL 侧是否足够（RT 侧已有保护，但 `rq_attach_root()` 清理条件与 `sched_rq_offline` 路径是否仍有其他 stale 写入）、cpudl 虽然作者未观察到问题也一并保护是否引入 hotplug 时序副作用，以及补丁是否需补 selftest/复现步骤（作者仅说明 QEMU 随机测试发现）。

## 合入评估

*likelihood=medium*。问题描述与示例清晰、修复方式与 RT 侧既有语义一致并带 `Fixes:`；但今日刚发出，无任何维护者 review、无复现数据或 selftest，且涉及 CPU hotplug 与 rt/deadline runqueue 放置路径。*blocking_issues*：① 缺 sched/deadline/RT 维护者 review；② 需确认 `rq->online` 检查与 hotplug/cpufreq/isolcpus 路径的时序无副作用；③ 需补复现与验证（QEMU/随机测试结果未量化）。*next_action*：等待 Juri Lelli/Peter Zijlstra 评审；作者可补可重复的复现脚本或 selftest，并说明 cpudl 侧是否同样需要。

## 效果评估

正确性修复，无性能数据；作者未给出复现次数或量化指标。补丁效果是阻止 offline rq 上 DL enqueue/dequeue 覆盖 `CPUPRI_INVALID`，避免旧 root domain 保留 stale cpupri 从而把 RT 任务放到已离线的 CPU 上。示例中 `def_root_domain` 的 cpupri 在 CPU 2 上线后本应只有 CPU 1 有效，修复后不再残留 CPU 2。

## 我可以参与的点

- **testing**：在 `isolcpus=1` 等 isolcpus 场景下按补丁示例让 CPU 2 反复 offline/online，并在 offline 期间 enqueue/dequeue DL entity（如 fair server），检查旧 root domain 的 cpupri/cpudl 是否残留离线 CPU；用唤醒 RT 任务验证是否会被放到离线 CPU。
- **review**：核对 `inc_dl_deadline()`/`dec_dl_deadline()` 中 `rq->online` 的读写与 `rq_attach_root()`、`set_rq_offline()` 的顺序，确认所有 `rd->cpupri`/`rd->cpudl` 写入都有保护且不会漏清。
- **testing**：在 sched/deadline 与 RT 的 selftests（含 CPU hotplug 用例）上回归，确认无新增警告或放置回归。

## 参考链接

- 补丁（含示例与 diff）: https://lore.kernel.org/all/20261207144641.295484-1-keisuke.nishimura@inria.fr/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261207-019
date: '2026-12-07'
subject: "sched/deadline: Do not register offline runqueues in cpupri/cpudl"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261207144641.295484-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261207144641.295484-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261207144641.295484-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-07'
    summary: "inc_dl_deadline()/dec_dl_deadline() 仅在 rq->online 时更新 cpupri/cpudl，避免 offline rq 覆盖 CPUPRI_INVALID 并在旧 root domain 残留 stale 值"
    review_outcome: "今日刚发出，暂无 review"
upstream_commit: null
fixes_commit: "b13772f81356"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched/deadline/RT 维护者 review"
    - "需确认 rq->online 检查与 hotplug/isolcpus 时序无副作用"
    - "缺可重复复现数据或 selftest"
  next_action: "等待 Juri Lelli/Peter Zijlstra review；作者补复现/测试并说明 cpudl 侧影响后视反馈发 v2"
contribution_opportunities:
  - kind: testing
    description: "在 isolcpus 场景反复 CPU2 offline/online 并在 offline 期间 enqueue/dequeue DL entity，检查 cpupri/cpudl 残留与 RT 任务放置"
  - kind: review
    description: "核对 rq->online 保护与 set_rq_offline/rq_attach_root 的顺序及所有 cpupri/cpudl 写入"
  - kind: testing
    description: "在 sched/deadline 与 RT selftests（含 hotplug 用例）回归确认无回归"
generated_at: "2026-12-07T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [deadline, rt, affinity]
---
