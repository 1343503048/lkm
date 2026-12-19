# kcov: Keep timer and scheduler noise out of task coverage

## TL;DR

Karl Mehltretter 的 v5 0/6 系列消除 KCOV 任务覆盖里的定时器与调度器噪音：`kernel/sched/` 本身不插桩，但它调用的 `sched_clock()`、CPU capacity helpers、deferred hrtimer rearm 等被插桩代码在任务上下文执行并记进当时恰好位于内核的任务——相同 syscall 报告不同覆盖，syzkaller 花大量执行复查伪覆盖（Pi 400 +PREEMPT_RT 上 triage 从 26-34% 降到 10%），`KCOV_SELFTEST` 在基线上 5/5 启动失败。方案：新增可嵌套 `KCOV_PAUSED` 位与 `kcov_pause_scope()` guard，在 deferred hrtimer rearm、`__schedule()`、`try_to_wake_up()`、`wake_up_new_task()` 处暂停。12-18 KCOV 维护者 **Alexander Potapenko 完成全套评审**：4/6、5/6、6/6 `Reviewed-by`、整系列 `Tested-by`（仅一处 ktimersd 命名小疑问被 Sebastian 当场解惑、一处上游 context 冲突提示）；Sebastian Andrzej Siewior 帮助确认 `ktimers/%u` 命名。合入路径待定（kcov 走 mm 树惯例）。

## 背景与问题

`Documentation/dev-tools/kcov.rst` 声明 KCOV 目标是「覆盖是 syscall 输入的稳定函数」，不收集调度器等非确定性部分。`kernel/sched/` 编译时去掉 KCOV 插桩，但它调用的代码被插桩：deferred hrtimer rearm 在中断返回路径以任务上下文执行插桩代码；`sched_clock()` 与 CPU capacity helpers 也如此。这些被记到当时在内核的任务头上——同一 syscall 的覆盖每次不同，fuzzer 重跑程序区分伪覆盖与真实新覆盖。spurious 覆盖同样来自真实 syscall 路径（hrtimer/timekeeping syscall也经过这些代码），所以不能直接把这些建成无 KCOV。此噪音还会让 `KCOV_SELFTEST` 失败（基线 5/5 boots 失败于 x86-64/arm64 defconfig，QEMU TCG 与 KVM 均复现）。

## 技术方案

六补丁（4 文件 +102/−18，base mainline `d48723711bae`）：

1. `kcov: Use unsigned int for kcov_start() mode parameter`（类型对齐，无功能变化）。
2. `kcov: Add a kcov_pause guard`：`KCOV_PAUSED` 可嵌套位 + `kcov_pause_scope()` 宏（`CONFIG_KCOV=n` 时展开为空、不产生 guard 类型/构造/cleanup 变量——Andrew Morton 意见）；`READ_ONCE/WRITE_ONCE` + 编译器屏障保证插桩调用留在抑制区间内；remote softirq 段保存/恢复完整 mode 保留 pause 状态。
3. `hrtimer: Pause KCOV during deferred rearm`：`__always_inline` 包装 `__hrtimer_rearm_deferred()`（含 `hrtick_schedule_exit()` 调用点）；调用方无插桩或 noinstr（HAVE_NOINSTR_HACK 覆盖 GCC<12 x86）。`Fixes: 15dd3a948855`。
4. `sched/core: Pause KCOV in __schedule()`。
5. `sched/core: Pause KCOV in try_to_wake_up()`。
6. `sched/core: Pause KCOV in wake_up_new_task()`。

## 版本演进与当前进展

*current_version: v5（2026-11-07 发出 `<20261107131710.89264-1-kmehltretter@gmail.com>`；12-18 收到完整评审）*

- v4→v5：guard 移进 `#ifdef CONFIG_KCOV` 后的 `kcov_pause_scope()` 宏、`CONFIG_KCOV=n` 直接映射 `__hrtimer_rearm_deferred()`（Andrew Morton）；commit message 更新 `feb5c9a2447a`；drop 已移除的 Assisted-by tag（commit `1e035297ffda`）；rebase 到 `d48723711bae`。
- 12-18：Potapenko 对 4/6、5/6、6/6 逐一 `Reviewed-by` + 整系列 `Tested-by`（2/6、3/6 的 tag 此前已有）。1/6 的 `Reviewed-by` 在 v4 前已给（range-diff 显示）。

## Maintainer 意见与讨论焦点

- **Alexander Potapenko（KCOV 维护者）**：4/6 `Reviewed-by`；5/6 `Reviewed-by` + 一个 nit（commit message 引用的 ktimersd 在代码里找不到）；6/6 `Reviewed-by` + 「与上游代码有一处轻微 context 冲突（无语义变化）」；整系列 `Tested-by`。
- **Sebastian Andrzej Siewior**：指出 `ktimers/%u` 在 `kernel/softirq.c` 的 `.thread_comm`（Potapenko 致谢确认）。
- 分歧：无。唯一遗留是 6/6 的 context 冲突（rebase 小事）与 RISC-V trap-entry 记录问题的独立后续（作者预告将单独发）。

## 合入评估

*likelihood=high*。全套 `Reviewed-by`+`Tested-by` 到位、无争议；KCOV 惯例走 Andrew Morton 的 mm 树（作者 v5 的改动正是回应 Morton 意见）。*blocking_issues*：6/6 与上游的 context 冲突需 rebase；收取窗口（mm 树）待定。*next_action*：作者 rebase 后由 Potapenko/Morton 收取；RISC-V trap-entry 的补丁将单独发出。*status=under_review*。

## 效果评估

cover 数据（v4 实测、v5 逻辑等价 + 构建改进；syzzkaller 从空 corpus 起、等执行数对比）：

- Pi 400 原生 + PREEMPT_RT 20min：corpus +26..82%、覆盖 +18..45%、triage 占比 -71..-63%（26-34% → 10%）。
- Pi 500+ KVM RT 20/60min：corpus +11..12% / +5..10%、triage -59..-52% / -58..-53%。
- x86-64 QEMU TCG 3h（RT 与非 RT）：corpus +40..81% / +29..74%、triage -71..-59% / -75..-68%。
- 非 RT 无提升的场景已知（arm64 无 deferred rearm；RISC-V trap entry 待独立修复）。
- KCOV_SELFTEST：基线 5/5 boots 失败（x86-64/arm64 defconfig，±PREEMPT_RT，TCG）与 10/10（KVM）；带系列 10/10（TCG）与 20/20（KVM）。
- 无 fuzzer 的直接效应：1000 次相同 fork() 产生新信号从 218-233 降到 45-53（Pi 400 RT）；10000 次 pipe wakeup 11-12 次（RT 17）降到 4 次（RT 9）。

## 我可以参与的点

- kind: extend — RISC-V trap-entry 路径的 KCOV 噪音（作者自述原型可行、待单独发）是明确的扩展方向，可跟进原型或提前测试。
- kind: testing — 非 PREEMPT_RT arm64 与 s390/LoongArch 的收益数据缺失（cover 只列了构建验证）；在这些平台上跑 syzkaller 对比可补齐系列的适用范围说明。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261107131710.89264-1-kmehltretter@gmail.com/
- Potapenko 整系列 Tested-by: https://lore.kernel.org/all/CAG_fn=VvPuEEK+QPX85MGnb9rvpYF_zJ4id36nE2n2R+8xGQAA@mail.gmail.com/
- 4/6 Reviewed-by: https://lore.kernel.org/all/CAG_fn=Wn0yLabTvEisYEiEYUUxN95jMA7F5oZjMeTUOnXwHw4g@mail.gmail.com/
- v4: https://lore.kernel.org/r/20261005185803.39170-1-kmehltretter@gmail.com
- tip-bot commit: 未获取到

---
id: sched-20261218-012
date: 2026-12-18
subject: "kcov: Keep timer and scheduler noise out of task coverage"
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: "<20261107131710.89264-1-kmehltretter@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261107131710.89264-1-kmehltretter@gmail.com/"
authors: [Karl Mehltretter]
maintainers_involved: [Alexander Potapenko, Sebastian Andrzej Siewior]
current_version: v5
patch_series:
  - version: v5
    msgid: "<20261107131710.89264-1-kmehltretter@gmail.com>"
    date: 2026-11-07
    summary: "kcov_pause_scope() 宏（KCOV=n 零开销）+ hrtimer/三处 sched/core 暂停点"
    review_outcome: "12-18 Potapenko 给 4/5/6 Reviewed-by 与整系列 Tested-by；Sebastian 确认 ktimers 命名；6/6 有轻微 context 冲突"
upstream_commit: null
fixes_commit: "15dd3a948855"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: ["6/6 与上游的轻微 context 冲突需 rebase", "收取窗口（mm 树）待定"]
  next_action: "作者 rebase 后经 mm 树收取；RISC-V trap-entry 补丁将单独发出"
contribution_opportunities:
  - kind: extend
    description: "跟进 RISC-V trap-entry 路径的 KCOV 噪音修复（作者预告单独发）"
  - kind: testing
    description: "补齐非 RT arm64/s390/LoongArch 平台的 syzkaller 收益数据"
generated_at: "2026-12-19T15:30:00"
source_email_count: 7
related_articles: []
tags: [sched_clock, preempt]
---
