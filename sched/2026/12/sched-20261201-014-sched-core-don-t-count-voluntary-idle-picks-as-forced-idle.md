# sched/core: Don't count voluntary idle picks as forced idle

## TL;DR
Kuba Piecuch 的 2 补丁系列修 core scheduling 强制空闲（forced idle）记账把「自愿 pick idle」误算为「cookie mismatch 强制空闲」的问题：`pick_next_task()` 只要 sibling `pick_task()` 返回 idle 且 `rq_i->nr_running > 0` 就递增 `core_forceidle_count`，而 sched_ext 任务停在非本地 DSQ 时 `pick_task()` 返回 NULL 属于合法的 voluntary idle。后果是全部 sibling voluntary idle 时 `core_forceidle_count > 0` 而 `core_forceidle_occupation == 0`，在 `__sched_core_account_forceidle()` 触发 WARN；有 sibling 忙时把 voluntary idle 计到运行 sibling 的 cgroup 上并触发 forced-idle-only 路径。patch 1 把 `core_forceidle_count`/`core_forceidle_seq` 的递增移入 `!cookie_equals(p, cookie)` 分支中 `sched_core_find()` 返回 NULL 的路径（`Fixes: 4feee7d12603`，Cc stable）；patch 2 新增 `core_forceidle` selftest。**Tejun Heo 当日对 patch 1 给 `Acked-by`**，未见 NAK。

## 背景与问题
在 `pick_next_task()` 的 per-sibling 循环中，core scheduling 只要看到 `p == rq_i->idle && rq_i->nr_running > 0` 就递增 `rq->core->core_forceidle_count`。这把两种完全不同的事件混为一谈：

1. sibling 因 cookie mismatch 被强制空闲；
2. sibling 的 `pick_task()` 在 `rq_i->nr_running > 0` 时主动返回 idle（voluntary idle）。

voluntary idle 在 `nr_running > 0` 时是合法的——任何调度类都可能把排队任务留在 CPU 之外并让 `pick_task()` 返回 NULL，例如 sched_ext 任务停在非本地（non-local）DSQ。把它当作 forced idle 会带来两个问题：

- 若所有 sibling 都 voluntary idle（`occ == 0`），`core_forceidle_count` 变成非零而 `core_forceidle_occupation` 为 0，开启 schedstats 时在 `__sched_core_account_forceidle()` 触发 `WARN_ON_ONCE(!rq->core->core_forceidle_occupation)`。
- 若另一个 sibling 在运行（`occ > 0`），voluntary idle 时间会被错误计到运行 sibling 的 cgroup 账上为 forced idle，并触发 forced-idle-only 路径（`queue_core_balance()`、`forced_idle_rq()`、`sched_core_idle_needs_pick()`）。

## 技术方案
2 补丁（+673/-9）：

- **patch 1/2 `sched/core: Don't count voluntary idle picks as forced idle`**（`kernel/sched/core.c`，+6/-9）：在 `pick_next_task()` 中，把 `core_forceidle_count++` 与 `if (!fi_before) core_forceidle_seq++` 从原来的 `if (p == rq_i->idle) { if (rq_i->nr_running) ... }` 移到 `!cookie_equals(p, cookie)` 分支内、`sched_core_find()` 返回 NULL 而 `idle_sched_class.pick_task()` 替换了非 idle pick 的路径：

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

  由于 `cookie_equals()` 对 `rq_i->idle` 恒为 true，voluntary idle picks 永远不会被计为 forced idle；进入 mismatch 分支保证非 idle 的 `@max`，于是只要记录 forced idle，`core_forceidle_occupation` 就必然非零。`Fixes: 4feee7d12603 ("sched/core: Forced idle accounting")`，`Cc: stable@vger.kernel.org`。
- **patch 2/2 `selftests/sched_ext: Add core_forceidle test for voluntary idle picks`**（仅 `tools/testing/selftests/sched_ext/`）：新增 `core_forceidle` selftest，调度器带 core-scheduling cookie 的任务停在用户 DSQ 上，使其 CPU 在 `nr_running > 0` 时自愿选 idle：
  - Phase 1：sibling 也 idle（occ == 0），验证 `core_forceidle_count` 保持 0、`__sched_core_account_forceidle()` 不警告；
  - Phase 2：sibling 运行 untagged busy 任务（occ == 1），验证 voluntary idle 的 sibling 不被计为 forced idle；
  - Phase 3：unpark 带 cookie 的任务与 untagged sibling 竞争，验证真正的 cookie-mismatch forced idle 仍被计数。
- 基线说明：系列基于 `tip/sched/urgent`，因为 commit `d2583cb03113 ("sched/deadline: Clear stale rq->dl_server when core-sched replaces a pick")` 修改了 `pick_next_task()` 同一循环。作者请列表选择方便的树路由：可以 patch 1 走 tip、patch 1 落地后 patch 2 走 sched_ext，或整系列走一棵树。补丁在 AI 编码助手协助下完成，作者已 review 并验证工具跑的测试。

## 版本演进与当前进展
*current_version: v1（2026-12-01，`<20261201120123.3678974-1-jpiecuch@google.com>`，2 补丁）*。

- 2026-12-01：v1 发出（cover + patch 1/2 + patch 2/2），给出 selftest 失败表现（无 patch 1 时触发 `WARNING: kernel/sched/core_sched.c:262 at __sched_core_account_forceidle+0x23e/0x260, CPU#0: swapper/0/0`；`ERR: core_forceidle.c:449 Phase 1: voluntary idle counted as forced idle (obs=1 fi=1 zero_occ=1)`）。
- 2026-12-01：Tejun Heo 对 patch 1 回复 `Acked-by: Tejun Heo <tj@kernel.org>`。尚无 v2 或路由确认。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：对 patch 1 给 `Acked-by`（「Acked-by: Tejun Heo <tj@kernel.org> Thanks.」）；当日缓存未见其对 patch 2 路由或 Peter Zijlstra 意见。
- **Kuba Piecuch（作者）**：指出问题与两个后果、提供 selftest 复现、并说明基线依赖 `d2583cb03113` 与树路由的两种可行方式。
- **Peter Zijlstra**：当日缓存未见回复（core scheduling 属 sched core，patch 1 通常需 sched/urgent 或 sched core 维护者确认）。
- 未决点：补丁路由（tip/sched/urgent 还是 sched_ext，或分拆 patch 1 与 patch 2）未定；patch 2 的 selftest 归属树待确认；无技术分歧或 NAK。

## 合入评估
*likelihood=high*。问题真实且有 selftest 复现（含 WARN 与 ERR 输出），修复直接且带 `Fixes:`/`Cc: stable`，已获 sched_ext 维护者 Tejun Heo 对 patch 1 的 `Acked-by`。*blocking_issues*：① 需确认路由（patch 1 走 tip/sched 还是 sched_ext，patch 2 归属）与 sched core 维护者（Peter）确认；② v1 尚未进入任何树；③ selftest 在非 sched_ext 场景的覆盖未提及（但属 sched_ext selftest）。*next_action*：作者/Tejun 确定路由并收取 patch 1（sched/urgent 路径优先，因基线依赖 `d2583cb03113`），patch 2 随后跟进。

## 效果评估
正确性修复，无性能数据。作者给出 selftest 复现结果：
- 无 patch 1 时 Phase 1 触发 `WARNING: kernel/sched/core_sched.c:262 at __sched_core_account_forceidle+0x23e/0x260, CPU#0: swapper/0/0`，并失败：`ERR: core_forceidle.c:449 Phase 1: voluntary idle counted as forced idle (obs=1 fi=1 zero_occ=1)`。
- 打 patch 1 后 selftest 覆盖的 Phase 1/2/3（全员 voluntary idle、untagged busy sibling、真实 cookie-mismatch）应通过（邮件未附通过日志，仅给出上述失败输出）。

## 我可以参与的点
- **testing**：在 SMT + `CONFIG_SCHED_CORE=y` 机器运行 `core_forceidle` selftest，记录无 patch 1 时的 WARN/ERR 与打 patch 后的通过日志；并验证在非 sched_ext 场景下 forced idle 记账不变。
- **review**：核对 `pick_next_task()` 中 `!cookie_equals(p, cookie)` 分支与非 core 路径的交互，确认 `core_forceidle_seq` 递增时机与迁移到 mismatch 分支不影响统计一致性。
- **discussion**：在列表确认补丁路由（tip/sched/urgent 或 sched_ext 分拆）以及 patch 2 应落在哪个 selftest 树。

## 参考链接
- 系列 cover: https://lore.kernel.org/all/20261201120123.3678974-1-jpiecuch@google.com/
- patch 1/2（core.c 修复）: https://lore.kernel.org/all/20261201120123.3678974-2-jpiecuch@google.com/
- patch 2/2（core_forceidle selftest）: https://lore.kernel.org/all/20261201120123.3678974-3-jpiecuch@google.com/
- Tejun Heo Acked-by: https://lore.kernel.org/all/b466b8a51ad8ab28d0c0d0be96f6bc85@kernel.org/
- 相关基线 commit 讨论（引用）: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261201-014
date: '2026-12-01'
subject: "sched/core: Don't count voluntary idle picks as forced idle"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261201120123.3678974-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261201120123.3678974-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: [Tejun Heo]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261201120123.3678974-1-jpiecuch@google.com>"
    date: '2026-12-01'
    summary: "把 core_forceidle_count/seq 递增移入 cookie mismatch 分支的 idle fallback，避免把 voluntary idle 计为 forced idle；新增 core_forceidle selftest"
    review_outcome: "Tejun Heo 对 patch 1 给 Acked-by；路由待定，无 v2"
upstream_commit: null
fixes_commit: "4feee7d12603"
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "需确认路由（patch 1 走 tip/sched 还是 sched_ext，patch 2 归属）与 sched core 维护者确认"
    - "v1 尚未进入任何树"
  next_action: "确定路由并收取 patch 1（基于 tip/sched/urgent，依赖 d2583cb03113），patch 2 随后跟进"
contribution_opportunities:
  - kind: testing
    description: "SMT + CONFIG_SCHED_CORE=y 跑 core_forceidle selftest，记录无补丁 WARN/ERR 与修复后通过日志"
  - kind: review
    description: "核对 !cookie_equals 分支与 core_forceidle_seq 递增时机对统计一致性的影响"
  - kind: discussion
    description: "确认补丁路由与 patch 2 归属的 selftest 树"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [core_sched, sched_ext]
---
