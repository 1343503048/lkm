# sched/deadline: Add dl_init_tg

## TL;DR

Karl Mehltretter 回复 RFC v7 系列 patch 10/29《sched/deadline: Add dl_init_tg》，报告一个新的配额逃逸问题：**重写一个未改变的 `cpu.rt.max` 就会给该组的 dl server 一份新预算**——`tg_set_rt_bandwidth()` 每次写都调用 `dl_init_tg()`，`__update_parent_runtime()` 也为父组的 server 调用它；对被节流的 server，`dl_server_stop()` 取消 replenishment timer，随后 `dl_server_start()` 因 deadline 为 0 立即 replenish。作者给出 arm64 QEMU 复现：C（`2000 20000`）与 E（`80000 100000`）在 CPU0，E 的任务每 50ms 睡 1ms，每 2ms 重写 C 的未变值时 C 的 CPU 占用从 10% 升到 86%、E 从 80% 降到 13%；把 C 的 runtime 在 2000/1900 间交替也有同样效果；嵌套 P（`50000 100000`）/Q（`10000 100000`）只重写 Q 会令 P 自己的任务从 40% 升到 59%；在 Juri 的 delegation 例子里容器可借此超过 P 的 cap。Karl 指出 Mathieu 的《sched/deadline: Keep the debt of a task across a change of parameters》针对的是 `sched_setattr()` 下的同一问题。本日缓存无作者或维护者回复。

## 背景与问题

该 RFC 系列（v7，patch 10/29）为 deadline/cgroup 路径新增 `dl_init_tg()`（原始 patch 正文与 cover 不在今日缓存，无法获取其完整设计）。Karl 指出的问题是：在 cgroup 层通过 `cpu.rt.max`（RT group bandwidth）给 deadline server 配置预算时，**即使写入值与当前值相同**，`tg_set_rt_bandwidth()` 也会调用 `dl_init_tg()`；父分组的 `__update_parent_runtime()` 也会对其 server 调用。对已经被 throttle 的 dl server，这会先 `dl_server_stop()` 取消 replenishment timer，再由 `dl_server_start()` 因 deadline 被重置为 0 而立刻 replenish，相当于给该 server 发放一份全新的 period 预算。结果是组内任务通过反复重写 `cpu.rt.max` 绕过带宽上限（「Rewriting an unchanged cpu.rt.max gives the group's servers a fresh budget」）；在层级嵌套/委托场景下，子组重写自己的配额还会影响父组其它任务的份额，最终容器可超出父组的 cap。

## 技术方案

- **RFC patch 10/29 `sched/deadline: Add dl_init_tg`**（原 diff 不在今日缓存）：由 Karl 的复现路径可知其引入 `dl_init_tg()`，在 `tg_set_rt_bandwidth()` 中对每个 server 调用，并由 `__update_parent_runtime()` 在父组更新时调用父组的 server；结合既有 `dl_server_stop()`/`dl_server_start()`，对被节流的 server 会取消 replenishment timer 并在 `dl_server_start()` 看到 deadline 0 时立即 replenish。
- **Karl 描述的缺陷机制与影响**：每次写 `cpu.rt.max`（包括写入相同值）触发 `dl_init_tg()` → server 状态重置 → 立即获得新 period budget；同一组的其它 deadline server/任务被夺走 CPU 时间；嵌套 cgroup 中只重写子组的 quota 会抬高父组任务占用；Juri Lelli 的 delegation 示例中容器可据此绕过父级 cap。
- **关联方案**：Karl 指出 Mathieu Desnoyers 的《sched/deadline: Keep the debt of a task across a change of parameters》处理 `sched_setattr()` 路径的同类问题（参数变更时应保留已超用的债务），可作为 `dl_init_tg()`/server 路径修法的参考；邮件未给出具体修复 patch，仅报告问题与复现。

## 版本演进与当前进展

*current_version: v7（RFC 系列第 7 版之 patch 10/29，`<20261109163616.195264-11-yurand2000@gmail.com>`；原始 patch 与 cover 不在今日缓存）*。

- 2026-11-09（msgid 时间）：RFC v7 10/29 发出。
- **2026-12-12（今天）**：Karl Mehltretter 回帖报告「重写未变 `cpu.rt.max` 发放新预算」的机制、arm64 QEMU 复现数据与 delegation 场景影响；作者与维护者本日无回复，无新版本。

## Maintainer 意见与讨论焦点

本日缓存中没有维护者或原作者的回复。Karl Mehltretter（报告者）提出一个明确的正确性问题（组配额可被「写相同值」绕过），并把它与 Mathieu 的 `sched_setattr()` debt 补丁关联；Juri Lelli 的 delegation 场景是 Karl 引用来说明严重性（本日缓存未含 Juri 原消息）。无 NAK；尚未知系列作者/维护者是否认可「未变化写不应重新初始化」的修法方向，以及是否应统一处理 `dl_init_tg()`、父组 `__update_parent_runtime()` 与 `sched_setattr()` 的债务语义。

## 合入评估

*likelihood=low*。该 RFC 系列仍处于 v7/29 补丁的 RFC 阶段，原始 patch 与 cover 不在今日缓存；今天新增的是一条真实配额逃逸缺陷报告，且未附带修复方案。在 `dl_init_tg()` 未改为「仅在值变化时重建/保留已有债务」之前，该补丁会引入可被用户重复写相同 `cpu.rt.max` 绕过的行为，需作者返工。*blocking_issues*：① `dl_init_tg()` 在 `cpu.rt.max` 写入未变化时不应重置 server/debt；② 父组 `__update_parent_runtime()` 的 server 重建路径有同样问题；③ 需与 Mathieu 的《Keep the debt of a task across a change of parameters》对齐债务保留模型；④ 缺原作者回复、修复 patch 与 maintainer review；⑤ RFC 系列整体（29 补丁）尚未收敛。*next_action*：RFC 作者验证 Karl 的复现，修改 `dl_init_tg()`/`tg_set_rt_bandwidth()` 使未变化写入不重置预算并保留债务，参考 Mathieu 的 debt 补丁出 v8；维护者评审修复设计。

## 效果评估

Karl 的 arm64 QEMU 复现（HZ=250，QEMU `-icount`，cgroup 限流场景）：

- CPU0 上 C 为 `2000 20000`、E 为 `80000 100000`，E 的任务每 50 ms 睡 1 ms；每 2 ms 重写 C 的未变值：C 的 CPU 占用从 **10% 升到 86%**，E 从 **80% 降到 13%**。
- 把 C 的 runtime 在 2000 与 1900 间交替：产生同样效果。
- 嵌套 P（`50000 100000`）与子组 Q（`10000 100000`）：只重写 Q 的未变值，P 自己的任务占用从 **40% 升到 59%**。
- 结论：在 Juri 的 delegation 例子里容器可借此超过对 P 的 cap。以上为报告者在 arm64 QEMU 的测试数字，非性能基准；作者未给出其它数据。

## 我可以参与的点

- **testing**：在 arm64/x86 QEMU 或真机上按 Karl 的配置复现：对 `cpu.rt.max` 写入相同值（以及 2000/1900 交替）观察 C/E、P/Q 的 CPU 分布与 dl server replenishment timer 行为，验证修法后未变化写入不再刷新预算。
- **review**：检查 `dl_init_tg()` 的调用点——`tg_set_rt_bandwidth()` 与 `__update_parent_runtime()`——是否可在值未变化时直接返回，并确认 `dl_server_stop()/start()` 对已 throttle server 的 deadline/replenish 时序；对照 Mathieu《Keep the debt of a task across a change of parameters》的债务保留模型。
- **testing**：验证 cgroup v1 与 v2、嵌套 delegation（Juri 的例子）下修复后的配额上限，确认合法参数变更仍能生效且不产生新的漏记/永久 throttle。
- **discussion**：在列表提出统一方案——`sched_setattr()` 与 cgroup `cpu.rt.max` 路径共享「参数变更时保留已用债务、未变则不重置」的语义；询问作者 RFC v7 其余 28 个补丁是否仍有后续。

## 参考链接

- Karl Mehltretter 报告（今天）: https://lore.kernel.org/all/20261211192648.62914-1-kmehltretter@gmail.com/
- 被回复的 RFC v7 patch 10/29（msgid 来自 In-Reply-To，原文不在今日缓存）: https://lore.kernel.org/all/20261109163616.195264-11-yurand2000@gmail.com/
- Juri 的 delegation 示例（Karl 引用）: https://lore.kernel.org/all/awfe_r5McCTzr84x@jlelli-thinkpadt14gen4.remote.csb/
- Mathieu 的 Keep the debt 补丁（Karl 引用）: https://lore.kernel.org/all/cff3e8c36268d9ce47e4b1a4deaf0d8076965ec0.1795771148.git.mathieu.desnoyers@efficios.com/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261212-009
date: '2026-12-12'
subject: "sched/deadline: Add dl_init_tg"
subsystem: sched
type: bug
status: rfc
severity: medium
thread_root_msgid: "<20261109163616.195264-11-yurand2000@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261109163616.195264-11-yurand2000@gmail.com/"
authors: []
maintainers_involved: []
current_version: v7
patch_series:
  - version: v7
    msgid: "<20261109163616.195264-11-yurand2000@gmail.com>"
    date: '2026-11-09'
    summary: "RFC v7 patch 10/29 新增 dl_init_tg（原始 patch 细节不在今日缓存）；tg_set_rt_bandwidth 每次重写 cpu.rt.max 都调用它，父组 __update_parent_runtime 亦然"
    review_outcome: "Karl Mehltretter 报告重写未变的 cpu.rt.max 会重置 dl server 并立即 replenish，令组配额可被绕过；本日无作者/维护者回复"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "dl_init_tg() 在 cpu.rt.max 写入未变化时不应重置 server/debt"
    - "父组 __update_parent_runtime() 的 server 重建路径同样可被相同写入触发"
    - "需与 Mathieu Keep the debt across parameter change 的债务保留模型对齐"
    - "缺原作者回复、修复 patch 与 maintainer review"
    - "RFC 系列整体 29 补丁尚未收敛"
  next_action: "作者复现 Karl 问题，修改 dl_init_tg()/tg_set_rt_bandwidth()/__update_parent_runtime() 使未变写入不重置预算并保留债务，发 v8；维护者评审"
contribution_opportunities:
  - kind: testing
    description: "按 Karl 配置复现重写相同 cpu.rt.max（及 2000/1900 交替）下 C/E、P/Q 的 CPU 分布与 timer 行为，验证修法后未变写入不再刷新预算"
  - kind: review
    description: "检查 dl_init_tg 调用点是否可短路未变写入，确认 dl_server_stop/start 对 throttle server 的 replenish 时序，对照 Mathieu debt 模型"
  - kind: testing
    description: "在 cgroup v1/v2 与 nested delegation 场景验证修复后配额上限与合法变更"
  - kind: discussion
    description: "提出统一 sched_setattr 与 cgroup cpu.rt.max 的保留债务/未变不重置语义，并询问 RFC v7 其余补丁进展"
generated_at: "2026-12-12T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [deadline, cgroup, rt_bandwidth, dl_server]
---
