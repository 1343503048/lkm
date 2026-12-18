---
id: sched-20261210-012
date: '2026-12-10'
subject: 'sched/cputime: Fix leaked and duplicated vtime at switch and fork'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261210144948.361872-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261210144948.361872-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261210144948.361872-1-keisuke.nishimura@inria.fr>
  date: '2026-12-10'
  summary: vtime_task_switch_generic() 切换出去时 flush 并清零 pending utime/stime/gtime；copy_process()
    清零新任务 vtime pending 值，修 fork 重复与 switch 丢失
  review_outcome: v1 刚发出，本日缓存无 review
upstream_commit: null
fixes_commit: 2a42eb9594a1
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 尚无 sched/cputime 相关维护者 review
  - '未带 Cc: stable，是否需回合 stable 待定'
  - 仅在 QEMU/KVM nohz_full vCPU + cgroup v2 场景验证，其它 vtime 配置/架构未测
  next_action: 等待维护者评审；补充 VIRT_CPU_ACCOUNTING_GEN 各路径影响分析并按意见决定 stable 标签
contribution_opportunities:
- kind: testing
  description: 在不同 vtime 配置/HZ/架构下跑短命子进程负载，对比 /proc、getrusage(RUSAGE_CHILDREN)、cgroup
    cpu.stat 与 GNU time，并确认 spawn 吞吐无回退
- kind: review
  description: 核对 switch flush 与 __vtime_account_kernel 是否重复计 kcpustat，及 copy_process
    清零遗漏/回滚路径
- kind: discussion
  description: '确认是否加 Cc: stable，并说明与 cputime softirq preemption 修复的相互影响'
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- cfs
title: 'sched/cputime: Fix leaked and duplicated vtime at switch and fork'
layout: article
---

## TL;DR
Keisuke Nishimura（INRIA）发单补丁修 generic vtime 在 context switch 与 fork 时的记账错误：低于 `TICK_NSEC` 的 CPU 时间会暂存在 `task_struct->vtime`，fork 时子进程继承父进程尚未 flush 的 vtime 并被重复计账；同时 task switch 时 prev 的 pending vtime 没有计入 CPU 的 kcpustat，在 exit 时被丢弃。fork 的重复与 exit 的丢失效应相反、可部分抵消；而当已记账 system time 为 0 时 `cputime_adjust()` 会把全部 runtime 当作 user time，大量短命子进程因此把 children 时间偏向 user time。修法是在 `vtime_task_switch_generic()` 切换出去时 flush pending vtime（`account_user_time`/`account_system_index_time(CPUTIME_SYSTEM)`/`account_guest_time`）并清零，同时在 `copy_process()` 中把新任务的 `vtime.utime/stime/gtime` 清零。作者给出 UnixBench 与 GNU coreutils 测试数据：打补丁后 GNU `time` 的 user/system 与 cgroup v2 `cpu.stat` 一致，吞吐基本不变；带 `Fixes: 2a42eb9594a1`。属新系列 v1，暂无 review。

## 背景与问题
在 generic vtime 实现下，不足一个 tick 的 CPU 时间暂存在 `task_struct->vtime`（`utime`/`stime`/`gtime`），等条件满足再 flush 到 task 与 CPU 统计。作者指出两点缺陷（并引用此前讨论 [1]）：

- **fork 重复计账**：`copy_process()` 只初始化 `vtime.seqcount`、`starttime`、`state`，未清零 `utime/stime/gtime`，子进程继承父进程的 pending vtime，之后父、子各自 flush，使同一段 CPU 时间被计两次。
- **switch 丢失**：`vtime_task_switch_generic()` 在切换出去时只调用 `__vtime_account_kernel(prev, vtime)`（或 idle 记账），不把 `vtime->utime/stime/gtime` 中已有 pending 值计入 CPU 的 kcpustat；这些值留在 `prev->vtime` 中，直到 exit 时被丢弃。

作者说明 fork 的重复与 exit 的丢弃在总量上相反、可部分抵消，因此问题不易从总 CPU 时间看出；但当已记账 system time 为 0（例如 pending vtime 已被丢弃）时，`cputime_adjust()` 会依据 user/system 比例把全部 runtime 归为 user time。于是大量短命子进程（常无 tick 记账就退出）的 children cputime 会系统性偏向 user time。用户看到的是 `time`/`getrusage(RUSAGE_CHILDREN)`/`/proc` 中 system 与 user 分布与真实不符（与 cgroup v2 `cpu.stat` 不一致）。

## 技术方案
单补丁（2 files，+13/−0）：

- **`kernel/sched/cputime.c`**（`vtime_task_switch_generic()`，+12）：在原有 `__vtime_account_kernel(prev, vtime)`（或 `__vtime_account_idle`）之后、`vtime->state = VTIME_INACTIVE; vtime->cpu = -1` 之前，增加：

  ```c
  +	if (vtime->utime) {
  +		account_user_time(prev, vtime->utime);
  +		vtime->utime = 0;
  +	}
  +	if (vtime->stime) {
  +		account_system_index_time(prev, vtime->stime, CPUTIME_SYSTEM);
  +		vtime->stime = 0;
  +	}
  +	if (vtime->gtime) {
  +		account_guest_time(prev, vtime->gtime);
  +		vtime->gtime = 0;
  +	}
  ```

  即在切换任务出去时把所有 pending vtime flush 到任务与 CPU 统计，确保其成为 inactive 之前所有执行期累计时间都已记账。
- **`kernel/fork.c`**（`copy_process()`，+1）：在 generic vtime 初始化段新增 `p->vtime.utime = p->vtime.stime = p->vtime.gtime = 0;`，使新任务不再继承父进程的 pending vtime。

设计取舍：选择在 switch 时 flush 而非仅修 fork，使 pending vtime 不会跨任务生命周期丢失；同时清零子任务 pending 值消除重复来源。`Fixes: 2a42eb9594a1 ("sched/cputime: Accumulate vtime on top of nsec clocksource")`；无 Cc stable（缓存中补丁未见 Cc stable）。作者声明该 bug 通过验证与随机测试发现，并用 coding agents 协助编写补丁。

## 版本演进与当前进展
*current_version: v1（2026-12-10，`<20261210144948.361872-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-10（今天）：v1 发出，带完整 commit message、UnixBench/coreutils 测试表与 `Fixes`；本日缓存未见任何 review、无后续版本。

## Maintainer 意见与讨论焦点
本日缓存暂无任何维护者或 reviewer 回复（sched/cputime 相关维护者/test 人员均未表态）；无 NAK。潜在评审焦点（尚无邮件讨论）：① `vtime_task_switch_generic()` 中直接调用 `account_user_time()`/`account_system_index_time()` 是否与 task switch 路径已有的 kcpustat 记账有重复，以及在 `CONFIG_VIRT_CPU_ACCOUNTING_GEN` 与 `sched_clock` 变化时的边界；② 是否需要 `Cc: stable`；③ 仅修 fork 分配与 switch flush 是否覆盖所有 pending vtime 产生点（如 `vtime_account_idle` 路径与 `vtime_user_enter/exit`）。是否有人反对目前未获取到。

## 合入评估
*likelihood=medium*。根因定位明确（fork 继承 pending vtime + switch 不 flush），修复小且自洽，附 `Fixes` 与跨 UnixBench/coreutils 的对比数据；但 v1 尚无任何 review，且改动涉及 generic vtime 与 kcpustat 记账语义、需确认不会引入重复记账或影响 RT/idle 统计。*blocking_issues*：① 尚无 sched/cputime 相关维护者 review；② 未带 `Cc: stable`（是否应回合并入 stable 待定）；③ 测试仅在 QEMU/KVM guest 的 nohz_full vCPU、cgroup v2 cpuset 隔离场景与 tmpfs 上完成，未覆盖其它 vtime 配置/架构。*next_action*：等待 Peter Zijlstra 等维护者/相关 reviewer 评审；作者可补充 `CONFIG_VIRT_CPU_ACCOUNTING_GEN` 各路径分析与是否影响实时任务统计的说明；按意见决定是否加 stable 标签。

## 效果评估
作者在 QEMU/KVM guest 上用 UnixBench（spawn、shell1）与 GNU coreutils 9.5 测试套件（`make -j1 check-TESTS`，tmpfs）测量，工作负载运行在 nohz_full vCPU、隔离 cgroup v2 cpuset partition，结果为 5 次运行均值（吞吐 spawn 为 lps、shell1 为 lpm，coreutils 最后一列为套件 wall time）：

| 工作负载 | 内核 | GNU time user | GNU time sys | cgroup v2 cpu.stat user | cgroup v2 cpu.stat system | 吞吐/Wall |
|---|---|---|---|---|---|---|
| spawn | Before | 21.30s | 8.69s | 6.91s | 23.09s | 12701 lps |
| spawn | Patch | 6.85s | 23.14s | 6.84s | 23.16s | 12391 lps |
| shell1 | Before | 46.84s | 13.15s | 30.06s | 29.94s | 13166 lpm |
| shell1 | Patch | 29.93s | 30.06s | 29.93s | 30.07s | 13248 lpm |
| coreutils | Before | 36.48s | 16.72s | 24.55s | 29.64s | 88.22s |
| coreutils | Patch | 24.27s | 28.67s | 24.66s | 29.26s | 87.99s |

作者结论：GNU time 中 user+sys 在两内核上基本相同；修复前大部分 system time 被计成 user time，修复后 GNU time 与 cgroup v2 `cpu.stat` 一致。吞吐在噪声范围（spawn 12701→12391 lps 约 -2.4%，shell1 13166→13248 lpm 基本持平，coreutils 88.22→87.99s）——spawn 的吞吐变化未见作者解释，可能为噪声或额外记账开销，需谨慎看待为定性结论。

## 我可以参与的点
- **testing**：在 tick-based/full vtime 与 generic vtime 不同配置（`CONFIG_VIRT_CPU_ACCOUNTING_GEN=y` vs tick、nohz_full 开/关、x86/arm64 不同 HZ）下跑 spawn/shell1 与自定义短命子进程测试，对比 `/proc/<pid>/stat`、`getrusage(RUSAGE_CHILDREN)`、cgroup v2 `cpu.stat` 与 GNU time，验证 user/system 一致且无重复记账；测量 spawn 吞吐是否真有回退。
- **review**：核对 `vtime_task_switch_generic()` flush 的三个调用（`account_user_time`/`account_system_index_time`/`account_guest_time`）与原有 `__vtime_account_kernel` 是否可能在 idleness/guest 路径重复计入 kcpustat；审阅 `copy_process()` 清零是否遗漏 `vtime.starttime`/state 之外的字段，以及 fork/fork 失败回滚路径。
- **discussion**：在列表上确认是否应为该修复加 `Cc: stable`（`Fixes: 2a42eb9594a1`），并说明其与 <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-013-sched-cputime-account-for-softirq-preemption-on-preempt-rt.html">sched-20261202-013</a>（cputime softirq preemption PREEMPT_RT）是否相互影响。

## 参考链接
- v1 补丁: https://lore.kernel.org/all/20261210144948.361872-1-keisuke.nishimura@inria.fr/
- 作者引用的此前讨论 [1]: https://lore.kernel.org/all/YzQB8afi2rCPvuC1@hirez.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
