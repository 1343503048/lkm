# sched_ext: reject oversized exit_dump_len

## TL;DR

Sechang Lim 发单补丁修 `exit_dump_len` 无上限校验：启用 BPF 调度器时 `alloc_exit_info()` 用 `kvzalloc(ops->exit_dump_len)` 分配 exit dump 缓冲，但 `bpf_scx_init_member()` 直接把 struct_ops map 值里的 `exit_dump_len` 拷进 `ops->exit_dump_len` 而不检查上限；大于 `INT_MAX` 的长度会进 `kvzalloc()` 触发告警并失败，最终 enable 以 `-ENOMEM` 失败。补丁在 `bpf_scx_init_member()` 中对 `exit_dump_len > INT_MAX` 返回 `-E2BIG`（与已有 `dispatch_max_batch`/`timeout_ms` 的超限拒绝一致），让 map update 阶段就失败。`Fixes: 07814a9439a3`。Tejun Heo 建议先把字段读入局部变量再检查并给出代码示意。

## 背景与问题

当 BPF 调度器被启用时，`alloc_exit_info()` 以 `kvzalloc(ops->exit_dump_len)` 分配 exit dump 缓冲。`bpf_scx_init_member()` 从 struct_ops map 值里保存 `exit_dump_len` 时没有任何上限检查，因此 `exit_dump_len > INT_MAX` 会一路传到 `kvzalloc()`——后者告警并分配失败，调度器 enable 最终以 `-ENOMEM` 报错退出。`bpf_scx_init_member()` 对 `dispatch_max_batch` 与 `timeout_ms` 已有超限返回 `-E2BIG` 的处理，`exit_dump_len` 缺少同类校验，报错点远离真正的取值入口。

## 技术方案

单补丁（kernel/sched/ext/ext.c，+2 行）：

```c
case offsetof(struct sched_ext_ops, exit_dump_len):
+       if (*(u32 *)(udata + moff) > INT_MAX)
+               return -E2BIG;
        ops->exit_dump_len =
                *(u32 *)(udata + moff) ?: SCX_EXIT_DUMP_DFL_LEN;
        return 1;
```

带 `Fixes: 07814a9439a3`（"sched_ext: Print debug dump after an error exit"）。

Tejun 今日给出风格建议（尚未出新版）：先把字段读入局部变量再检查，避免重复解引用：

```c
case offsetof(struct sched_ext_ops, exit_dump_len): {
        u32 dump_len = *(u32 *)(udata + moff);

        if (dump_len > INT_MAX)
                return -E2BIG;
        ops->exit_dump_len = dump_len ?: SCX_EXIT_DUMP_DFL_LEN;
        return 1;
}
```

## 版本演进与当前进展

*current_version: v1（2026-11-24，`<20261124100508.1060692-1-rhkrqnwk98@gmail.com>`，单补丁）*。首版发出，当日收到 Tejun 的局部变量风格建议，作者尚未发 v2。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：认可修复方向，仅提风格建议「Maybe read the field once into a local and test that?」并给出上述 snippet；无其他异议。
- 无 NAK；典型小修复，等作者按意见微调后收取。

## 合入评估

*likelihood=high*。单点边界校验修复、与同函数既有超限拒绝一致、带 `Fixes` 标签，维护者已实质 review（仅风格意见）。*blocking_issues*：按 Tejun 建议把 `*(u32 *)(udata + moff)` 读入局部变量并加花括号。*next_action*：作者出 v2（或由 Tejun 收取时顺手调整）进 sched_ext 树。

## 效果评估

无性能数据。效果是错误处理前移：超大 `exit_dump_len` 在 struct_ops map update 阶段即被 `-E2BIG` 拒绝，不再等到启用时 `kvzalloc()` 告警后以 `-ENOMEM` 失败（作者主观描述，无测试数据）。

## 我可以参与的点

- **testing**：构造 `exit_dump_len > INT_MAX` 的 struct_ops map 更新，验证返回 `-E2BIG` 且不触发 `kvzalloc()` 告警；同时确认 `exit_dump_len == 0` 仍回落默认 `SCX_EXIT_DUMP_DFL_LEN`。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261124100508.1060692-1-rhkrqnwk98@gmail.com/
- Tejun 风格建议: https://lore.kernel.org/all/07a90f0f36c010fffb626a80b6275772@kernel.org/

---
id: sched-20261124-023
date: '2026-11-24'
subject: "sched_ext: reject oversized exit_dump_len"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261124100508.1060692-1-rhkrqnwk98@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261124100508.1060692-1-rhkrqnwk98@gmail.com/"
authors: [Sechang Lim]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261124100508.1060692-1-rhkrqnwk98@gmail.com>"
    date: '2026-11-24'
    summary: "bpf_scx_init_member 对 exit_dump_len > INT_MAX 返回 -E2BIG"
    review_outcome: "Tejun 建议先读入局部变量再检查"
upstream_commit: null
fixes_commit: "07814a9439a3"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: ["按 Tejun 建议改为局部变量 + 花括号风格"]
  next_action: "作者按意见微调后由 Tejun 经 sched_ext 树收取"
contribution_opportunities:
  - kind: testing
    description: "验证 exit_dump_len > INT_MAX 返回 -E2BIG、0 回落默认值且无 kvzalloc 告警"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext]
---
