# sched/debug: Mark a truncated group path at the start

## TL;DR

Chris Down 的 v2 系列 patch 2/3 修正 `sched_debug` 中任务组路径截断标记方向错误：当另一个读者持有 `sched_debug_lock` 时，`SEQ_printf_task_group_path()` 用 128 字节栈缓冲并把 `"..."` 写在缓冲末尾；但自前一提交起 `cgroup_path()` 截断时保留路径**末尾**，于是长路径显示为最后 124 字节加 `"..."`，看起来像结尾被截，实际被截的是开头。补丁改为由 `task_group_path()` 在 `cgroup_path()` 返回 `-E2BIG` 时在开头写入 `"..."`，并删除缓冲末尾后缀与提前减 3 的偏移逻辑。本日缓存仅含 patch 2/3，v1 与 cover 未获取到；当日无 review 回复。

## 背景与问题

`sched_debug` 在输出任务组（task_group）路径时，若多个读者的 `sched_debug_lock` 竞争失败，只能使用栈上的 128 字节缓冲：

- 此前实现：`char *bufend = buf + sizeof(buf) - 3; task_group_path(tg, buf, bufend - buf); strcpy(bufend - 1, "...");`——预留末尾 3 字节并强制写上 `"..."` 后缀，以提示「路径可能被截断」。
- 但前一提交之后 `cgroup_path()` 的语义是**保留路径的末尾**（返回 `-E2BIG` 时输出最后若干字节）。因此长路径实际打印为「最后 124 字节 + `...`」，标记方向与真实截断位置相反：被截的是开头而不是结尾。
- 问题只影响 `sched_debug` 展示文本的正确性（截断提示误导读者），不涉及调度行为。

## 技术方案

补丁修改 `kernel/sched/debug.c`（+5/−7）：

- `task_group_path()`：保留 `autogroup_path()` 早退；`cgroup_path()` 返回 `-E2BIG` 时在缓冲**开头**写入 `"..."`：

```c
	if (autogroup_path(tg, path, plen))
		return;

	/* An overlong path keeps its end, so mark the start as cut off. */
	if (cgroup_path(tg->css.cgroup, path, plen) == -E2BIG)
		memcpy(path, "...", 3);
```

- `SEQ_printf_task_group_path()` 的竞争分支：不再手工计算 `bufend`/写后缀，直接 `task_group_path(tg, buf, sizeof(buf));`，随后 `SEQ_printf(m, fmt, buf);`。
- 同时更新注释：移除「A "..." suffix is appended at the end of the stack buffer」一段，仅保留「Only 1 ... caller can use the full length group_path[] ... Other simultaneous callers will have to use a shorter stack buffer.」

## 版本演进与当前进展

*current_version: v2（2026-11-29，patch 2/3，`<0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name>`，系列共 3 补丁）*。

- v1 及 v2 其他补丁未在本日缓存中，未获取到；本日仅见 v2 2/3。
- 当日无 review 回复、无维护者表态。

## Maintainer 意见与讨论焦点

本日缓存无维护者或社区成员回帖，未获取到评审意见；无 NAK。潜在讨论点：`cgroup_path()` 返回 `-E2BIG` 的契约是否在各类配置下稳定（是否可能回绕/返回其它错误），以及把 `"..."` 写入开头的同时 `cgroup_path()` 已写入的末尾内容位置是否始终正确（缓冲长度恰好 128 字节边界）。

## 合入评估

*likelihood=medium*。修复明确、改动小（12 行内）、仅影响 `sched_debug` 展示；但本日无任何 review，且只看到系列 2/3（cover 与其余补丁未入缓存），无法判断整个系列的完整性与维护者态度。*blocking_issues*：① 无 review；② 需确认 `cgroup_path()` 在目标基线上确实保留路径末尾并对超长返回 `-E2BIG`；③ 系列其余补丁（含 v1）内容未获取到。*next_action*：等待 sched 维护者评审；作者可在 changelog/cover 中附上游前一提交的 hash 与示例输出，便于确认截断方向语义变化。

## 效果评估

暂无效果数据。属 `sched_debug` 输出可读性修复，不涉及性能；邮件未给出具体路径样例或前后输出对比。

## 我可以参与的点

- **testing**：在 `sched_debug_lock` 被并发读者占用（多进程同时读 `/proc/sched_debug` 或 debugfs sched debug）时使用超长 cgroup 路径，确认输出为 `...` + 路径末尾且无越界/乱码。
- **review**：核对 `task_group_path()` 在 `plen` 很小或 `cgroup_path()` 返回非 `-E2BIG` 错误时的行为，以及 `memcpy(path, "...", 3)` 是否可能覆盖长度为 0 的路径缓冲边界。
- **discussion**：建议把截断标记语义（开头 vs 结尾）与相关 helper 的行为写进注释/文档，避免后续再次反转。

## 参考链接

- patch 2/3（v2）: https://lore.kernel.org/all/0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name/
- cover（v2 系列）: https://lore.kernel.org/all/cover.1795930577.git.chris@chrisdown.name/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261129-008
date: '2026-11-29'
subject: "sched/debug: Mark a truncated group path at the start"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<cover.1795930577.git.chris@chrisdown.name>"
lore_url: "https://lore.kernel.org/all/0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name/"
authors: [Chris Down]
maintainers_involved: []
current_version: v2
patch_series:
  - version: v2
    msgid: "<0543b8377d56713b74126cb9d4916e0a19f272b5.1795930577.git.chris@chrisdown.name>"
    date: '2026-11-29'
    summary: "task_group_path() 在 cgroup_path() 返回 -E2BIG 时把 ... 放在开头，去掉 128 字节栈缓冲末尾后缀逻辑"
    review_outcome: "当日无 review；v1/cover 未在缓存中"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 review 表态"
    - "需确认 cgroup_path() 保留末尾并返回 -E2BIG 的契约"
    - "系列其余补丁与 v1 内容未获取到"
  next_action: "等待维护者评审；补 cover/changelog 说明上游前一提交与示例输出"
contribution_opportunities:
  - kind: testing
    description: "并发读 sched_debug 触发 128 字节栈缓冲路径，用超长 cgroup 路径验证截断标记位置"
  - kind: review
    description: "核对 task_group_path() 在 -E2BIG 及其他错误、小缓冲下的边界行为"
  - kind: discussion
    description: "在注释/文档明确截断标记语义，避免再次反转"
generated_at: "2026-11-29T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_debug, cgroup]
---
