---
id: sched-20261210-016
date: '2026-12-10'
subject: 'sched/cache: Update nr_running_avg before testing it in task_cache_work()'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261203073737.2470074-1-hang.zhengyang1010@gmail.com>
lore_url: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
authors:
- Hang Zhengyang
maintainers_involved:
- Tim Chen
current_version: v1
patch_series:
- version: v1
  msgid: <20261203073737.2470074-1-hang.zhengyang1010@gmail.com>
  date: '2026-12-03'
  summary: 拆分 invalid_llc_nr() 为 llc_single_threaded()/exceed_llc_nr()，提前返回仅限单线程/零
    tolerance/exceed_llc_capacity；nr_running_avg 扫描更新后再测 exceed_llc_nr()
  review_outcome: 12-09 Tim Chen 要求直接 get_nr_threads 检查并改 changelog/注释，Chen Yu 给 T-b/R-b
    并提议与 footprint 修复组系列；12-10 Tim 同意组系列想法
upstream_commit: null
fixes_commit: 7b34bb1ca324
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 合并系列的具体组织与正式补丁/版本尚未发出（今日仅同意回复）
  - 由谁发/收取合并后的 patchset 待定
  next_action: Tim/Chen Yu/作者按合并系列计划发出包含本修复的正式 patchset（含命名/changelog/注释改动），随后收取
contribution_opportunities:
- kind: testing
  description: 在更多多 LLC/NUMA 大机器与线程数=LLC CPU 数/略超/骤降场景复测 hackbench 并压测超限扫描开销
- kind: review
  description: 复核合并系列中 get_nr_threads() 检查与 exceed_llc_nr() 在 tolerance 边界、sd_llc_size
    缺失时的语义
- kind: discussion
  description: 讨论与 Jemmy Wong/Jirka footprint patches 合并后的系列结构及 update_avg_scale()
    迟滞改进
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261203-009
- sched-20261208-007
- sched-20261209-002
tags:
- cfs
- load_balance
title: 'sched/cache: Update nr_running_avg before testing it in task_cache_work()'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>：Hang Zhengyang 提交单补丁修复 cache-aware scheduling（`CONFIG_SCHED_CACHE`）的一个逻辑 bug：`task_cache_work()` 在开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 会测试 `grp->nr_running_avg`，但该平均值只在函数末尾扫描后才更新——于是线程突发把平均值推过 LLC 上限后，平均值永远不再更新，进程在回到少量线程后仍持续失去 cache-aware scheduling（`grp->cpu` 保持 -1），直到 exec 或调高 `llc_aggr_tolerance`。修复把 `invalid_llc_nr()` 拆成 `llc_single_threaded()` 与 `exceed_llc_nr()`，只在单线程、`llc_aggr_tolerance` 为零或 `exceed_llc_capacity()` 时提前返回，把 `exceed_llc_nr()` 的检查移到扫描更新平均值之后（本轮 epoch 计入）。附带 KVM 验证数据与 hackbench 开销测试；v1 刚发出，暂无 review 意见。
- <a class="article-ref" href="/lkm/2026/12/08/sched-20261208-007-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261208-007</a>：**两位 Intel 开发者给出反馈并出现更简化的替代实现**。Tim Chen 回复称自己也注意过该 bug 只是尚未发补丁，贴出 diff：开头提前返回只保留 `if (get_nr_threads(p) <= 1)`，把 `update_avg_scale(&grp->nr_running_avg, nr_running)` 移到扫描之后、`invalid_llc_nr()`/`exceed_llc_capacity()` 测试之前，并保留失败时把 `grp->cpu` 置 -1 并返回；不再在开头做 `exceed_llc_capacity()` 快速返回，也删掉拆分出的 `llc_single_threaded()`/`exceed_llc_nr()`。Chen Yu 随后回复：认为可保留 `exceed_llc_capacity()` 作为 fast path（footprint 超限时无需扫描各 CPU），并指出 `invalid_llc_nr()` 已有 `get_nr_threads()` 检查、前面刚做过一次，建议像 Zhengyang 那样避免重复检查；整体「looks good to me」，尤其在 Gengkun `visit_cpu` 优化合入 tip 之后，表示愿意测试影响。本日无正式 v2、无维护者回复。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>：进入实质 review 并获独立验证。Tim Chen 连续回复，表示重新放回该修复后最终会收敛到与 Zhengyang 补丁相同的形态，将直接在此补丁上做小修改推进：① 不要引入「单线程」语义的函数名，直接做 `get_nr_threads()` 检查（是否单线程与 LLC 无关）；建议把 changelog 改写为「Skip the scan when aggregation is not done. The thread count limit is tested after the scan, which updates nr_running_avg.」，并在 `update_avg_scale()` 前加注释 `/* Update nr_running_avg before exceed_llc_nr() uses it */`；② Chen Yu 在 Intel 多 LLC 服务器上用 `hackbench -g 1 --threads --pipe -s 100 -f 20` 复现并验证修复，给出 run-to-run 方差大幅收敛的数据（long run CoV 70%→3%，short run 16%→3%），在 Tim 建议改动应用后给出 `Tested-by` + `Reviewed-by`，并询问 Tim 是否把该修复与解决 Jemmy Wong、Jirka 问题的 footprint patches 合并成一个系列。
- sched-20261210（今天）：**Tim Chen 回复「Yes, I think that's a good idea.」**——赞成该想法（据 12-09 线程上下文，即 Chen Yu 提出的把本修复与 Jemmy Wong、Jirka 的 footprint 修复合并成系列的提议）。本日缓存仅含 Tim 这一句回复，其被回复邮件的正文不在 20261210 缓存中；无新补丁版本、无 v2 发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a> / <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>）Cache-aware scheduling 的每进程周期工作 `task_cache_work()` 负责扫描进程线程分布、更新 `grp->nr_running_avg` 并决定 `grp->cpu`（首选 LLC）。原代码顺序为：① 函数开头调用 `invalid_llc_nr(grp, p, curr_cpu)`，若为真则提前返回并把 `grp->cpu` 置 -1；② 只有通过开头检查，函数才在末尾执行 `update_avg_scale(&grp->nr_running_avg, nr_running)`。而 `invalid_llc_nr()` 同时检查「是否单线程」和「线程数是否超过 LLC 上限（基于 `grp->nr_running_avg` 经 `llc_aggr_tolerance` 放大后与 `per_cpu(sd_llc_size, cpu)` 比较）」。这形成自锁：一旦进程突发一批线程把 `nr_running_avg` 推过上限，下一次调用在开头就被拦截返回，末尾的 `update_avg_scale()` 永远得不到执行，`nr_running_avg` 冻结在高位；即使进程随后回落到 2 个线程也会一直被判定超限，`grp->cpu = -1`，直到进程 exec 或调高 `llc_aggr_tolerance`。该 bug 由 `Fixes: 7b34bb1ca324 ("sched/cache: Skip cache-aware scheduling for single-threaded processes")` 引入。

<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a> 的实际复现场景是 `hackbench -g 1 --threads --pipe -s 100 -f 20`，线程数恰好等于一个 LLC 内的 CPU 数：不开缓存聚合时所有线程通常留在一个 LLC；但若中途 `nr_running_avg` 越过上限、停止更新且 `grp->cpu` 停在 -1，线程会散跨多个 LLC，单次运行可慢到约 10 倍，造成巨大的 run-to-run 方差。Tim Chen 的讨论焦点则是命名与 changelog 语义（是否单线程与 LLC 无关），以及是否与 Jemmy Wong、Jirka 相关 footprint patches 组系列。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a> / <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>）单补丁（`kernel/sched/fair.c`，v1 +28/-8）：把原 `invalid_llc_nr(grp, p, cpu)` 拆为 `llc_single_threaded(p)` 与 `exceed_llc_nr(grp, cpu)`，`invalid_llc_nr()` 保留为二者组合供仍需要完整判断的调用者；`task_cache_work()` 开头提前返回条件改为只检查 `llc_single_threaded(p) || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)`（单线程、`llc_aggr_tolerance` 为零、或线程数绝对超过 LLC 容量），扫描完成后先 `update_avg_scale(&grp->nr_running_avg, nr_running)`，随后再检查 `exceed_llc_nr(grp, curr_cpu)`：超限则把 `grp->cpu` 置 -1 并返回。设计取舍是保留「超限进程每 epoch 重新扫描判定」语义，代价是超限期间每 epoch 多一次扫描；未改 `update_avg_scale()` 的向零舍入（阈值附近可能偏保守，留作独立后续补丁）。

<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-007-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261208-007</a> 中 Tim Chen 的简化版 diff 要点：① 开头只对单线程早退（仍把 `grp->cpu` 置 -1）；② 扫描后、判断 `invalid_llc_nr()` 之前先 `update_avg_scale()`；③ 保留 `invalid_llc_nr() || exceed_llc_capacity()` 的统一拒绝检查；④ 删除函数末尾旧 `update_avg_scale()`。Chen Yu 建议保留 `exceed_llc_capacity()` fast path 并避免重复 `get_nr_threads()` 检查。

<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a> 中 Tim Chen 的修订意见：去掉 `llc_single_threaded()` 这类把单线程与 LLC 绑定的函数名，直接做 `get_nr_threads()` 检查；changelog 改为「Skip the scan when aggregation is not done. The thread count limit is tested after the scan, which updates nr_running_avg.」；在更新平均值处加注释 `/* Update nr_running_avg before exceed_llc_nr() uses it */`。核心算法/顺序不变。今天的回复（Tim 同意合并成系列的想法）属于流程/组合方式调整，无代码改动；具体合并后的系列组织方式未在 20261210 缓存中获取到。

## 版本演进与当前进展

*current_version: v1（2026-12-03，`<20261203073737.2470074-1-hang.zhengyang1010@gmail.com>`，单补丁；今日无新版本）*。

- **v1**（2026-12-03）：发布初始拆分实现与 KVM 测试数据，当日无 review（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）。
- **2026-12-08**：Tim Chen 贴出更简短的版本（开头只查单线程，扫描后先 `update_avg_scale()` 再统一 `invalid_llc_nr() || exceed_llc_capacity()`）；Chen Yu 建议保留 `exceed_llc_capacity()` fast path、去掉重复 `get_nr_threads()` 检查，愿意测试（<a class="article-ref" href="/lkm/2026/12/08/sched-20261208-007-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261208-007</a>）。
- **2026-12-09**：Tim Chen 给出命名/changelog/注释三处小修改意见，表示将基于该补丁直接更新并推进；Chen Yu 在 Intel 多 LLC 服务器复现验证（加 Tim 建议改动后）并给 `Tested-by` + `Reviewed-by`，询问是否与 Jemmy Wong/Jirka 的 footprint 修复合并成系列（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>）。
- **2026-12-10（今天）**：Tim Chen 回复赞同合并成系列的想法（「Yes, I think that's a good idea.」）；尚无正式 v2 或合并系列发出。

## Maintainer 意见与讨论焦点

- **Tim Chen（sched/cache 相关维护者/reviewer）**：12-08 确认自己此前也发现该 bug 并给出简化 diff；12-09 认可问题与修复方向，提出直接 `get_nr_threads()` 检查、changelog 与注释修改；今天回复「Yes, I think that's a good idea.」赞同把本修复与 Jemmy Wong/Jirka 的 footprint 修复合并成一个系列的建议（被回复对象为 Chen Yu 的邮件；具体提议正文不在 20261210 缓存，结合 12-09 上下文推断为组系列提议）。无 NAK。
- **Chen Yu（Intel，测试者/reviewer）**：12-08 认可方向（「looks good to me」），建议保留 `exceed_llc_capacity()` fast path、避免重复 `get_nr_threads()` 检查，并提 Gengkun `visit_cpu` 优化已合入 tip；12-09 独立复现并验证数据显著改善，给 `Tested-by` + `Reviewed-by`，提出将本修复与 footprint patches 合并系列；今日缓存无新发言（被 Tim 回复的是其 12-09 邮件）。
- 未决项：合并后的系列具体划分/由谁发 v2/系列版本号待定；`update_avg_scale()` 舍入/迟滞改进仍留作后续。

## 合入评估

*likelihood=high*。根因明确、修复直接，已获 Tim Chen 方向确认与修改意见、Chen Yu 独立 T-b/R-b 及强复现数据（CoV 70%→3%），且维护者今天同意将其纳入与 footprint 修复合并的系列推进。*blocking_issues*：① 合并系列的具体组织与正式补丁/版本尚未发出（今日仅有同意回复）；② 是否以单补丁还是系列一部分由谁收取待确定；③ `update_avg_scale()` 舍入改进仍未做（非阻塞）。*next_action*：Tim Chen / Chen Yu / Hang Zhengyang 按合并系列计划发出包含本修复的正式 patchset（含 Tim 建议的命名/changelog/注释改动），随后由 sched/cache 维护者收取。

## 效果评估

- **前序（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a> v1 Notes）**：KVM guest 上进程先跑 16 busy 线程 1.5s 再保持 2 busy 线程，用 gdb 读 `nr_running_avg` 与 `grp->cpu`：2x8 cores no-SMT before avg 8、cpu -1 → after avg 2-3、LLC set；2x8 cores SMT2 before avg 7、cpu -1 → after avg 4-5、LLC set。32-CPU guest 上 4 个超限 `hackbench -T` 进程 0.665s → 0.663s（各 15 轮），`task_cache_work()` perf 占比 <0.01%。
- **<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a> 中 Chen Yu（Intel 多 LLC 服务器，`hackbench -g 1 --threads --pipe -s 100 -f 20`，运行时间归一化到 patched 均值，越小越好）**：

| 场景 | before | after |
|------|--------|-------|
| long run | 0.96x - 9.35x (CoV 70%) | 0.98x - 1.03x (CoV 3%) |
| short run | 1.00x - 1.54x (CoV 16%) | 0.95x - 1.03x (CoV 3%) |

  未打补丁时线程通常留在一个 LLC，但部分运行中 `nr_running_avg` 中途越限、停止更新、`grp->cpu` 停在 -1，线程散跨 LLC，单次最慢约 ~10x；打补丁后所有运行保持聚合、结果稳定。数据为 Chen Yu 施加上文 Tim 建议改动后测得。
- 今天无新测试数字。

## 我可以参与的点

- **testing**：在更多多 LLC/NUMA 大机器与不同线程数（如线程数 = LLC CPU 数、略超、骤降）组合下复测 `hackbench`，确认 `nr_running_avg`/`grp->cpu` 恢复与吞吐稳定性；同时压测超限进程每 epoch 扫描开销。
- **review**：复核合并系列中本补丁把 `llc_single_threaded()` 改为直接 `get_nr_threads()` 检查后的提前返回条件（`get_nr_threads(p) <= 1 || !get_sched_cache_scale(1) || exceed_llc_capacity()`）与 `exceed_llc_nr()` 在 `llc_aggr_tolerance` 边界、`sd_llc_size` 缺失时的语义。
- **discussion**：在列表上就「与 Jemmy Wong/Jirka 的 footprint patches 合并后的系列结构」以及 `update_avg_scale()` 是否引入迟滞/四舍五入提供反馈。

## 参考链接

- v1 补丁与测试 Notes: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
- Tim Chen 12-08 简化版 diff: https://lore.kernel.org/all/49399d692c29849e7ebbd6f7ad62b2998a3d1ce1.camel@linux.intel.com/
- Chen Yu 12-08 评审（fast path/去重）: https://lore.kernel.org/all/axfzEOxnMAQkTdNs@chenyu-dev/
- 今天的回复（Tim Chen 赞同组系列）: https://lore.kernel.org/all/592157a0e79076f7496e699ee9c1545f24647e51.camel@linux.intel.com/
- Tim Chen 12-09 回复（倾向在 Zhengyang 补丁加小修改推进）: https://lore.kernel.org/all/f7fd7b71bb878963fb69438ca40c581ed5ad37a2.camel@linux.intel.com/
- Tim Chen 12-09 回复（get_nr_threads 检查、changelog 与注释建议）: https://lore.kernel.org/all/e57f3597691418379b20da7eadf99af76f97ef56.camel@linux.intel.com/
- Chen Yu 12-09 测试数据与 Tested-by/Reviewed-by: https://lore.kernel.org/all/axk0rER59QFx9XWm@chenyu-dev/
- lore thread: https://lore.kernel.org/all/20261203073737.2470074-1-hang.zhengyang1010@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
