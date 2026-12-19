---
id: sched-20261218-017
date: 2026-12-18
subject: 'sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling'
subsystem: sched
type: fix
status: merged_stable
severity: low
thread_root_msgid: <20261217164208.3710940-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261217164208.3710940-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Sasha Levin
current_version: v2
patch_series:
- version: v1
  msgid: <20261214141447.2096622-1-jpiecuch@google.com>
  date: 2026-12-14
  summary: 6.18.y 首版：cookie match 判据误报修复
  review_outcome: Sasha 要求 v2：修正 d954004205c1 归属、注释贴合 6.18；并索取 6.12.y 版本
- version: v2
  msgid: <20261217164208.3710940-1-jpiecuch@google.com>
  date: 2026-12-18
  summary: 6.18.y v2 + 新增 6.12.y；判据统一 !sched_core_enabled(rq)
  review_outcome: Sasha Levin 当日将两枚均入队（Queued for 6.18 / 6.12）
upstream_commit: d954004205c1
fixes_commit: 2907e9d0f05b
merged_branch: linux-6.18.y / linux-6.12.y (queued)
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 6.18/6.12 stable RC 发布；留意 core scheduling + sched_ext CI 回归
contribution_opportunities: []
generated_at: '2026-12-19T15:30:00'
source_email_count: 5
related_articles:
- sched-20261215-019
tags:
- sched_ext
- core_sched
title: 'sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/14/sched-20261214-012-sched-ext-skip-put-prev-task-scx-enq-last-warning-under-core.html">sched-20261214-012</a>：Kuba Piecuch 发 6.18.y 稳定分支补丁（stable-only）：core scheduling 下 `put_prev_task_scx()` 的 `ENQ_LAST` 警告由 `sched_cpu_cookie_match(rq, p)` 把关，但 `@p` 与 core 都为 cookie 0 时也能被 forced idle——误报 WARN_ON_ONCE。
- <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-019-sched-ext-skip-put-prev-task-scx-enq-last-warning-under-core.html">sched-20261215-019</a>：Sasha Levin 审核后**未接受、要求 v2**：`d954004205c1` 首次出现在 v7.3-rc1 而非 v7.2；注释引用的 `do_pick_task_scx()` 在 6.18 不存在；**并要求同时补 6.12.y 版本**（同样含 `b7d9c359e5cf` 的 false warning）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-017-sched-ext-skip-put-prev-task-scx-enq-last-warning-under-core.html">sched-20261218-017</a>（今天）：**v2（6.18.y）与新增的 6.12.y 版本同日发出**，落实 Sasha 全部意见（重写注释贴合 6.18 代码、修正 v7.3-rc1 归属、6.12.y 版按 Sasha 12-14 的索取）——判据统一改为 `!sched_core_enabled(rq)`，与主线 `d954004205c1` 的放宽一致；**Sasha Levin 当日回复两枚均入队**：「Queued for 6.18, thanks.」「Queued for 6.12, thanks.」稳定分支回合完成。

## 背景与问题

见前文脉络：stable commit `2907e9d0f05b`（6.18）/`6267ebee9f2f`（6.12）（上游 `b7d9c359e5cf`）把 `put_prev_task_scx()` 的 missing-`SCX_OPS_ENQ_LAST` 警告用 `sched_cpu_cookie_match(rq, p)` 把关，假设 forced idle 的 CPU 与 `@p` 必有 cookie 失配。但 core scheduling 在两者都是 cookie 0 时也会强制 idle：未打 cookie 的 sched_ext 任务 slice 过期后，本 CPU 挑到 cookied 任务（更高类或 local DSQ）、SMT 兄弟上未打 cookie 任务赢得 core，`pick_next_task()` 置 `rq->core->core_cookie=0` 并跳过 `sched_core_find()`（core_tree 只装 cookied 任务）→ 本 CPU forced idle → `put_prev_task_scx()` 看到 cookie match（0==0）→ 误报 WARN。主线已由 `d954004205c1`（v7.3-rc1）把判据放宽为「core scheduling 启用即跳过」，但其剩余 hunk 依赖 v6.19 的 `4c95380701f5`（balance_scx 折叠），无法整枚回移，故 stable 需独立小补丁。

## 技术方案

v2（6.18.y）与 6.12.y 两枚单补丁（各 `kernel/sched/ext.c` +4/−3）：把 `WARN_ON_ONCE(sched_cpu_cookie_match(rq, p) && ...)` 换成 `WARN_ON_ONCE(!sched_core_enabled(rq) && ...)`；注释按各分支代码重写（6.18 版不再照抄 `d954004205c1` 中引用 `do_pick_task_scx()` 的注释）。两补丁均为 stable-only：mainline 已含等价改动。

## 版本演进与当前进展

*current_version: v2（6.18.y，`<20261217164208.3710940-1-jpiecuch@google.com>`）+ v1（6.12.y，`<20261217164304.911435-1-jpiecuch@google.com>`），12-18 双双入队*

- v1（12-14）→ v2（12-18）：注释重写贴合 6.18 代码（Sasha Levin/Sashiko）、`d954004205c1` 归属修正为 v7.3-rc1（Sasha）；同日新发 6.12.y（Sasha 12-14 点名索取，其 12-14 的 daily-reply 线程链接在补丁正文）。
- 12-18 晚：Sasha Levin「Queued for 6.18」/「Queued for 6.12」。

## Maintainer 意见与讨论焦点

- **Sasha Levin（stable 维护者）**：v1 的两条修正要求全部落实后接受；主动索取 6.12.y 版本；12-18 两枚入队。
- 无分歧。补丁正文披露 AI coding assistant 辅助编写、作者已审阅并验证。

## 合入评估

*likelihood=merged*。两枚补丁当日被 Sasha Levin 入队（6.18 与 6.12 stable 队列）。*merged_branch*：linux-6.18.y / linux-6.12.y（queued）。*status=merged_stable*。注意事项：入队 ≠ 已发布，随 stable 例行 RC 出炉。

## 效果评估

bug 机理与误报路径在 changelog 有完整推演（见背景）；stable 补丁无新 benchmark 数据。修复判据与主线 `d954004205c1` 语义对齐（core scheduling 启用即不警告）。

## 我可以参与的点

当前阶段暂无明显参与空间：两枚补丁已入 stable 队列，主线等价改动已在 v7.3-rc1。可在 6.12/6.18 stable RC 出炉后留意回归报告（尤其 core scheduling + sched_ext 组合的 CI 矩阵）。

## 参考链接

- 6.18.y v2: https://lore.kernel.org/all/20261217164208.3710940-1-jpiecuch@google.com/
- 6.12.y: https://lore.kernel.org/all/20261217164304.911435-1-jpiecuch@google.com/
- Sasha 入队（6.18）: https://lore.kernel.org/all/2026-12-17-1-daily-reply-0025@kernel.org/
- Sasha 入队（6.12）: https://lore.kernel.org/all/2026-12-17-1-daily-reply-0026@kernel.org/
- v1（6.18.y）: https://lore.kernel.org/all/20261214141447.2096622-1-jpiecuch@google.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/15/sched-20261215-019-sched-ext-skip-put-prev-task-scx-enq-last-warning-under-core.html">sched-20261215-019</a>
- tip-bot commit: 未获取到
