# sched/proxy, sched_ext: Skip proxy-exec on SCX owner with holding_cpu

## TL;DR

Peng Huang 修 proxy-exec 与 sched_ext 远程 DSQ 转移的竞态：当另一个 CPU 认领了 `@p->scx.holding_cpu` 并放下 DSQ 锁、切换到 `@p` 的源 rq 锁时，源 CPU 的 `find_proxy_task()` 仍可能选中这个「被认领中」的 SCX owner，迫使转移方拿到源 rq 锁后中止放置、把任务弹回 `reject_dsq`。修复为在 `find_proxy_task()` 里遇 SCX owner 被认领时让出 rq 锁走 `resched_idle`，并对 `holding_cpu` 上锁无锁读写统一用 `READ_ONCE()`/`WRITE_ONCE()`（顺带使 `task_held` 判定无锁可见）。

## 背景与问题

在远程 DSQ 消费或 `dispatch_to_local_dsq()` 过程中，另一个 CPU 认领 `@p->scx.holding_cpu` 并放下 DSQ 锁、转而切换 `@p` 的源 rq 锁。自 commit 13ae184e4b82（"sched_ext: Handle proxy-exec races in remote DSQ transfers"）让 proxy execution 与 sched_ext 兼容后，源 CPU 在持有源 rq 锁时，`find_proxy_task()` 仍可能选中这样一个 owner，迫使转移的 CPU 在拿到源 rq 锁后中止放置并把任务弹回 `reject_dsq`。

## 技术方案

与 `task_on_rq_migrating()` 类似，`holding_cpu >= 0` 的 SCX 任务处于进行中的跨 rq 锁交接。改动：在 ext.h 暴露 `scx_task_held()`（`task_on_scx(p) && READ_ONCE(p->scx.holding_cpu) >= 0`）；`find_proxy_task()` 在 SCX owner 被认领时 `goto resched_idle`（让出 rq 锁，使转移能完成，避免弹回 reject_dsq）；并把 `holding_cpu` 的所有更新/读取统一为 `WRITE_ONCE()`/`READ_ONCE()`，让无锁的 `scx_task_held()` 判断与写方配对。

## 版本演进与当前进展

*current_version: v1（2026-11-22，`<20261122035254.2891197-1-penghuang@google.com>`）*。当日发出，暂无 review。

## Maintainer 意见与讨论焦点

当日缓存无维护者/社区回帖。作者在提交说明中给出与 `holding_cpu` 交接协议的关系论证。

## 合入评估

*likelihood=medium*。修复方向明确，但当日无 review 表态，且涉及 proxy-exec 核心路径（`find_proxy_task()`）的锁让出行为，需维护者谨慎确认。*blocking_issues*：待 proxy-exec/sched_ext 维护者确认 `resched_idle` 让出路径的正确性与是否引入额外迁移抖动。*next_action*：等待 review/ack。

## 效果评估

无量化数据；属正确性/竞态修复（避免任务被误弹回 reject_dsq）。

## 我可以参与的点

- **review**：核对 `find_proxy_task()` 让出 rq 锁的行为在 `holding_cpu` 交接全过程中是否与 `unlink_dsq_and_switch_rq_lock()` 的协议自洽，以及 `READ_ONCE`/`WRITE_ONCE` 的配对是否覆盖全部访问点。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261122035254.2891197-1-penghuang@google.com/

---
id: sched-20261122-006
date: '2026-11-22'
subject: "sched/proxy, sched_ext: Skip proxy-exec on SCX owner with holding_cpu"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261122035254.2891197-1-penghuang@google.com>"
lore_url: "https://lore.kernel.org/all/20261122035254.2891197-1-penghuang@google.com/"
authors: [Peng Huang]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261122035254.2891197-1-penghuang@google.com>"
    date: '2026-11-22'
    summary: "find_proxy_task 遇被认领 SCX owner 让出 rq 锁，holding_cpu 统一 READ/WRITE_ONCE"
    review_outcome: "暂无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "待 proxy-exec/sched_ext 维护者确认 resched_idle 让出路径正确性"
  next_action: "等待 review/ack"
contribution_opportunities:
  - kind: review
    description: "核对 rq 锁让出行为与 holding_cpu 交接协议自洽、READ/WRITE_ONCE 配对完整"
generated_at: "2026-11-23T01:00:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, proxy_execution]
---