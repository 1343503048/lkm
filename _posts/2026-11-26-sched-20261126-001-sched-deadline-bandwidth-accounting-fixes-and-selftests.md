---
id: sched-20261126-001
date: '2026-11-26'
subject: 'sched/deadline: bandwidth accounting fixes and selftests'
subsystem: sched
type: fix
status: under_review
severity: critical
thread_root_msgid: <cover.1795646914.git.mathieu.desnoyers@efficios.com>
lore_url: https://lore.kernel.org/all/cover.1795646914.git.mathieu.desnoyers@efficios.com/
authors:
- Mathieu Desnoyers
maintainers_involved: []
current_version: v11
patch_series:
- version: v9
  msgid: <cover.1795181240.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-20'
  summary: 修 26 个 SCHED_DEADLINE 带宽记账 bug，附 deadline_bw_test 用例
  review_outcome: sashiko-bot 逐补丁复审；Juri 表态 starting to look good
- version: v10
  msgid: <cover.1795207232.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-21'
  summary: 40 补丁，新增 6 修复与 14 自测用例，累计修 32 个 bug
  review_outcome: sashiko-bot 在 patch 35/38 提出 Medium/High 新发现；11-23 作者逐条回复并承诺 v11
    修复
- version: v11
  msgid: <cover.1795646914.git.mathieu.desnoyers@efficios.com>
  date: '2026-11-26'
  summary: 43 补丁，新增 25/26/41，patch 37 合并参数变更修复、38 拆分 donor period boost，deadline_bw_test
    增至 39 个新用例
  review_outcome: sashiko-bot 对 v11 再给一轮复审（patch 38 有 1 个 High、patch 37 有 8 个 Medium）；维护者当日无回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 维护者（Juri/Peter/Ingo）未 review v11，rtmutex 相关改动需 Peter 过目
  - sashiko-bot 对 v11 的新发现尚未处理（patch 38 High、patch 37 8 条 Medium、patch 32 4 条等）
  - 43 补丁体量大、回退依赖复杂，拆分与 stable 策略待维护者确认
  next_action: 作者回应 sashiko-bot 新发现并发出 v12，维护者给出评审结论
contribution_opportunities:
- kind: review
  description: 按 cover 的 reviewer notes 审阅触及 rtmutex / rt_mutex_setprio() 的补丁（21/22/23/28/30/32/37/38）
- kind: review
  description: 核实 sashiko-bot 对 v11 的新发现（patch 38 self-donor 循环 High、patch 37 债务/timer
    竞态）并回帖
- kind: testing
  description: 在 cpuset partition / isolcpus=domain 机器上跑 selftests/sched 的 39 个新用例并提交
    Tested-by
- kind: discussion
  description: 对 donor period boost（patch 38/39）与参数变更债务模型（patch 37）发表设计意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 52
related_articles:
- sched-20261120-001
- sched-20261121-001
- sched-20261123-002
tags:
- deadline
- cgroup
- affinity
- crash
title: 'sched/deadline: bandwidth accounting fixes and selftests'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a>：Mathieu Desnoyers 的第二系列（v7 其余部分）发出 v8/v9，覆盖 root domain 重建/迁移带宽归属、cpuset 附着同步、partition 与 isolcpus=domain 语义、rtmutex 链 walk donor 生命周期、deadline boost 与参数变更；v9 修正 Sashiko AI 对 v8 的复审发现并新增 4 个自测用例，单独修 26 个 SCHED_DEADLINE bug（patch 13 可直接打死内核；patch 20/21 让 owner 持有可退出的 donor 读到已释放内存，UAF）。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>：**v10 发出（40 补丁，+11432/-531 行）**，新增 6 个修复与 14 个自测用例（累计修 32 个 bug）；sashiko-bot 当日逐补丁复审 v10，在 patch 35/38 上给出 Medium/High 新发现。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>：Mathieu 集中回帖回应 sashiko-bot 对 v10 的逐补丁复审，逐条承诺 v11 修复点并列出新增用例名（如 `hotplug_asleep_setattr`、`params_swap_overload`、`pi_owner_held_new_params` 等）；v11 当时尚未发出。
- sched-20261126（今天）：**v11 发出（43 补丁）**，按主题分 8 组（root domain 重建 1-6、cpuset attach 7-12、root domain 语义 13-18、extra_bw 19-20、rtmutex 链 walk 21-24、deadline boost 与 0-lag 25-33、参数变更 34-42、共享 selftest helper 43）；相对 v10 新增补丁 25/26/41，重新编号并合并/拆分多处；patch 42 的 `deadline_bw_test` 增至 39 个新用例（在 v7.4-rc2 上失败、随对应修复通过）。sashiko-bot 当日对 v11 逐补丁复审，在 patch 38 给出 1 个 High、patch 37 给出 8 个 Medium 等发现；Juri/Peter 等维护者当日未在该线程发声。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261120-001</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a> → <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>）Juri Lelli 此前 4 个 SCHED_DEADLINE 带宽记账修复被 Ingo 从 tip/sched/urgent 移除后，Mathieu Desnoyers 系统梳理 `dl_bw`/`total_bw`/`this_bw` 的记账边界缺陷，按 Ingo「修复在前、stable 可截取」的原则把系列拆成两段：地基 14 修复独立成「first」系列，本系列是 v7 其余部分，覆盖更难的问题——root domain 重建/迁移时的带宽归属、cpuset 附着同步、partition 与 isolcpus=domain 下的 root domain 语义、rtmutex 链 walk 的 donor 生命周期、deadline boost 记账，以及参数变更时的 runtime/deadline 处理。

据 v11 cover：本系列由 35 个修复补丁（加测试共 43 补丁）组成，多数 bug 在带宽记账，会让 root domain 的 `total_bw` 或 runqueue 的 `this_bw` 记错，从而超额接纳 deadline 任务或拒收本可容纳的任务；另一些给任务超出其 reservation 的 runtime，或把 rt_mutex 的 waiter 排序搞错，导致 deadline 任务错过截止时间。三个更严重后果来自读码而非复现：一次 rebuild 会命中 `BUG_ON()`（patch 13）；rt_mutex 的 owner 可能保留一个已退出任务的 deadline donor，其下一次 refill 会读到已释放内存（patch 21-23）；某个任务将永不再运行（patch 27）。补丁 21/22 同时修掉第一系列 patch 11 描述的链 walk bug。

## 技术方案

（承接 v10 的按主题分组，v11 共 43 补丁）v11 cover 给出的分组与关键设计：

- **root domain 重建（1-6）**：保留退出任务的带宽、从 task list 重建 root domains 记账、记录持有某任务带宽的 root domain（patch 3 取代 Juri 那枚被 Ingo 从 sched/urgent 丢掉的 1/4，改为记录一个计数该带宽的 root domain 的 CPU，而非取 mask 的第一个 active CPU）、重建时排除已释放带宽的 dying 任务，并附带 `deadline_rebuild_test` 与该组的 7 个用例。
- **cpuset attach（7-12）**：带宽只在 attach 腾出空间处迁移、attach 完成前等待重建 sched domains、policy/affinity 变更等待进行中的 cpuset attach、归还 attach 未迁移的带宽、在每个任务迁入的 root domain 预留带宽，附 24 个用例。
- **任务的 root domain（partitions 与 isolcpus=domain，13-18）**：重建按任务实际运行的 root domain 计数、把带宽迁到该 domain、在计数 domain 内选 CPU、拒绝下线任务在计数 domain 的最后一颗 CPU、拒绝使 partition 失效或让 deadline 任务失去计数 domain 内 CPU 的 cpuset 变更，附 32 个用例。
- **extra_bw（19-20）**：分摊 total_bw 变化时只按 active CPU 计数；patch 20 改用 64 位除法（带宽和可超过 S32_MAX，`__dl_add/sub()` 不再截断 32 位）。
- **rtmutex 链 walk（21-24）**：waiter 的 deadline donor 变化时继续链 walk；不在 top waiter 变化的 owner 处停止 walk；boosted 任务通过 `dl_set_donor()` 的 `tryget_task_struct()` 持有 donor 引用。
- **deadline boost 与 0-lag（25-33）**：patch 25（新）从下一 period 而非 deadline 计算 0-lag 时间；patch 26（新）让离开调度类的 constrained 任务保留其带宽与 deadline 到下一 period；patch 27（新）为睡眠中被 waiter boost 的 throttled 任务补 refill 使其再次运行；patch 28/31 让从 donor refill 后被 deboost 的 owner 拿回自身 period 的 deadline 与 runtime（类内与类外两种情形）；patch 29 把 `sched_setattr()` 给已 boost 任务的新带宽计入 `this_bw`；patch 30 为等 rt_mutex 入类的任务给 deadline；patch 32 给经 `FUTEX_CMP_REQUEUE_PI` 重新排到 rt_mutex 的睡眠任务其 wakeup 应得的 deadline，并新增 `dl_proxy_block()` 在 proxy lock trylock 前应用 wakeup 规则；附 10 个用例。
- **参数变更（34-42）**：patch 34 随参数取消 replenishment timer；patch 35 将 constrained 任务剩余 runtime 上限设为 `dl_runtime`；patch 36 对回到可运行态的任务按 wakeup 同款检查剩余 runtime；patch 37（合并 v10 的 35 与 37）立即把新参数应用到进行中的 period、保留已超跑的债务并按新带宽偿还；patch 38（拆自 v10 的 38）为不能在自己的 reservation 上运行的 owner（被节流、或已过 deadline 且在下一 period 之前）在 donor 的 period 上 boost，最多每个 donor period 一个 donor runtime；patch 39 为 waiter 阻塞后才被节流的 owner 做 boost；patch 40 对入队即被节流的运行任务立即重调度；patch 41（新）让在首个 refill 处持有的 boost 也运行在 donor period 上；附 39 个用例（patch 42）。
- **patch 43**：把三个 deadline selftest 共用的 helper 移到公共 header。

Backport 说明：修复补丁都带 `Cc: stable`，测试补丁不带；部分修复互相依赖（1-17 需一起回退生效；21-23 一组；28 引入的 held boost 被 31/37/38/41 使用；37-41 一组；23/39 在 v6.17 之前的 stable 需要 commit `8671bad873eb`）。cover 还专门列出给 Peter 的 rtmutex 相关审查要点（patch 21/22/23/28/30/32/37/38）。

## 版本演进与当前进展

*current_version: v11（2026-11-26，`<cover.1795646914.git.mathieu.desnoyers@efficios.com>`，43 补丁）*。

- v9（2026-11-20）→ v10（2026-11-21，40 补丁）：v10 新增 6 个修复与 14 个自测用例，累计修 32 个 bug。
- v10 的评审：sashiko-bot 逐补丁复审，Mathieu 在 11-23 逐条回复并列出 v11 收敛计划。
- v11（今天，43 补丁）：Patch 编号变化——v10 的 25→28、26→27、27-34→29-36、35 与 37 合并为 37、36→40、38 拆为 38/39、39/40→42/43；新增补丁 25、26、41。大多数改动来自对 v10 的 Sashiko 复审（及作者本地 Sashiko 跑 v11 草稿的「(local)」项），多数带新用例：patch 3 对睡在离线 CPU 上的任务改测任务 mask 中 active CPU 的 root domain；patch 13/14 修正 rebuild 对 0-lag 前离类任务与 `dl_bw_skip_gen` 写入锁的处理；patch 16/17 调整 cpuset 更新顺序与 dead task 检查；patch 28 改为返还自身 period 的 deadline/runtime；patch 30 让在 constrained gap 中等 rt_mutex 回类的任务保留 deadline（除非被 boost）；patch 32 新增 `dl_proxy_block()`；patch 37 合并后的行为变化等。
- 今天 v11 发出后，sashiko-bot 立即对多个补丁给出新一轮复审（缓存中 13 封，见下节），作者尚未回复。

## Maintainer 意见与讨论焦点

- **维护者当日未表态**：cover 致 Ingo、Juri，但今天缓存中没有来自 Juri Lelli、Peter Zijlstra、Ingo Molnar 等维护者的新回复；无 NAK、无 Ack。
- **sashiko-bot（AI 复审）对 v11 的新发现**（作者尚未回应，需下一版收敛）：
  - patch 38：1 个 High（策略变更后 self-donor 循环会跳过 `enqueue_dl_entity()`）、另有多条 Medium（donor 参数不匹配、`rt_mutex_setprio()` 漏更新 deadline、`dl_end_held_boost()` 节气状态不一致、PI 链上传播过期 deadline、`dl_waiter_boosts()` 忽略正 `own_runtime`、对睡眠 constrained 任务 deboost 浪费 period 与 runtime 等共 10 条）。
  - patch 37：8 个 Medium（`dl_setattr_place()` 零 runtime wakeup 未被节流、`dl_setattr_period()` 延迟 boost 债务与 timer 竞态、`dl_in_constrained_gap()` 缺零 deadline 检查、`dl_drop_boost_out()` period 匹配、`dl_task_timer()` refill departed 任务多留一个 period 带宽等）。
  - patch 32：4 条（`dl_proxy_block()` 漏 boosted 任务溢出检查、`__rt_mutex_start_proxy_lock()` 竞态、`dl_note_donor_refill()` 保存零 `own_deadline`、futex proxy trylock 漏调 `dl_proxy_block()`）。
  - patch 28：4 条；patch 30：3 条；patch 41/42 各 2 条；patch 25/26/31/34/15/16 各 1-2 条。
- 讨论焦点因此从 v10 的「确认修复思路」转为「v11 新增逻辑（尤其 held boost / donor period / 参数变更债务）是否还有漏网竞态」；作者此前提请「熟悉 SCHED_DEADLINE 的人仔细读码」仍未得到人肉维护者响应。

## 合入评估

*likelihood=medium*。系列已到 v11，结构按主题分组、带大量可失败的自测用例，方向与拆分（地基系列 + 本系列）此前获 Juri 认可；但 43 补丁体量大、触及 rtmutex/`rt_mutex_setprio()` 核心路径，且 v11 刚被 sashiko-bot 找出大量新问题（含 1 个 High），仍需至少一轮收敛与维护者人肉 review。

*blocking_issues*：① 维护者（Juri/Peter/Ingo）对 v11 尚未给出 review 或 Ack，rtmutex 改动（21-23/28/30/32/37/38）尤其需要 Peter 过目；② sashiko-bot 对 v11 的新发现（patch 38 High、patch 37 8 条 Medium、patch 32 4 条等）尚未处理；③ 系列体量与回退依赖复杂，需要维护者确认拆分与 stable 回退策略。

*next_action*：作者回应 sashiko-bot 对 v11 的新发现并发出 v12；维护者评审并给出轮次结论。

## 效果评估

- 自测数据（patch 42 描述）：`deadline_bw_test` 新增 39 个用例，在 v7.4-rc2 上运行（两台 8 CPU 的 VM）全部失败，并在对应修复补丁打上后通过——其中 24 个涉及「运行中/回类任务参数变更」、11 个涉及「owner 无法在自己的 reservation 上运行、deadline waiter 必须 boost」、4 个涉及「constrained 任务在 gap 中离类又回类」；另有若干用例在 v7.4-rc2 与整套系列上都通过、用于防止「错误版本的修复」。具体用例与补丁的对应关系在 patch 42 的 changelog 中逐一列出。
- 无性能/回归基准数据（本系列是正确性修复）；作者对三个更严重后果（BUG_ON、donor UAF、任务永不运行）明确标注为「读码发现、未复现」。

## 我可以参与的点

- **review**：按 cover「Notes for the reviewers」逐条审阅触及 rtmutex / `rt_mutex_setprio()` 的补丁（21/22/23/28/30/32/37/38），这是维护者最需要人肉帮忙的部分。
- **review**：针对 sashiko-bot 对 v11 的新发现（尤其 patch 38 的 self-donor 循环 High、patch 37 的债务/timer 竞态）验证是否为真问题，并在列表回帖说明。
- **testing**：在带 cpuset partition / `isolcpus=domain` 的机器上跑 `tools/testing/selftests/sched` 的 deadline 测试（`deadline_bw_test` 的 39 个新用例），提交 `Tested-by`。
- **discussion**：对 patch 38/39 的「donor period boost」策略与 patch 37 的参数变更债务模型发表设计意见。

## 参考链接

- v11 cover: https://lore.kernel.org/all/cover.1795646914.git.mathieu.desnoyers@efficios.com/
- v11 patch 37: https://lore.kernel.org/all/33e066447added164bbf6c39e0e4de022d7ecc7e.1795646914.git.mathieu.desnoyers@efficios.com/
- v11 patch 38: https://lore.kernel.org/all/29af731a1e529469abd92e902bcc8126f8cbe972.1795646914.git.mathieu.desnoyers@efficios.com/
- sashiko 对 patch 38 的复审: https://lore.kernel.org/all/sashiko-outbox-234634@kernel.org/
- sashiko 对 patch 37 的复审: https://lore.kernel.org/all/sashiko-outbox-234632@kernel.org/
- v10 cover: https://lore.kernel.org/all/cover.1795207232.git.mathieu.desnoyers@efficios.com/
- 前一日文章: <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-002-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261123-002</a>（v10 评审回应）、<a class="article-ref" href="/lkm/2026/11/21/sched-20261121-001-sched-deadline-bandwidth-accounting-fixes-and-selftests.html">sched-20261121-001</a>（v10 发出）
