---
id: sched-20261216-023
date: '2026-12-16'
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
    质疑 scale/拓扑；作者尚未回复；12-16 Chen Yu 采纳反馈提出 exceed_llc_capacity() 中 if (!llc) return
    true；Shrikanth 表示 arch 填好 llc_bytes 后行为一致、待其 cacheinfo 系列并计划跑实验
upstream_commit: null
fixes_commit: 7b34bb1ca324
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - if (!llc) return true 待并入下一版并在 PowerPC/零 llc_bytes 平台验证
  - Jirka 承诺的 review/测试结果未在今日缓存出现
  - 缺 sched 维护者正式 review 与 Shrikanth 的 scale/拓扑疑问澄清
  next_action: Jirka 完成测试、Shrikanth 对比实验，作者发 v2 含显式零 LLC 检查并回应 scale 问题
contribution_opportunities:
- kind: testing
  description: 在 POWER9/零 llc_bytes 或多 NUMA 平台验证 if (!llc) return true 与 cacheinfo
    填充后行为
- kind: review
  description: 审 patch 2/3 原子化与每 NUMA 单次更新的并发/exit/exec 正确性及 patch 5/6 字段可见性
- kind: discussion
  description: 推进显式零 LLC 检查与 Shrikanth PowerPC cacheinfo 系列的共存顺序
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261109-016
- sched-20261118-018
- sched-20261203-009
- sched-20261209-002
- sched-20261211-001
- sched-20261212-003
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
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-023-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261216-023</a>（今天）：Chen Yu 采纳 Jirka/Shrikanth/Tim 关于 zero `llc_bytes` 的反馈，提出在 `exceed_llc_capacity()` 中 `llc = sd->llc_bytes;` 之后加 `if (!llc) return true;` 的代码片段（llc_bytes 为 0 时判定超出 LLC 容量）；Shrikanth Hegde 回复认为任何架构（如 powerpc）一旦填充 info 就会遇到同样情况，说明 cache-aware scheduler 行为本身符合预期，等其 cacheinfo 系列合入后 `llc_bytes` 会被填上，他将尝试类似实验并建议尝试 count/NUMA count 观察差异。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>）

Cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但实测暴露了三类问题：

1. **活跃线程扫描 bug（patch 1）**：`task_cache_work()` 开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 会测试 `grp->nr_running_avg`，平均值却只在函数末尾扫描后才更新——线程突发把平均值推过 LLC 上限后，下一次在开头被拦截，`update_avg_scale()` 永远不执行，平均值冻结；进程回落到少量线程后仍持续失去 cache-aware scheduling（`grp->cpu = -1`），直到 exec 或调高 `llc_aggr_tolerance`。在 Intel 多 LLC 服务器上以 `hackbench -g 1 --threads --pipe -s 100 -f 20`（线程数等于一个 LLC 的 CPU 数）复现时，单次运行可慢约 10 倍，run-to-run 方差巨大（long run CoV 70%、1.00x–9.35x）。
2. **exec 遗留 footprint（patch 4）**：`exec` 切换 cache group 时没有从旧 group 减去任务足迹；带 `CLONE_VM` 无 `CLONE_THREAD` 的任务在 `de_thread()` 后仍保留旧 mm/group，未衰减的贡献会抑制 cache-aware 聚合（Jemmy Wong 报告）。
3. **memory-heavy 进程 footprint 估计错误（patch 5/6）**：Jirka Hladky 报告 NAS MG Class D（112 线程）在双路 Sierra Forest 上开 CAS 反而慢 65%，根因是 CAS footprint 在测试期间一直报 0——完整 VMA list sweep 对 NAS MG 需 30–40 秒（超过测试时长），footprint 只在整个 sweep 完成后才在 `task_numa_placement()` 更新，期间 NAS MG 被限制在一个 socket 上打满；即使加入 within-sweep 累积（patch 5），NUMA hint fault 仍只在 scanner 置 PTE 无效后触发，NAS MG 的 NUMA-fault footprint 约到 4.4s 才超过 LLC size，这 4.4 秒内仍被限制在单 socket；patch 6 在第二次 sweep（`mm->numa_scan_seq >= 2`）前用 RSS 作为 footprint 下限，因为 RSS 对内存足迹反应快得多。
4. **PowerPC fail-open（今日新增发现）**：POWER9 的 `get_effective_llc_bytes()` 返回 0（PowerPC 不用通用 cacheinfo 框架），容量检查 `llc_bytes * scale < footprint * PAGE_SIZE` 在 `llc_bytes==0`、footprint>0 时为真（拒绝聚合），但 footprint 为 0 时为假（允许聚合）——从不触发 NUMA fault 的 `stress-ng sem` 正好 footprint 为 0，在 IBM ic922（2-socket POWER9、SMT4）上回退 29%；RSS floor 让每个常驻进程对零 LLC 都呈正 footprint，从而实际关闭 CAS。缺陷同样存在于 x86 的零 fault 任务，只是 PowerPC 让零估计窗口永久存在。

### 2026-12-16 更新
系列 v1（6 补丁）继续吸收 zero `llc_bytes`（PowerPC 等未填充平台）与 scale/拓扑反馈；Chen Yu 提出显式处理，Shrikanth 表示会补测并跑实验。

## 技术方案
系列基于 `sched/core` commit `5be296f11133`（"sched/numa: Only pick a fair task as a swap partner"），只改 `include/linux/sched.h` 与 `kernel/sched/fair.c`（6 补丁 +210/−58）：

- **1/6 `sched/cache: Update nr_running_avg before testing it in task_cache_work()`**（Hang Zhengyang，保留 Chen Yu 的 Reviewed-by/Tested-by 与 `Fixes: 7b34bb1ca324`）：把 `invalid_llc_nr()` 拆成 `exceed_llc_nr()` 与 `invalid_llc_nr()`；`task_cache_work()` 开头仅在 `get_nr_threads(p) <= 1 || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)` 时提前返回（按 Tim Chen 意见直接做 `get_nr_threads()` 检查、不再包 `llc_single_threaded()`）；扫描后先 `update_avg_scale(&grp->nr_running_avg, nr_running)`（带注释），再测 `exceed_llc_nr()`，超限则把 `grp->cpu` 置 -1 并返回；超限进程每 epoch 仍扫描，扫描经 `953f9fc86e54` 优化只访问近期运行 CPU，开销可忽略。
- **2/6 `sched/cache: Make the cache group footprint atomic`**（Chen Yu）：`sched_cache_group->footprint` 从 `unsigned long` 改 `atomic_long_t`；`exceed_llc_capacity()`、`mm_init_sched()`、`sched_cache_exit_mm()`、`task_numa_placement()` 的 `READ_ONCE/WRITE_ONCE` 与 clamp 逻辑改为 `atomic_long_read/set/add/sub()`，关闭多线程并发更新丢更新与负向回绕；作者称原子化后写入频率仍低（每次 NUMA placement 一次，受 scan interval 与 sweep 时间双重限制），4 LLC/node 的 hackbench/redis 无明显差异。
- **3/6 `sched/cache: Update the cache group footprint once per NUMA placement`**（Chen Yu）：把 `task_numa_placement()` 循环内每个 node/fault type 的 `atomic_long_add(diff, ...)` 移到函数末尾，新增 `sched_cache_footprint_add()` 一次累加 `p->total_numa_faults - prev_faults`，减少大型多线程进程在共享 footprint 上的原子操作竞争。
- **4/6 `sched/cache: Remove the task's footprint from the old group on exec`**（Jemmy Wong，`Fixes: 808915f982c2`）：新增 `sched_cache_footprint_remove()`，在 `sched_cache_replace_grp()` 替换 group 时对旧 group 做 `atomic_long_sub(p->total_numa_faults, ...)`，覆盖 exit 与 exec 两条路径；移除 `sched_cache_exit_mm()` 中原有的局部减法。
- **5/6 `sched/cache: Account hint faults to the footprint as they arrive`**（Tim Chen，`Fixes: 808915f982c2`）：在 `task_struct` 增加 `sched_cache_window footprint_window`（`batch`/`contrib`），`task_numa_fault()` 以 512 页（一个 THP）为批量把 NUMA hint faults 加到任务局部窗口并同步到 `grp->footprint_pending`；`task_numa_placement()` 完成 sweep 时把任务窗口计入历史 `footprint` 并从 pending 减去；`exceed_llc_capacity()` 比较 `max(history, history/2 + window)`。
- **6/6 `sched/cache: Use the RSS as the footprint floor until the second NUMA sweep`**（Tim Chen，`Fixes: 808915f982c2`、`Reported-by: Jirka Hladky`）：`sched_cache_group` 增加 `rss`；新增 `sched_cache_early_rss()`，当 `mm->numa_scan_seq < 2`（第一次 sweep 只把 PTE 置 PROT_NONE、hint fault 尚未到齐，故等第二次 sweep 完成）时返回 `MM_ANONPAGES + MM_SHMEMPAGES`；`task_cache_work()` 计算并写入 `grp->rss`；`exceed_llc_capacity()` 把 `max(footprint, grp->rss)` 作为下限。

**今日讨论的技术点**：Jirka 指出 `llc_bytes==0` 时容量比较在 footprint==0（零 fault 任务）上 fail-open，提出显式 `if (!llc) return true` 或文档化；Tim Chen 同意显式检查零 cache size，并说 Shrikanth 的 PowerPC cacheinfo 系列落地后该问题应消失；Shrikanth 则按 `fits_llc_nr(READ_ONCE(grp->nr_running_avg) * cpu_smt_num_threads, scale * per_cpu(sd_llc_size, cpu))` 推演：默认 SMT4、`sd_llc_size=4`，若 `scale==1` 则 `grp->nr_running_avg * 5 < 4` 几乎总不成立（`invalid_llc_nr()==true`），不应聚合，因此怀疑 Jirka 的 scale 值或拓扑与预期不同，请其提供 `lscpu`/topology；本日无进一步回复。

### 2026-12-16 更新
新增改动草案（今日邮件 diff）：`kernel/sched/fair.c` 的 `exceed_llc_capacity()` 中在 `llc = sd->llc_bytes;` 后加入
```
if (!llc)
    return true;
```
使 `llc_bytes` 为 0 时显式判定为超出 LLC 容量，避免落入后续 RSS/footprint 比较。其余 v1 6 补丁（patch 1 修 `task_cache_work` 提前返回/平均值冻结、patch 2 footprint 原子化、patch 3 每 NUMA placement 更新一次、patch 4 exec 移除旧 group footprint、patch 5 hint fault 即时记账、patch 6 第二 sweep 前 RSS 作 footprint 下限）保持不变，等待 testing/review。

## 版本演进与当前进展
*current_version: v1（2026-12-12，<cover.1796981894.git.yu.c.chen@intel.com>）*。

- v1 6 补丁系列发出后 Jirka 承诺下周测试，Tim 同意显式检查 llc==0，Shrikanth 质疑 scale/拓扑。
- 2026-12-16（今天）：Chen Yu 回帖采纳反馈并给出 `if (!llc) return true;` 片段；Shrikanth 回复称 arch 填好 llc_bytes 后行为一致，待 cacheinfo 系列并计划自测；尚未形成 v2。

## Maintainer 意见与讨论焦点
- **Chen Yu（作者）**：采纳 Jirka/Shrikanth/Tim 反馈，明确提出 `if (!llc) return true;`，使零 llc_bytes 平台显式跳过 cache-aware 判定。
- **Shrikanth Hegde（IBM 评审）**：认为一旦架构填充 info（如 powerpc 将来），就会遇到同样情况；cache-aware 行为符合预期，其 cacheinfo 系列应用后 `llc_bytes` 会被填上；尚未读完整个系列，计划跑类似实验，建议尝试加入 count/NUMA count 观察差异。
- **Tim Chen / Jirka Hladky**：本日缓存无新回复。
- 无 NAK；未决是显式零 LLC 检查是否被接受，以及 Shrikanth 的 scale 疑问与测试结果。

## 合入评估
*likelihood=medium*。方向是修正 cache-aware 扫描/footprint 记账与零 LLC 平台行为，已有测试者关注，但缺 sched 维护者正式 review 与完整实验。*blocking_issues*：① `if (!llc) return true` 待并入下一版并在 PowerPC/零 llc_bytes 平台验证；② Jirka 此前承诺的 review/测试结果尚未在缓存出现；③ 缺 sched 维护者正式 review 与 Shrikanth 的 scale/拓扑疑问澄清。*next_action*：Jirka 完成测试、Shrikanth 对比实验，作者发 v2 含显式零 LLC 检查并回应 scale 问题。

## 效果评估
本日无新量化数据；Shrikanth 表示将跑类似实验验证其猜测。既有讨论中 Red Hat/作者的测试数据（NAS MG、VM 用例等）仍为历史结果，v1 后的新改动尚未有 benchmark。

## 我可以参与的点
- **testing**：在 POWER9/其它零 `llc_bytes` 或多 NUMA 平台验证 `if (!llc) return true` 与实际 llc_bytes 填充后的行为等价性，并回帖 count/NUMA count 数据。
- **review**：审 patch 2/3 的原子化与每 NUMA placement 单次更新是否在并发/exit/exec 下重复扣减，patch 5/6 的 footprint/rss 字段可见性。
- **discussion**：推动显式零 LLC 检查与 Shrikanth 的 PowerPC cacheinfo 系列共存/先后顺序。

## 参考链接
- Chen Yu 今日回复（if (!llc) 片段）: https://lore.kernel.org/all/ayKEhIygu79WYH5t@chenyu-dev/
- Shrikanth Hegde 今日回复: https://lore.kernel.org/all/e1cd8c93-0831-45ab-ac3b-5ca517f1cb51@linux.ibm.com/
- v1 系列 cover: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
