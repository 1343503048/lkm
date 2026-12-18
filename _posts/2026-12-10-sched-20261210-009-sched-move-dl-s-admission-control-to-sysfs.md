---
id: sched-20261210-009
date: '2026-12-10'
subject: 'sched: Move DL''s admission control to sysfs'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261209-sched_dl-v5-2-2a3fa8558f35@linutronix.de>
lore_url: https://lore.kernel.org/all/20261209-sched_dl-v5-2-2a3fa8558f35@linutronix.de/
authors:
- Sebastian Andrzej Siewior
maintainers_involved:
- Juri Lelli
current_version: v5
patch_series:
- version: v4
  msgid: <20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>
  date: '2026-11-23'
  summary: DL admission control 迁到 /sys/kernel/sched/dl_{period,runtime}_us，procfs
    保留镜像
  review_outcome: Juri 指出 sysfs 与 sysctl_sched_rt_* 不同步；兼容语义（镜像/只读视图/-EINVAL）讨论未定
- version: v5
  msgid: <20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>
  date: '2026-12-09'
  summary: 7 补丁：proc/sysfs 值双向一致、warning 重写、新增 fair_server per-CPU sysfs 与 ABI 文档、rebase
    tip/sched/core；patch 2/7 含 sched_dl_update_lock/sched_dl_try_boundary()
  review_outcome: 12-09 无人类 review；12-10 kernel test robot 报 sparc64/sh allmodconfig
    构建错误（deadline.c:4282 lockdep_assert_held），无作者回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - v5 patch 2/7 在 sparc64-allmodconfig 与 sh-allmodconfig 构建失败（deadline.c:4282 lockdep_assert_held，2
    errors）
  - v4 遗留的 sysfs/procfs 同步与 ABI 兼容语义是否在 v5 解决未获取到
  - 跨补丁单位/ABI 文档需统一；本日无维护者回复
  next_action: 作者修复构建错误并发出 v6/补丁，明确 procfs 兼容语义并收集 Juri 等维护者意见
contribution_opportunities:
- kind: testing
  description: 在 allmodconfig/allyesconfig 下跨架构与 lockdep/RT_GROUP_SCHED 组合编译，复现并验证构建修复
- kind: review
  description: 审 sched_dl_update_lock 加锁路径与 sched_domains_mutex 锁序及 lockdep_assert_held
    可用性
- kind: discussion
  description: 就 procfs 双向镜像 vs 只读视图 vs -EINVAL 表态并补充混用用例
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261124-013
- sched-20261209-008
tags:
- deadline
- rt_bandwidth
title: 'sched: Move DL''s admission control to sysfs'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>：Sebastian Andrzej Siewior 的 RT throttling/SCHED_DEADLINE 接口整理系列 v4 的 patch 2/6：把全局 SCHED_DEADLINE 准入控制从 `/proc/sys/kernel/sched_rt_{period,runtime}_us` 迁到稳定的 sysfs 接口（`/sys/kernel/sched/dl_{period,runtime}_us`），procfs 保留兼容并镜像到 sysfs。Juri Lelli 指出双向同步问题——写 sysfs 不会更新 `sysctl_sched_rt_*`，经 procfs 写一个旋钮会把另一个重置回过期的 sysctl 值（如先写 `dl_period_us=2000000` 再写 `sched_rt_runtime_us=-1`，period 又回到 1s）。双方就「procfs 是否应回显/双向同步」「是否在用过 sysfs 后让 proc 返回 -EINVAL」「`!RT_GROUP_SCHED` 下让 procfs 成为 sysfs 的只读视图」展开讨论，尚未定案。
- <a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>：**v5 发出（7 补丁，cover 与 1/7–7/7 全在 12-09 缓存）**，系列结构为：① `sched: Mark RT_GROUP_SCHED broken`；② `sched: Move DL's admission control to sysfs`（`/sys/kernel/sched/dl_period_us`、`dl_runtime_us`，保留 `_us` 语义，proc 与 sysfs 双向镜像、两处值保持一致，`!RT_GROUP_SCHED` 写 proc 会 warning）；③ `sched: Add sysfs files for the per-CPU fair_server knobs`（`/sys/kernel/sched/cpuX/fair_server_{period,runtime}_ns`）；④ `sched: Issue a warning for sysctl sched_rt_{period|runtime}_us on !RT_GROUP_SCHED`；⑤ `Documentation/sched: Drop the section enumeration in sched-deadline`；⑥ `Documentation/sched: Add fairserver to sched-deadline`；⑦ `Documentation/ABI: Add sysfs-kernel-sched`。v5 相对 v4 重写旧 proc 写入 warning 文案、让 proc 与 sysfs 值保持一致、文档编号改 `:ref:` 并新增 ABI 文件、rebase 到 `tip/sched/core`（`af472be82873`）；rcutorture 改动已移除（Joel Fernandes 独立重做）。12-09 缓存无人类 review。
- sched-20261210（今天）：**v5 的 patch 2/7 收到 kernel test robot 两个构建失败报告**。sparc64-allmodconfig（clang 20.1.8，base `af472be82873f9e0f184a44ec22aabb3a88c9577`）与 sh-allmodconfig（sh4-linux-gcc 16.2.0）都在 `kernel/sched/deadline.c:4282` 的 `lockdep_assert_held(sched_dl_update_lock);`（位于 `sched_dl_try_boundary()`）报 2 errors；sh 配置另有 `kernel/sched/rt.c:12: warning: 'max_rt_runtime' defined but not used`。本日无作者回复或新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>）该补丁源自作者从 v2（2026-11-10）、v3（2026-11-13 的 8 补丁系列）一路迭代的 RT throttling 清理路线：自 v6.12 起写 `-1` 到 `/proc/sys/kernel/sched_rt_runtime_us` 已不能真正关闭 RT throttling（该机制被 fair_server 这个 SCHED_DEADLINE server 接管），而全局 DL 资源控制（SCHED_DEADLINE admission control）仍与 RT 共用这两个全局 sysctl；`CONFIG_RT_GROUP_SCHED` 启用时该 proc 文件还会卡死，导致 DL 准入控制只能靠写 `-1` 禁用。作者的方案是把 DL 准入控制搬到 `/sys/kernel/sched/dl_{period,runtime}_us`，procfs 的 `sched_rt_{period,runtime}_us` 作为兼容入口镜像到 sysfs（而非删除，因删除会让 LTP `proc_sched_rt01` 等现有用户失败）。

此前 Juri 指出的具体缺陷：`sched_rt_handler()` 的 procfs 写入路径会把两个值一起传给 `sched_dl_try_boundary()`，但写 sysfs 文件时不会同步更新 `sysctl_sched_rt_{period,runtime}`。于是先写 sysfs 把 `dl_period_us` 设为 2000000，再经 procfs 写 `sched_rt_runtime_us = -1`，准入控制虽按预期关闭，但 `sysctl_sched_rt_period` 仍是旧的 1000000、period 被重置回 1s。

<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a> 中 v5 已针对 v4 的同步问题调整：proc 与 sysfs 更新变为双向镜像、两处值保持一致，`!RT_GROUP_SCHED` 下写旧 proc 会产生 warning；同时 v5 保持 `sysctl_sched_rt_{period|runtime}` 仅在 `RT_GROUP_SCHED` 下参与 RT group throttling。此前 v4 中 Juri 担心的「procfs 写一个旋钮把另一个重置回过期 `sysctl_sched_rt_*`」在 v5 中以值一致的目标回应（具体实现细节在 20261210 缓存中未展开）。今天的构建失败表明 v5 的 `sched_dl_try_boundary()` 在部分配置/架构下 `lockdep_assert_held(sched_dl_update_lock)` 无法编译通过（报告列出 sparc64-allmodconfig clang 与 sh-allmodconfig GCC 两种配置，均在该行产生 2 errors；具体错误原因输出未在缓存消息中给出完整前因，只显示 lockdep_assert_held 宏展开路径与 `kernel/sched/deadline.c:4282`）。这阻塞了 v5 系列进入任何自动构建/测试（0-day CI）或合并流程。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>）patch 2（v4 中为 2/6，v5 中为 2/7）把 `global_rt_period()`/`global_rt_runtime()` 替换为 `sysfs_dl_period`/`sysfs_dl_runtime`，暴露 `/sys/kernel/sched/dl_{runtime,period}_us`，并从 `sched_rt_handler()` 移除 `sched_domains_mutex` 与 `rebuild_sched_domains()`；procfs 写入继续可用并被镜像到 sysfs 接口（作者回帖：「The DL bits are mirror to the sysfs interface in case you ignore the warning and keep using proc」）。

v4 讨论中的处理方向（均未落成补丁）：Sebastian 提出可让 sysfs 值也出现在 proc、或让 proc 接口在 sysfs 被使用过之后对 read/write 返回 `-EINVAL`、或保留 `!RT_GROUP_SCHED` 下 procfs 作为 sysfs 状态的视图（`sysctl_sched_rt_*` 只留给 `RT_GROUP_SCHED`，该 config 已标 BROKEN）；Juri 担心 sysadmin 先用新接口配好、稍后旧应用又用旧接口改掉，对「用过 sysfs 后 proc 返回 -EINVAL」持疑（行为不可见且可能让 LTP `proc_sched_rt01` 时过时不过），倾向 procfs 只读视图/单向镜像。

**v5 patch 2/7 的结构与设计（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a> 与 robot 报告）**：`sched: Move DL's admission control to sysfs` 把 DL 全局准入控制的 period/runtime 迁到 `/sys/kernel/sched/dl_period_us`、`dl_runtime_us`，保留原有 `_us` 语义（cover 注明可改 ns 但暂保留）；proc 与 sysfs 的更新双向镜像、两处值保持一致；`!CONFIG_RT_GROUP_SCHED` 下写旧 proc 会产生 warning。robot 报告中的 v5 2/7 diff 可见：在 `kernel/sched/deadline.c` 定义 `DEFINE_MUTEX(sched_dl_update_lock);` 与 `int sched_dl_try_boundary(int runtime, int period)`：

```c
DEFINE_MUTEX(sched_dl_update_lock);
int sched_dl_try_boundary(int runtime, int period)
{
	u64 runtime_ns, period_ns;
	int ret;

	lockdep_assert_held(sched_dl_update_lock);
	if (runtime) {
		if (runtime < 0)
			runtime_ns = RUNTIME_INF;
		else
			runtime_ns = (u64)runtime * NSEC_PER_USEC;
	} else {
		runtime_ns = sysfs_dl_runtime;
	}
	...
	sched_domains_mutex_lock();
	ret = sched_dl_global_validate(runtime_ns, period_ns);
	...
	rebuild_sched_domains();
	return 0;
}
```

`lockdep_assert_held(sched_dl_update_lock)` 位于函数开头 `kernel/sched/deadline.c:4282`，为 robot 报告的两个 config 的共同报错点。robot 报告同时显示 sh-allmodconfig 中 `kernel/sched/rt.c:12:18: warning: 'max_rt_runtime' defined but not used [-Wunused-const-variable=]`（非错误，但也是 W=1 构建中的警告）。

## 版本演进与当前进展

*current_version: v5（2026-12-09，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`，7 补丁）*。

- v2（2026-11-10）/ v3（2026-11-13，8 补丁）：RT throttling 清理路线早期迭代。
- v4（2026-11-23，`<20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de>`，6 补丁系列 patch 2/6）：迁移 sysfs + procfs 镜像；Juri 指出双向同步 bug 与兼容性疑问，讨论多种兼容语义未定（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-013-sched-move-dl-s-admission-control-to-sysfs.html">sched-20261124-013</a>）。
- v5（2026-12-09，7 补丁，`<20261209-sched_dl-v5-0-2a3fa8558f35@linutronix.de>`）：proc/sysfs 值一致、warning 重写、文档 `:ref:`、新增 ABI 文档、rebase 到 `tip/sched/core`；rcutorture 改动移除（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>）。
- 2026-12-09：v5 7 补丁发出，无人类 review（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>）。
- **2026-12-10（今天）**：kernel test robot 两次报告 v5 2/7 的 `sparc64-allmodconfig`（clang 20.1.8）与 `sh-allmodconfig`（GCC 16.2.0）构建错误（2 errors，`kernel/sched/deadline.c:4282` `lockdep_assert_held(sched_dl_update_lock)`），base `af472be82873f9e0f184a44ec22aabb3a88c9577`（来自 robot 邮件），patch link 为 v5 2/7；无作者回复、无 v6。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：v4 阶段指出 sysfs 写入不更新 `sysctl_sched_rt_*` 导致 procfs 后续写入用过期值覆盖另一旋钮；追问旧应用与 sysadmin 混用新旧接口的兼容性；明确「I'm not convinced」对「sysfs 用过即让 proc 返回错误」，倾向 `!RT_GROUP_SCHED` 下 procfs 成为 `sysfs_dl_*` 状态视图。本日缓存未见 Juri 对 v5 构建错误的回复。
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：v4 阶段澄清镜像初衷、提出多种兼容备选并愿意做双向镜像；v5 2/7 新增 `sched_dl_update_lock` 与 `sched_dl_try_boundary()`（从 robot 报告的 diff 可见），但本日缓存未见作者回应构建错误。
- **kernel test robot（自动测试）**：12-10 报告 v5 2/7 的 sparc64-allmodconfig、sh-allmodconfig 两个构建错误（含 `lockdep_assert_held(sched_dl_update_lock)` 展开报错）与 sh 下 `max_rt_runtime` unused warning；按 robot 格式提示可在修复 commit 加 `Reported-by`/`Closes`。
- 无 NAK；但 v5 当前有构建失败，且 v4 时期 ABI 兼容语义讨论尚未在缓存中看到最终结论。

## 合入评估

*likelihood=low*。v5 2/7 目前无法通过 0-day 的 sparc64/sh allmodconfig 构建（两个 config 均报 error），必须先修复 `sched_dl_try_boundary()` 中 `lockdep_assert_held(sched_dl_update_lock)` 的构建错误；同时 v4 遗留的 procfs/sysfs 兼容语义（双向同步、`-EINVAL`、只读视图）是否已在 v5 收敛未在缓存中获取到，且需要 Juri 与 cpufreq/Rafael 等维护者确认。

*blocking_issues*：
- v5 patch 2/7 在 sparc64-allmodconfig 与 sh-allmodconfig 构建失败（`kernel/sched/deadline.c:4282` `lockdep_assert_held(sched_dl_update_lock)`，2 errors）；
- v5 已把 proc/sysfs 值改为一致并重写 warning（<a class="article-ref" href="/lkm/2026/12/09/sched-20261209-008-sched-rt-throttling-cleanup-and-a-bit-of-documentation.html">sched-20261209-008</a>），但人类维护者尚未对 v5 表态；
- 跨 2/7、3/7 等补丁的单位/ABI 文档需统一；
- 本日缓存无维护者回复（Juri 未表态 v5）。

*next_action*：作者修复构建错误（可能涉及 `lockdep_assert_held` 在无 lockdep 配置下的宏可用性/头文件包含或条件编译），发出 v6 或补丁；在 v5/v6 cover 中明确 procfs 兼容语义并收集 Juri 等维护者意见。

## 效果评估

无性能数据；属接口/ABI 整理。此前 v4 的可复现缺陷：写 `dl_period_us=2000000` 后写 `sched_rt_runtime_us=-1` 会把 period 重置回旧 `sysctl_sched_rt_period`（1000000）。本日机器人报告为构建失败（正确性验证），无性能数字；`sh-allmodconfig` 的 `max_rt_runtime` unused warning 为日志噪音/清理项。

## 我可以参与的点

- **testing**：在 `allmodconfig`/`allyesconfig` 下跨架构（sparc64、sh、arm、x86，`lockdep` 开/关、`CONFIG_RT_GROUP_SCHED` 开/关）编译 v5/v6，复现并验证修复，同时把 robot 的 `Closes`/`Reported-by` 需求整理给作者。
- **review**：审 `sched_dl_update_lock` 的加锁路径——`sched_dl_try_boundary()` 要求先持该锁与 `sched_domains_mutex_lock()` 的锁序、sysfs store 与 proc handler 的调用点是否都满足 `lockdep_assert_held`；核对 `max_rt_runtime` unused 是否可删。
- **discussion**：在列表上就 procfs 兼容语义（双向镜像 vs 只读视图 vs 报错）表态，并补充「sysadmin 混用新旧接口」的用例测试结果，帮助 Juri 与作者收敛。

## 参考链接

- v5 2/7 补丁（robot 报告的 patch link）: https://lore.kernel.org/all/20261209-sched_dl-v5-2-2a3fa8558f35@linutronix.de/
- robot sparc64-allmodconfig 报告: https://lore.kernel.org/all/20261210173208.cgEj7nJe-lkp@intel.com/
- robot sh-allmodconfig 报告: https://lore.kernel.org/all/20261210190818.PfCDaIOc-lkp@intel.com/
- v4 patch 2/6（历史）: https://lore.kernel.org/all/20261123-sched_dl-v4-2-d523e4d960d3@linutronix.de/
- Juri 指出同步问题（历史）: https://lore.kernel.org/all/awU9KmFsbiyvbcOr@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 回应（历史）: https://lore.kernel.org/all/20261124075332.nZysJRfS@linutronix.de/
- Juri 不认同 -EINVAL 并提只读视图（历史）: https://lore.kernel.org/all/awVvOGe-RwmLCqDv@jlelli-thinkpadt14gen4.remote.csb/
- tip-bot commit: 未获取到
- stable backport: 未获取到
