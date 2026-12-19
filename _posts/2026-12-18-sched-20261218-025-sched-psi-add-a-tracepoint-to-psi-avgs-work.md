---
id: sched-20261218-025
date: 2026-12-18
subject: 'sched/psi: add a tracepoint to psi_avgs_work()'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261202210415.517651-1-bgardon@google.com>
lore_url: https://lore.kernel.org/all/cecd2073ae585566bf9aca3f1fabc2ab3dbbdcbf.1797549893.git.bgardon@google.com/
authors:
- Roman Gushchin
- Ben Gardon
maintainers_involved: []
current_version: v6
patch_series:
- version: v6
  msgid: <cecd2073ae585566bf9aca3f1fabc2ab3dbbdcbf.1797549893.git.bgardon@google.com>
  date: 2026-12-18
  summary: bpf-next v6 重发（25/36 tracepoint + 26/36 cgroup_id），补丁内容与 v4 相同
  review_outcome: bpf-ci bot 指出 commit message 漏说 cgroup.c 重排、注释理由疑不准确、建议拆 hunk/Cc
    cgroup 维护者；无人类回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - bot 的 commit message/注释意见待回应
  - cgroup.c 改动跨 PSI MAINTAINERS 范围
  next_action: 作者答复 bot 意见后随 36 补丁系列走 bpf-next
contribution_opportunities:
- kind: review
  description: 人工确认 psi_avgs_work 不解引用 parent 而 BPF 探针会走 parent，把重排注释改准
- kind: discussion
  description: 就 cgroup.c hunk 是否拆独立补丁并 Cc cgroup 维护者发表意见
generated_at: '2026-12-19T15:30:00'
source_email_count: 3
related_articles:
- sched-20261203-012
tags:
- psi
- cgroup
title: 'sched/psi: add a tracepoint to psi_avgs_work()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-012-sched-psi-add-a-tracepoint-to-psi-avgs-work.html">sched-20261203-012</a>：Ben Gardon 的 bpf-next v4 系列中两枚 PSI 补丁（06/17、07/17）：`psi_avgs_work()` 加 bare tracepoint（`DECLARE_TRACE(psi_avgs_work_tp)`）+ `psi_group` 加 `cgroup_id` 字段；v3→v4 把 tracepoint 从 `TRACE_EVENT()` 改为 bare `DECLARE_TRACE()` 避免导出仅指针的 tracefs 事件 ABI。当日无 review。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-025-sched-psi-add-a-tracepoint-to-psi-avgs-work.html">sched-20261218-025</a>（今天）：**bpf-next v6 重发（36 补丁大系列的第 25/26 枚）**，两枚 PSI 补丁内容与 v4 相同（v5→v6「Re-merged from proactive follow-up series」）；**bpf-ci 的 AI review 机器人对 25/36 提交一条**：commit message 未提及 `css_free_rwork_fn()` 中 `psi_cgroup_free()` 前移的重排、新注释的理由（psi_avgs_work 不会解引用 parent）看起来不准确（真实原因应是 tracepoint 探针会跟随 `group->parent`）、建议把 cgroup.c 的 hunk 拆独立补丁或 Cc cgroup 维护者。当日无人类回复。

## 背景与问题

内存压力监控（oomd 等用户态策略工具）需要 PSI 压力事件；BPF 程序挂在 `psi_avgs_work()`（周期性聚合平均值的 worker）上可获得每次刷新的 `psi_group`。BPF 程序需要识别该 group 对应的 memory cgroup——`psi_group` 内嵌 `cgroup_id`（root cgroup 与 `psi_system` 别名、id 为 0）。

## 技术方案

两枚补丁（Ben Gardon 的 bpf-next v6 系列的 25/36、26/36）：

- 25/36 `sched/psi: add a tracepoint to psi_avgs_work()`（From: Roman Gushchin）：`include/trace/events/psi.h` 新建 bare `DECLARE_TRACE(psi_avgs_work, TP_PROTO(struct psi_group *group))`；`psi.c` `CREATE_TRACE_POINTS` + `psi_avgs_work()` 尾部 `trace_psi_avgs_work_tp(group)`；MAINTAINERS PSI 条目加该头文件；**附带 `kernel/cgroup/cgroup.c` 的 `css_free_rwork_fn()` 重排**——`psi_cgroup_free(cgrp)` 前移到 `cgroup_put(parent)`/`kernfs_put` 之前，理由注释称「psi_avgs_work() 不能经 group->parent 观察到已释放的 parent->psi」。
- 26/36 `sched/psi: add cgroup_id field to psi_group structure`（From: Roman Gushchin）：`#ifdef CONFIG_CGROUPS` 的 `u64 cgroup_id`；`psi_cgroup_alloc()` 里 `cgroup->psi->cgroup_id = cgroup_id(cgroup)`。

## 版本演进与当前进展

*current_version: v6（2026-12-18 重发，`<cover.1797549893.git.bgardon@google.com>`）*

- v4（12-02）→ v6（12-18）：两枚补丁本身无变化（「Re-merged from proactive follow-up series」——v5 曾拆出去又合回）。bpf-ci 机器人对 25/36 的 commit message/重排理由提出三项 nit。

## Maintainer 意见与讨论焦点

- **bpf-ci bot（AI review）**：非人类意见但按流程需作者答复（"Please fix the bug or email reply why it's not a bug"）：① commit message 漏说 cgroup.c 重排；② 注释理由疑不准确（`psi_avgs_work()` 及其被调函数不解引用 `group->parent`；真实动机可能是挂在 tracepoint 上的探针会走 `parent`，因此子 group 的 avgs_work 必须在 parent 引用仍持有时取消）——建议注释点名 tracepoint 消费者；③ 建议拆 hunk 或 Cc cgroup 维护者。
- 人类维护者（PSI 的 Suren/Peter、cgroup 的 Tejun）当日均未表态。
- 未解决：上述三项 nit 待作者回应；25/36 的重排理由需要更准确的注释。

## 合入评估

*likelihood=unknown*。两枚补丁随 36 补丁 bpf-next 大系列走 bpf 树（BPF 维护者收取整系列），PSI/cgroup 侧维护者未单独表态；bot 意见未答复前 commit 质量（注释准确性）有瑕疵。*blocking_issues*：bot 的 commit message/注释意见待回应；`cgroup.c` 改动跨越 PSI MAINTAINERS 范围（bot 指出）。*next_action*：作者答复 bot（修注释或解释），系列整包走 bpf-next。*status=under_review*。

## 效果评估

暂无效果数据（监控基础设施补丁，效果体现为 BPF 程序可获得 PSI 刷新事件与 cgroup 归属）。系列的下游用例（oomd PSI policy source）在 27-36 枚。

## 我可以参与的点

- kind: review — bot 提出的「重排的真实动机是 tracepoint 探针走 group->parent」值得人工确认：验证 `psi_avgs_work()` 的调用链确实不解引用 parent、而 BPF 探针可以，从而把注释改准——这是把 bot 意见变成正式 review 的现成参与点。
- kind: discussion — `css_free_rwork_fn()` 重排是否应拆独立补丁并 Cc cgroup 维护者（bot 建议 3）是个流程/归属讨论点，cgroup 侧视角的表态目前缺席。

## 参考链接

- 25/36: https://lore.kernel.org/all/cecd2073ae585566bf9aca3f1fabc2ab3dbbdcbf.1797549893.git.bgardon@google.com/
- 26/36: https://lore.kernel.org/all/f7267acfaf71a5dd4b844cfb901e908b5333ddae.1797549893.git.bgardon@google.com/
- bpf-ci 的 review: https://lore.kernel.org/all/08cb7d05b428438e329b8b21d64b16fb6531d32024e67b135fc70d4cbc81ca97@mail.kernel.org/
- v4（12-02）: https://lore.kernel.org/all/20261202210415.517651-7-bgardon@google.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-012-sched-psi-add-a-tracepoint-to-psi-avgs-work.html">sched-20261203-012</a>
- tip-bot commit: 未获取到
