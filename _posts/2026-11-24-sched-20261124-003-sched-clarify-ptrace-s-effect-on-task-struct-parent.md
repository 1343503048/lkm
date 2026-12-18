---
id: sched-20261124-003
date: '2026-11-24'
subject: 'sched: clarify ptrace''s effect on task_struct->parent'
subsystem: sched
type: fix
status: under_review
severity: none
thread_root_msgid: <20261124075538.8793-1-zhangcoder@yeah.net>
lore_url: https://lore.kernel.org/all/20261124081001.14422-1-zhangcoder@yeah.net/
authors:
- Ziran Zhang
maintainers_involved:
- Oleg Nesterov
current_version: v3
patch_series:
- version: v3
  msgid: <20261124081001.14422-1-zhangcoder@yeah.net>
  date: '2026-11-24'
  summary: 注释补充 parent 可为 real_parent 或 ptracer；按 Oleg 要求去掉 Suggested-by 并加 Acked-by
  review_outcome: Oleg Nesterov 给 Acked-by 并澄清仅建议简化注释
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 由 sched 维护者直接收取
contribution_opportunities: []
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 3
related_articles: []
tags:
- cfs
title: 'sched: clarify ptrace''s effect on task_struct->parent'
layout: article
---

## TL;DR

Ziran Zhang 的纯注释澄清补丁：`struct task_struct::parent` 的注释原本只写「Recipient of SIGCHLD, wait4() reports:」，没有说明任务被 ptrace 时该字段可被 tracer 临时替换。v3 把注释改为 `/* Recipient of SIGCHLD, wait4() reports: ->real_parent or ptracer */`（include/linux/sched.h，1 行），并按 Oleg Nesterov 要求去掉 Suggested-by 标签、加上其 Acked-by。无功能改动，已获 Oleg Acked-by。

## 背景与问题

`struct task_struct` 的 `parent` 字段保存接收 `SIGCHLD` 与 `wait4()` 上报的对象。原注释只写了 `/* Recipient of SIGCHLD, wait4() reports: */`，没有体现「任务正被 ptrace 时该字段可临时被 tracer 替换」这一行为，容易让读代码的人误解 `parent` 与 `real_parent` 的关系。补丁只改注释，明确 `parent` 指向 `->real_parent` 或 ptracer。

## 技术方案

单行 diff（include/linux/sched.h）：

```c
-	/* Recipient of SIGCHLD, wait4() reports: */
+	/* Recipient of SIGCHLD, wait4() reports: ->real_parent or ptracer */
 	struct task_struct __rcu	*parent;
```

No functional change；v3 提交信息带 `Acked-by: Oleg Nesterov`。

## 版本演进与当前进展

*current_version: v3（2026-11-24，`<20261124081001.14422-1-zhangcoder@yeah.net>`，单补丁）*。v1 时 Oleg 只是建议简化作者提出的注释；v2 发出后 Oleg 澄清「I only suggested to simplify the comment you proposed in V1 ;)」并要求去掉 Suggested-by 标签、可加 `Acked-by: Oleg Nesterov`。作者今日回帖致谢并在 v3 中照做（Changes in v3: Remove Suggested-by tag as requested by Oleg and add his Acked-by）。

## Maintainer 意见与讨论焦点

- **Oleg Nesterov**：明确表示愿意给 `Acked-by: Oleg Nesterov`，同时澄清其早前意见仅是对注释措辞的简化建议、不宜写成 Suggested-by；对内容本身无异议。
- 无 NAK；纯注释、无争议。

## 合入评估

*likelihood=high*。一行注释澄清、无功能改动、带 Oleg 的 Acked-by，可由维护者直接收取。*blocking_issues*：无。*next_action*：由 sched 维护者收取。

## 效果评估

无功能影响，无性能数据；仅提升 `task_struct->parent` 注释的可读性与准确性。

## 我可以参与的点

当前阶段暂无明显参与空间，可持续观察后续版本。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261124081001.14422-1-zhangcoder@yeah.net/
- Oleg 澄清与 Ack: https://lore.kernel.org/all/awRocuwV_7lJHSl4@redhat.com/
- 作者回复: https://lore.kernel.org/all/20261124075538.8793-1-zhangcoder@yeah.net/
