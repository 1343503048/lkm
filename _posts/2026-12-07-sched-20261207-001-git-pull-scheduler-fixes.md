---
id: sched-20261207-001
date: '2026-12-07'
subject: '[GIT PULL] scheduler fixes'
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: <axWe1AH5Ww7UEtHr@gmail.com>
lore_url: https://lore.kernel.org/all/axWe1AH5Ww7UEtHr@gmail.com/
authors:
- Ingo Molnar
maintainers_involved:
- Ingo Molnar
current_version: null
patch_series: []
upstream_commit: bb8d40b86d3f662f4ada53fcc36853d0f879821a
fixes_commit: af449901b84c
merged_branch: sched-urgent-2026-12-06
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 跟踪 4 个提交的 stable 回合，并确认 pull 顶部 c1fd8d50 与 12-04 tip 版本 6b439089 的差异
contribution_opportunities:
- kind: testing
  description: 在 IRQ affinity 变更 + CPU hotplug 循环及 sched_setaffinity 并发下复测 WARN_ON_ONCE(!pending)（RT/!RT、x86/arm64）
- kind: review
  description: 核对 Absorb pi->lock 后 kthread.c 调用者的锁契约与 __select_fallback_rq 在持 rq_lock
    时的边界
- kind: discussion
  description: 跟踪 Fixes af449901b84c 相关补丁的 stable 回合适配并确认 c1fd8d50 与 6b439089 的差异
generated_at: '2026-12-07T23:59:00+08:00'
source_email_count: 3
related_articles:
- sched-20261122-008
- sched-20261123-026
- sched-20261129-012
- sched-20261130-007
tags:
- affinity
- preempt
- syzbot
title: '[GIT PULL] scheduler fixes'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a>：Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-22`，顶部 commit `342fe98c34311969950fa58a840fd0b95a16c9dd`），含四枚此前各自补丁系列已过 review 的正确性修复：cfs_rq::idle 处理重构（Peter Zijlstra）、delayed task 瞬时重复记账（K Prateek Nayak）、cgroup 更新锁上提修 sched-ext 分歧（Michal Blaszczyk）。四枚修复均已有独立文章。当日缓存未见 Linus 合并回帖。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-026-git-pull-scheduler-fixes.html">sched-20261123-026</a>：**pull request 已被 Linus 合入**——pr-tracker-bot 回复「The pull request you sent on Sun, 22 Nov 2026 12:01:32 +0100: has been merged into torvalds/linux.git: https://git.kernel.org/torvalds/c/7aafce4af6537d2202301a0319a4150e8d97eade」。四枚修复已进入主线。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-012-git-pull-scheduler-fixes.html">sched-20261129-012</a>：Ingo Molnar 再发 `[GIT PULL] scheduler fixes`（tip 树 `sched-urgent-2026-11-29`，顶部 commit `edf8ee40167473828c1ae20ab9c6442f2e66dded`），含 9 枚修复/自测：Fernand Sieber 4 枚（DL server core-sched 两修复 + `cs_dl_server_test` + ranking 补丁）、Ibrahim Elshahed 2 枚（清 stale `rq->core_pick` + forced idle 时不走 idle fast path）、Fushuai Wang 1 枚（`sched_non_preferred_cpu_push_stop()` TOCTOU）、Breno Leitao 1 枚（`sched_domain_shared` 重复声明）、Lad Prabhakar 1 枚（`dequeue_hierarchy()` `h_nr_runnable` 泄漏）；diffstat 9 文件 +512/−25。当日缓存未见 Linus 合并确认。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-007-git-pull-scheduler-fixes.html">sched-20261130-007</a>：**上一轮 pull 已被 Linus 合入主线**——merge commit `945795c627313ecb805efe6d7cfce35ecfd65787`；lkp 报告 tip/sched/core 合并提交 `68425bdbc7f4` 在 664 个配置上 BUILD SUCCESS（跳过 5 个，耗时 910m）。
- sched-20261207（今天）：**Ingo Molnar 发出新一轮 `[GIT PULL] scheduler fixes`**——`sched/urgent` 分支 `sched-urgent-2026-12-06`，顶部 commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`，含 Peter Zijlstra 的 4 个 `sched/core` 提交（3 个 preparatory 重构 + `sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`），共 4 文件 +36/−46；**pr-tracker-bot 已确认合入 torvalds/linux.git**（merge commit `bb8d40b86d3f662f4ada53fcc36853d0f879821a`）；lkp 报告该 `sched/urgent` 分支 HEAD 在 507 个配置上 BUILD SUCCESS（跳过 11 个，耗时 762m）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/22/sched-20261122-008-git-pull-scheduler-fixes.html">sched-20261122-008</a> / <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-026-git-pull-scheduler-fixes.html">sched-20261123-026</a> / <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-012-git-pull-scheduler-fixes.html">sched-20261129-012</a> / <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-007-git-pull-scheduler-fixes.html">sched-20261130-007</a>）合入窗口期 Ingo 继续汇总 `sched/urgent` 分支的修复发 pull。前几轮 pull 已先后并入主线（merge commit `7aafce4af6537d2202301a0319a4150e8d97eade`、`945795c627313ecb805efe6d7cfce35ecfd65787`）。

本轮 pull 只含一个修复主题：**set_cpus_allowed_ptr() 与 CPU hot-plug 的竞态**，由 Sebastian Andrzej Siewior 解出 syzbot 报告的 `affine_move_task()` 中 `WARN_ON_ONCE(!pending)` 触发链：IRQ 亲和性变更后 IRQ core 唤醒中断线程执行 `set_cpus_allowed_ptr()`，选定的目标 CPU 已验证 online，但在 `affine_move_task()` 通过 stopper/`migration_cpu_stop()` 迁移任务期间该 CPU 可能下线。此时 `__migrate_task()` 因 `is_cpu_allowed()` 拒绝而静默返回当前 rq，任务实际运行 CPU 与 `cpus_mask` 不一致；后续 `migrate_disable()` → `schedule()` 会改动 `cpus_ptr`，使 `migrate_enable()` 再次进入 `affine_move_task()` 并因 `migration_pending` 为 NULL 触发 WARN。该问题在本轮 pull 前已由 Peter Zijlstra 的提交系列在 tip 上准备完毕（12-04 已有一轮 tip-bot 合入记录，最终 pull 顶部提交为 `c1fd8d50`）。同一主题的人工讨论还指出，`__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 也使用同一个 `__migrate_task()` 辅助函数，存在同类问题；原 `set_cpus_allowed_force()` 在持锁路径上调用 `select_fallback_rq()` 会递归获取 `rq->lock`，因此需要把「已持锁」的 fallback 选择与加锁包装拆开。

本轮 pull 的 diffstat（邮件原文）：

```
 include/linux/sched.h  |  1 +
 kernel/cgroup/cpuset.c |  2 +-
 kernel/kthread.c       |  6 ++---
 kernel/sched/core.c    | 73 ++++++++++++++++++++++----------------------------
 4 files changed, 36 insertions(+), 46 deletions(-)
```

## 技术方案

本轮 pull 无新的代码逻辑，是 Ingo 将已在 tip 树上准备的 4 个 Peter Zijlstra 提交打包发给 Linus：

```
Peter Zijlstra (3):
      sched/core: Introduce __set_cpus_allowed_force()
      sched/core: Introduce __select_fallback_rq()
      sched/core: Absorb pi->lock into set_cpus_allowed_force()

Peter Zijlstra (Intel) (1):
      sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug
```

这批提交的技术内容（据提交主题与前期讨论）：

- **`sched/core: Introduce __set_cpus_allowed_force()`**：把 `set_cpus_allowed_force()` 的核心抽成 `__set_cpus_allowed_force()`，要求调用者已持 `p->pi_lock` 与 `rq->lock`；`do_set_cpus_allowed()` 增加对应 lockdep 断言，`cpuset_cpus_allowed_fallback()` 改调新变体，`include/linux/sched.h` 导出新原型。
- **`sched/core: Introduce __select_fallback_rq()`**：把 `select_fallback_rq()` 改名为 `__select_fallback_rq()`（内部改调 `__set_cpus_allowed_force()`），对外保留加锁包装 `select_fallback_rq()`（`guard(__task_rq_lock)(p); return __select_fallback_rq(cpu, p);`），使已持 `rq->lock` 的调用者可以安全使用 fallback 选择。
- **`sched/core: Absorb pi->lock into set_cpus_allowed_force()`**：把 `guard(__task_rq_lock)` 换为 `guard(task_rq_lock)`，并删除 `kernel/kthread.c` 中 `__kthread_bind_mask()` 与 `kthread_affine_preferred()` 两处外层的 `p->pi_lock` 包装，由 lockdep 断言约束锁契约。
- **`sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`**：删除 `__migrate_task()` 及其静默失败路径；`migration_cpu_stop()` 在 `!is_cpu_allowed(p, cpu)` 时调用 `__select_fallback_rq(rq->cpu, p)`，随后 `update_rq_clock(rq)` 并 `move_queued_task()`；`__balance_push_cpu_stop()` 与 `sched_non_preferred_cpu_push_stop()` 也改为直接 `move_queued_task()`（并在 `rq_lock()` 之后用 `__select_fallback_rq()`）。`Fixes: af449901b84c ("sched: Add migrate_disable()")`，由 syzbot 报告、Sebastian Andrzej Siewior 解出时序。

设计取舍：不在持 `rq->lock` 的 `migration_cpu_stop()` 中释放/重取 `rq->lock`（此前有评审者验证过释放重取可行，但锁序复杂且维护者认为「dropping rq lock here makes my head hurt」），而是通过 `__select_fallback_rq()` 保持锁不释放；代价是 `__set_cpus_allowed_force()` 的调用者必须满足 `pi_lock` + `rq->lock` 前置条件。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。

- 2026-11-22：Ingo 发 `sched-urgent-2026-11-22`（`342fe98c`，4 枚修复）。
- 2026-11-23：pr-tracker-bot 确认合入主线（`7aafce4a`）。
- 2026-11-29：Ingo 发 `sched-urgent-2026-11-29`（`edf8ee40`，9 枚修复/自测）。
- 2026-11-30：pr-tracker-bot 确认合入主线（`945795c6`）；lkp 报告 tip/sched/core `68425bdbc7f4` 在 664 配置构建成功（skip 5，910m）。
- 2026-12-04：tip-bot2 将 Peter Zijlstra 的 `sched/core` 提交系列（`__set_cpus_allowed_force`、`__select_fallback_rq`、`Absorb pi->lock into set_cpus_allowed_force`、`Fix race between set_cpus_allowed_ptr() and CPU hot-plug`）合入 `tip/sched/urgent`；最终修订版为 `6b4390894767`（把两处 push stopper 的 `select_fallback_rq()` 移入 `rq_lock()` 并折叠注释）。
- 2026-12-07（今天）：Ingo 发本轮 pull `sched-urgent-2026-12-06`，分支顶部 commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`（`sched/core: Fix race between set_cpus_allowed_ptr() and CPU hot-plug`），包含上述 4 个提交（diffstat 4 文件 +36/−46）。pr-tracker-bot 确认已合入 torvalds/linux.git，merge commit `bb8d40b86d3f662f4ada53fcc36853d0f879821a`。lkp 报告 `sched/urgent`（HEAD `c1fd8d50`）测试 507 个配置、跳过 11 个，全部构建成功，耗时 762m。

## Maintainer 意见与讨论焦点

- **Ingo Molnar（sched 维护者）**：本轮 pull 的发送者，将 Peter Zijlstra 的 4 个提交汇总到 `sched-urgent-2026-12-06` 并请 Linus 拉取；本次未见附加评论。
- **Linus Torvalds（主线维护者）**：通过 pr-tracker-bot 确认 pull 已合入 torvalds/linux.git（merge commit `bb8d40b86d3f662f4ada53fcc36853d0f879821a`）。
- **kernel test robot（lkp）**：报告 `tip/sched/urgent` 分支 HEAD `c1fd8d50` 在 507 个配置构建成功、跳过 11 个，耗时 762m，无失败报告。
- 此前围绕该主题的评审已收敛：Sebastian Andrzej Siewior 实测确认 Peter 的改写「It seems to work, I don't see any fallout」；Karl Mehltretter 的 TLA+ 交错场景验证「在 `rq_lock()` 下调用 `__select_fallback_rq()`」可修复；无 NAK、无未决争议。

## 合入评估

*likelihood=merged*。本轮 `sched-urgent-2026-12-06` pull 已由 Linus 合入主线（merge commit `bb8d40b86d3f662f4ada53fcc36853d0f879821a`），`merged_branch=sched-urgent-2026-12-06`，pull 顶部 commit `c1fd8d5070db39f6c222ca2c06235313fc972c55`。*blocking_issues*：无。*next_action*：跟踪 4 个提交的 stable 回合（修复带 `Fixes: af449901b84c`）；另可在后续确认 pull 顶部 `c1fd8d50` 与 12-04 tip-bot 版本 `6b439089` 的内容差异（邮件未说明 hash 变化原因）。

## 效果评估

无新增性能数据；本轮为正确性修复：消除 `set_cpus_allowed_ptr()` 与 CPU hot-unplug 竞态导致的 `WARN_ON_ONCE(!pending)` 与任务运行在 `cpus_mask` 之外的问题。构建验证：lkp 在 `tip/sched/urgent` HEAD `c1fd8d5070db39f6c222ca2c06235313fc972c55` 上测试 507 个配置、跳过 11 个，全部构建成功，耗时 762 分钟（邮件未给出全量 config 列表细节之外的新数字）。

## 我可以参与的点

- **testing**：在真实 IRQ affinity 变更 + CPU hotplug 循环（`irq_thread_check_affinity()` 路径）以及 `sched_setaffinity()` 与离线并发下复测 `WARN_ON_ONCE(!pending)` 是否消失，覆盖 RT/!RT、x86/arm64，并回帖结果。
- **review**：核对 pull 中 4 个提交（尤其 `Absorb pi->lock into set_cpus_allowed_force()` 删除 `kernel/kthread.c` 两处 `p->pi_lock` 后各调用者是否确实已持锁）以及 `__select_fallback_rq()` 在 `rq_lock()` 下对 `task_rq(p) != rq` 边界的处理。
- **discussion**：跟踪 stable 回合时 `Fixes: af449901b84c` 相关补丁的适配情况，并确认 `c1fd8d50` 与 12-04 的 `6b439089` 是否存在需要同步的差异。

## 参考链接

- 本轮 pull 请求: https://lore.kernel.org/all/axWe1AH5Ww7UEtHr@gmail.com/
- pr-tracker-bot 合并确认（今天）: https://lore.kernel.org/all/179658083122.2707407.5906189746722839857.pr-tracker-bot@kernel.org/
- lkp BUILD SUCCESS（今天）: https://lore.kernel.org/all/20261207091504.IpTlblkw-lkp@intel.com/
- 上一轮 pull（sched-urgent-2026-11-29）: 未获取到本日缓存 msgid（见 <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-007-git-pull-scheduler-fixes.html">sched-20261130-007</a> 参考链接）
- stable backport: 未获取到
