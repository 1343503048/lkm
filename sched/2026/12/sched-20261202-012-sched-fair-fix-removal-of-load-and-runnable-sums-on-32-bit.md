# sched/fair: Fix removal of load and runnable sums on 32-bit

## TL;DR

Tim Douglas 发单补丁修 32 位平台 PELT `load_sum`/`runnable_sum` 扣减错误：commit `089d84203ad4` 把 `update_cfs_rq_load_avg()` 的历史负载累积改为用 `cfs_rq->removed` 扣减后，变量 `r` 为 `unsigned long`，在 32 位上 `-r*divider` 是 32 位无符号数再被 `add_positive()` 零扩展为 s64，导致 delta 比正确值大 2^32；对 runnable_sum 相当于衰减前约 90000 units 的 runnable_avg，使 `cpu_util_cfs_boost()` 饱和、schedutil 在几乎空闲的系统上选最高频。修复把 `r` 改为 `s64`（1 行）。Kayra Cizmeci 当日给 `Reviewed-by`，Fixes + Cc stable。

## 背景与问题

- 触发/影响：commit `089d84203ad4 ("sched/fair: Fold the sched_avg update")` 后，`update_cfs_rq_load_avg()` 里 `cfs_rq->removed` 的非零条目以 `-r*divider` 作为 sum delta 扣减：
  ```c
  if (cfs_rq->removed.nr) {
      unsigned long r;
      u32 divider = get_pelt_divider(&cfs_rq->avg);
      ...
  ```
- 在 32 位上 `unsigned long r` 使 `r*divider` 与取负在 32 位内完成，`add_positive()` 再将其零扩展为 s64 delta；对 `0 < r*divider < 2^32`，得到的 delta 比应扣减量大 2^32（`util_sum` 的 u32 更新不受影响）。
- 对 `runnable_sum` 而言该多余量相当于衰减前约 **90000 units** 的 `runnable_avg`。
- 症状：`runnable_avg` 虚高使 `cpu_util_cfs_boost()` 饱和，schedutil 在大部分空闲的系统上选择最高 CPU 频率。作者在 Allwinner R16（Cortex-A7，32 位）上观察到 `runnable_avg` 高达 **342000**，而当时最多只有三个可运行任务。
- `Fixes: 089d84203ad4`；`Cc: stable@vger.kernel.org`。

## 技术方案

单行修复（`kernel/sched/fair.c`，+1/-1）：在 `update_cfs_rq_load_avg()` 中把 `unsigned long r;` 改为 `s64 r;`，使 `-r * divider` 的 delta 在 64 位下计算，再经 `add_positive()` 累加。无其它逻辑改动；`util_sum` 路径保持原样。

```c
 	if (cfs_rq->removed.nr) {
-		unsigned long r;
+		s64 r;
 		u32 divider = get_pelt_divider(&cfs_rq->avg);
```

## 版本演进与当前进展

*current_version: v1（2026-12-02，`<20261201164320.96708-1-me@timdoug.com>`，单补丁）*。当日发出，Kayra Cizmeci 立即给出 `Reviewed-by`；尚无 v2 或维护者收取消息。

## Maintainer 意见与讨论焦点

- **Kayra Cizmeci（reviewer）**：理解并确认问题机理（`unsigned long` 即 u32，`x + (-r)` 在 32 位下被零扩展）并给 `Reviewed-by: Kayra Cizmeci`；无异议。
- **sched/fair 维护者（Peter Zijlstra / Vincent Guittot / Ingo Molnar）**：本日缓存未见回复，尚无 NAK 或明确收取。

## 合入评估

*likelihood=high*。单行、机理清晰、Fixes 指向明确且对应 32 位明显错误（schedutil 几乎空闲却拉最高频），已有 `Reviewed-by` 并打 stable；只需 sched/fair 维护者确认并收取。*blocking_issues*：尚无 sched 维护者表态/合入 commit；需确认是否需调整 commit message 以覆盖所有 32 位架构（如 arm32、x86-32）。*next_action*：维护者 review/ack 并合入，回 stable（`Fixes` 已带）。

## 效果评估

作者在 Allwinner R16（Cortex-A7，32 位）上实测：修复前 `runnable_avg` 高达 **342000**（最多 3 个可运行任务）；打补丁后，同一负载下 73000 个采样中最高 `runnable_avg` 为 **1828**，schedutil 按负载正常调频。属正确性修复，无大规模 benchmark 数据。

## 我可以参与的点

- **testing**：在其他 32 位架构（如 x86-32、arm32 多核、MIPS）复现 `runnable_avg`/`load_sum` 虚高并验证修复，回帖补 `Tested-by`；在启用 schedutil 的 32 位设备上记录频率选择对比。
- **review**：检查 `update_cfs_rq_load_avg()` 中 `r` 改 `s64` 后与 `add_positive()`、`removed.load_sum/runnable_sum/util_sum` 类型的交互，以及是否还有同类 32 位符号/宽度问题（例如其它 `unsigned long` 中间量）。

## 参考链接

- 补丁: https://lore.kernel.org/all/20261201164320.96708-1-me@timdoug.com/
- Kayra Reviewed-by: https://lore.kernel.org/all/aw8LmNqVCR5tb0aG@scheduler.schedules/

---
id: sched-20261202-012
date: '2026-12-02'
subject: "sched/fair: Fix removal of load and runnable sums on 32-bit"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261201164320.96708-1-me@timdoug.com>"
lore_url: "https://lore.kernel.org/all/20261201164320.96708-1-me@timdoug.com/"
authors: [Tim Douglas]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261201164320.96708-1-me@timdoug.com>"
    date: '2026-12-02'
    summary: "把 update_cfs_rq_load_avg() 的 r 由 unsigned long 改为 s64，修 32 位 sum delta 零扩展多 2^32"
    review_outcome: "Kayra Cizmeci 给 Reviewed-by；尚无维护者表态"
upstream_commit: null
fixes_commit: "089d84203ad4"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "尚无 sched/fair 维护者表态/合入 commit"
    - "可确认 commit message 是否覆盖所有 32 位架构"
  next_action: "维护者 review/ack 并合入，回 stable"
contribution_opportunities:
  - kind: testing
    description: "在 x86-32、arm32 多核、MIPS 等 32 位架构复现并验证修复，回帖 Tested-by"
  - kind: review
    description: "检查 r 改 s64 与 add_positive()/removed 字段类型的交互及同类宽度问题"
generated_at: "2026-12-02T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cfs, regression, cpufreq]
---
