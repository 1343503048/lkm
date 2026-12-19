---
id: sched-20261218-019
date: 2026-12-18
subject: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261209033523.680024-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261217184536.3185441-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved: []
current_version: v4
patch_series:
- version: v4
  msgid: <20261217074640.4124384-2-soolaugust@gmail.com>
  date: 2026-12-09
  summary: scx_enable() per-CPU 循环单次 flush removed 条目并传播 rq->cfs.avg（带 Vincent Reviewed-by）
  review_outcome: zhidao su 报告 throttled cfs_rq 不在 leaf list、flush 不触达；12-18 作者确认为真实缺口并给
    unthrottle 尾部 flush 方案
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - follow-up（unthrottle 路径 flush）待发
  - Peter 对导出 helper 的 ack 未明确落地
  next_action: zhidao su 或作者发 follow-up 到 sched_ext/for-7.5 后整族收取
contribution_opportunities:
- kind: new_patch
  description: 接手作者公开邀请的 follow-up 补丁（unthrottle_cfs_rq 尾部 + scx_switched_all 守卫 flush）
- kind: testing
  description: 构造 throttled cfs_rq 实际持有 removed entries 的复现用例
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261217-016
tags:
- sched_ext
- cfs
- cgroup
- regression
title: 'sched_ext, sched/fair: Flush removed fair load on scx_switched_all'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-004-sched-pelt-skip-dormant-cfs-util-sum-under-scx-switched-all.html">sched-20261122-004</a> 至 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-007-sched-ext-sched-fair-drain-blocked-load-on-scx-switched-all.html">sched-20261202-007</a>：Peng Huang 修 sched_ext 全量接管下 PELT 冻结问题（陈旧 `rq->cfs.avg.util_sum` 冻结 `rq_clock_pelt()` 连带 RT/DL）——从 pelt.h workaround 演进为在 `scx_enable()` 的 per-CPU 循环里调用 `__sched_balance_update_blocked_averages()` 一次性 flush 空 cfs_rq 的 removed 条目并传播到 `rq->cfs.avg`（v4，带 Vincent Guittot 的 `Reviewed-by`）。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-016-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261217-016</a>：zhidao su 报告覆盖性疑点——被 throttle 且无排队的 cfs_rq 已被 `tg_throttle_down()` 从 `rq->leaf_cfs_rq_list` 摘除，flush 永不访问它；询问是否应在 `tg_unthrottle_up()` 做 flush，或该类 cfs_rq 是否本就不会持有 removed entries。作者当日未回复。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-019-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261218-019</a>（今天）：**Peng Huang 回复**：确认 zhidao su 找到的两个真实到达路径（sleeping 任务唤醒后迁移到别的 CPU；任务触发 `throttle_cfs_rq()` 后立即 exit 使 `dequeue_entity()` 在 `task_dead_fair()` 调 `remove_entity_load_avg()` 前把 cfs_rq 摘链）；**否决在 `tg_unthrottle_up()` flush**（不会传播到 `rq->cfs.avg`、给正常 CFS unthrottle 加工作），给出方案：在 `unthrottle_cfs_rq()` 末尾、`assert_list_leaf_cfs_rq(rq)` 之后，`if (unlikely(scx_switched_all()))` 调 `__sched_balance_update_blocked_averages(rq)`——sched_ext 未激活时零开销；并邀请 zhidao su 发 follow-up（否则自己来）。

## 背景与问题

见前文脉络：sched_ext 全量接管（`scx_switched_all`）时 fair 任务全部迁走，被 throttled 的空 cfs_rq 上的 `removed` 条目（`cfs_rq->removed` 计数）滞留；v4 的单次 flush 只走 `leaf_cfs_rq_list`，被 throttle 摘链的 cfs_rq 不在列表上。zhidao su 12-17 的疑点今天被作者确认为真实缺口。

## 技术方案

当日给出的方案（帖内描述，未附 diff）：`unthrottle_cfs_rq()` 尾部（`assert_list_leaf_cfs_rq(rq)` 后）以 `if (unlikely(scx_switched_all()))` 守卫调用 `__sched_balance_update_blocked_averages(rq)`：

- `tg_unthrottle_up()` 内做 flush 被否决的理由：只影响该 cfs 的 `tg` 往上不会到 `rq->cfs.avg`，且给正常 CFS unthrottle 路径加常态开销。
- `scx_switched_all()` 守卫保证非 sched_ext 系统零成本。
- 补丁目标分支：`sched_ext/for-7.5`（帖内明说「If you'd like to send a follow-up patch on top of sched_ext/for-7.5」）。

## 版本演进与当前进展

*current_version: v4（单补丁在审；12-18 作者给出缺口补法，follow-up 待发）*

- 12-18：作者确认 zhidao su 的覆盖性疑点为真实（两条到达路径），给出 `unthrottle_cfs_rq()` 尾部 flush 方案；follow-up 补丁由 zhidao su 或作者本人发。

## Maintainer 意见与讨论焦点

- **Peng Huang**（作者）：确认缺口 + 给方案 + 邀请报告者合作发补丁。
- **zhidao su**：12-17 的疑点（throttled cfs_rq 不在 leaf list 上、flush 不触达）获作者正面确认。
- 分歧：无——`tg_unthrottle_up()` 方案被技术理由否决，替代方案双方未表异议。
- 未解决：follow-up 补丁尚未发出；zhidao su 未在 12-18 回复是否接手。

## 合入评估

*likelihood=high*。v4 主体带 Vincent 的 `Reviewed-by`、Tejun 曾表态可走 sched_ext 并请 Peter ack；12-18 作者补上了最后的覆盖性缺口方案，follow-up 发出后路径完整。*blocking_issues*：follow-up 补丁（unthrottle 路径 flush）待发；Peter 对导出 helper 的 ack 仍未明确落地。*next_action*：zhidao su 或作者发 follow-up 到 `sched_ext/for-7.5`，之后整族收取。*status=under_review*。

## 效果评估

当日无新数据。v4 的机理与验证见前文脉络；zhidao su 的覆盖性观察是在 QEMU 单 vCPU + `CFS_BANDWIDTH` + `cpu.max=1ms/100ms` + scx_simple 上用 bpftrace 确认 flush 从不触达被 throttle 的 cfs_rq（未构造出实际持有 removed entries 的实例，属「覆盖性观察」而非已证实的数据损坏）。

## 我可以参与的点

- kind: new_patch — follow-up 补丁（`unthrottle_cfs_rq()` 尾部 + `scx_switched_all()` 守卫的 flush）作者已公开邀请 zhidao su 或自己发；在窗口期把该补丁做出来（含两条到达路径的触发用例）是明确的参与点，属社区补丁跟进。
- kind: testing — zhidao su 自己也说未能构造「throttled cfs_rq 实际持有 removed entries」的实例；构造该复现（throttle 后立即 exit 的任务序列）是验证修复价值的补齐项。

## 参考链接

- Peng 的回复: https://lore.kernel.org/all/20261217184536.3185441-1-penghuang@google.com/
- v4 补丁: https://lore.kernel.org/all/20261217074640.4124384-2-soolaugust@gmail.com/
- zhidao su 的疑点: 见 <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-016-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261217-016</a>
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-016-sched-ext-sched-fair-flush-removed-fair-load-on-scx-switched.html">sched-20261217-016</a>
- tip-bot commit: 未获取到
