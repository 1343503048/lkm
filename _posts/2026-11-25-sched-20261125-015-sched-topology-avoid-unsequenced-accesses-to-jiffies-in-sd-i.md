---
id: sched-20261125-015
date: '2026-11-25'
subject: 'sched/topology: Avoid unsequenced accesses to jiffies in sd_init()'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261114-topology-wunsequenced-v1-1-686a36fe61f5@kernel.org>
lore_url: https://lore.kernel.org/all/20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org/
authors:
- Nathan Chancellor
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v1
  msgid: <20261114-topology-wunsequenced-v1-1-686a36fe61f5@kernel.org>
  date: '2026-11-15'
  summary: 把两处 jiffies 初始化移出 designated initializer，插入序列点
  review_outcome: 暂无 review
- version: v2
  msgid: <20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org>
  date: '2026-11-16'
  summary: 改用局部变量读一次 jiffies（Nick 建议）
  review_outcome: Peter 质疑必要性，讨论转 volatile 元话题
- version: v3
  msgid: <20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org>
  date: '2026-11-25'
  summary: 局部 unsigned long j = jiffies 只读一次；补全 C11 论证 changelog，carry Nick Reviewed-by
  review_outcome: Peter 仍认为应直接禁用该告警，未化解
upstream_commit: null
fixes_commit: 2b4cfe64dee0
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - Peter 对修法必要性的根本保留未化解，主张直接禁用告警
  next_action: 作者与 clang/Peter 进一步沟通；或由维护者决定是否接受该 UB 修复
contribution_opportunities:
- kind: discussion
  description: 用反汇编或 C11 标准论证支持/反驳禁用告警与局部变量修复两条路线
- kind: testing
  description: 新版 clang CONFIG_WERROR=y/W=1 验证 v3 构建并排查同类 volatile 访问
generated_at: '2026-11-26T00:24:00+08:00'
source_email_count: 2
related_articles:
- sched-20261115-005
- sched-20261118-007
- sched-20261120-017
tags:
- topology
title: 'sched/topology: Avoid unsequenced accesses to jiffies in sd_init()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a>：Nathan Chancellor 修 clang `-Wunsequenced` 构建破坏——`sd_init()` designated initializer 里两处 `= jiffies` 对 volatile 变量未定序访问（Fixes: 2b4cfe64dee0，Cc: stable）。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-007-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261118-007</a>：v2 引发 Peter 对「修法是否必要 / volatile 存废」的元讨论。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-017-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261120-017</a>：**Nathan 坚持补丁必要并愿意改进 commit message**——回应 cast 也不解决问题（访问仍 unsequenced）、与 David Laight 指出的「一致性隐患」；讨论仍停留在「编译器告警要不要迁就」的元层面，未见收敛与新版本。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-015-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261125-015</a>（今天）：**v3 发出**——changelog 按讨论补全 C11 条款依据与背景，采用 Nick Desaulniers 建议的「在 initializer 之前用局部 `unsigned long j` 只读一次 `jiffies`」写法，携带 Nick 的 Reviewed-by 与 stable/Cc 标签，并附 ClangBuiltLinux issue 和 llvm commit 链接。Peter Zijlstra 当日回复仍坚持原立场：「None of this tells me why we should not just disable that warning and get on with life.」（即为何不直接关掉这个告警）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/15/sched-20261115-005-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261115-005</a> → <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-007-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261118-007</a> → <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-017-sched-topology-avoid-unsequenced-accesses-to-jiffies-in-sd-i.html">sched-20261120-017</a>）clang 近期改进对 volatile 变量未定序访问的告警后（llvm commit `955715460eaf`），`sd_init()` 出现新实例（kernel/sched/topology.c:2008）：`.last_decay_max_lb_cost = jiffies` 与另一处 `.last_balance = jiffies` 位于同一 designated initializer。按 C11 5.1.2.3.2/6.5.2/6.7.9.23，访问 volatile 对象是 side effect，initializer list 各表达式求值顺序 indeterminately sequenced，两处 `jiffies` 访问构成未定序 side effect（UB）；`CONFIG_WERROR=y` / `W=1` 下 `-Werror,-Wunsequenced` 直接构建失败（Closes: ClangBuiltLinux/linux#2190）。回溯 `Fixes: 2b4cfe64dee0`（"sched/numa: Initialize newidle balance stats in sd_numa_init()"）。

## 技术方案

（承接）v1 曾把两处 `jiffies` 初始化移出 initializer 加序列点；v2 改用局部变量读取一次 `jiffies` 再用于 designated initializer（Nick 建议）；v3 代码保持 v2 的局部变量写法：

```c
u64 now = sched_clock();
unsigned long j;
...
j = jiffies;
*sd = (struct sched_domain){
    ...
    .last_balance = j,
    ...
    .last_decay_max_lb_cost = j,
    ...
};
```

即把 volatile 访问收敛为 initializer 之前的一次 `j = jiffies`，initializer 内只读非 volatile 的 `j`，从而消除未定序访问导致的 UB，并保证两成员拿到一致的 jiffies 值（回应 David Laight 的一致性隐患）。改动 `kernel/sched/topology.c` +4/-2，语义不变；`Cc: stable@vger.kernel.org`、`Closes:` ClangBuiltLinux issue、`Link:` llvm commit、`Reviewed-by: Nick Desaulniers`、`Fixes: 2b4cfe64dee0`。

## 版本演进与当前进展

*current_version: v3（2026-11-25，`<20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org>`）*。

- v1（2026-11-14/15，`<20261114-topology-wunsequenced-v1-1-686a36fe61f5@kernel.org>`）：两处 jiffies 移出 initializer。
- v2（2026-11-16，`<20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org>`）：改用局部变量读取一次 jiffies（Nick 建议）；引发 Peter 对必要性的元讨论（11-17/18/20 多轮）。
- v3（今天）：在 v2 代码基础上改进 commit message，逐条引用 C11 条款解释 UB 与未定序 side effect，补齐 ClangBuiltLinux issue / llvm commit 链接并 carry Nick 的 Reviewed-by；Peter 回复不改立场。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：从 v2 起一直质疑「修法是否必要」，认为根源是 clang 告警过激、应直接禁用该告警或让 clang 回退；今日对 v3 丰富后的 changelog 仍回复「None of this tells me why we should not just disable that warning and get on with life.」。
- **Nathan Chancellor（作者，ClangBuiltLinux 维护者）**：坚持补丁必要（UB 现在不是真问题但未来可能变问题；cast 也不解决 unsequenced），并按 Peter/Nick/David 讨论改进了实现（局部变量）与 changelog。
- **Nick Desaulniers / David Laight**（前情）：Nick 建议局部变量写法并给 Reviewed-by；David 指出两次读 jiffies 可能不一致的隐患，v3 的局部变量写法同时解决一致性。
- 无 NAK，但 Peter 的反对意见未化解，属维护者层面的分歧。

## 合入评估

*likelihood=low*。补丁本身极简、正确（消除 UB 与构建告警）且获 Nick Reviewed-by，但 sched 维护者 Peter 连续多轮明确不认同「为 clang 告警改代码」，甚至主张直接禁用告警；v3 虽改进 changelog 仍未能说服他。*blocking_issues*：Peter 对修法必要性的根本保留未化解（可能需 clang/工具链侧调整告警，或 Linus/其他维护者介入）。*next_action*：作者与 clang 社区/Peter 进一步沟通（是否可在 clang 侧修正告警）；或由 maintainer 决定是否绕过接受该 UB 修复。

## 效果评估

无运行时数据；修复的是构建期告警/错误（消除 `-Wunsequenced`），并顺带保证 initializer 中两成员使用同一 jiffies 快照。作者在 changelog 中引用 C11 5.1.2.3.2 / 6.5.2 / 6.7.9.23 论证 UB 性质；Peter 认为「不是现在的问题」。

## 我可以参与的点

- **discussion**：在列表上用反汇编对比或 C11 标准论证支持/反驳「直接禁用告警」与「局部变量修复」两条路线，帮助打破 Peter 与 ClangBuiltLinux 的僵局。
- **testing**：用新版 clang 在 `CONFIG_WERROR=y`、`W=1` 下验证 v3 通过构建，并排查树内其他 designated initializer 是否还有同类对 jiffies/volatile 的未定序访问。

## 参考链接

- v3 补丁: https://lore.kernel.org/all/20261125-topology-wunsequenced-v3-1-efa3db7e0bf8@kernel.org/
- Peter Zijlstra 今日回复: https://lore.kernel.org/all/20261125094643.GY2668804@noisy.programming.kicks-ass.net/
- v2 补丁: https://lore.kernel.org/all/20261116-topology-wunsequenced-v2-1-54611119172b@kernel.org/
- v1 补丁: https://lore.kernel.org/all/20261114-topology-wunsequenced-v1-1-686a36fe61f5@kernel.org/
- 旧文 Nathan 回复: https://lore.kernel.org/all/20261119224129.GA1660308@ax162
