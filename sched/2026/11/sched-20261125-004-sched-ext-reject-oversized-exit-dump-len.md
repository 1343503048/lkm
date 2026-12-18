# sched_ext: reject oversized exit_dump_len

## TL;DR

Sechang Lim 修 sched_ext 的 `exit_dump_len` 无上界校验问题：BPF scheduler 从 struct_ops map 写入的 `exit_dump_len` 超过 `INT_MAX` 时会在 `alloc_exit_info()` 的 `kvzalloc()` 处告警并失败，导致启用返回 `-ENOMEM`。v2 在 `bpf_scx_init_member()` 中按已有 `dispatch_max_batch`/`timeout_ms` 的方式用 `-E2BIG` 拒绝超大值（并把值先读到局部变量），Tejun Heo 当日将其 Applied 到 `sched_ext/for-7.5`（去掉了 Fixes 标签）。补丁已进维护分支，风险低。

## 背景与问题

启用 BPF scheduler 时，`alloc_exit_info()` 用 `kvzalloc(ops->exit_dump_len)` 分配错误退出转储缓冲区。`bpf_scx_init_member()` 在把 `struct_ops` map 的值写入 `struct sched_ext_ops` 时，对 `exit_dump_len` 没有上界检查：一旦用户传入大于 `INT_MAX` 的 u32，长度会直接进入 `kvzalloc()`，触发分配告警并失败，最终使 scheduler enable 失败并返回 `-ENOMEM`（`Fixes: 07814a9439a3 ("sched_ext: Print debug dump after an error exit")`）。同一函数已对 `dispatch_max_batch`、`timeout_ms` 的超大值返回 `-E2BIG`，`exit_dump_len` 属于同类遗漏。

## 技术方案

在 `bpf_scx_init_member()` 的 `offsetof(struct sched_ext_ops, exit_dump_len)` 分支中：

- 先把 `*(u32 *)(udata + moff)` 读到局部变量 `dump_len`（避免重复解引用/读取，回应 v1 评审）；
- 若 `dump_len > INT_MAX`，返回 `-E2BIG`，让 map update 在值被使用前失败；
- 否则按原逻辑赋值 `ops->exit_dump_len = dump_len ?: SCX_EXIT_DUMP_DFL_LEN`。

改动仅 `kernel/sched/ext/ext.c`（+7/-3）。

## 版本演进与当前进展

*current_version: v2（2026-11-25 收到，`<20261124161543.1225966-1-rhkrqnwk98@gmail.com>`）*。

- v1（2026-11-24，`<20261124100508.1060692-1-rhkrqnwk98@gmail.com>`）：直接在分支里对 `*(u32 *)(udata + moff)` 多次取值并判界；收到评审意见要求先读入局部变量，作者回复「Sure, will do in v2」。
- v2（今天）：按意见把 `exit_dump_len` 读入局部 `dump_len` 后判 `> INT_MAX` 返回 `-E2BIG`。Tejun Heo 当日回复「Applied to sched_ext/for-7.5 with the Fixes tag dropped」。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：v1 评审要求「Read exit_dump_len once into a local」；v2 接受并应用，Applied 到 `sched_ext/for-7.5`，同时把 `Fixes:` 标签去掉（即不作为 stable 修复收，而作为 for-7.5 常规修复）。无分歧、无 NAK。

## 合入评估

*likelihood=high*。补丁已被 sched_ext 维护者应用进 `sched_ext/for-7.5` 分支（`merged_branch=sched_ext/for-7.5`），改动单一、语义明确，属将随 sched_ext for-7.5 进入主线的修复。*blocking_issues*：无（Fixes 标签已被维护者去掉，不要求 stable 回合）。*next_action*：等待 sched_ext/for-7.5 后续 pull 进入主线。

## 效果评估

暂无性能数据；属输入校验/错误处理修复：避免超大 `exit_dump_len` 走到 `kvzalloc()` 触发警告并让 enable 以 `-ENOMEM` 失败，改为在 map update 阶段明确返回 `-E2BIG`。邮件中未给出测试日志。

## 我可以参与的点

当前阶段暂无明显参与空间：补丁已被维护者应用进 for-7.5 分支，仅需等待后续版本收尾；可留意后续是否还有同类 struct_ops 字段未做范围校验。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261124161543.1225966-1-rhkrqnwk98@gmail.com/
- v1 补丁: https://lore.kernel.org/all/20261124100508.1060692-1-rhkrqnwk98@gmail.com/
- v1 评审: https://lore.kernel.org/all/07a90f0f36c010fffb626a80b6275772@kernel.org/
- Tejun Applied: https://lore.kernel.org/all/cd51ef480bd455b0d1dff7c40d77ccb3@kernel.org/

---
id: sched-20261125-004
date: '2026-11-25'
subject: "sched_ext: reject oversized exit_dump_len"
subsystem: sched
type: fix
status: merged_tip
severity: low
thread_root_msgid: "<20261124100508.1060692-1-rhkrqnwk98@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261124161543.1225966-1-rhkrqnwk98@gmail.com/"
authors: [Sechang Lim]
maintainers_involved: [Tejun Heo]
current_version: v2
patch_series:
  - version: v1
    msgid: "<20261124100508.1060692-1-rhkrqnwk98@gmail.com>"
    date: '2026-11-24'
    summary: "在 bpf_scx_init_member() 中拒绝 > INT_MAX 的 exit_dump_len"
    review_outcome: "Tejun 要求先把 exit_dump_len 读入局部变量"
  - version: v2
    msgid: "<20261124161543.1225966-1-rhkrqnwk98@gmail.com>"
    date: '2026-11-25'
    summary: "读入局部 dump_len 后判 > INT_MAX 返回 -E2BIG"
    review_outcome: "Tejun Applied 到 sched_ext/for-7.5，drop Fixes 标签"
upstream_commit: null
fixes_commit: "07814a9439a3"
merged_branch: "sched_ext/for-7.5"
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: "等待 sched_ext/for-7.5 pull 进入主线"
contribution_opportunities: []
generated_at: "2026-11-25T23:56:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext]
---
