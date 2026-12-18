---
id: sched-20261126-016
date: '2026-11-26'
subject: 'sched/topology: Avoid unsequenced accesses to jiffies in sd_init()'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org>
lore_url: https://lore.kernel.org/all/20261125200311.GA3625068@ax162/
authors:
- Nathan Chancellor
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v3
  msgid: <20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org>
  date: '2026-11-25'
  summary: 在 sd_init() initializer 前用局部 j 读一次 jiffies，消除未定序访问（带 Nick Reviewed-by、Fixes、Cc
    stable）
  review_outcome: Nick 要求在多方案中定一个并支持保留告警；Nathan 给出 pragma+编译选项备选；Peter 强烈反对 UB 定性但表示可以
    apply
upstream_commit: null
fixes_commit: 2b4cfe64dee0
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 方案未定（v3 局部变量 / pragma / 编译选项 / W=1）
  - Peter 对问题定性与是否迁就编译器持根本保留
  - 无新版本发出
  next_action: 在候选中定案并更新 changelog；确认是否保留 -Wunsequenced-volatile 告警
contribution_opportunities:
- kind: discussion
  description: 分析各方案长期维护成本与其它 volatile 未定序单例数量
- kind: testing
  description: 在新 clang 下验证各候选对 CONFIG_WERROR=y/W=1/allmodconfig 的构建效果
- kind: review
  description: 审阅 pragma+编译选项备选的作用域是否过宽（仅 build_utility.o 是否合理）
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 5
related_articles:
- sched-20261115-005
- sched-20261118-007
- sched-20261120-017
- sched-20261125-015
tags:
- topology
- cfs
title: 'sched/topology: Avoid unsequenced accesses to jiffies in sd_init()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>：Nathan Chancellor 修 clang `-Wunsequenced` 构建破坏——`sd_init()` 的 designated initializer 里两处 `= jiffies` 对 volatile 变量构成未定序访问（C11 5.1.2.3.2/6.5.2/6.7.9.23，`CONFIG_WERROR=y`/`W=1` 下构建失败；`Fixes: 2b4cfe64dee0`，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-007-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261118-007</a>：v2 引发 Peter Zijlstra 对「修法是否必要 / volatile 存废」的元讨论。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-017-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261120-017</a>：Nathan 坚持补丁必要并愿意改进 commit message——cast 不解决问题、访问仍 unsequenced；对 David Laight 指出的一致性隐患，他认为 clang 的告警确实在帮忙。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-015-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261125-015</a>：**v3 发出**——按 Nick Desaulniers 建议在 initializer 之前用局部 `unsigned long j` 只读一次 `jiffies`，带 Nick 的 `Reviewed-by`、`Fixes` 与 stable/Cc；Peter 当日回复仍坚持「为何不直接关掉这个告警」。
- sched-20261126（今天）：讨论升级为「这一版要不要继续单点修」——**Nick Desaulniers** 指出 Nathan 已给过三种写法（也可用 pragma、整文件 `-Wno-unsequenced-volatile`、或把已分组的诊断 `-Wunsequenced-volatile` 放进 `W=1`），请「pick one?」，并强调该告警对整个树有普适价值（即便此单例「不算 bug」）；**Nathan** 给出 pragma + `CC_OPT_WNO_UNSEQUENCED_VOLATILE` 的 diff 并论证 `W=1` 无法避免报告、「It either needs to be this patch or one of the ones above」，同意告警应保留；**Peter Zijlstra** 连续三帖长篇反对把 volatile 的未定序访问视为 UB（「I can apply the patch, but I'm not buying any of it. This is not an improvement, it actively makes clang worse!」），并以 LTO 与 MMIO 为例继续质疑该告警的价值。v4/新版本未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a> → <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-007-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261118-007</a> → <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-017-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261120-017</a> → <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-015-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261125-015</a>）clang 改进对 volatile 变量未定序访问的告警后（llvm commit `955715460eaf`），`sd_init()`（`kernel/sched/topology.c`）里 `.last_decay_max_lb_cost = jiffies` 与 `.last_balance = jiffies` 位于同一 designated initializer，触发 `-Werror,-Wunsequenced`（ClangBuiltLinux/linux#2190），`Fixes: 2b4cfe64dee0`。v3 已改为在 initializer 前 `j = jiffies` 一次，但 Peter 认为整个告警对 volatile 判 UB 「utterly stupid」，主张直接关告警；今天的讨论围绕「到底用哪种方式消掉构建失败」以及该告警的普适价值展开。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-015-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261125-015</a>，v3 代码为局部变量 `j = jiffies` + initializer 用 `j`）今日出现的替代方案：

- **Nick Desaulniers**（回复 Peter 的「为何不直接关掉告警」）：列出可选方式——① 现有补丁（局部变量/序列点）；② Nathan 之前给的另外两种写法；③ 在代码左右加丑 pragma；④ 整文件或整个源目录用 Makefile 加 `-Wno-unsequenced-volatile`；⑤ 把分组的 `-Wunsequenced-volatile`（其已从主告警分叉成组）放进 `W=1`。他本人认为**该告警对整个树有普适价值**，即便 `sd_init()` 这一单例「isn't a bug, per se」。原文：「Nathan has provided you 3 different ways to do so. … Pick one?」
- **Nathan Chancellor 的 diff（今日）**：用 `__diag_push()` / `__diag_ignore(clang, all, "-Wunknown-warning-option", ...)` + `__diag_ignore(clang, all, "-Wunsequenced-volatile", "Doesn't matter for jiffies")` 包裹 `sd_init()` 的 initializer；并在 `kernel/sched/Makefile` 给 `build_utility.o` 加 `$(CONFIG_CC_OPT_WNO_UNSEQUENCED_VOLATILE)`、在 `scripts/Kconfig.toolchain` 新增 `CC_OPT_WNO_UNSEQUENCED_VOLATILE`（`cc-option-str,-Wno-unsequenced-volatile`）。他论证：「Moving this to W=1 won't really solve the problem because many people build with W=1 by default… It either needs to be this patch or one of the ones above.」并强同意保留该告警（「Just because this particular instance is not a bug does not mean future instances won't be」）。
- **Peter Zijlstra**：连续三帖反对「volatile 未定序访问属 UB」的定性——认为 C 委员会对 volatile 的态度自相矛盾（同时侵蚀 sequence point，如内联函数不是序列点），称其为「a whole pile of wankery without actual merit」；又指出「把 evil volatile 藏进外部函数调用、LTO 之后优化器会合并回来——there is no spoon^WUB」；并以「唯一真正要紧的是 MMIO，而多寄存器场景比单寄存器更有意思；C 只把同一对象被多次访问声明为 UB」继续质疑（「The more I look at this; the less sense it makes.」），但表示「I suppose I can apply the patch」。

## 版本演进与当前进展

*current_version: v3（2026-11-25，`<20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org>`）*。

- v1（`sched-20261115-005`）→ v2（`20261118-007`/`20261120-017`，局部变量写法）→ v3（局部 `j = jiffies`，带 Nick `Reviewed-by`）。
- 11-26（今天）：Nick 要求 Nathan/Peter 在多方案中「pick one」；Nathan 给出 pragma + Makefile + Kconfig 的备选 diff 并强调告警价值；Peter 坚持反对定性但表示可以接受应用补丁。没有新版本正式发出。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：不认为这是值得修的 UB，主张关掉告警；对「volatile 未定序访问 = UB」的论据逐条反驳（C 标准自相矛盾、volatile 本就禁止优化、LTO 下隐藏无用、MMIO 是唯一有意义场景）；但表示「I suppose I can apply the patch」。**这是最主要的争议点：维护者不认同问题定性，只是不反对合入**。
- **Nathan Chancellor（作者）**：坚持补丁必要、警告有价值；给出 pragma/编译选项备选方案以回应 Peter 的疑虑，并指出放到 `W=1` 并不能避免报告。
- **Nick Desaulniers（compiler 侧 reviewer）**：要求尽快在方案中定一个（「Pick one?」），支持保留告警（对全树有价值）。
- 未决：选「局部变量 v3」还是「pragma/编译选项」方案、告警是否保留；无明确 NAK 文本，但 Peter 的立场使合入方式悬而未决。

## 合入评估

*likelihood=medium*。维护者 Peter 明言可以 apply（v3 带 Nick `Reviewed-by`、`Fixes` 与 stable 标签），但他在定性上强烈反对该告警、并认为 Nathan 的 pragma 方案也治标（LTO）；同时 Nick 要求在多方案中做选择。最终可能合入 v3 或采纳 pragma+编译选项方案，但仍需有人拍板。

*blocking_issues*：① 方案未定（v3 局部变量 / pragma / 编译选项 / W=1）；② Peter 对问题定性与「是否值得迁就编译器」持根本保留；③ 需要维护者明确选择并合入，无新版本发出。

*next_action*：Peter 或 Nathan 在候选中定案（并更新 v4 changelog）；确认是否保留 `-Wunsequenced-volatile` 告警。

## 效果评估

- 无性能数据；这是构建修复（消除 `CONFIG_WERROR=y`/`W=1` 下的构建失败）。未提供其它数据。

## 我可以参与的点

- **discussion**：对「局部变量 v3 vs pragma+编译选项 vs 关告警」的长期维护成本给出客观分析（如哪些树默认开 W=1、其它单例数量）。
- **testing**：在 clang 较新版本下验证各候选方案对 `CONFIG_WERROR=y`、`W=1`、`allmodconfig` 的构建效果，并穷举是否还有其它 volatile 未定序单例。
- **review**：审阅 Nathan 备选 diff 中 `Kconfig.toolchain`/`Makefile` 的作用域是否过宽（只作用于 `build_utility.o` 是否合理）。

## 参考链接

- Nick 今日回复: https://lore.kernel.org/all/CAKwvOdmyGdn4ES6Ku+Yovd7a5imzmtmYtd7KB=OMCqKpv1X8rg@mail.gmail.com/
- Nathan 今日 diff: https://lore.kernel.org/all/20261125200311.GA3625068@ax162/
- Peter 今日长帖: https://lore.kernel.org/all/20261126115032.GE49833@noisy.programming.kicks-ass.net/
- Peter 今日跟进（LTO）: https://lore.kernel.org/all/20261126120809.GA83911@noisy.programming.kicks-ass.net/
- Peter 今日跟进（MMIO）: https://lore.kernel.org/all/20261126122752.GB83911@noisy.programming.kicks-ass.net/
- v3: https://lore.kernel.org/all/20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org/
- 前几日文章: <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-007-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261118-007</a>、<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-017-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261120-017</a>、<a class="article-ref" href="/lkm/2026/11/25/sched-20261125-015-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261125-015</a>
