# sched_ext: Start ext_server on every enqueue

## TL;DR

Hang Zhengyang 的 sched_ext/for-7.4-fixes 系列 2/2 尝试在每次 enqueue 时启动 `ext_server`，以解决 sched_ext 任务在 CPU 上无 enqueue 再次触发时无人调度、被高优先级任务长期饿住的问题。Tejun Heo 当日明确表示这是已知问题、但「每次 enqueue 都启动 ext_server 不够」：任务入队所在 rq 不决定它将由哪个 CPU 运行，且 `scx_central` + 自旋 SCHED_FIFO 任务场景下即使打了该补丁，绑定同 CPU 的 SCHED_EXT 任务仍会停滞超过十秒；结论是需换方案，Tejun 将自行提交新补丁（随后发布了 `sched_ext: Start ext_server from the tick` 的 for-7.5 系列）。

## 背景与问题

`ext_server`（sched_ext 类的 deadline server 机制）在首个任务入队到某 CPU 的 rq 时启动、在其 pick 找不到任务时停止。由于 BPF scheduler 可把任务运行在任意 CPU（与任务最初入队所在 rq 无关），可能出现某个 CPU 的 `ext_server` 已停止、任务在等待该 CPU 却没有新的 enqueue 来重新启动 `ext_server`，而一个更高调度类的任务持续占用 CPU，这些任务就被饿住直到 watchdog 触发。Hang 的补丁试图通过「每次 enqueue 都启动 ext_server」缓解。

## 技术方案

补丁正文未在当日缓存中；从 Tejun 回复可确认其改动方向为在每次 enqueue 路径上启动 `ext_server`。Tejun 指出该方案的根本不足：

- 任务在哪个 rq 上入队，并不能说明它最终会在哪个 CPU 上运行，因此 `ext_server` 仍可能保持停止、任务在等 CPU 却没有 enqueue 再启动它；
- 实例：`scx_central` 调度器 + 一个 SCHED_FIFO 任务在某 CPU 上自旋，绑定到同一 CPU 的 SCHED_EXT 任务在应用该补丁后仍停滞超过 10 秒。

Tejun 的替代思路（当天稍后以 `[PATCHSET sched_ext/for-7.5] sched_ext: Start ext_server from the tick` 发出）：从 tick（以及 nohz_full 的 remote tick）启动 ext_server，并基于 per-node populated rq 计数判断是否有 SCX runnable 任务，而不是依赖 enqueue 事件。

## 版本演进与当前进展

*current_version: v1（2026-11-23，`<20261123-scx-dlsrv-v1-2-87c342d8246e@gmail.com>`，系列 2/2）*。当日 Tejun 回复否决该方案并预告新方案；同系列 1/2（`Attach fair_server before tasks fall back to fair on disable`）则被 Applied 到 `sched_ext/for-7.4-fixes`。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：承认问题真实（known problem），但明确反对该实现——「starting ext_server on every enqueue isn't enough」，「Which rq a task is enqueued on doesn't tell which CPU is going to run it」；给出 `scx_central` + SCHED_FIFO 自旋下仍停滞 >10s 的反例；表示「I think this needs a different approach. I'll post something for it.」。属明确不接受当前方案，无 NAK 措辞但实质否决。
- 当日缓存无作者回应；后续 Tejun 已发 for-7.5 的 tick 驱动方案。

## 合入评估

*likelihood=rejected*。维护者已明确否定该方案并另发替代设计；本补丁不会以当前形式合入。*blocking_issues*：方案本身被维护者认为不足以覆盖跨 CPU 运行场景（`scx_central` + RT hog 仍 >10s 停滞）；被 for-7.5 tick 方案取代。*next_action*：随 Tejun 的 `Start ext_server from the tick` 系列推进；Hang 可转向评审/测试该新方案。

## 效果评估

Tejun 给出反例结果：应用该补丁后，`scx_central` + 自旋 SCHED_FIFO 任务所在 CPU 上，绑定的 SCHED_EXT 任务仍停滞超过 10 秒。补丁未附自身 benchmark 数据，邮件中亦无成功率/延迟量化数据。

## 我可以参与的点

- **testing**：在 `scx_central` + SCHED_FIFO hog 的复现场景测试 Tejun 后续 for-7.5 tick 方案，验证 SCHED_EXT 任务不再 >10s 停滞且 ext_server 在 nohz_full 下也能被 remote tick 拉起。
- **discussion**：基于 Tejun 的反例整理「任务运行 CPU 与入队 rq 解耦」场景的测试集，供新方案验证。

## 参考链接

- 系列 cover: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com/
- 2/2 补丁: https://lore.kernel.org/all/20261123-scx-dlsrv-v1-2-87c342d8246e@gmail.com/
- Tejun 回复: https://lore.kernel.org/all/c015ca9271f8c9ab91c9b4394061229e@kernel.org/

---
id: sched-20261125-018
date: '2026-11-25'
subject: "sched_ext: Start ext_server on every enqueue"
subsystem: sched
type: fix
status: superseded
severity: high
thread_root_msgid: "<20261123-scx-dlsrv-v1-0-87c342d8246e@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261123-scx-dlsrv-v1-2-87c342d8246e@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261123-scx-dlsrv-v1-2-87c342d8246e@gmail.com>"
    date: '2026-11-23'
    summary: "每次 enqueue 启动 ext_server，缓解 ext_server 停止后任务无人调度"
    review_outcome: "Tejun 否决：入队 rq 不代表运行 CPU，scx_central+RT hog 仍停滞 >10s，另发 tick 方案"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues:
    - "维护者认为每次 enqueue 启动不足以覆盖跨 CPU 运行场景（scx_central+RT hog 仍 >10s 停滞）"
    - "已被 for-7.5 的 tick 驱动方案取代"
  next_action: "转向 Tejun 的 Start ext_server from the tick 系列；作者可参与评审/测试"
contribution_opportunities:
  - kind: testing
    description: "在 scx_central+SCHED_FIFO hog 场景验证 for-7.5 tick 方案及 nohz_full remote tick 行为"
  - kind: discussion
    description: "整理跨 CPU 运行与入队 rq 解耦的复现测试集供新方案验证"
generated_at: "2026-11-26T00:33:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, rt]
---
