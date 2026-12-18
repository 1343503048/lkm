---
id: sched-20261217-029
date: '2026-12-17'
subject: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261130130447.2225810-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261217143400.1425832-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Peter Zijlstra
current_version: v3
patch_series:
- version: v1
  msgid: <20261023144811.2230393-1-jpiecuch@google.com>
  date: '2026-10-23'
  summary: 在 task_struct 新增 sched_rq_selected 位跨 wakelist 保留 WF_RQ_SELECTED + selftest
  review_outcome: 回复后扩为 2 补丁并修正描述/测试
- version: v2
  msgid: <20261026114429.209588-1-jpiecuch@google.com>
  date: '2026-10-26'
  summary: patch1 按 Andrea 意见区分两条 wakelist 路径并加 Acked/Reviewed；patch2 按 Sashiko 改测试拓扑
  review_outcome: Tejun Acked-by、Andrea Reviewed-by；Tejun 请求经 sched_ext 路由
- version: v3
  msgid: <20261130130447.2225810-1-jpiecuch@google.com>
  date: '2026-11-30'
  summary: 2 补丁 v3；Tejun 在 patch 1/2 上再次请求经 sched_ext 路由
  review_outcome: 等 Peter 回复路由；今日 Kuba 给 codegen 表，Peter 要求发重编号 flags 的 follow-up
upstream_commit: null
fixes_commit: 3539c6411a7c
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 作者需发 follow-up 重排 WF_RQ_SELECTED/WF_CURRENT_CPU（按 Peter 意见不用 FIELD_*()）
  - 补丁路由（sched_ext vs sched/urgent）尚未由 Peter 今日明确
  - stable 适用性评估未见结论
  next_action: 作者发重编号 follow-up；Peter 确认路由后由 Tejun 经 sched_ext 收取
contribution_opportunities:
- kind: testing
  description: 在更多架构/编译器复测重编号后的 codegen，确认新位布局无退化
- kind: review
  description: 审 follow-up 只做位重编号并核对所有 WF_* 使用点无硬编码掩码依赖
- kind: testing
  description: 在 ≥4 CPU lockdep/KCSAN 内核跑 enq_cpu_selected selftest 并评估 stable
- kind: discussion
  description: 协助明确补丁路由（sched_ext 树 vs sched/urgent）
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 2
related_articles:
- sched-20261124-006
- sched-20261201-004
tags:
- sched_ext
title: 'sched/core: Preserve WF_RQ_SELECTED across queued wakeups'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>：Kuba Piecuch 的 2 补丁系列（RESEND v2）修 `SCX_ENQ_CPU_SELECTED` 经 wakelist 投递的唤醒丢失的问题：`sched_ttwu_pending()` 只跨 wakelist 保留 `WF_MIGRATED`，丢掉了 `WF_RQ_SELECTED`，导致设置了 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 的 BPF 调度器在 `ops.enqueue()` 中被错误告知 `ops.select_cpu()` 未运行，同时 `SCX_EV_SELECT_CPU_FALLBACK` 被少计。patch 1 在 `task_struct` 新增 `sched_rq_selected` 位把 `WF_RQ_SELECTED` 跨 wakelist 传递（`Fixes: 3539c6411a7c`，Tejun Acked-by、Andrea Reviewed-by），patch 2 加 selftest。已按 tip/sched/urgent 基线重发；Tejun 再次表示愿经 sched_ext 收取并请 Peter 确认。
- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-004-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261201-004</a>：系列推进到 **v3**（2026-11-30 发出）；**Tejun Heo 在 v3 patch 1/2 上再次向 Peter Zijlstra 请求经 sched_ext 收取**：「Peter, would it be okay to route this through sched_ext?」。Peter 当日尚未回复，v3 无新代码说明。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-029-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261217-029</a>（今天）：**Kuba Piecuch 给出多编译器代码生成测试结果，Peter Zijlstra 回应要求发 follow-up 重排 flags**——Kuba 在 `sched_ext/for-7.5`（defconfig）上用 GCC 12.5–15.2、Clang 19.1/21.1（x86_64）及 Clang 21.1（arm64、riscv64）测试，`__ttwu_queue_wakelist()` 在所有构建中被内联进 `ttwu_queue_wakelist()`；把 `WF_RQ_SELECTED` 与 `WF_CURRENT_CPU` 位互换（0x80↔0x40）使 `WF_MIGRATED` 与 `WF_RQ_SELECTED` 相邻，可在 Clang 上获得完整收益（`sched_ttwu_pending()` 与 `ttwu_queue_wakelist()` 回到 pre-patch 指令数），但 GCC 不自行折叠且 `ttwu_queue_wakelist()` 略退化；若把两个 `:1` bitfield 合成单个 2-bit `sched_wake_flags` 并用 `FIELD_GET()/FIELD_PREP()`，GCC 也达到完整收益。**Peter Zijlstra** 回复：认为 `FIELD_*()` 做法可能过度、代码不好看，让 GCC 自己变聪明；但同意并请作者**发一个后续补丁把 flag 重新编号**（`please send a follow up patch that renumbers the flags`）。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a> 与 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-004-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261201-004</a>）`ENQUEUE_RQ_SELECTED` 告诉调度类 `->select_task_rq()` 已为该次唤醒运行过，sched_ext 把它暴露为 `SCX_ENQ_CPU_SELECTED`。当 BPF 调度器设置 `SCX_OPS_ALLOW_QUEUED_WAKEUP` 时，唤醒可以经 ttwu wakelist 以两种方式投递：

1. 从 `p->on_cpu` 路径、在 `->select_task_rq()` 之前入 wakelist：此时 `WF_RQ_SELECTED` 本就没置位，`SCX_ENQ_CPU_SELECTED` 为 clear 是对的；
2. 从 `ttwu_queue()`、在 `->select_task_rq()` 之后入 wakelist：此时 `wake_flags` 里有 `WF_RQ_SELECTED`，但 `sched_ttwu_pending()` 只传递 `WF_MIGRATED`，该标志被丢弃，`ops.enqueue()` 被错误地告知 `ops.select_cpu()` 被跳过，`SCX_EV_SELECT_CPU_FALLBACK` 事件也因此少计。

**今天的增量**：在 v3 修复的正确性之上，Kuba 进一步测量了 `task_struct.sched_rq_selected`（或 wake flags 传递方式）对编译器 codegen 的影响：两个 `:1` bitfield 的位布局影响 GCC/Clang 能否将标志提取/打包折叠成少量指令，进而影响 `sched_ttwu_pending()` 与 `ttwu_queue_wakelist()` 的热路径指令数/字节数，以及 `ttwu_do_activate()`、`try_to_wake_up()`、`select_task_rq_fair()` 等函数的小幅变化。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a> 与 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-004-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261201-004</a>）2 补丁（+319/−3）：

- **patch 1/2 `sched/core: Preserve WF_RQ_SELECTED across queued wakeups`**：在 `task_struct` 新增 `unsigned sched_rq_selected:1`（与 `sched_remote_wakeup` 同位，注释解释 wakelist 队列化后不再由 `p->on_cpu` 串行化、该位依赖 `->sched_remote_wakeup` 的同一套可见性保证）；`__ttwu_queue_wakelist()` 保存 `p->sched_rq_selected = !!(wake_flags & WF_RQ_SELECTED)`；`sched_ttwu_pending()` 重建 `wake_flags`（`WF_MIGRATED` + `WF_RQ_SELECTED`）传给 `ttwu_do_activate()`，使 `activate_task()` 带上 `ENQUEUE_RQ_SELECTED`。case 1 不受影响。带 `Fixes: 3539c6411a7c`、`Acked-by: Tejun Heo`、`Reviewed-by: Andrea Righi`。
- **patch 2/2 `selftests/sched_ext: Test SCX_ENQ_CPU_SELECTED with queued wakeups`**：新增 `enq_cpu_selected` selftest，调度器设 `SCX_OPS_ALLOW_QUEUED_WAKEUP`，`ops.select_cpu()` 在 task storage 记录是否运行及 CPU，`ops.enqueue()` 对照 `SCX_ENQ_CPU_SELECTED` 统计 `nr_missing`/`nr_spurious`；每对 ping-pong 任务各自亲和到自己的两个 CPU 并 dispatch 到 `SCX_DSQ_LOCAL`，保证 waker/wakee 不共享 CPU 且 wakee 的 CPU 无其它任务；少于 4 CPU 或无 queued wakeup 时 skip。

**今天提出的 codegen follow-up（Peter 已认可方向）**：

- 把 `WF_RQ_SELECTED`（0x80 → 0x40）与 `WF_CURRENT_CPU`（0x40 → 0x80）互换，使 `WF_MIGRATED` 位于低比特、与 `WF_RQ_SELECTED` 相邻（匹配小端 bitfield 布局）；
- Clang（x86_64/arm64/riscv64）：flag 提取/打包可折叠为单条 shift+mask（x86_64）或单条 `ubfiz`/`bfxil`（arm64，从 3/5 次 bitop 降下），使 `sched_ttwu_pending()` 与 `ttwu_queue_wakelist()` 回到 pre-patch 大小与指令数；
- GCC：互换后不折叠两个 `:1` bitfield（GCC 14/15 的 −1B 只是 `or $0x80,%sil` → `or $0x40,%esi`），并把 `WF_RQ_SELECTED` 移出 bit 7 去掉一条 8-bit `shr $7`，导致 `ttwu_queue_wakelist()` 增加 1–2 条指令；若把该对放在 0x40/0x80（`WF_CURRENT_CPU=0x20`），GCC 回到 +0/+0B 且 Clang 仍折叠；
- 备选：把两个 `:1` bitfield 合成单个 `sched_wake_flags:2` 并用 `FIELD_GET()`/`FIELD_PREP()` —— 在 GCC 上也达到完整收益；但 Peter Zijlstra 认为 `FIELD_*()` 过度且代码不美观，要求只发重编号 flags 的 follow-up 补丁，让 GCC 自己改进。

## 版本演进与当前进展
*current_version: v3（2026-11-30，`<20261130130447.2225810-1-jpiecuch@google.com>`，2 补丁）*。

- v1（2026-10-23）→ v2（2026-10-26）：按 Andrea 意见区分两条 wakelist 路径并修正测试拓扑，加入 Tejun `Acked-by` 与 Andrea `Reviewed-by`。
- RESEND v2（2026-11-24，`<20261123171637.3859594-1-jpiecuch@google.com>`）：rebase 到 tip/sched/urgent，Tejun 请求经 sched_ext 路由（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）。
- v3（2026-11-30，`<20261130130447.2225810-1-jpiecuch@google.com>`）：Tejun 再次请求 Peter 确认路由（<a class="article-ref" href="/lkm/2026/12/01/sched-20261201-004-sched-core-preserve-wf-rq-selected-across-queued-wakeups.html">sched-20261201-004</a>）。
- 2026-12-17（今天）：Kuba 回应 Peter 12-16 关于 codegen 的讨论，给出 `sched_ext/for-7.5` 上多编译器测试表并提议互换 `WF_RQ_SELECTED`/`WF_CURRENT_CPU` 位或 2-bit field；Peter 认可重编号方向、否定 `FIELD_*()` 方案，请作者发 follow-up patch 重排 flags。

## Maintainer 意见与讨论焦点
- **Peter Zijlstra（sched 维护者）**：今天回复（`<20261217144841.GK2160990@noisy.programming.kicks-ass.net>`）——「I'm thinking the FIELD_*() stuff might be overkill, also the code doesn't really look nice when using that. GCC will just have to get smarter ;-)」；同意重编号：「But yeah, please send a follow up patch that renumbers the flags. Thanks!」；此前 12-16 对 v3 的质疑/suggestion 未在今日缓存正文完整给出，但从 Kuba 的回复可确认是就 codegen 提出改进空间。
- **Kuba Piecuch（作者）**：给出 GCC 12.5–15.2 与 Clang 19.1/21.1（x86_64、arm64、riscv64）的详细 delta 表（指令数/字节，去除对齐 NOP）：`swap`（只交换位值、不改 C 代码）与 `2-bit`（`sched_wake_flags:2` + `FIELD_GET/FIELD_PREP`）两方案对比；还提到其他函数（`ttwu_do_activate`、`try_to_wake_up`、`select_task_rq_fair`）在互换位后有 1–3B 缩小。
- **Tejun Heo（sched_ext 维护者）**：此前 `Acked-by` patch 1 并两次请求经 sched_ext 路由收取；今日无新发言。
- **Andrea Righi（sched_ext 维护者）**：此前 `Reviewed-by` patch 1；今日无新发言。
- 无 NAK；路由问题（sched_ext vs sched）在 Peter 参与并批准 follow-up 后有望推进，但他今日未直接重提路由。

## 合入评估
*likelihood=high*。修复小且带复现数据与 selftest、已有 Tejun Acked-by 与 Andrea Reviewed-by，v3 已 rebase；今天 Peter 参与 codegen 讨论并明确要求发重编号 flags 的 follow-up，说明其已深入关注并认可推进方向。*blocking_issues*：① 作者需发 follow-up 重排 `WF_RQ_SELECTED`/`WF_CURRENT_CPU`（按 Peter 意见不用 `FIELD_*()`）；② 补丁路由（经 sched_ext 还是 sched 树）尚未由 Peter 今日明确拍板（Tejun 此前两次询问）；③ stable 适用性评估未见明确结论。*next_action*：作者发重编号 follow-up patch；Peter 确认路由后由 Tejun 经 sched_ext（或 sched/urgent）收取。

## 效果评估
- 此前数据（<a class="article-ref" href="/lkm/2026/11/24/sched-20261124-006-sched-fix-scx-enq-cpu-selected-for-queued-wakeups.html">sched-20261124-006</a>）：4-vCPU VM 上 2 秒约 100k 次 queued wakeup，无 patch 1 时全部出现「`ops.select_cpu()` 被调用但 `SCX_ENQ_CPU_SELECTED` 为 clear」，打 patch 1 后为 0；selftest 自动检测 `nr_missing`/`nr_spurious` 与 `wrong_rq`。
- 今日 codegen 数据（`sched_ext/for-7.5` defconfig；`sched_ttwu_pending` / `ttwu_queue_wakelist` 的指令/字节 delta，「swap」与「2-bit」两种方案）：

  | 构建 | sched_ttwu_pending swap | sched_ttwu_pending 2-bit | ttwu_queue_wakelist swap | ttwu_queue_wakelist 2-bit |
  |---|---|---|---|---|
  | x86_64 GCC 12.5/13.4 | +0 / +0B | −5 / −15B | +1 / +3B | −5 / −14B |
  | x86_64 GCC 14.3 | +0 / −1B | −5 / −17B | +2 / +6B | −4 / −9B |
  | x86_64 GCC 15.2 | +0 / −1B | −5 / −18B | +2 / +5B | −4 / −14B |
  | x86_64 Clang 19.1/21.1 | −4 / −11B | −4 / −11B | −4 / −16B | −4 / −17B |
  | arm64 Clang 21.1 | −2 / −8B | −2 / −8B | −4 / −16B | −4 / −16B |
  | riscv64 Clang 21.1 | −3 / −8B | −3 / −8B | −3 / −8B | −3 / −8B |

  「2-bit」方案在测试的所有构建中让两个函数回到 pre-patch 大小与指令数（x86_64 Clang 与 swap 差 1B 是 store 的 REX 前缀）。其他函数（`ttwu_do_activate()`、`try_to_wake_up()`、`select_task_rq_fair()`）互换位后有小幅缩小（2–3B，GCC/Clang 不同）；报告结尾有更多内容在缓存中被截断，未完整获取到。

## 我可以参与的点
- **testing**：按作者方法在更多架构/编译器（GCC 16/clang 22、powerpc/s390 等）复测重编号后的指令数，确认新位布局在小端外架构也至少不退化。
- **review**：审阅 follow-up 补丁只做位重编号（不引入 `FIELD_*()`），并核对 `WF_MIGRATED`/`WF_RQ_SELECTED`/`WF_CURRENT_CPU` 所有用户处无按位掩码硬编码依赖。
- **testing**：在 ≥4 CPU 的 lockdep/KCSAN 内核运行 `enq_cpu_selected` selftest 并在 sched_ext/for-7.5 或最新 for-next 上回归；协助评估是否需 `Cc: stable`。
- **discussion**：在列表上协助明确补丁路由（经 sched_ext 树还是 sched/urgent），推动 Peter 给出最终收取路径。

## 参考链接
- Kuba 今日 codegen 测试回复: https://lore.kernel.org/all/20261217143400.1425832-1-jpiecuch@google.com/
- Peter Zijlstra 今日回复（要求重编号 follow-up 补丁）: https://lore.kernel.org/all/20261217144841.GK2160990@noisy.programming.kicks-ass.net/
- RESEND v2 cover: https://lore.kernel.org/all/20261123171637.3859594-1-jpiecuch@google.com/
- v3 cover: https://lore.kernel.org/all/20261130130447.2225810-1-jpiecuch@google.com/
- v3 patch 1/2: https://lore.kernel.org/all/20261130130447.2225810-2-jpiecuch@google.com/
- Peter 12-16 被回复消息: https://lore.kernel.org/all/20261216090127.GG2160990@noisy.programming.kicks-ass.net/
- tip-bot commit: 未获取到
- stable backport: 未获取到
