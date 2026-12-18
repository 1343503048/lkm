---
id: sched-20261130-009
date: '2026-11-30'
subject: 'sched/debug: Drop the "..." suffix from truncated group paths'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <cover.1796009856.git.chris@chrisdown.name>
lore_url: https://lore.kernel.org/all/e862fbf44f8775897fde00c76fcf111f4ab87857.1796009856.git.chris@chrisdown.name/
authors:
- Chris Down
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v2
  msgid: <0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name>
  date: '2026-11-29'
  summary: task_group_path 在 cgroup_path 超长 (-E2BIG) 时在开头写 ...，去掉 128 字节栈缓冲末尾后缀
  review_outcome: 当日无 review；v1/cover 未在缓存中
- version: v3
  msgid: <e862fbf44f8775897fde00c76fcf111f4ab87857.1796009856.git.chris@chrisdown.name>
  date: '2026-11-30'
  summary: 统一由 cgroup_path 标记截断，删除 SEQ_printf_task_group_path 栈缓冲分支的 bufend/strcpy
    后缀
  review_outcome: Peter Zijlstra 确认显示形式并给 Acked-by；作者确认保留叶子名意图
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 系列 1/3、3/3 与 cover 正文未入缓存，无法核对系列完整性
  - 需 sched 维护者将 v3 系列收入
  next_action: 等待 sched 维护者收取 v3；作者确认 1/3 与 3/3 状态
contribution_opportunities:
- kind: testing
  description: 并发读 sched_debug 触发 128 字节栈缓冲路径，用超长 cgroup 路径验证仅开头出现一次 ...
- kind: review
  description: 核对 task_group_path 在 -E2BIG 与其他错误、小缓冲下的边界行为
- kind: discussion
  description: 在注释/文档中固定截断显示约定，避免再次反转
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261129-008
tags:
- sched_debug
- cgroup
title: 'sched/debug: Drop the "..." suffix from truncated group paths'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-008-sched-debug-mark-a-truncated-group-path-at-the-start.html">sched-20261129-008</a>：Chris Down 的 v2 系列 patch 2/3 修正 `sched_debug` 中任务组路径截断标记方向错误：当另一个读者持有 `sched_debug_lock` 时，`SEQ_printf_task_group_path()` 用 128 字节栈缓冲并把 `"..."` 写在缓冲末尾；但自前一提交起 `cgroup_path()` 截断时保留路径**末尾**，于是长路径显示为最后 124 字节加 `"..."`，看起来像结尾被截，实际被截的是开头。补丁改为由 `task_group_path()` 在 `cgroup_path()` 返回 `-E2BIG` 时在开头写入 `"..."`，并删除缓冲末尾后缀与提前减 3 的偏移逻辑。当日缓存仅含 patch 2/3，v1 与 cover 未获取到；当日无 review 回复。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-009-sched-debug-drop-the-suffix-from-truncated-group-paths.html">sched-20261130-009</a>（今天）：**v3 系列 2/3 改为彻底删掉栈缓冲路径的 `"..."` 后缀**——既然同一版本的更早提交已让 `cgroup_path()` 保留路径末尾并在开头写 `"..."`，`SEQ_printf_task_group_path()` 的竞争分支再写末尾后缀会让长路径两端都出现 `"..."`；v3 删除 `bufend`/`strcpy` 逻辑，直接 `task_group_path(tg, buf, sizeof(buf));` 并更新注释。Peter Zijlstra 确认输出形如 `"...oo/bar"`（而非 `/foo/b...`）并给出 `Acked-by: Peter Zijlstra (Intel)`；Chris Down 回复确认设计意图——保留叶子名，便于区分长路径（「thanks, Tejun」）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-008-sched-debug-mark-a-truncated-group-path-at-the-start.html">sched-20261129-008</a>）`sched_debug` 输出任务组（task_group）路径时，若多个读者的 `sched_debug_lock` 竞争失败，只能使用栈上的 128 字节缓冲：

- 旧实现：`char *bufend = buf + sizeof(buf) - 3; task_group_path(tg, buf, bufend - buf); strcpy(bufend - 1, "...");`——预留末尾 3 字节并强制写 `"..."` 后缀，以提示「路径可能被截断」。
- 但 `cgroup_path()` 的语义是**保留路径的末尾**（返回 `-E2BIG` 时输出最后若干字节），并把 `"..."` 放在开头。v2 补丁已让 `task_group_path()` 在超长时于开头写 `"..."`，于是 v2 后栈缓冲竞争路径若仍保留旧后缀，长路径会变成「`...` + 中间/末尾 + `...`」两端都有省略号，误导读者以为结尾被截断。
- 问题只影响 `sched_debug` 展示文本的正确性，不涉及调度行为。

## 技术方案

v3 patch 2/3（`kernel/sched/debug.c`，+2/−6）：

- `SEQ_printf_task_group_path()` 的竞争分支（`sched_debug_lock` 获取失败、走 128 字节栈缓冲）：

```c
 	} else {							\
 		char buf[128];						\
-		char *bufend = buf + sizeof(buf) - 3;			\
-		task_group_path(tg, buf, bufend - buf);			\
-		strcpy(bufend - 1, "...");				\
+		task_group_path(tg, buf, sizeof(buf));			\
 		SEQ_printf(m, fmt, buf);				\
 	}								\
```

- 注释从「A "..." suffix is appended at the end of the stack buffer ... to indicate possible path name truncation」简化为「Other simultaneous callers will have to use a shorter stack buffer.」；
- 截断标记完全交给 `cgroup_path()`/`task_group_path()`（v3 更早提交）处理，v2 中 `task_group_path()` 在 `-E2BIG` 时 `memcpy(path, "...", 3)` 的语义保留，本次不再从 `SEQ_printf_task_group_path()` 追加后缀。

Peter Zijlstra 的确认问题「So truncated paths now look like: "...oo/bar", rather than "/foo/b..." ?」得到作者肯定，并注明保留路径末尾/叶子名是 Tejun 的意见。

## 版本演进与当前进展

*current_version: v3（2026-11-30，patch 2/3，`<e862fbf44f8775897fde00c76fcf111f4ab87857.1796009856.git.chris@chrisdown.name>`，系列共 3 补丁）*。

- v1 未在缓存中，未获取到。
- v2（2026-11-29，patch 2/3，`<0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name>`）：在 `task_group_path()` 中把 `"..."` 从末尾改到开头，并删除 128 字节栈缓冲末尾后缀逻辑；当日无 review。
- **v3（2026-11-30，patch 2/3）**：重新上传到 v3 系列（`cover.1796009856.git.chris@chrisdown.name`），其更早提交已把截断标记统一到 `cgroup_path()` 开头；本补丁相应删除 `SEQ_printf_task_group_path()` 栈缓冲路径的 `bufend`/`strcpy` 后缀，直接传 `sizeof(buf)`。15:58 Peter Zijlstra `Acked-by`；23:40 Chris Down 回复确认 `...oo/bar` 语义。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：询问截断显示形式是否为 `"...oo/bar"` 而非 `/foo/b...`，作者确认后给出 `Acked-by: Peter Zijlstra (Intel) <peterz@infradead.org>`；无反对意见。
- **Chris Down（作者）**：确认保留叶子部分更有利于区分长路径（「Since the leaf is usually the part one cares about when differentiating long paths, this seemed the more useful end to keep (thanks, Tejun).」），并感谢评审。
- 无 NAK、无未决分歧；v2 留下的「`task_group_path()` 内提前 `memcpy(path, "...", 3)` 与 128 字节缓冲边界」潜在细节在本日未被进一步质疑。

## 合入评估

*likelihood=high*。修复目标明确（`sched_debug` 展示文本两端省略号的错误）、改动进一步简化（净删 4 行），已获维护者 Peter Zijlstra 的 `Acked-by`；系列其余两枚补丁本日缓存仍未完整获取到，但该 2/3 本身已具备合入条件，等待 sched 树收取即可。*blocking_issues*：① 系列 1/3、3/3 与 cover 正文未入缓存（无法核对整个系列完整性）；② 需 sched 维护者将 v3 系列收入。*next_action*：等待 sched 维护者收取 v3；作者可确认 1/3 与 3/3 状态后随系列合入。

## 效果评估

暂无效果数据。属 `sched_debug` 输出可读性修复，不涉及性能；本日邮件通过 Peter 与作者的问答明确了截断后的展示格式为 `"...oo/bar"`（开头 `...` + 保留的路径末尾），未附具体 cgroup 路径前后输出样例。

## 我可以参与的点

- **testing**：在并发读 `/proc/sched_debug` 或 debugfs sched debug 触发 `sched_debug_lock` 竞争的条件下，用超长 cgroup 路径验证输出为 `...` + 末尾片段且只在开头出现一次省略号。
- **review**：核对 `task_group_path()` 在 `plen` 很小、`cgroup_path()` 返回 `-E2BIG` 与其他错误时的边界行为；确认 v3 1/3 是否已经把 `"..."` 标记完全移入 `cgroup_path()` 语义而不重复插入。
- **discussion**：建议在 `sched_debug` 文档或注释中固定截断显示约定（保留末尾、前缀 `...`），避免后续再次反转。

## 参考链接

- v3 patch 2/3: https://lore.kernel.org/all/e862fbf44f8775897fde00c76fcf111f4ab87857.1796009856.git.chris@chrisdown.name/
- v3 cover: https://lore.kernel.org/all/cover.1796009856.git.chris@chrisdown.name/
- Peter Zijlstra 提问与 Acked-by: https://lore.kernel.org/all/20261130075842.GI2668804@noisy.programming.kicks-ass.net/
- Chris Down 回复: https://lore.kernel.org/all/aw2Y5DfD5_AkM7Sl@chrisdown.name/
- v2 patch 2/3（前序）: https://lore.kernel.org/all/0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name/
- tip-bot commit: 未获取到
- stable backport: 未获取到
