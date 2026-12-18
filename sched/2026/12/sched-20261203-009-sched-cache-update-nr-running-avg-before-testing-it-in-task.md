# sched/cache: Update nr_running_avg before testing it in task_cache_work()

## TL;DR

Hang Zhengyang 提交单补丁修复 cache-aware scheduling（`CONFIG_SCHED_CACHE`）的一个逻辑 bug：`task_cache_work()` 在开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 会测试 `grp->nr_running_avg`，但该平均值只在函数末尾扫描后才更新——于是线程突发把平均值推过 LLC 上限后，平均值永远不再更新，进程在回到少量线程后仍持续失去 cache-aware scheduling（`grp->cpu` 保持 -1），直到 exec 或调高 `llc_aggr_tolerance`。修复把 `invalid_llc_nr()` 拆成 `llc_single_threaded()` 与 `exceed_llc_nr()`，只在单线程、`llc_aggr_tolerance` 为零或 `exceed_llc_capacity()` 时提前返回，把 `exceed_llc_nr()` 的检查移到扫描更新平均值之后（本轮 epoch 计入）。附带 KVM 验证数据与 hackbench 开销测试；v1 刚发出，暂无 review 意见。

## 背景与问题

Cache-aware scheduling 的每进程周期工作 `task_cache_work()` 负责扫描进程线程分布、更新 `grp->nr_running_avg` 并决定 `grp->cpu`（首选 LLC）。当前代码顺序为：

1. 函数开头调用 `invalid_llc_nr(grp, p, curr_cpu)`，若为真则提前返回，并把 `grp->cpu` 置 -1；
2. 只有通过了开头的检查，函数才在末尾执行 `update_avg_scale(&grp->nr_running_avg, nr_running)`。

而 `invalid_llc_nr()` 的实现同时检查「是否单线程」和「线程数是否超过 LLC 上限（基于 `grp->nr_running_avg` 经 `llc_aggr_tolerance` 放大后与 `per_cpu(sd_llc_size, cpu)` 比较）」。这形成自锁：一旦进程突发一批线程把 `nr_running_avg` 推过上限，下一次调用在开头就被 `invalid_llc_nr()` 拦截并返回，末尾的 `update_avg_scale()` 永远得不到执行，`nr_running_avg` 冻结在高位；即使进程随后回落到 2 个线程，也会一直被判定超限，失去 cache-aware scheduling（`grp->cpu = -1`），直到进程 exec 或用户调高 `llc_aggr_tolerance`。

该 bug 由 `Fixes: 7b34bb1ca324 ("sched/cache: Skip cache-aware scheduling for single-threaded processes")` 引入，影响采用 `CONFIG_SCHED_CACHE` 的机器上曾出现多线程突发的中小并行度进程的缓存亲和性调度。

## 技术方案

单补丁（`kernel/sched/fair.c`，+28/-8）：

- 把原 `invalid_llc_nr(grp, p, cpu)` 拆为两个函数：
  - `static inline bool llc_single_threaded(struct task_struct *p)`：`return get_nr_threads(p) <= 1;`
  - `static bool exceed_llc_nr(struct sched_cache_group *grp, int cpu)`：沿用原有按 `llc_aggr_tolerance` 缩放 `per_cpu(sd_llc_size, cpu)` 后与 `grp->nr_running_avg`（实际由 `fits_llc_nr()` 比较线程数与 LLC CPU 数）的逻辑。
  - `invalid_llc_nr()` 保留为二者组合（单线程直接 true，否则 `exceed_llc_nr()`），供仍需要完整判断的调用者使用。
- `task_cache_work()` 开头的提前返回条件改为只检查 `llc_single_threaded(p) || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)`（即单线程、`llc_aggr_tolerance` 为零、或进程线程数绝对超过 LLC 容量上限），并加注释说明「Don't scan for what can't be aggregated anyway. The number of active threads is only known after the scan, see below.」。
- 扫描完成后先执行 `update_avg_scale(&grp->nr_running_avg, nr_running)`，随后再检查 `exceed_llc_nr(grp, curr_cpu)`：若超限则把 `grp->cpu` 置 -1 并返回；这样超限进程每个 epoch 都会扫描并更新平均值，且上限判断包含当前 epoch 的样本，进程回落后能恢复到首选 LLC。
- 设计取舍：作者明确保留了这项检查的「每 epoch 重新判定」语义（超限进程不再被跳过扫描），代价是超限期间每 epoch 多一次扫描；作者在 Notes 说明性能开销可忽略（见效果评估）。未改动的部分：`update_avg_scale()` 每步向零舍入，在阈值附近平均值会停留在原侧（如 SMT2 下突发后剩 5 线程仍被排除），作者认为若改成四舍五入会在阈值附近频繁翻转、需要迟滞机制，留作独立后续补丁。

## 版本演进与当前进展

*current_version: v1（2026-12-03，`<20261203073737.2470074-1-hang.zhengyang1010@gmail.com>`，单补丁）*。

- 2026-12-03（今天）：v1 发出，带 `Fixes: 7b34bb1ca324`、测试 Notes 与 diff（基于 `tip/sched/core 74ce3843347b`）；本日缓存未见 review 意见或维护者回复。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见，讨论焦点尚未形成。作者在 Notes 中主动说明了两点设计边界供评审关注：① 未改 `update_avg_scale()` 的向零舍入行为（阈值附近可能偏保守，改变需要迟滞与单独补丁）；② 作者声明用 Claude Code 发现问题、写补丁并运行测试，本人 review 过补丁。作者未做大规模机器测试，也自述「I could not test a large machine」，这可能是后续评审追问点。

## 合入评估

*likelihood=medium*。问题定位清晰、根因与修复逻辑直接（提前返回条件与平均值更新顺序的错位），带 `Fixes` 标签与 KVM 功能验证、开销测试数据（hackbench 0.665s→0.663s，`task_cache_work()` perf 占比 <0.01%），改动局限在 `kernel/sched/fair.c` 的 cache-aware 调度路径；但 v1 尚未获任何 review，`update_avg_scale()` 舍入/迟滞问题与大规模机器验证为已知缺口。

*blocking_issues*：
- 尚无 review 意见（需 cache-aware scheduling 相关维护者/原 `7b34bb1ca324` 作者评审）；
- 大规模机器（多 LLC、NUMA）未测试；
- 超限进程每 epoch 扫描的开销在超大进程/超大 LLC 下的影响未量化（只测了 32-CPU guest 与 4 个 hackbench 进程）。

*next_action*：等待维护者/reviewer 评审 v1，作者按意见补充大规模测试或调整实现；若评审认可，可连同作者提到的 `update_avg_scale()` 迟滞改进作为后续补丁。

## 效果评估

作者在补丁 Notes 中给出测试数据（`tip/sched/core 74ce3843347b`，KVM guest 带 debug kernel；进程先跑 16 个 busy 线程 1.5s，随后保持 2 个 busy 线程；用 gdb 读 `nr_running_avg` 与 `grp->cpu`，各两次）：

| guest | before | after |
|---|---|---|
| 2 x 8 cores, no SMT | avg 8, cpu -1 | avg 2-3, LLC set |
| 2 x 8 cores, SMT2 | avg 7, cpu -1 | avg 4-5, LLC set |

开销：32-CPU guest 上 4 个超限的 `hackbench -T` 进程耗时 0.665s（修复前）vs 0.663s（修复后），各 15 轮；`task_cache_work()` 在 perf 中占比 <0.01%。作者未测试大型机器，也未给出实际业务负载收益数据。

## 我可以参与的点

- **testing**：在多 LLC/NUMA 的大规模机器上复现「突发线程后回落」场景，测量修复前后 `nr_running_avg` 收敛、`grp->cpu` 恢复与对应业务吞吐/延迟（例如 MariaDB/OLTP 线程池扩容-缩容），并把数据回帖；同时压测超限期间每 epoch 扫描对超大进程（数百线程）的开销。
- **review**：核对新提前返回条件（`llc_single_threaded(p) || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)`）与 `exceed_llc_nr()` 在 `llc_aggr_tolerance` 为 0/边界值、`sd_llc_size` 缺失等情形下的语义，以及 `invalid_llc_nr()` 保留后各调用点是否仍有需要的调用者。
- **new_patch**：跟进作者提到的 `update_avg_scale()` 舍入改进——设计带迟滞的平均值更新（例如四舍五入 + 单调滞回阈值），在阈值附近避免频繁翻转并提交为独立后续补丁。

## 参考链接

- v1 补丁与测试 Notes: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
- 修复的引入提交（补丁正文 Fixes 指向）: 7b34bb1ca324（"sched/cache: Skip cache-aware scheduling for single-threaded processes"，hash 取自补丁正文）
- lore thread: 同上 v1 链接
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261203-009
date: '2026-12-03'
subject: "sched/cache: Update nr_running_avg before testing it in task_cache_work()"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261203073737.2470074-1-hang.zhengyang1010@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/"
authors: [Hang Zhengyang]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261203073737.2470074-1-hang.zhengyang1010@gmail.com>"
    date: '2026-12-03'
    summary: "拆分 invalid_llc_nr() 为 llc_single_threaded()/exceed_llc_nr()，提前返回仅限单线程/零 tolerance/exceed_llc_capacity；nr_running_avg 扫描更新后再测 exceed_llc_nr()"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "7b34bb1ca324"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无 review 意见"
    - "未在大型机器（多 LLC/NUMA）测试"
    - "超限进程每 epoch 扫描开销在超大进程/大 LLC 下未量化"
  next_action: "等待维护者/reviewer 评审 v1，补充大规模机器测试；可追加减 update_avg_scale 迟滞的后续补丁"
contribution_opportunities:
  - kind: testing
    description: "多 LLC/NUMA 大机器复现突发-回落场景，测 nr_running_avg/grp->cpu 恢复与业务吞吐延迟，并压测超限扫描开销"
  - kind: review
    description: "核对提前返回条件与 exceed_llc_nr() 在 tolerance 边界、sd_llc_size 缺失等情形的语义及 invalid_llc_nr 保留必要性"
  - kind: new_patch
    description: "为 update_avg_scale() 设计带迟滞的舍入改进并作为独立后续补丁提交"
generated_at: "2026-12-03T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs, load_balance]
---
