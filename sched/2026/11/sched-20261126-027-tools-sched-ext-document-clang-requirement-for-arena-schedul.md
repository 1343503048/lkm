# tools/sched_ext: Document clang requirement for arena schedulers

## TL;DR

Shaojie Sun 给 `tools/sched_ext/README.md` 补文档，说明使用 BPF arena（address space 1）的调度器（如 `scx_qmap`）只有用 clang 22 或更新版本编译才能正确加载：旧编译器不会对内联内存 intrinsic（`llvm.memset()`、`llvm.memcpy()` 等）在 arena 指针上的调用插入 `addr_space_cast`，verifier 可能以 `invalid mem access 'scalar'` 拒绝加载；LLVM 22 已修复（"[BPF] Handle certain mem intrinsic functions with addr-space arguments"）。补丁在工具链依赖列表里加一条提示，并新增「Load Failures → BPF arena schedulers require clang 22」小节给出特征性 libbpf 报错，便于用户区分。**Tejun Heo 当日回复「Applied to sched_ext/for-7.5.」**——补丁被采纳进 7.5 分支。

## 背景与问题

使用 BPF arena 的调度器（`scx_qmap` 等）需要 clang 22+：更早的编译器不会对 arena 指针上的内联内存 intrinsic（`llvm.memset()`、`llvm.memcpy()`、…）插入 `addr_space_cast`，导致 verifier 报错（例如）：

```
libbpf: prog 'qmap_dequeue': BPF program load failed: -EACCES
...
R7 invalid mem access 'scalar'
...
libbpf: failed to load object 'scx_qmap'
```

寄存器编号随程序变化。用户遇到该报错时难以判断是工具链版本问题还是调度器代码问题，故需要在 `tools/sched_ext/README.md` 中明确说明。

## 技术方案

`tools/sched_ext/README.md`（+29/-0）：

- 在工具链依赖段落补充：「Schedulers that use BPF arena (address space 1) need clang 22 or newer.」，并链接到新增的故障排查小节；
- 新增 `## Load Failures` / `### BPF arena schedulers require clang 22` 小节：说明 `scx_qmap` 等调度器需要 clang ≥ 22、旧编译器会让程序被 verifier 拒绝，给出特征性 libbpf 报错样例，并解释根因（旧 clang 不插入 `addr_space_cast`）与 LLVM 22 的修复引用。

无代码改动。

## 版本演进与当前进展

*current_version: v1（2026-11-26，`<20261126055301.652002-1-sunshaojie@kylinos.cn>`，单补丁）*。

- 11-26：补丁发出；同日 Tejun Heo 回复「Applied to sched_ext/for-7.5. Thanks.」。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：直接 `Applied to sched_ext/for-7.5`，无异议。
- 无争议、无 NAK；讨论量为零。

## 合入评估

*likelihood=merged*。已被 Tejun 应用到 `sched_ext/for-7.5` 分支，将随 sched_ext 的 7.5 系列进入主线。

*merged_branch=sched_ext/for-7.5*。*blocking_issues*：无。*next_action*：无（已 apply），等待 7.5 窗口的 pull request。

## 效果评估

- 无性能数据；为文档补充。效果是让使用 arena 的调度器用户能根据特征性 libbpf 报错判断需要 clang ≥ 22。

## 我可以参与的点

- 当前阶段暂无明显参与空间，可持续观察 7.5 合并窗口；如在其它发行版/编译器组合上发现其它特征性加载失败，可照同样方式补 README 的 Load Failures 条目。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261126055301.652002-1-sunshaojie@kylinos.cn/
- Tejun 的 Applied 回复: https://lore.kernel.org/all/dfdc0cc34a00bb96739307d784113485@kernel.org/

---
id: sched-20261126-027
date: '2026-11-26'
subject: "tools/sched_ext: Document clang requirement for arena schedulers"
subsystem: sched
type: feature
status: merged_tip
severity: low
thread_root_msgid: "<20261126055301.652002-1-sunshaojie@kylinos.cn>"
lore_url: "https://lore.kernel.org/all/dfdc0cc34a00bb96739307d784113485@kernel.org/"
authors: [Shaojie Sun]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261126055301.652002-1-sunshaojie@kylinos.cn>"
    date: '2026-11-26'
    summary: "README 增加 BPF arena 调度器需 clang 22+ 的说明与 Load Failures 故障排查条目"
    review_outcome: "Tejun Heo 当日 Applied to sched_ext/for-7.5"
upstream_commit: null
fixes_commit: null
merged_branch: "sched_ext/for-7.5"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "已 apply 到 sched_ext/for-7.5，等待 7.5 窗口 pull request"
contribution_opportunities: []
generated_at: "2026-11-26T23:55:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext]
---
