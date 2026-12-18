---
id: sched-20261215-006
date: '2026-12-15'
subject: 'sched/cache: Use the RSS as the footprint floor until the second NUMA sweep'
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
  review_outcome: Jirka 承诺测试；Tim 同意显式检查 llc==0 并称 Shrikanth cacheinfo 系列将消除问题；Shrikanth
    质疑 scale/拓扑；12-15 Jirka 给出 IC922 scale/topology 数据并指出 balancer 侧残余 steering；Donet
    质疑单 NUMA node/未启用 NUMA balancing 场景
upstream_commit: null
fixes_commit: 7b34bb1ca324
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 缺 sched 维护者正式 review 与 Jirka 在 IC922/x86/POWER9 的实测结果
  - PowerPC 零 LLC 显式 if (!llc) return true 还是等 Shrikanth cacheinfo 系列未定
  - Donet 提出的单 NUMA node 多 LLC/未启用 NUMA balancing 场景 gate 缺失待作者答复
  - Jirka 发现的 aggr_tolerance=0 仍打包（p->preferred_llc/balancer 侧 steering）是否纳入本系列未定
  - patch 2/3 原子化/单次更新的性能影响仅作者主观描述，无公开 benchmark
  - update_avg_scale() 舍入/迟滞改进留待 follow-up
  next_action: Jirka 完成 review 与 IC922 组合测试；作者回应 Donet 的 NUMA balancing 未启用场景与 Jirka
    的 balancer 侧 steering，决定是否扩系列；Tim/Chen Yu 决定显式零 LLC 检查并推进 sched 维护者评审
contribution_opportunities:
- kind: testing
  description: IC922/POWER9 上组合应用 cacheinfo 系列 + 本系列跑 stress-ng sem（enabled 1 vs 0、aggr_tolerance=0）并回帖
    placement/NUMA-fault 快照
- kind: testing
  description: 单 NUMA node 多 LLC（NUMA_BALANCING 关闭）验证 exceed_llc_capacity 恒 false
    与大 working set 聚合行为，评估无条件 RSS 输入
- kind: review
  description: 审 patch 5 footprint_window/patch 4 旧 group 减法并发重复扣减、patch 6 grp->rss
    可见性与 numa_scan_seq 时机、kthread/CONFIG_NUMA_BALANCING=n 行为
- kind: review
  description: 检查 migrate_llc_task_wrong_dst/migrate_degrades_llc 与拒绝分支未清 p->preferred_llc
    的残余 steering
- kind: discussion
  description: 就显式零 LLC 检查与 NUMA balancing 未启用时 RSS footprint 输入策略提供数据与意见
generated_at: '2026-12-15T23:59:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>：**Chen Yu 发出 6 补丁合并系列 `[PATCH 0/6] sched/cache: Fixes for Cache-Aware Scheduling scan and footprint`**：patch 1 Hang Zhengyang（scan 修复）、patch 2/3 Chen Yu（footprint 原子化 + 每 NUMA placement 更新一次）、patch 4 Jemmy Wong（exec 移除旧 group footprint）、patch 5/6 Tim Chen（hint fault 即时记账 + 第二 NUMA sweep 前用 RSS 作 footprint 下限）。Jirka 承诺下周开始 review/testing；他在 patch 6 线程指出 RSS floor 顺带堵上 PowerPC 的 fail-open 漏洞（POWER9 上 `llc_bytes` 恒为 0、零 footprint 任务满足 `0 < 0` 反而允许聚合，`stress-ng sem` 回退 29%（34.1→26.8 M ops/s），问是否显式 `if (!llc) return true`）；Tim Chen 同意加显式零 cache size 检查并称 Shrikanth 的 PowerPC cacheinfo 系列落地后问题应消失；Shrikanth Hegde 质疑 Jirka 的 scale 值（若 scale==1 则几乎总判超限、本不该聚合），本日无回复。
- sched-20261215（今天）：**Jirka Hladky 回复 Shrikanth（其邮件不在本日缓存）给出 IC922 详细数据，澄清 scale/拓扑并指出还有 balancer 侧问题**——2x POWER9、SMT4、160 CPU、20 个 LLC（每 LLC 两个 SMT4 core = 8 CPU，`sd_llc_size=8` 而非 4）、默认 `aggr_tolerance=1` 下 `get_sched_cache_scale()` 返回 1；`stress-ng sem` 两线程 `nr_running_avg` 稳定在 1，`!(1 * cpu_smt_num_threads * 5 < scale * sd_llc_size) = !(1*4*5 < 1*8*4) = !(20<32) = false`，`invalid_llc_nr()` 放行；容量检查在 `llc_bytes==0`、footprint=0 时为 `0 < 0` 也放行，故仍被聚合。同 boot A/B：即使 `aggr_tolerance=0`（scale==0 时 `invalid_llc_nr()` 拒绝所有进程）仍保持打包，而 `enabled=0` 能分散——说明有 CAS 路径在驱动被拒绝的进程；从代码看疑点为 balancer 侧的 `migrate_llc_task_wrong_dst()`/`migrate_degrades_llc()`，以及 `task_cache_work()` 被拒绝分支只重置 `grp->cpu` 而从不清 `p->preferred_llc`。**Donet Tom 回复 Chen Yu 的 patch 6 线程**，质疑单 NUMA node 多 LLC（NUMA balancing 不活跃时 `exceed_llc_capacity()` 恒返回 false）是否同样会让大 working set 被无容量检查地聚合、是否也应对这类系统回退到进程 RSS。本日无作者回复、无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>）

Cache-aware scheduling 把任务按 LLC 聚合以提升缓存局部性，但实测暴露了三类问题：

1. **活跃线程扫描 bug（patch 1）**：`task_cache_work()` 开头用 `invalid_llc_nr()` 提前返回，而它测试的 `grp->nr_running_avg` 只在函数末尾扫描后更新——线程突发把平均值推过 LLC 上限后，下次在开头被拦截，`update_avg_scale()` 永远不执行，平均值冻结；进程回落后持续失去 cache-aware scheduling。Intel 多 LLC 服务器上 `hackbench -g 1 --threads --pipe -s 100 -f 20` 可复现约 10 倍慢与 run-to-run 方差巨大（long run CoV 70%）。
2. **exec 遗留 footprint（patch 4）**：`exec` 切换 cache group 时没有从旧 group 减去任务足迹；带 `CLONE_VM` 无 `CLONE_THREAD` 的任务在 `de_thread()` 后仍保留旧 mm/group。
3. **memory-heavy 进程 footprint 估计错误（patch 5/6）**：Jirka Hladky 报告 NAS MG Class D（112 线程）在双路 Sierra Forest 上开 CAS 反而慢 65%，根因是 CAS footprint 在测试期间一直报 0——完整 VMA list sweep 对 NAS MG 需 30–40 秒（超过测试时长）；即使加入 within-sweep 累积（patch 5），NUMA hint fault 仍只在 scanner 置 PTE 无效后触发，NAS MG 的 NUMA-fault footprint 约到 4.4s 才超过 LLC size；patch 6 在第二次 sweep（`mm->numa_scan_seq >= 2`）前用 RSS 作为 footprint 下限。
4. **PowerPC fail-open（12-12 发现、今天细化）**：POWER9 的 `get_effective_llc_bytes()` 返回 0，容量检查在 footprint=0 时为 `0 < 0` 为假而允许聚合；从不触发 NUMA fault 的 `stress-ng sem` 正好 footprint 为 0，在 IBM ic922（2-socket POWER9、SMT4、160 CPU/20 LLC）上回退 29%；RSS floor 让常驻进程在零 LLC 下呈正 footprint 从而实际关闭 CAS。

今天新增的信息：Jirka 澄清在 ic922 上 `sd_llc_size=8`（每 cache domain 为两个 SMT4 core 的 core pair，8 CPU，10 LLC/node），`get_sched_cache_scale()` 在默认 `aggr_tolerance=1` 下返回 1，因此 `invalid_llc_nr()` 的条件 `!(nr_running_avg * cpu_smt_num_threads * 5 < scale * sd_llc_size)` 为 `!(20 < 32)` 并不拦截，进程之所以被聚合是「两个门都放行」；此外他还发现即使 `aggr_tolerance=0` 也仍打包，说明除 capacity gate 外 balancer 侧还有把被拒进程导向同 LLC 的路径（`p->preferred_llc` 不清等）。Donet Tom 则从另一角度提问：NUMA balancing 未启用（单 NUMA node 多 LLC）时 `exceed_llc_capacity()` 永远 false，大 working set 仍无门控。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）系列基于 `sched/core` commit `5be296f11133`，只改 `include/linux/sched.h` 与 `kernel/sched/fair.c`（6 补丁 +210/−58）：

- 1/6 `sched/cache: Update nr_running_avg before testing it in task_cache_work()`（Hang Zhengyang，`Fixes: 7b34bb1ca324`）：拆 `exceed_llc_nr()` / `invalid_llc_nr()`，扫描后先 `update_avg_scale()` 再测 `exceed_llc_nr()`，超限则 `grp->cpu = -1`。
- 2/6 `sched/cache: Make the cache group footprint atomic`（Chen Yu）：`sched_cache_group->footprint` 从 `unsigned long` 改 `atomic_long_t`，相关读写改原子操作。
- 3/6 `sched/cache: Update the cache group footprint once per NUMA placement`（Chen Yu）：把 `task_numa_placement()` 内每 node/fault type 的累加移到末尾，新增 `sched_cache_footprint_add()` 一次累加。
- 4/6 `sched/cache: Remove the task's footprint from the old group on exec`（Jemmy Wong，`Fixes: 808915f982c2`）：新增 `sched_cache_footprint_remove()` 并在 `sched_cache_replace_grp()` 中调用。
- 5/6 `sched/cache: Account hint faults to the footprint as they arrive`（Tim Chen，`Fixes: 808915f982c2`）：`task_struct` 增加 `sched_cache_window footprint_window`（`batch`/`contrib`），`task_numa_fault()` 以 512 页为批量把 hint faults 累到窗口并同步 `footprint_pending`；`exceed_llc_capacity()` 用 `max(history, history/2 + window)`。
- **6/6 `sched/cache: Use the RSS as the footprint floor until the second NUMA sweep`**（Tim Chen / Chen Yu，`Fixes: 808915f982c2`、`Reported-by: Jirka Hladky`）：`struct sched_cache_group` 增加 `unsigned long rss`；新增 `sched_cache_early_rss(p)`，在 `mm && mm->numa_scan_seq < 2` 时返回 `get_mm_counter(mm, MM_ANONPAGES) + get_mm_counter(mm, MM_SHMEMPAGES)`，否则返回 0（`CONFIG_NUMA_BALANCING` 未启用时恒返回 0）；`task_cache_work()` 每次扫描前计算并 `WRITE_ONCE(grp->rss, rss)`；`exceed_llc_capacity()` 中 `footprint = max(footprint, READ_ONCE(grp->rss))`（注释「Until the second NUMA sweep completes, the RSS is the floor」）；`mm_init_sched()` 把 `grp->rss` 清零。选择 `numa_scan_seq >= 2` 而非 1 是因 scanner 置 PTE 为 PROT_NONE 与最终 NUMA hint fault 之间有竞态窗口，需保证至少积累了一个完整周期的 hint fault。

**今天的新发现与待讨论方案（尚未形成补丁）**：

- Jirka 认为 `Move powerpc to generic cacheinfo` 系列（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-007-cacheinfo-powerpc-sched-move-powerpc-to-generic-cacheinfo.html">sched-20261215-007</a>）是让 `llc_bytes` 变为非 0 的缺失数据层，但它本身不覆盖两件事：① 零 footprint 窗口（从未触发 NUMA fault 的进程即使有真实 `llc_bytes`，容量检查仍会 `0 < llc_bytes*scale` 放行，这由 RSS-floor patch 解决）；② 被拒绝进程仍被导向同 LLC 的残余 steering（位于调度器侧，候选 `migrate_llc_task_wrong_dst()`、`migrate_degrades_llc()` 与拒绝分支不清 `p->preferred_llc`）。建议把 cacheinfo 系列与 Chen Yu 的 footprint 系列都打上，在 IC922 上组合验证：真实约 10 MiB core-pair L2、`sd_llc_size=8`、小 RSS 的 sem 进程会被容量检查「legitimately」放行，届时 packing 结果将由 balancer 侧而非容量检查决定。
- Donet Tom 的方案疑问：在单 NUMA node 多 LLC 系统 NUMA balancing 不活跃，`exceed_llc_capacity()` 恒返回 false（`#ifdef CONFIG_NUMA_BALANCING` 下依赖 `sched_numa_topology_type`/`numa_balancing_enabled` 状态），大 working set 可能被无容量检查地聚合；他建议这类系统也回退到进程 RSS 作为 footprint。

## 版本演进与当前进展

*current_version: v1（2026-12-12，`<cover.1796981894.git.yu.c.chen@intel.com>`，6 补丁；今日未发新版本）*。

- v1 之前的历史（<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-016-sched-cache-remove-the-old-cache-group-footprint-on-exec.html">sched-20261109-016</a>、<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-018-sched-cache-avoid-cache-aware-scheduling-for-memory-hea.html">sched-20261118-018</a>、<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-009-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261203-009</a>、<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-002-sched-cache-update-nr-running-avg-before-testing-it-in-task.html">sched-20261209-002</a>、sched-20261123-* 等）：Jemmy Wong 的 exec footprint 修复、Chen Yu 的 RSS/足迹门控初版、Hang Zhengyang 的 scan 修复、Tim Chen/Chen Yu 的 `get_nr_threads()` 检查收敛（见上文 TL;DR）。
- v1（2026-12-12，<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-003-sched-cache-fixes-for-cache-aware-scheduling-scan-and-footpr.html">sched-20261212-003</a>）：6 补丁合并系列发出；Jirka 承诺 review/testing，Shrikanth 质疑 scale，Tim 同意加显式零 LLC 检查。
- **2026-12-15（今天）**：Jirka 给出 POWER9 ic922 的 `scale==1`/`sd_llc_size=8` 拓扑与 `stress-ng sem` 回退 29%（34.1→26.8 M ops/s）的完整分析，并指出 `aggr_tolerance=0` 下仍打包的同一 boot A/B，指向 balancer 侧 `migrate_llc_task_wrong_dst()`/`migrate_degrades_llc()` 与 `p->preferred_llc` 未清；提出把 cacheinfo 系列与 footprint 系列组合上机验证的计划，愿提供 placement/每任务 NUMA-fault 快照。Donet Tom 质疑单 NUMA node 多 LLC（NUMA balancing 未启用）场景下 `exceed_llc_capacity()` 恒 false 的问题，问是否也应在该场景回退 RSS。无作者回复、无新版本。

## Maintainer 意见与讨论焦点

- **Tim Chen**（12-12，此前轮次）：同意在 `exceed_llc_capacity()` 显式做 `if (!llc) return true`（零 cache size 检查），并指出 Shrikanth 的 PowerPC cacheinfo 系列落地后该问题应消失；今天未在本日缓存发言。
- **Jirka Hladky（Red Hat 测试者）**：今天提供了最关键的实测：
  - IC922 拓扑与 scale 澄清（POWER9 SMT4、160 CPU、20 个 LLC、每 LLC 8 CPU、`sd_llc_size=8`，`aggr_tolerance=1` 默认下 scale=1），`invalid_llc_nr()` 条件 `!(20<32)` 不拦截，容量检查在 `llc_bytes=0`/footprint=0 时 `0<0` 也放行——两类门都放行所以 sem 进程保持聚合，CAS on 时 `stress-ng sem` 从 34.1 降到 26.8 M ops/s（-29%）。
  - 同 boot A/B：`aggr_tolerance=0`（scale==0，`invalid_llc_nr()` 拒绝所有进程）时线程仍打包，而 `enabled=0` 时分散 → 说明「a CAS path steers refused processes」；代码阅读候选为 balancer 侧 `migrate_llc_task_wrong_dst()`/`migrate_degrades_llc()` 以及 `task_cache_work()` 拒绝分支只重置 `grp->cpu` 而从不清 `p->preferred_llc`。
  - 对 `Move powerpc to generic cacheinfo` 系列的判断：它是缺失数据层，但零 footprint 窗口需 RSS-floor patch、残余 steering 在调度器侧；建议把两系列都应用后在同一 IC922 上做组合 A/B（enabled 1 vs 0、`aggr_tolerance=0` 的 refused 场景），愿分享 placement 与 per-task NUMA-fault 快照。
- **Donet Tom（Qualcomm 测试/评审者）**：今天对 patch 6 提出新场景问题——单 NUMA node 多 LLC 系统上 NUMA balancing 未激活，`exceed_llc_capacity()` 恒返回 false，是否同样导致大 working set 进程被无容量检查地聚合？是否也应对这类系统回退到 RSS？
- **Shrikanth Hegde**：12-12 质疑 scale 值（今天 Jirka 的回复即回应其问题），本日缓存未包含 Shrikanth 的原始邮件；Jirka 澄清后其疑问应已部分解答（scale=1 在 IC922 上确实成立且不拦截，因为 `sd_llc_size=8`）。
- **争议与未解决点**：① Donet 提出的「NUMA balancing 关闭 / 单 NUMA node 多 LLC」场景是否也需要 RSS gate，无作者回应；② Jirka 指出的 balancer 侧残余 steering（`aggr_tolerance=0` 仍打包）属尚未被系列覆盖的新问题；③ 系列本身（6 补丁）无 sched 维护者正式 review，Jirka 的测试结果尚未公布。

## 合入评估

*likelihood=medium*。系列应对的是已确认的回归（NAS MG 65% 慢、PowerPC `stress-ng sem` -29%），修复方向此前获 Tim/Jirka 认可，且六个补丁各有 `Fixes:`；但 v1 至今无 sched 维护者正式 review、Jirka 原定「下周」的测试结果尚未提供，今天又暴露两个新覆盖面（balancer 侧 steering、NUMA balancing 未启用场景）。

*blocking_issues*：① 缺 sched 维护者正式 review 与 Jirka 在 IC922/x86/POWER9 上的实测结果；② PowerPC 零 LLC 是显式 `if (!llc) return true` 还是等 Shrikanth cacheinfo 系列未定；③ Donet 提出的单 NUMA node 多 LLC/未启用 NUMA balancing 场景的 gate 缺失待作者答复；④ Jirka 发现的 `aggr_tolerance=0` 仍打包（`p->preferred_llc`/balancer 侧）是否需纳入本系列或作为 follow-up 未定；⑤ patch 2/3 原子化/单次更新的性能影响仅作者主观描述，无公开 benchmark；⑥ `update_avg_scale()` 舍入/迟滞改进留待 follow-up；⑦ patch 6 依赖 `numa_scan_seq >= 2` 的启发式是否覆盖所有 workloads 未验证。*next_action*：Jirka 完成 review 与 IC922/POWER9（含应用 cacheinfo 系列后的组合）测试并回帖；作者回应 Donet 的 NUMA balancing 未启用场景与 Jirka 的 balancer 侧 steering 发现，决定是否扩系列；Tim/Chen Yu 决定显式零 LLC 检查并推进 sched 维护者评审。

## 效果评估

- 历史/本日引用的实测数字：
  - Jirka 的 POWER9 IC922 数据（今天原文）：CAS on vs off，`stress-ng sem` **34.1 M ops/s → 26.8 M ops/s，回退 29%**，开始于唯一内核变化为 `CONFIG_SCHED_CACHE=y` 的构建；拓扑为 2x POWER9、SMT4、160 CPU、20 LLC（每 LLC 8 CPU、L2 512KB 报告于 hwloc/lscpu 口径不一致）。
  - 此前（<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-001-sched-cache-avoid-cache-aware-scheduling-for-memory-heavy-pr.html">sched-20261211-001</a>/20261212-003）：RSS bound + within-sweep fault 累积合用后 NAS MG D 1x64 从 **+58% → +0.3%**、MG C 1x4 从 **+28% → -0.2%**；NAS MG Class D 4.4s 窗口内 NUMA-fault footprint 才超过 LLC size；完整 VMA sweep 需 30–40s。
  - Tim Chen/Chen Yu 的 patch 1 历史数据：`hackbench -g 1 --threads --pipe -s 100 -f 20` long run CoV **70%→3%**、short run **16%→3%**。
- 注意：Jirka 的 29% 数据是**开启整个 CAS 特性**（v7.2 基线，不含本补丁系列）时的结果；组合 cacheinfo + 本系列后的预期改善目前只是 Jirka 的分析推断，尚无实测数字；patch 2/3 的性能影响是作者主观判断，未见数据。

## 我可以参与的点

- **testing**：在 IC922（或用 QEMU 2-node/多 LLC 模拟）+ POWER9 上按 Jirka 的方案做组合测试——先应用 `cacheinfo, powerpc, sched: Move powerpc to generic cacheinfo` 系列、再叠加本系列，跑 `stress-ng sem`（enabled 1 vs 0、`aggr_tolerance=0` 的 refused 场景），记录 placement 与 per-task NUMA-fault 快照并回帖。
- **testing**：构造单 NUMA node 多 LLC（NUMA_BALANCING 关闭或仅一个 node）系统，验证 Donet 的担忧：`exceed_llc_capacity()` 是否恒 false、memory-heavy 大 working set 是否被无门控聚合；若复现，给出补丁 6 中 `sched_cache_early_rss()` 是否可无条件（不依赖 numa_scan_seq）提供 RSS 输入的评估数据。
- **review**：审阅 patch 5 的 `footprint_window` 与 patch 4 的旧 group 减法在并发/exit/exec 下是否重复扣减，patch 6 中 `grp->rss` 的 `WRITE_ONCE/READ_ONCE` 可见性与 `mm->numa_scan_seq` 跨 NUMA placement 的更新时机；核对 `sched_cache_early_rss()` 对 `p->mm` 为 NULL（kthread）与 `CONFIG_NUMA_BALANCING=n` 的行为。
- **review**：检查 Jirka 指出的残留 steering 路径（`migrate_llc_task_wrong_dst()`、`migrate_degrades_llc()`、`task_cache_work()` 拒绝分支未清 `p->preferred_llc`），判断是否需要补丁并回帖分析。
- **discussion**：就「显式 `if (!llc) return true`」与等待 cacheinfo 系列的统一策略、以及 NUMA balancing 未启用时是否应始终用 RSS 作为 footprint 输入，向作者与维护者提供数据/意见。

## 参考链接

- v1 cover（旧）: https://lore.kernel.org/all/cover.1796981894.git.yu.c.chen@intel.com/
- patch 6/6（本线程）: https://lore.kernel.org/all/81ac6cb001540d7041a471c3820cddbf96cfb4c4.1796981894.git.yu.c.chen@intel.com/
- Jirka 今天回复（IC922 数据/scale 澄清）: https://lore.kernel.org/all/CAE4VaGC8Ek3_k+pq1uUnjEOiDnv2SooeW3Cfb+CvNKO+2nezmA@mail.gmail.com/
- Donet Tom 今天回复（单 NUMA node 疑问）: https://lore.kernel.org/all/797eaddd-1fc2-4948-95db-0625945ff68f@oss.qualcomm.com/
- Jirka 11 月汇总（旧）: https://lore.kernel.org/all/CAE4VaGAL5FPGUrG76pzf=9pJTaMWa60pbkLv-ZXCFjr5H2JpDg@mail.gmail.com/
- tip-bot commit / stable backport: 未获取到
