---
id: sched-20261127-008
date: '2026-11-27'
subject: 'sched/isolation: Publish new HK_TYPE_DOMAIN cpumask under cpuset_mutex'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261117083915.2971979-1-ridong.chen@linux.dev>
lore_url: https://lore.kernel.org/all/20261117083915.2971979-1-ridong.chen@linux.dev/
authors:
- Ridong Chen
maintainers_involved:
- Frederic Weisbecker
- Waiman Long
- Tejun Heo
current_version: v1
patch_series:
- version: v1
  msgid: <20261117083915.2971979-1-ridong.chen@linux.dev>
  date: '2026-11-17'
  summary: 在新 HK_TYPE_DOMAIN cpumask 发布时于 cpuset_mutex 下先切换指针再放锁
  review_outcome: Tejun/Waiman Ack；Frederic 今日给定 Reviewed-by 并选定本方案
upstream_commit: null
fixes_commit: a84097e625f2
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 需 rebase 到 cgroup/for-7.5 并发 v2（与 884e88175b95 冲突）
  - Tejun 确认收取
  next_action: 作者发送 rebase 后的 v2，Tejun 应用至 for-7.5
contribution_opportunities:
- kind: testing
  description: isolcpus=domain + cpuset 分区 + 频繁 hotplug/重建下压测 HK_TYPE_DOMAIN cpumask
    一致性
- kind: review
  description: 核对 rebase 后与 housekeeping_set_cpu() 的交互与锁序
generated_at: '2026-11-27T09:00:00+08:00'
source_email_count: 3
related_articles:
- sched-20261118-014
- sched-20261119-009
tags:
- cgroup
- topology
- nohz
title: 'sched/isolation: Publish new HK_TYPE_DOMAIN cpumask under cpuset_mutex'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a>：Ridong Chen 发补丁修复 housekeeping（isolcpus=domain）与 cpuset 之间的 cpumask 发布竞态：新的 `HK_TYPE_DOMAIN` cpumask 改在 `cpuset_mutex` 保护下发布，避免与 cpuset 的 sched domain 重建/hotplug 交错时读到不一致的 housekeeping 视图。Tejun Heo 与 Waiman Long 均给 Acked-by（Waiman 同时指出还有他的另一条「先 cpuset_mutex/cpus_read_lock 同步再释放旧 cpumask」的替代方案，交由他人决定取舍）；Frederic Weisbecker 追问「为何 cpuset_handle_hotplug 会改隔离分区」这一锁谜题的根源。
- <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>：**Waiman Long 正面回答 Frederic 的疑问**——`cpuset_handle_hotplug()` 必须把新 offline 的 CPU 移除、或把新 online 的 CPU 加回到「所有包含该 CPU 的 cpuset」的 `effective_cpus`（无论隔离还是 root 分区）；最坏情况下隔离分区最后一颗在线 CPU 被 offline，必须整体 disable 该分区。这就是 hotplug 会影响隔离分区的根本原因。
- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-008-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261127-008</a>（今天）：**方案定夺**——Ridong Chen 向 Frederic/Tejun 说明目前存在两个针对 `a84097e625f2` 后 `HK_TYPE_DOMAIN` UAF 的修复（均未进 linux-next）：[1] Waiman 的 v2（取 `cpus_read_lock` 与 `cpuset_mutex` 后释放旧 cpumask）与 [2] 本补丁（先切换指针再放锁），并请 Frederic 选择、请 Tejun 把选定者收入 `cgroup/for-7.5`。Frederic Weisbecker 给出 `Reviewed-by` 并明确「Yes the second one is clearer.」，即选择本补丁；作者表示若采用本补丁将 rebase 到 for-7.5 并发 v2（因与 `housekeeping_set_cpu()` 的 `884e88175b95` 冲突）。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a> / <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>）`HK_TYPE_DOMAIN`（housekeeping domain，即 `isolcpus=domain` 隔离出的 CPU 集）的 cpumask 发布需与 cpuset 的 sched domain 管理同步。commit `a84097e625f2` 之后存在 `HK_TYPE_DOMAIN` cpumask 的 UAF 问题：读者可能在旧 cpumask 被释放/更新时拿到不一致视图。Waiman Long 此前解释：`cpuset_handle_hotplug()` 对 `effective_cpus` 的维护是全局的，隔离分区也在其列（极端情况需 disable 分区），因此 housekeeping 的 `HK_TYPE_DOMAIN` 发布与 cpuset hotplug 路径确实交织，`cpuset_mutex` 是必要的共享保护。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a>）Ridong Chen 的补丁（2026-11-17 发出，`<20261117083915.2971979-1-ridong.chen@linux.dev>`）：把新 `HK_TYPE_DOMAIN` cpumask 的发布/切换放在 `cpuset_mutex` 下进行——先切换指针、再释放锁，使持有 `cpus_read_lock` 或 `cpuset_mutex` 的读者只会看到新 cpumask。

今日确认的两个竞争修复（作者邮件列出）：

- **[1] Waiman Long 的 v2**（`<20261117051853.2429410-1-longman@redhat.com>`）：在 `kfree(old)` 之前一次性取 `cpus_read_lock` 与 `cpuset_mutex`，确保持任一锁的读者都完成后再释放旧 cpumask；
- **[2] 本补丁**：在放锁之前切换指针，确保持任一锁的读者只看到新 cpumask。

Waiman 此前表示两者皆可；Frederic 今日选定方案 [2]。作者说明若走 [2]，会 rebase 到 `cgroup/for-7.5` 并发 v2，因为该补丁目前与 `housekeeping_set_cpu()`（commit `884e88175b95`）冲突。

## 版本演进与当前进展

*current_version: v1（2026-11-17，`<20261117083915.2971979-1-ridong.chen@linux.dev>`）*。

- 2026-11-18：Tejun/Waiman Acked-by；Frederic 追问锁耦合根源（<a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a>）。
- 2026-11-19：Waiman 解答 hotplug 与隔离分区耦合原因（<a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>）。
- 2026-11-27（今天）：作者发起方案抉择；Frederic 给 `Reviewed-by` 并选定本方案（"Yes the second one is clearer."）；作者将 rebase 到 for-7.5 发 v2，Tejun 尚未回复是否收取。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（nohz/隔离 维护者）**：今日给出 `Reviewed-by: Frederic Weisbecker`，并在比较两方案后明确表示「Yes the second one is clearer.」，即支持本文的「先切指针再放锁」方案；请 Tejun 收取选定方案。
- **Tejun Heo（cpuset 维护者）**：此前 Acked-by，并请其将选定方案应用到 `cgroup/for-7.5`（今日尚无回复）。
- **Waiman Long（cgroup 维护者）**：此前 Acked-by 并认可两个方案皆可，现已由 Frederic 定夺为方案 [2]。
- 无 NAK；原先的分歧（两方案择一）已由 Frederic 解决。

## 合入评估

*likelihood=high*。两位维护者此前已 Ack，Frederic 今日给定 `Reviewed-by` 并明确选定了本方案，方向无争议；只剩流程性动作：作者 rebase 到 for-7.5 并发 v2（解决与 `884e88175b95` 的冲突），Tejun 收取。*blocking_issues*：① 需 rebase 到 `cgroup/for-7.5` 并发 v2；② Tejun 确认收取。*next_action*：作者发送 rebase 后的 v2（附 Frederic 的 R-b），Tejun 应用至 for-7.5。

## 效果评估

无性能数据；价值在正确性——消除 `a84097e625f2` 后 `HK_TYPE_DOMAIN` cpumask 的 UAF 风险（承接 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a> / <a class="article-ref" href="/lkm/2026/11/19/sched-20261119-009-sched-isolation-publish-new-hk-type-domain-cpumask-under-cpu.html">sched-20261119-009</a>），确保 hotplug/cpuset 重建交错时读者只见一致视图。

## 我可以参与的点

- **testing**：在 `isolcpus=domain` + cpuset 分区 + 频繁 CPU hotplug 与 sched domain 重建交错场景下压力测试，验证不再出现旧 cpumask 被释放后仍被读取的 UAF。
- **review**：核对 rebase 到 for-7.5 后的 v2 与 `housekeeping_set_cpu()`（`884e88175b95`）的交互，确认锁序与指针切换语义仍满足两方案目标。

## 参考链接

- 本补丁线程: https://lore.kernel.org/all/20261117083915.2971979-1-ridong.chen@linux.dev/
- Waiman v2 竞争方案: https://lore.kernel.org/all/20261117051853.2429410-1-longman@redhat.com/
- Frederic Weisbecker Reviewed-by: https://lore.kernel.org/all/awmCB9vAMovUH8_p@localhost.localdomain/
- Frederic 选定方案 [2]: https://lore.kernel.org/all/awmCTbP_SaIPGRYf@localhost.localdomain/
- 旧文 <a class="article-ref" href="/lkm/2026/11/18/sched-20261118-014-sched-isolation-publish-new-hk-type-domain-cpumask-under.html">sched-20261118-014</a> 引用的 Thread: https://lore.kernel.org/all/20261117083915.2971979-1-ridong.chen@linux.dev/
