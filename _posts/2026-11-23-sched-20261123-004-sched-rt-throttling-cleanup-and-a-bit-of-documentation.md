---
id: sched-20261123-004
date: '2026-11-23'
subject: 'sched: RT throttling cleanup and a bit of documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>
lore_url: https://lore.kernel.org/all/20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
- Paul E. McKenney
- Randy Dunlap
current_version: v4
patch_series:
- version: v1
  msgid: <20261105164724.yxONBd03@linutronix.de>
  date: '2026-11-05'
  summary: 从 RFC 改为正式系列，先标记 RT_GROUP_SCHED broken 再解耦 DL 接口
  review_outcome: Tejun 与 Peter Zijlstra 要求先标记 broken
- version: v2
  msgid: <20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>
  date: '2026-11-10'
  summary: 七补丁：DL 准入迁 sysfs、per-CPU fair_server sysfs、rcutorture 迁移、文档
  review_outcome: Paul 认可但报 divide-by-zero；Randy 文档 nit；Juri 追问与 Mathieu 系列重叠
- version: v3
  msgid: <20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>
  date: '2026-11-13'
  summary: 八补丁，新增 rcutorture 关闭 fair_server 与 fairserver 文档；吸收 v2 评审
  review_outcome: Juri 评审 1/8 认为 Mathieu 途径更安全，作者 drop；LTP fail 后 Juri 提出保留+告警折中
- version: v4
  msgid: <20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: 六补丁：删 rcutorture 改动、保留 proc 旋钮并镜像/警告、文档拆两补丁；回应 Juri/Paul/LTP
  review_outcome: 'sashiko 指出 doc broken refs，作者回帖给 :ref: 修正；暂无人类维护者新 review'
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 'patch 5/6 文档 :ref: 修正需并入重发'
  - proc 旋钮新语义与 LTP 适配待确认
  - 缺 Peter/Ingo 对 v4 的收取表态
  next_action: 作者重发含文档修正的 v4，维护者确认 proc 镜像/警告语义并验证 LTP 后由 tip/sched 收取
contribution_opportunities:
- kind: testing
  description: 在 !RT_GROUP_SCHED 下跑 LTP proc_sched_rt01，验证保留 sysctl 写入、镜像 DL sysfs
    与首次警告
- kind: review
  description: '审阅 /sys/kernel/sched/cpuX sysfs ABI、ns 单位与校验；核对文档 :ref: 替换覆盖'
- kind: discussion
  description: 就保留 proc 兼容旋钮 vs 删除的长期去留提供发行版/用户侧反馈
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 8
related_articles:
- sched-20261111-001
- sched-20261112-010
- sched-20261113-010
- sched-20261119-005
- sched-20261120-018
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

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a>：Sebastian Andrzej Siewior（PREEMPT_RT 维护者）发 v2 七补丁系列，梳理 RT throttling 历史包袱：把 CONFIG_RT_GROUP_SCHED 标记为 broken（作者想直接删除但未被允许）、把 SCHED_DEADLINE 准入控制从 `sched_rt_{period,runtime}_us` 解耦并迁到 `/sys/kernel/sched/dl_{period,runtime}_us`、把 rcutorture 从 procfs 接口迁移走、新增 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}` 的 per-CPU sysfs 接口，并顺带更新文档。Paul E. McKenney 回复「Nice」但指出系列仍带着此前已报告的 divide-by-zero 问题，Randy Dunlap 提了一处文档措辞 nit，作者已当场修正。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a>：Juri Lelli 追问该系列是否与 Mathieu Desnoyers 的 dl_server 修复重叠；Sebastian 解释 rcutorture dl_server 处理；Randy Dunlap 对 1/7 给 LGTM。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>：**v3 发出，扩到八补丁**（新增 rcutorture 关闭 fair_server 与 fairserver 文档）；**Juri Lelli 评审 1/8，认为 Mathieu 的途径更安全并解释理由，Sebastian 决定 drop 该 bit**。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>：v3 的 patch 6/8 在 `!RT_GROUP_SCHED` 下删除两个 sysctl，引发 LTP `proc_sched_rt01.fail`；Juri 提出「保留文件 + 仅对 DEADLINE admission control 生效 + 写时 `pr_warn_once`」的折中，Sebastian 接受并承诺 respin v4。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a>（今天）：**v4 发出，收敛为 6 补丁**——删去 rcutorture 改动（Joel Fernandes 在重做）、不再删除 proc/sysctl 旋钮（LTP 抱怨）而是保留并镜像到 sysfs、写时打一次警告；删除 DL admission control 更新里对 `cpu_active()` 的检查（Mathieu 正在处理）；文档拆成两补丁（去章节编号 + 增加 fairserver 小节）。sashiko 指出 patch 5/6 去掉章节编号后文档内「see 5.」等交叉引用失效，作者当日回帖给出改用 `:ref:` 标签的修正 diff。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a> … 20261120-018）自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已经不再真正关闭 RT throttling——该机制早被 fair_server（一个 SCHED_DEADLINE server）接管，而 fair_server 却只能经 debugfs 配置。这一点几乎没有文档记录，只在 `Documentation/scheduler/sched-rt-group.rst` 里以「你得先知道要找什么」的方式带过。更糟的是，全局 DL 资源控制（SCHED_DEADLINE 的准入控制）仍与 RT 共用同一个 proc 文件，而当 `CONFIG_RT_GROUP_SCHED` 启用时这个 proc 文件会被卡死（stuck）无法修改，导致 DL 准入控制实际上只能靠写 `-1` 来禁用。CONFIG_RT_GROUP_SCHED 本身在 cgroup v2 下无法给任务组分配 runtime（根组已占满全部 runtime），所有主流发行版（Debian/OpenSUSE/Fedora/Arch）都已默认禁用，作者认为它「烂到无法修复」，正等待 HCBS 这类后继方案取代它。v3→v4 还根据 Juri 的接口兼容性意见和 LTP 反馈，把「删除 proc 旋钮」改为「保留 + 仅 DL 生效 + 警告」。

## 技术方案

v4 六补丁：

1. `sched: Mark RT_GROUP_SCHED broken`：`depends on CGROUP_SCHED && BROKEN`，把仅在 RT_GROUP_SCHED 下使用的代码（含 `RT_RUNTIME_SHARE`）收进 IFDEF，更新 `sched-rt-group.rst` 声明该文档只适用 RT group scheduling 并指向 `sched-deadline.rst` 的 fair_server；默认值文档改为 `sched_rt_runtime_us` 1000000（runtime 1s / period 1s，留给 SCHED_OTHER 0s 的说明随文调整）。
2. `sched: Move DL's admission control to sysfs`：把 `global_rt_period()/global_rt_runtime()` 替换为 `sysfs_dl_period/sysfs_dl_runtime`，暴露 `/sys/kernel/sched/dl_runtime_us`、`dl_period_us`；把 DL 相关逻辑从 `sched_rt_handler()` 移出（此后 `sched_domains_mutex.*()` / `rebuild_sched_domains()` 也可移除）；保留 proc 接口兼容，对 DL admission 的更新镜像到 sysfs（反向不镜像）。
3. `sched: Add sysfs files for the per-CPU fair_server knobs`：给 `struct rq` 加 kobject，暴露 `/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}`（目录名用 `cpu` 而非 `rq`，作者认为更直观），复用 debugfs 的 set 逻辑（`__sched_server_write_common()`，检查 runtime≤period、period 上下限、CPU online 等，切换 0/nonzero 时 pr_info 提示可能 starvation）；debugfs 可后续移除或 symlink。
4. `sched: Limit sysctl sched_rt_{period|runtime}_us to RT_GROUP_SCHED`：把 `sysctl_sched_rt_period/runtime` 收进 `#ifdef CONFIG_RT_GROUP_SCHED`；在 `!RT_GROUP_SCHED` 时首次写入通过 `pr_warn_once()` 提示「DL admission control 已迁到 sysfs、本次更新会镜像；RT throttling 控制已移到 fair_server，不会镜像，fair_server 位于 /sys/kernel/sched/cpuX/」。
5. `Documentation/sched: Drop the section enumeration in sched-deadline`：删除手工 TOC 与标题编号（交给渲染后的 HTML TOC）。作者回帖修正 sashiko 指出的文档内交叉引用失效：为 `Scheduling algorithm`、`Bandwidth management`、`Scheduling Real-Time Tasks` 等加 `:ref:` 标签，把「see Section "4. Bandwidth management"」「see Section 3」等改成 `:ref:` 引用。
6. `Documentation/sched: Add fairserver to sched-deadline`：新增「Fair server settings」小节，说明 fair server 保证 SCHED_OTHER 不被 RT（SCHED_FIFO/RR）饿死、替代 legacy RT throttling；执行 fair 任务通过 deadline server 的 runtime budget，值以 ns 计、可经 `/sys/kernel/sched/cpuX` 每 CPU 配置，`fair_server_runtime=0` 关闭该 CPU 的 fair server；文中注明「Assisted-by: LLM」。

**v3→v4 主要变化（cover 92 摘录）**：① drop 对 DL admission control 更新的 `cpu_active()` 校验（Mathieu 正在处理，作者保留不动）；② drop rcutorture 改动（Joel Fernandes 在重做，不再需要禁用 fair_server）；③ proc/sysctl 旋钮不删除：更新镜像到 sysfs admission control（单向），且 `!CONFIG_RT_GROUP_SCHED` 下写时打印警告——因为 LTP 抱怨删除，且其失败只是写 -2 到 runtime 返回 EBADF 而非 EINVAL；④ 其余承袭 v2/v3（修正 sched-rt-group 措辞、`sched_dl_try_boundary()` 私有 mutex、u64 强转、`sysfs_dl_runtime` 非 static、剩余 sysctl 符号收入 RT_GROUP_SCHED 等）。

## 版本演进与当前进展

*current_version: v4（2026-11-23，`<20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>`，6 补丁）*。

- **RFC**（2026-10-23）→ **v1**（2026-11-05，Peter/Tejun 要求先标记 RT_GROUP_SCHED broken）。
- **v2**（`<20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>`）：七补丁，DL 准入迁 sysfs、per-CPU fair_server sysfs、rcutorture 迁移、文档；Paul/Randy/Juri 反馈。
- **v3**（`<20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>`）：八补丁，Juri 挑战 1/8 后作者 drop，LTP 因删除 sysctl 报 fail，Juri 给出保留+告警折中。
- **v4**（今天）：六补丁，删 rcutorture bits、恢复保留 proc 旋钮并改镜像/警告、文档拆两补丁；当日 sashiko 对 patch 5/6 的交叉引用提出 broken refs，作者回帖给出 `:ref:` 修正 diff（尚未见重发 v4b 的邮件）。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：此前对 1/8 表示 Mathieu 的途径更安全（作者已 drop）；对删除 `sched_rt_{period|runtime}_us` 明确反对——5/8 已把 RT 限流挪到 sysfs，「用户失去的是还在工作的旋钮」——并给出「保留文件 + 仅 DL admission control + `pr_warn_once`」折中，v4 已按此实现。
- **Paul E. McKenney（rcutorture 维护者）**：此前认可方向但指出 divide-by-zero 问题；v4 直接移除 rcutorture 相关改动，交由 Joel Fernandes 重做。
- **Randy Dunlap（文档维护者）**：此前对文档措辞给 nit 与 LGTM；v4 继续更新文档。
- **sashiko（AI review 机器人，非维护者）**：指出 patch 5/6 去掉章节编号后文档内「see 5.」等引用失效；Sebastian 当日回帖给出加 `:ref:` 标签的修正 diff。
- 未决/分歧：proc 旋钮的新语义（保留但仅 DL 生效、单向镜像、写时警告）仍是无人类维护者新表态的接口变化；LTP `proc_sched_rt01` 需按新语义重新验证；divide-by-zero 是否彻底不再相关（v4 删掉 rcutorture bits 的效果）未明确确认。

## 合入评估

*likelihood=medium*。系列方向一贯（PREEMPT_RT 侧收紧并整理 RT/DL 接口），v4 已吸收 Juri 的接口折中与 Paul/Joel 的 rcutorture 顾虑、文档 broken refs 也给出修正 diff；但仍属用户可见 ABI/行为变化，且 v4 尚未收到人类维护者（Peter/Ingo/Juri）对最终 6 补丁的确认。*blocking_issues*：① patch 5/6 文档 `:ref:` 修正需并入重发；② proc 旋钮新语义与 LTP 适配待确认；③ 缺 Peter/Ingo 收取表态。*next_action*：作者发 v4（含文档修正/重发），维护者确认 proc 镜像与警告语义，LTP 侧验证后由 tip/sched 收取。

## 效果评估

暂无性能数据（清理/文档/接口整理系列）。可观测影响为 LTP `proc_sched_rt01` 在旧 v3 方案下 fail、v4 改为保留文件后预期恢复；fair_server sysfs 暴露 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}`；文档新增 fairserver 小节。作者未给出 benchmark。

## 我可以参与的点

- **testing**：在 `!CONFIG_RT_GROUP_SCHED`（主流发行版默认）下跑 LTP `proc_sched_rt01`，验证保留的 `sched_rt_{period|runtime}_us` 写入成功、镜像到 `/sys/kernel/sched/dl_*`、仅首次打印警告，并核对 `EINVAL`/0 runtime 语义。
- **review**：审阅 `/sys/kernel/sched/cpuX` 的 sysfs ABI 命名/单位（ns）以及 `__sched_server_write_common()` 的 online/EBUSY/参数范围校验；核对文档 `:ref:` 标签替换是否覆盖所有「see Section N」引用。
- **discussion**：在列表上就「保留 proc 兼容旋钮 vs 删除」的长期去留提供用户/发行版侧反馈，帮助收敛是否将来废弃 proc 名。

## 参考链接

- lore thread（v4 cover）: https://lore.kernel.org/all/20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de/
- v3 cover: https://lore.kernel.org/all/20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de/
- v2 cover: https://lore.kernel.org/all/20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de/
- patch 5 作者修正回帖: https://lore.kernel.org/all/20261123141742.Cdq5EAtX@linutronix.de/
