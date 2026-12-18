---
id: sched-20261127-013
date: '2026-11-27'
subject: 'sched/preempt: Check notrace preempt-count updates'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <cover.1795631277.git.kmehltretter@gmail.com>
lore_url: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
authors:
- Karl Mehltretter
- Hongyan Xia
maintainers_involved:
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: <446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com>
  date: '2026-11-16'
  summary: 3/3 在 notrace preempt-count helper 中检查计数，并大范围排除 core.c 的 branch profiling
  review_outcome: Steven 建议 BRANCH_PROFILING 依赖 !DEBUG_PREEMPT；Hongyan 建议缩小排除范围改 unlikely_notrace
- version: v2
  msgid: <cover.1795631277.git.kmehltretter@gmail.com>
  date: '2026-11-26'
  summary: 合并为 3 补丁：arm64 raw preempt count/检查 always-inline（Hongyan + Karl）与 notrace
    helper 计数检查
  review_outcome: Peter 初步阅读无异常，需等 arm64 维护者 ACK
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需 arm64 维护者 ACK
  - 需确认 Steven 对 Kconfig 依赖/ stub 路线的认可
  - 补丁正文不在当日缓存
  next_action: 等待 arm64 ACK 与 Steven 确认，必要时发 v3
contribution_opportunities:
- kind: testing
  description: DEBUG_PREEMPT + BRANCH_PROFILING 及 !CONFIG_PREEMPTION 配置编译并跑调度压力测试
- kind: review
  description: 核对 Kconfig 改动与 stub 结构、arm64 always-inline 语义
- kind: discussion
  description: 推动 arm64 维护者 ACK 并澄清与 RFC 13 补丁系列重叠
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261125-002
- sched-20261125-003
tags:
- preempt
- arm64
title: 'sched/preempt: Check notrace preempt-count updates'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>：Karl Mehltretter 的 3 补丁系列之 3/3 在 notrace 的 preempt-count helper 路径上增加计数检查，并（从评审意见可推断）在 branch profiling/追踪插桩上做了较大范围的排除；当日收到两位评审：Steven Rostedt 认为 branch profiling 面向生产代码而非 debug 代码，建议干脆让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`，Hongyan Xia 则认为 `!CONFIG_PREEMPTION` 分支的 hunk 不必要、整份 core.c 的排除范围过大，建议在 `DEBUG_LOCKS_WARN_ON()` 里改用 `unlikely_notrace()`，其余 LGTM。补丁处于评审中，需要按意见重做。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a>：Karl Mehltretter 的 RFC v2 大系列（13 补丁）第 03/13 补丁尝试把 preempt-count 的「簿记」与「底层 raw 更新」拆开，以便通过 `CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 等条件在需要的配置上单独维护计数语义；Steven Rostedt 当日评审建议改成在不需要时提供空 stub（`irqentry_hardirq_cookie` 与两个 inline helper 在 `!CONFIG_DEBUG_PREEMPT || CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 下返回常量），认为这样更易维护。属 RFC 阶段的方向性评审，尚无正式版本收敛。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-013-sched-preempt-check-notrace-preempt-count-updates.html">sched-20261127-013</a>（今天）：**Karl Mehltretter 发出 `[PATCH v2 0/3] sched/preempt: Check notrace preempt-count updates`**——把两个相关方向合并为一个 3 补丁系列：Hongyan Xia 1 枚（`arm64: Always inline raw preempt count updates`）+ Karl 2 枚（`arm64: Always inline preempt count and reschedule checks`、`sched/preempt: Check preempt counts in notrace helpers`），共 4 文件 +59/-15。Peter Zijlstra 回复：「A quick reading doesn't show anything weird; I'll sit on them a while -- at the very least until I get an ACK from an ARM64 person ;-)」——初步阅读无问题，但会压一段时间，至少要等 arm64 维护者 ACK。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a> / <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>）两个相关方向最终合并为同一 v2 系列：

1. **preempt-count 检查**：原 v1 3/3 试图检查 notrace helper 中的 preempt count（并引入新宏替换 `__preempt_count_{inc/dec}()` 的旧用法），同时为避免 branch profiling 对 core 路径插桩造成影响/递归，对整个 `kernel/sched/core.c` 做了大幅分支剖析排除。Steven Rostedt 指出 branch profiling 的统计目标是生产代码，而 `DEBUG_PREEMPT` 下的 debug 路径并不需要统计，因此补丁出现这类组合问题是设计上的错配。
2. **preempt-count 簿记拆分**：RFC v2 03/13 在 `CONFIG_DEBUG_PREEMPT` 且硬件/架构不提供独立 reschedule bits（`!CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS`）时，需要通过 `irqentry_hardirq_cookie` 记录计数是否已 apply，并用 `irqentry_hardirq_count_valid()` 检查 `preempt_count >= 0`（此时 `preempt_count()` 不含共享的 reschedule bit，负值表示既有 underflow）；否则这些检查是多余的。

前者需要缩小对 core.c 的大范围排除（Hongyan 建议在 `DEBUG_LOCKS_WARN_ON()` 里用 `unlikely_notrace()`），后者需要按 Steven 建议改成空 stub 结构。今日的 v2 3 补丁系列把两者合并，并补上 arm64 侧的 raw preempt count 更新内联化。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>）v1 的评审意见：Steven 建议让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`，从根源避免冲突；Hongyan 建议精简 `!CONFIG_PREEMPTION` 的冗余 hunk、缩小 core.c 的 branch profiling 排除范围（`unlikely_notrace()` 全局用于 `DEBUG_LOCKS_WARN_ON()`），并用新宏替换已无用户的 `__preempt_count_{inc,dec}()`。

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a>）Steven 对 RFC 03/13 的 stub 建议：

- `CONFIG_DEBUG_PREEMPT && !CONFIG_HAS_SEPARATE_PREEMPT_RESCHED_BITS` 下：`struct irqentry_hardirq_cookie { bool applied; }`；`irqentry_hardirq_count_applied(cookie)` 返回 `cookie.applied`；`irqentry_hardirq_count_valid()` 返回 `preempt_count >= 0`；
- 其他配置下：`struct irqentry_hardirq_cookie {}`；两个 helper 直接返回 `true`。

**今日 v2 系列（3 补丁，4 文件 +59/-15）**：

- **1/3 `arm64: Always inline raw preempt count updates`**（Hongyan Xia）：`arch/arm64/include/asm/preempt.h` 改动，把 raw preempt count 更新强制内联；
- **2/3 `arm64: Always inline preempt count and reschedule checks`**（Karl Mehltretter）：同一 arm64 头文件，把 preempt count 与 reschedule 检查强制内联；
- **3/3 `sched/preempt: Check preempt counts in notrace helpers`**（Karl Mehltretter）：`include/linux/preempt.h`、`kernel/sched/core.c`、`kernel/trace/Kconfig` 改动，在 notrace helper 中检查 preempt count，并调整 `BRANCH_PROFILING` 相关配置依赖（Kconfig +1 行）。

补丁正文未在当日缓存中，具体 hunk 细节未获取到；从 diffstat 可确认 arm64 侧 2 枚 + 通用 preempt/sched/trace 侧 2 枚文件。

## 版本演进与当前进展

*current_version: v2（2026-11-26，`<cover.1795631277.git.kmehltretter@gmail.com>`，3 补丁）*。

- v1（2026-11-16，`<446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com>`）：3/3 单补丁尝试（<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>），收到 Steven/Hongyan 要求修改的意见。
- 同期 RFC v2 13 补丁系列（`<20261028033127.82193-1-kmehltretter@gmail.com>`，<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-002-sched-split-preempt-count-bookkeeping-from-raw-updates.html">sched-20261125-002</a>）03/13 收到 Steven 的 stub 建议。
- v2（今天）：合并为 3 补丁（Hongyan 1 + Karl 2），补上 arm64 强制内联与 notrace helper 计数检查；Peter Zijlstra 初步阅读后表示无异常，但会先压着等 arm64 ACK。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：今日对 v2 系列表示「A quick reading doesn't show anything weird; I'll sit on them a while -- at the very least until I get an ACK from an ARM64 person ;-)」——方向上无异议，但明确需等 arm64 维护者 ACK 才会收取。
- **Steven Rostedt**（历史评审，承接 20261125-003 与 20261125-002）：主张 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`，以及把条件编译组织为 stub；v2 的 Kconfig 改动与重组的 3/3 可视为对该路线的回应，但今日其未再表态。
- **Hongyan Xia**（历史评审）：其 arm64 always-inline 工作现作为 v2 1/3 合并进系列。
- 待确认点：arm64 ACK（Anshuman Khandual/Catalin Marinas 等 arm64 维护者）；Kconfig 依赖调整与 stub 结构是否符合 Steven 预期。

## 合入评估

*likelihood=medium*。v2 已整合此前两位评审方向（arm64 强制内联 + 缩小 core.c 改动 + Kconfig 调整），Peter 初步阅读无异议；但 Peter 明确表示要等 arm64 维护者 ACK，且 v2 内容尚未被 arm64 侧评审。*blocking_issues*：① 需 arm64 维护者 ACK；② 需确认 Steven 对 `BRANCH_PROFILING`/`DEBUG_PREEMPT` 依赖改动的认可；③ 补丁正文不在今日缓存，无法核实细节。*next_action*：等待 arm64 维护者 ACK 与 Steven 确认，作者按反馈迭代（若需要发 v3）。

## 效果评估

暂无性能或正确性量化数据；v1/旧文均未给出测试结果。目标是在 `DEBUG_PREEMPT` 与 branch profiling 共存时 preempt count 检查仍正确、不污染分支统计，并确保 arm64 内联后不引入开销。

## 我可以参与的点

- **testing**：在 `CONFIG_DEBUG_PREEMPT=y` + `CONFIG_BRANCH_PROFILING=y` 及 `!CONFIG_PREEMPTION` 的 arm64（及 x86）配置下编译并跑调度压力测试，验证 preempt count 检查不误报、branch profiling 构建无递归/告警，并对比 always-inline 对 arm64 生成代码的影响。
- **review**：核对 3/3 的 Kconfig 改动是否落实 Steven 的「`BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`」或在不需要时提供 stub；确认 arm64 两枚 always-inline 对 `raw_preempt_count` 更新语义无副作用。
- **discussion**：在 arm64 邮件列表推动维护者 ACK，或协助确认 v2 与此前 RFC 13 补丁系列的重叠范围。

## 参考链接

- v2 系列 cover: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
- 旧文 v1 3/3 补丁: https://lore.kernel.org/all/446e2bd042ce071da52ea80f577fe43c1b3dc031.1794814699.git.kmehltretter@gmail.com/
- Peter Zijlstra 评审: https://lore.kernel.org/all/20261126183453.GM49833@noisy.programming.kicks-ass.net/
- RFC 13 补丁系列 cover: https://lore.kernel.org/all/20261028033127.82193-1-kmehltretter@gmail.com/
