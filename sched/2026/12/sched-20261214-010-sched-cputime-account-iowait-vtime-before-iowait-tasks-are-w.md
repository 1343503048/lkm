# sched/cputime: Account iowait vtime before iowait tasks are woken up

## TL;DR

Keisuke Nishimura 发出单补丁修 vtime 记账下 iowait 时间几乎全丢的 bug：iowait/idle cputime 在 idle 状态结束时才记账，但此时被唤醒的 iowait 任务已先递减 `rq->nr_iowait`，导致判定为 idle 而非 iowait。修复在 IRQ 入口（`irq_enter_rcu()` 检测到 idle 任务被中断时）与 `do_idle()`（无 IRQ 的轮询 idle 退出、处理排队 wakeup 之前）调用新增的 `vtime_flush_iowait()` 提前 flush。带 `Fixes: 650a59805a9b ("sched/cputime: Correctly support generic vtime idle time")`；QEMU NO_HZ_FULL 测试中 CPU1 的 iowait/idle tick 从 4/381 变 380/2（`idle=poll` 下 7/378→386/1）。v1 刚发出，暂无 review。

## 背景与问题

在 CONFIG_VIRT_CPU_ACCOUNTING_GEN 的 vtime 记账中，iowait 与 idle cputime 在 idle 状态结束时才结算，且 idle 时间记为 iowait 还是 idle 取决于结算时刻 CPU 的状态。问题在于这个判定发生在 iowait 任务被唤醒之后：唤醒路径已递减 `rq->nr_iowait`，于是结算时 `cpu_has_iowait()` 已为假，绝大多数本应记为 iowait 的时间被错记为 idle（甚至「几乎不记 iowait」）。

补丁 Notes 补充的边界：dyntick-idle 记账在 IRQ 入口就更新 idle 时间，因此只要启用 IRQ time accounting 就不存在该问题；但没有 IRQ time accounting 时，dyntick-idle 同样会丢失 iowait 时间（作者给出链接 `https://lore.kernel.org/all/20261014015258.13967-1-wegao@suse.com/`）。作者注明问题是在验证与测试辅助下发现的，补丁在 coding agents 帮助下编写。

## 技术方案

单补丁，改 4 文件共 +32/−2：`include/linux/vtime.h`、`kernel/sched/cputime.c`、`kernel/sched/idle.c`、`kernel/softirq.c`。

- **新增 `vtime_flush_iowait()`（`kernel/sched/cputime.c`）**：取 `struct vtime *vtime = &current->vtime;`，若 `!vtime_generic_enabled_this_cpu() || vtime->state != VTIME_IDLE || !cpu_has_iowait(smp_processor_id())` 直接返回；否则 `local_irq_save(flags)` 下 `write_seqcount_begin(&vtime->seqcount)`、调用 `__vtime_account_idle(vtime)`、`write_seqcount_end(&vtime->seqcount)`、`local_irq_restore(flags)`。即在 `rq->nr_iowait` 仍计数时先把当前 idle vtime 结算为 iowait/idle。
- **声明与 stub（`include/linux/vtime.h`）**：`CONFIG_VIRT_CPU_ACCOUNTING_GEN` 下 `extern void vtime_flush_iowait(void);`，否则提供空 `static inline void vtime_flush_iowait(void) { }`。
- **IRQ 路径提前 flush（`kernel/softirq.c` `irq_enter_rcu()`）**：把原本的条件提取为 `idle_irq = is_idle_task(current) && irq_count() == HARDIRQ_OFFSET;`；在 `if (tick_nohz_full_cpu(smp_processor_id()) || idle_irq) tick_irq_enter();` 之后，若 `idle_irq` 则调用 `vtime_flush_iowait()`——注释说明要在 IRQ 可能唤醒等待任务之前结算 iowait。
- **轮询 idle 路径提前 flush（`kernel/sched/idle.c` `do_idle()`）**：在处理排队 wakeups 之前（`smp_mb__after_atomic()` 之后）调用 `vtime_flush_iowait()`，覆盖 idle 循环没有经过 IRQ 就退出（如 `idle=poll`、其它 CPU 代为处理 IRQ 后直接唤醒）的场景。

作者在 Notes 中说明：对 `idle=poll` + `isolcpus=managed_irq,1` + `num-queues=1`（QEMU `-device virtio-blk-pci,num-queues=1`）的配置，磁盘 IRQ 被送到 CPU 0，CPU 1 可在没有 IRQ 的情况下被唤醒，因此必须有 `do_idle()` 侧的 flush。

## 版本演进与当前进展

*current_version: v1（2026-12-14，`<20261214132205.382580-1-keisuke.nishimura@inria.fr>`）*。

- v1（2026-12-14）：Keisuke Nishimura 发出单补丁，附 Fixes、测试矩阵与 Notes；本日无 review 回复、无后续版本。

## Maintainer 意见与讨论焦点

本日无维护者或社区成员回复，暂无 Maintainer 意见。作者在 Notes 中主动标出的边界与待讨论点：
1. dyntick-idle 在 IRQ 入口更新 idle time，只要启用 IRQ time accounting 则不受本 bug 影响；但未启用 IRQ time accounting 时 dyntick-idle 仍会丢 iowait（作者引用 `wegao@suse.com` 10-14 的报告）。
2. `vtime_flush_iowait()` 在 `irq_enter_rcu()` 中对 `idle_irq`（`is_idle_task(current) && irq_count() == HARDIRQ_OFFSET`）调用，是否会与 tick/hardirq 记账或 `tick_irq_enter()` 的路径产生重复记账/顺序问题，需 vtime/调度维护者确认。
3. `do_idle()` 侧在 `smp_mb__after_atomic()` 之后、`rcu` 调用之前 flush，是否存在对排队 wakeups 之前状态判定的其它边界（如 `play_idle_precise`/无 IRQ 唤醒）。

## 合入评估

*likelihood=medium*。问题描述清晰、带 `Fixes:` 与可复现的 QEMU 测试，修复方案最小（在 IRQ 入口与 `do_idle()` 两个提前时点 flush，且通过 `vtime->state != VTIME_IDLE`、`cpu_has_iowait()` 守卫）；但 v1 刚发出、尚无任何 review/ack，改动横跨 `softirq.c` 的 IRQ 入口、`idle.c` 与 `cputime.c`，需要 tick/nohz/vtime 与调度维护者确认 QEMU 之外的架构（作者只测了 QEMU 2-CPU NO_HZ_FULL + virtio-blk）以及 IRQ time accounting 开关两类配置；另外 dyntick-idle 未开 IRQ time accounting 的遗留丢失问题不在本补丁范围。*blocking_issues*：① 无维护者 review；② `irq_enter_rcu()` 中 flush 与 `tick_irq_enter()`/hardirq 记账的交互需确认；③ 测试仅覆盖 QEMU 2-CPU 与特定 virtio-blk 配置，缺真实硬件/多种 CONFIG 组合。*next_action*：等待 vtime/sched 维护者评审，按反馈补充其它架构（如 s390/powerpc vtime 实现）与 IRQ time accounting 开/关的测试并回应边界。

## 效果评估

作者给出实测（CONFIG_NO_HZ_FULL=y、2-CPU QEMU、virtio-blk 且 `throttling.iops-total=200`；运行 `taskset -c 1 dd if=/dev/vda of=/dev/null bs=4k count=800 iflag=direct`，读取 CPU 1 在 `/proc/stat` 的 iowait/idle ticks，单位 USER_HZ）：

| 内核 cmdline | num-queues | before（iowait/idle） | after（iowait/idle） |
|---|---|---|---|
| `nohz_full=1` | 2 | 4/381 | 380/2 |
| `nohz_full=1 idle=poll isolcpus=managed_irq,1` | 1 | 7/378 | 386/1 |

即在 800 次 4k 直接读盘期间，CPU1 的 iowait 从几乎为 0 恢复到接近全部 idle 时间。未给出吞吐/延迟数据；无其它 benchmark。作者说明测试与验证辅助发现该问题，补丁在 coding agents 帮助下编写。

## 我可以参与的点

- **testing**：在真实硬件（非 QEMU）与不同架构（s390/powerpc 等使用 vtime 的平台）上复跑 dd 直接读盘场景，验证 `/proc/stat` 的 iowait/idle 账目，覆盖 `CONFIG_IRQ_TIME_ACCOUNTING=y/n` 与 `idle=poll`、`nohz_full`、`isolcpus=managed_irq` 组合。
- **review**：检查 `irq_enter_rcu()` 中 `vtime_flush_iowait()` 与 `tick_irq_enter()`、`account_hardirq_enter()` 的先后顺序是否会重复或漏记时间，以及 `idle_irq` 判定条件（`irq_count() == HARDIRQ_OFFSET`）在 nested IRQ/softirq 下的正确性。
- **review**：检查 `do_idle()` 中 flush 位置（`smp_mb__after_atomic()` 之后、`rcu` 之前）是否覆盖 `play_idle_precise()`/无 IRQ 唤醒等所有 idle 退出路径，以及 `write_seqcount_begin/end` 在关中断下的并发安全。
- **testing**：验证未启用 IRQ time accounting 的 dyntick-idle 场景是否仍丢 iowait（Notes 中 `wegao@suse.com` 报告），并判断是否应在同一系列后续补丁处理。

## 参考链接

- v1 patch（今天）: https://lore.kernel.org/all/20261214132205.382580-1-keisuke.nishimura@inria.fr/
- Notes 引用的 dyntick-idle iowait 报告（wegao@suse.com）: https://lore.kernel.org/all/20261014015258.13967-1-wegao@suse.com/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261214-010
date: '2026-12-14'
subject: "sched/cputime: Account iowait vtime before iowait tasks are woken up"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261214132205.382580-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261214132205.382580-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261214132205.382580-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-14'
    summary: "新增 vtime_flush_iowait()，在 irq_enter_rcu() idle IRQ 入口与 do_idle() 排队 wakeups 之前结算 iowait vtime"
    review_outcome: "v1 刚发出，暂无 review"
upstream_commit: null
fixes_commit: "650a59805a9b"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 vtime/sched 维护者 review"
    - "irq_enter_rcu() 中 flush 与 tick_irq_enter()/hardirq 记账的交互待确认"
    - "测试仅覆盖 QEMU 2-CPU NO_HZ_FULL+virtio-blk，缺真实硬件/架构与 IRQ_TIME_ACCOUNTING 开关组合"
  next_action: "等待 vtime/sched 维护者评审，补充多架构与配置测试并回应边界"
contribution_opportunities:
  - kind: testing
    description: "在真实硬件与 s390/powerpc 等 vtime 平台复跑 dd 读盘场景，覆盖 IRQ_TIME_ACCOUNTING=y/n、idle=poll、nohz_full 组合"
  - kind: review
    description: "检查 irq_enter_rcu() 中 flush 与 tick_irq_enter/account_hardirq_enter 顺序及 idle_irq 条件在嵌套 IRQ 下的正确性"
  - kind: review
    description: "检查 do_idle() flush 位置覆盖 play_idle_precise/无 IRQ 唤醒路径与 seqcount 并发安全"
  - kind: testing
    description: "验证未启用 IRQ time accounting 的 dyntick-idle 是否仍丢 iowait，判断是否需后续补丁"
generated_at: "2026-12-14T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [idle, nohz]
---
