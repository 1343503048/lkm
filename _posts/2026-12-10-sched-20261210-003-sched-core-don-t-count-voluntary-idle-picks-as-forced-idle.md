---
id: sched-20261210-003
date: '2026-12-10'
subject: 'sched/core: Don''t count voluntary idle picks as forced idle'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261201120123.3678974-1-jpiecuch@google.com>
lore_url: https://lore.kernel.org/all/20261209184735.68735-1-jpiecuch@google.com/
authors:
- Kuba Piecuch
maintainers_involved:
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261201120123.3678974-1-jpiecuch@google.com>
  date: '2026-12-01'
  summary: 把 core_forceidle_count/seq 递增移入 cookie mismatch 分支的 idle fallback，避免把 voluntary
    idle 计为 forced idle；新增 core_forceidle selftest
  review_outcome: Tejun Heo 对 patch 1 给 Acked-by；Sashiko 指出测试问题；路由待定
- version: v2
  msgid: <20261209184735.68735-1-jpiecuch@google.com>
  date: '2026-12-09'
  summary: patch 1 仅 rebase 到 tip/sched/urgent ff8007b7c4a1 并保留 Tejun Acked-by；patch
    2 按 Sashiko 意见修 Phase 2 时序并清理未用代码
  review_outcome: v2 刚发出，本日缓存无新 review
upstream_commit: null
fixes_commit: 4feee7d12603
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 补丁路由（patch 1 走 tip/sched/urgent 还是 sched_ext，patch 2 归属）与 sched core 维护者确认未决
  - v2 尚未进入任何树，本日无新 review
  next_action: 确定路由并收取 patch 1（基于 tip/sched/urgent，依赖 d2583cb03113），patch 2 随后跟进；等待
    sched core 维护者 ack
contribution_opportunities:
- kind: testing
  description: SMT + CONFIG_SCHED_CORE=y 跑 v2 core_forceidle selftest，记录修复前后日志并复测
    Phase 2 need_sync/occ 路径
- kind: review
  description: 核对 !cookie_equals 分支与 core_forceidle_seq 递增时机对统计一致性影响，及 need_sync 在
    core-wide pick 重入的覆盖
- kind: discussion
  description: 确认补丁路由与 patch 2 归属的 selftest 树
generated_at: '2026-12-10T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261201-014
tags:
- core_sched
- sched_ext
title: 'sched/core: Don''t count voluntary idle picks as forced idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-014-sched-core-don-t-count-voluntary-idle-picks-as-forced-idle.html">sched-20261201-014</a>：Kuba Piecuch 的 2 补丁系列修 core scheduling 强制空闲（forced idle）记账把「自愿 pick idle」误算为「cookie mismatch 强制空闲」的问题：`pick_next_task()` 只要 sibling `pick_task()` 返回 idle 且 `rq_i->nr_running > 0` 就递增 `core_forceidle_count`，而 sched_ext 任务停在非本地 DSQ 时 `pick_task()` 返回 NULL 属于合法的 voluntary idle。后果是全部 sibling voluntary idle 时 `core_forceidle_count > 0` 而 `core_forceidle_occupation == 0`，在 `__sched_core_account_forceidle()` 触发 WARN；有 sibling 忙时把 voluntary idle 计到运行 sibling 的 cgroup 上并触发 forced-idle-only 路径。patch 1 把 `core_forceidle_count`/`core_forceidle_seq` 的递增移入 `!cookie_equals(p, cookie)` 分支中 `sched_core_find()` 返回 NULL 的路径（`Fixes: 4feee7d12603`，Cc stable）；patch 2 新增 `core_forceidle` selftest。**Tejun Heo 当日对 patch 1 给 `Acked-by`**，未见 NAK。
- sched-20261210（今天）：**v2（2 补丁）发出**，无代码改动：patch 1 按 tip/sched/urgent（`ff8007b7c4a1`）rebase 并保留 Tejun 的 `Acked-by`；patch 2 按 Sashiko 意见修正测试（Phase 2 唤醒 `busy_st` 后再 unpark 一次 `parked_st` 并让其以 `SCX_ENQ_LAST` 重新 park，使 Phase 2 进入 core-wide `pick_next_task()` 循环时 `need_sync` 已置位且 `occ == 1`；删除未使用的 `busy_running` 与 `core_forceidle_stopping()`）。作者仍建议按树的方便拆分路由（patch 1 可走 tip、patch 2 随后走 sched_ext）。本日缓存仅发出消息，未见新 review。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-014-sched-core-don-t-count-voluntary-idle-picks-as-forced-idle.html">sched-20261201-014</a>）在 `pick_next_task()` 的 per-sibling 循环中，core scheduling 只要看到 `p == rq_i->idle && rq_i->nr_running > 0` 就递增 `rq->core->core_forceidle_count`。这把两种完全不同的事件混为一谈：

1. sibling 因 cookie mismatch 被强制空闲；
2. sibling 的 `pick_task()` 在 `rq_i->nr_running > 0` 时主动返回 idle（voluntary idle）。

voluntary idle 在 `nr_running > 0` 时是合法的——任何调度类都可能把排队任务留在 CPU 之外并让 `pick_task()` 返回 NULL，例如 sched_ext 任务停在非本地（non-local）DSQ。把它当作 forced idle 会带来两个问题：

- 若所有 sibling 都 voluntary idle（`occ == 0`），`core_forceidle_count` 变成非零而 `core_forceidle_occupation` 为 0，开启 schedstats 时在 `__sched_core_account_forceidle()` 触发 `WARN_ON_ONCE(!rq->core->core_forceidle_occupation)`。
- 若另一个 sibling 在运行（`occ > 0`），voluntary idle 时间会被错误计到运行 sibling 的 cgroup 账上为 forced idle，并触发 forced-idle-only 路径（`queue_core_balance()`、`forced_idle_rq()`、`sched_core_idle_needs_pick()`）。

v2 背景补充：系列基于 `tip/sched/urgent`（`ff8007b7c4a1c44253b9768ad665192e34254a63`），因为 `d2583cb03113 ("sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick")` 修改了 `pick_next_task()` 同一循环。patch 2 仅触及 `tools/testing/selftests/sched_ext/`，作者请列表按树方便拆分收取。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-014-sched-core-don-t-count-voluntary-idle-picks-as-forced-idle.html">sched-20261201-014</a>）2 补丁（+724/−9）：

- **patch 1/2 `sched/core: Don't count voluntary idle picks as forced idle`**（`kernel/sched/core.c`，+6/−9）：在 `pick_next_task()` 中，把 `core_forceidle_count++` 与 `if (!fi_before) core_forceidle_seq++` 从原来的 `if (p == rq_i->idle) { if (rq_i->nr_running) ... }` 移到 `!cookie_equals(p, cookie)` 分支内、`sched_core_find()` 返回 NULL 而 `idle_sched_class.pick_task()` 替换了非 idle pick 的路径：

  ```c
  			p = NULL;
  			if (cookie)
  				p = sched_core_find(rq_i, cookie);
  			if (!p) {
  				p = idle_sched_class.pick_task(rq_i, rf);
  				rq->core->core_forceidle_count++;
  				if (!fi_before)
  					rq->core->core_forceidle_seq++;
  			}
  ```

  由于 `cookie_equals()` 对 `rq_i->idle` 恒为 true，voluntary idle picks 永远不会被计为 forced idle；进入 mismatch 分支保证非 idle 的 `@max`，于是只要记录 forced idle，`core_forceidle_occupation` 就必然非零。`Fixes: 4feee7d12603 ("sched/core: Forced idle accounting")`，`Cc: stable@vger.kernel.org`，带 `Acked-by: Tejun Heo <tj@kernel.org>`。
- **patch 2/2 `selftests/sched_ext: Add core_forceidle test for voluntary idle picks`**（仅 `tools/testing/selftests/sched_ext/`，+718）：新增 `core_forceidle` selftest，调度器带 core-scheduling cookie 的任务停在用户 DSQ 上，使其 CPU 在 `nr_running > 0` 时自愿选 idle：
  - Phase 1：sibling 也 idle（occ == 0），验证 `core_forceidle_count` 保持 0、`__sched_core_account_forceidle()` 不警告；
  - Phase 2：唤醒 sibling 上的 untagged busy 任务（`busy_st`），unpark 带 cookie 的任务一次使 `core_cookie` 非零，并让其以 `SCX_ENQ_LAST` 重新 park，使 `pick_next_task()` 在 `need_sync` 置位且 `occ == 1` 下运行 core-wide 选择循环，验证 voluntary idle sibling 不被计为 forced idle；
  - Phase 3：unpark 带 cookie 的任务与 untagged sibling 竞争，验证真正的 cookie-mismatch forced idle 仍被计数。
  v2 新增 `Reported-by: Sashiko` 与 `Closes`，修正 Phase 2 时序并删除未使用的 `busy_running` 与 `core_forceidle_stopping()`。

## 版本演进与当前进展

*current_version: v2（2026-12-09，`<20261209184735.68735-1-jpiecuch@google.com>`，2 补丁）*。

- 2026-12-01：v1 发出（`<20261201120123.3678974-1-jpiecuch@google.com>`），给出 selftest 失败表现（无 patch 1 时 `WARNING: kernel/sched/core_sched.c:262 at __sched_core_account_forceidle+0x23e/0x260, CPU#0: swapper/0/0`；`ERR: core_forceidle.c:449 Phase 1: voluntary idle counted as forced idle (obs=1 fi=1 zero_occ=1)`）；Tejun Heo 对 patch 1 回复 `Acked-by`。
- **2026-12-10（今天）**：v2 发出（cover + patch 1/2 + patch 2/2）；patch 1 仅 rebase 到 `tip/sched/urgent ff8007b7c4a1` 并加入 Tejun `Acked-by`，无代码变化；patch 2 按 Sashiko 意见修正 Phase 2 与测试清理。本日无新 review、无路由确认。

## Maintainer 意见与讨论焦点

- **Tejun Heo（sched_ext 维护者）**：v1 阶段对 patch 1 给 `Acked-by: Tejun Heo <tj@kernel.org>`（「Thanks.」）；v2 的 patch 1 仍保留该 `Acked-by`。本日缓存未见 Tejun 对 v2、patch 2 路由或 Peter Zijlstra 意见的新回复。
- **Sashiko（自动 review bot）**：对 v1 patch 2 提出修改意见（Phase 2 时序、未用变量/函数），作者在 v2 全部落实并在 patch 2 加 `Reported-by`/`Closes`。
- **Kuba Piecuch（作者）**：v2 cover 说明可拆分路由——patch 1 走 tip、patch 2 走 sched_ext（patch 1 落地后），或整系列走一棵树；补丁在 AI 编码助手协助下完成、本人已 review 并验证测试。
- **Peter Zijlstra（sched 核心维护者）**：本日缓存仍未获取到回复（patch 1 触及 core scheduling 公共代码，通常需 sched core 侧确认）。
- 未决点：补丁路由与归属树、sched core 维护者确认；无技术分歧或 NAK。

## 合入评估

*likelihood=high*。问题真实且有 selftest 复现（含 WARN 与 ERR 输出），修复直接且带 `Fixes:`/`Cc: stable`，已获 sched_ext 维护者 Tejun Heo 对 patch 1 的 `Acked-by`，v2 又清理了 Sashiko 指出的测试问题并完成 rebase。*blocking_issues*：① 补丁路由（patch 1 走 tip/sched/urgent 还是 sched_ext，patch 2 归属）与 sched core 维护者确认未决；② v2 尚未进入任何树；③ 本日无新 review 确认。*next_action*：作者/Tejun 确定路由并收取 patch 1（基于 tip/sched/urgent，依赖 `d2583cb03113`），patch 2 随后跟进；等待 Peter 或 sched core 侧 ack。

## 效果评估

正确性修复，无性能数据。

- 无 patch 1 时 Phase 1 触发 `WARNING: kernel/sched/core_sched.c:262 at __sched_core_account_forceidle+0x23e/0x260, CPU#0: swapper/0/0`，并失败：`ERR: core_forceidle.c:449 Phase 1: voluntary idle counted as forced idle (obs=1 fi=1 zero_occ=1)`。
- v1 与 v2 邮件均未附修复后的通过日志，仅给出上述失败输出与测试覆盖；v2 改动 Phase 2 目的是让 core-wide pick 循环在 `need_sync` 与 `occ == 1` 下真正执行，但具体测试结果邮件中未给出。

## 我可以参与的点

- **testing**：在 SMT + `CONFIG_SCHED_CORE=y` 机器运行 v2 的 `core_forceidle` selftest，记录无 patch 1 时的 WARN/ERR 与打 patch 后的通过日志；并复测 Phase 2 修正后的 `need_sync`/`occ` 路径以及非 sched_ext 场景下 forced idle 记账不变。
- **review**：核对 `!cookie_equals(p, cookie)` 分支与非 core 路径的交互，确认 `core_forceidle_seq` 递增时机与迁移到 mismatch 分支不影响统计一致性；验证 `need_sync` 在 core-wide pick 循环中的置位是否覆盖所有重入路径。
- **discussion**：在列表确认补丁路由（tip/sched/urgent 或 sched_ext 分拆）以及 patch 2 应落哪个 selftest 树。

## 参考链接

- v2 cover（今天）: https://lore.kernel.org/all/20261209184735.68735-1-jpiecuch@google.com/
- v2 patch 1/2: https://lore.kernel.org/all/20261209184735.68735-2-jpiecuch@google.com/
- v2 patch 2/2: https://lore.kernel.org/all/20261209184735.68735-3-jpiecuch@google.com/
- v1 cover（历史）: https://lore.kernel.org/all/20261201120123.3678974-1-jpiecuch@google.com/
- v1 patch 1/2: https://lore.kernel.org/all/20261201120123.3678974-2-jpiecuch@google.com/
- v1 patch 2/2: https://lore.kernel.org/all/20261201120123.3678974-3-jpiecuch@google.com/
- Tejun Heo Acked-by（历史）: https://lore.kernel.org/all/b466b8a51ad8ab28d0c0d0be96f6bc85@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
