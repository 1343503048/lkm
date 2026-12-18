---
id: sched-20261126-014
date: '2026-11-26'
subject: 'sched/fair: Extend util_est to improve rampup time'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261126051429.14091-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261126051429.14091-7-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved: []
current_version: v3
patch_series:
- version: v2
  msgid: <20260504020003.71306-5-qyousef@layalina.io>
  date: '2026-05-04'
  summary: capacity-aware 系列 04/13：fits_capacity() 改 per-rq 阈值、去 1280/1024 魔数 margin
  review_outcome: Zhan/Chen 指出 invalid_llc_nr() 误绑，Qais 同意拆 fits_llc_nr() 但反对新增 magic
    number
- version: v3
  msgid: <20261126051429.14091-1-qyousef@layalina.io>
  date: '2026-11-26'
  summary: 10 补丁：pelt 近似函数、fits_capacity/sugov headroom 去魔数、util_est 快速 rampup + periodic
    识别、debugfs rampup_multiplier 及开关
  review_outcome: 1/10 已带 Viresh/Rafael Acked 与 Vincent/Christian Reviewed；Li kunyu
    对 03/10 提命名建议，其余无新 review
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 除 1/10 外无维护者 review
  - 改变 schedutil headroom 与 misfit 阈值的默认行为需维护者认可
  - fits_capacity() 签名与 invalid_llc_nr() 等主线调用者需对齐
  - 缺多平台性能/功耗量化数据
  next_action: 维护者评审 4/5/6/7 的行为变化；作者回应 03/10 命名问题并补实测
contribution_opportunities:
- kind: testing
  description: 实测 5/10 headroom 与 6/7/8/9/10 对 rampup/功耗的影响并回帖数据
- kind: review
  description: 审阅 4/10 动态 fits_capacity 阈值及对 invalid_llc_nr() 的影响
- kind: review
  description: 审阅 6/10/7/10 util_est 跨激活累计与 periodic 判定的边界
- kind: discussion
  description: 回应 03/10 基础单位命名建议并讨论 rampup_multiplier 的 per-task 接口
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 11
related_articles:
- sched-20260923-003
- sched-20261005-006
- sched-20261102-022
tags:
- cfs
- eevdf
- cpufreq
- perf
title: 'sched/fair: Extend util_est to improve rampup time'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a>：Qais Yousef 早期 capacity-aware 系列（v2 04/13）的 `fits_capacity()` 清理补丁把宏（`cap*1280 < max*1024`）换成 per-rq 的 `fits_capacity_threshold`；Zhan Xusheng 指出新签名会让主线 `invalid_llc_nr()` 把「LLC 内 CPU 数」当容量误绑到 `@cpu` 参数，提议拆出 `fits_llc_nr()` 独立 helper（`nr_threads * 100 < (u64)nr_cpus * 80`，与旧式等价），Chen Yu 补充用 `x*5 < y*4`（移位）更快。
- <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>：Zhan 采纳 `x*5 < y*4` 并给出完整溢出论证（`nr_running_avg` 是 u64；`scale ≤ 99` 时右侧远低于 INT_MAX），决定把独立补丁压后到 04/13 排队之后。
- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>：Qais 回帖致谢抓出问题（否则 vN 会漏掉），表示「happy to split，但不乐见又出现一个用 magic number 的新 user」，请作者发拆分补丁并讨论细节；与同日 Zhan 的新单补丁（`sched/cache: Don't use fits_capacity() to compare thread and CPU counts`）联动。
- sched-20261126（今天）：**Qais Yousef 发出重编后的 v3 系列（10 补丁，v2 为 13 补丁）**——把原容量感知系列收敛为 10 枚：1/10 `sugov_apply_dvfs_headroom` 重命名与迁入 `cpufreq_schedutil.c`（已带 Viresh Kumar/Rafael Wysocki 的 Acked-by 与 Vincent Guittot/Christian Loehle 的 Reviewed-by）；2/10 `approximate_util_avg()`；3/10 `approximate_runtime()`；4/10 `fits_capacity()` 去魔数（v2 04/13 的延续，现改为用 `approximate_util_avg()` 按下一 tick 的 misfit 阈值动态计算）；5/10 `sugov_apply_dvfs_headroom()` 去掉 1.25 魔数改用 `approximate_util_avg()` + 新 per-CPU `dvfs_update_delay`（`CONST_DVFS_HEADROOM` sched_feat 可回退）；6/10 **核心**：扩展 util_est，跨激活累计 runnable 的 `delta_exec`（含非不变性信号的利用）以加快长跑任务的 util_avg 收敛；7/10 util_est 识别 periodic 任务（新增 `util_avg_dequeued`），只在「过渡期」加速、稳定周期任务仍精确保守以保功耗；8/10 debugfs 新增 `sysctl_sched_qos_default_rampup_multiplier` 让用户态为 bursty 任务选择更快的 rampup（并减缓 util_est 的 EWMA 衰减）；9/10 `rampup_multiplier == 0` 时关闭 util_est（`UTIL_EST_RAMPUP_ZERO`）；10/10 enabled 时新建任务 `util_avg` 初始置 0（`UTIL_EST_FORCE_POST_INIT` 可强制旧行为）。**Li kunyu 对 03/10 提问**：建议把 1024 显式命名成 `period` 基础单位，询问这样是否更好；作者当日未回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> → <a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a> → <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>）Qais 的 capacity-aware 系列原本是一套 13 补丁的改动（fits_capacity 去魔数、schedutil DVFS headroom 去魔数等）。其中 `fits_capacity()` 的魔数 margin（`cap*1280 < max*1024`，即 80% 阈值）在多样化系统上不再合适：系统算力过剩时会浪费大量容量不愿 upmigrate，小核欠供能时则希望更快迁走。v2 的清理方式换成 per-rq 阈值，但触发与主线 cache-aware 代码（`invalid_llc_nr()`）的签名冲突，引来 Zhan/Chen 的 `fits_llc_nr()` 独立 helper 提案，Qais 同意拆分但反对引入新的 magic number。

v3 把系列重编为 10 补丁，核心问题意识是：**utilization invariance（算力/频率变化时 util 信号不变）与固定比例 headroom 会造成明显延迟**——任务变忙时 `util_avg` 要爬很久才升到真实需求，而 schedutil 只给固定 25% 的 headroom 来覆盖下一次 DVFS 决策前的增长；固定 80% 的 misfit 阈值同理。系列因此用 PELT 近似函数（`approximate_util_avg()`/`approximate_runtime()`）替代魔数，并扩展 util_est 让任务在过渡期更快达到真实 util、同时不牺牲稳定周期任务的功耗。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a> / 20261005-006 / 20261102-022 的 `fits_capacity()` 讨论；v3 共 10 补丁）：

- **1/10 `sched: cpufreq: Rename map_util_perf to sugov_apply_dvfs_headroom`**：`map_util_perf()` 并非「映射」，而是为 util 增长留 DVFS headroom；重命名为 `sugov_apply_dvfs_headroom()` 并迁到 `kernel/sched/cpufreq_schedutil.c`（只与 schedutil 相关，不共享给其它 governor），附文档（被 Acked/Reviewed）。
- **2/10 `sched/pelt: Add a new function to approximate the future util_avg value`**：`approximate_util_avg(util, delta)`——给定当前 `util_avg` 与运行时长 delta，用 `accumulate_sum()` + `___update_load_avg()` 估算未来值（`delta == 0` 或已满 scale 直接返回）。
- **3/10 `sched/pelt: Add a new function to approximate runtime to reach given util`**：`approximate_runtime(util)`——从 0 爬到给定 util 所需的运行时间（以 1024 为一个 period ≈1ms 累加，用于后续 schedutil 响应时间可调项）。
- **4/10 `sched/fair: Remove magic hardcoded margin in fits_capacity()`**：`fits_capacity_threshold` 改为按「若任务继续运行一个 `TICK_USEC`（misfit migration 的最坏触发延迟），它在下一 tick 是否变成 misfit」用 `approximate_util_avg()` 动态计算，替代 80% 硬编码；rq 初始化时置 `SCHED_CAPACITY_SCALE`，debugfs 暴露。
- **5/10 `sched: cpufreq: Remove magic 1.25 headroom from sugov_apply_dvfs_headroom()`**：用 `approximate_util_avg()` 按 `dvfs_update_delay`（governor 发 DVFS 更新的周期）与 `TICK_USEC` 的较大者计算 headroom；新增 per-CPU `dvfs_update_delay`（schedutil 填充）；行为会变（部分系统 rampup 更快、部分更慢），可用 `CONST_DVFS_HEADROOM` sched_feat 回退旧行为。
- **6/10 `sched/fair: Extend util_est to improve rampup time`**（核心）：运行期间累计非不变性版本的 util（跨多次激活记录 runnable 期间的 `delta_exec`）以加快任务收敛到新 `util_avg`；enqueue/dequeue 处 util_est 行为保持不变；changelog 附 M1 Mac Mini 上 rampup 曲线对比（任务从 0 爬到满载的 util_avg 变化）。
- **7/10 `sched/fair: util_est: Take into account periodic tasks`**：新字段 `util_avg_dequeued`；用 `util_avg` 在 `util_est_update()` 调用之间是否上升判断「过渡期」，只对过渡任务启用快速 rampup，稳定周期任务保持精确以省功耗（更小的 DVFS headroom）。
- **8/10 `sched/debugfs: Add rampup_multiplier to debugfs`**：`sysctl_sched_qos_default_rampup_multiplier`（默认值，意图后续提供 per-task 接口）——只帮助任务在「变得更忙」时更快过渡到更高性能状态，不影响完美周期任务；同时减缓 util_est 的 EWMA 衰减以让 bursty 任务保持更快 rampup；与 uclamp 互补（uclamp 给绝对 min/max，rampup_multiplier 给相对反应性）。
- **9/10 `sched/fair: Disable util_est when rampup_multiplier is 0`**：`rampup_multiplier == 0` 表示任务不要求响应性，可关闭 util_est（`UTIL_EST_RAMPUP_ZERO` sched_feat，默认开）。
- **10/10 `sched/fair: Don't mess with util_avg post init`**：util_est 启用时新建任务 `util_avg` 初始置 0（不再「水晶球」外推）；`UTIL_EST_FORCE_POST_INIT` 可强制旧行为；作者称不应影响 geekbench 这类单线程峰值负载（有前序更快 rampup 与 uclamp_min 兜底）。

## 版本演进与当前进展

*current_version: v3（2026-11-26，`<20261126051429.14091-1-qyousef@layalina.io>`，10 补丁）*。

- v2（2026-05 起的 capacity-aware 系列，13 补丁）：`fits_capacity()` 去魔数补丁（04/13）与主线 `invalid_llc_nr()` 的签名冲突在 9-23/10-05 讨论，Qais 在 11-02 同意拆分 helper、反对新增 magic number。
- v3（今天）：系列重编为 10 补丁——`fits_capacity()` 改为基于 `approximate_util_avg()` 的动态阈值；新增 schedutil headroom 动态化、util_est 快速 rampup（含 periodic 识别）、debugfs `rampup_multiplier` 与配套开关。
- 今日评审：仅 Li kunyu 对 03/10 提出命名/基础单位的问题；无维护者新回复。

## Maintainer 意见与讨论焦点

- 今日无维护者/资深评审者在缓存中回帖；无 NAK。
- 补丁自带的历史评审痕迹：1/10 有 `Acked-by: Viresh Kumar`、`Acked-by: Rafael J. Wysocki`、`Reviewed-by: Vincent Guittot`、`Reviewed-by: Christian Loehle`，说明该 rename/迁移与 schedutil 侧方向已被确认；其余补丁尚无维护者签署。
- **Li kunyu（社区成员）** 对 03/10 `approximate_runtime()` 提问：是否应把 1024 显式命名成「一个完整的 period」基础单位（`u64 period = 1024; /* one period = 1024 delta units */`），并问整体效果是否更好；作者当日未答。
- 潜在争议点（由 v2 历史延续）：引入动态阈值/头部空间会改变 schedutil 与 misfit 的行为（作者自己承认「部分系统更快、部分更慢」），需要维护者评估是否接受这种全局行为变化以及是否保留各 sched_feat 回退开关。

## 合入评估

*likelihood=medium*。v3 结构清晰、1/10 已获多方 Acked/Reviewed、并保留多个 sched_feat 回退路径；但该系列改变 schedutil headroom 与 misfit 阈值的全局默认行为，涉及 PELT 新函数与 util_est 核心语义，尚无调度/schedutil 维护者的明确表态，`fits_capacity()` 与 cache-aware 代码的交互（`invalid_llc_nr()`）也需确认最终处理方式（v3 已从 per-rq 阈值改为基于 `approximate_util_avg()`，但 helper 拆分与 `invalid_llc_nr()` 的适配仍需主线代码对齐）。

*blocking_issues*：① 除 1/10 外无维护者 review；② 改变 schedutil/misfit 默认行为需维护者认可（并确认回退 sched_feat 足够）；③ 与 `invalid_llc_nr()`/`fits_capacity()` 签名变化的兼容性需与主线 cache-aware 代码对齐；④ 缺性能/功耗量化数据（目前仅 6/10 有 rampup 曲线，无多平台 benchmark）。

*next_action*：维护者评审 v3（尤其 4/5/6/7 的行为变化）；作者回应 Li kunyu 的命名问题并补充实测数据。

## 效果评估

- 6/10 的 changelog 给出 M1 Mac Mini 上「任务 rampup 时 util_avg 曲线」的对比图（打补丁前后 util_avg 到达稳态的速度；具体数值在缓存中未完整获取到）。
- 作者定性表述（主观判断，未见多平台量化数据）：5/10 会让部分系统 DVFS rampup 更快（受 TICK 或 rate_limit_us 影响）、部分更慢；性能影响「若没有 utilization invariance 的黑洞效应本应不可见」；9/10 与 7/10 的动机是功耗（稳定周期任务维持精确 util 以给更小 DVFS headroom）；10/10 不应影响 geekbench 类单线程峰值。

## 我可以参与的点

- **testing**：在 big.LITTLE（如 rb5/Orion）与 x86 上实测 5/10 的 schedutil headroom 与 6/7/8/9/10 对 rampup、能耗（如 hackbench/cyclictest 与 `perf stat`/功耗计）的影响，回帖量化数据。
- **review**：审阅 4/10 去掉 80% margin 后用 `approximate_util_avg()` 计算 `fits_capacity_threshold` 的正确性，以及对 `invalid_llc_nr()` 等主线调用者的影响。
- **review**：审阅 6/10/7/10 对 util_est 语义的改动（跨激活累计 `delta_exec`、`util_avg_dequeued` 判定 periodic）在 enqueue/dequeue、migration、group scheduling 下的边界。
- **discussion**：回应 Li kunyu 关于 03/10 的「基础单位」命名建议，并讨论 `rampup_multiplier` 是否需要暴露 per-task 接口。

## 参考链接

- v3 01/10: https://lore.kernel.org/all/20261126051429.14091-2-qyousef@layalina.io/
- v3 04/10: https://lore.kernel.org/all/20261126051429.14091-5-qyousef@layalina.io/
- v3 05/10: https://lore.kernel.org/all/20261126051429.14091-6-qyousef@layalina.io/
- v3 06/10: https://lore.kernel.org/all/20261126051429.14091-7-qyousef@layalina.io/
- v3 10/10: https://lore.kernel.org/all/20261126051429.14091-11-qyousef@layalina.io/
- Li kunyu 的提问: https://lore.kernel.org/all/e64956eb-393e-6fa7-3351-acffa4ee779e@open-hieco.net/
- 前几日文章: <a class="article-ref" href="/lkm/2026/09/23/sched-20260923-003-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20260923-003</a>、<a class="article-ref" href="/lkm/2026/10/05/sched-20261005-006-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261005-006</a>、<a class="article-ref" href="/lkm/2026/11/02/sched-20261102-022-sched-fair-remove-magic-hardcoded-margin-in-fits-capacity.html">sched-20261102-022</a>
