---
id: sched-20261207-009
date: '2026-12-07'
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
  summary: 3 补丁：按 Peter 意见去条件冗余、新增 cs_forceidle_test selftest
  review_outcome: 两修复进 tip/sched/urgent；selftest 经 c47af856、74ce3843 后于 12-07 以 a3130bca
    合入 tip/sched/core
upstream_commit: a3130bcaad88780910e90a873dfbb976ebd5f29a
fixes_commit: 3dcac251b066
merged_branch: tip/sched/core
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 随 sched/core/sched/urgent 合并窗口进入主线；跟踪两枚修复的 stable 回合与 selftest 可用性
contribution_opportunities:
- kind: testing
  description: 真实 SMT 硬件与 mwait/poll 下按默认/-t/-n 运行 cs_forceidle_test，并验证 cgroup+schedstats
    UAF 路径
- kind: review
  description: 核对 selftest 的 Makefile/.gitignore/config 集成与 a3130bca 相对旧提交的差异
- kind: discussion
  description: 跟踪 stable 回合时两枚修复与 selftest 的配对关系
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261118-002
- sched-20261120-003
- sched-20261123-020
- sched-20261129-011
tags:
- core_sched
- crash
- hyperthreading
title: 'sched/core: Fix stale core_pick and forced idle after SM_IDLE fast path'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-002-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-i.html">sched-20261118-002</a>：Ibrahim Elshahed（Amazon）发两补丁系列修复 core scheduling 的 SM_IDLE fast path 问题：当 idle 任务经 fast path 重新入队/被选中后，`rq->core_pick` 与 forced-idle 状态可能残留过期值，导致 core-wide 选择误判；Peter Zijlstra 质疑 patch 2 的 `rq->core_pick` 条件冗余并建议补 selftests。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-003-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261120-003</a>：**v2 发出，扩为 3 补丁**——patch 1 在 dequeue 时清 `rq->core_pick`，patch 2 改为「forced idle 时 idle CPU 不走 SM_IDLE fast path」，patch 3 新增 `cs_forceidle_test` selftest；作者给出测试矩阵（复现 oops/UAF，有补丁 0 stall）。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-020-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261123-020</a>：**v2 合入 tip**——两枚修复合入 `tip/sched/urgent`（`b704f052aa94`、`029c90c449bf`，带 Cc stable），selftest 合入 `tip/sched/core`（初版 commit `c47af8566706`）。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-011-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261129-011</a>：tip-bot 再次通知 selftest 以 `74ce3843347b0fe192e9bf29f46e1a266515defa` 合入 `tip/sched/core`；作者与 Peter 的讨论已收敛，无新争议。
- sched-20261207（今天）：**tip-bot2 再次通知同一 selftest 补丁合入 `tip/sched/core`**——commit 更新为 `a3130bcaad88780910e90a873dfbb976ebd5f29a`（Author Ibrahim Elshahed，AuthorDate 2026-11-20 10:58:22，Committer Ingo Molnar，CommitterDate 2026-12-07 10:53:58 +01:00），新增 `tools/testing/selftests/sched/cs_forceidle_test.c`（471 行）并更新 `.gitignore` 与 `Makefile`（`TEST_GEN_PROGS := cs_forceidle_test`、config fragment 补 `CONFIG_SCHED_CORE`）。两枚核心修复仍在 `tip/sched/urgent`（`b704f052aa94`、`029c90c449bf`）；本日无代码争议。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-002-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-i.html">sched-20261118-002</a> / <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-003-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261120-003</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-020-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261123-020</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-011-sched-core-fix-stale-core-pick-and-forced-idle-after-sm-idle.html">sched-20261129-011</a>）core scheduling（SMT 隔离）下，core-wide 选择会把 pick 留到 idle sibling 的 `rq->core_pick` 并强制另一 sibling idle。若被选任务在 idle sibling 调度前被迁移走、且那是它唯一任务，SM_IDLE fast path 会让该 sibling 无 pick 地回 idle——core 随后带着残留状态强制 idle、无事可跑，且 forced-idle 记账继续使用过期指针，甚至在任务与其 cgroup 释放之后仍读写（UAF/oops）。

`cs_forceidle_test`（本日 commit message 原文）检查两个问题：

- 一个 core 在被 core-wide 选择选中、准备给 idle SMT sibling 的任务于 sibling 调度前被迁移走后，不能一直保持 forced idle；留下的 pick 也不能在任务释放后被使用。
- 留下的 `rq->core_pick` 若指向已释放任务，会向该任务及其 cgroup 记 forced idle 时间，在 `__cgroup_account_cputime_field()` 崩溃或 KASAN 报 use-after-free。

## 技术方案

v2 三补丁（`base-commit: d7e670601af6`）：

- **patch 1/3 `Clear a stale rq->core_pick after dequeue`**：被选任务 dequeue 时清 `rq->core_pick`（以及 `rq->core_dl_server`），避免指针残留到下一次 `pick_next_task()` 覆盖，期间 forced-idle 记账继续记给已不在该 rq 运行的任务。`Fixes: 4feee7d12603 ("sched/core: Forced idle accounting")`，`Cc: stable`。
- **patch 2/3 `Don't take the idle fast path while the core is forced idle`**：丢弃 v1 的 `rq->core_pick` 检查，仅在 core 处于 forced idle 时不走 SM_IDLE fast path；否则 core 可能保持 forced idle 无任务运行，或 stale `rq->core_pick` 导致向已释放 cgroup 记账的 oops。`Fixes: 3dcac251b066 ("sched/core: Introduce SM_IDLE and an idle re-entry fast-path in __schedule()")`，`Cc: stable`。
- **patch 3/3 `selftests/sched: Add a test for stuck forced idle under core scheduling`**（本日合入版 commit message）：
  - 一个 SMT core 的 siblings 上，一个带自有 cookie 的任务循环 yield；每次尝试唤醒另一 sibling 上另一 cookie 的 SCHED_FIFO 任务，使 core-wide 选择为后者选中并强制前者 idle，随后在 0–50 us 后把它迁移到另一 core 的 CPU；yielding 任务必须在 20 ms 内恢复推进，否则记为 stall，第一项测试有任何 stall 即失败。
  - woken 任务放入独立 cgroup；发生 stall 后测试 kill 它、移除 cgroup、等 100 ms 让 RCU 释放任务与 cgroup，再在 sibling 上跑短命任务——若内核把已释放任务留在 sibling 的 `rq->core_pick`，就会对已释放任务/cgroup 记 forced idle 并在 `__cgroup_account_cputime_field()` 崩溃或触发 KASAN UAF；forced idle 记账依赖 schedstats，测试在关闭时临时打开；第二项测试默认开启，可用 `-n`、无 cgroup v2 或无 schedstats 时跳过。
  - 默认运行 30 s，`-t` 可调时长；非 root、无 SMT core 与另外两个 online CPU、无 core scheduling 时跳过；config fragment 同时列出 `CONFIG_SCHED_CORE`（`cs_prctl_test` 也需要）。

本日 tip-bot 提交的 `Makefile`/`.gitignore` 集成：`.gitignore` 增加 `cs_forceidle_test`，`Makefile` 将其加入测试目标。

## 版本演进与当前进展

*current_version: v2（2026-11-20，`<20261120105822.7770-1-lshahed@amazon.de>`，3 补丁）*。

- v1（`<20261117142704.6878-1-lshahed@amazon.de>`）：2 补丁，修 SM_IDLE fast path 后 `core_pick`/forced-idle 状态残留；Peter 质疑 patch 2 条件冗余、建议补 selftests。
- v2（2026-11-20）：3 补丁，去条件冗余并新增 selftest。
- 2026-11-23：两枚修复合入 `tip/sched/urgent`（`b704f052aa94`、`029c90c449bf`），selftest 进 `tip/sched/core`（`c47af8566706`）。
- 2026-11-29：selftest 以 `74ce3843` 再次 tip-bot 通知合入 `tip/sched/core`。
- **2026-12-07（今天）**：selftest 再以 commit `a3130bcaad88780910e90a873dfbb976ebd5f29a` 由 tip-bot2 通知合入 `tip/sched/core`（Committer Ingo Molnar，CommitterDate 2026-12-07 10:53:58 +01:00）；两枚修复 commit 不变（`tip/sched/urgent`）。本日无新 review/版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：v1 时指出 patch 2 的 `rq->core_pick` 条件冗余（有 patch 1 后 pending pick 必在其 rq 上、空 runqueue 必无 pick），作者采纳并去掉；他并建议加 selftest；最终三枚均 Signed-off-by Peter Zijlstra。
- **Ingo Molnar（sched 维护者）**：将修复收入 `tip/sched/urgent`、selftest 收入 `tip/sched/core`，并作为 committer 于本日 10:53:58 +01:00 将 selftest 以 `a3130bca` 合入 `tip/sched/core`。
- **Roman Kagan（Amazon，Co-developed-by）**：与 Ibrahim 共同开发 v2 的 forced-idle/SM_IDLE 修复。
- 无 NAK、无未决分歧；本日仅 tip-bot 合入通知，无新讨论。

## 合入评估

*likelihood=merged*。两枚修复合入 `tip/sched/urgent`（带 Cc stable），selftest 已合入 `tip/sched/core`（本日最终通知 commit `a3130bcaad88780910e90a873dfbb976ebd5f29a`）。*blocking_issues*：无。*next_action*：随 `sched/urgent` / `sched/core` 合并窗口进入主线；跟踪两枚修复的 stable 回合与 `cs_forceidle_test` 在稳定分支的可用性。注意本日 commit `a3130bca` 与此前通知的 `c47af856`、`74ce3843` 为同一 selftest 补丁的不同提交版本，合并窗口后应以最终提交为准。

## 效果评估

（承接此前测试数据）v2 作者给出的量化测试（tip sched/core `d7e670601af6`、schedstats=enable）：KVM guest 2c×2t、无补丁时两次 boot 都在 `__cgroup_account_cputime_field()` oops；v2 6 次 240s boot（972562 次尝试）无 stuck forced idle、无 oops，no-migrate 对照（194596 次）干净。`cs_forceidle_test`：无补丁 11 次全崩（0.4–2.2s 内，KASAN 下首发 slab-UAF in `__account_forceidle_time()`），v2 10/10 通过 0 stall、dmesg 干净；单独 patch 1 仍有 42/43/34 stall、patch 2 单独 0 stall。本日 commit message 未新增性能数据。

## 我可以参与的点

- **testing**：在真实 SMT 硬件（非 KVM 2c×2t）与不同 idle 状态（mwait/poll）下按默认 30s、`-t` 与 `-n` 参数运行 `cs_forceidle_test`，并验证 cgroup v2 + schedstats 模式下 UAF 路径不触发。
- **review**：核对 `cs_forceidle_test` 的 `Makefile`/`.gitignore`/config fragment 集成（`TEST_GEN_PROGS`、`CONFIG_SCHED_CORE`），确认 `a3130bca` 与此前 `74ce3843`/`c47af856` 的内容差异仅来自合并窗口重排。
- **discussion**：跟踪 stable 回合时两枚修复（`Fixes: 4feee7d12603`、`3dcac251b066`）与 selftest 的配对关系，并在主线 pull 后确认两枚修复是否随本轮 sched/urgent pull 进入主线。

## 参考链接

- tip-bot2 selftest（今天，sched/core）: https://lore.kernel.org/all/179663743993.2286038.18035665351813979145.tip-bot2@tip-bot2/
- v2 cover: https://lore.kernel.org/all/20261120105822.7770-1-lshahed@amazon.de/
- v1 cover: https://lore.kernel.org/all/20261117142704.6878-1-lshahed@amazon.de/
- tip Gitweb（selftest）: https://git.kernel.org/tip/a3130bcaad88780910e90a873dfbb976ebd5f29a
- stable backport: 未获取到
