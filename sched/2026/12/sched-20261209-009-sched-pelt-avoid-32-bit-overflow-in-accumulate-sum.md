# sched/pelt: avoid 32-bit overflow in accumulate_sum()

## TL;DR

Jingyi Sun 发单补丁修复 PELT `accumulate_sum()` 在 32 位架构上的中间结果溢出：`sa->load_sum`/`sa->runnable_sum` 是 u64，但 `load`/`runnable` 是 `unsigned long`、`contrib` 是 u32，在 32 位内核上 `load * contrib` 与 `runnable * contrib << SCHED_CAPACITY_SHIFT` 先按 32 位计算再拓宽到 u64，导致 `runnable_sum`（`contrib` 达 LOAD_AVG_MAX 47742，`update_hw_load_avg()` 容量 1024 时 `contrib >= 4096` 即约 4ms 就溢出；`h_nr_runnable >= 88` 饱和时也溢出）与 `load_sum`（32 位下 `scale_load_down(w)` 为 no-op、`load * contrib` 溢出）被截断。修复在乘法/移位前把 `load`、`runnable` 强转为 u64。作者在 QEMU ARM32（multi_v7）复现：`delta = 5*1024`、`contrib = 4795`、`load = runnable = 1024` 时 `runnable_sum` 得到 732954624 而非 5027921920（mod 2^32 回绕），加 u64 cast 后与 ARM64 一致。带 `Fixes: 9f68395333ad` 与 `Cc: stable`；v1 刚发出，暂无 review。

## 背景与问题

`accumulate_sum()` 中 `sa->load_sum` 与 `sa->runnable_sum` 是 u64 字段，但参与运算的 `load`、`runnable` 是 `unsigned long`，`contrib` 是 u32：

```c
	sa->load_sum += load * contrib;
	sa->runnable_sum += runnable * contrib << SCHED_CAPACITY_SHIFT;
```

在 32 位架构上，两个右值表达式会先以 32 位 `unsigned long` 求值，再拓宽赋给 u64：

- 对 `runnable_sum`：`contrib` 可达 `LOAD_AVG_MAX`（47742），`SCHED_CAPACITY_SHIFT` 为 10；在 `update_hw_load_avg()` 传入 `capacity = 1024` 时，`contrib >= 4096`（约 4 ms）即溢出 32 位；在 `__update_load_avg_cfs_rq()` 中 `h_nr_runnable >= 88` 且 `contrib` 饱和时也会溢出 32 位。
- 对 `load_sum`：32 位内核上 `scale_load_down(w)` 是 no-op（`NICE_0_LOAD = 1024`），因此 `load * contrib` 也会在 32 位溢出。

复现（作者在 QEMU ARM32，multi_v7）：以 `delta = 5 * 1024`（`contrib = 4795`）、`load = 1024`、`runnable = 1024` 调用 `accumulate_sum()`，`sa->runnable_sum` 得到 732954624，而正确值为 5027921920（按 2^32 回绕）；加上 u64 cast 后 ARM32 结果与 ARM64 一致（5027921920）。

## 技术方案

单补丁改 `kernel/sched/pelt.c`（+2/-2）：

```c
 	if (load)
-		sa->load_sum += load * contrib;
+		sa->load_sum += (u64)load * contrib;
 	if (runnable)
-		sa->runnable_sum += runnable * contrib << SCHED_CAPACITY_SHIFT;
+		sa->runnable_sum += (u64)runnable * contrib << SCHED_CAPACITY_SHIFT;
```

即在乘法与移位前把 `load`、`runnable` 提升为 u64，避免中间算术截断；`util_sum` 行未改（`contrib` 是 u32，`contrib << SCHED_CAPACITY_SHIFT` 仍可能？原补丁只改这两行，按邮件内容记录）。设计上属于最小化类型修正，不改算法；补丁带 `Fixes: 9f68395333ad ("sched/pelt: Add a new runnable average signal")` 与 `Cc: stable@vger.kernel.org`。

## 版本演进与当前进展

*current_version: v1（2026-12-09，`<tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>`，单补丁）*。

- 2026-12-09（今天）：v1 发出，附 ARM32/ARM64 对比数据、QEMU multi_v7 复现方法、`Fixes` 与 `Cc: stable`；本日缓存暂无 review 或维护者回复。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见。补丁内容引出的潜在评审关注点（尚无邮件讨论）：① 为何只对 `load`/`runnable` 强转、`util_sum` 行是否也需要 `(u64)contrib << SCHED_CAPACITY_SHIFT`；② 32 位内核上 PELT 平均值/和值的其它乘法点（如 `decay_load()`）是否存在同类截断；③ 是否值得加 32 位架构回归测试或注释说明。是否有人反对或要求补充数据目前未获取到。

## 合入评估

*likelihood=medium*。根因清晰、修复最小（两行 cast），带 `Fixes` 与 `Cc: stable`，有 ARM32 QEMU 复现与正确性对比；但 v1 尚未获任何 review。*blocking_issues*：尚无 sched/PELT 维护者评审；需确认 `util_sum` 及其他 PELT 乘法路径是否需一并处理。*next_action*：等待维护者/reviewer 评审 v1；作者可补充 32 位实际负载（hackbench、schbench）回归数据与 `util_sum` 分析。

## 效果评估

作者给出的数据来自 QEMU ARM32（multi_v7）直接调用 `accumulate_sum()`：
- 输入：`delta = 5 * 1024`（`contrib = 4795`）、`load = 1024`、`runnable = 1024`。
- 修复前：`sa->runnable_sum = 732954624`（32 位截断后 mod 2^32）。
- 修复后：`sa->runnable_sum = 5027921920`，与 ARM64 一致。

未提供真实 32 位系统上的性能/调度基准数据。影响范围推断为 32 位架构上 PELT `load_sum`/`runnable_sum` 持续失真，可能导致负载/份额计算错误；具体业务影响未量化。

## 我可以参与的点

- **testing**：在 QEMU ARM32（multi_v7）或其它 32 位架构上运行 hackbench/schbench 等负载，对比打补丁前后的 PELT `load_sum`/`runnable_sum`、`util_avg` 跟踪与调度行为，并把数据回帖。
- **review**：核对 `accumulate_sum()` 中 `util_sum` 行与 `decay_load()` 等其它 PELT 乘法/移位点是否存在同类 32 位截断；确认 `(u64)runnable * contrib << SCHED_CAPACITY_SHIFT` 的运算符优先级与语义。
- **extend**：补充 32 位 PELT 溢出回归测试或添加注释/文档说明，并可扩展到其它 32 位架构验证。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com/
- lore thread: https://lore.kernel.org/all/tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261209-009
date: '2026-12-09'
subject: "sched/pelt: avoid 32-bit overflow in accumulate_sum()"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>"
lore_url: "https://lore.kernel.org/all/tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com/"
authors: [Jingyi Sun]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<tencent_27B5849FC2B8DFEA5E57F80B2DC14BA3410A@qq.com>"
    date: '2026-12-09'
    summary: "accumulate_sum() 中 load/runnable 乘法与移位前强转 u64，避免 32 位架构中间结果溢出截断"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "9f68395333ad"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v1 刚发出，尚无 sched/PELT 维护者 review"
    - "需确认 util_sum 行与其他 PELT 乘法路径是否有同类 32 位溢出"
  next_action: "等待维护者评审，按需补充 32 位实际负载数据与 util_sum 分析"
contribution_opportunities:
  - kind: testing
    description: "在 QEMU ARM32 或其它 32 位架构跑 hackbench/schbench，对比 PELT sums/util_avg 与调度行为"
  - kind: review
    description: "核对 util_sum 行与 decay_load 等其它 PELT 乘法点是否需同样 cast，以及移位优先级语义"
  - kind: extend
    description: "补充 32 位 PELT 溢出回归测试或注释，扩展到其它 32 位架构验证"
generated_at: "2026-12-09T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs]
---
