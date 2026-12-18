---
id: sched-20261129-011
date: '2026-11-29'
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
  review_outcome: 11-23 合入 tip：两修复进 sched/urgent，selftest 进 sched/core；11-29 selftest
    以 74ce3843 再次 tip-bot 通知
upstream_commit: 74ce3843347b0fe192e9bf29f46e1a266515defa
fixes_commit: 3dcac251b066
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 两修复随 sched/urgent 与 stable 回合；selftest 随 sched/core 合并窗口
contribution_opportunities:
- kind: testing
  description: 真实 SMT 硬件与 mwait/poll 下按默认/-t/-n 运行 cs_forceidle_test，并验证 cgroup+schedstats
    UAF 路径
- kind: review
  description: 核对 selftest 的 Makefile/.gitignore/config 集成与两分支组合行为
- kind: discussion
  description: 跟踪 stable 回合时两修复与 selftest 的配对关系
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261118-002
- sched-20261120-003
- sched-20261123-020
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
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-020-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261123-020</a>：**v2 已合入 tip**——11-23 两轮 tip-bot 通知：`sched/core: Clear a stale rq->core_pick after dequeue` 进入 sched/urgent（commit `b704f052aa943903be7140fa8bd805b1de9d5afb`，初版 `bf437249e07b`）；`sched/core: Don't take the idle fast path while the core is forced idle` 进入 sched/urgent（commit `029c90c449bfe0e200cdeb24c5b1a775764c0006`，初版 `cf2126c9b989`）；`selftests/sched: Add a test for stuck forced idle under core scheduling` 进入 sched/core（commit `c47af85667065c6dd5b79564203c2d29948ef60e`）。均署名 Ibrahim Elshahed / Co-developed-by Roman Kagan / Signed-off-by Peter Zijlstra / Signed-off-by Ingo Molnar，前两枚带 Cc: stable。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-011-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261129-011</a>（今天）：tip-bot 再次通知 `selftests/sched: Add a test for stuck forced idle under core scheduling` 合入 **tip/sched/core**，commit `74ce3843347b0fe192e9bf29f46e1a266515defa`（AuthorDate Fri, 20 Nov 2026 10:58:22，Committer Ingo Molnar，CommitterDate Sun, 29 Nov 2026 14:57:37 +01:00）；新增 `cs_forceidle_test`（471 行）及其 Makefile/.gitignore/config fragment（补 `CONFIG_SCHED_CORE`）。本日缓存未见对代码逻辑的新争议。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-002-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-i.html">sched-20261118-002</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-003-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261120-003</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-020-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261123-020</a>）core scheduling（SMT 隔离）下，core-wide 选择会把 pick 留到 idle sibling 的 `rq->core_pick` 并强制另一 sibling idle。若被选任务在 idle sibling 调度前被迁移走、且那是它唯一任务，SM_IDLE fast path（v6.12+，commit `3dcac251b066`）会让该 sibling 无 pick 地回 idle——core 随后带着残留状态强制 idle、无事可跑，且 forced-idle 记账继续使用过期指针，甚至在任务与其 cgroup 释放之后仍读写（UAF）。v1 两补丁：修复 fast path 后残留 `core_pick` 状态、避免 idle 重入队时跳过待处理 core-wide pick。

本日 tip-bot 的 selftest 提交信息交代了测试覆盖的两个问题：其一，core-wide 选择为 idle SMT sibling 选中的任务若在 sibling 调度前被迁移走，core 不能一直保持 forced idle（被留下 pick 也不能在任务释放后继续使用）；其二，留下的 `rq->core_pick` 若指向已释放任务，会向已释放任务/cgroup 记 forced idle 时间并在 `__cgroup_account_cputime_field()` 崩溃（或 KASAN 报 use-after-free）。

## 技术方案

v2 三补丁（`base-commit: d7e670601af6`）：

- **patch 1/3 `Clear a stale rq->core_pick after dequeue`**：被选任务 dequeue 时清 `rq->core_pick`（以及 `rq->core_dl_server`）。commit 正文：core-wide 选择把选中任务留在该 sibling 的 `rq->core_pick` 直到该 sibling 的 `pick_next_task()` 消费；若任务被 dequeue（如迁移走），指针会残留到下一次 `pick_next_task()` 覆盖，期间 `__sched_core_account_forceidle()` 继续把 forced idle 记给已不在该 rq 运行的任务，schedstats 开启时甚至对已退出任务的 cgroup 记账。`Fixes: 4feee7d12603 ("sched/core: Forced idle accounting")`，`Cc: stable`。
- **patch 2/3 `Don't take the idle fast path while the core is forced idle`**：丢弃 v1 的 `rq->core_pick` 检查（Peter 指出有 patch 1 后 pending pick 必在其 rq 上、空 runqueue 必无 pick），仅当 core 处于 forced idle 时不走 SM_IDLE fast path；否则 core 可能保持 forced idle 无任务运行、或 idle sibling 的 stale `rq->core_pick` 导致 oops（写已释放 cgroup，`__cgroup_account_cputime_field+0x3c/0x70` ← `__sched_core_account_forceidle`）。`Fixes: 3dcac251b066 ("sched/core: Introduce SM_IDLE and an idle re-entry fast-path in __schedule()")`，`Cc: stable`。改标题与 changelog，`Co-developed-by: Roman Kagan`。
- **patch 3/3 `selftests/sched: Add a test for stuck forced idle under core scheduling`**：新增 `cs_forceidle_test`（471 行）。测试逻辑（本日 commit 正文）：
  - 一个 SMT core 的 siblings A/B 上，一个带自有 cookie 的任务 U 在 A 循环 yield；每次尝试唤醒 B 上另一 cookie 的 SCHED_FIFO 任务 V，使 core-wide 选择为 B 选 V 并强制 A idle，然后在 0-50us 后把 V 迁移到另一 core 的 CPU；U 必须在 20ms（`STALL_MS`）内恢复推进，否则记为 stall，首次测试有任一 stall 即失败。
  - 第二测试（默认开启，`-n` 跳过）：每个 V 放入独立 cgroup；stall 后 kill V、移除 cgroup、等 100ms（`FREE_WAIT_MS`）让 RCU 释放任务与 cgroup，再在 B 跑短命任务——若内核把已释放 V 留在 B 的 `rq->core_pick`，会对已释放任务/cgroup 记 forced idle 并崩溃/触发 KASAN UAF；forced idle 记账依赖 schedstats，测试在关闭时临时打开。
  - 默认运行 30s（`-t` 可调）；非 root、无 SMT core 与另外两个 online CPU、无 core scheduling 时跳过；config fragment 同时列出 `CONFIG_SCHED_CORE`（`cs_prctl_test` 也需要）。

本日 commit `74ce3843` 的 Makefile 变更：`TEST_GEN_FILES := cs_prctl_test cs_dl_server_test`、`TEST_PROGS := cs_prctl_test cs_dl_server_test`、新增 `TEST_GEN_PROGS := cs_forceidle_test`；`.gitignore` 增加 `cs_forceidle_test`。

## 版本演进与当前进展

*current_version: v2（2026-11-20，`<20261120105822.7770-1-lshahed@amazon.de>`，3 补丁）*。

- v1（`<20261117142704.6878-1-lshahed@amazon.de>`）：2 补丁，修 SM_IDLE fast path 后 `core_pick`/forced-idle 状态残留；Peter 质疑 patch 2 条件冗余、建议补 selftests。
- v2（`<20261120105822.7770-1-lshahed@amazon.de>`）：3 补丁，按 Peter 意见去条件冗余、新增 selftest。
- 2026-11-23：前两枚修复合入 `tip/sched/urgent`（`b704f052aa94`、`029c90c449bf`），selftest 合入 `tip/sched/core`（此前记录 commit `c47af8566706`）。
- 2026-11-29（今天）：tip-bot 显示同名 selftest 补丁以 commit `74ce3843347b0fe192e9bf29f46e1a266515defa` 合入 `tip/sched/core`（CommitterDate 2026-11-29 14:57:37 +01:00）。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v1 时质疑 patch 2 的 `rq->core_pick` 条件冗余、建议补 selftests；v2 作者全盘采纳（「Right, the check only mattered without patch 1. I'll drop it in v2 and keep only core_forceidle_count.」）；合入署名 Signed-off-by Peter Zijlstra。
- **Ingo Molnar（sched 维护者）**：将前两枚修复合入 sched/urgent、selftest 合入 sched/core；今日 tip-bot 显示其再次将 selftest（`74ce3843`）合入 `sched/core`（CommitterDate 2026-11-29）。
- **Roman Kagan（Amazon，Co-developed-by）**：与 Ibrahim 共同开发。
- 无 NAK、无未决分歧；今日未见代码层面新讨论。

## 合入评估

*likelihood=merged*。两枚修复合入 tip/sched/urgent（带 Cc: stable），selftest 已在 tip/sched/core 合入（今日 commit `74ce3843`）。*blocking_issues*：无。*next_action*：两修复随 sched/urgent 及 stable 回合（见今日 `[GIT PULL] scheduler fixes`）；selftest 随 sched/core 合并窗口，关注其在主线与 stable 的可用性。

## 效果评估

作者此前（v2）给出的量化测试（tip sched/core `d7e670601af6`、schedstats=enable）：KVM guest 2c×2t、无补丁时两次 boot 都在 `__cgroup_account_cputime_field()` oops；v2 6 次 240s boot（972562 次尝试）无 stuck forced idle、无 oops，no-migrate 对照（194596 次）干净。`cs_forceidle_test`：无补丁 11 次全崩（0.4-2.2s 内，KASAN 下首发 slab-UAF in `__account_forceidle_time()`），v2 10/10 通过 0 stall、dmesg 干净；单独 patch 1 仍有 42/43/34 stall、patch 2 单独 0 stall。本日 commit 正文未新增性能数据。

## 我可以参与的点

- **testing**：在真实 SMT 硬件（非 KVM 2c×2t）与不同 idle 状态（mwait/poll）下按默认 30s、`-t` 与 `-n` 参数运行 `cs_forceidle_test`，并验证 cgroup v2 + schedstats 模式下 UAF 路径不触发。
- **review**：核对 `cs_forceidle_test` 的 Makefile/`.gitignore`/config fragment 集成（`TEST_GEN_PROGS`、`CONFIG_SCHED_CORE`），确认 v2 修复在 sched/urgent 与 selftest 在 sched/core 上的组合行为一致。
- **discussion**：跟踪 stable 回合时两枚修复（`Fixes: 4feee7d12603`、`3dcac251b066`）与 selftest 的配对关系。

## 参考链接

- v2 cover: https://lore.kernel.org/all/20261120105822.7770-1-lshahed@amazon.de/
- v1 cover: https://lore.kernel.org/all/20261117142704.6878-1-lshahed@amazon.de/
- tip-bot selftest（今天，sched/core）: https://lore.kernel.org/all/179596116805.1190409.17865526705472962653.tip-bot2@tip-bot2/
- Ingo `[GIT PULL] scheduler fixes`（今天）: https://lore.kernel.org/all/awwwY8hActOg4A7U@gmail.com/
- tip-bot Clear stale core_pick（前序）: https://lore.kernel.org/all/179542706629.92412.731576680350374623.tip-bot2@tip-bot2/
- tip-bot Don't take idle fast path（前序）: https://lore.kernel.org/all/179542706459.92412.897398883218691952.tip-bot2@tip-bot2/
