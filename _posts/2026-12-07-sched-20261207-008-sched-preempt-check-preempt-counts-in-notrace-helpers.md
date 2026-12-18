---
id: sched-20261207-008
date: '2026-12-07'
subject: 'sched/preempt: Check preempt counts in notrace helpers'
subsystem: sched
type: fix
status: merged_tip
severity: low
thread_root_msgid: <cover.1795631277.git.kmehltretter@gmail.com>
lore_url: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
authors:
- Karl Mehltretter
- Hongyan Xia
maintainers_involved:
- Peter Zijlstra
- Steven Rostedt
- Catalin Marinas
current_version: v2
patch_series:
- version: v1
  msgid: <cover.1794814699.git.kmehltretter@gmail.com>
  date: '2026-11-22'
  summary: 3 补丁：notrace preempt-count 增加 checked helper，并处理 branch profiling 与 noinstr
    的冲突
  review_outcome: Steven 建议 Branch Profiling 依赖 !DEBUG_PREEMPT；Hongyan 指出措辞/未用宏问题与
    unlikely_notrace 不适用 PROFILE_ALL_BRANCHES
- version: v2
  msgid: <cover.1795631277.git.kmehltretter@gmail.com>
  date: '2026-11-26'
  summary: 3 补丁：arm64 raw 更新/检查 always-inline；notrace helper 增加计数检查、Branch Profiling
    Kconfig 依赖 !DEBUG_PREEMPT、删未用宏
  review_outcome: Hongyan Xia Reviewed-by（保留 Kconfig 意见）；12-07 tip-bot 合入 tip/sched/core（3100839ff10e
    等三枚），Catalin Marinas Acked-by
upstream_commit: 3100839ff10eb9e50296c110c284930650ddd951
fixes_commit: '396244692232'
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core 合并窗口进入主线；继续关注 branch profiling 用户对 Kconfig !DEBUG_PREEMPT
    依赖的反馈
contribution_opportunities:
- kind: testing
  description: arm64/x86 上以 PROFILE_ALL_BRANCHES/DEBUG_PREEMPT 与 !CONFIG_PREEMPTION
    构建并跑调度压力测试
- kind: review
  description: 核对 out-of-line helper 的 noinstr/导出与 DEBUG_PREEMPT=n 时 raw 回退开销
- kind: discussion
  description: 跟踪 tracing/branch profiling 用户对 Kconfig 依赖调整的反馈
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261125-002
- sched-20261125-003
- sched-20261126-020
- sched-20261127-013
tags:
- preempt
- arm64
title: 'sched/preempt: Check preempt counts in notrace helpers'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a>：Karl Mehltretter 的 RFC v2 大系列（13 补丁）第 03/13 补丁尝试把 preempt-count 的「簿记」与「底层 raw 更新」拆开，以便通过 `CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 等条件在需要的配置上单独维护计数语义；Steven Rostedt 当日评审建议改成在不需要时提供空 stub（`irqentry_hardirq_cookie` 与两个 inline helper 在 `!CONFIG_DEBUG_PREEMPT || CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 下返回常量）。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>：Karl 的 3 补丁系列之 3/3 在 notrace preempt-count helper 上增加计数检查并大范围排除 `kernel/sched/core.c` 的 branch profiling；Steven 建议让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`；Hongyan Xia 认为 `!CONFIG_PREEMPTION` 分支 hunk 不必要、排除范围过大，建议在 `DEBUG_LOCKS_WARN_ON()` 用 `unlikely_notrace()`，其余 LGTM。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-020-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261126-020</a>：**v2 发出（3 补丁）**——1/3 `arm64: Always inline raw preempt count updates`（Hongyan Xia）、2/3 `arm64: Always inline preempt count and reschedule checks`（Karl）、3/3 `sched/preempt: Check preempt counts in notrace helpers`（Karl，按 Steven 建议让 Branch Profiling Kconfig choice 依赖 `!DEBUG_PREEMPT`，删未用 `__preempt_count_inc/dec` 宏，按 Hongyan 意见收缩 core.c 改动）；Hongyan 给 `Reviewed-by`（对 Kconfig 处理保留意见）；Peter Zijlstra「A quick reading doesn't show anything weird」，但要等 arm64 维护者 ACK 才收取。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-013-sched-preempt-check-notrace-preempt-count-updates.html">sched-20261127-013</a>：v2 系列继续推进（3 补丁，4 文件 +59/−15），补丁正文细节仍未入当日缓存；Peter 重复表示初读无异常但需等 arm64 ACK，Hongyan 的 R-b 保留对 Kconfig 的意见。
- sched-20261207（今天）：**3 个补丁已由 tip-bot2 全部合入 `tip/sched/core`**——`arm64: Always inline raw preempt count updates`（`3bfe76d718d5`，Hongyan Xia，`Fixes: 396244692232`）、`arm64: Always inline preempt count and reschedule checks`（`e73f22eeede4`，Karl Mehltretter）、`sched/preempt: Check preempt counts in notrace helpers`（`3100839ff10e`，Karl Mehltretter）；三枚均带 Hongyan Xia `Reviewed-by`，两枚 arm64 补丁还带 **Catalin Marinas `Acked-by`**（此前阻塞的 arm64 ACK 已获得），Committer Peter Zijlstra / CommitterDate 2026-12-07 11:00:41 +01:00。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a> / <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-020-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261126-020</a> / <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-013-sched-preempt-check-notrace-preempt-count-updates.html">sched-20261127-013</a>）CONFIG_DEBUG_PREEMPT 下，notrace 的抢占宏（`preempt_disable_notrace()`、`preempt_enable_notrace()`、`preempt_enable_no_resched_notrace()`）使用 raw 计数更新，绕过了普通操作（`preempt_count_add()/sub()`）的 underflow 与近溢出检查。补丁为它们增加 checked noinstr helper，并让验证逻辑与 `preempt_count_add()/sub()` 共享。

难点在 `DEBUG_LOCKS_WARN_ON()`：它先求值条件再进入 instrumentation region，branch profiling 会因此在 noinstr 文本里调用 `ftrace_likely_update()`。v1 通过在 `kernel/sched/Makefile` 中覆盖 CFLAGS 绕过，评审认为不优雅；同时 arm64 侧的 raw preempt-count 更新与检查若以普通 `inline` 编译，编译器可生成 out-of-line copy 落入可插桩的普通文本，破坏 noinstr 调用者留在自身 section 的前提。

## 技术方案

（承接 v2，最终合入的 3 个提交）

- **`arm64: Always inline raw preempt count updates`**（Hongyan Xia；`arch/arm64/include/asm/preempt.h`，+2/−2）：把 `__preempt_count_add()` 与 `__preempt_count_sub()` 从 `static inline` 改为 `static __always_inline`，使 noinstr 调用者中的 raw 更新留在 callers section；`Fixes: 396244692232 ("arm64: preempt: Provide our own implementation of asm/preempt.h")`。Karl 拆分 arm64 部分并重写 changelog。
- **`arm64: Always inline preempt count and reschedule checks`**（Karl Mehltretter；同一头文件，+3/−3）：把 `preempt_count()`、`should_resched()` 与 `__preempt_count_dec_and_test()` 改为 `__always_inline`，因为后续 patch 的 checked notrace helper 会调用 `preempt_count()`，而 `preempt_enable_notrace()` 会调用 `should_resched()`（开 DEBUG_PREEMPT）或 `__preempt_count_dec_and_test()`（关闭时）。
- **`sched/preempt: Check preempt counts in notrace helpers`**（Karl Mehltretter；`include/linux/preempt.h` +23/−6、`kernel/sched/core.c` +40/−4、`kernel/trace/Kconfig` +1/−1）：
  - 为 notrace preemption-count 更新新增 checked noinstr helper，并用于 `preempt_disable_notrace()`、`preempt_enable_notrace()`、`preempt_enable_no_resched_notrace()`；
  - 为模块调用者导出 out-of-line helper，`CONFIG_DEBUG_PREEMPT` 关闭时保留 raw 更新；
  - 删除不再使用的 `__preempt_count_inc()` 与 `__preempt_count_dec()` 宏；
  - 与 `preempt_count_add()/sub()` 共享验证，保持其抢占延迟 tracing 与顺序不变；
  - 按 Steven Rostedt 建议，让 Branch Profiling 的 Kconfig choice 依赖 `!DEBUG_PREEMPT`，覆盖 `PROFILE_ANNOTATED_BRANCHES` 与 `PROFILE_ALL_BRANCHES`，不改变非 debug 配置。
  - `Suggested-by: Peter Zijlstra`，`Reviewed-by: Hongyan Xia`。

## 版本演进与当前进展

*current_version: v2（2026-11-26，`<cover.1795631277.git.kmehltretter@gmail.com>`，3 补丁；最终合入提交 AuthorDate 2026-11-26 03:30:52–54 +01:00）*。

- v1（2026-11-16）：3/3 单补丁尝试（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>），收到 Steven/Hongyan 要求修改的意见；同期 RFC 13 补丁系列（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a>）03/13 收到 Steven 的 stub 建议。
- v2（2026-11-26）：合并为 3 补丁（Hongyan 的 arm64 raw 更新 always-inline + Karl 的 arm64 检查 always-inline + notrace 计数检查），Hongyan 给 `Reviewed-by`，Peter 初读无异常但明确等 arm64 ACK。
- **2026-12-07（今天）**：tip-bot2 确认三枚全部合入 `tip/sched/core`：`3bfe76d718d5f6a97748d8a8a39bf319f26150fd`、`e73f22eede4ea0492d09e03705a4df0e9f70585c`、`3100839ff10eb9e50296c110c284930650ddd951`（Committer Peter Zijlstra，CommitterDate 2026-12-07 11:00:41 +01:00）。两枚 arm64 补丁获得 **Catalin Marinas `Acked-by`**，此前唯一阻塞点解除。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v2 时表示「A quick reading doesn't show anything weird; I'll sit on them a while -- at the very least until I get an ACK from an ARM64 person ;-)」；本日以 committer/Signed-off-by 身份将 3 个提交合入 `tip/sched/core`，并在 3/3 记录 `Suggested-by`。
- **Catalin Marinas（arm64 维护者）**：对两枚 arm64 补丁给出 `Acked-by`，解决了此前等待 arm64 ACK 的阻塞点。
- **Steven Rostedt（tracing 维护者，前轮评审）**：建议让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`，避免 branch profiling 在 noinstr 文本调用 `ftrace_likely_update()`；v2 已按此落实 Kconfig choice 依赖。
- **Hongyan Xia（reviewer/合作者）**：v2 给 `Reviewed-by`，同时保留对 Kconfig 处理方式的个人意见（不活跃使用 branch profiling，乐见他人意见优先）；其 arm64 raw preempt-count always-inline 补丁成为 1/3。
- 无 NAK；此前未决的 arm64 ACK 与 Kconfig 方向均已落地/接受。

## 合入评估

*likelihood=merged*。3 个提交已由 tip-bot2 合入 `tip/sched/core`（`merged_branch=tip/sched/core`，主提交 `3100839ff10eb9e50296c110c284930650ddd951`，另两枚 arm64 提交 `3bfe76d718d5f6a97748d8a8a39bf319f26150fd`、`e73f22eede4ea0492d09e03705a4df0e9f70585c`），带 `Reviewed-by: Hongyan Xia`、`Acked-by: Catalin Marinas` 与 Peter Zijlstra Signed-off-by。*blocking_issues*：无。*next_action*：随 `sched/core` 合并窗口进入主线；可继续观察 branch profiling 用户对 Kconfig `!DEBUG_PREEMPT` 依赖的反馈。

## 效果评估

暂无性能数据；属正确性/调试覆盖增强与 noinstr 安全性修复。此前作者给出的测试结论：在 Clang 22.1.8 下 x86-64/arm64/arm 各配置（两种 branch-profiling 模式、DEBUG_PREEMPT 与非 debug、`!CONFIG_PREEMPTION` 且 `PREEMPT_COUNT=y`、allmodconfig/allyesconfig/defconfig+debug）编译与构建通过；arm64 反汇编确认 helper 位于 `.noinstr.text`。最终合入提交未新增量化数据。

## 我可以参与的点

- **testing**：在 arm64/x86 上开启 `PROFILE_ALL_BRANCHES` / `PROFILE_ANNOTATED_BRANCHES` + `DEBUG_PREEMPT` 与 `!CONFIG_PREEMPTION` 配置构建并跑调度压力测试，验证 noinstr 文本不出现 `ftrace_likely_update()`、preempt count 检查不误报。
- **review**：核对 3/3 中 out-of-line helper 的导出与 noinstr 属性、`CONFIG_DEBUG_PREEMPT=n` 时 raw 回退路径无额外开销，以及 Kconfig choice 依赖覆盖两个 branch profiling 选项。
- **discussion**：跟踪 tracing/branch profiling 用户对新 Kconfig 依赖的接受度（Hongyan 仍保留个人意见），如有反馈可补充文档或配置说明。

## 参考链接

- v2 cover: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
- tip-bot2 arm64 raw preempt count updates（今天）: https://lore.kernel.org/all/179663846342.2286038.18366593633086651551.tip-bot2@tip-bot2/
- tip-bot2 arm64 preempt count/reschedule checks（今天）: https://lore.kernel.org/all/179663846171.2286038.1737092541852150141.tip-bot2@tip-bot2/
- tip-bot2 sched/preempt notrace helpers（今天）: https://lore.kernel.org/all/179663846008.2286038.10073111560203084688.tip-bot2@tip-bot2/
- tip Gitweb（主提交）: https://git.kernel.org/tip/3100839ff10eb9e50296c110c284930650ddd951
- stable backport: 未获取到
