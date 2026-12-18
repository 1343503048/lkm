---
id: sched-20261123-025
date: '2026-11-23'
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
  - Nathan 的 v2 修复尚未被收取或得到反馈
  - clang-24 + CONFIG_WERROR 仍构建失败
  next_action: 维护者收取 v2 修复或给出修改反馈，必要时 ping 原线程
contribution_opportunities:
- kind: testing
  description: 用 clang-24 验证 v2 修复消除告警，并排查同类 volatile 未定序访问
- kind: discussion
  description: 在原线程/维护者渠道 ping 推动收取 v2 或获取反馈
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261115-005
- sched-20261122-002
tags:
- topology
title: '[BUG] topology.c fails to build with clang-24'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-002-bug-topology-c-fails-to-build-with-clang-24.html">sched-20261122-002</a>：Marc Kleine-Budde 报告：Linus master（c44104f3642d，drm-fixes-2026-11-21）用 Debian 的 clang-24 编译 x86-64 defconfig（LLVM=-24）时，`kernel/sched/topology.c` 的 `sd_init()` 里 `.last_decay_max_lb_cost = jiffies` 触发 `-Werror,-Wunsequenced-volatile` 构建失败。该问题 Nathan Chancellor 已于 11-15 提交过修复（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>），但 11-21 的 master 仍未合入该修复，属同一 volatile `jiffies` 未定序访问的再次独立报告。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-025-bug-topology-c-fails-to-build-with-clang-24.html">sched-20261123-025</a>（今天）：**Nathan Chancellor 在该线程回帖**：「I sent https://lore.kernel.org/all/20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org/ for this but I am still waiting for it to be picked up (or told how to make it acceptable if it is truly rejected).」即他已发送 v2 修复（`20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org`），但仍在等待被收取，或等待被告知如何修改（若确实被拒）。问题未闭环，修复在途。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-002-bug-topology-c-fails-to-build-with-clang-24.html">sched-20261122-002</a>）clang-24 改进了对 volatile 变量未定序访问的告警。`sd_init()` 的 designated initializer 里 `.last_balance = jiffies`（topology.c:1998）与 `.last_decay_max_lb_cost = jiffies`（:2008）两处对 volatile `jiffies` 的访问位于同一 initializer list，求值顺序 indeterminately sequenced，构成未定序 side effect（UB）。`CONFIG_WERROR=y` 下直接构建失败。Marc 在 x86-64 defconfig + clang-24（`Debian clang version 24.0.0`）上复现，报错定位到 2008 行 `.last_decay_max_lb_cost = jiffies`。此问题与此前 Nathan Chancellor 的修复（<a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>，`Fixes: 2b4cfe64dee0`，Cc: stable）针对同一处代码；Marc 的本次报告说明该修复截至 11-21 尚未出现在 Linus master。

## 技术方案

本邮件为 bug 报告/跟进，未附带新补丁。既有修复方向（Nathan 的补丁）是把 `.last_balance = jiffies` 与 `.last_decay_max_lb_cost = jiffies` 从 designated initializer 移出，改为 initializer 之后独立赋值，从而在两次 jiffies 访问之间插入序列点，语义不变。今日 Nathan 指出该修复已以 v2 形式提交（msgid `20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org`），等待被收取或得到反馈；补丁正文未在当前邮件缓存中获取到。

## 版本演进与当前进展

*current_version: null（bug 报告；修复由 Nathan Chancellor 在另一线程推进，v2 已发但未在缓存中获取到正文）*。

- **2026-11-15**：Nathan Chancellor 提交 v1 修复（修复要点是把两处 jiffies 赋值移出 designated initializer；`Fixes: 2b4cfe64dee0`，Cc: stable）。
- **2026-11-21**：Marc Kleine-Budde 在 clang-24 + x86-64 defconfig 上再次独立报告构建失败。
- **2026-11-23（今天）**：Nathan 回帖说明已发送 v2（11-16）并仍在等待被收取或被反馈如何修改；无维护者回复。

## Maintainer 意见与讨论焦点

- **Nathan Chancellor（修复作者，ClangBuiltLinux/编译测试长期贡献者）**：确认已发送 v2（`20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org`），但迟迟未被收取，也不确定是否被拒、应如何调整以被接受。
- 当日缓存无 sched 维护者（Peter/Ingo 等）回帖；无 NAK，但存在流程阻塞：修复为何未进 master/未被回复不明。

## 合入评估

*likelihood=high*。问题明确（clang-24 下 UB 告警导致 `CONFIG_WERROR=y` 构建失败）、已有 v2 trivial 修复在途，语义无争议。*blocking_issues*：Nathan 的 v2 修复尚未被收取、也无人反馈是否需改；`CONFIG_WERROR` + clang-24 用户持续受影响。*next_action*：sched 维护者收取 `20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org` 或给出需修改的反馈；若继续无人响应，可在原线程 ping。

## 效果评估

无运行时数据；这是构建期告警/错误（`-Wunsequenced-volatile`），在 clang-24 + CONFIG_WERROR=y 下阻断编译。修复后应恢复该配置构建。无性能数据。

## 我可以参与的点

- **testing**：用 clang-24 验证 Nathan 的 v2 修复在 x86-64 defconfig 下消除 `sd_init()` 的 `-Wunsequenced-volatile` 告警，并排查内核其余 designated initializer 中是否存在同类对 volatile 变量（如 jiffies）的未定序访问。
- **discussion**：在原线程 / 维护者渠道 ping 收取 v2 修复并询问是否需要格式或说明调整，推动闭环。

## 参考链接

- lore thread（clang-24 报告）: https://lore.kernel.org/all/20261121-lively-delectable-duck-f7c503-mkl@pengutronix.de/
- Nathan 今日回复: https://lore.kernel.org/all/20261122220413.GA1454934@ax162/
- Nathan 的 v2 修复: https://lore.kernel.org/all/20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org/
