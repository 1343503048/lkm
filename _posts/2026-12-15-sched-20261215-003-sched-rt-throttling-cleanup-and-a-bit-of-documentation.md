---
id: sched-20261215-003
date: '2026-12-15'
subject: 'sched: RT throttling cleanup and a bit of documentation'
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: <20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>
lore_url: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
- Peter Zijlstra
current_version: v7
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
  review_outcome: v5 详情不在当日缓存；v6 cover 给出 v5->v6 变更
- version: v6
  msgid: <20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>
  date: '2026-12-12'
  summary: 7 补丁：int 参数、sched_dl_try_boundary 指针参数、!CONFIG_SYSFS 守卫、kobject 随 rq 静态分配、临时
    ctl_table 解析 proc；DL 用 _us、fair_server 用 _ns，新增 ABI 文档
  review_outcome: 12-15 Juri 同意 kobject 内嵌 rq、建议 procfs 也删 RT_GROUP 校验/回滚、提出 ext_server
    sysfs 补丁；Peter 反对现在迁 sysfs；作者称 v8 已备好
- version: v7
  msgid: <20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>
  date: '2026-12-15'
  summary: 7 补丁：patch 2 重做 RT_GROUP 兼容校验与回滚并从 sysfs 也执行、sched_rt_global_validate 改为验证参数、runtime=0
    合法、文档按 Juri 微调
  review_outcome: lkp 报 patch 2 在 csky-allnoconfig 与 arm-allnoconfig 编译错误（sched_rt_global_validate
    隐式声明）；无其他人类 review；作者称 v8 已备好
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 反对在 rt-on-deadline-server 方案理清前把现有 debugfs 接口固化到 sysfs（接口冻结时机）
  - v7 patch 2/7 在 csky-allnoconfig 与 arm-allnoconfig 下编译错误（sched_rt_global_validate
    隐式声明）
  - procfs 是否继续做 RT_GROUP 校验与回滚（Juri 倾向删除，v7 保留并扩展）未达成一致
  - ext_server sysfs 是否纳入本系列或后续系列未定
  - DL sysfs 保持 _us vs 统一 _ns 未获维护者最终确认
  next_action: Sebastian 发出已备好的 v8（修编译错误并简化校验），回应 Peter 的接口冻结担忧并决定 ext_server 补丁是否合并；Juri/Peter
    对 debugfs->sysfs 时机与单位达成结论；补 LTP proc_sched_rt01 验证
contribution_opportunities:
- kind: testing
  description: '!RT_GROUP_SCHED 下跑 LTP proc_sched_rt01 验证 proc 读写、镜像 dl sysfs、首次 warning、EINVAL/0/-1
    语义与 !CONFIG_SYSFS/32 位参数'
- kind: testing
  description: 在 csky/arm allnoconfig 复现或验证 v8 修复 patch 2/7 的 sched_rt_global_validate
    隐式声明编译错误
- kind: testing
  description: 验证 /sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns 的 offline/runtime>period/runtime=0
    行为并与 debugfs 数值比对
- kind: review
  description: 核对 v7 patch 2/7 的 GROUP_RT 校验/回滚流程与 sched_dl_global_validate 错误路径，以及
    kobject 内嵌 rq 的 sysfs 生命周期
- kind: discussion
  description: 就 Peter 的接口冻结时机与 Juri 的 procfs/sysfs 一致化提供发行版/用户侧反馈，帮助收敛 ext_server
    与 fair_server 是否同批迁移
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 13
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
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>：**v6 发出（7 补丁）**，基于 `tip/sched/core af472be82873`；DL 准入 sysfs 参数 u64→int、`sched_dl_try_boundary()` 指针区分更新/省略、`!CONFIG_SYSFS` 跳过 sysfs init、kobject 随 rq 静态分配（每 rq +64 字节）、proc 解析用临时 `ctl_table`、fair server sysfs 64 位无锁读、文档再更新；系列最终 7 补丁 +10 文件 608/−260；当日无人类维护者新回复。
- sched-20261215（今天）：**v7（7 补丁）发出**（cover `<20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>`），相对 v6 主要在 patch 2/7 按 sashiko 反复意见重做 RT_GROUP_SCHED 兼容检查与回滚、`sched_rt_global_validate()` 改为验证传入参数、runtime=0 变为合法、文档按 Juri 微调。**kernel test robot 报 patch 2/7 在 csky-allnoconfig 与 arm-allnoconfig 下编译错误**（`sched_rt_global_validate` 隐式声明）。**Juri 在 v6 线程同意 kobject 内嵌于 rq、建议 procfs 也去掉 RT_GROUP 校验与回滚以免两接口行为不一致，并附带 `cpuX/ext_server_{runtime,period}_ns` 补丁链接；Peter Zijlstra 则明确反对现在就把 debugfs 接口迁到 sysfs（要等 rt-on-deadline-server 问题理清）。** Sebastian 回复 peter 时透露 **v8 已准备好**（修复并简化了该部分），并表示愿把 Juri 的 ext_server 补丁纳入 v8。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a> … <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>）自 v6.12 起，写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已经不再真正关闭 RT throttling——该机制早被 fair_server（一个 per-CPU SCHED_DEADLINE server）接管，而 fair_server 却只能经 debugfs 配置。这一点几乎没有文档记录，只在 `Documentation/scheduler/sched-rt-group.rst` 里以「你得先知道要找什么」的方式带过；更糟的是全局 DL 资源控制（SCHED_DEADLINE 的准入控制）仍与 RT 共用同一个 proc 文件，而当 `CONFIG_RT_GROUP_SCHED` 启用时这个 proc 文件会被卡死无法修改，导致 DL 准入控制实际上只能靠写 `-1` 禁用。CONFIG_RT_GROUP_SCHED 本身在 cgroup v2 下无法给任务组分配 runtime（根组已占满全部 runtime），所有主流发行版（Debian/openSUSE/Fedora/Arch）都已默认禁用；作者认为它「烂到无法修复」，正等待 HCBS（Hierarchical constant bandwidth server）这类后继方案取代它。

今天（v7）新增的问题焦点：

- **v7 patch 2/7 编译失败**：lkp 在 `csky-allnoconfig`（GCC 16.2.0）与 `arm-allnoconfig`（clang 21.1.8）、`W=1`、base `af472be82873` 下均报 `kernel/sched/deadline.c:4303: implicit declaration of function 'sched_rt_global_validate'`（同处还调用 `sched_dl_global_validate()`）；这是 v7 把 RT_GROUP 兼容检查放到 `sched_dl_try_boundary()` 后引入的配置依赖问题（`!RT_GROUP_SCHED` / allnoconfig 下该函数不可见）。
- **接口冻结的时机之争**：Juri 想顺带把 ext_server 的 sysfs 接口也加上；Peter 认为在 rt-on-deadline-server 整体方案定下来之前不应把现有 debugfs 接口迁进 sysfs，否则未来无法调整接口需求。

## 技术方案

v6 七补丁（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>）：1 `sched: Mark RT_GROUP_SCHED broken`、2 `sched: Move DL's admission control to sysfs`、3 `sched: Add sysfs files for the per-CPU fair_server knobs`、4 `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`、5 `Documentation/sched: Drop the section enumeration in sched-deadline`、6 `Documentation/sched: Add fairserver to sched-deadline`、7 `Documentation/ABI: Add sysfs-kernel-sched`。

**v7（今天）的七补丁**（cover 与 1–7/7 均在本日缓存；相对 v6 的改动按 cover 的 v6…v7 changelog）：

1. `sched: Mark RT_GROUP_SCHED broken`：把 CONFIG_RT_GROUP_SCHED 标为 broken（作者说因「不被允许删除」）、仅在启用该选项时禁用/收拢相关代码；cover 说明所有主流发行版均已禁用它，HCBS 是后继方向。
2. `sched: Move DL's admission control to sysfs`：把 SCHED_DL 对 `sched_rt_{period|runtime}_us` 的使用迁到 `/sys/kernel/sched/dl_period_us` 与 `dl_runtime_us`（保留 `_us` 语义，作者注明「could be changed to ns instead」）；`global_rt_period()/global_rt_runtime()` 在 deadline 代码中替换为 `global_dl_period()/global_dl_runtime()`；proc 接口保留兼容并双向镜像（proc 写入同时更新 sysfs），`!CONFIG_RT_GROUP_SCHED` 时写 proc 产生 warning；**v6→v7 改动**：sashiko 反复抱怨 sysfs 接口跳过 RT 检查以及回滚逻辑，作者重做该部分——既然决定保持与 proc 的兼容就做正确，`GROUP_RT` 检查也从 sysfs 路径执行；`sched_rt_global_validate()` 改为验证传入的 period/runtime 参数而非全局值；runtime 写 0 变为合法（此前不允许）；文档按 Juri 微调。
3. `sched: Add sysfs files for the per-CPU fair_server knobs`：给 `struct rq` 内嵌 kobject，暴露 `/sys/kernel/sched/cpuX/{fair_server_period,fair_server_runtime}_ns`（单位 ns，目录名 `cpu` 而非 `rq`）；set 逻辑从 debugfs 抽出共享；debugfs 逻辑保留（未来可移除或 symlink）。
4. `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`：新增 `sched_rt_proc_warning()`，在 `rt_group_sched_enabled()` 为假时 `pr_warn_once`，提示 `sched_rt_{period,runtime}_us` 仅控制 SCHED_DEADLINE 准入控制、已可在 `/sys/kernel/sched/dl_{period,runtime}_us` 配置，RT throttling 由 fair server 负责（`/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns`）；period 非法（`<= 0`）与 runtime 非法（非 `-1` 且 `< 0`）仍返回 `-EINVAL`。
5. `Documentation/sched: Drop the section enumeration in sched-deadline`：删除手工编号与手工 TOC（HTML 自动生成 TOC）。
6. `Documentation/sched: Add fairserver to sched-deadline`：说明 fair_server 保障 fair 类 runtime 并在需要时 throttle RT 类，并给出新 sysfs 旋钮；作者注明该补丁有 LLM 参与。
7. `Documentation/ABI: Add sysfs-kernel-sched`：新增 ABI 文档，描述 `/sys/kernel/sched/dl_{period,runtime}_us` 与 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns`。

**今天讨论中提出的扩展方案（尚未合入补丁）**：

- Juri 在 v6 线程上提供 `cpuX/ext_server_{runtime,period}_ns` 的补丁（位于其 github `wip/sched-ext-server-sysfs` 分支，含 sched_ext selftest 更新），理由是 BPF 调度器处于 switch-all 模式时真正执行 throttling 的是 ext server；Sebastian 表示若接口对各方合适就纳入 v8，但不确定是否同时迁移 fair_server 与 ext_server 两套接口；Juri 也说需要听 Peter 等意见。
- Juri 建议在 `!RT_GROUP_SCHED`（已依赖 BROKEN）下不要为 RT_GROUP 预算做任何额外校验，甚至把 procfs 里的 `sched_rt_global_validate()` 与回滚也去掉，让 procfs 与 sysfs 行为一致、减少将来要删的代码。

## 版本演进与当前进展

*current_version: v7（2026-12-15，`<20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de>`，7 补丁；作者在同日回复中称 v8 已准备好但未在本日缓存中发出）*。

- v2（2026-11-10，`<20261110-sched_dl-v2-0-cc9399f7aeb1@linutronix.de>`）：七补丁初版；Paul 报 divide-by-zero，Randy 文档 nit，Juri 追问与 Mathieu 系列重叠（<a class="article-ref" href="/lkm/2026/11/11/sched-20261111-001-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261111-001</a>、<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261112-010</a>）。
- v3（2026-11-13，`<20261113-sched_dl-v3-0-a76ffa1cdeee@linutronix.de>`）：八补丁，新增 rcutorture 关闭 fair_server 与 fairserver 文档；Juri 认为 Mathieu 途径更安全，drop 1/8；随后 LTP fail 催生「保留 + 告警」折中（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-010-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261113-010</a>、<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-005-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261119-005</a>、<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-018-sched-limit-sysctl-sched-rt-period-runtime-us-to-rt-group-sc.html">sched-20261120-018</a>）。
- v4（2026-11-23，`<20261123-sched_dl-v4-0-d523e4d960d3@linutronix.de>`）：六补丁；Juri 指出 sysfs/proc 同步、单位与 ABI 文档问题，作者同意改 `_ns` 并补 ABI 文档；sashiko 报 doc refs（<a class="article-ref" href="/lkm/2026/11/23/sched-20261123-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261123-004</a>、<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>/014/015）。
- v5（2026-12-09，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`）：重写旧 proc warning、proc/sysfs 值一致、去章节号改 reference 宏、新增 sysfs-kernel-sched ABI、rebase tip/sched/core（详情见 v6 cover）。
- v6（2026-12-12，`<20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de>`）：7 补丁，int 参数、`sched_dl_try_boundary()` 指针参数、`!CONFIG_SYSFS` 守卫、kobject 内嵌 rq、临时 `ctl_table` 解析 proc；<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-004-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261212-004</a>。
- **v7（2026-12-15，今天）**：00:29 发出 7 补丁；对 patch 2/7 重做 RT_GROUP 兼容校验与回滚、`sched_rt_global_validate()` 改为参数化、允许 runtime=0、文档微调。白天 lkp 两次报 patch 2/7 编译错误（csky-allnoconfig、arm-allnoconfig）；Juri 与 Peter 就 ext_server sysfs 与接口冻结时机交锋；作者 21:57 透露已有 v8 准备修复并简化该部分。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：
  - 对 v6 的 kobject 内嵌 rq 表示「Agreed, embedding it in the rq is fine with me」。
  - 对 RT_GROUP_SCHED 表示既然已依赖 BROKEN 就不该再加任何校验；「If anything, I'd rather drop `sched_rt_global_validate()` and the rollback from the procfs handlers too, so procfs and sysfs behave the same and there is less code to remove later」。
  - 提出 ext_server 也需要 sysfs 旋钮（switch-all 下是 ext server 做 throttling），并给出自己的补丁链接与 selftest 更新；询问 Andrea（Cc）意见，但表示是否同时迁两套接口还没定，想听 Peter 等意见。
  - 对 v7 的文档微调是作者按 Juri 建议做的（cover 所述）。
- **Peter Zijlstra（sched 维护者）**：
  - 明确保留意见：`I wanted to sit on the debugfs interface until we get that whole rt-on-deadline-server thing sorted. By then we'll hopefully have a better idea of what our interface requirements actually are. Moving the existing things into sysfs now, makes it impossible to change this.`——即反对在 rt-on-deadline-server 方案成形前把 debugfs 接口固化进 sysfs。
  - 未对 v7 具体补丁逐条评审。
- **Sebastian Andrzej Siewior（作者）**：解释自己其实在 v7 重写了兼容部分并做「correctly」，但在重写中又弄坏了些东西，已备好 v8 会解决并更简单；对 Peter 的反对意见反问「不已经有 fair-server 了吗，我漏了什么？」，并承认搬进 sysfs 后要改「mostly yes, unless we argue for grave error or security problem」；对 Juri 的 ext_server 补丁表示赞成、愿纳入 v8。
- **争议与未解决点**：① Peter 对 debugfs→sysfs 迁移时机的反对（核心设计分歧，尚未看到作者/v7 回应 Peter 的具体技术回应）；② Juri 与 Sebastian 对 procfs 是否保留 RT_GROUP 校验/回滚的分歧（Juri 倾向删除，v7 反而加上并从 sysfs 也执行）；③ lkp 报 patch 2/7 编译错误未在邮件中由作者修复（作者回复的是 v6 线程并称 v8 已好）；④ DL sysfs 单位保持 `_us` vs Juri 早先倾向全 `_ns` 的历史未决点被 cover 再次提及。

## 合入评估

*likelihood=medium*。系列已迭代到 v7、文档与 ABI 齐备，Juri 对多数实现细节无异议（kobject 内嵌 rq、保留 proc、告警语义），且作者已准备好 v8；但 Peter 对「现在把 fair_server/debugfs 接口迁入 sysfs 会锁死未来 rt-on-deadline-server 接口设计」的反对是方向性的，v7 patch 2/7 还有两处实际编译错误，ext_server 接口是否一并纳入未定。

*blocking_issues*：① Peter 反对在 rt-on-deadline-server 方案理清前把现有 debugfs 接口固化到 sysfs，尚未解决；② v7 patch 2/7 在 csky-allnoconfig 与 arm-allnoconfig 下编译错误（`sched_rt_global_validate` 隐式声明）；③ procfs 是否继续做 RT_GROUP 校验与回滚（Juri 倾向删除、v7 选择保留并扩展）未达成一致；④ ext_server sysfs 是否纳入本系列或后续系列未定；⑤ DL sysfs 保持 `_us` 与是否统一 `_ns` 未获维护者最终确认。*next_action*：Sebastian 发出已备好的 v8（修复编译错误并简化接口校验），同时回应 Peter 对接口冻结时机的关切、决定 ext_server 补丁是否合并；Juri/Peter 就 debugfs→sysfs 的时机与单位达成结论；随后做 LTP `proc_sched_rt01` 验证与 tip/sched 收取评估。

## 效果评估

本日无新的 benchmark 或测试数据。系列本身属清理与接口整理（把 fair_server 从 debugfs 文档化到 sysfs、把 DL 准入从 proc 迁到 sysfs），未附性能数据；此前也未提供量化效果。v7 patch 4 的 warning 文本是效果落点：`!RT_GROUP_SCHED` 下写 proc 会首次打印迁移提示（文本含新 sysfs 路径）。lkp 编译失败属于构建结果而非性能数据。

## 我可以参与的点

- **testing**：在 `!RT_GROUP_SCHED` 下跑 LTP `proc_sched_rt01`，验证 proc 读写、镜像到 `/sys/kernel/sched/dl_{period,runtime}_us`、首次 warning 文本、`-1`/`0`/`EINVAL` 语义；并在 `!CONFIG_SYSFS` 与 32 位构建下验证参数与 proc 解析路径。
- **testing**：在 csky-allnoconfig / arm-allnoconfig / allnoconfig 下复现 v7 patch 2/7 的 `sched_rt_global_validate` 隐式声明编译错误（或验证 v8 修复），把 `make W=1` 结果回帖。
- **testing**：写 `/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns` 验证 offline rq、runtime > period、runtime=0、period 上下限，并与 debugfs `/sys/kernel/debug/sched/fair_server/cpuX/*` 数值比对；在 sched_ext switch-all 负载下观察 ext server 是否需要对应旋钮。
- **review**：核对 v7 patch 2/7 中 `sched_dl_try_boundary()` 的 `GROUP_RT` 校验/回滚流程与 `sched_dl_global_validate()` 的错误路径（是否存在半更新/锁序问题），以及 patch 3/7 kobject 内嵌 rq 的 sysfs 生命周期。
- **discussion**：在列表就 Peter 的「接口冻结时机」与 Juri 的「procfs/sysfs 一致化」给出用户/发行版侧反馈（是否有人依赖 debugfs 路径、是否需要 `_us` 兼容），帮助收敛 ext_server 与 fair_server 是否同批迁移。

## 参考链接

- v7 cover: https://lore.kernel.org/all/20261214-sched_dl-v7-0-7f8335bb9521@linutronix.de/
- v7 patch 4/7: https://lore.kernel.org/all/20261214-sched_dl-v7-4-7f8335bb9521@linutronix.de/
- v6 cover（旧）: https://lore.kernel.org/all/20261211-sched_dl-v6-0-0ccc98cd8c98@linutronix.de/
- v5 cover（旧）: https://lore.kernel.org/all/20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de/
- Juri 对 v6 的评审（ext_server 提议）: https://lore.kernel.org/all/ayAi8h2b7k2cZ1m_@jlelli-thinkpadt14gen4.remote.csb/
- Peter 反对现在迁 sysfs: https://lore.kernel.org/all/20261215140421.GD2160990@noisy.programming.kicks-ass.net/
- Sebastian 称 v8 已备好: https://lore.kernel.org/all/20261215135710.no0iC4m5@linutronix.de/
- lkp 报 patch 2/7 编译错误（csky-allnoconfig）: https://lore.kernel.org/all/20261215205056.2i3ObrtC-lkp@intel.com/
- lkp 报 patch 2/7 编译错误（arm-allnoconfig）: https://lore.kernel.org/all/20261215211023.dGpgLg9P-lkp@intel.com/
- tip-bot commit / stable backport: 未获取到
