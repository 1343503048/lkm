---
id: sched-20261214-017
date: '2026-12-14'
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
- Juri Lelli
- Paul E. McKenney
- Randy Dunlap
current_version: v6
patch_series:
- version: v4
  msgid: <20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 6 补丁收敛：删 rcutorture、proc 旋钮镜像 sysfs + 写时警告、文档拆两补丁；Juri 要求 ns 单位/_ns 后缀与
    ABI 文档
  review_outcome: Juri 评审 patch 2/3/4 提 sysfs 同步/单位/ABI 问题；作者接受并调整 patch 4 标题
- version: v6
  msgid: <20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>
  date: '2026-12-12'
  summary: 7 补丁：RT_GROUP_SCHED broken、DL 准入 sysfs(_us)、fair_server per-CPU sysfs(_ns)、proc
    警告、文档/ABI 更新
  review_outcome: 12-14 Juri 评审 patch 6 文档（改写难解析句、补充 fair server deferred 模式说明），Sebastian
    回复已更新
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Juri 对 patch 2/3 sysfs 单位统一（ns）与 proc/sysfs 语义的最终确认
  - 系列整体缺少正式 Ack/Reviewed-by
  - RT_GROUP_SCHED BROKEN 的跨维护者确认
  - 需重发包含今天文档修改的新版本
  next_action: Sebastian 纳入 patch 6 文档修改并重发（v7），确认 DL 全局旋钮是否改 ns；Juri/Peter/Ingo 完成
    review 后收取
contribution_opportunities:
- kind: testing
  description: 在 RT_GROUP_SCHED y/n、CONFIG_SYSFS y/n 组合下实测 dl_*/ fair_server_* sysfs
    读写、错误码、proc 镜像、pr_warn_once 与 LTP proc_sched_rt01
- kind: review
  description: 核对 DL 全局旋钮 us→ns 兼容性与 procfs/sysfs 镜像语义是否满足 Juri 要求
- kind: review
  description: 审 patch 6 更新后 deferred 模式文档与 dl_server 代码行为是否一致
- kind: discussion
  description: 推动 Peter/Ingo 对 RT_GROUP_SCHED BROKEN 与系列收取表态
generated_at: '2026-12-14T23:59:00+08:00'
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
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>：**v6 发出（7 补丁）**，基于 `tip/sched/core af472be82873`；相对 v4/v5 更新 v5→v6 changelog（DL 准入 sysfs 参数 u64→int、`sched_dl_try_boundary()` 指针参数区分更新/省略、`!CONFIG_SYSFS` 跳过 sysfs init、per-rq kobject 静态分配增加 64 字节、proc 解析用临时 `ctl_table`、fair server sysfs 64 位无锁读可接受但 32 位可加 seqcount、文档再更新）；7 补丁为 1 `Mark RT_GROUP_SCHED broken`、2 `Move DL's admission control to sysfs`、3 `Add sysfs files for the per-CPU fair_server knobs`、4 `Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`、5 `Documentation/sched: Drop the section enumeration in sched-deadline`、6 `Documentation/sched: Add fairserver to sched-deadline`、7 `Documentation/ABI: Add sysfs-kernel-sched`（10 文件 +608/−260）；当日无人类维护者回复。
- sched-20261214（今天）：**Juri Lelli 评审 v6 patch 6/7 的文档改动，Sebastian 当场采纳**——① Juri 指出 `sched-deadline.rst` 中某句「a bit hard to parse」，建议改写为「(while -rt tasks don't: they are throttled by RT group scheduling, if enabled, or by the fair server, see below)」；② 建议补充 fair server **deferred 模式**的说明：fair-class 任务自己运行的时间（及 idle 时间）计入其 runtime，只有当 fair 类任务被饿得足够久、剩余 runtime 勉强够用到 period 结束前时 server 才运行；在此之前以及没有 fair 类任务可运行时，RT 任务不受 throttle，若无其它需要可独占整个 CPU（强调这是与旧 RT throttling 的关键区别）。Sebastian 回复「updated.」与「Sure, added.」，表示两处都已修改；本日无新版本邮件、无其它维护者 review。

## 背景与问题

自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已经不再真正关闭 RT throttling——该机制早被 fair_server（一个 per-CPU SCHED_DEADLINE server）接管，而 fair_server 却只能经 debugfs 配置。这一点几乎没有文档记录，只在 `Documentation/scheduler/sched-rt-group.rst` 里以「你得先知道要找什么」的方式带过；更糟的是全局 DL 资源控制（SCHED_DEADLINE 的准入控制）仍与 RT 共用同一个 proc 文件，而当 `CONFIG_RT_GROUP_SCHED` 启用时这个 proc 文件会被卡死无法修改，导致 DL 准入控制实际上只能靠写 `-1` 禁用。CONFIG_RT_GROUP_SCHED 本身在 cgroup v2 下无法给任务组分配 runtime（根组已占满全部 runtime），所有主流发行版（Debian/openSUSE/Fedora/Arch）都已默认禁用；作者认为它「烂到无法修复」，正等待 HCBS（Hierarchical constant bandwidth server）这类后继方案取代它。v6 继续 u64/int 参数、sysfs 初始化、kobject 内存、proc/sysfs 兼容语义等细节的收敛。

今天的问题集中在 patch 6 的文档可读性：原 `sched-deadline.rst` 新加段落中有一句解释 RT 任务与 fair server 关系的句子被 Juri 认为难以解析，且缺少对「fair server 是 deferred 模式」的直观说明——这正是新 fair server 与旧 RT throttling 的核心区别（旧 throttling 会在达到上限时直接 throttle RT；新 server 只在 fair 类任务长期得不到运行、剩余 runtime 不足以撑到 period 末尾时才运行，平时 RT 任务可以不受限地用满 CPU）。

## 技术方案

v6 七补丁：

1. `sched: Mark RT_GROUP_SCHED broken`：`init/Kconfig` 改为 `depends on CGROUP_SCHED && BROKEN`，默认 n；把仅 RT_GROUP_SCHED 使用的 `RT_RUNTIME_SHARE` 收进 `#ifdef CONFIG_RT_GROUP_SCHED`，删除 `rt.c` 中未使用的 `sched_rt_period_rt_rq()`，把 `struct rt_bandwidth`、`init_tg_rt_entry()`、`init_rt_bandwidth()`、`sched_rt_bandwidth_account()`、`rt_bandwidth_enabled()` 等收进 IFDEF；更新 `sched-rt-group.rst` 声明文档只适用于 RT group scheduling、指向 `sched-deadline.rst` 的 fair_server，并把默认值文档改为 `sched_rt_runtime_us` 1000000（runtime 1s / period 1s，留给 SCHED_OTHER 0s）。
2. `sched: Move DL's admission control to sysfs`：新增 `sysfs_dl_period = 1000000`、`sysfs_dl_runtime = 1000000`；`global_rt_period()/global_rt_runtime()` 在 deadline 代码中替换为 `global_dl_period()/global_dl_runtime()`；`sched_dl_global_validate(runtime, period)` 改为显式参数，`init_dl_bw()`/`init_dl_rq_bw_ratio()`/`sched_dl_do_global()` 等改用 `sysfs_dl_*`；新增 `/sys/kernel/sched/dl_runtime_us`、`dl_period_us`（`sched_attr_*` 读写、`sched_dl_try_boundary()` 用指针参数区分更新/省略），保留 procfs 兼容并镜像（proc 写直接更新 sysfs 值，反向不镜像），`sysctl_sched_rt_runtime` 仍保留供 RCU-torture 使用，但 cgroup 代码改用 `sysfs_dl.*`；把 DL 逻辑从 `sched_rt_handler()` 移出（`sched_domains_mutex`/`rebuild_sched_domains()` 不再被 DL 路径调用）；`Documentation/arch/arm64/asymmetric-32bit.rst` 与 `sched-deadline.rst` 更新到 `/sys/kernel/sched/dl_runtime_us`（值以 us 计）。
3. `sched: Add sysfs files for the per-CPU fair_server knobs`：给 `struct rq` 加 kobject，暴露 `/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}_ns`（目录名用 `cpu` 而非 `rq`，单位 ns）；把 debugfs 的 set 逻辑抽为 `__sched_server_write_common()` 共用（检查 `runtime > period`、period 上下限 `dl_server_period_min ~100us` / `dl_server_period_max ~4s`、offline rq 写入返回 -EINVAL 等）；`dl_server_apply_params()` 改为 static 供内部使用；`debug.c` 删减对应 debugfs 逻辑（保留后续移除/符号链接空间）。
4. `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`：`sysctl_sched_rt_{period,runtime}` 声明收进 `CONFIG_RT_GROUP_SCHED`；在 `!RT_GROUP_SCHED` 下写入 proc 旋钮仅镜像到 DL sysfs 并首次 `pr_warn_once()` 提示「DL admission control 已迁 /sys/kernel/sched/dl_*；RT throttling 已由 fair_server 接管、请用 /sys/kernel/sched/cpuX/fair_server_*」；LTP `proc_sched_rt01` 依赖的文件仍在。
5. `Documentation/sched: Drop the section enumeration in sched-deadline`：删除手工章节编号与 TOC，改用 `:ref:` 标签引用。
6. `Documentation/sched: Add fairserver to sched-deadline`：新增「Fair server settings」小节——fair server 保证 SCHED_OTHER 不被 SCHED_FIFO/RR 饿死、替代 legacy RT throttling；通过 deadline server 提供一个 runtime budget，`fair_server_runtime_ns`/`fair_server_period_ns` 按 CPU 配置，runtime=0 关闭该 CPU 的 fair server；默认 runtime 50 ms、period 1000 ms（为 fair 类保留 5% CPU，RT 任务可用剩余 95%），reserved runtime 由该 CPU 的 fair 任务共享而非每任务保证 50 ms；更新 `Bandwidth management`/`Default behavior` 中 procfs→sysfs 与 fair server 描述。**今天 Juri 提出、Sebastian 已采纳的两处修改**：把难解析的句子改写为「(while -rt tasks don't: they are throttled by RT group scheduling, if enabled, or by the fair server, see below)」；补充 deferred 模式说明——「The fair server runs in deferred mode: time that fair-class tasks get on their own (and idle time) is counted against its runtime, and the server only runs when fair-class tasks have been starved long enough that the remaining runtime barely fits before the end of the period. Until then, and whenever no fair-class task is runnable, real-time tasks run unthrottled; they can use the whole CPU if nothing else needs it.」
7. `Documentation/ABI: Add sysfs-kernel-sched`：新增 `Documentation/ABI/testing/sysfs-kernel-sched`（43 行），描述新 sysfs 文件（`dl_*`、`cpuX/fair_server_*_ns` 的单位、默认值、上下限、0/-1 语义、admission failure `-EBUSY` 等）。

**v5→v6 变更摘要（cover）**：DL 准入参数从 u64 改 int（简化无锁读）；`sched_dl_try_boundary()` 改指针参数区分更新/省略；`!CONFIG_SYSFS` 跳过 sysfs init；kobject 不运行时分配且无 release 回调（作者认为 rq 永不释放、/sys 在 CPU shutdown 不需要 release，增加 64 字节/rq 可接受）；sashiko 提的 RT_GROUP 预算校验未做（RT_GROUP_SCHED 已标 broken）；proc 解析用临时 `ctl_table`；fair server sysfs 的两个 64 位变量无锁读写，作者认为值只由管理员写、风险小，若被重视可在 32 位加 seqcount；文档更新。**v4→v5**：重写旧 proc 接口 warning、proc 与 sysfs 值现在一致、移除章节号并改用 reference 宏、新增 `Documentation/ABI/testing/sysfs-kernel-sched`、rebase 到 tip/sched/core。

## 版本演进与当前进展

*current_version: v6（2026-12-12，`<20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>`，7 补丁）*。

- RFC（2026-10-23）→ v1（2026-11-05，Peter/Tejun 要求先标记 RT_GROUP_SCHED broken）→ v2（2026-11-10，`<20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>`）→ v3（2026-11-13，`<20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>`，8 补丁）→ v4（2026-11-23，`<20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>`，6 补丁）→ v5（2026-12-09，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`）→ v6（2026-12-12，7 补丁，`<20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>`）。
- 2026-12-12：v6 发出，7 个补丁全部在当日缓存中；无人类维护者回复（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>）。
- **2026-12-14（今天）**：Juri Lelli 回复 v6 patch 6/7（`<20261211-sched_dl-v6-6-0ccc98cd8c98@linutronix.de>`），给出两处文档措辞/内容建议；Sebastian 依次回复「updated.」与「Sure, added.」，表示已修改；无新版本邮件。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：今天评审 patch 6 文档——① 指出原句难解析，建议改为「(while -rt tasks don't: they are throttled by RT group scheduling, if enabled, or by the fair server, see below)」；② 建议补写 fair server deferred 模式（fair 类任务自己运行的时间与 idle 时间计入其 runtime，只有 fair 类任务 starving 到剩余 runtime 勉强够撑到 period 结束前 server 才运行；之前与无 fair 任务可运行时 RT 任务不受 throttle，可独占 CPU）——这正是相对旧 RT throttling 的优点。作者已接受并更新。此前（v4 阶段）Juri 还对 patch 2 的 sysfs/procfs 同步语义要求统一 ns 单位与 `_ns` 后缀、补 ABI 文档（v6 做了 ABI 文档，但 DL 全局旋钮仍为 `dl_*_us`，与 Juri「I'd lean towards ns everywhere」未完全一致）。
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：今天回复「updated.」「Sure, added.」，确认已按 Juri 意见改动 patch 6 文档；另此前说明 fair server sysfs 64 位无锁读可接受、32 位可加 seqcount。
- **Paul E. McKenney（rcutorture 维护者）**：v2 时认可方向但指出 divide-by-zero；v3/v4 后 rcutorture 改动已移出系列；今日无新发言。
- **Randy Dunlap（文档 reviewer）**：v2 对 1/7 给 LGTM 并提文档 nit；今日无新发言。
- 无 NAK；未决焦点：① patch 2/3 的 sysfs 单位（DL 用 `_us` vs Juri 倾向全 ns）与 procfs/sysfs 镜像语义是否最终获 Juri 认可；② 系列整体（7 补丁）尚未见 Juri/Peter/Ingo 的正式 Ack；③ RT_GROUP_SCHED 标记 BROKEN 的 Kconfig/维护者确认。

## 合入评估

*likelihood=medium*。系列自 10 月以来迭代到 v6（7 补丁），历史分歧（rcutorture、LTP proc 兼容、sysfs 单位/_ns 后缀、ABI 文档、章节编号）已逐一收敛，作者在 12-12 给出 v5→v6 的详细变更并覆盖了多处细节；今天 Juri 主动评审 patch 6 文档并给出具体措辞/deferred 模式说明，作者当场采纳，说明维护者已进入细节评审阶段，方向认可；但系列整体 7 补丁尚未见明确 Ack/收取，patch 2 的 `dl_*_us` 与 Juri「ns everywhere」偏好仍有差距，RT_GROUP_SCHED→BROKEN 可能需更多维护者确认。*blocking_issues*：① Juri 对 patch 2/3 sysfs 单位统一（ns）与 proc/sysfs 语义的最终确认；② 系列整体缺少正式 Ack/Reviewed-by；③ RT_GROUP_SCHED BROKEN 的跨维护者确认；④ 需重发包含今天文档修改的新版本（v7）。*next_action*：Sebastian 将今天 Juri 对 patch 6 的修改纳入并重发（预计 v7），同时处理 sysfs 单位（是否把 DL 全局旋钮也改 ns）；Juri/Peter/Ingo 完成剩余补丁 review 后收取。

## 效果评估

今日无性能数据；邮件讨论均为文档措辞与 deferred 模式行为说明。系列此前按 CPU 暴露 fair_server 参数（默认 runtime 50 ms / period 1000 ms，fair 类 5% CPU 预算、RT 可用剩余 95%），无 benchmark 数字。作者此前对无锁 64 位 sysfs 读的评估为「admin 写入、风险小」，属主观判断，未见数据。

## 我可以参与的点

- **testing**：在启用 `CONFIG_RT_GROUP_SCHED=y` 与 `=n`、`CONFIG_SYSFS=y/n` 组合下实测 `/sys/kernel/sched/dl_{runtime,period}_us`、`/sys/kernel/sched/cpuX/fair_server_{runtime,period}_ns` 读写、越界/offline rq 错误码、proc 镜像与 `pr_warn_once()`，并运行 LTP `proc_sched_rt01` 验证兼容。
- **review**：核对 patch 2 中 DL 全局旋钮单位从 us 改为 ns 的兼容性（是否需保留 `_us` 别名、ABI 文档更新），以及 procfs/sysfs 双向/单向镜像语义是否满足 Juri 此前要求。
- **review**：审 patch 6 更新后的 deferred 模式文档与实际 `dl_server` 代码行为（zero-laxity timer 触发条件、runtime/idle 时间计入、fair 类 starving 判定、无 fair 任务时可运行 RT 独占 CPU）是否一致。
- **discussion**：在列表呼应 Juri 对 fair server deferred 模式的说明，并推动 Peter/Ingo 对 RT_GROUP_SCHED 标记 BROKEN 与系列收取表态。

## 参考链接

- Juri Lelli 对 patch 6 文档的评审（今天）: https://lore.kernel.org/all/ayAKO81EMctajjE9@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 回复「updated./Sure, added.」（今天）: https://lore.kernel.org/all/20261214154839.mnoT7jgQ@linutronix.de/
- v6 cover: https://lore.kernel.org/all/20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de/
- v6 patch 6/7（被回复）: https://lore.kernel.org/all/20261211-sched_dl-v6-6-0ccc98cd8c98@linutronix.de/
- v5 cover: https://lore.kernel.org/all/20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de/
- tip-bot commit / stable backport: 未获取到
