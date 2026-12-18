# sched/cputime: Account the whole tick to the task it hits

## TL;DR

Keisuke Nishimura 发 RFC 系列（2 补丁，本日缓存收到 1/2）修 tick-based CPU 时间记账偏差：自 commit `96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")` 起，dyntick-idle 之后第一个 tick 会把它周期中已由 precise idle accounting 记账的部分从 tick idle 中剔除（对 `/proc/stat` 正确），但执行任务的记账路径也一并丢掉了这部分时间，造成任务 CPU 时间系统性偏低，影响 ITIMER_PROF、RLIMIT_CPU、taskstats、BSD process accounting 等使用原始值（不按 `sum_exec_runtime` 缩放）的接口。patch 1/2 改为把整个 tick 周期记到被 tick 命中的任务上，只从 `/proc/stat` 的 CPU time 中剔掉 overlap（`kernel/sched/cputime.c` +46/-24，`account_task_tick_overlap()`）；在 QEMU/KVM（HZ=250、NO_HZ_IDLE、TICK_CPU_ACCOUNTING、IRQ_TIME_ACCOUNTING）上以 stress-ng 短 burst 负载实测，BSD process accounting 的任务 CPU 时间从 8.45s 恢复到 12.05s，与 cgroup v2 `cpu.stat` 的 12.11s 匹配，吞吐基本不变（22115 vs 21758 bogo ops）。配套 patch 2/2 为 RFC，不在本日缓存中；本日无评审回复。

## 背景与问题

在采用 tick-based CPU 时间记账的 CPU 上，tick 会把整个周期记到它命中的任务上。自 commit `96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")` 之后，dyntick-idle 之后的第一个 tick 会把其周期中已由 dyntick-idle 期间 precise idle accounting 记过的部分剔除——这对 `/proc/stat` 的 CPU time 是必要的，但任务也因此丢了那部分时间。

这会引入「任务 CPU 时间偏少」的偏差：

- 仅有 tick sampling 时，任务与 idle 的采样误差可相互抵消；
- 剔除 precise idle time 后只去掉了一个方向的误差，导致任务时间系统性偏低。

多数接口（`/proc/<pid>/stat`、`getrusage()`、cgroup `cpu.stat`）会把任务 CPU 时间按 `sum_exec_runtime` 缩放，掩盖了偏差（用户态/内核态拆分除外）；但 ITIMER_PROF、RLIMIT_CPU、taskstats 和 BSD process accounting 使用原始值，偏差会直接可见。

原邮件用三个时间轴示意（P1/P2/P3）说明：仅 tick sampling 时 P1（tick 命中 idle）与 P2（tick 命中 task）的误差可抵消；P3 在 dyntick-idle 后 precise idle 记了 A、随后任务运行 B，最终任务 cputime 只记 B，漏掉其应得的整个 tick 周期部分。该问题在短于 tick 周期的 CPU burst 负载上预期更明显。

作者说明问题由 verification/testing 发现，并使用了 coding agents 辅助写补丁。

## 技术方案

**patch 1/2 `sched/cputime: Account the whole tick to the task it hits`**（`kernel/sched/cputime.c`，+46/-24，`Fixes: 96a494c9cfd8 ("sched/cputime: Don't account idle time twice after dyntick-idle")`）：

- 把整个 tick 周期重新记给被 tick 命中的任务；
- 只从 `/proc/stat` 的 CPU time（而非任务时间）中剔除 precise idle overlap；
- 新增 `account_task_tick_overlap()`（代码注释：「The overlap is left out only from the CPU time, not from the task.」），按 `user_tick`/`task_nice(p) > 0` 等路径把 overlap 加回 `p->utime`/`p->stime` 与 group 记账（idle task 直接返回；guest 等情况另行处理），同时 `irqtime_account_process_tick()` 不再把 `other`（从 `account_other_time()` 得到的 IRQ/steal/softirq 等时间）在任务记账中预先扣除；
- 结果：任务 CPU 时间会超过 `/proc/stat` 的 busy time，后者在下一个补丁前仍偏低（作者在邮件中明确说明，patch 2/2 用来修正 `/proc/stat` 侧）。

作者在说明中列出保留的限制：

- 任务仍不会记入 tick 减掉的 IRQ 与 steal time（除了已被 precise idle accounting 消耗的 overlap 部分），这与 commit `96a494c9cfd8` 之前相同；要一并排除需要在每个 IRQ exit 上跟踪每个 tick period 的此类时间，作者「not sure it would be worth the overhead」；
- patch 1/2 不依赖 patch 2/2，可单独应用；之所以作为 RFC 系列发送，是因为下一枚（RFC）补丁基于它构建。patch 2/2 的正文未在本日缓存中获取到。

## 版本演进与当前进展

*current_version: v1（RFC PATCH 1/2，2026-12-11，`<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>`）*。

- **2026-12-11（今天）**：Keisuke Nishimura 发出 RFC 1/2（含完整 changelog、benchmark 表与 patch diff）；本日缓存未收到 patch 2/2，也未见任何评审或维护者回复；无 v2。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 maintainer/reviewer 回复（无 Peter/Vincent/Frederic 等表态），无 NAK。作者主动列出的讨论点：① 是否为 IRQ/steal time 也做 per-tick 追踪（作者倾向不值得每 IRQ exit 开销）；② 任务 CPU time 暂时超过 `/proc/stat` busy time，需配合 patch 2/2 修正 `/proc/stat`；③ 作者表示「I am happy to run additional benchmarks if needed」，等待社区指定负载/平台。

## 合入评估

*likelihood=unknown*。补丁针对明确的会计偏差（`96a494c9cfd8` 引入），机理与时间轴解释清晰，并附 QEMU/KVM 实测让 BSD process accounting 任务时间与 cgroup v2 对齐；但作为 RFC，本日无任何评审反馈，patch 2/2 不在缓存（系列完整性未评估），且需要 cputime 方向（Frederic 等）维护者确认语义：任务时间与 `/proc/stat` busy time 的偏差、IRQ/steal time 的处理是否可接受。*blocking_issues*：① 无评审/维护者表态；② patch 2/2 未获取到，系列最终形态不明；③ IRQ/steal time 是否也需纳入、是否接受「任务 CPU time > /proc/stat busy time」的过渡状态待维护者确认；④ 实测仅 QEMU/KVM 合成负载（stress-ng、memcached），缺真实业务负载数据。*next_action*：等待 cputime 维护者（Frederic 等）评审；补看 patch 2/2；作者可按要求补真实负载 benchmark。

## 效果评估

作者实测环境：QEMU/KVM guest，HZ=250、NO_HZ_IDLE、TICK_CPU_ACCOUNTING、IRQ_TIME_ACCOUNTING；负载为 `stress-ng -c1 -l40 --cpu-load-slice 2 --cpu-method int32 -t30s --metrics-brief`（单个 CPU worker、40% 负载、2 ms slices、30 秒），运行在隔离的 cgroup v2 cpuset partition 中的 vCPU 上。`Task` 为 stress-ng 进程退出时 BSD process accounting 记录的 user+system 时间之和；`U+S` 为 workload vCPU 在 `/proc/stat` 的 user+nice+system 之和；表中为 5 次运行均值：

```
        cgroup v2 cpu.stat   BSD acct  /proc/stat
Kernel               usage       Task         U+S  Throughput
Before              12.11s      8.45s       8.47s  22115 bogo ops
Patch               12.11s     12.05s       8.32s  21758 bogo ops
```

- cgroup v2 CPU usage、`/proc/stat` U+S 与吞吐在两个内核上基本一致（吞吐 22115 → 21758，约 -1.6%，作者未给方差）；
- 打补丁前：任务 CPU 时间（8.45s）明显小于 cgroup v2 usage（12.11s）；打补丁后任务时间（12.05s）与 cgroup v2 usage（12.11s）匹配。
- 另测 memcached：memcached 进程 CPU 时间从 0.29s 增加到 0.53s，而 cgroup v2 usage 为 3.3s；仍偏小，作者归因于 memcached 很少在 tick 命中时运行，tick sampling 本身无法准确记账此类任务。

## 我可以参与的点

- **testing**：在真实硬件（不同 HZ、NO_HZ_IDLE/FULL、TICK_CPU_ACCOUNTING 与 VIRT_CPU_ACCOUNTING 组合）上复测短 burst 任务（stress-ng `--cpu-load-slice`、memcached 等）的 `/proc/<pid>/stat`、getrusage、taskstats、BSD acct 与 ITIMER_PROF/RLIMIT_CPU 触发值，确认 patch 1/2 修正任务时间偏低的同时不引入用户态/内核态拆分回退。
- **review**：核对 `account_task_tick_overlap()` 在 user/system、nice、guest（PF_VCPU）、idle task 等分支的记账是否与 `account_group_user_time`/cputime 组统计一致；评估是否值得在每个 IRQ exit 追踪 IRQ/steal time（作者认为开销不值得）。
- **review**：审阅 patch 2/2（待发出后）如何把 `/proc/stat` 的 busy time 修正回来，确认两补丁各接口之间的会计恒等式（task time vs /proc/stat vs cgroup）。
- **discussion**：在 RFC 线程中反馈哪些接口（ITIMER_PROF、RLIMIT_CPU、taskstats 等）对任务 CPU 时间原始值敏感，并提供相应负载的对比数据。

## 参考链接

- RFC patch 1/2（今天）: https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/
- RFC patch 2/2: 未获取到（不在本日缓存）
- Fixes 指向提交（hash 取自补丁正文）: 96a494c9cfd8（"sched/cputime: Don't account idle time twice after dyntick-idle"）
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261211-014
date: '2026-12-11'
subject: "sched/cputime: Account the whole tick to the task it hits"
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: "<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<a37a6e6bbffa4b57725296d12c47967d423de5d9.1797003454.git.keisuke.nishimura@inria.fr>"
    date: '2026-12-11'
    summary: "RFC 1/2：tick 把整个周期记给命中任务，仅从 /proc/stat CPU time 剔除 precise idle overlap；2/2 未在缓存"
    review_outcome: "当日无评审回复"
upstream_commit: null
fixes_commit: "96a494c9cfd8"
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "无评审/维护者表态"
    - "patch 2/2 未在缓存，系列完整性不明"
    - "IRQ/steal time 是否纳入及任务时间>/proc/stat busy time 的过渡语义待确认"
    - "实测仅 QEMU/KVM 合成负载"
  next_action: "等待 cputime 维护者评审；补看 patch 2/2；按需补真实负载 benchmark"
contribution_opportunities:
  - kind: testing
    description: "真实硬件不同 HZ/NO_HZ 配置下复测短 burst 任务各 cputime 接口与 user/system 拆分"
  - kind: review
    description: "核对 account_task_tick_overlap 各分支记账一致性及 IRQ/steal 处理取舍"
  - kind: review
    description: "审阅 patch 2/2 对 /proc/stat busy time 的修正及会计恒等式"
  - kind: discussion
    description: "反馈对任务 CPU 时间原始值敏感的接口与负载对比数据"
generated_at: "2026-12-11T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs]
---
