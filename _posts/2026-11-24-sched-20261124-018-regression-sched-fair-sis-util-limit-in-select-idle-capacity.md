---
id: sched-20261124-018
date: '2026-11-24'
subject: '[REGRESSION] sched/fair: SIS_UTIL limit in select_idle_capacity()   leaves
  busy tasks on little CPUs while big CPUs are idle'
subsystem: sched
type: regression
status: under_review
severity: high
thread_root_msgid: <CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM>
lore_url: https://lore.kernel.org/all/CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
authors:
- James Buck
maintainers_involved:
- Andrea Righi
- Vincent Guittot
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: 61ea17a63719
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 待维护者就 revert vs 修正扫描预算/终止条件达成一致
  - Vincent 观察到的 load balance 迁移延迟是否独立问题待查
  next_action: 维护者确认后合入 Usama 的 revert 或改写 select_idle_capacity 扫描逻辑并 Cc stable
contribution_opportunities:
- kind: testing
  description: 在其它非对称平台复现零预算跳过与 nr 截断扫描两种失效模式并补充数据
- kind: review
  description: 评估 revert 与最小扫描预算/继续扫描方案的取舍及 Cluster 级迁移延迟
- kind: discussion
  description: 就统一对称/非对称 CPU 选择策略回应 Andrea 征询
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 3
related_articles:
- sched-20261113-001
tags:
- cfs
- load_balance
- regression
- arm64
title: '[REGRESSION] sched/fair: SIS_UTIL limit in select_idle_capacity()   leaves
  busy tasks on little CPUs while big CPUs are idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>：Usama Arif 提交 revert 补丁，回退 `61ea17a63719`（给 `select_idle_capacity()` 套用 SIS_UTIL 扫描预算）：该提交在非对称路径下因零扫描预算而跳过 allowed domain 的全量搜索，导致唤醒型延迟敏感负载的分钟级 p50 延迟从 129ms 恶化到 223ms。补丁带完整 benchmark 数据与 `Fixes:` 标签，并 Cc stable，属于明确的回归修复，但当日尚未有维护者表态。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-018-regression-sched-fair-sis-util-limit-in-select-idle-capacity.html">sched-20261124-018</a>（今天）：**第二份回归报告出现，维护者倾向 revert**——James Buck 在 Orange Pi 6（CIX CD8180 "Sky1"，12 核 big.LITTLE arm64）上报告同一个 commit 使 CPU-bound 多线程负载慢 12-19%：worker util 约 850-1018 超过所有 capacity 的 fitting 余量后，`select_idle_capacity()` 的 `nr_idle_scan` 预算（约 6）让扫描在到达 idle big CPU 前就停止，线程被放到 idle little CPU；llama.cpp 8 线程 pp512/tg128 从 123.5/36.5（6.18.64）降到 109.0/29.5（7.3.5），`NO_SIS_UTIL` 或作者附的局部 patch 可恢复到 122.1/35.9 与 121.7/35.7。Andrea Righi 综合两份报告后表示「reverting the commit seems the safest thing to do for now」并征询 Prateek/Vincent；Vincent Guittot 在 radxa O6 上复现同样现象（7.4-rc4+tip 124.4 vs NO_SIS_UTIL 136.3），并疑惑为何 newly_idle/periodic load balance 未更早把任务拉到 mid/big 核（约 15-20ms 才迁移）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）`61ea17a63719`（"sched/fair: Add SIS_UTIL support to select_idle_capacity()"）把 SIS_UTIL 的扫描预算套用到 `select_idle_capacity()`。`select_idle_sibling()` 的早期检查先看 target、previous、recently used CPU；若都没选中，非对称路径调用 `select_idle_capacity()` 搜索 allowed domain。启用 SIS_UTIL 后，扫描预算为 0 时它在搜索之前就返回 -1，调用方随即返回所选 target，即使 domain 里还有未检查的 idle 且适配任务的 CPU。扫描预算由聚合 CFS utilization 推导，而任务唤醒时高聚合 utilization 可与 idle CPU 并存。

今日 James 补充了「预算非零但仍然太短」的新失效模式：任务 util 约 850-1018，超过任一 capacity（含 1024 核的约 819 fitting 上限），`select_idle_capacity()` 不会提前返回「fitting」，只能返回扫描到的最佳 idle CPU。Orange Pi 6 拓扑（ACPI boot，无 SMT，firmware PPTT 给一个覆盖 12 CPU 的 MC domain，带 `SD_ASYM_CPUCAPACITY(_FULL)` 与 `SD_SHARE_LLC`，每 cluster 下有 CLS domain）：

```
CPUs     capacity
0-1       1024
2-5         279   (little)
6-7         905
8-9         866
10-11     984
```

8/12 CPU busy 时 `nr_idle_scan` 约 6：`x = 7200/12 = 600`，`y = 1024 - 600^2 * 117^2 / (10000 * 1024) ≈ 543`，`nr = 12 * 543 / 1024 ≈ 6`。于是从 target 起只扫描 6 个 CPU：从 cpu0 起只能看到 cpu0-5（cpu0、cpu1 busy 时最好的 idle 是 little），idle 的 cpu6-11 从未被检查；从 cpu10 起覆盖 10,11,0,1,2,3 同样结果。线程一旦落到 little CPU，下次扫描从那里开始，会持续滞留；负载高于约 85% 时 `nr` 降到 1，函数直接返回 -1。作者指出编号排布让该板容易命中，但效应通用：对 fit 不进任何 CPU 的任务，被 `nr` 截断的扫描只返回部分集合的最优解（如 littles 在 0-3、bigs 在 4-7 的系统，target 在 little 且 `nr <= 4` 时只看得到 little CPU）。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-001-revert-sched-fair-add-sis-util-support-to-select-idle-capaci.html">sched-20261113-001</a>）Usama 的 revert 方案：直接回退 `61ea17a63719`，恢复对 allowed domain 的搜索，同时保留 capacity、uclamp 与 SMT 选择规则及其早退逻辑；副作用是 domain 中无合适 idle CPU 时可能再次需要全量扫描，扫描 CPU 成本可能回升。补丁附带关/开 SIS_UTIL 的对照数据（见效果评估）。

今日 James 给出的试验性 patch（仅供说明，作者明确「I'm not proposing it as the fix, since it gives up what the commit wanted on large asymmetric domains」）：只在 `select_idle_capacity()` 中移除 `nr` 限制（删除 `nr = READ_ONCE(sd->shared->nr_idle_scan)+1`、`if (nr == 1) return -1;` 与循环内 `if (!has_idle_core && --nr <= 0) return best_cpu;`），`select_idle_cpu()` 保留 SIS_UTIL。他提出的改进方向是「keep scanning past nr while nothing has been found that fits」，并表示乐意在该板上测试任何方案、可提供拓扑与 sched domain dump、/proc/schedstat 或 trace。

Andrea 的观点：先前社区讨论过「minimum scan budget」与「accounting for idle CPU availability」，但小的最小值可能仍解决不了 James 的场景；综合 Usama（Grace 上零预算跳过搜索）与 James（非零预算提前停扫）两份报告，先 revert 最稳妥，之后可再统一讨论对称/非对称 CPU 选择的更好策略。

## 版本演进与当前进展

*current_version: null（回归报告 + 内嵌试验 patch，没有版本化补丁）*。Usama 的 revert 补丁（2026-11-13，`<20261113153157.2495664-1-usama.arif@linux.dev>`）尚未合入；今日 James 的报告与 Vincent 的复现为 revert 增加了新证据。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者、sched/fair 贡献者）**：确认「Your case shows that a nonzero budget can stop the scan before reaching an idle big CPU」；此前讨论过 minimum scan budget 与 idle CPU availability 统计，但单独小的最小值可能救不了 James 的 case；「Given both reports, reverting the commit seems the safest thing to do for now. That would restore the previous asym search behavior and we can revisit a better consistent strategy to cover both sym and asym CPU selection later.」并 @Prateek、@Vincent 征询意见。
- **Vincent Guittot（sched/fair 维护者）**：在 radxa O6 + 7.4-rc4 + 最新 tip/sched/core 上独立复现：带 SIS_UTIL 124.4、运行时 `NO_SIS_UTIL` 136.3；惊讶 newly_idle 与/或 periodic load balance 没有更早把任务拉回 mid/big 核——little 核上长跑线程约 15/20ms 才迁到更大核，而 misfit 本应在下一 tick 触发 active load balance，「I wonder if the Cluster level could slow down this migration.」
- **James Buck（报告者）**：已用运行时开关排除 EAS off、llc_balancing off、performance governor、NI_RATE/NI_RANDOM、6.18 misfit 逻辑、恢复旧 `sd_init()` 对非对称子域清 `SD_PREFER_SIBLING` 等变量，怀疑唤醒路径（prompt processing 阶段 block/wake 次数远高于生成阶段）。
- 无 NAK，但两位维护者/资深贡献者均倾向 revert；待 Prateek Nayak 等表态。

## 合入评估

*likelihood=high*。同一 commit 在 arm64 非对称平台（NVIDIA Grace 与 Orange Pi 6 / radxa O6）被两份独立报告证实存在严重性能回归，Andrea 明确提出 revert 最安全、Vincent 复现并补充迁移延迟观察；Usama 的 revert 补丁已存在且带 `Fixes`/Cc stable。*blocking_issues*：待 sched/fair 维护者（Peter Zijlstra / Vincent Guittot）与 K Prateek Nayak 就「revert」还是「保留 SIS_UTIL 但加最小预算/改扫描策略」达成一致；另需确认 Vincent 观察到的 load balance 迁移慢是否属独立问题。*next_action*：维护者确认后合入 Usama 的 revert（或基于 James 方案改写 `select_idle_capacity()` 的扫描终止条件），附 `Fixes: 61ea17a63719` 与 stable 回退。

## 效果评估

- **Usama（2026-11-13，NVIDIA Grace 72 核 arm64，生产延迟敏感唤醒型负载）**：分钟级 p50 延迟 reference 129ms、受影响内核 223ms（+72.9%）；关闭 SIS_UTIL 后 worker 主线程聚合非自愿上下文切换率 71.6k/s→13.3k/s，重新开启回到 73.7k/s；五分钟关闭窗口每请求内核 CPU 时间下降 10.9%，可用分钟级 p50 样本均值 149ms（试运行前 241ms）。
- **James（今天，Orange Pi 6，llama.cpp llama-bench Qwen2.5 1.5B Instruct Q4_K_M，CPU-only 8 线程，pp512 / tg128 tokens/s）**：
  - 6.18.64：123.5 / 36.5
  - 7.3.5：109.0 / 29.5
  - 7.3.5 taskset 到 8 个 big CPU：121.4 / 34.7
  - 7.3.5 运行时 `NO_SIS_UTIL`：122.1 / 35.9
  - 7.3.5 + 作者试验 patch（仅从 select_idle_capacity 去掉限制）：121.7 / 35.7
  - 每 5s 采样显示 stock 7.3.5 每次都有 1-4/8 个线程落在 cpu2-5（little）而 big CPU idle；llama.cpp 每次操作后有 barrier，一个线程在 279-capacity CPU 上就拖住其余 7 个。
- **Vincent（今天，radxa O6 + 7.4-rc4 + tip/sched/core）**：124.4（带 SIS_UTIL）vs 136.3（运行时 `NO_SIS_UTIL`）；little 核上长跑线程迁移到更大核需约 15-20ms。

## 我可以参与的点

- **testing**：在其它非对称平台（big.LITTLE / Intel hybrid / AMD heterogeneous）上复现「fit 不进任何 CPU 时 nr_idle_scan 截断扫描」与「零预算跳过搜索」两种模式，补充不同 `nr_idle_scan` 与拓扑下的数据点。
- **review**：评估「revert」与「保留 SIS_UTIL + 在未找到 fitting CPU 时继续扫描 / 最小扫描预算」两条路线在扫描 CPU 成本与延迟收益上的取舍；帮助分析 Vincent 提出的 Cluster 级负载均衡为何延迟 misfit 迁移。
- **discussion**：在列表回应 Andrea 的征询，就统一对称/非对称 CPU 选择策略提出方案。

## 参考链接

- James 回归报告: https://lore.kernel.org/all/CY5P221MB09262B7D6A68954CC1B3199FBD442@CY5P221MB0926.NAMP221.PROD.OUTLOOK.COM/
- Andrea 倾向于 revert: https://lore.kernel.org/all/awWOCejxtjP12xFX@gpd4/
- Vincent 复现并观察迁移延迟: https://lore.kernel.org/all/CAKfTPtDBk=V+ApVCxGHQ0A+juE-rwid-hBxAF_KoeXbg4Vn5nw@mail.gmail.com/
- Usama 的 revert 补丁: https://lore.kernel.org/all/20261113153157.2495664-1-usama.arif@linux.dev/
