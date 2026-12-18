---
id: sched-20261217-020
date: '2026-12-17'
subject: 'sched: Move DL''s admission control to sysfs'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>
lore_url: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved: []
current_version: v7
patch_series:
- version: v4
  msgid: <20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 6 补丁系列 patch 2/6：DL 准入控制迁 sysfs、procfs 镜像；Juri 指出双向同步缺陷
  review_outcome: Juri 提出 sync bug 与兼容语义疑问
- version: v5
  msgid: <20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>
  date: '2026-12-09'
  summary: 7 补丁：proc/sysfs 值一致、warning 重写、文档 ref 与 ABI 增补、rebase tip/sched/core
  review_outcome: 12-10 0-day 报 sparc64/sh allmodconfig 构建失败
- version: v7
  msgid: <20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>
  date: '2026-12-14'
  summary: 7 补丁 v7（原文未在今日缓存获取到）；今日讨论 patch 1/7、2/7 文档措辞：2/7 采纳补充 fair servers 说明，1/7
    作者拒绝混入 fair-server 描述
  review_outcome: Matteo 提文档建议；Sebastian 接受 2/7 建议、解释拒绝 1/7；无维护者正式 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 需确认 v5 的 sparc64/sh lockdep_assert_held 构建错误已在 v6/v7 修复（今日缓存未获取到）
  - 需 Juri/Peter/Ingo 对 v7 的正式 review
  - procfs/sysfs 双向镜像兼容语义的最终形态待确认
  - patch 1/7 与 2/7 文档措辞需与最终 API 语义一致
  next_action: 作者推进 v7 评审并确认构建修复与文档调整；维护者确认 API/兼容语义
contribution_opportunities:
- kind: testing
  description: 在 allmodconfig/allyesconfig 多架构多配置（sparc64/sh/arm/x86、RT_GROUP_SCHED
    开关）编译 v7 确认构建错误已修复
- kind: review
  description: 核对 v7 patch 2/7 文档与 ABI 文件一致性、procfs/sysfs 镜像边界条件
- kind: discussion
  description: 就 RT_GROUP_SCHED 文档与去留表态，帮助收敛 patch 1/7 表述分歧
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 4
related_articles:
- sched-20261124-013
- sched-20261209-008
- sched-20261210-009
tags:
- deadline
- rt_bandwidth
- rt
title: 'sched: Move DL''s admission control to sysfs'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>：Sebastian Andrzej Siewior 的 RT throttling/SCHED_DEADLINE 接口整理系列 v4 的 patch 2/6：把全局 SCHED_DEADLINE 准入控制从 `/proc/sys/kernel/sched_rt_{period,runtime}_us` 迁到稳定的 sysfs 接口（`/sys/kernel/sched/dl_{period,runtime}_us`），procfs 保留兼容并镜像到 sysfs。Juri Lelli 指出双向同步问题——写 sysfs 不会更新 `sysctl_sched_rt_*`，经 procfs 写一个旋钮会把另一个重置回过期的 sysctl 值。双方就「procfs 是否应回显/双向同步」「是否在用过 sysfs 后让 proc 返回 -EINVAL」「`!RT_GROUP_SCHED` 下让 procfs 成为 sysfs 的只读视图」展开讨论，尚未定案。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>：**v5 发出（7 补丁）**，系列结构为：① `sched: Mark RT_GROUP_SCHED broken`；② `sched: Move DL's admission control to sysfs`（`/sys/kernel/sched/dl_period_us`、`dl_runtime_us`，保留 `_us` 语义，proc 与 sysfs 双向镜像、两处值保持一致，`!RT_GROUP_SCHED` 写 proc 会 warning）；③ `sched: Add sysfs files for the per-CPU fair_server knobs`；④ `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`；⑤ `Documentation/sched: Drop the section enumeration in sched-deadline`；⑥ `Documentation/sched: Add fairserver to sched-deadline`；⑦ `Documentation/ABI: Add sysfs-kernel-sched`。12-09 缓存无人类 review。
- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-009-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261210-009</a>：**v5 的 patch 2/7 收到 kernel test robot 两个构建失败报告**（sparc64-allmodconfig clang 与 sh-allmodconfig GCC，均报 `kernel/sched/deadline.c:4282` 的 `lockdep_assert_held(sched_dl_update_lock)` 2 errors；sh 另有 `max_rt_runtime` unused warning）。本日无作者回复或新版本。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-020-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261217-020</a>（今天）：**v7（7 补丁，2026-12-14 发出）线程收到 Matteo Martelli 两组文档措辞建议**——对 patch 2/7（DL admission sysfs 相关文档）建议在说明中补上 fair servers（默认保留 5% CPU 给 fair 类、并引用后续 Fair Server 章节）；对 patch 1/7（RT_GROUP_SCHED 文档）同样建议不要只说默认 0% 给非 RT 任务、要补 fair servers 实现 RT-throttling 并保留 5% 的说明。**Sebastian 对 patch 2/7 回复「Sounds good. It took it.」**（采纳并在后续 posting 带上）；对 patch 1/7 未采纳：指出那段 rt-throttling 只与 group-RT scheduler 有关，不向该组加任务就永远不会遇到，fair-server 也帮不了 runaway RT 任务，这正是他想移除该机制（因现状令人困惑）的理由之一。今日无维护者（Juri/Peter）新回复；v5 构建失败是否已在 v6/v7 修复未在今日缓存中获取到。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-009-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261210-009</a>）该系列源自作者从 v2（2026-11-10）、v3（2026-11-13 的 8 补丁系列）一路迭代的 RT throttling 清理路线：自 v6.12 起写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已不能真正关闭 RT throttling（该机制被 fair_server 这个 SCHED_DEADLINE server 接管），而全局 DL 资源控制（SCHED_DEADLINE admission control）仍与 RT 共用这两个全局 sysctl；`CONFIG_RT_GROUP_SCHED` 启用时该 proc 文件还会卡死，导致 DL 准入控制只能靠写 `-1` 禁用。作者的方案是把 DL 准入控制搬到 `/sys/kernel/sched/dl_{period,runtime}_us`，procfs 的 `sched_rt_{period,runtime}_us` 作为兼容入口镜像到 sysfs（而非删除，因删除会让 LTP `proc_sched_rt01` 等现有用户失败）。

此前 Juri 指出的具体缺陷：`sched_rt_handler()` 的 procfs 写入路径会把两个值一起传给 `sched_dl_try_boundary()`，但写 sysfs 文件时不会同步更新 `sysctl_sched_rt_{period,runtime}`。于是先写 sysfs 把 `dl_period_us` 设为 2000000，再经 procfs 写 `sched_rt_runtime_us = -1`，准入控制虽按预期关闭，但 `sysctl_sched_rt_period` 仍是旧的 1000000、period 被重置回 1s。

v5 已针对 v4 的同步问题调整：proc 与 sysfs 更新变为双向镜像、两处值保持一致，`!RT_GROUP_SCHED` 下写旧 proc 会产生 warning；同时 `sysctl_sched_rt_{period|runtime}` 仅在 `RT_GROUP_SCHED` 下参与 RT group throttling。随后 12-10 的 0-day 构建失败（`sched_dl_try_boundary()` 中 `lockdep_assert_held(sched_dl_update_lock)`）表明 v5 在部分配置/架构下无法编译，阻塞自动构建/测试。

今天的问题焦点转向 **v7 中文档/changelog 的准确表述**：

- patch 1/7 `sched: Mark RT_GROUP_SCHED broken` 的文档（`Documentation/scheduler/sched-rt-group.rst` 默认行为）随着默认 `sched_rt_runtime_us` 改为 1000000，旧文字（默认 0.05s 留给 SCHED_OTHER / `> 0.05` 保留 fair dl_server）已过时；Matteo 建议像 patch 2/7 一样明确提到 fair servers 默认实现 RT-throttling 并保留 5% CPU 给 fair 类任务，并加 Fair Server 章节引用。Sebastian 认为这样会混淆：**该 rt-throttling 只与 group-RT scheduler（RT_GROUP_SCHED）有关**，若从不向该 group 添加任务就不会遇到它；fair-server 也帮不了 runaway RT 任务；这正是作者想「nuke it away」的原因（现状太令人困惑）。
- patch 2/7 `sched: Move DL's admission control to sysfs` 的文档建议明确「若整个 CPU 带宽被 -deadline 任务占用，非 -deadline 任务将永不运行（0% 预留），但 fair servers 默认启用并保留 5% CPU 给 fair 类任务」，并引用 Fair Server 章节——Sebastian 接受（「Sounds good. It took it.」）。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a> 与 <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-009-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261210-009</a>）v5 系列为 7 补丁：

1. `sched: Mark RT_GROUP_SCHED broken`；
2. `sched: Move DL's admission control to sysfs`：`global_rt_period()`/`global_rt_runtime()` 替换为 `sysfs_dl_period`/`sysfs_dl_runtime`，暴露 `/sys/kernel/sched/dl_{runtime,period}_us`，从 `sched_rt_handler()` 移除 `sched_domains_mutex` 与 `rebuild_sched_domains()`；procfs 写入继续可用并被镜像到 sysfs 接口；`!CONFIG_RT_GROUP_SCHED` 下写旧 proc 产生 warning；
3. `sched: Add sysfs files for the per-CPU fair_server knobs`（`/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns`）；
4. `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`；
5. `Documentation/sched: Drop the section enumeration in sched-deadline`；
6. `Documentation/sched: Add fairserver to sched-deadline`；
7. `Documentation/ABI: Add sysfs-kernel-sched`。

v5 patch 2/7 中定义了 `DEFINE_MUTEX(sched_dl_update_lock)` 与 `int sched_dl_try_boundary(int runtime, int period)`（含 `lockdep_assert_held(sched_dl_update_lock)`、`sched_domains_mutex_lock()`、`sched_dl_global_validate()`、`rebuild_sched_domains()`）——robot 在 sparc64/sh allmodconfig 报出的构建错误正位于 `lockdep_assert_held(sched_dl_update_lock)`。

**v7 中的文档改动（今日讨论）**：

- **patch 2/7（Sebastian 已采纳 Matteo 建议）**：文档将说明「若整个 CPU 带宽被 -deadline 任务占用，非 -deadline 任务将得到 0% CPU 预留；但 fair servers 默认启用、为 fair 类任务保留 5% CPU 时间；-deadline 任务仍按周期获得 runtime……」并引用 Fair Server 章节；随后的文档补丁加入 Fair Server 章节引用。
- **patch 1/7（Sebastian 拒绝按 fair server 改写）**：保持其立场——`RT_GROUP_SCHED` 相关的 rt-throttling 仅影响向该 group 添加任务的场景，不应把 fair-server 描述混入；作者的长期目标是把 `RT_GROUP_SCHED` 标记 broken 并最终移除（「nuke it away」）。
- 注：v6/v7 的完整 cover/changelog 与 v5 构建失败的具体修复方式**未在今日缓存中获取到**。

## 版本演进与当前进展
*current_version: v7（2026-12-14，`<20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>`，7 补丁；v7 原文未在今日缓存中获取到，从 patch 1/7、2/7 线程的 in_reply_to 与作者回复引用确认）*。

- v2（2026-11-10）/ v3（2026-11-13，8 补丁）：RT throttling 清理路线早期迭代。
- v4（2026-11-23，6 补丁系列 patch 2/6）：迁移 sysfs + procfs 镜像；Juri 指出双向同步 bug 与兼容性疑问（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>）。
- v5（2026-12-09，7 补丁，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`）：proc/sysfs 值一致、warning 重写、文档 `:ref:`、新增 ABI 文档、rebase 到 `tip/sched/core`；12-10 收到两个 0-day 构建失败报告（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-009-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261210-009</a>）。
- v6/v7（具体日期与 changelog 未在今日缓存获取到；v7 为 2026-12-14、7 补丁）：今日缓存含 Matteo 对 v7 patch 1/7、2/7 文档文字的两组建议，以及 Sebastian 对 2/7 的采纳（「Sounds good. It took it.」）与对 1/7 的解释/拒绝。

## Maintainer 意见与讨论焦点
- **Matteo Martelli（reviewer）**：今日建议 patch 1/7 与 2/7 的文档都明确 fair server 的角色与默认 5% 保留并引用 Fair Server 章节；对 patch 2/7 的建议被接受，对 patch 1/7 被 Sebastian 解释拒绝。（Matteo 自己也已撤回独立的 docs 补丁 `docs: sched: Update deadline and rt-group with new default bandwidth`，并明确改推 Sebastian 的 v7 系列。）
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：接受 patch 2/7 文案建议；对 patch 1/7 强调 group-RT throttling 的适用范围、fair-server 不能解决 runaway RT，并重申希望移除 `RT_GROUP_SCHED` 机制；此前也在 v4 阶段提出多种 procfs/sysfs 兼容备选。
- **Juri Lelli（sched/deadline 维护者）**：v4 阶段提出双向同步 bug 与兼容语义疑问，12-09 后今日缓存未见新发言。
- **kernel test robot**：12-10 报告 v5 patch 2/7 的 sparc64/sh allmodconfig 构建失败；今日缓存未见 v6/v7 的构建结果。
- 无 NAK；当前未决主要是 v5 构建错误在 v6/v7 的修复细节、procfs/sysfs 兼容语义的最终形态，以及维护者（Juri/Peter/Ingo）对 v7 的正式评审。

## 合入评估
*likelihood=medium*。系列已迭代到 v7 并有活跃的文档/接口讨论（patch 2/7 的澄清被作者接受），v5 暴露的构建错误已过两个版本；但今日缓存未见 v6/v7 changelog 与维护者对新版的评审，v4 时期 Juri 对 procfs 兼容语义的疑虑是否在 v7 完全收敛也无法从今日缓存确认。*blocking_issues*：① 需确认 v5 的 sparc64/sh `lockdep_assert_held(sched_dl_update_lock)` 构建错误在 v6/v7 已修复（今日缓存未获取到）；② 需 Juri/Peter/Ingo 对 v7 的正式 review；③ procfs 与 sysfs 双向镜像/兼容语义最终形态需维护者确认；④ 文档补丁（patch 1/7 与 2/7）的措辞需与最终 API 语义一致。*next_action*：作者按 v5 失败修复并回复维护者评审（含文档调整）后推进收取；维护者对 v7 的 API/文档给出确认。

## 效果评估
无性能数据；属接口/ABI 与文档整理。此前 v4 的可复现缺陷：写 `dl_period_us=2000000` 后写 `sched_rt_runtime_us=-1` 会把 period 重置回旧 `sysctl_sched_rt_period`（1000000）；v5 改为双向镜像/值一致并以 warning 提示旧 proc 写入。v5 的 0-day 构建失败（sparc64/sh allmodconfig，2 errors）为正确性验证；今日讨论仅涉及文档措辞，无新量化数据。

## 我可以参与的点
- **testing**：在 `allmodconfig`/`allyesconfig` 下跨架构（sparc64、sh、arm、x86，lockdep 开/关、`CONFIG_RT_GROUP_SCHED` 开/关）编译 v7，确认 v5 的构建错误已修复并收集残留 warning（如 `max_rt_runtime` unused）。
- **review**：核对 v7 patch 2/7 文档措辞与 ABI 文件是否一致（`dl_period_us`/`dl_runtime_us` 与 fair_server 5% 保留说明、Fair Server 章节引用），以及 procfs/sysfs 镜像语义的边界条件。
- **discussion**：在列表上就 `RT_GROUP_SCHED` 的文档与去留表态（支持 Sebastian 的简化/移除路线或补充用例），帮助收敛 patch 1/7 的表述分歧。

## 参考链接
- 今日 Matteo 对 patch 2/7 的建议: https://lore.kernel.org/all/08176d3ed30c926c54754af6d5fa5226@codethink.co.uk/
- Sebastian 接受 patch 2/7 建议: https://lore.kernel.org/all/20261217155349.HKu5Xv2O@linutronix.de/
- 今日 Matteo 对 patch 1/7 的建议: https://lore.kernel.org/all/d6b810bf1d16aef0600a5ea27180cfc8@codethink.co.uk/
- Sebastian 对 patch 1/7 的解释: https://lore.kernel.org/all/20261217143528.HDn3Jpgr@linutronix.de/
- v7 cover: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
- v7 patch 2/7: https://lore.kernel.org/all/20261214-sched_dl-v7-2-7f8335bb9521@linutronix.de/
- v7 patch 1/7: https://lore.kernel.org/all/20261214-sched_dl-v7-1-7f8335bb9521@linutronix.de/
- v5 patch 2/7: https://lore.kernel.org/all/20261209-sched_dl-v5-2-2a3fa8558f35@linutronix.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到
