---
id: sched-20261218-002
date: 2026-12-18
subject: 'sched/deadline: second bandwidth accounting fixes and selftests (Xmas edition)'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1797608828.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1797608828.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
- Juri Lelli
- Keisuke Nishimura
maintainers_involved:
- Juri Lelli
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <cover.1797608828.git.mathieu.desnoyers@efficios.com>
  date: 2026-12-18
  summary: '从 v16 拆出 13 修复 + 2 测试（含 Juri 3 补丁、Keisuke 1 补丁），约 350 行，全部 Cc: stable'
  review_outcome: 发出于当日 23:48，12-18 缓存内无新 review；拆分本身由 Juri 提案、Peter 同意
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Juri 需对改号后系列确认（尤其 patch 1/2 的 rtmutex 链路 walk 实现替换）
  - patch 1 与 Mathieu rtmutex v4 系列冲突需收取时解决
  next_action: Juri 节后逐补丁 review，预期经 tip sched/core 收取并回合 stable
contribution_opportunities:
- kind: testing
  description: 在真实多 socket/大 NR_CPUS 系统验证 patch 6 的 64 位带宽除法与 cpupri/cpudl 离线路径
- kind: review
  description: 重点审 patch 1/2 的 rtmutex 链路 walk 语义改动及与 rtmutex v4 系列的合并 fixup
generated_at: '2026-12-19T15:30:00'
source_email_count: 17
related_articles:
- sched-20261217-008
tags:
- deadline
- dl_server
- cgroup
- rt_bandwidth
title: 'sched/deadline: second bandwidth accounting fixes and selftests (Xmas edition)'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/05/sched-20261105-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261105-001</a>：Mathieu Desnoyers 的 v2（21 补丁）在 Juri Lelli 此前 4 个 sched/urgent 修复之上再修 17 个 SCHED_DEADLINE 带宽记账 bug（其中 3 个可直接打死内核），带自测与 sched_debug；Ingo 要求「严格只含 -stable 可回退修复的子集」。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261118-001</a>：v7 扩到 40 补丁，Juri 密集评审并首次提出把「地基修复子集」拆出先行合入。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-001-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261119-001</a> 至 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261202-001</a>：第一系列独立后一天内 v1→v3，第二系列 v8→v13 迭代；PI 部分按 Juri 要求拆出。
- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-013-sched-deadline-first-bandwidth-accounting-fixes-and-selftest.html">sched-20261207-013</a>：**第一系列 17 补丁已全部合入 `tip/sched/core`**。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261212-002</a>：v15（58 补丁）发出；sashiko 报 1 High + 数十 Medium/Low。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-008-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261217-008</a>：v16（58 补丁）逐项回应 sashiko；Peter Zijlstra 表示「a quick read through those patches … seem reasonable」。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-002-sched-deadline-second-bandwidth-accounting-fixes-and-sel.html">sched-20261218-002</a>（今天）：**Mathieu 按 Juri 的拆分提案（Peter 同意）把 v16 中不依赖设计争议的修复独立成新系列——v1 00/17「second bandwidth accounting fixes and selftests (Xmas edition)」**：13 个修复 + 2 个测试补丁（约 350 行），含 Juri 的 3 个补丁与 Keisuke Nishimura 的 v2 补丁；v16 其余部分将改为只发 Juri/Peter 的 RFC（当晚已预告）。当天无新 review。

## 背景与问题

「第一系列」（17 补丁，已在 tip sched/core）与 v16（58 补丁）的分层处理：v16 cover letter 里的设计问题（root domain 重建语义、cpuset 交互等）仍在评审，导致大量与设计无关的纯修复被拖着走。Juri 在 v16 review 中提案拆分，Peter 同意。新系列覆盖的 bug 清单（均来自 cover）：

- rt_mutex owner 可以把已退出的任务保留为 deadline donor，KASAN 报 use-after-free（patches 1、3，VM 中复现；patch 2 防止链路遍历反复 replenish boosted owner）。
- 睡眠中被 boost 的任务永远不再运行（patch 4，读代码发现+VM 复现）；patch 5 修同一 timer 的第二个 bug。
- 带宽求和可被截断为 32 位（patch 6）。
- 离开调度类再返回的任务可以超额持有或空占带宽（patches 7、9-11）；其中 7/11 修第一系列 dbb46475fc1e、5582a6d907c9 引入的回归，需与这两个 commit 同版本到达。
- 会计重建把 dl server 带宽留在默认 root domain，debugfs 写 fair server 返回 EBUSY（patch 12）。
- 参数变更后任务可保留超过参数允许的 runtime（patches 13、14）。
- 无 rq 锁时清 dl_overrun 可撤销同任务的其它标志（如 dl_throttled）（patch 8）。
- 离线再上线的 CPU 可滞留在旧 root domain 的 cpupri/cpudl 中，RT/DL 任务被错误放置（patch 16，Keisuke 的 v2）。

## 技术方案

系列组成（17 补丁，11 文件 +1352/−93，base 为 tip sched/core `af472be82873`）：

- Juri Lelli（3）：`rtmutex: Do not stop the chain walk early at a deadline task`（链路 walk 不在有 deadline 优先级的 owner 处提前停——donor 变化时 priority/deadline 检查看不见；无特权 FUTEX_LOCK_PI 即可触发 O keeps stale donor → deadline missed 或读已释放内存）、`Do not refill a boosted owner whose donor did not change`（`dl_donor_unchanged()` 判断 priority 与 donor 均未变时跳过 re-enqueue，防止每次链路 walk 都 replenish）、`selftests/sched: Test that an offline CPU stays out of cpudl`。
- Keisuke Nishimura（1，v2 带 Juri 的 Reviewed-by）：`Do not register offline runqueues in cpupri/cpudl`（见 <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-009-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261218-009</a>）。
- Mathieu Desnoyers（13）：其余修复 + `selftests/sched: Test returns and parameter changes in deadline_bw_test`（9 个新用例，对应 6 个修复，每个用例在 tip sched/core 失败、本系列下通过）。

关键工程细节：所有修复带 `Cc: stable`；cover 给出 backport 依赖矩阵（patch 5 需 4、patch 8 需 3、patch 11 需 3+7、backport patch 3 需带 1，backport 1 需带 2；backport dbb46475fc1e/5582a6d907c9 需带 7+11；patches 3/7/11 超 stable 规则 100 行限制）；与 Mathieu 自己的 rtmutex v4 系列在 patch 1 处冲突并给出合并 fixup；作者声明其余 13 个补丁由 LLM coding assistant 在其指导与审查下写成。

## 版本演进与当前进展

*current_version: v1（2026-12-18，`<cover.1797608828.git.mathieu.desnoyers@efficios.com>`，新系列起点）*

- v16→v1：v16 patches 1-10、42、43 改号重排为 1、3-12、13-14；Juri 替换 patch 1/2 的实现（保留链路 walk 与 `rt_mutex_setprio()` 的判断）；新增 patches 2、5、15-17；v16 patch 11 按要求移入 sysrq-n 系列；changelog 与注释按 Juri 意见改为「先结论后锁与返回值」。当晚 23:55 Mathieu 在 v16 线程发拆分公告：其余部分将以 RFC 形式只发 Juri/Peter + lkml Cc（次日已发 v17 51 补丁 RFC，属 12-19 范围）。

## Maintainer 意见与讨论焦点

- 拆分决策本身由 Juri 提案、Peter 同意（本系列由此而生）；Juri 并已要求把 Keisuke 的 16/17 补丁放进本系列（cover 确认携带）。
- patch 6（32 位截断）已带 `Reviewed-by: Juri Lelli`；patch 16（Keisuke v2）已带 Juri 的 `Reviewed-by`。
- 12-18 当天对本系列无新回复（发出于 23:48，接近当天结束）。
- 未解决问题：patch 9 单独使用时仍可超容量准入（持有旧 root domain 带宽的任务），v16 其余部分关闭该场景——拆分后的边界条件在 RFC 系列中继续评审。

## 合入评估

*likelihood=high*。第一系列 17 补丁已证明该路径（Juri 逐补丁 review + Peter 收取）走得通；本系列 15 个修复中 4 个直接来自 Juri、1 个已带 Juri 的 `Reviewed-by`，且 Peter 已对 v16 中对应补丁表示「seem reasonably」。*blocking_issues*：Juri 需对改号后的系列做一轮确认（尤其 patch 1 与其 rtmutex 链路 walk 补丁的实现替换）；与 Mathieu rtmutex v4 系列的 patch 1 冲突需在收取时解决。*next_action*：Juri 节后按 patch 逐个确认，预期经 tip sched/core 收取；stable 回合依赖矩阵已写明。*status=under_review*。

## 效果评估

cover 的测试数据（QEMU guests，base `af472be82873`）：

- patch 15 的 9 个新用例在 tip sched/core 上 4/4 次失败、带本系列每次通过（含 PREEMPT_RT 与否两种 guest）。
- patch 17 测试需 `isolcpus=domain`：无 patch 16 时 2/2 失败；带 patch 16 时 5/5 通过（其中 3 次 PREEMPT_RT）。
- 全量 deadline selftests 在 10 个 5-8 vCPU guest 通过（proxy execution 开/关、PREEMPT_RT、无 CPUSETS、isolcpus、kmemleak 无泄漏、KASAN 无报告）；每 commit 在有/无 `CONFIG_CPUSETS` 下编译零警告，head 通过 PREEMPT_RT+kmemleak+KASAN。

## 我可以参与的点

- kind: testing — cover 已给 4.10 级别的矩阵，但均基于 QEMU；在真实多 socket / 大 NR_CPUS（如 2048+ CPU）系统上验证 patch 6 的 64 位带宽除法场景（`div_u64`）与 cpupri/cpudl 离线路径是明显的补充空间。
- kind: review — patch 1/2 是 rtmutex 链路 walk 的语义改动（`dl_walk` 绕过两个提前退出检查），Peter 点名「patch 1 changes the rtmutex chain walk」需重点审；对 rtmutex 熟悉的人可对照 Mathieu 的 rtmutex v4 系列评审合并 fixup 的正确性。

## 参考链接

- lore thread: https://lore.kernel.org/all/cover.1797608828.git.mathieu.desnoyers@efficios.com/
- v16 拆分公告: https://lore.kernel.org/all/cec52f4d-e697-46e2-a85c-7c2d2b043bd4@efficios.com/
- 第一系列（已合 tip sched/core）: https://lore.kernel.org/all/cover.1795115075.git.mathieu.desnoyers@efficios.com/
- Keisuke v2 补丁: https://lore.kernel.org/all/20261218002507.799120-1-keisuke.nishimura@inria.fr/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-008-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261217-008</a>（v16 进展）、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-009-sched-deadline-do-not-register-offline-runqueues-in-cpupri-c.html">sched-20261218-009</a>（Keisuke cpupri/cpudl）
- tip-bot commit: 未获取到
