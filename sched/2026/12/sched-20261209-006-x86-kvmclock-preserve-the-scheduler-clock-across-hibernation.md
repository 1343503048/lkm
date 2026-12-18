# x86/kvmclock: Preserve the scheduler clock across hibernation

## TL;DR

Brian Cosgrove 发单补丁修复 KVM guest 从 hibernation 恢复后 scheduler clock 回退/停滞的问题：新 VM 中 KVM 时钟接近 0，guest 恢复时重新注册 clock page 却沿用 boot 时的 `kvm_sched_clock_offset`，导致 `kvm_sched_clock_read()` 从休眠前的 23.725s 跌回 0.761s；`update_rq_clock()` 忽略负 delta，进程 CPU time 会停涨直到新时钟追上。补丁在 hibernation 保存当前 guest scheduler clock，恢复并注册 primary CPU clock page 后按保存值重算 offset（利用无符号减法回绕让 sched clock 从保存时间继续）。附 QEMU 测试：3 秒忙循环在恢复后原本记 0 CPU time，修复后记 2.996s。带 `Fixes: 72c930dcfc2b` 与 `Cc: stable`；v1 刚发出，暂无 review。

## 背景与问题

KVM guest 可以在一个新的 VM 中从 hibernation 恢复，而新 VM 的时钟可能从接近 0 开始。guest 恢复时会重新注册它的 clock page，但仍保留 boot 时设置的 scheduler clock offset。在 `PVCLOCK_TSC_STABLE_BIT` 置位时，实测 `kvm_sched_clock_read()` 在 poweroff 前为 23.725s，restore 后跌到 0.761s。由于 `update_rq_clock()` 会忽略负的 delta，task 的 CPU time 记账会一直停滞直到新时钟追上旧值；对依赖 scheduler clock 的计费与调度观测造成错误。

作者给出的触发条件/环境：QEMU 10.0.13、单 vCPU、两个 guest 构建使用相同 `.config` 与 GCC 14.2.0；把 `kvmclock-stable-bit` mask 掉后，未打补丁的 guest 恢复耗时更长，之后才重新开始累计 CPU time。`Fixes: 72c930dcfc2b ("x86: kvmclock: abolish PVCLOCK_COUNTS_FROM_ZERO")`、`Cc: stable@vger.kernel.org`，并带 `Closes:` 指向此前报告线程。

## 技术方案

单补丁改 `arch/x86/kernel/kvmclock.c`（+8/-1）：

- 将 `static u64 kvm_sched_clock_offset __ro_after_init;` 改为 `__read_mostly`（注释说明 hibernation 后 offset 可能为负，参考 commit bcc80dec91ee），并新增 `static u64 kvm_sched_clock_saved;`。
- 在 `kvm_save_sched_clock_state()` 保存恢复前的 scheduler clock：`kvm_sched_clock_saved = kvm_clock_read() - kvm_sched_clock_offset;`。
- 在 `kvm_restore_sched_clock_state()` 中先 `kvm_register_clock("primary cpu clock, resume")`，然后重算 offset：`kvm_sched_clock_offset = kvm_clock_read() - kvm_sched_clock_saved;`。
- 关键机制：若恢复后的新 KVM clock 读数小于保存时间，`u64` 的无符号减法会回绕（wrap），使 `kvm_sched_clock_read()` 从保存的时间继续，而不是回退到接近 0；因此 `update_rq_clock()` 不会看到负 delta。

设计取舍：直接复用 hibernation 的 save/restore sched clock hook，只调整 offset，不改变 `kvm_clock_read()` 语义或 clocksource 注册流程。补丁正文未提其它备选方案。

## 版本演进与当前进展

*current_version: v1（2026-12-09，`<CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com>`，单补丁）*。

- 2026-12-09（今天）：v1 发出，带复现数据与 diff；本日缓存中暂无 review 意见或维护者回复。作者附言说明使用 Codex 追踪该 stall（「I used Codex to trace the stall.」）。

## Maintainer 意见与讨论焦点

本日缓存暂无任何 review 或维护者意见，讨论焦点尚未形成。可能的评审关注点（由补丁内容引出，尚无邮件讨论）：① unsigned offset 回绕在多次 hibernation/resume 或时钟回退场景下的正确性与可读性（offset 可能为负的注释）；② `kvm_save_sched_clock_state()`/`kvm_restore_sched_clock_state()` 的调用时机与 `kvm_register_clock("primary cpu clock, resume")` 顺序；③ `kvm_sched_clock_offset` 从 `__ro_after_init` 改为 `__read_mostly` 的并发/初始化语义。是否会有 NAK 或需要补充材料目前未获取到。

## 合入评估

*likelihood=medium*。问题与复现路径清晰（hibernation 到新 VM 后 sched clock 倒退、CPU time 停滞），改动局限在 kvmclock 的 save/restore hook（+8/-1），带 `Fixes` 与 `Cc: stable`，并给出 QEMU 复现/修复数据；但 v1 尚无任何 review，x86/kvmclock 维护者（Thomas Gleixner 等）与 scheduler 侧意见未获取到。*blocking_issues*：尚无 review；需确认 unsigned 回绕方案在 x86/kvmclock 维护者看来是否可接受（或应显式用 signed offset/检查）。*next_action*：等待 x86/kvmclock 维护者评审；作者可在被要求时补充多次 suspend/hibernate、不同 clocksource 与 stable bit 开关场景的测试。

## 效果评估

作者给出 QEMU/KVM 数据（QEMU 10.0.13、单 vCPU、GCC 14.2.0）：
- 现象：`PVCLOCK_TSC_STABLE_BIT` 置位时，`kvm_sched_clock_read()` 在 poweroff 前 23.725s，在新 VM restore 后变为 0.761s。
- 修复效果：在 QEMU/KVM 新 QEMU 进程中恢复后跑 3 秒 busy loop，未修复时 accrued 0 process CPU time；打补丁后 accrued 2.996s。
- 附注：kvmclock-stable-bit masked 时，未修改的 guest 恢复耗时更长，之后才开始计入 CPU time。

## 我可以参与的点

- **testing**：在 QEMU/KVM 上复跑 hibernation → 新 VM resume 的单 vCPU 场景（stable bit 开/关、不同时间间隔、多次 hibernate），核对 `/proc/<pid>/stat` CPU time 与 `kvm_sched_clock_read()` 是否连续递增，并把 trace/数据回帖。
- **review**：审阅 `kvm_sched_clock_saved`/`kvm_sched_clock_offset` 的 u64 回绕数学与 save/restore 调用顺序，及 offset 从 `__ro_after_init` 改为 `__read_mostly` 的合理性；确认是否需要同步 sched clock 相关的其他路径。
- **new_patch**：编写或建议补充 kvmclock hibernation resume 的回归测试/文档说明，覆盖 stable bit 与时钟回退边界。

## 参考链接

- v1 补丁: https://lore.kernel.org/all/CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com/
- lore thread: https://lore.kernel.org/all/CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261209-006
date: '2026-12-09'
subject: "x86/kvmclock: Preserve the scheduler clock across hibernation"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com>"
lore_url: "https://lore.kernel.org/all/CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com/"
authors: [Brian Cosgrove]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<CAGKCzNAPwjOex+WC-n8eZmZwyHCo59ZMH69qY9HyJPGBJh_GCg@mail.gmail.com>"
    date: '2026-12-09'
    summary: "hibernation 保存 scheduler clock，resume 注册 clock page 后按保存值重算 kvm_sched_clock_offset，利用 u64 回绕避免 sched clock 回退"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: "72c930dcfc2b"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v1 刚发出，尚无 x86/kvmclock 与 scheduler 维护者 review"
    - "需确认 u64 无符号回绕方案在维护者看来是否可接受"
  next_action: "等待 x86/kvmclock 维护者评审，按需补充多次 hibernation、不同 clocksource 与 stable bit 场景测试"
contribution_opportunities:
  - kind: testing
    description: "在 QEMU/KVM 复跑 hibernation→新 VM resume（stable bit 开关、多次、不同间隔），核对进程 CPU time 与 sched clock 连续性"
  - kind: review
    description: "审阅 kvm_sched_clock_saved/offset 的 u64 回绕数学、save/restore 调用顺序与 __read_mostly 改动"
  - kind: new_patch
    description: "补充 kvmclock hibernation resume 回归测试或文档，覆盖时钟回退边界"
generated_at: "2026-12-09T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_clock, x86]
---
