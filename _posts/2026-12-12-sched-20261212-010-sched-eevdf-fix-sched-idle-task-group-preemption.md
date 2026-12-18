---
id: sched-20261212-010
date: '2026-12-12'
subject: 'sched/eevdf: Fix sched idle task group preemption'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261105165525.011876858@infradead.org>
lore_url: https://lore.kernel.org/all/CABk29Nu6YE-1ngRZMdAxP8M=Or_oKeQ5zqPPMPWTiqGeyJ=2PA@mail.gmail.com/
authors:
- Peter Zijlstra
- Vincent Guittot
- Josh Don
maintainers_involved:
- Peter Zijlstra
current_version: v2
patch_series:
- version: v1
  msgid: null
  date: '2026-11-05'
  summary: 3 补丁：guard 清理 sched_group_set_idle、cfs_rq::idle 聚合祖先、patch 3 RFC 由 Vincent
    提出 sched/eevdf idle 组不互相抢占
  review_outcome: patch 1/2 获多方 Reviewed-by；patch 3 被 Josh 质疑 se_is_idle 语义
- version: v2
  msgid: <20261105165525.011876858@infradead.org>
  date: '2026-11-12'
  summary: 'patch 1/2 被 Peter 推入 queue/sched/urgent；patch 3 仍 RFC，Peter 质疑必要性并提出 idle→超长
    slice 替代；12-12 Josh Don 给出按 suggestion #1 的层级比较 diff'
  review_outcome: 等待 Peter 对 Josh diff 的反馈；patch 3 机制未定
upstream_commit: null
fixes_commit: null
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Peter 是否接受 Josh 的层级比较 diff 或仍推动 idle→超长 slice 替代
  - find_matching_se() 在唤醒路径的额外开销未评估
  - 无测试/基准证明 patch 3 收益与无副作用
  - '!CONFIG_FAIR_GROUP_SCHED 下 pse 为 NULL 与 WARN_ON_ONCE(!pse) 交互待确认'
  - patch 3 尚未正式重发补丁邮件
  next_action: Peter 评审 Josh diff 并决定 patch 3 路线；若接受则整理正式补丁并补测试数据重发
contribution_opportunities:
- kind: review
  description: 核对 find_matching_se + se_is_idle_local 对多层嵌套 idle cgroup、不同深度/分支及 !CONFIG_FAIR_GROUP_SCHED
    的语义与 WARN
- kind: testing
  description: 在混合 idle cgroup 与 SMT/多 LLC 下测唤醒延迟/利用率，对比当前 patch 3、Josh diff 与 idle→超长
    slice 方案开销
- kind: review
  description: 确认 find_matching_se 命名/实现是否与主线已有 parent_entity/is_same_group 语义冲突
- kind: discussion
  description: 推动 Peter 在抢占路径层级比较与 idle→超长 slice 间做选择，并确认 patch 1/2 是否需要回退 stable
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-003
- sched-20261107-005
- sched-20261109-006
- sched-20261110-011
- sched-20261111-010
- sched-20261112-016
tags:
- eevdf
- cfs
- cgroup
title: 'sched/eevdf: Fix sched idle task group preemption'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-003-sched-fair-fix-cgroup-idle-preemption.html">sched-20261106-003</a>：Peter Zijlstra 发 3 补丁系列修 cgroup SCHED_IDLE 任务组的抢占：patch 1 用 guard 清理 `sched_group_set_idle()`、patch 2 把 `cfs_rq::idle` 改为「祖先 tg::idle 之和」、patch 3（RFC）携带 Vincent 的 `sched/eevdf: Fix sched idle task group preemption`。
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-005-sched-fair-fix-cgroup-idle-preemption.html">sched-20261107-005</a> / <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-006-sched-fair-fix-cgroup-idle-preemption.html">sched-20261109-006</a> / <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-011-sched-fair-fix-cgroup-idle-preemption.html">sched-20261110-011</a>：patch 1/2 获 Vincent/Kayra/Josh 多方 Reviewed-by，patch 3 被 Josh 质疑 `se_is_idle()` 语义。
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-010-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261111-010</a>：Josh 为「检查任何 idle 祖先」的层级相对语义正名。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-016-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261112-016</a>：Peter 把 patch 1/2 推到 queue/sched/urgent（「它们解决了最糟的部分」），但对 patch 3 仍不买账——「idle 的意思是『无所谓，有空就跑』，为一个 idle 任务去抢占另一个 idle 任务毫无意义」；并提出「idle（任务或 cgroup 属性）应像暗示极低权重一样暗示超长 slice」。
- sched-20261212（今天）：**Josh Don 回复 Peter，给出一个具体实现「suggestion #1」的 RFC diff**：新增 `find_matching_se()` 与 `se_is_idle_local()`，在 `wakeup_preempt_sched_idle()` 中当 `cse` 或 `pse` 任一侧 `se_is_idle()` 为真时，先沿层级把两个 entity 上溯到同级兄弟（`find_matching_se()`），再用 `se_is_idle_local()` 只比较这两个匹配层级的本地 idle 属性：若当前实体 idle 而唤醒实体非 idle 返回 `PREEMPT_WAKEUP_RESCHED`，若两者 idle 状态不同但反向则返回 `PREEMPT_WAKEUP_NONE`，否则返回 `PREEMPT_WAKEUP_PICK`；`wakeup_preempt_fair()` 据此去掉原来的 `cse_is_idle`/`pse_is_idle` 局部判断并改为按 `preempt_action` 走 `preempt`/`update`/pick 流程。Josh 以「Hey Peter, [snip] Coming back to this, maybe something like the following? This implements by suggestion #1 above.」开场，本日缓存无 Peter 回复、无新版本 patch 发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-003-sched-fair-fix-cgroup-idle-preemption.html">sched-20261106-003</a> 至 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-016-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261112-016</a>）cgroup SCHED_IDLE 任务组的抢占语义：`cfs_rq::idle` 此前只反映本组自身 idle 状态、未聚合祖先，patch 1/2 修了核心判定（guard 清理 + `cfs_rq::idle = 祖先 tg::idle 之和`），已进入 queue/sched/urgent。patch 3 是 EEVDF 层的「idle 组之间不互相抢占」优化：当前代码 `wakeup_preempt_fair()` 直接比较 `se_is_idle(se)` 与 `se_is_idle(pse)`，若当前任务属 idle 且唤醒者也属 idle 则不抢占；Josh 此前质疑 `se_is_idle()` 只看被比较 entity 自身是否 idle，对层级嵌套的 idle cgroup（祖先 idle 而本层非 idle）语义不完整。Peter 在 11-12 明确指出「idle 的意思是『无所谓，有空就跑』，为一个 idle 任务去抢占另一个 idle 任务毫无意义」，并提出替代思路：让 idle 属性（任务或 cgroup）像暗示极低权重一样暗示超长 slice，用 EEVDF 的 slice 机制自然实现「idle 任务不急于抢占」，而非在抢占路径特判。

Josh 今天的 diff 是对 Peter 此前「suggestion #1」的具体落地（**suggestion #1 的原文不在今日缓存**），思路仍是在唤醒抢占路径比较 idle 属性，但改为「先找到被比较两个 entity 的共同父级下的一对兄弟实体，再用各兄弟自身所在 cfs_rq/task 的本地 idle 状态比较」——即判断「被抢占者与抢占者是否都处于（相对当前比较层级的）idle 状态」，解决层级嵌套时用祖先聚合位 `se_is_idle()` 导致的不对称。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-003-sched-fair-fix-cgroup-idle-preemption.html">sched-20261106-003</a> 至 <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-016-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261112-016</a>）

- patch 1/2（已被 Peter 推入 queue/sched/urgent）：`sched_group_set_idle()` guard 清理；`cfs_rq::idle` 改为祖先 `tg::idle` 之和。
- patch 3（原方案）：在 EEVDF 唤醒抢占 `wakeup_preempt_fair()` 中用 `se_is_idle()`（考虑层级 idle 聚合）判断「idle 不抢占 idle」。
- **今天 Josh Don 的 RFC diff**（`kernel/sched/fair.c`，回复 Peter 的 suggestion #1）：
  - 新增 `find_matching_se(struct sched_entity **se, struct sched_entity **pse)`：按 `depth` 把两个 entity 上溯到同一深度，再循环 `parent_entity()` 直到 `is_same_group(*se, *pse)`，即找到两者在同一 cfs_rq 的共同父级下的兄弟实体；非 `CONFIG_FAIR_GROUP_SCHED` 下为空实现。
  - 新增 `se_is_idle_local(struct sched_entity *se)`：对任务实体直接 `task_has_idle_policy(task_of(se))`，对组实体返回 `tg_is_idle(group_cfs_rq(se)->tg)`；非 `CONFIG_FAIR_GROUP_SCHED` 下返回 `task_has_idle_policy(task_of(se))`。
  - 新增 `wakeup_preempt_sched_idle(struct sched_entity *cse, struct sched_entity *pse)`（返回 `enum preempt_wakeup_action`）：先 `cse_is_idle = se_is_idle(cse); pse_is_idle = se_is_idle(pse);`，若任一为真则 `find_matching_se(&cse, &pse)` 并 `WARN_ON_ONCE(!pse)`，再以 `se_is_idle_local()` 重算两者本地 idle 状态：`cse_is_idle && !pse_is_idle` 返回 `PREEMPT_WAKEUP_RESCHED`（立即抢占）；`cse_is_idle != pse_is_idle` 返回 `PREEMPT_WAKEUP_NONE`；否则返回 `PREEMPT_WAKEUP_PICK`（走正常 EEVDF 比较）。
  - `wakeup_preempt_fair()` 删除原有 `int cse_is_idle, pse_is_idle;`、`WARN_ON_ONCE(!pse)` 与三处直接判断，改为 `preempt_action = wakeup_preempt_sched_idle(se, pse);`，`preempt_action == PREEMPT_WAKEUP_RESCHED` 时 `goto preempt`，`== PREEMPT_WAKEUP_NONE` 时 `goto update`，其余继续正常 `update_curr_fair()` 与 EEVDF pick 比较。
  - 语义取舍：只有当两侧「任一 `se_is_idle()`（含祖先聚合）为真」时才进入层级匹配，避免无 idle 因素的常见路径增加额外开销；匹配后只比较共同父级兄弟的本地 idle 属性，使「父级 idle、子级非 idle」与「父级非 idle、子级 idle」的嵌套 cgroup 组合得到对称语义；`WARN_ON_ONCE(!pse)` 保留防止 `find_matching_se()` 返回空指针（diff 中保留在 `find_matching_se` 调用后）。

## 版本演进与当前进展

*current_version: v2（patch 1/2 已入 queue/sched/urgent，patch 3 仍 RFC；今日无正式新版本，Josh Don 在回复中给出可落地 diff）*。

- 2026-11-06（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-003-sched-fair-fix-cgroup-idle-preemption.html">sched-20261106-003</a>）→ 11-07/09/10（<a class="article-ref" href="/lkm/2026/11/07/sched-20261107-005-sched-fair-fix-cgroup-idle-preemption.html">sched-20261107-005</a>、<a class="article-ref" href="/lkm/2026/11/09/sched-20261109-006-sched-fair-fix-cgroup-idle-preemption.html">sched-20261109-006</a>、<a class="article-ref" href="/lkm/2026/11/10/sched-20261110-011-sched-fair-fix-cgroup-idle-preemption.html">sched-20261110-011</a>）→ 11-11（<a class="article-ref" href="/lkm/2026/11/11/sched-20261111-010-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261111-010</a>）→ 11-12（<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-016-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261112-016</a>）：patch 1/2 获多方 R-b 并被 Peter 推入 urgent 队列；patch 1/2 已进 queue/sched/urgent；patch 3 的语义争论与 Peter 的「idle→超长 slice」替代提议已在 TL;DR 与 Maintainer 意见节复述。
- **2026-12-12（今天）**：Josh Don 回来跟进，按 Peter 的「suggestion #1」写出上述 `find_matching_se()`/`se_is_idle_local()`/`wakeup_preempt_sched_idle()` diff 并发到线程（回复 Peter 早前邮件，`In-Reply-To` 为 Josh 自己的前序消息）；本日缓存无 Peter 或其他人的回复，未见补丁正式重发。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：11-12 的立场仍是基准——patch 1/2 已收，patch 3 是否必要与实现机制待定（「idle 为一个 idle 任务抢占毫无意义」并建议 idle→超长 slice）；今日缓存**无 Peter 对 Josh diff 的回复**。
- **Josh Don（Google，reviewer/实现提议者）**：今天给出具体实现回应 Peter 的 suggestion #1——用 `find_matching_se()` 在共同父级兄弟层级比较本地 idle 状态，区分 `PREEMPT_WAKEUP_RESCHED/NONE/PICK`；未附测试数据或性能数字，措辞为「maybe something like the following?」等待 Peter 反馈。
- **Vincent Guittot / Kayra Cizmeci**：此前给 patch 1/2 R-b；本日无新发言。
- 无 NAK；核心未决仍是：① Peter 是否接受 Josh 的层级匹配方案作为 patch 3 的最终实现（或坚持「idle→超长 slice」替代）；② `find_matching_se()` 在每次「任一 se_is_idle 为真」的唤醒抢占路径上额外的 `depth` 上溯成本是否可接受；③ patch 3 的测试数据与收益尚未量化。

## 合入评估

*likelihood=medium*。patch 1/2 已进入 queue/sched/urgent 并在推进，真正的修复（祖先 idle 聚合）没有争议；争议集中在 patch 3 是否必要及用哪种机制。Josh 今天的 diff 把讨论从「语义质疑」推进到「可比较的具体实现」（且直接按 Peter 的 suggestion #1 编写），但尚无 Peter 反馈、没有性能/正确性测试，且 Peter 此前倾向用「idle 属性暗示超长 slice」在 EEVDF 调度层面替代抢占路径特判——两种方向仍未收敛。*blocking_issues*：① Peter 是否接受该 diff 或仍推动超长 slice 替代；② `find_matching_se()` 在唤醒路径的额外开销（尤其大量 cgroup 层级与频繁唤醒）未评估；③ 无测试/基准证明 patch 3 的收益与无副作用；④ `WARN_ON_ONCE(!pse)` 在 `!CONFIG_FAIR_GROUP_SCHED` 下 `find_matching_se()` 为空实现时的行为需确认（该配置下是否可能触发 false WARN）；⑤ patch 3 尚未正式重发补丁邮件。*next_action*：Peter 评审 Josh 的 diff 并决定 patch 3 路线（保留此实现 / idle→超长 slice）；若接受，Josh 或 Vincent 整理为正式补丁并补测试数据后重发。

## 效果评估

本日无新增测试或性能数据；Josh 的 diff 仅代码实现与语义推导。此前（<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-016-sched-eevdf-fix-sched-idle-task-group-preemption.html">sched-20261112-016</a>）patch 1/2 为抢占语义正确性修复，patch 3 为「idle 组间不互相抢占」的优化，Peter 认为收益尚未被证明必要；无量化基准。

## 我可以参与的点

- **review**：核对 Josh diff 的语义——`find_matching_se()` 后只比较匹配兄弟的 `se_is_idle_local()` 是否完整覆盖多层嵌套 idle cgroup（例如两边不同深度、同一祖先下不同分支、`dequeue`/`enqueue` 期间 depth 变化），以及 `!CONFIG_FAIR_GROUP_SCHED` 下 `pse` 可能为 NULL 与 `WARN_ON_ONCE(!pse)` 的交互。
- **testing**：在多层 cgroup（idle→non-idle 混合）与 SMT/多 LLC 下测唤醒抢占延迟与 CPU 利用率，对比当前 patch 3、Josh diff 与 Peter 的「idle→超长 slice」设想，量化 `find_matching_se()` 在 `se_is_idle` 命中时的额外开销。
- **review**：跟踪 `find_matching_se()` 是否已在主线其他路径存在同名函数（旧 CFS `find_matching_se()` 曾被移除/重命名），避免重复定义或与 `parent_entity()` 语义不一致。
- **discussion**：在列表推动 Peter 对两种方案（抢占路径层级比较 vs idle 暗示超长 slice）做选择，并询问 patch 3 是否需要与已入 urgent 的 patch 1/2 一起回退到 stable。

## 参考链接

- Josh Don 今日回复与 RFC diff（今天）: https://lore.kernel.org/all/CABk29Nu6YE-1ngRZMdAxP8M=Or_oKeQ5zqPPMPWTiqGeyJ=2PA@mail.gmail.com/
- 前序文章相关线程: https://lore.kernel.org/all/20261105165525.011876858@infradead.org/
- Peter 对 patch 3 的质疑（12-16 文章引用）: https://lore.kernel.org/all/20261112123119.GX1813469@noisy.programming.kicks-ass.net/
- Peter 的 idle→超长 slice 想法（12-16 文章引用）: https://lore.kernel.org/all/20261112123852.GE1922751@noisy.programming.kicks-ass.net/
- tip-bot commit / stable backport: 未获取到
