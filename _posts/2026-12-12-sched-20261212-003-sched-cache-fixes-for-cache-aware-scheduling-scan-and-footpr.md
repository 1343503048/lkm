---
id: sched-20261212-003
date: '2026-12-12'
subject: 'sched/cache: Fixes for Cache-Aware Scheduling scan and footprint'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1796981894.git.yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
authors:
- Hang Zhengyang
- Chen Yu
- Jemmy Wong
- Tim Chen
maintainers_involved:
- Tim Chen
current_version: v1
patch_series:
- version: v1
  msgid: <cover.1796981894.git.yu.c.chen@intel.com>
  date: '2026-12-12'
  summary: 6 补丁：patch 1 修 task_cache_work 提前返回/平均值冻结；2 原子化 footprint；3 每 NUMA placement
    更新一次；4 exec 移除旧 group footprint；5 hint fault 即时记账；6 第二 sweep 前 RSS 作 footprint
    下限
  review_outcome: Jirka 承诺下周测试；Tim 同意显式检查 llc==0 并称 Shrikanth PowerPC cacheinfo 系列将消除问题；Shrikanth
    质疑 scale/拓扑；作者尚未回复
upstream_commit: null
fixes_commit: 7b34bb1ca324
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched 维护者正式 review 与 Jirka 下周测试结果
  - PowerPC/零 LLC 是否显式 if (!llc) return true 或等待 Shrikanth cacheinfo 系列未定
  - Shrikanth 对 Jirka 报告 scale 值的疑问未澄清
  - patch 2/3 原子化/单次更新的性能影响仅作者主观描述，无公开 benchmark
  - update_avg_scale() 舍入/迟滞改进留待 follow-up
  next_action: Jirka 下周完成 review 与 x86/POWER9 测试；Tim Chen/Chen Yu 决定显式零 LLC 检查并回应
    Shrikanth 的 scale 问题；等待 sched 维护者评审
contribution_opportunities:
- kind: testing
  description: 在 POWER9/其它零 llc_bytes 平台验证 RSS floor 与 if (!llc) return true 的等价性，澄清
    scale/拓扑并回帖数据
- kind: testing
  description: 在多 LLC/NUMA 大机型复测 hackbench 线程突发-回落与 NAS MG 首 4.4s RSS floor 行为
- kind: review
  description: 审 patch 5 footprint_window 与 patch 4 旧 group 减法在并发/exit/exec 下是否重复扣减，patch
    6 rss 字段的并发可见性
- kind: discussion
  description: 推进 if (!llc) return true 与 Shrikanth PowerPC cacheinfo 系列的共存/先后方案
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 12
related_articles:
- sched-20261109-016
- sched-20261118-018
- sched-20261203-009
- sched-20261209-002
- sched-20261211-001
tags:
- load_balance
- numa_balancing
- cfs
- perf
- regression
title: 'sched/cache: Fixes for Cache-Aware Scheduling scan and footprint'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>：Jemmy Wong 修 `sched_cache_exec_mmap()` 记账遗漏——exec 换 cache group 后旧 group 的 footprint 只在 exit 路径减；多轮演进确定 footprint 转 `atomic_long_t`、去 clamp、placement pass 只更新一次；Chen Yu 给 Reviewed-by + Tested-by 并提议并入其 prctl 系列，Jemmy 同意。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>：Chen Yu 在 cache-aware scheduling v4（22 补丁）中提出 patch 17/22：对 RSS 超过 LLC 容量的 memory-heavy 进程暂停 cache-aware 聚合，改用 RSS/足迹门控；Red Hat（Jirka Hladky / Phil Auld）复测确认修复 VM 用例 20% 打包收益回归（默认容差 22.47s vs 21.81s），代价是约 16s 启动延迟（非永久）；方向获认可，但累积/迟滞策略待落地。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>：Hang Zhengyang 提交单补丁修复 `task_cache_work()` 逻辑 bug——开头 `invalid_llc_nr()` 提前返回却依赖只在末尾更新的 `nr_running_avg`，线程突发越限后平均值冻结、进程永久失去 cache-aware scheduling；修复拆分 `invalid_llc_nr()`、把 `exceed_llc_nr()` 移到扫描更新平均值之后；v1 无 review。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>：Tim Chen 要求去掉 `llc_single_threaded()` 命名直接做 `get_nr_threads()` 检查并改 changelog/注释；Chen Yu 在 Intel 多 LLC 服务器以 `hackbench -g 1 --threads --pipe -s 100 -f 20` 复现验证并给 `Tested-by`+`Reviewed-by`，给出 long run CoV 70%→3%、short run 16%→3% 的方差收敛数据；Tim 表示会直接在该补丁上加小修改推进。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>：Jirka Hladky 节后追问进展并汇总 11 月收敛结论——RSS bound（Fix 1）+ within-sweep fault 累积（Fix 2）合用后 NAS MG D 1x64 从 +58% 降到 +0.3%、MG C 1x4 从 +28% 降到 -0.2%；Tim Chen 回复正在整理干净版本，会把 RSS bound 与其它 footprint estimation 修复合成一个系列发出并 CC Jirka。
- sched-20261212（今天）：**Chen Yu 发出 6 补丁合并系列 `[PATCH 0/6] sched/cache: Fixes for Cache-Aware Scheduling scan and footprint`**，正是昨日 Tim Chen 承诺的合并系列：Hang Zhengyang 的 patch 1（scan 修复）、Chen Yu 的 patch 2/3（footprint 原子化 + 每 NUMA placement 更新一次）、Jemmy Wong 的 patch 4（exec 时移除旧 group footprint）、Tim Chen 的 patch 5/6（hint fault 即时记账 + 第二 NUMA sweep 前用 RSS 作 footprint 下限）。Jirka Hladky 回复会在下周开始 review/testing；随后他在 patch 6 线程指出 **RSS floor 顺带堵上了 PowerPC 的 fail-open 漏洞**——POWER9 上 `llc_bytes` 恒为 0，原来零 footprint 任务满足 `0 < 0` 反而允许聚合，`stress-ng sem` 回退 29%（34.1→26.8 M ops/s），RSS floor 让 CAS 在 POWER 上实际关闭，符合拓扑注释「disabled on PowerPC for now」的意图；他问是否应在 `exceed_llc_capacity()` 显式 `if (!llc) return true`，并表示可提供 POWER9 ic922 测试数据。**Tim Chen** 同意加显式零 cache size 检查，并指出 Shrikanth 正推进让 PowerPC 正确报告 LLC size 的系列，落地后该问题应消失。**Shrikanth Hegde** 则质疑 Jirka 的 scale 值：若 `scale==1`，`fits_llc_nr()` 几乎总判超限、本就不该聚合，要求提供 lscpu/topology 与 scale 值；本日缓存未见 Jirka 的进一步回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>）

Cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但实测暴露了三类问题：

1. **活跃线程扫描 bug（patch 1）**：`task_cache_work()` 开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 会测试 `grp->nr_running_avg`，平均值却只在函数末尾扫描后才更新——线程突发把平均值推过 LLC 上限后，下一次在开头被拦截，`update_avg_scale()` 永远不执行，平均值冻结；进程回落到少量线程后仍持续失去 cache-aware scheduling（`grp->cpu = -1`），直到 exec 或调高 `llc_aggr_tolerance`。在 Intel 多 LLC 服务器上以 `hackbench -g 1 --threads --pipe -s 100 -f 20`（线程数等于一个 LLC 的 CPU 数）复现时，单次运行可慢约 10 倍，run-to-run 方差巨大（long run CoV 70%、1.00x–9.35x）。
2. **exec 遗留 footprint（patch 4）**：`exec` 切换 cache group 时没有从旧 group 减去任务足迹；带 `CLONE_VM` 无 `CLONE_THREAD` 的任务在 `de_thread()` 后仍保留旧 mm/group，未衰减的贡献会抑制 cache-aware 聚合（Jemmy Wong 报告）。
3. **memory-heavy 进程 footprint 估计错误（patch 5/6）**：Jirka Hladky 报告 NAS MG Class D（112 线程）在双路 Sierra Forest 上开 CAS 反而慢 65%，根因是 CAS footprint 在测试期间一直报 0——完整 VMA list sweep 对 NAS MG 需 30–40 秒（超过测试时长），footprint 只在整个 sweep 完成后才在 `task_numa_placement()` 更新，期间 NAS MG 被限制在一个 socket 上打满；即使加入 within-sweep 累积（patch 5），NUMA hint fault 仍只在 scanner 置 PTE 无效后触发，NAS MG 的 NUMA-fault footprint 约到 4.4s 才超过 LLC size，这 4.4 秒内仍被限制在单 socket；patch 6 在第二次 sweep（`mm->numa_scan_seq >= 2`）前用 RSS 作为 footprint 下限，因为 RSS 对内存足迹反应快得多。
4. **PowerPC fail-open（今日新增发现）**：POWER9 的 `get_effective_llc_bytes()` 返回 0（PowerPC 不用通用 cacheinfo 框架），容量检查 `llc_bytes * scale < footprint * PAGE_SIZE` 在 `llc_bytes==0`、footprint>0 时为真（拒绝聚合），但 footprint 为 0 时为假（允许聚合）——从不触发 NUMA fault 的 `stress-ng sem` 正好 footprint 为 0，在 IBM ic922（2-socket POWER9、SMT4）上回退 29%；RSS floor 让每个常驻进程对零 LLC 都呈正 footprint，从而实际关闭 CAS。缺陷同样存在于 x86 的零 fault 任务，只是 PowerPC 让零估计窗口永久存在。

## 技术方案

系列基于 `sched/core` commit `5be296f11133`（"sched/numa: Only pick a fair task as a swap partner"），只改 `include/linux/sched.h` 与 `kernel/sched/fair.c`（6 补丁 +210/−58）：

- **1/6 `sched/cache: Update nr_running_avg before testing it in task_cache_work()`**（Hang Zhengyang，保留 Chen Yu 的 Reviewed-by/Tested-by 与 `Fixes: 7b34bb1ca324`）：把 `invalid_llc_nr()` 拆成 `exceed_llc_nr()` 与 `invalid_llc_nr()`；`task_cache_work()` 开头仅在 `get_nr_threads(p) <= 1 || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)` 时提前返回（按 Tim Chen 意见直接做 `get_nr_threads()` 检查、不再包 `llc_single_threaded()`）；扫描后先 `update_avg_scale(&grp->nr_running_avg, nr_running)`（带注释），再测 `exceed_llc_nr()`，超限则把 `grp->cpu` 置 -1 并返回；超限进程每 epoch 仍扫描，扫描经 `953f9fc86e54` 优化只访问近期运行 CPU，开销可忽略。
- **2/6 `sched/cache: Make the cache group footprint atomic`**（Chen Yu）：`sched_cache_group->footprint` 从 `unsigned long` 改 `atomic_long_t`；`exceed_llc_capacity()`、`mm_init_sched()`、`sched_cache_exit_mm()`、`task_numa_placement()` 的 `READ_ONCE/WRITE_ONCE` 与 clamp 逻辑改为 `atomic_long_read/set/add/sub()`，关闭多线程并发更新丢更新与负向回绕；作者称原子化后写入频率仍低（每次 NUMA placement 一次，受 scan interval 与 sweep 时间双重限制），4 LLC/node 的 hackbench/redis 无明显差异。
- **3/6 `sched/cache: Update the cache group footprint once per NUMA placement`**（Chen Yu）：把 `task_numa_placement()` 循环内每个 node/fault type 的 `atomic_long_add(diff, ...)` 移到函数末尾，新增 `sched_cache_footprint_add()` 一次累加 `p->total_numa_faults - prev_faults`，减少大型多线程进程在共享 footprint 上的原子操作竞争。
- **4/6 `sched/cache: Remove the task's footprint from the old group on exec`**（Jemmy Wong，`Fixes: 808915f982c2`）：新增 `sched_cache_footprint_remove()`，在 `sched_cache_replace_grp()` 替换 group 时对旧 group 做 `atomic_long_sub(p->total_numa_faults, ...)`，覆盖 exit 与 exec 两条路径；移除 `sched_cache_exit_mm()` 中原有的局部减法。
- **5/6 `sched/cache: Account hint faults to the footprint as they arrive`**（Tim Chen，`Fixes: 808915f982c2`）：在 `task_struct` 增加 `sched_cache_window footprint_window`（`batch`/`contrib`），`task_numa_fault()` 以 512 页（一个 THP）为批量把 NUMA hint faults 加到任务局部窗口并同步到 `grp->footprint_pending`；`task_numa_placement()` 完成 sweep 时把任务窗口计入历史 `footprint` 并从 pending 减去；`exceed_llc_capacity()` 比较 `max(history, history/2 + window)`。
- **6/6 `sched/cache: Use the RSS as the footprint floor until the second NUMA sweep`**（Tim Chen，`Fixes: 808915f982c2`、`Reported-by: Jirka Hladky`）：`sched_cache_group` 增加 `rss`；新增 `sched_cache_early_rss()`，当 `mm->numa_scan_seq < 2`（第一次 sweep 只把 PTE 置 PROT_NONE、hint fault 尚未到齐，故等第二次 sweep 完成）时返回 `MM_ANONPAGES + MM_SHMEMPAGES`；`task_cache_work()` 计算并写入 `grp->rss`；`exceed_llc_capacity()` 把 `max(footprint, grp->rss)` 作为下限。

**今日讨论的技术点**：Jirka 指出 `llc_bytes==0` 时容量比较在 footprint==0（零 fault 任务）上 fail-open，提出显式 `if (!llc) return true` 或文档化；Tim Chen 同意显式检查零 cache size，并说 Shrikanth 的 PowerPC cacheinfo 系列落地后该问题应消失；Shrikanth 则按 `fits_llc_nr(READ_ONCE(grp->nr_running_avg) * cpu_smt_num_threads, scale * per_cpu(sd_llc_size, cpu))` 推演：默认 SMT4、`sd_llc_size=4`，若 `scale==1` 则 `grp->nr_running_avg * 5 < 4` 几乎总不成立（`invalid_llc_nr()==true`），不应聚合，因此怀疑 Jirka 的 scale 值或拓扑与预期不同，请其提供 `lscpu`/topology；本日无进一步回复。

## 版本演进与当前进展

*current_version: v1（2026-12-12，`<cover.1796981894.git.yu.c.chen@intel.com>`，6 补丁）*。

- 2026-10（v4）→ 2026-11-09（<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>）：Jemmy Wong 的 exec footprint 修复收敛并获 Chen Yu Reviewed-by+Tested-by，决定并入 Chen Yu 系列。
- 2026-11-18（<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>）：Chen Yu 的 memory-heavy RSS 门控 patch 17/22 获 Red Hat 复测；12-11-001 汇总两修复效果并预告合并系列。
- 2026-12-03（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>）→ 2026-12-09（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>）：Hang Zhengyang 的 scan 修复获 Tim Chen 命名/changelog 意见与 Chen Yu 独立复现 + T-b/R-b。
- **2026-12-12（今天）**：Chen Yu 发出合并后的 6 补丁 v1，把上述三方补丁与陈宇自己的 footprint 原子化/单次更新、Tim Chen 的 hint fault 累积/RSS floor 打包；补齐了 Tim Chen 此前建议的注释与 `get_nr_threads()` 直接检查、Jemmy Wong 的 `sched_cache_footprint_remove()` 抽取、`atomic_long_t` 与 `rss` 字段。今日同时收到 Jirka Hladky 的两封回复（会下周测试 + PowerPC 发现与两问）、Tim Chen 的附和与 Shrikanth Hegde 的 scale 质疑；尚未见 Chen Yu 对 PowerPC 问题/Shrikanth 质疑的回复，无 v2。

## Maintainer 意见与讨论焦点

- **Tim Chen（Intel，patch 5/6 作者，sched/cache 相关 reviewer）**：v6（本系列）今日在 patch 6 线程回应 Jirka 的 PowerPC 发现：「Perhaps we should add an explicit check for cache size to be 0 in exceed_llc_capacity() to actually do what the comment says.」并指出 Shrikanth Hegde 正在做让 PowerPC 通过通用 cacheinfo 正确报告 LLC size 的系列（`https://lore.kernel.org/all/20261209141544.388107-1-sshegde@linux.ibm.com/`），落地后该问题应消失；此前 12-09 已就 patch 1 给出命名/changelog/注释意见并被吸收。
- **Jirka Hladky（Red Hat，测试者）**：先在原 memory-heavy 线程表示会下周开始 review/testing；后在 patch 6 线程报告 POWER9 ic922（2-socket、SMT4、RHEL 9 dev kernel 回移 CAS 系列，代码路径匹配 v7.2–mainline）上 `CONFIG_SCHED_CACHE=y` 导致 `stress-ng sem` 回退 29%（34.1→26.8 M ops/s，关 CAS 恢复），解释 `llc_bytes==0` + footprint==0 的 fail-open 机制；问 ① POWER 上「实质关闭」是否期望的终态、是否值得显式 `if (!llc) return true` 或文档化，② POWER9 ic922 的测试数字是否有用。其 11 月复测结论（Fix1+Fix2 后 NAS MG D +0.3%、MG C -0.2%）仍是本系列的核心效果背书。
- **Shrikanth Hegde（IBM，reviewer）**：质疑 Jirka 报告的机制——按 `fits_llc_nr()` 公式，若 `scale==1`，SMT4 下几乎总是 `invalid_llc_nr()==true`，聚合本不该发生；询问 powernv 还是 powervm、scale 值及 `lscpu`/topology，本日尚未见其后续。
- **Chen Yu（作者，Intel）**：今日仅发系列与 cover，尚未就 PowerPC 讨论、Shrikanth 疑问或 Jirka 的测试计划回帖；首版拿到 Jirka 下周测试承诺。
- 无 NAK；未决焦点：① 是否在 `exceed_llc_capacity()` 显式处理 `llc_bytes==0`（Tim 倾向加、Shrikanth 倾向先确认 scale/拓扑）；② Jirka 的 POWER9 实测与 scale 解释尚缺；③ 系列仍需 Jirka 下周 x86/多 LLC 复测与维护者 review。

## 合入评估

*likelihood=medium*。系列针对已合入 cache-aware scheduling 的真实回退/正确性问题，组成清晰：patch 1 已有 Tim Chen 的修改确认与 Chen Yu 独立 T-b/R-b 及强数据；patch 4 早先已获 Chen Yu R-b/T-b 并决定并入本系列；patch 5/6 有 Red Hat 独立复测背书（NAS MG 回归从 +58%/-65% 收窄到 +0.3%）；patch 2/3 为配套准备且作者称 hackbench/redis 无差异。但今天是合并系列首版、尚无维护者（Peter/Ingo 或 cache-aware scheduling 主作者）正式 review，Jirka 下周才测试；PowerPC 零 LLC 的语义与 `if (!llc) return true` 是否合入本体、以及 Shrikanth 对 scale/拓扑的质疑仍待收敛，`exceed_llc_capacity()` 的剩余 zero-footprint x86 边界也仍在讨论。*blocking_issues*：① 缺维护者 review 与 Jirka 下周测试结果；② PowerPC/零 LLC 是否显式 `if (!llc) return true` 或等待 Shrikanth 的 cacheinfo 系列，尚未定；③ Shrikanth 对 Jirka scale 的疑问未澄清；④ patch 2/3 的原子化/单次更新性能影响仅由作者与本日回复主观描述（「no noticeable difference」），无公开 benchmark 细节；⑤ `update_avg_scale()` 舍入/迟滞改进仍留 follow-up。*next_action*：Jirka 下周完成 review + x86/POWER9 测试并回帖；Tim Chen/Chen Yu 决定是否加 `if (!llc) return true` 并回应 Shrikanth 的 scale 问题；等待 sched 维护者评审。

## 效果评估

- **patch 1 方差数据**（Chen Yu，Intel 多 LLC 服务器，`hackbench -g 1 --threads --pipe -s 100 -f 20`，运行时间归一化到 patched 均值，CoV 为变异系数）：long run before 0.96x–9.35x（CoV 70%）→ after 0.98x–1.03x（CoV 3%）；short run before 1.00x–1.54x（CoV 16%）→ after 0.95x–1.03x（CoV 3%）。前序 v1 的 KVM 验证（12-03-009）：2×8 cores no-SMT avg 8/cpu -1 → avg 2-3/LLC set；SMT2 avg 7/cpu -1 → avg 4-5/LLC set；32-CPU guest 4 个超限 `hackbench -T` 0.665s→0.663s，`task_cache_work()` perf 占比 <0.01%。
- **patch 5/6 回归数据**：NAS MG Class D（112 线程）在双路 Sierra Forest 上开 CAS 慢 65%，根因 footprint 报 0 持续整个测试；加入 within-sweep 累积后仍存在 4.4s 的 NUMA-fault footprint 滞后窗口，RSS floor（`numa_scan_seq < 2`）补齐；11 月 Red Hat 复测（Jirka 汇总）：Fix1+Fix2 后 NAS MG D 1x64 从 +58% 降到 +0.3%、MG C 1x4 从 +28% 降到 -0.2%，VM 用例在 `aggr_tolerance=4` 下保留打包收益（此前原始数据：默认容差 22.47s vs CAS off 21.81s，`aggr_tolerance=4` 后 17.70s）。
- **PowerPC 新发现**（Jirka，IBM ic922，2-socket POWER9、SMT4、RHEL 9 dev kernel 回移 CAS 系列）：`stress-ng --sem 16 --verbose --oomable --metrics-brief --no-rand-seed -t 23`：CAS off 34.1 M ops/s → CAS on 26.8 M ops/s（-29%）；关 `/sys/kernel/debug/sched/llc_balancing/enabled` 完全恢复；RSS floor 后 CAS 在 PowerPC 实际关闭。
- **原子化/单次更新**：作者称 4 LLC/node Intel 服务器上 hackbench/redis 原子化前后无显著差异；本日无新量化数据；Shrikanth 的质疑基于公式推导，非实测。
- 本日仍**未测**不等容量/多 NUMA 大机型的完整组合、PowerPC 新系列效果待 Shrikanth 落地后验证。

## 我可以参与的点

- **testing**：按 Jirka 的复现器在 POWER9（或其它零 `llc_bytes` 平台，含 x86 零 fault 场景）上验证 RSS floor 与显式 `if (!llc) return true` 的等价性，区分「footprint==0 且 sweep 已完成、RSS floor 已过期」的残留 fail-open；同时提供 `lscpu`/scale/拓扑回答 Shrikanth 的疑问。
- **testing**：在 Intel/AMD 多 LLC、多 NUMA 大机型上复测 `hackbench -g 1 --threads` 线程数=LLC CPU 数/略超/骤降场景，核对 patch 1 的 `nr_running_avg` 收敛与 patch 5/6 的 NAS MG 首 4.4s 行为（RSS floor 生效时间与关闭时间）。
- **review**：审 patch 5 的 `footprint_window` 在 `task_numa_placement()` 与 `task_numa_fault()` 并发、任务 exit/exec 时的加减是否守恒（`contrib` 从 pending 移入 history 与 patch 4 的旧 group 减法是否有重复扣减），以及 patch 6 的 `rss` 字段更新是否需 READ_ONCE/WRITE_ONCE 或 per-cpu 聚合。
- **discussion**：在列表上推进 `if (!llc) return true` 与 Shrikanth PowerPC cacheinfo 系列的先后/共存方案，避免 CAS 在 PowerPC 上出现「永久 fail-open 修掉但依赖未来系列」的空窗争议。

## 参考链接

- v1 cover（今天）: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
- patch 1（Hang Zhengyang）: https://lore.kernel.org/all/34ee7023301c5f1afa10fa0b87b26dbe43057540.1796981894.git.yu.c.chen@intel.com/
- patch 4（Jemmy Wong）: https://lore.kernel.org/all/1356bc964db6cef344998284bd10d6ee7f0ef0ce.1796981894.git.yu.c.chen@intel.com/
- patch 5（Tim Chen）: https://lore.kernel.org/all/6206145bdb532fa2ead200a35f05a065c1b5fd5a.1796981894.git.yu.c.chen@intel.com/
- patch 6（Tim Chen）: https://lore.kernel.org/all/81ac6cb001540d7041a471c3820cddbf96cfb4c4.1796981894.git.yu.c.chen@intel.com/
- Chen Yu 请 Jirka 测试（今天）: https://lore.kernel.org/all/axwveOsa+q3RKcS4@chenyu-dev/
- Jirka 回复下周测试（今天）: https://lore.kernel.org/all/CAE4VaGDDQ=KcxPTnvv_Y6Bu5b3kAA90hXwM2Y-c3tZv-nAgAuQ@mail.gmail.com/
- Jirka PowerPC9 报告（今天）: https://lore.kernel.org/all/CAE4VaGBaBaZeTCfmMvW8Jm+8hAHnsiepJ33eOZ_Z+FQwNys7VQ@mail.gmail.com/
- Tim Chen 同意显式检查（今天）: https://lore.kernel.org/all/69e4ce56920ab98fbc3972c969bbc1f56eb9f0a8.camel@linux.intel.com/
- Shrikanth Hegde 质疑 scale（今天）: https://lore.kernel.org/all/7f22bdb2-1ea3-4dd4-aa48-648056bbd02e@linux.ibm.com/
- 前序 memory-heavy 文章相关线程: https://lore.kernel.org/all/CAE4VaGBf__ktY48MbL3FkG4TvQaAQDUdhRKphjivPuou_MmhRA@mail.gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
