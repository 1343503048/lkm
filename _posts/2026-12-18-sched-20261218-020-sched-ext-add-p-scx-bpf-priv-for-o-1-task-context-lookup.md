---
id: sched-20261218-020
date: 2026-12-18
subject: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261212014406.2730744-1-changwoo@igalia.com>
lore_url: https://lore.kernel.org/all/20261212014406.2730744-1-changwoo@igalia.com/
authors:
- Changwoo Min
maintainers_involved:
- Tejun Heo
current_version: v5
patch_series:
- version: v5
  msgid: <20261212014406.2730744-1-changwoo@igalia.com>
  date: 2026-12-12
  summary: scx_bpf_task_set_priv() 仅 init_task member 可 stage 值到 bpf_priv_oob
  review_outcome: Tejun 12-16 否定 staging 实现（init 取消时值丢失/串台）；12-18 作者接受重构方向并定出 v6 语义
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - v6 未发出（12-18 仅语义确认）
  - v5 的 Andrea R-b 需在 v6 重审
  next_action: 作者发 v6（bpf_priv_oob + exit 语义闭环）后经 sched_ext/for-next 收取
contribution_opportunities:
- kind: review
  description: 优先审 v6 的 init 取消与 handoff 时序两处生命周期边界
- kind: testing
  description: 为 v6 扩展 init→cancel→exit 三段时序与 sub_handoff 用例
generated_at: '2026-12-19T15:30:00'
source_email_count: 1
related_articles:
- sched-20261216-010
tags:
- sched_ext
title: 'sched_ext: Add p->scx.bpf_priv for O(1) task context lookup'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-010-sched-ext-add-p-scx-bpf-data-for-o-1-task-context-lookup.html">sched-20261201-010</a> 至 <a class="article-ref" href="/lkm/2026/12/06/sched-20261206-002-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261206-002</a>：Changwoo Min 的系列为 sched_ext 增加 `p->scx.bpf_priv`（opaque u64，通常是 task context 的 arena 指针），替代每次回调中的 `bpf_task_storage_get()`；v1→v3 按 Andrea Righi 与 Tejun Heo 的意见迭代（改名 bpf_priv、值生命周期限定在 init_task 到 exit_task、所有权检查、sub-scheduler handoff selftest）。
- sched-20261212：v5 发出（7 补丁）——`scx_bpf_task_set_priv()` 仅当调用程序是 `ops.init_task()` 的 struct_ops member 时才把值 staged 到 `bpf_priv_oob`，避免新调度器初始化期间其它 op 抢先 stage 值。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-010-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261216-010</a>：**Tejun Heo 否定 v5 的 kfunc staging 实现**（并承认这原是他的建议）：任务为新调度器初始化但从未切过去时，新调度器在 `ops.exit_task()` 拿不到它 staged 的值——值会丢、还会把旧调度的值泄漏给新调度器。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-020-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261218-020</a>（今天）：**Changwoo Min 回复接受 Tejun 的重构方向并定出 v6 语义**：`ops.init_task()` 写 `args->bpf_priv`，内核把它保存在 `p->scx.bpf_priv_oob` 直到任务切到该调度器；`ops.exit_task()` 收到的总是该调度器自己的值（正常退出/handoff 时在切换 sched 前运行、传 `p->scx.bpf_priv`；init 取消时传 `bpf_priv_oob` 并丢弃）；`p->scx.bpf_priv` 始终表示当前 owner 的值、BPF 代码不再能写它，内核可在 `ops.exit_task()` 前清零——「每个 sched 拿回的恰是它给出的」。作者宣布将按此重做 v6。

## 背景与问题

BPF 调度器（尤其 sub-scheduler 场景）需要 O(1) 的任务上下文查找；`bpf_task_storage_get()` 每回调一次的查找开销可观（v1 数据：`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 12%、scx_lavd 的 BPF 程序总 CPU 时间少 6%）。难点是**值的所有权与生命周期**：任务在调度器之间迁移（init→未切换→exit、handoff），staged 值可能丢失或串台——v5 的 kfunc staging 方案被 Tejun 12-16 指出存在「初始化未完成即取消」的泄漏路径。

## 技术方案

12-18 定出的 v6 语义（Changwoo Min 对 Tejun 方案的重述，未附 diff）：

- `ops.init_task()` 通过 `args->bpf_priv` 写值；内核在任务真正切到该调度器前保存于 `p->scx.bpf_priv_oob`（out-of-band 暂存）。
- `ops.exit_task()` 拿回该调度器自己的值：正常退出与调度器间 handoff 时，旧调度器的 exit 在 `p->scx.sched` 切换前运行，传 `p->scx.bpf_priv`（仍是它自己的）；init 被取消时传 `bpf_priv_oob` 并丢弃。
- `p->scx.bpf_priv` 语义收紧为「当前 owner 的值」；BPF 侧不再能写（`scx_bpf_task_set_priv()` 的写入路径取消），内核可在 exit_task 前清零。
- 作者自评：这个设计「narrows the scope I originally intended」，但语义与生命周期更清晰，更贴合任务上下文缓存用例。

## 版本演进与当前进展

*current_version: v5（在审；12-18 作者宣布按新语义重做 v6）*

- v1（bpf_data）→ v2（bpf_priv 改名 + 生命周期）→ v3（Tejun 意见全落实 + Andrea 整系列 R-b）→ v5（init_task member 校验的 staging）→ **v6（规划中）**：bpf_priv_oob + exit 语义闭环。Andrea Righi 此前已对 v5 的 1/3/4/5 给 `Reviewed-by`（v5 重构后需重审）。

## Maintainer 意见与讨论焦点

- **Tejun Heo**（sched_ext 维护者）：12-16 否定 v5 staging 并提出方向（值由内核在 init_task 暂存、exit_task 归还）。
- **Changwoo Min**（作者）：12-18 全盘接受并细化语义（见技术方案），确认 v6 将照此实现。
- 分歧：无——方向已收敛；代价是收紧了「任意 BPF 程序写值」的原始设想（作者自己接受）。

## 合入评估

*likelihood=high*。维护者 Tejun 主导了最终设计、作者已承诺按其实现；此前各版均在 1-2 轮内通过 Tejun/Andrea 的 review。*blocking_issues*：v6 尚未发出（12-18 仅语义确认）；v5 的 Andrea R-b 在重构后需重审。*next_action*：作者发 v6（bpf_priv_oob + exit 语义），预计经 sched_ext/for-next 收取。*status=under_review*。

## 效果评估

当日无新数据。系列的既有收益数据（v1，192-CPU EPYC + sysbench/MariaDB）：`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%、scx_lavd BPF 程序总 CPU 时间少 6%——v6 语义收紧后读路径不变（普通 load 读 `p->scx.bpf_priv`），预期收益保持（未见 v6 重测，属作者方向陈述）。

## 我可以参与的点

- kind: review — v6 的「init 取消时传 `bpf_priv_oob`」路径与 handoff 时序（旧 sched 的 exit 在 sched 指针切换前运行）是两处最容易出 off-by-one 生命周期的位置，发出后值得优先审。
- kind: testing — sub-scheduler handoff selftest（`sub_handoff`）与 init 取消场景的用例覆盖在 v6 语义下需扩展（init→cancel→exit 的三段时序），可先写用例等 v6 验证。

## 参考链接

- Changwoo 的回复: https://lore.kernel.org/all/a713e152-b8bc-4d95-b900-c907e71d46ce@igalia.com/
- v5: https://lore.kernel.org/all/20261212014406.2730744-1-changwoo@igalia.com/
- Tejun 的 v5 review: 见 <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-010-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261216-010</a>（IRT `<69558be1a148aa3c82bea8bd25fa3dc3@kernel.org>`）
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-010-sched-ext-add-p-scx-bpf-priv-for-o-1-task-context-lookup.html">sched-20261216-010</a>
- tip-bot commit: 未获取到
