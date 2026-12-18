---
id: sched-20261215-009
date: '2026-12-15'
subject: 'sched/cputime: Fix leaked and duplicated vtime at switch and fork'
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: <20261210144948.361872-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261210144948.361872-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Frederic Weisbecker
current_version: v1
patch_series:
- version: v1
  msgid: <20261210144948.361872-1-keisuke.nishimura@inria.fr>
  date: '2026-12-10'
  summary: vtime_task_switch_generic() 切换出去时 flush 并清零 pending utime/stime/gtime；copy_process()
    清零新任务 vtime pending 值，修 fork 重复与 switch 丢失
  review_outcome: 12-10 无 review；12-15 Frederic 要求拆成 fork 与 exit/switch 两个补丁，未反对方向
upstream_commit: null
fixes_commit: 2a42eb9594a1
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 按 Frederic 要求把 fork 与 switch/exit 拆成两个补丁（尚未发 v2）
  - 拆分后各补丁的 changelog/Fixes/是否 Cc stable 需明确
  - 尚无维护者对拆分后补丁的技术确认
  - 测试仅在 QEMU/KVM nohz_full vCPU + cgroup v2 场景，其它 vtime 配置/架构未测
  - 与 sched/cputime tick 记账系列的相互影响未在 changelog 说明
  next_action: Keisuke 按意见拆成两个补丁重发 v2 并补 Fixes/Cc stable；Frederic 继续评审，必要时补 VIRT_CPU_ACCOUNTING_GEN
    各路径影响分析
contribution_opportunities:
- kind: testing
  description: 不同 vtime 配置/HZ/架构跑短命子进程负载，对比 /proc、getrusage(RUSAGE_CHILDREN)、cgroup
    cpu.stat 与 GNU time，确认 spawn 吞吐无回退
- kind: review
  description: 核对拆分后 switch flush 是否与 __vtime_account_kernel 重复计 kcpustat、copy_process
    清零覆盖所有初始化与回滚路径
- kind: discussion
  description: 确认拆分后是否各自 Cc stable 及 switch flush 对 kcpustat 记账一致性影响是否需额外验证
- kind: review
  description: '与 sched/cputime: Account the whole tick 系列交叉核对 cputime.c 记账边界'
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261210-012
tags:
- cfs
title: 'sched/cputime: Fix leaked and duplicated vtime at switch and fork'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-012-sched-cputime-fix-leaked-and-duplicated-vtime-at-switch-and.html">sched-20261210-012</a>：Keisuke Nishimura（INRIA）发单补丁修 generic vtime 在 context switch 与 fork 时的记账错误——低于 `TICK_NSEC` 的 CPU 时间会暂存在 `task_struct->vtime`，fork 时子进程继承父进程尚未 flush 的 vtime 并被重复计账；同时 task switch 时 prev 的 pending vtime 没有计入 CPU 的 kcpustat，在 exit 时被丢弃。fork 的重复与 exit 的丢失效应相反、可部分抵消；而当已记账 system time 为 0 时 `cputime_adjust()` 会把全部 runtime 当作 user time，大量短命子进程因此把 children 时间偏向 user time。修法是在 `vtime_task_switch_generic()` 切换出去时 flush pending vtime（`account_user_time`/`account_system_index_time(CPUTIME_SYSTEM)`/`account_guest_time`）并清零，同时在 `copy_process()` 中把新任务的 `vtime.utime/stime/gtime` 清零。作者给出 UnixBench 与 GNU coreutils 测试数据：打补丁后 GNU `time` 的 user/system 与 cgroup v2 `cpu.stat` 一致，吞吐基本不变；带 `Fixes: 2a42eb9594a1`。属新系列 v1，暂无 review。
- sched-20261215（今天）：**Frederic Weisbecker（cputime 维护者）首次回复**，指出 fork 重复计账与 switch/exit 丢失「are two different issues」，要求**把 fork/exit 的修法拆成两个补丁**（「Those are two different issues, can you split fork/exit fixes in two patches?」），以便独立评审与回退；未对整体方向表示反对，也未给出其他技术意见。作者尚未回复，未发 v2。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-012-sched-cputime-fix-leaked-and-duplicated-vtime-at-switch-and.html">sched-20261210-012</a>）在 generic vtime 实现下，不足一个 tick 的 CPU 时间暂存在 `task_struct->vtime`（`utime`/`stime`/`gtime`），等条件满足再 flush 到 task 与 CPU 统计。作者指出两点缺陷（并引用此前讨论 [1]）：

- **fork 重复计账**：`copy_process()` 只初始化 `vtime.seqcount`、`starttime`、`state`，未清零 `utime/stime/gtime`，子进程继承父进程的 pending vtime，之后父、子各自 flush，使同一段 CPU 时间被计两次。
- **switch 丢失**：`vtime_task_switch_generic()` 在切换出去时只调用 `__vtime_account_kernel(prev, vtime)`（或 idle 记账），不把 `vtime->utime/stime/gtime` 中已有 pending 值计入 CPU 的 kcpustat；这些值留在 `prev->vtime` 中，直到 exit 时被丢弃。

作者说明 fork 的重复与 exit 的丢弃在总量上相反、可部分抵消，因此问题不易从总 CPU 时间看出；但当已记账 system time 为 0（例如 pending vtime 已被丢弃）时，`cputime_adjust()` 会依据 user/system 比例把全部 runtime 归为 user time。于是大量短命子进程（常无 tick 记账就退出）的 children cputime 会系统性偏向 user time。用户看到的是 `time`/`getrusage(RUSAGE_CHILDREN)`/`/proc` 中 system 与 user 分布与真实不符（与 cgroup v2 `cpu.stat` 不一致）。

今天 Frederic 的反馈把问题域明确为**两个可独立处理的缺陷**：fork 时子进程继承父进程 pending vtime 的重复计账，以及 switch 时 pending vtime 未计入 CPU kcpustat 且 exit 丢弃造成的丢失；他要求分开提交补丁。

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
- 设计取舍：选择在 switch 时 flush 而非仅修 fork，使 pending vtime 不会跨任务生命周期丢失；同时清零子任务 pending 值消除重复来源。`Fixes: 2a42eb9594a1 ("sched/cputime: Accumulate vtime on top of nsec clocksource")`；无 Cc stable（缓存中补丁未见 Cc stable）。作者声明该 bug 通过验证与随机测试发现，并用 coding agents 协助编写补丁。

**今天 Frederic 要求的结构调整**：把上述单补丁拆为两个独立补丁——① fork 修复（`copy_process()` 清零新任务 vtime pending 值），② switch/exit 修复（`vtime_task_switch_generic()` 在切换出去时 flush pending vtime 到任务与 kcpustat）；理由是「两个不同问题」。拆分后的具体补丁内容尚未出现在本日缓存中。

## 版本演进与当前进展

*current_version: v1（2026-12-10，`<20261210144948.361872-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-12-10）：单补丁发出，本日缓存无 review（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-012-sched-cputime-fix-leaked-and-duplicated-vtime-at-switch-and.html">sched-20261210-012</a>）。
- **2026-12-15（今天）**：Frederic Weisbecker 回复，要求把 fork/exit 两个问题拆成两个补丁（其余未改）；作者无回复，未发 v2。
- 本日无测试结论变化，也无新的 review 意见。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（cputime 维护者）**：今天唯一的回复，全文意见为「Those are two different issues, can you split fork/exit fixes in two patches?」——要求拆分为 fork 修复与 exit/switch 修复两个补丁；未反对方向、未提及其他代码问题，态度是条件性推进（拆分后可继续评审）。
- **作者 Keisuke Nishimura**：尚未回复 Frederic 的拆分要求，也未给出拆分后的补丁。
- **争议与未解决点**：① 拆分粒度/顺序（fork 与 exit/switch 两个补丁是否各自带 `Fixes: 2a42eb9594a1`、是否都需 Cc stable）；② 是否希望把 flush 拆成独立问题以分别评估对 kcpustat 的影响（fork 修复不影响 kcpustat，switch flush 会改变 kcpustat 记账）；③ 原补丁未带 Cc stable，是否回退 stable 未定；④ 测试面窄（仅 QEMU/KVM nohz_full vCPU + cgroup v2 场景，其它 vtime 配置/架构未测）。

## 合入评估

*likelihood=medium*。问题分析清楚、带 `Fixes:` 且有对比数据，维护者 Frederic 已开始回复（未拒绝），但当前唯一待办就是按维护者要求拆分为两个补丁并发 v2；拆分完成前无法继续推进。

*blocking_issues*：① 按 Frederic 要求把 fork 与 switch/exit 拆成两个补丁（尚未发 v2）；② 拆分后各补丁的 changelog/`Fixes`/是否 Cc stable 需明确；③ 尚无维护者对拆分后补丁的技术确认；④ 测试仅在 QEMU/KVM nohz_full vCPU + cgroup v2 场景验证，其它 vtime 配置/架构未测；⑤ 与 cputime tick 记账系列（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261215-008</a>）的相互影响未在 changelog 中说明。*next_action*：Keisuke 按意见拆成两个补丁并重发 v2，补充 `Fixes` 与必要的 Cc stable；Frederic 继续评审，必要时补 VIRT_CPU_ACCOUNTING_GEN 各路径影响分析。

## 效果评估

沿用作者 v1（<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-012-sched-cputime-fix-leaked-and-duplicated-vtime-at-switch-and.html">sched-20261210-012</a>）给出的实测数据（本日无新数据）：UnixBench（spawn/shell1）与 GNU coreutils 9.5 `make -j1 check-TESTS` on tmpfs 在 QEMU/KVM guest 的 nohz_full vCPU、isolated cgroup v2 cpuset partition 上，每组 5 次平均：

```
                    GNU time        cgroup v2 cpu.stat
Workload  Kernel    user      sys      user    system   Throughput/Wall
spawn     Before  21.30s    8.69s     6.91s    23.09s         12701 lps
          Patch    6.85s   23.14s     6.84s    23.16s         12391 lps
shell1    Before  46.84s   13.15s    30.06s    29.94s         13166 lpm
          Patch   29.93s   30.06s    29.93s    30.07s         13248 lpm
coreutils Before  36.48s   16.72s    24.55s    29.64s            88.22s
          Patch   24.27s   28.67s    24.66s    29.26s            87.99s
```

要点：打补丁后 GNU `time` 的 user/system 与 cgroup v2 `cpu.stat` 一致（此前大量 system 被误计为 user），吞吐基本不变（spawn -2.4%、shell1 +0.6%、coreutils wall 88.22→87.99s）。

## 我可以参与的点

- **testing**：在不同 vtime 配置（VIRT_CPU_ACCOUNTING_GEN、TICK_CPU_ACCOUNTING、nohz 开/关）、HZ 与架构（x86/arm64/powerpc）上跑短命子进程负载，对比 `/proc`、`getrusage(RUSAGE_CHILDREN)`、cgroup `cpu.stat` 与 GNU `time`，并确认 spawn 吞吐无回退，把结果回帖支持 v2。
- **review**：核对拆分后两个补丁的独立正确性——`vtime_task_switch_generic()` 的 flush 是否与 `__vtime_account_kernel()` 重复计 kcpustat、`copy_process()` 清零是否覆盖所有 vtime 状态初始化路径与错误回滚路径。
- **discussion**：在列表回应 Frederic 的拆分要求之外，确认拆分后是否希望各自 Cc stable、以及 switch flush 对 kcpustat 总量（idle/task 记账一致性）的影响是否需要额外验证。
- **review**：检查拆分是否影响与 `sched/cputime: Account the whole tick to the task it hits`（<a class="article-ref" href="/lkm/2026/12/15/sched-20261215-008-sched-cputime-account-the-whole-tick-to-the-task-it-hits.html">sched-20261215-008</a>）的交互，两系列同时修改 `kernel/sched/cputime.c` 的任务/CPU 记账边界，可交叉核对。

## 参考链接

- v1 patch: https://lore.kernel.org/all/20261210144948.361872-1-keisuke.nishimura@inria.fr/
- Frederic 要求拆分（今天）: https://lore.kernel.org/all/ayE9zh6vO4_Kd-4l@localhost.localdomain/
- 原讨论链接（补丁中引用）: https://lore.kernel.org/all/YzQB8afi2rCPvuC1@hirez.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
