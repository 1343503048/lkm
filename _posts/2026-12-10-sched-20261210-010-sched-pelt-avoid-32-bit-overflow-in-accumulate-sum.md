---
id: sched-20261210-010
date: '2026-12-10'
subject: 'sched/pelt: Avoid 32-bit overflow in accumulate_sum()'
subsystem: sched
type: bug
status: merged_tip
severity: medium
thread_root_msgid: <tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>
lore_url: https://lore.kernel.org/all/tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com/
authors:
- Jingyi Sun
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>
  date: '2026-12-09'
  summary: accumulate_sum() 中 load/runnable 乘法与移位前强转 u64，避免 32 位架构中间结果溢出截断
  review_outcome: 12-10 tip-bot 通知已合入 tip/sched/urgent（da4a6f99fd04，Committer Peter
    Zijlstra）；Fixes + Cc stable
upstream_commit: da4a6f99fd04a91f5e27b829668a726df8bbf376
fixes_commit: 9f68395333ad
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 sched/urgent 进入主线与 stable 回合；可视需要评估 util_sum 及其他 PELT 乘法路径同类截断
contribution_opportunities:
- kind: testing
  description: 在 QEMU ARM32/其它 32 位架构跑 hackbench/schbench，对比 PELT sums/util_avg 与调度行为并验证
    tip/stable 版本
- kind: review
  description: 检查 util_sum 行与 decay_load 等其它 PELT 乘法/移位点的同类 32 位截断
- kind: extend
  description: 补充 32 位 PELT 溢出回归测试或注释，扩展到其它 32 位架构验证
- kind: discussion
  description: 协助回答 32 位架构其它整数截断点是否需一并修复
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261209-009
tags:
- cfs
title: 'sched/pelt: Avoid 32-bit overflow in accumulate_sum()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-009-sched-pelt-avoid-32-bit-overflow-in-accumulate-sum.html">sched-20261209-009</a>：Jingyi Sun 发单补丁修复 PELT `accumulate_sum()` 在 32 位架构上的中间结果溢出：`sa->load_sum`/`sa->runnable_sum` 是 u64，但 `load`/`runnable` 是 `unsigned long`、`contrib` 是 u32，在 32 位内核上 `load * contrib` 与 `runnable * contrib << SCHED_CAPACITY_SHIFT` 先按 32 位计算再拓宽到 u64，导致 `runnable_sum`（`contrib` 达 LOAD_AVG_MAX 47742，`update_hw_load_avg()` 容量 1024 时 `contrib >= 4096` 即约 4ms 就溢出；`h_nr_runnable >= 88` 饱和时也溢出）与 `load_sum`（32 位下 `scale_load_down(w)` 为 no-op、`load * contrib` 溢出）被截断。修复在乘法/移位前把 `load`、`runnable` 强转为 u64。作者在 QEMU ARM32（multi_v7）复现：`delta = 5*1024`、`contrib = 4795`、`load = runnable = 1024` 时 `runnable_sum` 得到 732954624 而非 5027921920（mod 2^32 回绕），加 u64 cast 后与 ARM64 一致。带 `Fixes: 9f68395333ad` 与 `Cc: stable`；v1 刚发出，暂无 review。
- sched-20261210（今天）：**tip-bot2 通知该补丁已合入 `tip/sched/urgent`**——commit `da4a6f99fd04a91f5e27b829668a726df8bbf376`（Author Jingyi Sun，AuthorDate 2026-12-09 20:55:44 +08:00；Committer Peter Zijlstra，CommitterDate 2026-12-10 09:30:04 +01:00），commit message 复述 32 位溢出条件、QEMU ARM32 multi_v7 观测数据（`delta = 5 * 1024`、`contrib = 4795`、`load = runnable = 1024` 时 `sa->runnable_sum` 为 732954624 而非 5027921920，加 cast 后与 ARM64 一致），带 `Fixes: 9f68395333ad ("sched/pelt: Add a new runnable average signal")`、`Cc: stable@vger.kernel.org` 与 Peter Zijlstra 的 Signed-off-by。补丁本身 1 file changed, 2 insertions(+), 2 deletions(-)。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-009-sched-pelt-avoid-32-bit-overflow-in-accumulate-sum.html">sched-20261209-009</a>）`accumulate_sum()` 中 `sa->load_sum` 与 `sa->runnable_sum` 是 u64 字段，但参与运算的 `load`、`runnable` 是 `unsigned long`，`contrib` 是 u32：

```c
	sa->load_sum += load * contrib;
	sa->runnable_sum += runnable * contrib << SCHED_CAPACITY_SHIFT;
```

在 32 位架构上，两个右值表达式会先以 32 位 `unsigned long` 求值，再拓宽赋给 u64：

- 对 `runnable_sum`：`contrib` 可达 `LOAD_AVG_MAX`（47742），`SCHED_CAPACITY_SHIFT` 为 10；在 `update_hw_load_avg()` 传入 `capacity = 1024` 时，`contrib >= 4096`（约 4 ms）即溢出 32 位；在 `__update_load_avg_cfs_rq()` 中 `h_nr_runnable >= 88` 且 `contrib` 饱和时也会溢出 32 位。
- 对 `load_sum`：32 位内核上 `scale_load_down(w)` 是 no-op（`NICE_0_LOAD = 1024`），因此 `load * contrib` 也会在 32 位溢出。

复现（作者在 QEMU ARM32，multi_v7）：以 `delta = 5 * 1024`（`contrib = 4795`）、`load = 1024`、`runnable = 1024` 调用 `accumulate_sum()`，`sa->runnable_sum` 得到 732954624，而正确值为 5027921920（按 2^32 回绕）；加上 u64 cast 后 ARM32 结果与 ARM64 一致（5027921920）。tip-bot commit message（今天）原样引用同一复现与数值。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-009-sched-pelt-avoid-32-bit-overflow-in-accumulate-sum.html">sched-20261209-009</a>）单补丁改 `kernel/sched/pelt.c`（+2/-2）：

```c
 	if (load)
-		sa->load_sum += load * contrib;
+		sa->load_sum += (u64)load * contrib;
 	if (runnable)
-		sa->runnable_sum += runnable * contrib << SCHED_CAPACITY_SHIFT;
+		sa->runnable_sum += (u64)runnable * contrib << SCHED_CAPACITY_SHIFT;
```

即在乘法与移位前把 `load`、`runnable` 提升为 u64，避免中间算术截断；`util_sum` 行未改（`contrib << SCHED_CAPACITY_SHIFT` 的行按原补丁只改这两行）。设计属于最小化类型修正，不改算法；补丁带 `Fixes: 9f68395333ad ("sched/pelt: Add a new runnable average signal")` 与 `Cc: stable@vger.kernel.org`。今天 tip-bot2 通知显示该补丁已由 Peter Zijlstra 收取并进入 `tip/sched/urgent`。

## 版本演进与当前进展

*current_version: v1（2026-12-09，`<tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>`，单补丁）*。

- 2026-12-09：v1 发出；作者附 ARM32/ARM64 对比数据、QEMU multi_v7 复现方法、`Fixes` 与 `Cc: stable`；当日无 review（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-009-sched-pelt-avoid-32-bit-overflow-in-accumulate-sum.html">sched-20261209-009</a>）。
- **2026-12-10（今天）**：tip-bot2 通知 commit `da4a6f99fd04a91f5e27b829668a726df8bbf376` 已合入 `tip/sched/urgent`（AuthorDate 2026-12-09 20:55:44 +08:00，Committer Peter Zijlstra，CommitterDate 2026-12-10 09:30:04 +01:00）；`Fixes`/`Cc: stable` 保留。补丁进入 tip 分支。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：作为 Committer 收取补丁进入 `tip/sched/urgent`（其 Signed-off-by 出现在 tip-bot commit message 中），无公开反对意见；本日缓存中未见其单独回复正文。
- 本日缓存无其他 reviewer 的讨论或分歧；n/a 无 NAK。
- 遗留观察点（前日文章提出、尚未见邮件讨论）：`util_sum` 行是否也需 `(u64)contrib << SCHED_CAPACITY_SHIFT`、其他 PELT 乘法点（如 `decay_load()`）是否有同类截断——不影响本补丁已合入事实。

## 合入评估

*likelihood=merged*。补丁已以 commit `da4a6f99fd04a91f5e27b829668a726df8bbf376` 合入 `tip/sched/urgent`（`*merged_branch=tip/sched/urgent*`），带 `Fixes: 9f68395333ad` 与 `Cc: stable@vger.kernel.org`，问题与修复均明确。*blocking_issues*：无。*next_action*：跟踪该修复随 `sched/urgent` 进入主线与 stable 回合；如需可另发补丁处理 `util_sum` 或其他 PELT 乘法路径的潜在同类截断。

## 效果评估

- 作者给出的数据来自 QEMU ARM32（multi_v7）直接调用 `accumulate_sum()`：
  - 输入：`delta = 5 * 1024`（`contrib = 4795`）、`load = 1024`、`runnable = 1024`。
  - 修复前：`sa->runnable_sum = 732954624`（32 位截断后 mod 2^32）。
  - 修复后：`sa->runnable_sum = 5027921920`，与 ARM64 一致。
- 未提供真实 32 位系统上的性能/调度基准数据；commit message 补充说明 `runnable_sum` 的溢出阈值（`update_hw_load_avg()` capacity=1024 时 `contrib >= 4096` 约 4ms；`h_nr_runnable >= 88` 饱和时）与 `load_sum` 在 `scale_load_down(w)` no-op 时也会溢出。影响范围为 32 位架构 PELT `load_sum`/`runnable_sum` 失真，业务影响未量化。

## 我可以参与的点

- **testing**：在 QEMU ARM32（multi_v7）或其它 32 位架构上运行 hackbench/schbench 等负载，对比打补丁前后 PELT `load_sum`/`runnable_sum`、`util_avg` 跟踪与调度行为，验证合入 tip 版本在真实负载下无副作用；同时检验 `tip/sched/urgent` 进入主线后的 stable 分支。
- **review**：检查 `accumulate_sum()` 中 `util_sum` 行与 `decay_load()` 等其它 PELT 乘法/移位点是否有同类 32 位截断，必要时发后续小补丁。
- **extend**：补充 32 位 PELT 溢出回归测试或注释说明，并扩展验证到其他 32 位架构（如 MIPS/RISC-V 32 位若存在）。
- **discussion**：在列表上协助回答 32 位架构上其它整数截断点是否值得一并修复。

## 参考链接

- v1 补丁（原线程）: https://lore.kernel.org/all/tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com/
- tip-bot2 合入通知（今天）: https://lore.kernel.org/all/179689255521.2286038.11233679348334571825.tip-bot2@tip-bot2/
- tip Gitweb: https://git.kernel.org/tip/da4a6f99fd04a91f5e27b829668a726df8bbf376
- stable backport: 未获取到
