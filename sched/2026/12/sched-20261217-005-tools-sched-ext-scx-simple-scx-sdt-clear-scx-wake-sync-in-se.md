# tools/sched_ext: scx_simple, scx_sdt: Clear SCX_WAKE_SYNC in select_cpu

## TL;DR
Mahdi Alizadeh 修 sched_ext 示例调度器 `scx_simple` 与 `scx_sdt` 的一个唤醒停顿（runnable task stall）：`SCX_WAKE_SYNC` 唤醒时 `scx_bpf_select_cpu_dfl()` 会返回仍在运行 waker 的 CPU 且置 `is_idle`，wakee 被放进该 CPU 的 local DSQ；两个互相唤醒的任务可让该 CPU 的 local DSQ 永不为空，`dispatch_one()` 因此不调用 `ops.dispatch()`，只允许在该 CPU 运行的 per-CPU kworker 等任务在 SHARED_DSQ 中饿死，最终被 watchdog 禁用调度器（Linux 7.3 上实测 30s 级停顿）。修复是在调用 `scx_bpf_select_cpu_dfl()` 前清除 `SCX_WAKE_SYNC`。补丁带完整复现与代价数据，刚发出暂无 review。

## 背景与问题
`simple_select_cpu()` 与 `sdt_select_cpu()` 在 `scx_bpf_select_cpu_dfl()` 返回 `is_idle` 时把唤醒任务插入 `SCX_DSQ_LOCAL`。在 `SCX_WAKE_SYNC` 唤醒下，`scx_select_cpu_dfl()` 可以在 waker 仍运行于该 CPU、但该 CPU local DSQ 为空且另有 CPU 空闲时，返回 waker 的 CPU 并像普通返回一样置 `is_idle`。其后果：

- 两个通过 pipe 互相唤醒的任务可以一直占用一颗 CPU 的 local DSQ：每次唤醒都插入 local DSQ，随后 waker 阻塞；
- `dispatch_one()` 在 local DSQ 有任务时不会调用 `ops.dispatch()`，该 CPU 永远不会从 SHARED_DSQ 搬运任务；
- 只允许在该 CPU 运行的任务（如 per-CPU kworker）只能在 SHARED_DSQ 等待，直到这对任务离开或被 watchdog 禁用调度器。

作者在 Linux 7.3 上复现到：

```
sched_ext: BPF scheduler "sdt" disabled (runnable task stall)
sched_ext: sdt: kworker/2:0[94407] failed to run for 30.480s
```

## 技术方案
在 `tools/sched_ext/scx_simple.bpf.c` 与 `scx_sdt.bpf.c` 的 `select_cpu` 中清除 `SCX_WAKE_SYNC` 后再调用 `scx_bpf_select_cpu_dfl()`（各 +9/−1）：

```c
cpu = scx_bpf_select_cpu_dfl(p, prev_cpu, wake_flags & ~SCX_WAKE_SYNC,
			     &is_idle);
```

设计取舍：

- 清除 `SCX_WAKE_SYNC` 后，`scx_bpf_select_cpu_dfl()` 置 `is_idle` 的 CPU 是真正空闲且已被该任务 claim 的 CPU，local DSQ 插入不会落在仍在运行的 waker 后面；等任务停止时该 CPU 会再次调用 `ops.dispatch()`。
- 放弃的能力是「把 wakee 放到繁忙 waker 的 CPU 上」——这两个示例调度器本来也只能通过其 local DSQ 做到这点。
- 备选方案 `SCX_ENQ_IMMED`（如 `scx_qmap` 的做法）也能消除停顿，但代价更大：每个不能立即运行的唤醒都要经 `ops.enqueue()` 回到单一 SHARED_DSQ。
- 该改法遵照 Andrea Righi 对需要自行处理 sync 的调度器的建议（文中链接）。
- 带两个 `Fixes:`：`2a52ca7c9896`（"sched_ext: Add scx_simple and scx_example_qmap example schedulers"）与 `36929ebd17ae`（"tools/sched_ext: add arena based scheduler"）。

## 版本演进与当前进展
*current_version: v1（2026-12-16 发出、2026-12-17 入缓存，`<20261216200009.99151-1-alizademhdi@gmail.com>`，单补丁）*。v1 刚发出，暂无 review 意见。`scx_flatcg` 的同类修复在另一个独立系列中（另文分析）。

## Maintainer 意见与讨论焦点
今日缓存无维护者或社区回复（未获取到 review 意见）。无 NAK。潜在关注点：样例调度器是否需要向用户展示「sync 唤醒优化」vs「安全清除」的取舍，以及 README/selftest 是否需要覆盖该 watchdog 场景。

## 合入评估
*likelihood=medium*。根因清晰、修复最小且与 Andrea 的建议一致，带两个 `Fixes:`、完整复现与基准代价数据；但刚发出、无 sched_ext 维护者（Tejun Heo / Andrea Righi）review。*blocking_issues*：缺 maintainer review；需确认 `SCX_WAKE_SYNC` 清除是否影响 scx_simple/scx_sdt 的设计意图。*next_action*：等待 sched_ext 维护者评审；作者/社区可在 sched_ext/for-next 与 7.3 树上复测后给出 tag。

## 效果评估
作者在 Linux 7.3（AMD EPYC 9634，168 CPUs，裸机）用 7.3 树构建的 samples 测试；7.3 与 for-next 代码一致、补丁可应用并编译，但未在更新内核上运行。

- **复现器**：两个线程经 pipe 在 CPU X/Y 间 ping-pong（起始 pin 在 X），第三线程 pin 在 X 上每 1ms sleep 一次循环。
- **未打补丁**：45s 运行中 scx_simple 4 次里 3 次、scx_sdt 3 次里 2 次被 watchdog 禁用；其余运行中 pinned 线程 5s、25s 未运行；后续 90s 运行在 45s 卡住（"pingstall failed to run for 44.846s" / "44.605s"）。`taskset -c 2,3 perf bench sched pipe` 下两进程在 42/42 个 1s 采样中都落在同一 CPU。
- **打补丁后**：90s 同测试以及 300s 非 pinned `perf bench sched pipe` / `stress-ng --switch 42 --futex 42`（CPUs 84–167）均无 watchdog 退出；pinned 线程最多晚 21ms，per-CPU kworker 最长等待 21.1ms。
- **代价**（CPUs 84–167，机器上另有其它任务；pipe 为 3 次均值 ops/s；switch 为 `stress-ng --switch 42` 10s 的 bogo ops/s）：

  | | fair | unpatched | SCX_ENQ_IMMED | this patch |
  |---|---|---|---|---|
  | simple: pipe, 2 CPUs | 87.8k | 79.9k | 52.6k | 63.9k |
  | simple: switch | 6.55M | 3.97M | 0.21M | 10.4M |
  | sdt: pipe, 2 CPUs | 87.6k | 83.2k | 43.5k | 68.0k |
  | sdt: switch | 6.55M | 3.93M | 0.29M | 12.0M |

  unpatched 的 switch 数字来自批处理（scx_simple 只有 1.4k context switches/s，fair 为 14.6M）。SCX_ENQ_IMMED 下 81% 周期耗在 `native_queued_spin_lock_slowpath`（主要竞争 SHARED_DSQ lock）。与 SCX_ENQ_IMMED 相比，unpinned pipe、hackbench、schbench 在 run-to-run 波动内，只有一次 scx_simple + 本补丁的慢 hackbench run（12.7s 对比 7.1/7.2s）。

## 我可以参与的点
- **testing**：在较新内核（含 sched_ext/for-next）上用作者的 pipe ping-pong 复现器与 `stress-ng` 负载复测，确认无 watchdog 停顿且量化 unpinned pipe 的代价。
- **review**：确认清除 `SCX_WAKE_SYNC` 对示例调度器语义（不再把 sync wakee 放到 waker CPU）可接受，以及是否需要同步更新示例文档/注释。
- **testing**：在 scx_flatcg 的同类系列（另文）与 smp/非 SMT 环境下交叉验证同类问题是否还存在于其它示例调度器。

## 参考链接
- 补丁（含 diff 与数据）: https://lore.kernel.org/all/20261216200009.99151-1-alizademhdi@gmail.com/
- Andrea 对 sync 唤醒处理方式的建议: https://lore.kernel.org/all/axLiLhjAB9KwpVjp@gpd4/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-005
date: '2026-12-17'
subject: "tools/sched_ext: scx_simple, scx_sdt: Clear SCX_WAKE_SYNC in select_cpu"
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: "<20261216200009.99151-1-alizademhdi@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261216200009.99151-1-alizademhdi@gmail.com/"
authors: [Mahdi Alizadeh]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261216200009.99151-1-alizademhdi@gmail.com>"
    date: '2026-12-16'
    summary: "在 scx_simple/scx_sdt 的 select_cpu 清除 SCX_WAKE_SYNC，避免 SCX_WAKE_SYNC 唤醒将 wakee 插入仍在运行 waker 的 CPU local DSQ 导致 dispatch 停摆与 watchdog 禁用"
    review_outcome: "刚发出，暂无 review"
upstream_commit: null
fixes_commit: "2a52ca7c9896"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched_ext 维护者 review"
    - "需确认清除 SCX_WAKE_SYNC 符合示例调度器设计意图"
  next_action: "等待 sched_ext 维护者评审，并在较新内核/sched_ext for-next 复测"
contribution_opportunities:
  - kind: testing
    description: "在较新内核与 for-next 上用 pipe ping-pong 复现器及 stress-ng 负载复测 watchdog 停顿与代价"
  - kind: review
    description: "确认清除 SCX_WAKE_SYNC 对示例调度器语义的影响及文档/注释需求"
  - kind: testing
    description: "与 scx_flatcg 同类系列交叉验证其它示例调度器是否存在同类问题"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_ext, hang]
---
