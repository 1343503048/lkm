---
id: sched-20261217-025
date: '2026-12-17'
subject: 'sched/cache: Use the RSS as the footprint floor until the second NUMA sweep'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <cover.1796981894.git.yu.c.chen@intel.com>
lore_url: https://lore.kernel.org/all/ayPS74A51duCV52t@chenyu-dev/
authors:
- Tim Chen
- Chen Yu
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <81ac6cb001540d7041a471c3820cddbf96cfb4c4.1796981894.git.yu.c.chen@intel.com>
  date: '2026-12-12'
  summary: 6 补丁合并系列之 patch 6/6：第二 NUMA sweep 前用 RSS 作为 footprint 下限，弥补 hint fault
    累积滞后；Fixes 808915f982c2
  review_outcome: Jirka 报 POWER9 零 LLC fail-open 回退 29%；今日 Chen Yu 回复 !llc gatekeeper/跨
    node 聚合/Intel 数据及 RSS 不永久回退
upstream_commit: null
fixes_commit: 808915f982c2
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched 维护者 review 与 Jirka 下周 x86/POWER9 复测
  - '!llc 显式检查是否并入本系列及是否依赖 Shrikanth PowerPC cacheinfo 系列未定'
  - Jirka POWER9 回退与 Intel Xeon 结果不一致的根因待查（scale/拓扑）
  - 无 NUMA balancing/单 node 系统 footprint 缺口未落地
  - patch 2/3 原子化性能影响仅主观描述
  next_action: Jirka 完成测试回帖；决定 !llc 检查与单 node/fault-statistics 方向；等待维护者评审
contribution_opportunities:
- kind: testing
  description: 在 POWER9/零 llc_bytes 平台复测并提供 lscpu/topology/scale，定位 POWER9 与 Intel
    差异
- kind: testing
  description: 构造无 NUMA balancing 与单 node 场景的少量线程大工作集负载，评估 exceed_llc_capacity 缺口
- kind: review
  description: 审 sched_cache_early_rss() 的页类型/并发读取，及 !llc gatekeeper 放置位置
generated_at: '2026-12-17T23:59:00+08:00'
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
title: 'sched/cache: Use the RSS as the footprint floor until the second NUMA sweep'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>：Jemmy Wong 修 `sched_cache_exec_mmap()` 记账遗漏——exec 换 cache group 后旧 group 的 footprint 只在 exit 路径减；多轮演进确定 footprint 转 `atomic_long_t`、去 clamp、placement pass 只更新一次；Chen Yu 给 Reviewed-by + Tested-by 并提议并入其 prctl 系列，Jemmy 同意。
- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>：Chen Yu 在 cache-aware scheduling v4（22 补丁）中提出 patch 17/22：对 RSS 超过 LLC 容量的 memory-heavy 进程暂停 cache-aware 聚合，改用 RSS/足迹门控；Red Hat（Jirka Hladky / Phil Auld）复测确认修复 VM 用例 20% 打包收益回归（默认容差 22.47s vs 21.81s），代价是约 16s 启动延迟（非永久）；方向获认可，但累积/迟滞策略待落地。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>：Hang Zhengyang 提交单补丁修复 `task_cache_work()` 逻辑 bug——开头 `invalid_llc_nr()` 提前返回却依赖只在末尾更新的 `nr_running_avg`，线程突发越限后平均值冻结、进程永久失去 cache-aware scheduling；修复拆分 `invalid_llc_nr()`、把 `exceed_llc_nr()` 移到扫描更新平均值之后；v1 无 review。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>：Tim Chen 要求去掉 `llc_single_threaded()` 命名直接做 `get_nr_threads()` 检查并改 changelog/注释；Chen Yu 在 Intel 多 LLC 服务器以 `hackbench -g 1 --threads --pipe -s 100 -f 20` 复现验证并给 `Tested-by`+`Reviewed-by`，给出 long run CoV 70%→3%、short run 16%→3% 的方差收敛数据；Tim 表示会直接在该补丁上加小修改推进。
- <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>：Jirka Hladky 节后追问进展并汇总 11 月收敛结论——RSS bound（Fix 1）+ within-sweep fault 累积（Fix 2）合用后 NAS MG D 1x64 从 +58% 降到 +0.3%、MG C 1x4 从 +28% 降到 -0.2%；Tim Chen 回复正在整理干净版本，会把 RSS bound 与其它 footprint estimation 修复合成一个系列发出并 CC Jirka。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>：**Chen Yu 发出 6 补丁合并系列 `[PATCH 0/6] sched/cache: Fixes for Cache-Aware Scheduling scan and footprint`**：Hang Zhengyang 的 patch 1（scan 修复）、Chen Yu 的 patch 2/3（footprint 原子化 + 每 NUMA placement 更新一次）、Jemmy Wong 的 patch 4（exec 移除旧 group footprint）、Tim Chen 的 patch 5/6（hint fault 即时记账 + 第二 NUMA sweep 前 RSS 作 footprint 下限）。Jirka Hladky 回复会下周 review/testing，并在 patch 6 线程提出 **POWER9 零 `llc_bytes` fail-open** 漏洞（`stress-ng sem` 回退 29%，34.1→26.8 M ops/s）；Tim Chen 同意加显式零 cache size 检查；Shrikanth Hegde 质疑 Jirka 的 scale 值，要求提供 lscpu/topology 与 scale。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-025-sched-cache-use-the-rss-as-the-footprint-floor-until-the-sec.html">sched-20261217-025</a>（今天）：**patch 6/6 线程收到 Chen Yu 对两位 reviewer 的长回复**——① 对 Shrikanth（cacheinfo/PowerPC 系列关系与 `!llc` 门控）：同意「先填充 cache info 是首选」，但 `!llc` 检查可作为新架构的 gatekeeper（LLC 不可用时无需与 NUMA footprint/RSS 比较，直接跳过 cache-aware 调度以免 over-aggregation）；确认**允许跨 node 任务聚合**（`llc_balance()` 跳过带 `SD_SHARE_LLC` 的域，其上包括 NUMA domain 都是合法聚合候选；存在跨 node 聚合总选 node 内第一个 LLC 作为 source group 的问题但不影响 Jirka 场景）；给出 Intel Xeon（160 CPUs、1 NUMA、无 SMT、4 LLC × 40 CPU）stress-ng sem 的 CAS off/on 对比表（N=8/16/40 提升 +182%/+182%/+93%，N=80 小幅 −2.8%），**无法复现 Jirka 报告的大幅回退**，可能需要 Jirka 的环境进一步排查。② 对 Donet（无 NUMA balancing/单 node 系统）：承认无 NUMA balancing 时没有 footprint、`exceed_llc_capacity()` 什么都不拒绝，util/活跃线程检查抓不住「少量线程但大工作集」；**故意不永久回退到 RSS**，因为 RSS 是 footprint 上界、含冷内存，大 RSS 小热集（如 MySQL buffer pool 远大于 LLC 而热数据能放下）会被过度拒绝，RSS 只在最初两个 NUMA sweeps 作为短时安全网；对单 node 系统可能考虑把 NUMA balancing fault 统计算法从 NUMA balancing 路径拆出，供 cache-aware scheduling 做 footprint 估计。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>、<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）

Cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但实测暴露三类问题：

1. **活跃线程扫描 bug（patch 1）**：`task_cache_work()` 开头用 `invalid_llc_nr()` 提前返回，而 `invalid_llc_nr()` 测试 `grp->nr_running_avg`，该平均值却只在函数末尾扫描后更新——线程突发把平均值推过 LLC 上限后，下一次在开头被拦截，`update_avg_scale()` 永远不执行，平均值冻结；进程回落到少量线程后仍持续失去 cache-aware scheduling（`grp->cpu = -1`）。在 Intel 多 LLC 服务器以 `hackbench -g 1 --threads --pipe -s 100 -f 20` 可复现单次慢约 10 倍、方差巨大（long run CoV 70%、1.00x–9.35x）。
2. **exec 遗留 footprint（patch 4）**：`exec` 切换 cache group 时没有从旧 group 减去任务足迹；带 `CLONE_VM` 无 `CLONE_THREAD` 的任务在 `de_thread()` 后仍保留旧 mm/group，未衰减贡献抑制 cache-aware 聚合。
3. **memory-heavy 进程 footprint 估计错误（patch 5/6）**：Jirka Hladky 报告 NAS MG Class D（112 线程）在双路 Sierra Forest 上开 CAS 反而慢 65%，根因是 CAS footprint 在测试期间一直报 0——完整 VMA list sweep 对 NAS MG 需 30–40 秒（超过测试时长），footprint 只在整个 sweep 完成后才在 `task_numa_placement()` 更新，期间 NAS MG 被限制在一个 socket 上打满；即使加入 within-sweep 累积（patch 5），NUMA hint fault 仍只在 scanner 置 PTE 无效后触发，NAS MG 的 NUMA-fault footprint 约到 4.4s 才超过 LLC size，这 4.4 秒内仍被限制在单 socket；patch 6 在第二次 sweep（`mm->numa_scan_seq >= 2`）前用 RSS 作为 footprint 下限，因为 RSS 对内存足迹反应快得多。
4. **PowerPC fail-open（12-12 新增）**：POWER9 的 `get_effective_llc_bytes()` 返回 0（PowerPC 不用通用 cacheinfo 框架），容量检查 `llc_bytes * scale < footprint * PAGE_SIZE` 在 footprint==0 时 fail-open；从不触发 NUMA fault 的 `stress-ng sem` 正好 footprint 为 0，在 IBM ic922（2-socket POWER9、SMT4）上回退 29%（34.1→26.8 M ops/s）；RSS floor 让每个常驻进程对零 LLC 都呈正 footprint，从而实际关闭 CAS。缺陷同样存在于 x86 零 fault 任务，只是 PowerPC 让零估计窗口永久存在。

**今天新增讨论的边界**：

- **`!llc` 显式门控 / 跨 node 聚合 / 跨 node source group**：Shrikanth 讨论 cacheinfo LLK 正确报告与 `!llc` 门控；Chen Yu 认可 `!llc` 作为新架构 gatekeeper，确认跨 node 聚合是在设计意图内的（跳过 `SD_SHARE_LLC` domain，NUMA domain 以上合法），并指出跨 node 聚合时总选 node 内第一个 LLC 作为 source group 的问题（不影响 Jirka 场景）。
- **Intel Xeon 无法复现 Jirka 的回退**：同一 `stress-ng sem` 负载在 Intel 160 CPU 平台 CAS 带来大幅提升（小 N）或轻微 −2.8%（N=80），与 Jirka 的 POWER9 −29% 相反，提示平台/环境（llc_bytes==0 或 topology scale）差异。
- **无 NUMA balancing / 单 node 系统**：Donet 指出无 NUMA balancing 时 footprint 恒无、`exceed_llc_capacity()` 不拒绝任何东西；Chen Yu 承认这是缺口，但坚持 RSS 仅作前两个 sweep 的短时安全网（永久用 RSS 会过度拒绝大 RSS 小热集，如 MySQL buffer pool），并提出可能拆分 NUMA balancing fault-statistics 供 cache-aware 使用。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）系列基于 `sched/core` commit `5be296f11133`，只改 `include/linux/sched.h` 与 `kernel/sched/fair.c`（6 补丁 +210/−58）：

- **1/6 `sched/cache: Update nr_running_avg before testing it in task_cache_work()`**（Hang Zhengyang，`Fixes: 7b34bb1ca324`）：拆分 `invalid_llc_nr()` 为 `exceed_llc_nr()`/`invalid_llc_nr()`；开头仅在 `get_nr_threads(p) <= 1 || !get_sched_cache_scale(1) || exceed_llc_capacity(grp, curr_cpu)` 时提前返回；扫描后先 `update_avg_scale()` 再测 `exceed_llc_nr()`，超限则 `grp->cpu = -1`。
- **2/6 `sched/cache: Make the cache group footprint atomic`**（Chen Yu）：`footprint` 从 `unsigned long` 改为 `atomic_long_t`，各路径改 `atomic_long_read/set/add/sub()`，消除并发丢更新与负向回绕。
- **3/6 `sched/cache: Update the cache group footprint once per NUMA placement`**（Chen Yu）：`task_numa_placement()` 循环内逐 node/fault type 的原子加改为函数末尾一次 `sched_cache_footprint_add()`。
- **4/6 `sched/cache: Remove the task's footprint from the old group on exec`**（Jemmy Wong，`Fixes: 808915f982c2`）：`sched_cache_replace_grp()` 替换 group 时对旧 group `atomic_long_sub()`，覆盖 exit 与 exec；删除 `sched_cache_exit_mm()` 中的局部减法。
- **5/6 `sched/cache: Account hint faults to the footprint as they arrive`**（Tim Chen，`Fixes: 808915f982c2`）：新增 `sched_cache_window footprint_window`（`batch`/`contrib`），`task_numa_fault()` 以 512 页（一个 THP）为批量把 NUMA hint faults 加到任务窗口并同步到 `grp->footprint_pending`；`task_numa_placement()` 完成 sweep 时移入历史 `footprint` 并从 pending 减去；`exceed_llc_capacity()` 比较 `max(history, history/2 + window)`。
- **6/6 `sched/cache: Use the RSS as the footprint floor until the second NUMA sweep`**（Tim Chen，`Fixes: 808915f982c2`、`Reported-by: Jirka Hladky`）：`sched_cache_group` 加 `rss`；新增 `sched_cache_early_rss()`，当 `mm->numa_scan_seq < 2` 时返回 `MM_ANONPAGES + MM_SHMEMPAGES`；`task_cache_work()` 计算并写入 `grp->rss`；`exceed_llc_capacity()` 把 `max(footprint, grp->rss)` 作为下限。

**今日讨论的技术点（patch 6/6 线程）**：

- **`!llc` gatekeeper**：Chen Yu 认为 cache info 应优先正确填充（Shrikanth 的 PowerPC generic cacheinfo 系列）；作为新架构的 gatekeeper，若 LLC 不可用则无需与 NUMA footprint/RSS 比较、直接跳过 cache-aware 调度以免 over-aggregation（即倾向显式 `!llc` 返回拒绝，而非依赖 RSS floor 的非零 footprint 来间接关闭）。
- **跨 node 聚合**：`llc_balance()` 跳过 `SD_SHARE_LLC` domain，其上（含 NUMA domain）可标为 aggregation 候选；存在「跨 node 聚合总选 node 内第一个 LLC 作为 source group」的问题（引用 hygon 链接）但不影响 Jirka 场景；Intel Xeon 测试无法复现 Jirka 大幅回退。
- **RSS 仅短时安全网**：`sched_cache_early_rss()` 仅在 `numa_scan_seq < 2` 生效；不永久使用 RSS，因为 RSS 含冷内存是 footprint 上界（MySQL buffer pool 远大于 LLC 而热集可放下会被误拒）；对无 NUMA balancing/单 node 系统，Chen Yu 提出可能把 NUMA balancing 的 fault-statistics 拆出，供 cache-aware footprint 估计使用（尚未成补丁）。

## 版本演进与当前进展
*current_version: v1（2026-12-12，`<cover.1796981894.git.yu.c.chen@intel.com>`，6 补丁；沿用当前版本，今日无 v2）*。

- 2026-12-12：Chen Yu 发出 6 补丁合并系列 v1；Jirka 承诺下周测试并报 POWER9 问题（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）。
- 2026-12-17（今天）：Chen Yu 两封回复——对 Shrikanth 说明 `!llc` gatekeeper 与跨 node 聚合、给出 Intel Xeon stress-ng sem 表；对 Donet 说明无 NUMA balancing 缺口与 RSS 不永久回退、提出拆分 fault-statistics 的可能方向。今日无新版本、无 Jirka 测试结果、无维护者 review。

## Maintainer 意见与讨论焦点
- **Chen Yu（系列作者，Intel）**：同意「fill cache info 首选」；`!llc` 作为新架构 gatekeeper（LLC 不可用即跳过 CAS）；确认跨 node 聚合合法并说明 source group 已知问题；Intel 平台无法复现 Jirka 的回退；承认无 NUMA balancing/单 node 场景下 footprint 缺口，但拒绝永久 RSS floor（MySQL 例子），提出拆分 fault-statistics。
- **Tim Chen（patch 5/6 作者，Intel）**：此前同意显式零 cache size 检查，指出 Shrikanth 的 PowerPC cacheinfo 系列落地后问题应消失；今日未发言。
- **Jirka Hladky（Red Hat 测试者）**：此前承诺下周测试、报 POWER9 29% 回退；今日未回复，其 PowerPC9 测试环境仍是复现关键。
- **Shrikanth Hegde（IBM）**：此前质疑 Jirka 的 scale/拓扑；今日是 Chen Yu 回复的对象（其问题原文不在今日缓存），作者已回应 `!llc` 与跨 node 聚合。
- **Donet（Qualcomm，reviewer）**：今日提问无 NUMA balancing/单 node 系统的行为（原文不在今日缓存），Chen Yu 已回应缺口与 RSS 取舍。
- 无 NAK；未决焦点：① `!llc` 显式检查是否并入本系列（还是等 PowerPC cacheinfo 系列）；② Jirka POWER9 回退根因（scale/拓扑/llc_bytes==0）与 Intel 结果不一致；③ 无 NUMA balancing/单 node 场景的 footprint 机制（拆分 fault-statistics）是否作为后续工作。

## 合入评估
*likelihood=medium*。系列针对已合入 cache-aware scheduling 的真实回退/正确性问题，组成清晰且已有测试背书（patch 1 的方差收敛、patch 5/6 的 NAS MG 复测收敛）；今日 Chen Yu 明确了 `!llc` gatekeeper 与跨 node 聚合语义，并提出后续方向；但仍缺维护者正式 review、Jirka 的 x86 复测结果，且 `!llc` 显式检查是否进本系列与 POWER9 根因仍待收敛，`sched_cache_early_rss()` 的 short-lived RSS floor 在单 node 系统缺口未解决。*blocking_issues*：① 缺 sched 维护者 review 与 Jirka 下周 x86/POWER9 复测；② `!llc` 是否显式 `return true/reject` 以及是否依赖 Shrikanth 的 PowerPC cacheinfo 系列尚未定；③ Jirka POWER9 回退与 Intel Xeon 结果不一致的根因（scale/拓扑）待查；④ 无 NUMA balancing/单 node 系统 footprint 缺口（拆分 fault-statistics）未落地；⑤ patch 2/3 原子化性能影响仅作者主观描述。*next_action*：Jirka 完成测试并回帖；Chen Yu/Tim Chen 决定是否在本系列加 `!llc` 检查，回应 Donet 的单 node 场景并推进 fault-statistics 拆分；等待维护者评审。

## 效果评估
- **Chen Yu 今日 Intel Xeon 测试**（160 CPUs、1 NUMA node、无 SMT、4 LLC × 40 CPUs；Kernel `7.4.0-rc6-cas-footprint+`；`stress-ng --sem N --verbose --oomable --metrics-brief --no-rand-seed -t 23`；governor=performance、turbo off、C-states 深于 C1 off、`numa_balancing=1`、`aggr_tolerance=1` 默认、不 pin；每 N 5 轮，CAS off/on 背靠背、顺序交替；bogo ops/s 实时，mean/stderr%）：

  | N | threads | CAS off ops/s | stderr | CAS on ops/s | stderr | DIFF | same LLC off/on | 结果 |
  |---|---|---|---|---|---|---|---|---|
  | 8 | 16 | 6,754,102 | 13.54% | 19,047,806 | 0.46% | +182.0% | 17.8% / 100% | improved |
  | 16 | 32 | 13,482,675 | 14.62% | 38,054,633 | 0.43% | +182.3% | 24.1% / 100% | improved |
  | 40 | 80 | 49,670,885 | 9.61% | 95,648,447 | 0.12% | +92.6% | 46.7% / 100% | improved |
  | 80 | 160 | 200,002,188 | 0.67% | 194,374,228 | 0.24% | −2.8% | 98.5% / 99.9% | small regress |

  Chen Yu 结论：在 Intel Xeon 上应用当前系列后无法复现 Jirka 报告的大幅回退，需要 Jirka 环境进一步排查。

- 历史数据（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）：patch 1 方差 long run CoV 70%→3%、short run 16%→3%；NAS MG Class D（112 线程双路 Sierra Forest）CAS 慢 65%，Fix1+Fix2 后 NAS MG D 1x64 +58%→+0.3%、MG C 1x4 +28%→−0.2%；Jirka POWER9 ic922（2-socket、SMT4、RHEL 9 dev kernel）`stress-ng --sem 16` CAS off 34.1 M ops/s → CAS on 26.8 M ops/s（−29%），关 llc_balancing 恢复；RSS floor 后 CAS 在 PowerPC 实际关闭。Shrikanth 对 scale 的疑问基于公式推导，非实测。

## 我可以参与的点
- **testing**：按 Jirka 的脚本在 POWER9 或其它零 `llc_bytes` 平台复测，提供 `lscpu`/topology/scale 值以回答 Shrikanth 疑问并定位 POWER9 与 Intel Xeon 结果差异；同时验证显式 `!llc` 拒绝与 RSS floor 的等价性。
- **testing**：构造无 NUMA balancing（`numa_balancing=0/1`）与单 node 系统上「少量线程、大工作集」的负载，评估 `exceed_llc_capacity()` 缺口与 RSS short-lived floor 是否能及时拦截。
- **review**：审阅 patch 6/6 中 `sched_cache_early_rss()` 取 `MM_ANONPAGES + MM_SHMEMPAGES` 是否包含文件页/冷内存、在 `numa_scan_seq < 2` 边界与 `atomic_long` 读取的并发；以及 `!llc` gatekeeper 应放在 `exceed_llc_capacity()` 还是 `task_cache_work()`。

## 参考链接
- 6 补丁 v1 cover（含 patch 6/6）: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
- Chen Yu 对 Shrikanth 的回复（今天，含 Intel 表）: https://lore.kernel.org/all/ayPS74A51duCV52t@chenyu-dev/
- Chen Yu 对 Donet 的回复（今天，RSS 取舍）: https://lore.kernel.org/all/ayPgjS2YoG7ceBfq@chenyu-dev/
- 跨 node source group 讨论引用: https://lore.kernel.org/all/497d83de86d54fc3a390862f23cd6a57@hygon.cn/
- v1 patch 6/6: https://lore.kernel.org/all/81ac6cb001540d7041a471c3820cddbf96cfb4c4.1796981894.git.yu.c.chen@intel.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
