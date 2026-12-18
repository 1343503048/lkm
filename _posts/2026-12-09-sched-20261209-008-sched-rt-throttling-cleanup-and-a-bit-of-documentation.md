---
id: sched-20261209-008
date: '2026-12-09'
subject: 'sched: RT throttling cleanup and a bit of documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>
lore_url: https://lore.kernel.org/all/20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
- Paul E. McKenney
- Randy Dunlap
current_version: v5
patch_series:
- version: v1
  msgid: <20261105164724.yxONBd03@linutronix.de>
  date: '2026-11-05'
  summary: RFC 后首版，按 Peter/Tejun 要求先标记 CONFIG_RT_GROUP_SCHED broken
  review_outcome: Tejun/Peter 要求先标记 broken；其余补丁随后排队
- version: v2
  msgid: <20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>
  date: '2026-11-10'
  summary: 七补丁：Mark broken、DL 准入迁 sysfs、per-CPU fair_server sysfs、rcutorture 迁移、文档
  review_outcome: Paul 认可但报 divide-by-zero；Randy 文档 nit；Juri 追问与 Mathieu 系列重叠
- version: v3
  msgid: <20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>
  date: '2026-11-13'
  summary: 八补丁：新增 rcutorture 关闭 fair_server 与 fairserver 文档
  review_outcome: Juri 评审 1/8 认为 Mathieu 途径更安全，作者 drop；LTP 因删除 sysctl 失败，Juri 提出保留+告警折中
- version: v4
  msgid: <20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 六补丁：删 rcutorture 改动、保留 proc 旋钮并镜像/警告、文档拆两补丁；11-24 按 Juri 意见修 patch 4/6
    标题/changelog
  review_outcome: 'sashiko 指出 doc broken refs，作者补 :ref: diff；Juri 指 patch 4/6 文案问题并给
    warning 文案；暂无人类维护者新 review'
- version: v5
  msgid: <20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>
  date: '2026-12-09'
  summary: 七补丁：proc 与 sysfs 值一致、重写 !RT_GROUP_SCHED warning、文档去编号改 :ref:、新增 sysfs-kernel-sched
    ABI、rebase 到 tip/sched/core
  review_outcome: 今日发出，暂无 review 回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 等待 Peter/Ingo/Juri 对 v5 的 review 与收取表态
  - LTP proc_sched_rt01 需按保留/镜像/警告新语义复验
  - sysfs ABI 命名与 _us/_ns 单位需维护者确认
  next_action: 维护者 review v5 与 ABI 文档，作者按意见微调后由 tip/sched 收取
contribution_opportunities:
- kind: testing
  description: 在 !CONFIG_RT_GROUP_SCHED 下跑 LTP proc_sched_rt01，验证 proc/sysfs 值双向一致与首次警告文案
- kind: review
  description: '审阅 /sys/kernel/sched/dl_*_us 与 cpuX/fair_server_*_ns ABI 命名/单位/校验及文档
    :ref: 覆盖'
- kind: discussion
  description: 就 proc 兼容旋钮长期去留、_us vs ns 单位与 rcutorture 重做衔接提供反馈
generated_at: '2026-12-09T23:59:00+08:00'
source_email_count: 8
related_articles:
- sched-20261111-001
- sched-20261112-010
- sched-20261113-010
- sched-20261119-005
- sched-20261120-018
- sched-20261123-004
- sched-20261124-015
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

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a>：Sebastian Andrzej Siewior（PREEMPT_RT 维护者）发 v2 七补丁系列，梳理 RT throttling 历史包袱：把 CONFIG_RT_GROUP_SCHED 标记为 broken（作者想直接删除但未被允许）、把 SCHED_DEADLINE 准入控制从 `sched_rt_{period,runtime}_us` 解耦并迁到 `/sys/kernel/sched/dl_{period,runtime}_us`、把 rcutorture 从 procfs 接口迁移走、新增 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}` 的 per-CPU sysfs 接口，并顺带更新文档。Paul E. McKenney 回复「Nice」但指出系列仍带此前已报告的 divide-by-zero 问题，Randy Dunlap 提文档措辞 nit，作者当场修正。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a>：Juri Lelli 追问该系列是否与 Mathieu Desnoyers 的 dl_server 修复重叠；Sebastian 解释 rcutorture dl_server 处理；Randy Dunlap 对 1/7 给 LGTM。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>：**v3 发出，扩到八补丁**（新增 rcutorture 关闭 fair_server 与 fairserver 文档）；**Juri Lelli 评审 1/8，认为 Mathieu 的途径更安全并解释理由，Sebastian 决定 drop 该 bit**。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a>：v3 的 patch 6/8 在 `!RT_GROUP_SCHED` 下删除 `sched_rt_period_us`/`sched_rt_runtime_us` 两个 sysctl，Intel 0day 报 LTP `ltp.proc_sched_rt01.fail`；Sebastian 称删除是有意为之、倾向让测试适配。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>：Juri Lelli 提出「保留文件、改为只作用于 DEADLINE admission control、写时 `pr_warn_once` 提示」的折中；Sebastian 接受并承诺 respin。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a>：**v4 发出，收敛为 6 补丁**——删去 rcutorture 改动、保留 proc/sysctl 旋钮并镜像到 sysfs、写时警告、文档拆两补丁；sashiko 指出 patch 5/6 文档交叉引用失效，作者当日给出 `:ref:` 修正 diff。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>：v4 patch 4/6 按折中方案落地，作者先发旧标题/changelog 被 Juri 指出仍描述「删除接口」且「mirrored」不友好，随后给出更新提交信息：标题改为 `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`，把 `sysctl_sched_rt_{period|runtime}` 声明移入 `RT_GROUP_SCHED` 条件内；Juri 还给出建议 warning 文案。
- sched-20261209（今天）：**v5 发出（7 补丁，含完整 cover 与 1/7–7/7）**——相对 v4：重写旧 proc 接口仍被使用时的 warning 文案；**proc 与 sysfs 的值现在保持一致**；删除文档章节编号并用 `:ref:` 类引用宏替换；新增 `Documentation/ABI/testing/sysfs-kernel-sched`；rebase 到 `tip/sched/core`（`af472be82873`）。系列结构：① `sched: Mark RT_GROUP_SCHED broken`；② `sched: Move DL's admission control to sysfs`（`/sys/kernel/sched/dl_period_us`、`dl_runtime_us`，保留 `_us` 语义，proc 与 sysfs 双向镜像，`!RT_GROUP_SCHED` 写 proc 会警告）；③ `sched: Add sysfs files for the per-CPU fair_server knobs`（`/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns`）；④ `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`；⑤ `Documentation/sched: Drop the section enumeration in sched-deadline`；⑥ `Documentation/sched: Add fairserver to sched-deadline`；⑦ `Documentation/ABI: Add sysfs-kernel-sched`。rcutorture 不再改动（Joel Fernandes 在独立重做，sysctl 变量不再删除）。今日缓存暂无新的人类 review。

## 背景与问题

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a> / <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a> / <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>：自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已不再真正关闭 RT throttling——该机制早被 fair_server（SCHED_DEADLINE server）接管，而 fair_server 只能经 debugfs 配置，几乎无文档，只在 `Documentation/scheduler/sched-rt-group.rst` 里以「你得先知道要找什么」的方式带过；更糟的是全局 DL 资源控制（SCHED_DEADLINE 准入控制）仍与 RT 共用同一个 proc 文件，`CONFIG_RT_GROUP_SCHED` 启用时该文件会被卡死无法修改。`CONFIG_RT_GROUP_SCHED` 在 cgroup v2 下无法给任务组分配 runtime，Debian/OpenSUSE/Fedora/Arch 等主流发行版都已默认禁用，作者认为它「烂到无法修复」，等待 HCBS（hierarchical constant bandwidth server）这类后继方案取代。讨论焦点还涉及 rcutorture 与 `sched_init_dl_servers()` 的交互（Paul 报告的 divide-by-zero、Mathieu 的 dl_server 修复）以及 Juri 对 1/8 的反对。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>：v3 在 `!RT_GROUP_SCHED` 下删除两个 sysctl，导致 LTP `proc_sched_rt01` 因文件不存在失败；Juri 指出「用户失去的是还在工作的旋钮」（5/8 已把 RT 限流挪到 sysfs），提出保留文件 + 仅作用于 DEADLINE admission control + `pr_warn_once` 的折中，Sebastian 接受。v4 按此保留 proc 旋钮、把更新单向镜像到 sysfs 并在 `!RT_GROUP_SCHED` 写时警告；sashiko 指出文档去编号后交叉引用失效，作者给出 `:ref:` 修正；Juri 又指出 v4 patch 4/6 标题/changelog 仍说删除、`mirrored` 对未跟线程用户不友好，作者更新了提交信息与 warning 方向。
- sched-20261209（今天）：v5 针对上述接口语义统一问题进一步收敛——**proc 与 sysfs 的值必须一致**（此前仅单向镜像导致两接口显示不同），旧 proc 写入的 warning 重写，文档编号与交叉引用正式改为 `:ref:` 宏，并补齐 `/sys/kernel/sched/*` 的 ABI 文档；同时跟进 rcutorture 不再需要由本系列处理（Joel Fernandes 重做后不再依赖禁用 RT throttling/fair_server），以及 rebase 到最新 `tip/sched/core`。

## 技术方案

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a> / <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a> / <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>：v2/v3 七/八补丁思路：① `sched: Mark RT_GROUP_SCHED broken`（`depends on CGROUP_SCHED && BROKEN`，仅 RT_GROUP_SCHED 使用的代码含 `RT_RUNTIME_SHARE` 收进 IFDEF，文档措辞更新）；② `sched: Move DL's admission control to sysfs`（`global_rt_period()/global_rt_runtime()` 替换为 `sysfs_dl_period/sysfs_dl_runtime`，暴露 `/sys/kernel/sched/dl_runtime_us`、`dl_period_us`，从 `sched_rt_handler()` 移出 DL 逻辑）；③ `sched: Add sysfs files for the per-CPU fair_server knobs`（每个 rq 加 kobject，暴露 `/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}`，复用 debugfs set 逻辑）；④ `sched: Limit sysctl sched_rt_{period|runtime}_us to RT_GROUP_SCHED`；⑤ 文档补丁。v3 曾新增 1/8 `Reject debugfs dl_server writes for not-active CPUs`，被 Juri 以 Mathieu 方案更安全为由挑战后 drop。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a> / <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>：v4 六补丁收敛为：1/6 Mark RT_GROUP_SCHED broken；2/6 Move DL's admission control to sysfs；3/6 Add per-CPU fair_server sysfs（`/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}`，复用 `__sched_server_write_common()` 校验 runtime≤period、period 上下限、CPU online 等）；4/6 `Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`（把 `sysctl_sched_rt_period/runtime` 收进 `#ifdef CONFIG_RT_GROUP_SCHED`；`!RT_GROUP_SCHED` 首次写入 `pr_warn_once()` 提示 DL admission control 已迁 sysfs 且本次更新会镜像，RT throttling 控制已移到 fair_server、不会镜像）；5/6 Drop section enumeration（去除手工 TOC/编号，改用 `:ref:`；作者补上 `Scheduling algorithm`、`Bandwidth management`、`Scheduling Real-Time Tasks` 等标签）；6/6 Add fairserver to sched-deadline（新增 Fair server settings 小节，`fair_server_runtime=0` 关闭该 CPU 的 fair server，注明 `Assisted-by: LLM`）。v4 删除 DL admission 更新中的 `cpu_active()` 校验（Mathieu 正在处理），并完全移除 rcutorture 改动（Joel 重做）。
- sched-20261209（今天）：**v5 七补丁**（10 文件 +594/-252，base-commit `af472be82873f9e0f184a44ec22aabb3a88c9577`）：

1. `sched: Mark RT_GROUP_SCHED broken`：`depends on CGROUP_SCHED && BROKEN`，仅 RT_GROUP_SCHED 使用的代码（含 `RT_RUNTIME_SHARE`）收入 IFDEF；文档说明该选项已无法修复，可用 `rt_group_sched=` 启动参数禁用，建议发行版保持关闭；提到 HCBS 作为后继分组方案方向。
2. `sched: Move DL's admission control to sysfs`：DL 全局准入控制的 period/runtime 迁到 `/sys/kernel/sched/dl_period_us`、`dl_runtime_us`，保留原有 `_us` 语义（cover 注明可改 ns 但暂保留）；proc 与 sysfs 的更新现在双向镜像、两处值保持一致；`!CONFIG_RT_GROUP_SCHED` 下写旧 proc 会产生 warning。
3. `sched: Add sysfs files for the per-CPU fair_server knobs`：在 `/sys/kernel/sched/cpuX` 下暴露 `fair_server_{period|runtime}_ns`（ns 单位）；cover 说明若进展顺利 debugfs 接口可移除，ext server 也可未来迁移。
4. `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`：重写 `!RT_GROUP_SCHED` 下旧 proc 写入的 warning 文案，引导用户迁移到 sysfs；`sysctl_sched_rt_{period|runtime}` 仅在 RT_GROUP_SCHED 下参与 RT group throttling。
5. `Documentation/sched: Drop the section enumeration in sched-deadline`：删除手工章节编号与 TOC，交叉引用全部改为 reference macros（`:ref:`）。
6. `Documentation/sched: Add fairserver to sched-deadline`：新增 fairserver 设置说明，解释 fair_server 如何防止 SCHED_OTHER 被 RT 饿死、替代 legacy RT throttling，值以 ns 计、可每 CPU 经 `/sys/kernel/sched/cpuX` 配置。
7. `Documentation/ABI: Add sysfs-kernel-sched`：新增 43 行 ABI 文档描述新增的 `/sys/kernel/sched/*` 接口。

  变化说明（v4→v5）：重写旧 proc 接口仍被使用时的 warning；proc 与 sysfs 值改为一致；章节编号移除并用 reference macros 替换交叉引用；新增 sysfs-kernel-sched ABI 文档；rebase 到 `tip/sched/core`。rcutorture 改动已彻底不在系列中（Joel Fernandes 独立重做，且 sysctl 变量不再删除）。

## 版本演进与当前进展

*current_version: v5（2026-12-09，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`，7 补丁）*。

- **RFC**（2026-10-23）→ **v1**（2026-11-05，Peter/Tejun 要求先标记 RT_GROUP_SCHED broken）→ **v2**（2026-11-10，7 补丁）→ **v3**（2026-11-13，8 补丁，Juri 挑战 1/8 后 drop）→ **v4**（2026-11-23，6 补丁；11-24 patch 4/6 标题/changelog 按 Juri 意见修正）→ **v5**（2026-12-09，今天，7 补丁：新增 ABI 补丁、proc/sysfs 值一致、warning 重写、文档 `:ref:`、rebase 到 tip/sched/core）。
- 今天完整 cover 与 1/7–7/7 均出现在缓存；本日暂无 review 或维护者回复。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：前序对 1/8 认为 Mathieu 的途径更安全（作者已 drop）；反对删除 `sched_rt_{period|runtime}_us`，提出「保留文件 + 仅 DL admission control + `pr_warn_once`」折中（v4 采纳）；11-24 指出 v4 patch 4/6 标题/changelog 仍描述删除且「mirrored」不友好，作者更新提交信息；Juri 还提供了建议的 warning 文案。v5 的 proc/sysfs 值一致与 warning 重写正是该方向的延续，但今日缓存无 Juri 对 v5 的新回复。
- **Paul E. McKenney（rcutorture 维护者）**：前序认可方向但指出 divide-by-zero；v4 起 rcutorture 改动全部移除，交由 Joel Fernandes 重做，v5 保持不触碰 rcutorture。
- **Randy Dunlap（文档维护者）**：前序给文档 nit/LGTM；v5 继续调整文档编号与 `:ref:`。
- **sashiko（AI review 机器人，非维护者）**：前序指出文档 broken refs、teardown 等问题；v5 changelog 表示已按此前意见修正文档引用并新增 ABI 文件。
- 未决/分歧：proc 兼容旋钮新语义（保留、双向镜像、`!RT_GROUP_SCHED` warning）仍属用户可见 ABI/行为变化，需 Peter/Ingo/Juri 最终确认；LTP `proc_sched_rt01` 需按新语义复验；v5 尚未收到人类维护者回复。

## 合入评估

*likelihood=medium*。系列方向一贯且已多轮收敛（v5 解决 proc/sysfs 值不一致、warning 文案、文档 `:ref:`、ABI 文档与 rebase），但仍是用户可见接口/行为变更，v5 今日未获人类维护者（Peter/Ingo/Juri）的明确收取表态。*blocking_issues*：① 等待 Peter/Ingo/Juri 对 v5 的 review/收取表态；② LTP `proc_sched_rt01` 需按保留 + 镜像 + 警告的新语义复验；③ `fair_server_{period|runtime}_ns` 与 `/sys/kernel/sched/dl_*_us` 的命名/单位 ABI 仍需维护者认可。*next_action*：维护者 review v5 与 ABI 文档；作者按意见微调后由 tip/sched 收取。

## 效果评估

本系列为接口清理/文档补齐，无性能 benchmark。可观测影响：DL 准入控制与 fair_server 旋钮迁到 `/sys/kernel/sched/`；旧 proc 旋钮在 `!RT_GROUP_SCHED` 下保留但写时 warning，且与 sysfs 值双向同步；`Documentation/ABI/testing/sysfs-kernel-sched` 新增 43 行 ABI 说明。前序唯一测试相关事实为 LTP `proc_sched_rt01` 在 v3 删除文件方案下 fail，v4/v5 改保留后预期需复验；今日无新数字。

## 我可以参与的点

- **testing**：在 `!CONFIG_RT_GROUP_SCHED` 下跑 LTP `proc_sched_rt01`，验证 v5 中写 `sched_rt_{period|runtime}_us` 成功、与 `/sys/kernel/sched/dl_{period,runtime}_us` 双向值一致、首次写入 warning 文案符合预期，以及 `-1`/0/`EINVAL` 边界语义。
- **review**：审阅 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns` 与 `/sys/kernel/sched/dl_{period,runtime}_us` 的 ABI 命名、单位与校验逻辑，以及 `Documentation/ABI/testing/sysfs-kernel-sched` 与 `:ref:` 替换是否完整覆盖所有引用。
- **discussion**：在列表上就 proc 兼容旋钮的长期去留、`_us` vs `ns` 单位选择，以及 rcutorture/Joel 重做后的衔接提供用户/发行版侧反馈。

## 参考链接

- v5 cover: https://lore.kernel.org/all/20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de/
- v5 patch 1/7（Mark RT_GROUP_SCHED broken）: https://lore.kernel.org/all/20261209-sched_dl-v5-1-2a3fa8558f35@linutronix.de/
- v5 patch 4/7（sysctl warning）: https://lore.kernel.org/all/20261209-sched_dl-v5-4-2a3fa8558f35@linutronix.de/
- v5 patch 7/7（sysfs-kernel-sched ABI）: https://lore.kernel.org/all/20261209-sched_dl-v5-7-2a3fa8558f35@linutronix.de/
- v4 cover: https://lore.kernel.org/all/20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de/
- v3 cover: https://lore.kernel.org/all/20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de/
- v2 cover: https://lore.kernel.org/all/20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de/
- v1 thread: https://lore.kernel.org/all/20261105164724.yxONBd03@linutronix.de/
- RFC thread: https://lore.kernel.org/all/20261023161348.t3lpPLQZ@linutronix.de/
- tip-bot commit: 未获取到
- stable backport: 未获取到
