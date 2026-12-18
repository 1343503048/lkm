---
id: sched-20261201-001
date: '2026-12-01'
subject: 'sched_ext: Fix unbounded format string reads in the bstr kfuncs'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261130075303.1261456-1-arighi@nvidia.com>
lore_url: https://lore.kernel.org/all/20261130171947.1433169-1-arighi@nvidia.com/
authors:
- Andrea Righi
maintainers_involved:
- Tejun Heo
current_version: v3
patch_series:
- version: v1
  msgid: <20261130075303.1261456-1-arighi@nvidia.com>
  date: '2026-11-30'
  summary: 用 bounded fault-safe 快照内核缓冲区修 bstr kfunc 的 format 越界读与 TOCTOU；单补丁
  review_outcome: Tejun 回复后作者决定发 v3 自包含修复；v2 回应 Sashiko 的嵌套调用发现
- version: v2
  msgid: <20261130161913.1379563-1-arighi@nvidia.com>
  date: '2026-11-30'
  summary: 新增 patch 1/2 禁止 tracing 程序调用 scx_bpf_dump_bstr()；patch 2/2 快照 format（SCX_BSTR_FMT_LEN=1024）
  review_outcome: 作者认为 no_tracing 方案不适合 stable，改发 v3
- version: v3
  msgid: <20261130171947.1433169-1-arighi@nvidia.com>
  date: '2026-11-30'
  summary: 去掉 no_tracing 补丁，改为 scx_dump_data.busy 忽略 dumping CPU 上的嵌套 scx_bpf_dump_bstr()
    调用
  review_outcome: Tejun Heo Applied to sched_ext/for-7.4-fixes
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: sched_ext/for-7.4-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 sched_ext/for-7.4-fixes 进入上游树并回合 stable 6.12+
contribution_opportunities:
- kind: testing
  description: 在 6.12+ stable 候选内核 + KASAN 上验证未终止/可写 format 与 tracing 嵌套调用场景
- kind: review
  description: 核对 scx_dump_data.busy 重入保护与 ei->fmt 分配失败路径
- kind: testing
  description: 验证 exit/error/sub_kill 三条 bstr 路径在 ei->fmt 快照下的格式化结果
generated_at: '2026-12-01T23:59:00+08:00'
source_email_count: 6
related_articles: []
tags:
- sched_ext
title: 'sched_ext: Fix unbounded format string reads in the bstr kfuncs'
layout: article
---

## TL;DR
Andrea Righi 的 2 补丁系列修 sched_ext 四个 bstr kfunc（`scx_bpf_exit_bstr()`、`scx_bpf_error_bstr()`、`scx_bpf_dump_bstr()`、`scx_bpf_sub_kill_bstr()`）的格式化字符串越界读与 TOCTOU 问题：verifier 只检查 `fmt` 一字节可读，未终止字符串会让 `bpf_bprintf_prepare()` 的 `strnchr()` 越界扫描 BPF 对象，且可写的 `.data` 中 format 可在 prepare 与 `bstr_printf()` 之间被改写。v2 用「bounded fault-safe 读入私有内核缓冲区快照 + 禁止 tracing 程序调用 `scx_bpf_dump_bstr()`」修复；v3 按 Tejun 意见去掉 no_tracing 补丁，改为在 `scx_bpf_dump_bstr()` 内忽略 dumping CPU 上的嵌套调用，使修复自包含。**Tejun Heo 已将 v3 应用到 `sched_ext/for-7.4-fixes`**。

## 背景与问题
sched_ext 的 bstr kfunc 把 BPF 程序传入的 format 字符串原样交给 `bpf_bprintf_prepare(fmt, UINT_MAX, ...)`。verifier 只验证 `fmt` 指向的内存有 1 字节可读，因此存在两类问题：

1. 未终止的 format 会使 `strnchr()` 扫描越过 BPF 对象边界（甚至进入未映射内存）；若在遇到 NUL 前扫描超过 `INT_MAX` 字节，还会把解析循环的 int 索引溢出。
2. format 通常放在 writable `.data` map 中，BPF 程序可在 `bpf_bprintf_prepare()` 与 `bstr_printf()` 之间修改它，使后者按未经校验的 format 解释已准备好的参数。

该问题由 Masoud Aghasi 报告（链接见参考链接）。补丁标注 `Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")` 与 `Cc: stable@vger.kernel.org # v6.12+`，因为前一版尝试把 format 标注为 `__str` 会双向破坏兼容性（`common.bpf.h` 把 format 放在 writable `.data`）。

此外，`scx_bpf_dump_bstr()` 位于 `scx_kfunc_ids_any`，tracing 程序也能调用。它只对 `ops.dump()`、`ops.dump_cpu()`、`ops.dump_task()` 有意义，从其它 CPU 调用只会中止调度器；而且在 dumping CPU 上，tracing 程序可在一次 `scx_bpf_dump_bstr()` 调用中途（例如 attached 到格式化过程中调用的函数）运行并破坏共享的 `scx_dump_data` 缓冲区，污染外层 dump 输出。

## 技术方案
**最终 v3 方案（单补丁，基于 v2 的 patch 2 修改）**：

- 新增 `scx_snapshot_fmt(char *dst, size_t size, const char *fmt)`：用 `strncpy_from_kernel_nofault()` 做 bounded、fault-safe 拷贝；返回 `< 0` 报错，返回 `== size`（截断或 NUL 恰在最后一字节）返回 `-E2BIG`。`SCX_BSTR_FMT_LEN = 1024`，format 长度（含 NUL）≥ 1024 即拒绝；由于 exit message 本身已限制在 `SCX_EXIT_MSG_LEN`（同为 1024），不影响现实 format。
- `__bstr_format()` 先用快照填 `fmt_buf`，之后 `bpf_bprintf_prepare(fmt_buf, SCX_BSTR_FMT_LEN, ...)` 与 `bstr_printf(line_buf, line_size, fmt_buf, ...)` 都只用快照，不再触碰 BPF 提供的原指针。
- 快照缓冲区不能放栈上（这些 kfunc 可在 NMI 上下文运行），因此复用已有的单用户缓冲区：exit 路径在 `struct scx_exit_info` 新增 `char *fmt`（`alloc_exit_info()` 中 `kzalloc(SCX_BSTR_FMT_LEN)`，`free_exit_info()` 中 `kfree()`）；dump 路径在 `struct scx_bstr_buf` 新增 `char fmt[SCX_BSTR_FMT_LEN]`（由 `scx_dump_lock` 串行化）。
- v3 在 `struct scx_dump_data` 新增 `bool busy`：`scx_bpf_dump_bstr()` 入口检查 `READ_ONCE(dd->busy)`，已置位则直接返回并忽略 nested 调用（用 `barrier()` 与 `WRITE_ONCE` 保护），避免 tracing 程序在 dumping CPU 上重入覆盖外层调用的 format 快照。
- kfunc 原型与 BPF 侧 wrapper 均未变，旧内核上新建的 BPF 调度器与旧 BPF 调度器在新内核上都能继续工作。
- 作者说明：bounded read 最多可能读出 BPF 对象之后 `SCX_BSTR_FMT_LEN` 字节，但加载 struct_ops 需要 `CAP_PERFMON`，该权限本已能通过 `bpf_probe_read_kernel_str()` 读取任意内核内存，因此不视为额外风险。

**v2 曾包含、v3 被放弃的方案**：v2 patch 1/2 把 `scx_bpf_dump_bstr()` 加入 `scx_kfunc_ids_no_tracing`（`Fixes: 07814a9439a3 ("sched_ext: Print debug dump after an error exit")`），在 load 时拒绝 tracing 程序调用。v3 按 Tejun 意见放弃该补丁，改用 `dd->busy` 运行时忽略嵌套调用，使修复自包含、便于 stable 回退。

## 版本演进与当前进展
*current_version: v3（2026-11-30，`<20261130171947.1433169-1-arighi@nvidia.com>`）*。

- **v1**（2026-11-30，`<20261130075303.1261456-1-arighi@nvidia.com>`，单补丁）：以快照内核缓冲区方案修 format 越界读；发送后 Tejun Heo 回复（`<9a62510c0dd0fe29ed5a40e89aa80e83@kernel.org>`，正文未在缓存中获取到），Andrea 随后表示将发 v3 用自包含方式处理嵌套调用。
- **v2**（2026-11-30，`<20261130161913.1379563-1-arighi@nvidia.com>`，2 补丁）：patch 1/2 禁止 tracing 程序调用 `scx_bpf_dump_bstr()`（回应 Sashiko 关于 dumping CPU 上嵌套调用覆盖 format 快照的发现）；patch 2/2 快照缓冲区 + `SCX_BSTR_FMT_LEN`。Andrea 在回 Tejun 的邮件中自评该方案「doesn't help stable」，决定改发 v3。
- **v3**（2026-11-30，`<20261130171947.1433169-1-arighi@nvidia.com>`，单补丁）：按 Tejun 意见 drop no_tracing 补丁，改为 `scx_dump_data.busy` 忽略嵌套 `scx_bpf_dump_bstr()` 调用；保留 `ei->fmt`/`buf->fmt` 快照与 `-E2BIG` 拒绝；系列收为单补丁并保留 `Fixes:` 与 `Cc: stable # v6.12+`。
- **2026-12-01**：Tejun Heo 回复「Applied to sched_ext/for-7.4-fixes.」（`<f169fcfeae8226eab4b4abd2223318bb@kernel.org>`）。
- 同日缓存另见同日同主题的 Masoud Aghasi 补丁讨论（`sched_ext: Fix kernel OOB memory read in scx_bpf_x_bstr kfuncs`，已由 <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-009-sched-ext-fix-kernel-oob-memory-read-in-scx-bpf-x-bstr-kfunc.html">sched-20261129-009</a> 记录），本系列是其替代/收敛后的实现路线。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：对 v1 回复后，Andrea 据此放弃「tracing 阻止」路线并改为自包含的嵌套调用保护；v3 发出后当日直接回复「Applied to sched_ext/for-7.4-fixes.」，未再要求修改。未提出 NAK 或额外技术分歧。
- **Sashiko（AI review）**：v2 cover 注明新增 patch 1/2 是回应 Sashiko 关于嵌套调用覆盖外层 format snapshot 的发现。
- **Andrea Righi（作者）**：认可 Tejun 关于 stable 兼容性的反馈，主动收窄为单补丁方案（v3）。
- 讨论焦点/未决点：v3 选择「忽略 dumping CPU 上的嵌套调用」而不是「在 load 时禁止 tracing 程序」，属于有意的折中，换取修复自包含与 stable 可回退；作者已说明剩余 bounded read 依赖 `CAP_PERFMON` 前提。无反对意见。

## 合入评估
*likelihood=merged*。*status=merged_tip*，*merged_branch=sched_ext/for-7.4-fixes*。系列已由 sched_ext 维护者 Tejun Heo 收取，3 个补丁收敛为单补丁并带 `Fixes:` 与 `Cc: stable # v6.12+`。*blocking_issues*：无（后续仅剩 stable 树回合与是否再次基于其它分支重排）。*next_action*：等待 sched_ext/for-7.4-fixes 进入上游树以及 stable 6.12+ 回合。

## 效果评估
属安全/正确性修复，无性能数据。作者给出问题根因分析（`strnchr()` 越界与 writable format 的 TOCTOU）以及「`Fixes: f0e1a0643a59`、影响 v6.12+ stable」的范围判断；邮件中未附 KASAN splat 或复现日志。v2/v3 均为代码级评审与 Sashiko 静态发现，暂无实测数据。

## 我可以参与的点
- **testing**：在 `CONFIG_SCHED_EXT` + KASAN 的 6.12+ stable 候选内核上验证修复后未终止 format、可写 format 的用例不再触发越界或参数错解释，并观察 `scx_bpf_dump_bstr()` 从 tracing 程序嵌套调用时的行为。
- **review**：核对 v3 中 `dd->busy` 的可见性/重入语义（NMI 与 tracing 上下文下 `READ_ONCE`/`barrier`/`WRITE_ONCE` 是否充分），以及 `ei->fmt` 分配失败路径与 `scx_bstr_buf` 大小增加的影响。
- **testing**：验证 `scx_bpf_exit_bstr()`、`scx_bpf_error_bstr()`、`scx_bpf_sub_kill_bstr()` 三个非 dump 路径在 `ei->fmt` 快照下的格式化结果与错误消息。

## 参考链接
- v3 补丁: https://lore.kernel.org/all/20261130171947.1433169-1-arighi@nvidia.com/
- v2 patchset: https://lore.kernel.org/all/20261130161913.1379563-1-arighi@nvidia.com/
- v2 patch 1/2（禁止 tracing 调用）: https://lore.kernel.org/all/20261130161913.1379563-2-arighi@nvidia.com/
- v2 patch 2/2: https://lore.kernel.org/all/20261130161913.1379563-3-arighi@nvidia.com/
- v1: https://lore.kernel.org/all/20261130075303.1261456-1-arighi@nvidia.com/
- 原始报告（Masoud Aghasi）: https://lore.kernel.org/all/20261130054957.570822-1-maghasi@disroot.org/
- Andrea 回复 Tejun: https://lore.kernel.org/all/aw2kHAG_cG8uZq4P@gpd4/
- Tejun 合入通知: https://lore.kernel.org/all/f169fcfeae8226eab4b4abd2223318bb@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
