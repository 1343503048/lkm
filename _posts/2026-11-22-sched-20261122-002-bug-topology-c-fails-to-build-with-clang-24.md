---
id: sched-20261122-002
date: '2026-11-22'
subject: '[BUG] topology.c fails to build with clang-24'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261121-lively-delectable-duck-f7c503-mkl@pengutronix.de>
lore_url: https://lore.kernel.org/all/20261121-lively-delectable-duck-f7c503-mkl@pengutronix.de/
authors:
- Marc Kleine-Budde
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: 2b4cfe64dee0
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Nathan Chancellor 的修复（11-15）尚未合入 Linus master，11-21 master 仍复现
  next_action: 跟进 Nathan 修复的合入；clang-24 用户需其落地才能恢复构建
contribution_opportunities:
- kind: testing
  description: 用 clang-24 验证 Nathan 修复消除告警，并排查同类 volatile 未定序访问
generated_at: '2026-11-23T01:00:00+08:00'
source_email_count: 1
related_articles: []
tags:
- topology
title: '[BUG] topology.c fails to build with clang-24'
layout: article
---

## TL;DR

Marc Kleine-Budde 报告：Linus master（c44104f3642d，drm-fixes-2026-11-21）用 Debian 的 clang-24 编译 x86-64 defconfig（LLVM=-24）时，`kernel/sched/topology.c` 的 `sd_init()` 里 `.last_decay_max_lb_cost = jiffies` 触发 `-Werror,-Wunsequenced-volatile` 构建失败。该问题 Nathan Chancellor 已于 11-15 提交过修复（见 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>），但 11-21 的 master 仍未合入该修复，属同一 volatile `jiffies` 未定序访问的再次独立报告。

## 背景与问题

clang-24 改进了对 volatile 变量未定序访问的告警。`sd_init()` 的 designated initializer 里 `.last_balance = jiffies`（topology.c:1998）与 `.last_decay_max_lb_cost = jiffies`（:2008）两处对 volatile `jiffies` 的访问位于同一 initializer list，求值顺序 indeterminately sequenced，构成未定序 side effect（UB）。`CONFIG_WERROR=y` 下直接构建失败。Marc 在 x86-64 defconfig + clang-24（`Debian clang version 24.0.0`）上复现，报错定位到 2008 行 `.last_decay_max_lb_cost = jiffies`。

此问题与此前 Nathan Chancellor 的修复（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>，`Fixes: 2b4cfe64dee0`，Cc: stable）针对同一处代码；Marc 的本次报告说明该修复截至 11-21 尚未出现在 Linus master。

## 技术方案

本邮件为 bug 报告，未附带补丁。既有修复方向（Nathan 的补丁）是把 `.last_balance = jiffies` 与 `.last_decay_max_lb_cost = jiffies` 从 designated initializer 移出，改为 initializer 之后独立赋值，从而在两次 jiffies 访问之间插入序列点，语义不变。

## 版本演进与当前进展

*current_version: null（bug 报告，无版本化补丁）*。当日无修复代码；该构建错误在 11-21 master 上仍存在。

## Maintainer 意见与讨论焦点

当日缓存无维护者回帖。Nathan Chancellor 此前已提交过修复并附 Cc: stable 与 C11 条款论证（见 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>），方向无争议。

## 合入评估

*likelihood=high*。问题明确、已有 trivial 修复在途（Nathan 的补丁），属典型快速合入项。*blocking_issues*：Nathan 的修复尚未合入 Linus master，clang-24 用户持续受影响。*next_action*：跟进 Nathan 修复的合入进度；若迟迟未合，可在原线程提醒或推进。

## 效果评估

无运行时数据；这是构建期告警/错误（`-Wunsequenced-volatile`），在 clang-24 + CONFIG_WERROR=y 下阻断编译。

## 我可以参与的点

- **testing**：用 clang-24 验证 Nathan 的修复（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>）在 x86-64 defconfig 下消除该告警，并排查内核其余 designated initializer 中是否存在同类对 volatile 变量（如 jiffies）的未定序访问。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261121-lively-delectable-duck-f7c503-mkl@pengutronix.de/
- Nathan Chancellor 的既有修复（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>）: https://lore.kernel.org/all/20261114-topology-wunsequenced-v1-1-686a36fe61f5@kernel.org/
