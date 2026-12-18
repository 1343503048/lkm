---
id: sched-20261216-021
date: '2026-12-16'
subject: 'sched: RT throttling cleanup and a bit of documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>
lore_url: https://lore.kernel.org/all/20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Peter Zijlstra
- Juri Lelli
current_version: v6
patch_series:
- version: v2
  msgid: <20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>
  date: '2026-11-10'
  summary: 七补丁：DL 准入迁 sysfs、per-CPU fair_server sysfs、rcutorture 迁移、文档
  review_outcome: Paul 认可但报 divide-by-zero；Randy 文档 nit；Juri 追问与 Mathieu 系列重叠
- version: v3
  msgid: <20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>
  date: '2026-11-13'
  summary: 八补丁，新增 rcutorture 关闭 fair_server 与 fairserver 文档
  review_outcome: Juri 认为 Mathieu 途径更安全，作者 drop 1/8；LTP fail 后 Juri 提出保留+告警折中
- version: v4
  msgid: <20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 六补丁：删 rcutorture 改动、保留 proc 旋钮并镜像/警告、文档拆两补丁
  review_outcome: Juri 指出 sysfs/proc 同步与单位/ABI 文档问题；作者同意改 _ns 并补 ABI 文档；sashiko 报
    doc refs
- version: v5
  msgid: <20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>
  date: '2026-12-09'
  summary: 重写旧 proc warning、proc/sysfs 值一致、去章节号改 reference 宏、新增 sysfs-kernel-sched
    ABI、rebase tip/sched/core
  review_outcome: v5 详情不在今日缓存；cover 给出 v5->v6 变更
- version: v6
  msgid: <20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>
  date: '2026-12-12'
  summary: 7 补丁：int 参数、sched_dl_try_boundary 指针参数、!CONFIG_SYSFS 守卫、kobject 随 rq 静态分配、临时
    ctl_table 解析 proc；DL 用 _us、fair_server 用 _ns，新增 ABI 文档
  review_outcome: 本日无人类维护者新回复；Juri 此前要求 ABI 文档与 _ns、倾向全 ns，DL 侧仍保留 _us 待确认；12-16 Peter
    提出统一 RT/DL/fair/ext server 控制接口并重新审视全局 knob，Juri 指向 HCBS 线程接口总结
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 接口形态未定：需统一 RT/DL/fair/ext server 控制格式并对齐 procfs→sysfs 迁移
  - 全局 RT/DL 带宽控制是否保留/移除未决（Peter 倾向去掉）
  - 需等 HCBS 接口讨论收口并补 v6 逐项 review
  next_action: 作者结合 Peter 与 HCBS 讨论确定统一接口，重做/发 v7 并由 tip/sched 收取
contribution_opportunities:
- kind: discussion
  description: 就统一 server controls 接口、单位与全局 knob 去留提供用户侧反馈
- kind: review
  description: 核对 procfs→sysfs 迁移兼容性与新统一接口 ABI/实现一致性
- kind: testing
  description: v7 后测 fair_server sysfs/proc 兼容、边界值与 LTP proc_sched_rt01 及 cgroup/server
    组合
generated_at: '2026-12-16T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261111-001
- sched-20261112-010
- sched-20261113-010
- sched-20261119-005
- sched-20261120-018
- sched-20261123-004
- sched-20261124-013
- sched-20261124-014
- sched-20261124-015
- sched-20261212-004
tags:
- rt
- deadline
- dl_server
- rt_bandwidth
- cgroup
title: 'sched: RT throttling cleanup and a bit of documentation'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a>：Sebastian Andrzej Siewior（PREEMPT_RT 维护者）发 v2 七补丁系列，梳理 RT throttling 历史包袱：把 CONFIG_RT_GROUP_SCHED 标记为 broken、把 SCHED_DEADLINE 准入控制从 `sched_rt_{period,runtime}_us` 解耦并迁到 `/sys/kernel/sched/dl_{period,runtime}_us`、把 rcutorture 从 procfs 接口迁移走、新增 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}` 的 per-CPU sysfs 接口，并顺带更新文档；Paul E. McKenney 回复「Nice」但指出 divide-by-zero 问题，Randy Dunlap 提文档 nit，作者当场修正。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a>：Juri Lelli 追问是否与 Mathieu Desnoyers 的 dl_server 修复重叠；Sebastian 解释 rcutorture dl_server 处理；Randy 对 1/7 给 LGTM。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>：v3 扩到八补丁（新增 rcutorture 关闭 fair_server 与 fairserver 文档）；Juri 评审 1/8 认为 Mathieu 的途径更安全，作者 drop 该 bit。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>：v3 patch 6/8 在 `!RT_GROUP_SCHED` 删除两个 sysctl 导致 LTP `proc_sched_rt01.fail`；Juri 提出「保留文件 + 仅对 DEADLINE admission control 生效 + 写时 `pr_warn_once`」折中，Sebastian 接受。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a>：v4 收敛为六补丁——删 rcutorture 改动、保留 proc 旋钮并镜像到 sysfs、写时警告、文档拆两补丁；sashiko 指出文档章节引用失效，作者回帖给出 `:ref:` 修正 diff。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-014-sched-add-sysfs-files-for-the-per-cpu-fair-server-knobs.html">sched-20261124-014</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>：v4 的 patch 2/3/4 分别获得评审——Juri 指出 sysfs 写不同步 `sysctl_sched_rt_*` 与 procfs/sysfs 混用语义问题，建议统一 ns 单位与 `_ns` 后缀并补 `Documentation/ABI/testing/sysfs-kernel-sched`，作者同意，patch 4 的标题/changelog 按 Juri 意见改为 `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`。
- sched-20261212（今天）：**v6 发出（7 补丁）**，基于 `tip/sched/core af472be82873`，相对 v4/v5 的改动：更新了 v5→v6 changelog（DL 准入 sysfs 参数从 u64 改 int、`sched_dl_try_boundary()` 用指针区分「更新」与「省略」、`!CONFIG_SYSFS` 时跳过 sysfs init、每 rq 的 kobject 随 rq 静态分配增加 64 字节、proc 解析改用临时 `ctl_table`、fair server sysfs 64 位无锁读在作者看来可接受但可在 32 位加 seqcount、文档再更新）；系列最终包含 7 个补丁：1 `Mark RT_GROUP_SCHED broken`、2 `Move DL's admission control to sysfs`、3 `Add sysfs files for the per-CPU fair_server knobs`、4 `Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`、5 `Documentation/sched: Drop the section enumeration in sched-deadline`、6 `Documentation/sched: Add fairserver to sched-deadline`、7 `Documentation/ABI: Add sysfs-kernel-sched`（10 文件 +608/−260）。本日缓存无人类维护者新回复（仅作者 7 封补丁邮件）。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-021-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261216-021</a>（今天）：Peter Zijlstra 对 v6 接口设计给出整体方向：当前 per-CPU 控制都在 debugfs，而这是全局控制 + 即将出现的 cgroup 单文件控制（可写 granular/per-CPU 或 global），建议 RT/fair/ext 的 dl_server 控制统一格式，并把 procfs→sysfs 这类破坏性迁移提前对齐；他质疑全局 setting 是否只剩「禁用 bandwidth control」的意义，理想情况是去掉该全局 knob、把它限定在 server 内；等所有组件到位后再统一设计完整接口并移除冗余设置。Juri Lelli 同步回复，表示已在 HCBS（rt-on-deadline-server）线程总结包括 dl-server 全局控制在内的接口讨论并附链接。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a> … <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>）自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已经不再真正关闭 RT throttling——该机制早被 fair_server（一个 per-CPU SCHED_DEADLINE server）接管，而 fair_server 却只能经 debugfs 配置。这一点几乎没有文档记录，只在 `Documentation/scheduler/sched-rt-group.rst` 里以「你得先知道要找什么」的方式带过；更糟的是全局 DL 资源控制（SCHED_DEADLINE 的准入控制）仍与 RT 共用同一个 proc 文件，而当 `CONFIG_RT_GROUP_SCHED` 启用时这个 proc 文件会被卡死无法修改，导致 DL 准入控制实际上只能靠写 `-1` 禁用。CONFIG_RT_GROUP_SCHED 本身在 cgroup v2 下无法给任务组分配 runtime（根组已占满全部 runtime），所有主流发行版（Debian/openSUSE/Fedora/Arch）都已默认禁用；作者认为它「烂到无法修复」，正等待 HCBS（Hierarchical constant bandwidth server）这类后继方案取代它。v6 继续 u64/int 参数、sysfs 初始化、kobject 内存、proc/sysfs 兼容语义等细节的收敛。

### 2026-12-16 更新
v6 的 sysfs/procfs/global/per-CPU 接口设计尚未收口；Peter 从整体 sched server controls 角度要求统一接口与迁移策略，Juri 则在 HCBS 线程汇总相关讨论。

## 技术方案
v6 七补丁：

1. `sched: Mark RT_GROUP_SCHED broken`：`init/Kconfig` 改为 `depends on CGROUP_SCHED && BROKEN`，默认 n；把仅 RT_GROUP_SCHED 使用的 `RT_RUNTIME_SHARE` 收进 `#ifdef CONFIG_RT_GROUP_SCHED`，删除 `rt.c` 中未使用的 `sched_rt_period_rt_rq()`，把 `struct rt_bandwidth`、`init_tg_rt_entry()`、`init_rt_bandwidth()`、`sched_rt_bandwidth_account()`、`rt_bandwidth_enabled()` 等收进 IFDEF；更新 `sched-rt-group.rst` 声明文档只适用于 RT group scheduling、指向 `sched-deadline.rst` 的 fair_server，并把默认值文档改为 `sched_rt_runtime_us` 1000000（runtime 1s / period 1s，留给 SCHED_OTHER 0s）。
2. `sched: Move DL's admission control to sysfs`：新增 `sysfs_dl_period = 1000000`、`sysfs_dl_runtime = 1000000`；`global_rt_period()/global_rt_runtime()` 在 deadline 代码中替换为 `global_dl_period()/global_dl_runtime()`；`sched_dl_global_validate(runtime, period)` 改为显式参数，`init_dl_bw()`/`init_dl_rq_bw_ratio()`/`sched_dl_do_global()` 等改用 `sysfs_dl_*`；新增 `/sys/kernel/sched/dl_runtime_us`、`dl_period_us`（`sched_attr_*` 读写、`sched_dl_try_boundary()` 用指针参数区分更新/省略），保留 procfs 兼容并镜像（proc 写直接更新 sysfs 值，反向不镜像），`sysctl_sched_rt_runtime` 仍保留供 RCU-torture 使用，但 cgroup 代码改用 `sysfs_dl.*`；把 DL 逻辑从 `sched_rt_handler()` 移出（`sched_domains_mutex`/`rebuild_sched_domains()` 不再被 DL 路径调用）；`Documentation/arch/arm64/asymmetric-32bit.rst` 与 `sched-deadline.rst` 更新到 `/sys/kernel/sched/dl_runtime_us`（值以 us 计，cover 明说「This keeps the _us semantic that we used to have /proc. It _could_ be changed to ns instead」）。
3. `sched: Add sysfs files for the per-CPU fair_server knobs`：给 `struct rq` 加 kobject，暴露 `/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}_ns`（目录名用 `cpu` 而非 `rq`，单位 ns）；把 debugfs 的 set 逻辑抽为 `__sched_server_write_common()` 共用（检查 `runtime > period`、period 上下限 `dl_server_period_min ~100us` / `dl_server_period_max ~4s`、offline rq 写入返回 -EINVAL 等）；`dl_server_apply_params()` 改为 static 供内部使用；`debug.c` 删减对应 debugfs 逻辑（保留后续移除/符号链接空间）。
4. `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`：`sysctl_sched_rt_{period,runtime}` 声明收进 `CONFIG_RT_GROUP_SCHED`；在 `!RT_GROUP_SCHED` 下写入 proc 旋钮仅镜像到 DL sysfs 并首次 `pr_warn_once()` 提示「DL admission control 已迁 /sys/kernel/sched/dl_*；RT throttling 已由 fair_server 接管、请用 /sys/kernel/sched/cpuX/fair_server_*」；LTP `proc_sched_rt01` 依赖的文件仍在。
5. `Documentation/sched: Drop the section enumeration in sched-deadline`：删除手工章节编号与 TOC，改用 `:ref:` 标签引用。
6. `Documentation/sched: Add fairserver to sched-deadline`：新增「Fair server settings」小节——fair server 保证 SCHED_OTHER 不被 SCHED_FIFO/RR 饿死、替代 legacy RT throttling；通过 deadline server 提供一个 runtime budget，`fair_server_runtime_ns`/`fair_server_period_ns` 按 CPU 配置，runtime=0 关闭该 CPU 的 fair server；默认 runtime 50 ms、period 1000 ms（为 fair 类保留 5% CPU，RT 任务可用剩余 95%），reserved runtime 由该 CPU 的 fair 任务共享而非每任务保证 50 ms；更新 `Bandwidth management`/`Default behavior` 中 procfs→sysfs 与 fair server 描述。
7. `Documentation/ABI: Add sysfs-kernel-sched`：新增 `Documentation/ABI/testing/sysfs-kernel-sched`（43 行），描述新 sysfs 文件（`dl_*`、`cpuX/fair_server_*_ns` 的单位、默认值、上下限、0/-1 语义、admission failure `-EBUSY` 等）。

**v5→v6 变更摘要（cover）**：DL 准入参数从 u64 改 int（简化无锁读）；`sched_dl_try_boundary()` 改指针参数区分更新/省略；`!CONFIG_SYSFS` 跳过 sysfs init；kobject 不运行时分配且无 release 回调（作者认为 rq 永不释放、/sys 在 CPU shutdown 不需要 release，增加 64 字节/rq 可接受）；sashiko 提的 RT_GROUP 预算校验未做（RT_GROUP_SCHED 已标 broken）；proc 解析用临时 `ctl_table`；fair server sysfs 的两个 64 位变量无锁读写，作者认为值只由管理员写、风险小，若被重视可在 32 位加 seqcount；文档更新。**v4→v5**：重写旧 proc 接口 warning、proc 与 sysfs 值现在一致、移除章节号并改用 reference 宏、新增 `Documentation/ABI/testing/sysfs-kernel-sched`、rebase 到 tip/sched/core。

### 2026-12-16 更新
本日无新代码，方向性意见如下：
- per-CPU 控制目前在 debugfs，全局控制与未来 cgroup 单文件控制（可写 per-CPU 或 global）应统一风格，RT/fair/ext server 控制也应对齐；
- 若要进行 procfs→sysfs 等破坏性迁移，应让所有 server 控制一起调整；
- 重新评估全局 RT/DL 带宽控制的必要性，考虑只保留「在 server 内禁用带宽控制」之类能力，从而去掉全局 knob；
- 等全部组件就位后统一设计完整接口并去除冗余设置。
Juri 附上其在 HCBS 线程的接口总结（含 dl-server 全局控制）。

## 版本演进与当前进展
*current_version: v6（<20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>，2026-12-11）*。

- v2→v6 演进见前文（DL 准入迁 sysfs、per-CPU fair_server sysfs、rcutorture 迁移、文档与单位讨论等）。
- 2026-12-16（今天）：Peter Zijlstra 对接口整体设计提出统一/去全局 knob 意见；Juri Lelli 回复并链接其在 HCBS 线程的接口讨论总结。无 v7。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：认为 per-CPU 控制已统一在 debugfs、全局与未来 cgroup 控制是单文件（granular/per-CPU + global），建议不要零散做破坏性迁移（procfs→sysfs），而是把 RT/fair/ext server 控制统一格式、去掉冗余；重新考虑全局 bandwidth 开关是否还需存在，理想是限定到 server 内并完全去掉该 knob。
- **Juri Lelli**：回复提醒关注者，他已在 HCBS（rt-on-deadline-server）线程总结包括 dl-server 全局控制在内的接口讨论，并附链接。
- 无 NAK；焦点从具体单位/ABI 上升为全局接口统一与全局 knob 去留。

## 合入评估
*likelihood=medium*。v6 已有较完整实现与讨论，但 Peter 提出接口级重构方向（统一 server controls、重新审视全局 knob/迁移 procfs→sysfs），具体补丁形态可能需再调整。*blocking_issues*：① 接口形态未定——需统一 RT/DL/fair/ext server 控制格式并对齐 procfs→sysfs 迁移；② 全局 RT/DL 带宽控制是否保留/移除未决；③ 需等待 HCBS 线程与完整接口设计收口，且缺 Juri/Peter/Ingo 对 v6 具体补丁的逐项 review。*next_action*：作者结合 Peter 与 HCBS 讨论确定统一接口，再重做/发 v7 并由 tip/sched 收取。

## 效果评估
本日无新性能数据；此前 v6 的接口行为/测试（proc 兼容、sysfs per-CPU fair_server、LTP 等）仍待维护者 review 验证，无量化 benchmark。

## 我可以参与的点
- **discussion**：就统一 RT/DL/fair/ext server 控制接口、单位（_ns vs _us）与全局 knob 去留提供发行版/用户侧反馈。
- **review**：核对 procfs→sysfs 迁移的兼容性与新统一接口的 ABI 文档/实现一致性。
- **testing**：在 v7 出来后验证 fair_server sysfs 与 proc 兼容读写、offline/runtime>period/0/-1、LTP proc_sched_rt01，以及 cgroup/server 组合场景。

## 参考链接
- Peter Zijlstra 今日回复: https://lore.kernel.org/all/20261216075633.GE2160990@noisy.programming.kicks-ass.net/
- Juri Lelli 今日回复: https://lore.kernel.org/all/ayJiaah7DHdkGxK4@jlelli-thinkpadt14gen4.remote.csb/
- Juri 在 HCBS 线程的接口总结: https://lore.kernel.org/lkml/ayJgEA5IxvxB0KM5@jlelli-thinkpadt14gen4.remote.csb/
- v6 系列 cover: https://lore.kernel.org/all/20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de/
