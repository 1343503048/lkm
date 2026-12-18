# sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling

## TL;DR

Kuba Piecuch 向 6.18.y stable 发出单补丁，修 core scheduling 下 `put_prev_task_scx()` 误触 `WARN_ON_ONCE` 的问题：stable 提交 `2907e9d0f05b ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")`（上游 `b7d9c359e5cf`）用 `sched_cpu_cookie_match(rq, p)` 门控缺失 `SCX_OPS_ENQ_LAST` 的警告，假设 forced-idle CPU 一定与 @p cookie 不匹配；但当 @p 与 core 的 cookie 都是 0（未打标签的 sched_ext 任务 slice 过期、SMT sibling 上未打标签任务赢得 core、`core_cookie=0` 跳过 `sched_core_find()`）时也会 forced idle，此时 `sched_cpu_cookie_match()` 为真而误报。修复把条件改为 `!sched_core_enabled(rq)`（与 mainline `d954004205c1` 的放宽一致），仅 4 行改动。这是 6.18.y-only 补丁（mainline v7.2+ 已有 `d954004205c1`，但其剩余 hunk 依赖 v6.19 的 `4c95380701f5` 无法回移）；v1 刚发出，暂无 review。

## 背景与问题

stable 提交 `2907e9d0f05b ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")`（对应 upstream `b7d9c359e5cf`）此前已放宽 `put_prev_task_scx()` 中的警告：当 `next && sched_class_above(&ext_sched_class, next->sched_class)` 且未设置 `SCX_OPS_ENQ_LAST` 时会 `WARN_ON_ONCE`，因为它假定此时必须通过 `do_enqueue_task(rq, p, SCX_ENQ_LAST, -1)` 告知 BPF 调度器 @p 是唯一候选；该 stable 提交认为 core scheduling 的 forced idle 属例外，于是用 `sched_cpu_cookie_match(rq, p)` 作为例外条件，假设 forced-idle CPU 一定与 @p 的 cookie 不匹配。

但 core scheduling 在 **@p 与 core 的 cookie 都为 0** 时同样可以 forced idle：@p 是一个未打标签（cookie 0）的 sched_ext 任务且 slice 过期，一个带 cookie 的任务（来自更高调度类或本地 DSQ）被选到本 CPU，而 SMT sibling 上一个未打标签的任务赢得 core；`pick_next_task()` 于是把 `rq->core->core_cookie` 设为 0 并跳过 `sched_core_find()`（`core_tree` 只存带 cookie 的任务），从而强制本 CPU idle。随后 `put_prev_task_scx()` 看到 `sched_cpu_cookie_match(rq, p) == true`（0 == 0），在 `SCX_OPS_ENQ_LAST` 未设置时错误触发 `WARN_ON_ONCE`。症状是 6.18.y + core scheduling + sched_ext 场景下的虚假 warning（可能导致 nohz_full/sched_ext 场景的日志噪音或被当作 bug 报告）。

## 技术方案

单补丁 `sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling`（`kernel/sched/ext.c`，+4/−4，base-commit `a3c82e3f4eda6662daba4bc5b67b4078cc76aa60`）：

```diff
 		 * sched_class, %SCX_OPS_ENQ_LAST must be set. Tell
 		 * ops.enqueue() that @p is the only one available for this cpu.
 		 *
-		 * Core scheduling can force this CPU idle while @p stays
-		 * runnable. @p's cookie then won't match the core's, so skip
-		 * the warning in that case.
+		 * Under core scheduling, a pick dispatches only when nothing is
+		 * locally runnable and can legitimately go idle with @p still
+		 * runnable (see do_pick_task_scx()).
 		 */
 		if (next && sched_class_above(&ext_sched_class, next->sched_class)) {
-			WARN_ON_ONCE(sched_cpu_cookie_match(rq, p) &&
+			WARN_ON_ONCE(!sched_core_enabled(rq) &&
 				     !(sch->ops.flags & SCX_OPS_ENQ_LAST));
 			do_enqueue_task(rq, p, SCX_ENQ_LAST, -1);
```

即把警告条件从「cookie 匹配」改为「未启用 core scheduling」——只要启用 core scheduling 就不触发该警告（与 mainline 提交 `d954004205c1 ("sched_ext: Fix rq->core_pick corruption under core scheduling")` 中的放宽一致）。设计取舍：这是 **6.18.y-only 修复**——mainline v7.2+ 已在 `d954004205c1` 应用了同样放宽（含其余 hunk），但那些 hunk 依赖 v6.19 的 `4c95380701f5 ("sched/ext: Fold balance_scx() into pick_task_scx()")`，无法回移到 6.18.y，因此只为 6.18.y 发这一最小 hunk。补丁带 `Fixes: 2907e9d0f05b ("sched_ext: Don't warn on core-sched forced idle in put_prev_task_scx()")`。作者注明补丁在 AI coding assistant 帮助下编写，已人工 review 并验证测试结果。

## 版本演进与当前进展

*current_version: v1（2026-12-14，`<20261214141447.2096622-1-jpiecuch@google.com>`）*。

- v1（2026-12-14）：Kuba Piecuch 发出 6.18.y 单补丁，带完整场景分析、与 mainline `d954004205c1` 的对应关系及 `Fixes:`；本日无 review 回复、无后续版本。

## Maintainer 意见与讨论焦点

本日无维护者或社区成员回复，暂无讨论焦点。需要关注的点（由补丁说明引出）：6.18.y stable 分支维护者（Greg KH 等）是否接受「只回移与 mainline `d954004205c1` 一致的最小放宽（`!sched_core_enabled(rq)`）」而不要求引入 `4c95380701f5` 的其余依赖；以及该宽松化是否会让 6.18.y 上真正缺少 `SCX_OPS_ENQ_LAST` 的非 core-sched 场景继续告警（`!sched_core_enabled` 时仍告警，符合预期）。

## 合入评估

*likelihood=high*（对 6.18.y stable 而言）。补丁极小（4 行逻辑替换）、问题分析完整、与 mainline 已合入的 `d954004205c1` 保持语义一致、带准确 `Fixes:`；唯一差异是 6.18.y 因缺少 `4c95380701f5` 无法直接回移全部 hunk，需 stable 维护者接受这个针对 6.18.y 的最小补丁。尚未有 stable maintainer 回复。*blocking_issues*：① 6.18.y stable 维护者需确认接受最小回移方案；② 需确认无其它 6.18.y 依赖冲突。*next_action*：等待 Greg KH/sched_ext 维护者 review；若 6.18.y 接受即可合入 stable。

## 效果评估

本日无性能数据；补丁针对的是 `WARN_ON_ONCE` 虚假触发（log 噪音），作者仅说明已人工 review 并验证测试运行结果（未给出具体测试名称/日志数字，属功能性验证）。未提供可复现的 traceback 或运行统计。

## 我可以参与的点

- **testing**：在 6.18.y + core scheduling（`sched_core=1`/SMT）+ sched_ext 环境复现「@p 与 core cookie 均为 0 的 forced idle」场景（未打标签 sched_ext 任务 slice 过期 + SMT sibling 未打标签任务赢 core + 更高类/本地 DSQ 带 cookie 任务），验证 v1 前 `WARN_ON_ONCE` 触发、v1 后消失。
- **review**：核对 `!sched_core_enabled(rq)` 放宽后，非 core-sched 下缺失 `SCX_OPS_ENQ_LAST` 的告警仍保留；检查与 `d954004205c1` 其余 hunk（`rq->core_pick` corruption 修复）在 6.18.y 的兼容性是否真的无需回移。
- **testing**：在 6.18.y 上跑 sched_ext selftests 与 `sched_core` 相关测试，确认无新 warning 且 `core_pick` 行为正常。
- **discussion**：在 stable 线程补充复现日志或 Ack，帮助 Greg KH 确认这是与 mainline 一致的最小稳定修复。

## 参考链接

- v1 patch（今天）: https://lore.kernel.org/all/20261214141447.2096622-1-jpiecuch@google.com/
- 被修复的 stable 提交 2907e9d0f05b 对应上游 b7d9c359e5cf / 放宽来源 d954004205c1: 未获取到其 msgid 链接
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261214-012
date: '2026-12-14'
subject: "sched_ext: Skip put_prev_task_scx() ENQ_LAST warning under core scheduling"
subsystem: sched
type: bug
status: under_review
severity: low
thread_root_msgid: "<20261214141447.2096622-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261214141447.2096622-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261214141447.2096622-1-jpiecuch@google.com>"
    date: '2026-12-14'
    summary: "6.18.y-only：将 put_prev_task_scx() 的 ENQ_LAST WARN_ON_ONCE 从 sched_cpu_cookie_match(rq,p) 改为 !sched_core_enabled(rq)，与 mainline d954004205c1 一致"
    review_outcome: "v1 刚发出，暂无 review"
upstream_commit: "d954004205c1"
fixes_commit: "2907e9d0f05b"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "需 6.18.y stable 维护者确认接受最小回移方案（不引入 v6.19 的 4c95380701f5 依赖）"
    - "需确认与 6.18.y 其它依赖无冲突"
  next_action: "等待 Greg KH/sched_ext 维护者 review，接受后合入 stable"
contribution_opportunities:
  - kind: testing
    description: "在 6.18.y+core scheduling+sched_ext 复现 cookie 0 的 forced idle 场景并验证 WARN 前后差异"
  - kind: review
    description: "核对 !sched_core_enabled(rq) 放宽后非 core-sched 告警保留及与 d954004205c1 其余 hunk 的兼容性"
  - kind: testing
    description: "在 6.18.y 跑 sched_ext selftests 与 sched_core 测试确认无新 warning"
  - kind: discussion
    description: "在 stable 线程补充复现日志/Ack 帮助确认最小稳定修复"
generated_at: "2026-12-14T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, core_sched, hyperthreading]
---
