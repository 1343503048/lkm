---
id: sched-20261128-006
date: '2026-11-28'
subject: 'sched/isolation: Publish new HK_TYPE_DOMAIN cpumask under cpuset_mutex'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261117083915.2971979-1-ridong.chen@linux.dev>
lore_url: https://lore.kernel.org/all/20261117083915.2971979-1-ridong.chen@linux.dev/
authors:
- Ridong Chen
maintainers_involved:
- Tejun Heo
- Frederic Weisbecker
- Waiman Long
current_version: v2
patch_series:
- version: v1
  msgid: <20261117083915.2971979-1-ridong.chen@linux.dev>
  date: '2026-11-17'
  summary: 新 HK_TYPE_DOMAIN cpumask 改在 cpuset_mutex 下发布
  review_outcome: Tejun/Waiman Acked，Frederic 追问根源，Waiman 解释 hotplug 耦合，后被 Frederic
    选中
- version: v2
  msgid: <20261128010535.1831141-1-ridong.chen@linux.dev>
  date: '2026-11-28'
  summary: rebase 到 cgroup/for-7.4-fixes，拆出 housekeeping_publish()/housekeeping_update()
    两阶段，解决与 housekeeping_set_cpu() 冲突
  review_outcome: Tejun 2026-11-28 Applied 到 cgroup/for-7.4-fixes 并加 v7.0+ stable
    tag；Frederic Reviewed-by、Waiman Acked-by
upstream_commit: null
fixes_commit: a84097e625f2
merged_branch: cgroup/for-7.4-fixes
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待 cgroup/for-7.4-fixes pull 进入主线及 v7.0+ stable 回合
contribution_opportunities:
- kind: testing
  description: 在 isolcpus=domain + cpuset 分区 + 频繁 hotplug/rebuild 场景及 v7.0+ stable
    版本回归 cpumask 一致性与无 UAF
generated_at: '2026-11-29T09:00:00+08:00'
source_email_count: 4
related_articles:
- sched-20261118-014
- sched-20261119-009
tags:
- cgroup
- nohz
title: 'sched/isolation: Publish new HK_TYPE_DOMAIN cpumask under cpuset_mutex'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a>：Ridong Chen 发补丁修复 housekeeping（isolcpus=domain）与 cpuset 之间的 cpumask 发布竞态——新的 `HK_TYPE_DOMAIN` cpumask 改在 `cpuset_mutex` 保护下发布，避免与 cpuset 的 sched domain 重建/hotplug 交错时读到不一致的 housekeeping 视图。Tejun Heo 与 Waiman Long 均给 Acked-by（Waiman 同时指出还有他的另一条「先 cpuset_mutex/cpus_read_lock 同步再释放旧 cpumask」的替代方案，交由他人决定取舍）；Frederic Weisbecker 追问「为何 cpuset_handle_hotplug 会改隔离分区」这一锁谜题的根源。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>：**Waiman Long 正面回答 Frederic 的疑问**——`cpuset_handle_hotplug()` 必须把新 offline 的 CPU 移除、或把新 online 的 CPU 加回到「所有包含该 CPU 的 cpuset」的 `effective_cpus`（无论隔离还是 root 分区）；最坏情况下隔离分区最后一颗在线 CPU 被 offline，必须整体 disable 该分区。这就是 hotplug 会影响隔离分区的根本原因。
- <a class="article-ref" href="/lkm/2026/11/28/sched-20261128-006-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261128-006</a>（今天）：**v2 发出并被合入 `cgroup/for-7.4-fixes`**——Tejun Heo 先要求基于 `cgroup/for-7.4-fixes` 重发 v2；Ridong Chen 当日发出 v2，rebase 到该分支并解决与 commit `884e88175b95`（`housekeeping_set_cpu()`）的上下文冲突，宣称无功能变化，新增 Tejun/Waiman 的 Acked-by 与 Frederic 的 Reviewed-by；随后 Tejun 回复「Applied to cgroup/for-7.4-fixes with a stable tag for v7.0+ added.」

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a>）`HK_TYPE_DOMAIN`（housekeeping domain，即 `isolcpus=domain` 隔离出的 CPU 集）的 cpumask 需要与 cpuset 的 sched domain 管理同步。此前新 cpumask 的发布时机与 cpuset 的锁不一致，读者可能拿到「旧指针内容被释放/半更新」的视图。作者方案是把新 `HK_TYPE_DOMAIN` cpumask 的发布纳入 `cpuset_mutex` 保护。

（承接 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>）`HK_TYPE_DOMAIN`（housekeeping domain，即 `isolcpus=domain` 隔离出的 CPU 集）的 cpumask 发布需与 cpuset 的 sched domain 管理同步，作者把新 cpumask 的发布纳入 `cpuset_mutex` 保护。Frederic Weisbecker 追问的锁谜题是：hotplug 为什么必须触达隔离分区（从而需要与 housekeeping 侧同步）。

（今日 v2 正文补充）commit `a84097e625f2 ("cgroup/cpuset: Call housekeeping_update() without holding cpus_read_lock")` 让 `housekeeping_update()` 在释放 `cpus_read_lock` 与 `cpuset_mutex` 后被调用，于是 `HK_TYPE_DOMAIN` cpumask 的切换与释放发生在这些锁之外；但持有任一锁的读者仍可在没有 `rcu_read_lock()` 的情况下访问它（`housekeeping_dereference_check()` 允许），且 `synchronize_rcu()` 不会等待这些读者，形成 UAF：

```
CPU A                                  CPU B
rebuild_sched_domains()                cpuset_update_sd_hk_unlock()
                                         mutex_unlock(&cpuset_mutex)
                                         cpus_read_unlock()
  mutex_lock(&cpuset_mutex)
  p = housekeeping_cpumask(DOMAIN)
                                         housekeeping_update()
                                           rcu_assign_pointer()
                                           synchronize_rcu()
                                           kfree(old)
  access p <- UAF
```

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a> 与 <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>）作者补丁（2026-11-17 发出，`<20261117083915.2971979-1-ridong.chen@linux.dev>`）：把新 `HK_TYPE_DOMAIN` cpumask 的发布/切换放在 `cpuset_mutex` 下进行。同日存在 Waiman Long 的替代方案（先 `cpuset_mutex`/`cpus_read_lock` 同步再释放旧 housekeeping cpumask），两者解决同一问题的不同切法。Waiman 在 2026-11-19 解释锁耦合的必要性：hotplug 对 `effective_cpus` 的维护是全局的，隔离分区也在其列——`cpuset_handle_hotplug()` 要同步增删所有受影响 cpuset 的 `effective_cpus`，无法跳过隔离分区；极端情况（隔离分区最后在线 CPU 下线）还需 disable 该分区。因此 housekeeping 的 `HK_TYPE_DOMAIN` 发布确实与 cpuset 的 hotplug 路径相互交织，`cpuset_mutex` 是必要的共享保护。

**今日 v2 的实现（无功能变化，按 `cgroup/for-7.4-fixes` 适配）**：

- 将原 `housekeeping_update()` 拆成两段：
  - `housekeeping_publish(struct cpumask *isol_mask)`：在 `cpus_read_lock` 与 `cpuset_mutex` 持有下调用（`lockdep_assert_cpus_held()` / `lockdep_assert_cpuset_lock_held()`），分配 `trial`、计算 `housekeeping_cpumask(HK_TYPE_DOMAIN_BOOT) - isol_mask`、检查 `cpu_online_mask` 交集，使用 `static_branch_enable_cpuslocked(&housekeeping_overridden)`，`rcu_assign_pointer()` 发布新 cpumask 并返回旧指针（失败返回 `ERR_PTR`）。
  - `housekeeping_update(struct cpumask *isol_mask, struct cpumask *old)`：在释放上述锁后调用，执行 `synchronize_rcu()`、`pci_probe_flush_workqueue()` 等 flush 与 `kfree(old)`。
- `cpuset_update_sd_hk_unlock()` 在 `mutex_unlock(&cpuset_mutex)` / `cpus_read_unlock()` 之前调用 `old = housekeeping_publish(isolated_hk_cpus)`，解锁后再 `if (!WARN_ON_ONCE(IS_ERR(old))) housekeeping_update(isolated_hk_cpus, old);`。这样 CPU A 要么在 CPU B 切换指针前完成读取，要么只能看到新 cpumask：

```
CPU A                                  CPU B
                                       cpuset_update_sd_hk_unlock()
                                         housekeeping_publish()
                                           rcu_assign_pointer()
  mutex_lock(&cpuset_mutex) <- wait
                                         mutex_unlock(&cpuset_mutex)
                                         cpus_read_unlock()
  p = housekeeping_cpumask(DOMAIN)       housekeeping_update()
      <- new cpumask                       synchronize_rcu()
                                           kfree(old)
```

- `Fixes: a84097e625f2 ("cgroup/cpuset: Call housekeeping_update() without holding cpus_read_lock")`；v2 changelog 注明 rebase 到 `cgroup/for-7.4-fixes`、解决与 `884e88175b95` 的上下文冲突、无功能变化，并新增 Acked-by/Reviewed-by。

## 版本演进与当前进展

*current_version: v2（2026-11-28，`<20261128010535.1831141-1-ridong.chen@linux.dev>`）*。

- **v1**（2026-11-17，`<20261117083915.2971979-1-ridong.chen@linux.dev>`）：引入在 `cpuset_mutex` 下发布新 `HK_TYPE_DOMAIN` cpumask 的方案；Tejun/Waiman Ack，Frederic 追问锁谜题，Waiman 于 11-19 解释 hotplug 必须触达隔离分区。
- **v2**（2026-11-28，今天）：按 Tejun 要求基于 `cgroup/for-7.4-fixes` 重发，拆出 `housekeeping_publish()`/`housekeeping_update()` 两阶段并解决与 `housekeeping_set_cpu()` 的冲突；带 `Acked-by: Tejun Heo`、`Reviewed-by: Frederic Weisbecker`、`Acked-by: Waiman Long`。Tejun 当日回复 Applied，并补 stable tag（v7.0+）。

## Maintainer 意见与讨论焦点

- **Tejun Heo（cgroup 维护者）**：今日先要求「Can you please send v2 based on cgroup/for-7.4-fixes instead?」，随后（v2 发出后）回复「Applied to cgroup/for-7.4-fixes with a stable tag for v7.0+ added.」，给出 Acked-by 并合入。
- **Frederic Weisbecker（nohz/隔离维护者）**：此前追问锁谜题根源，后选择本方案（v1 时表示该方案更清晰）并在 v2 中给出 `Reviewed-by`。
- **Waiman Long（cpuset 维护者）**：此前 Acked-by 并提出替代方案，v2 中保留 `Acked-by`。
- 无 NAK、无未决分歧；两个竞争方案最终由 Frederic 选择 Ridong 的「先切换指针再释放旧 cpumask」方案。

## 合入评估

*likelihood=merged*。v2 今日已由 Tejun 应用至 `cgroup/for-7.4-fixes` 并附加 v7.0+ stable tag（*status=merged_tip*，*merged_branch=cgroup/for-7.4-fixes*）；`Fixes: a84097e625f2` 且带三方 Ack/Reviewed。*blocking_issues*：无。*next_action*：等待 cgroup/for-7.4-fixes pull 进入主线及 v7.0+ stable 回合。

## 效果评估

无性能数据；属并发正确性/UAF 修复，消除 `cpuset_update_sd_hk_unlock()` 在锁外切换并释放 `HK_TYPE_DOMAIN` cpumask 时，持 `cpuset_mutex` 或 `cpus_read_lock` 的读者（如 `rebuild_sched_domains()`）访问已释放旧 cpumask 的 UAF 窗口。邮件未给出复现/测试数据。

## 我可以参与的点

- **testing**：在 `isolcpus=domain` + cpuset 分区 + 频繁 CPU hotplug/cpuset rebuild 场景下回归，验证 `HK_TYPE_DOMAIN` cpumask 视图一致、无 UAF；对 v7.0+ stable 回合版本做同样验证。

## 参考链接

- v2 补丁: https://lore.kernel.org/all/20261128010535.1831141-1-ridong.chen@linux.dev/
- v1 补丁: https://lore.kernel.org/all/20261117083915.2971979-1-ridong.chen@linux.dev/
- Tejun 要求重发 v2: https://lore.kernel.org/all/6f3d7612a6b2628fae3c14aaa87771ec@kernel.org/
- Ridong 指向 v2 的回复: https://lore.kernel.org/all/200b9f7c-e533-4875-8cd4-3debd4e7ae94@linux.dev/
- Tejun Applied 回复: https://lore.kernel.org/all/87513dc16e601c1b980a25934b3dd35a@kernel.org/
