---
id: sched-20261126-020
date: '2026-11-26'
subject: 'sched/preempt: Check preempt counts in notrace helpers'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <cover.1794814699.git.kmehltretter@gmail.com>
lore_url: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
authors:
- Karl Mehltretter
maintainers_involved: []
current_version: v2
patch_series:
- version: v1
  msgid: <cover.1794814699.git.kmehltretter@gmail.com>
  date: '2026-11-22'
  summary: 3 补丁：notrace preempt-count 增加 checked helper，并处理 branch profiling 与 noinstr
    的冲突
  review_outcome: Steven 建议 Branch Profiling 依赖 !DEBUG_PREEMPT；Hongyan 指出措辞/未用宏问题与
    unlikely_notrace() 不适用 PROFILE_ALL_BRANCHES
- version: v2
  msgid: <cover.1795631277.git.kmehltretter@gmail.com>
  date: '2026-11-26'
  summary: 1/2 加 Reviewed-by；3/3 改用 Branch Profiling Kconfig !DEBUG_PREEMPT 依赖、删未用宏、改写
    changelog
  review_outcome: Hongyan Xia 给 Reviewed-by（保留对 Kconfig 处理的意见）；其余 LGTM
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Steven Rostedt 对 Branch Profiling !DEBUG_PREEMPT 依赖的最终确认
  - 缺 sched/tracing 维护者 review
  - Kconfig 方式仍有人保留意见
  next_action: 维护者评审 v2 并确认 Kconfig 方案；作者按反馈发 v3
contribution_opportunities:
- kind: review
  description: 审阅 3/3 out-of-line helper 的 noinstr 属性与模块导出，及 DEBUG_PREEMPT=n 时 raw
    回退路径
- kind: testing
  description: 在 arm64/x86 上以 PROFILE_ALL_BRANCHES + DEBUG_PREEMPT 构建并跑启动/压力测试
- kind: discussion
  description: 就 Branch Profiling 依赖方案与局部替代（DEBUG_LOCKS_WARN_ON 标注）给出意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 4
related_articles:
- sched-20261125-003
tags:
- preempt
- sched_debug
title: 'sched/preempt: Check preempt counts in notrace helpers'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>：Karl Mehltretter 的 3 补丁系列之 3/3 在 notrace 的 preempt-count helper 上增加计数检查，并在 branch profiling/插桩上做了大幅排除；当日两位评审——Steven Rostedt 认为 branch profiling 面向生产代码而非 debug 代码，建议让 `BRANCH_PROFILING` 直接依赖 `!DEBUG_PREEMPT`；Hongyan Xia 认为 `!CONFIG_PREEMPTION` 分支的 hunk 不必要、整份 core.c 的排除范围过大，建议在 `DEBUG_LOCKS_WARN_ON()` 里改用 `unlikely_notrace()`，其余 LGTM。
- sched-20261126（今天）：**v2 发出（3 补丁）并收敛评审意见**——1、2 补丁代码不变（只加 Hongyan Xia 的 `Reviewed-by`，其内容为 arm64 raw preempt-count 与 reschedule helper 改为 `__always_inline` 以匹配 x86/s390/asm-generic，使 noinstr 调用者留在本 section）；3 补丁按 Steven 建议把 Makefile `CFLAGS` 覆盖替换为 Branch Profiling Kconfig choice 依赖 `!DEBUG_PREEMPT`（同时覆盖 `PROFILE_ANNOTATED_BRANCHES` 与 `PROFILE_ALL_BRANCHES`），按 Hongyan 建议删除未使用的 `__preempt_count_inc()`/`__preempt_count_dec()` 宏并改写 changelog 措辞。评审：Hongyan Xia 给出 `Reviewed-by`，仅保留对 Kconfig 处理方式的个人保留意见（「not an active user of branch profiling, so opinion from others should take precedence」）；其余 LGTM。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>）CONFIG_DEBUG_PREEMPT 下，notrace 的抢占宏（`preempt_disable_notrace()`、`preempt_enable_notrace()`、`preempt_enable_no_resched_notrace()`）使用 raw 计数更新，绕过了普通操作（`preempt_count_add()/sub()`）的 underflow 与近溢出检查。补丁为它们增加 checked noinstr helper，并让验证逻辑与 `preempt_count_add()/sub()` 共享。难点在于：`DEBUG_LOCKS_WARN_ON()` 先求值条件再进入 instrumentation region，branch profiling 会因此在 noinstr 文本里调用 `ftrace_likely_update()`——v1 通过替换 `kernel/sched/Makefile` 中的 CFLAGS 覆盖来绕过，评审认为方式不优雅。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>，v2 共 3 补丁；基于 Linus 树 commit `4dce97c6c265`，after v7.4-rc4）：

- **1/3、2/3**：代码不变——把 arm64 的 raw preempt-count 与 reschedule helper 标为 `__always_inline`（与 x86、s390、asm-generic 一致），使 noinstr 调用者留在自己的 section；1/3 源自 Hongyan Xia 的 entry RFC；两枚均加 `Reviewed-by: Hongyan Xia`。
- **3/3 `sched/preempt: Check preempt counts in notrace helpers`**（`Suggested-by: Peter Zijlstra`）：
  - 为 notrace preempt-count 更新新增 checked noinstr helper，并用于 `preempt_disable_notrace()`、`preempt_enable_notrace()`、`preempt_enable_no_resched_notrace()`；为模块调用者导出 out-of-line helper；`CONFIG_DEBUG_PREEMPT` 关闭时保留 raw 更新；
  - 删除不再使用的 `__preempt_count_inc()` 与 `__preempt_count_dec()` 宏；
  - 与 `preempt_count_add()/sub()` 共享验证，保持它们的抢占延迟 tracing 与顺序不变；
  - 针对 branch profiling：`DEBUG_LOCKS_WARN_ON()` 先求值条件再进入 instrumentation region，branch profiling 会从 noinstr 文本调用 `ftrace_likely_update()`；按 Steven Rostedt 建议，让 Branch Profiling 的 Kconfig choice 依赖 `!DEBUG_PREEMPT`（覆盖 `PROFILE_ANNOTATED_BRANCHES` 与 `PROFILE_ALL_BRANCHES`，不改变非 debug 配置）。
- Testing（作者自述）：x86-64/arm64/arm 上用 Clang 22.1.8 验证两种 branch-profiling 模式、DEBUG_PREEMPT 与非 debug 配置、`!CONFIG_PREEMPTION` 且 `PREEMPT_COUNT=y`，以及 allmodconfig、allyesconfig、defconfig+debug.config；arm64 v2 运行时测试（Clang 22.1.8、W=1、PREEMPT、DEBUG_PREEMPT、PROVE_LOCKING、FTRACE、PREEMPT_TRACER）全量 Image 与外部模块构建通过，`.noinstr.text` 反汇编确认 helper 位于正确 section。

作者说明该系列可独立使用，也为后续 IRQ-entry 工作提供 checked count 更新；不改变 IRQ entry、trace-recursion 生命周期或 `TRACE_CTX_TRANSITION`。

## 版本演进与当前进展

*current_version: v2（2026-11-26，`<cover.1795631277.git.kmehltretter@gmail.com>`，3 补丁）*。

- v1（2026-11-25，3 补丁）：`sched-20261125-003` 收到 Steven/Hongyan 评审。
- 11-26 03:23：作者回复 Hongyan 的 nit——会把描述改为「underflow and near-overflow checks」、去掉两个未用宏，并说明 `unlikely_notrace()` 不能解决 `PROFILE_ALL_BRANCHES`（它直接对 if 语句插桩），将按 Steven 建议让 Branch Profiling 依赖 `!DEBUG_PREEMPT`。
- 11-26 10:30：v2 发出（1、2 补丁加 `Reviewed-by: Hongyan Xia`；3 补丁按上述落实）。
- 11-26 10:55：Hongyan Xia 回 `Reviewed-by`（对 Kconfig 处理保留意见，但不影响其余 LGTM）。

## Maintainer 意见与讨论焦点

- **Hongyan Xia（reviewer）**：v2 给出 `Reviewed-by: Hongyan Xia <hongyan.xia@transsion.com>`；唯一保留意见是对 Kconfig 处理方式「still not a fan of the Kconfig handling」，但自认不是 branch profiling 的活跃用户、乐见他人意见优先；其余 LGTM。作者此前已采纳其两条 nit（措辞、删未用宏）。
- **Steven Rostedt（tracing 维护者，前一日意见）**：建议让 `BRANCH_PROFILING` 依赖 `!DEBUG_PREEMPT`；作者在 v2 中按此实现了 Kconfig choice 依赖。
- **Peter Zijlstra**：补丁系列源于其 2026-10-29 的建议（`Suggested-by`/`Link`）；今日未新表态。
- 无 NAK；剩余关注点是 Kconfig 依赖对 tracing/branch profiling 用户的影响（尤其 Steven 是否接受该写法），以及需 tracing/sched 维护者 review。

## 合入评估

*likelihood=medium*。v2 已收敛所有已知评审意见并获 Hongyan Xia `Reviewed-by`，作者给出较完整的编译/运行测试；但 Steven 尚未对最终 Kconfig 写法表态（Hongyan 亦保留意见），且 3/3 触及 noinstr 与 `preempt.h` 核心宏，需要 tracing/sched 维护者 review。

*blocking_issues*：① Steven Rostedt 对 Branch Profiling `!DEBUG_PREEMPT` 依赖的最终确认；② 缺 sched/tracing 维护者 review；③ Kconfig 方式仍有人保留（Hongyan）。

*next_action*：维护者（Peter/Steven）评审 v2 并确认 Kconfig 方案；作者按反馈发 v3。

## 效果评估

- 无性能数据；为正确性/调试覆盖增强。作者测试结论：Clang 22.1.8 下 x86-64/arm64/arm 各配置（两种 branch-profiling 模式、DEBUG_PREEMPT、`!CONFIG_PREEMPTION` 且 `PREEMPT_COUNT=y`、allmodconfig/allyesconfig/defconfig+debug）编译与构建均通过；arm64 `.noinstr.text` 反汇编确认 helper 落位正确。

## 我可以参与的点

- **review**：审阅 3/3 中 `preempt_count_add_notrace()` 等 out-of-line helper 的 noinstr 属性与模块导出是否正确（以及 `CONFIG_DEBUG_PREEMPT=n` 时 raw 回退路径无额外开销）。
- **testing**：在 arm64/x86 上开启 `PROFILE_ALL_BRANCHES` + `DEBUG_PREEMPT` 构建并跑启动/压力测试，确认 Branch Profiling 依赖调整无副作用。
- **discussion**：就 Branch Profiling 选择 `!DEBUG_PREEMPT` 依赖 vs 其它替代（如更局部地标记 `DEBUG_LOCKS_WARN_ON()`）给出意见，呼应 Hongyan 的保留意见。

## 参考链接

- v2 cover: https://lore.kernel.org/all/cover.1795631277.git.kmehltretter@gmail.com/
- v2 3/3: https://lore.kernel.org/all/87f882f6c8a66a3d293b6ec00612fd5f25cb2edd.1795631277.git.kmehltretter@gmail.com/
- 作者回复 Hongyan（早期）: https://lore.kernel.org/all/awcwI1imHpWk8QFE@gmail.com/
- Hongyan 的 Reviewed-by: https://lore.kernel.org/all/8765db46-0240-43f9-aa29-15417beee708@transsion.com/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-003-sched-preempt-check-preempt-counts-in-notrace-helpers.html">sched-20261125-003</a>
