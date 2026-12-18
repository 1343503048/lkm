---
id: sched-20261123-020
date: '2026-11-23'
subject: 'sched/core: Fix stale core_pick and forced idle after SM_IDLE fast path'
subsystem: sched
type: bug
status: merged_tip
severity: high
thread_root_msgid: <20261120105822.7770-1-lshahed@amazon.de>
lore_url: https://lore.kernel.org/all/20261120105822.7770-1-lshahed@amazon.de/
authors:
- Ibrahim Elshahed
maintainers_involved:
- Peter Zijlstra
- Ingo Molnar
current_version: v2
patch_series:
- version: v1
  msgid: <20261117142704.6878-1-lshahed@amazon.de>
  date: '2026-11-17'
  summary: 2 补丁：修 SM_IDLE fast path 后 core_pick/forced-idle 状态残留
  review_outcome: Peter 质疑 patch 2 条件冗余、建议补 selftests
- version: v2
  msgid: <20261120105822.7770-1-lshahed@amazon.de>
  date: '2026-11-20'
  summary: 3 补丁：按 Peter 意见去条件冗余、新增 selftest
  review_outcome: 11-23 合入 tip：两修复进 sched/urgent，selftest 进 sched/core
upstream_commit: b704f052aa943903be7140fa8bd805b1de9d5afb
fixes_commit: 3dcac251b066
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待随 sched/urgent 进入主线并回合 stable；selftest 随 sched/core 合并
contribution_opportunities:
- kind: review
  description: 核对 patch 2 非 forceidle 场景选择语义副作用与 selftest UAF 捕获
- kind: testing
  description: 真实 SMT 硬件与 mwait/poll idle 状态复跑 cs_forceidle_test，并在 stable 回归
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 5
related_articles:
- sched-20261118-002
- sched-20261120-003
tags:
- core_sched
- crash
- hyperthreading
title: 'sched/core: Fix stale core_pick and forced idle after SM_IDLE fast path'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-002-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-i.html">sched-20261118-002</a>：Ibrahim Elshahed（Amazon）发两补丁系列修复 core scheduling 的 SM_IDLE fast path 下 `rq->core_pick` 与 forced-idle 状态残留；Peter Zijlstra 质疑 patch 2 条件冗余、建议补 selftests。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-003-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261120-003</a>：**v2 发出，扩为 3 补丁**，按 Peter 意见重做：patch 1 在 dequeue 时清 `rq->core_pick`，patch 2 丢弃原 `rq->core_pick` 检查、改为「forced idle 时 idle CPU 不走 SM_IDLE fast path」，patch 3 新增 selftest。作者给出完整测试矩阵（复现 oops/UAF、无补丁下崩溃、有补丁下 0 stall）。此前的 UAF 现可稳定复现并已被 v2 修复。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-020-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261123-020</a>（今天）：**v2 已合入 tip**——11-23 两轮 tip-bot 通知：`sched/core: Clear a stale rq->core_pick after dequeue` 进入 sched/urgent（commit `b704f052aa943903be7140fa8bd805b1de9d5afb`，初版 `bf437249e07b`）；`sched/core: Don't take the idle fast path while the core is forced idle` 进入 sched/urgent（commit `029c90c449bfe0e200cdeb24c5b1a775764c0006`，初版 `cf2126c9b989`）；`selftests/sched: Add a test for stuck forced idle under core scheduling` 进入 sched/core（commit `c47af85667065c6dd5b79564203c2d29948ef60e`）。均署名 Ibrahim Elshahed / Co-developed-by Roman Kagan / Signed-off-by Peter Zijlstra / Signed-off-by Ingo Molnar，前两枚带 Cc: stable。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-002-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-i.html">sched-20261118-002</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-003-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261120-003</a>）core scheduling（SMT 隔离）下，core-wide 选择会把 pick 留到 idle sibling 的 `rq->core_pick` 并强制另一 sibling idle。若被选任务在 idle sibling 调度前被迁移走、且那是它唯一任务，SM_IDLE fast path（v6.12+，commit `3dcac251b066`）会让该 sibling 无 pick 地回 idle——core 随后带着残留状态强制 idle、无事可跑，且 forced-idle 记账继续使用过期指针，甚至在任务与其 cgroup 释放之后仍读写（UAF）。v1 两补丁：修复 fast path 后残留 `core_pick` 状态、避免 idle 重入队时跳过待处理 core-wide pick。

## 技术方案

v2 三补丁（`base-commit: d7e670601af6`）：

- **patch 1/3 `Clear a stale rq->core_pick after dequeue`**：被选任务 dequeue 时清 `rq->core_pick`（以及 `rq->core_dl_server`）。commit 正文：core-wide 选择把选中任务留在该 sibling 的 `rq->core_pick` 直到该 sibling 的 `pick_next_task()` 消费；若任务被 dequeue（如迁移走），指针会残留到下一次 `pick_next_task()` 覆盖，期间 `__sched_core_account_forceidle()` 继续把 forced idle 记给已不在该 rq 运行的任务，schedstats 开启时甚至对已退出任务的 cgroup 记账。`Fixes: 4feee7d12603 ("sched/core: Forced idle accounting")`，`Cc: stable`。
- **patch 2/3 `Don't take the idle fast path while the core is forced idle`**：丢弃 v1 的 `rq->core_pick` 检查（Peter 指出有 patch 1 后 pending pick 必在其 rq 上、空 runqueue 必无 pick），仅当 core 处于 forced idle 时不走 SM_IDLE fast path；否则 core 可能保持 forced idle 无任务运行、或 idle sibling 的 stale `rq->core_pick` 导致 oops（写已释放 cgroup，`__cgroup_account_cputime_field+0x3c/0x70` ← `__sched_core_account_forceidle`）。`Fixes: 3dcac251b066 ("sched/core: Introduce SM_IDLE and an idle re-entry fast-path in __schedule()")`，`Cc: stable`。改标题与 changelog，`Co-developed-by: Roman Kagan`。
- **patch 3/3 `selftests/sched: Add a test for stuck forced idle under core scheduling`**：新增 `cs_forceidle_test`（471 行），在一个 SMT core 上：一个带自有 cookie 的任务在一个 sibling 循环 yield，每次尝试唤醒另一 sibling 上另一 cookie 的 SCHED_FIFO 任务使 core-wide 选择选中它并强制第一 sibling idle，然后在 0-50us 内把它迁移到另一 core；yielding 任务必须在 20ms 内恢复推进，否则记为 stall，首次测试有任一 stall 即失败。第二个测试把被唤醒任务放进独立 cgroup，stall 后 kill 任务、移除 cgroup、等 RCU 100ms 释放后在 sibling 上跑短命任务，若内核仍保留已释放任务在 `rq->core_pick` 则会把 forced idle 记账写到已释放任务/cgroup 并在 `__cgroup_account_cputime_field()` 崩溃或 KASAN UAF；该测试默认开启（`-n` 跳过，无 cgroup v2 或 schedstats 也跳过）。测试默认跑 30s（`-t` 可调），非 root、无 SMT core/两个其它 online CPU、无 core scheduling 时跳过；config fragment 补充 `CONFIG_SCHED_CORE`。

## 版本演进与当前进展

*current_version: v2（2026-11-20，`<20261120105822.7770-1-lshahed@amazon.de>`，3 补丁）*。

- **v1**（`<20261117142704.6878-1-lshahed@amazon.de>`）：2 补丁，修 SM_IDLE fast path 后 `core_pick`/forced-idle 状态残留；Peter 质疑 patch 2 条件冗余、建议补 selftests。
- **v2**（`<20261120105822.7770-1-lshahed@amazon.de>`）：3 补丁，按 Peter 意见去条件冗余、新增 selftest。
- **2026-11-23（今天）**：前两枚修复合入 `tip/sched/urgent`（`b704f052aa94`、`029c90c449bf`，初版 `bf437249e07b`、`cf2126c9b989`），selftest 合入 `tip/sched/core`（`c47af8566706`，初版 `c47af...` 同枚）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v1 时质疑 patch 2 的 `rq->core_pick` 条件冗余、建议补 selftests；v2 作者全盘采纳（「Right, the check only mattered without patch 1. I'll drop it in v2 and keep only core_forceidle_count.」）；今日 tip-bot 显示 Peter 与 Ingo 已 Signed-off/合入。
- **Ingo Molnar（sched 维护者）**：将前两枚修复合入 sched/urgent、selftest 合入 sched/core。
- **Roman Kagan（Amazon，Co-developed-by）**：与 Ibrahim 共同开发。
- 无 NAK、无未决分歧；v2 回应了全部既有意见。

## 合入评估

*likelihood=merged*。3 补丁已进入 tip：两修复进 `sched/urgent`（带 Cc: stable），selftest 进 `sched/core`。*blocking_issues*：无。*next_action*：等待随 sched/urgent 进入主线并回合 stable；selftest 在 sched/core 的合入节奏跟随合并窗口。

## 效果评估

作者此前（v2）给出的量化测试（tip sched/core `d7e670601af6`、schedstats=enable）：KVM guest 2c×2t、无补丁时两次 boot 都在 `__cgroup_account_cputime_field()` oops；v2 6 次 240s boot（972562 次尝试）无 stuck forced idle、无 oops，no-migrate 对照（194596 次）干净。`cs_forceidle_test`：无补丁 11 次全崩（0.4-2.2s 内，KASAN 下首发 slab-UAF in `__account_forceidle_time()`），v2 10/10 通过 0 stall、dmesg 干净；单独 patch 1 仍有 42/43/34 stall、patch 2 单独 0 stall。今日合入 commit 正文未新增性能数据。

## 我可以参与的点

- **review**：核对 patch 2 的「forced idle 时跳过 SM_IDLE fast path」是否在非 forceidle 场景带来选择语义副作用；复核 selftest 对 UAF 的捕获是否充分。
- **testing**：在真实 SMT 硬件（非 KVM 2c×2t）与不同 idle 状态（mwait/poll）下复跑 `cs_forceidle_test`；在 stable 分支回归。

## 参考链接

- v2 cover: https://lore.kernel.org/all/20261120105822.7770-1-lshahed@amazon.de/
- v1 cover: https://lore.kernel.org/all/20261117142704.6878-1-lshahed@amazon.de/
- tip-bot Clear stale core_pick（rebased）: https://lore.kernel.org/all/179542706629.92412.731576680350374623.tip-bot2@tip-bot2/
- tip-bot Don't take idle fast path（rebased）: https://lore.kernel.org/all/179542706459.92412.897398883218691952.tip-bot2@tip-bot2/
- tip-bot selftest: https://lore.kernel.org/all/179542773559.92412.12982399186905365467.tip-bot2@tip-bot2/
