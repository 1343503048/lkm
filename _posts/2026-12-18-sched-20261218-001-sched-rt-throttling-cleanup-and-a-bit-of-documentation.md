---
id: sched-20261218-001
date: 2026-12-18
subject: 'sched: RT throttling cleanup and a bit of documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261218-sched_dl-v8-0-f0eef46f2941@linutronix.de>
lore_url: https://lore.kernel.org/all/20261218-sched_dl-v8-0-f0eef46f2941@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
- Matteo Martelli
current_version: v8
patch_series:
- version: v7
  msgid: <20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>
  date: 2026-12-14
  summary: 按 PeterZ 意见 drop 全部接口改动，只留 RT_GROUP_SCHED broken + 文档
  review_outcome: Peter 给出 dl_server 控制统一接口的长期方向；Juri 在 HCBS 线程汇总
- version: v8
  msgid: <20261218-sched_dl-v8-0-f0eef46f2941@linutronix.de>
  date: 2026-12-18
  summary: 吸收 v7 文档 review 意见的收尾版；cover changelog 忘记填写
  review_outcome: Juri 对 1/3/5/6 给 Reviewed-by 并提 4 处文案修正；Matteo 对 3/4/5/6 给 Reviewed-by；Sebastian
    接受 2/6 文案
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 1/6 文档表述需按 Juri/Matteo 意见重写（fair server 5% 保留语义）
  - 2/6 警告文案待更新
  - 4/6 与 5/6 顺序互换修 htmldocs 警告
  next_action: 作者吸收文案意见后发 v9 或直接请求经 tip/sched 收取
contribution_opportunities:
- kind: review
  description: 参与收敛 1/6 中 sched_rt_runtime_us=-1 语义与默认值变化的最终文档措辞
- kind: testing
  description: 在启用 RT_GROUP_SCHED 的发行版配置上验证 v8 的 IFDEF 收纳不破坏编译/启动
generated_at: '2026-12-19T15:30:00'
source_email_count: 22
related_articles:
- sched-20261216-021
tags:
- rt
- rt_bandwidth
- dl_server
title: 'sched: RT throttling cleanup and a bit of documentation'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a>：Sebastian Andrzej Siewior（PREEMPT_RT 维护者）发 v2 七补丁系列，梳理 RT throttling 历史包袱：把 CONFIG_RT_GROUP_SCHED 标记为 broken、把 SCHED_DEADLINE 准入控制从 `sched_rt_{period,runtime}_us` 解耦并迁到 sysfs、把 rcutorture 从 procfs 接口迁移走、新增 per-CPU fair_server sysfs 接口并更新文档；Paul E. McKenney 回复「Nice」但指出 divide-by-zero 问题，Randy Dunlap 提文档 nit。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a> 至 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-015-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261124-015</a>：v3→v4 持续收敛（删 rcutorture 改动、保留 proc 旋钮并镜像到 sysfs、写时警告）；Juri Lelli 对 sysfs 写不同步、ns 单位与 `_ns` 后缀、ABI 文档等给出意见，作者逐条接受。
- sched-20261212：v6 发出（7 补丁，含 DL 准入迁 sysfs、per-CPU fair_server sysfs 等），changelog 收敛 u64/int 参数、kobject 内存等细节。
- <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-021-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261216-021</a>：v7 发出（6 补丁）——按 PeterZ 意见 drop 全部接口改动（HCBS 可能需要不同 knob），只留「标记 RT_GROUP_SCHED broken + 修正文档」；Peter 从整体 sched server controls 角度给出接口统一方向。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261218-001</a>（今天）：**v8 发出（6 补丁，纯「RT_GROUP_SCHED broken + 文档」收尾版）**，同日 Juri Lelli 与 Matteo Martelli 完成全套 review：Juri 对 1/6、3/6、5/6 给 `Reviewed-by` 并提出 4 处文档/警告文案修正，Matteo 对 3/6、4/6、5/6、6/6 给 `Reviewed-by`；Sebastian 当场接受 2/6 警告文案并计划吸收其余意见。合入在望。

## 背景与问题

自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已不再真正关闭 RT throttling——该机制被 fair_server（per-CPU SCHED_DEADLINE server）接管，而 fair_server 只能经 debugfs 配置且几乎无文档；DL 准入控制仍与 RT 共用同一 proc 文件，`CONFIG_RT_GROUP_SCHED` 启用时该文件被卡死。CONFIG_RT_GROUP_SCHED 本身在 cgroup v2 下无法给任务组分配 runtime，所有主流发行版已默认禁用。作者的完整清理计划（v1-v6）曾包含接口迁移（DL 准入迁 sysfs、fair_server sysfs knob），但因 PeterZ 担心与 HCBS（Hierarchical constant bandwidth server）将来需要的接口形态冲突，v7 起收敛为最小集合：只标记 RT_GROUP_SCHED broken + 修文档。

v8 遗留的一个实质技术问题由 Juri 在 review 中指出：v8 把 `sched_rt_runtime_us` 默认值文档从 950000 改为 1000000，字面读来是「SCHED_OTHER 得到 0 时间、无任何东西保护它免受失控 RT 任务」，但实际上 fair_server 无论 RT_GROUP_SCHED 是否启用都 per-rq 保留 5%（50ms/1s）给 SCHED_OTHER——Sebastian 在 12-18 晚间回复承认自己此前理解有误（以为 fair server 不管 RT 组内的 RT 任务），表示「Let me pull that in」。

## 技术方案

v8 六补丁（基于 v7 的最小集合，6 文件 +148/−102）：

1. `sched: Mark RT_GROUP_SCHED broken`：`init/Kconfig` 改 `depends on CGROUP_SCHED && BROKEN`、默认 n；`RT_RUNTIME_SHARE`、`struct rt_bandwidth`、`init_tg_rt_entry()`、`init_rt_bandwidth()`、`sched_rt_bandwidth_account()`、`rt_bandwidth_enabled()` 等收进 `#ifdef CONFIG_RT_GROUP_SCHED`；删 `rt.c` 未使用的 `sched_rt_period_rt_rq()`；`sched-rt-group.rst` 声明文档只适用于 RT group scheduling 并把默认值改为 runtime 1s / period 1s。
2. `sched: Issue a warning for sysctl sched_rt_runtime_us on !RT_GROUP_SCHED`：写 -1 时 `pr_warn_once()` 提示该操作只关闭 SCHED_DEADLINE 准入控制、RT throttling 由 fair server 完成（debugfs 路径提示）。
3-6. 四个 `Documentation/sched` 补丁：去掉 sched-deadline.rst 的章节编号改用引用宏、更新 SCHED_DL 准入控制描述（1s/1s）、新增 fairserver 一节、替换错误的 CPU affinity 引用。

v8 的 changelog 模板忘记填写（cover 里仍是 b4 的 `EDITME` 占位），版本间实质改动需从讨论推断：主要为吸收 Juri/Matteo 对 v7 文档的修改意见。

## 版本演进与当前进展

*current_version: v8（2026-12-18，`<20261218-sched_dl-v8-0-f0eef46f2941@linutronix.de>`，base-commit `225ee624ae3a8f070d51f99429a895faa3de765c`）*

- v7→v8：吸收 Juri/Matteo 对文档的意见（4/6 已注明「Thanks for applying my suggestion」）；其余改动 cover changelog 未填写。
- 版本史（RFC 2026-10-23 → v1 11-05 → v2 11-10 → v3 11-13 → v4 11-23 → v5 12-09 → v6 12-11 → v7 12-14 → v8 12-18）：v1 起按 Tejun/PeterZ 要求先标记 broken；v4 收敛为保留 proc 旋钮+警告；v7 drop 全部接口改动。

## Maintainer 意见与讨论焦点

12-18 当天系列获得完整 review（Juri Lelli 7 封、Matteo Martelli 6 封、Sebastian 回复 3 封）：

- **Juri Lelli**：1/6 `Reviewed-by`（附条件：把「SCHED_OTHER 得 0」的表述改为「不 throttle RT 任务于组级、SCHED_OTHER 的饥饿由 fair server 保留 5% 防护」，与 Matteo v7 意见一致；指出 changelog 三个 typo）；2/6 建议警告文案精简为「sched_rt_runtime_us=-1 only disables SCHED_DEADLINE admission control」（Sebastian 接受）；4/6 指出 4/6 与 5/6 顺序互换可修 htmldocs 警告（label 在 5/6 才引入）；5/6 `Reviewed-by`（要求 reflow + 处理完 Sashiko 意见）；6/6 建议去掉「(the fair server)」或指向 Future plans（HCBS 正在做）；3/6 直接 `Reviewed-by`。
- **Matteo Martelli**：3/6、4/6、5/6、6/6 全部 `Reviewed-by`；5/6 指出致谢署名方式易误读（自己并未参与该段文本）；1/6 提出「-1 行为」与 stale 的 0.05 带宽保留要点应更新（与 Juri、Sebastian 三方在帖内收敛为 Juri 的表述）。
- **Sebastian**：接受 2/6 文案并修正 Juri/Matteo 未覆盖的 sysfs 引用；对 fair server 与 RT 组的关系承认理解偏差，将吸收 Juri 的表述。
- 分歧/未解决：无 NAK；剩余均为文案级修正。唯一结构性悬念仍是 PeterZ 12-16 提出的「所有 dl_server 控制统一接口」的长期方向（本系列不涉及）。

## 合入评估

*likelihood=high*。v8 已拿到 Juri 对 1/3/5/6 的 `Reviewed-by` 与 Matteo 对 3/4/5/6 的 `Reviewed-by`，无任何反对意见；剩余工作只是文案级 v9（或直接按 review 意见修改后由 sched tip 收取）。*blocking_issues*：cover changelog 未填（v8 模板占位符还在）；1/6 文档表述需按 Juri/Matteo 意见重写；2/6 警告文案待更新为 Juri 版本。*next_action*：Sebastian 吸收当天的文案意见后发 v9 或直接请求收取（预计走 tip/sched）。*status=under_review*。

## 效果评估

无性能数据（本系列为 Kconfig 标记 + 文档 + 警告，预期无性能影响）。Juri 确认的行为事实：fair_server per-rq 默认保留 5%（50ms/1s）给 SCHED_OTHER，与 RT_GROUP_SCHED 是否启用无关。

## 我可以参与的点

- kind: review — 1/6 关于 `sched_rt_runtime_us=-1` 语义、默认值 950000→1000000 的文档表述仍在收敛中（Juri/Matteo/Sebastian 三方在帖内给了三个不同版本的建议文案），熟悉 RT throttling 历史的人可参与收敛最终措辞。
- kind: testing — v8 改动 `init/Kconfig`、`features.h`、`rt.c`、`sched.h` 的 IFDEF 收纳；在启用 RT_GROUP_SCHED 的发行版配置（如部分企业内核）上做编译/启动回归验证是有价值的补充（发行版视角）。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261218-sched_dl-v8-0-f0eef46f2941@linutronix.de/
- v7: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
- Juri 1/6 review: https://lore.kernel.org/all/ayUoZZOnWqbzELdF@jlelli-thinkpadt14gen4.remote.csb/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/16/sched-20261216-021-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261216-021</a>（v7 与 Peter 接口讨论）
- tip-bot commit: 未获取到
