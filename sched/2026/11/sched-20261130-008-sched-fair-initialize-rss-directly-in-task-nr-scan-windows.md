# sched/fair: Initialize rss directly in task_nr_scan_windows()

## TL;DR

Li kunyu 发单补丁做 `task_nr_scan_windows()` 的微清理：原代码先 `unsigned long rss = 0;`，在算完 `nr_scan_pages` 后再 `rss = get_mm_rss(p->mm);`，而 `rss` 在这之前从未被使用；补丁改为声明时直接 `unsigned long rss = get_mm_rss(p->mm);` 并删掉冗余赋值。纯代码整洁改动，当日无 review 回复。

## 背景与问题

`task_nr_scan_windows()` 位于 `kernel/sched/fair.c` 的 NUMA balancing 扫描窗口计算路径，用于按进程 RSS 与 `numa_balancing_scan_size` 估算扫描窗口数。当前实现存在一次无意义的初始化与一次随后立即被覆盖的赋值：

```c
unsigned long rss = 0;
...
nr_scan_pages = MB_TO_PAGES(sysctl_numa_balancing_scan_size);
rss = get_mm_rss(p->mm);
if (!rss)
	rss = nr_scan_pages;
```

`rss` 在 `get_mm_rss()` 之前没有任何读取，先置 0 再赋值属冗余代码，影响可读性但不影响行为。

## 技术方案

单补丁（`kernel/sched/fair.c`，+1/-2）：

- 将 `unsigned long rss = 0;` 改为 `unsigned long rss = get_mm_rss(p->mm);`；
- 删除 `nr_scan_pages = MB_TO_PAGES(...);` 之后的 `rss = get_mm_rss(p->mm);` 一行；
- 保留 `if (!rss) rss = nr_scan_pages;` 逻辑与 `nr_scan_pages` 计算顺序不变。

语义完全等价，`base-commit: ca20d5a011d35fc25e328fe31ac47f7aae557c5a`。无备选方案记录。

## 版本演进与当前进展

*current_version: v1（2026-11-30，`<20261130022212.3879-1-likunyu@open-hieco.net>`，单补丁）*。

- 2026-11-30 10:22：v1 发出；当日无 review 回复、无新版本。

## Maintainer 意见与讨论焦点

本日缓存无维护者或社区成员回帖，未获取到评审意见；无 NAK。潜在讨论点仅为这类纯清理补丁是否值得单独提交（`get_mm_rss()` 读取提前到声明处对编译器生成代码无实质差异）。

## 合入评估

*likelihood=medium*。改动语义等价、仅 1 行净删减、风险极低；但无任何 review、也无性能/正确性收益论证，属维护者可收可不收的微清理，且同一作者当日另有一枚清理补丁（`sched/fair: Use atomic_long_sub() in clear_tg_load_avg()`）被 Peter Zijlstra 直接拒绝，说明此类纯形式改动在主线上并不受鼓励。*blocking_issues*：① 无 review；② 缺乏收益动机（纯风格/可读性）。*next_action*：可等待维护者表态；若无人回应，建议在后续相关函数改动中顺带合并而非独立提交。

## 效果评估

暂无效果数据：纯代码清理，无行为变化、无性能或测试数据。作者仅给出 diffstat（1 insertion, 2 deletions）。

## 我可以参与的点

- **review**：确认 `get_mm_rss()` 提前到声明处不影响 `nr_scan_pages` 的计算顺序与 `!rss` 回退逻辑，且无副作用（`get_mm_rss` 为纯读取统计值）。
- **discussion**：可在列表上建议将此类微清理与真实功能/修复补丁合并提交，减少维护者 review 负担；当前阶段参与空间有限。

## 参考链接

- 补丁 v1: https://lore.kernel.org/all/20261130022212.3879-1-likunyu@open-hieco.net/
- review 回复: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261130-008
date: '2026-11-30'
subject: "sched/fair: Initialize rss directly in task_nr_scan_windows()"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261130022212.3879-1-likunyu@open-hieco.net>"
lore_url: "https://lore.kernel.org/all/20261130022212.3879-1-likunyu@open-hieco.net/"
authors: [Li kunyu]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261130022212.3879-1-likunyu@open-hieco.net>"
    date: '2026-11-30'
    summary: "声明 rss 时直接调用 get_mm_rss(p->mm)，删除冗余初始化与赋值"
    review_outcome: "当日无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 review"
    - "纯风格清理，缺少收益动机"
  next_action: "等待维护者表态；可并入相关函数后续修改"
contribution_opportunities:
  - kind: review
    description: "确认 get_mm_rss 提前到声明处无副作用、逻辑等价"
  - kind: discussion
    description: "建议微清理与功能/修复补丁合并提交以减少 review 负担"
generated_at: "2026-11-30T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [numa_balancing]
---
