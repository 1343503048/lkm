# scheduler fixes

## TL;DR

本文为增量更新，完整脉络见下。

- sched-20261122-008：Ingo Molnar 向 Linus 发 sched/urgent 修复 pull request（tip 树 `sched-urgent-2026-11-22`，顶部 commit `342fe98c34311969950fa58a840fd0b95a16c9dd`），含四枚此前各自补丁系列已过 review 的正确性修复：cfs_rq::idle 处理重构（Peter Zijlstra）、delayed task 瞬时重复记账（K Prateek Nayak）、cgroup 更新锁上提修 sched-ext 分歧（Michal Blaszczyk）；当日缓存未见 Linus 合并回帖。
- sched-20261123-026：pull request 已被 Linus 合入——pr-tracker-bot 回复合并到 torvalds/linux.git（`7aafce4af6537d2202301a0319a4150e8d97eade`）；四枚修复进入主线。
- sched-20261129-012：Ingo 再发 `[GIT PULL] scheduler fixes`（tip 树 `sched-urgent-2026-11-29`，顶部 commit `edf8ee40167473828c1ae20ab9c6442f2e66dded`），含 9 枚修复/自测：Fernand Sieber 4 枚（DL server core-sched 两修复 + `cs_dl_server_test` + ranking）、Ibrahim Elshahed 2 枚、Fushuai Wang 1 枚、Breno Leitao 1 枚、Lad Prabhakar 1 枚；diffstat 9 文件 +512/−25；当日缓存未见合并确认。
- sched-20261130-007：上一轮 pull 已由 Linus 合入主线（merge commit `945795c627313ecb805efe6d7cfce35ecfd65787`）；lkp 报 tip/sched/core 合并提交 `68425bdbc7f4` 在 664 个配置上 BUILD SUCCESS（跳过 5，耗时 910m）。
- sched-20261207-001：Ingo 发 `sched-urgent-2026-12-06` pull（顶部 `c1fd8d5070db39f6c222ca2c06235313fc972c55`，4 个 Peter Zijlstra 的 set_cpus_allowed_ptr/CPU hotplug 竞态修复），pr-tracker-bot 确认合入（merge commit `bb8d40b86d3f662f4ada53fcc36853d0f879821a`）；lkp 报 507 配置全部构建成功（跳过 11，762m）。
- sched-20261212-013：Ingo Molnar 发 `sched-urgent-2026-12-12`（顶部 `da4a6f99fd04a91f5e27b829668a726df8bbf376`）含 Chuyi Zhou PELT delayed wakeup、Chen Yu SIS_UTIL 小 LLC、K Prateek Nayak core-wide pick zero_vruntime_fi、Jingyi Sun accumulate_sum 32 位溢出四枚修复，diffstat 2 文件 +19/−24，lkp 报 BUILD SUCCESS，尚无合并确认。
- sched-20261213-001（今天）：**pr-tracker-bot 确认该 pull request 已合并进 torvalds/linux.git，merge commit `368c8aaaef5e76664339c54d364cd65e0a1970b0`**（pull 原文发送时间 Sat, 12 Dec 2026 11:15:59 +0100）；四枚修复正式进入主线。

## 背景与问题

（承接 sched-20261122-008、sched-20261123-026、sched-20261129-012、sched-20261130-007、sched-20261207-001、sched-20261212-013）合入窗口期 Ingo 持续汇总 `sched/urgent` 分支的修复向 Linus 发 pull；前几轮 pull 已先后并入主线（merge commit `7aafce4af6537d2202301a0319a4150e8d97eade`、`945795c627313ecb805efe6d7cfce35ecfd65787`、`bb8d40b86d3f662f4ada53fcc36853d0f879821a`）。本轮 `sched-urgent-2026-12-12` 的主题是四枚性能/正确性回归修复，且今天已由 pr-tracker-bot 确认合入：

- **PELT tracking on delayed wakeup（Chuyi Zhou）**：任务带 delayed dequeue 标记唤醒时 `requeue_delayed_entity()` 曾把 root cfs_rq 传给 `update_load_avg()`；若任务所属 group 的 cfs_rq 曾被 CFS bandwidth 节流，其 PELT clock 不包含 throttled 时间，root clock 可能把任务的 `last_update_time` 推到 group clock 之后，下次在 group clock 更新时出现负 delta 并重置时间戳而不累计负载，导致 PELT `load_avg`/负载状态失真。
- **SIS_UTIL scan depth for small LLC（Chen Yu）**：`update_idle_cpu_scan()` 按 `llc_weight` 缩放 `nr_idle_scan`，在每 LLC 少于 32 CPU 的系统上中等利用率就把扫描预算压到很小甚至 0，`select_idle_capacity()`/`select_idle_sibling()` 在找到 idle big CPU 前停止，造成小 LLC 系统（Orange Pi 6、Radxa O6 等）回归。
- **core-wide pick 的 zero_vruntime_fi（K Prateek Nayak）**：修 core-scheduling 唤醒延迟回归，改用 root cfs_rq 跟踪 core-wide pick 的 `zero_vruntime_fi`（具体细节未在今日缓存，pull 摘要仅给一行）。
- **32-bit overflow in accumulate_sum（Jingyi Sun）**：`kernel/sched/pelt.c` 的 `accumulate_sum()` 避免 32 位溢出（细节未在今日缓存）。

## 技术方案

本轮 pull 无全新代码逻辑，是 Ingo 把已在校验树中的 4 个修复打包发给 Linus 并由 pr-tracker-bot 确认合入主线（merge commit `368c8aaaef5e76664339c54d364cd65e0a1970b0`）：

```
Chen Yu (1):
      sched/fair: Expand SIS_UTIL scan depth for small LLC system

Chuyi Zhou (1):
      sched/fair: Use the task's cfs_rq for PELT on delayed wakeup

Jingyi Sun (1):
      sched/pelt: Avoid 32-bit overflow in accumulate_sum()

K Prateek Nayak (1):
      sched/core: Use root cfs_rq to track zero_vruntime_fi for core-wide pick

 kernel/sched/fair.c | 39 +++++++++++++++++----------------------
 kernel/sched/pelt.c | 4 ++--
 2 files changed, 19 insertions(+), 24 deletions(-)
```

各修复的技术内容（据 pull 摘要与此前已合入 tip 的讨论记录）：

- **`sched/fair: Use the task's cfs_rq for PELT on delayed wakeup`**：delayed wakeup 路径 `requeue_delayed_entity()`（已按 Peter 意见重命名为 `requeue_delayed_task()`）不再把 root cfs_rq 传给 `update_load_avg()`，改为传任务自己的 `cfs_rq_of(se)`，避免 root clock 推进 `last_update_time` 到 group clock 之后产生负 delta 重置时间戳；此前已由 tip-bot2 合入 `tip/sched/urgent` 为 `0cc4c16b6375e4194f70d15f2395b2a12f466537`（Author Chuyi Zhou，Committer Peter Zijlstra，`Fixes: 85570f10a4c6`，`Reviewed-by: Kayra Cizmeci`）。
- **`sched/fair: Expand SIS_UTIL scan depth for small LLC system`**：修改 `update_idle_cpu_scan()` 对每 LLC 少于 32 CPU 的系统的 `nr_idle_scan` 计算（按 32-CPU LLC 的权重口径而不是过小权重），提升中等利用率下的扫描深度；此前已由 tip-bot2 合入 `tip/sched/urgent` 为 `c8d7d8951baad1e88a285148ced25a6173a70c00`（Author Chen Yu，Committer Peter Zijlstra，`Fixes: 61ea17a63719`，多方 Reviewed-by/Tested-by）。
- **`sched/core: Use root cfs_rq to track zero_vruntime_fi for core-wide pick`**：在 core-wide pick 路径用 root cfs_rq 跟踪 `zero_vruntime_fi` 以修复 core-scheduling 唤醒延迟回归；pull 只给一行说明，未含 commit 全文/细节（未获取到）。
- **`sched/pelt: Avoid 32-bit overflow in accumulate_sum()`**：修 `accumulate_sum()` 中 32 位运算溢出；pull 只给一行说明，未含 commit 全文/细节（未获取到）。
- 设计取舍/注意：四枚均为已 review 的独立修复，分属 fair（两枚）、core（一枚）、pelt（一枚），无新 ABI 或数据结构改变；本轮 diff 很小（2 文件 +19/−24）。系列中 PELT delayed wakeup 与 SIS_UTIL 修复此前已有独立文章记录（sched-20261207-005、sched-20261207-006 等），本轮 pull 是收取动作，今天完成主线合入。

## 版本演进与当前进展

*current_version: null（GIT PULL，无版本化补丁）*。

- 2026-11-22：Ingo 发 `sched-urgent-2026-11-22`（`342fe98c`，4 枚修复）→ 11-23 合入（`7aafce4a`）。
- 2026-11-29：Ingo 发 `sched-urgent-2026-11-29`（`edf8ee40`，9 枚修复/自测）→ 11-30 合入（`945795c6`）；lkp 报 tip/sched/core `68425bdbc7f4` 在 664 配置构建成功（skip 5，910m）。
- 2026-12-07：Ingo 发 `sched-urgent-2026-12-06`（`c1fd8d50`，4 枚 Peter 的 affinity/hotplug 修复）→ pr-tracker-bot 确认合入（`bb8d40b8`）；lkp 报 507 配置构建成功（skip 11，762m）。
- 2026-12-12：Ingo 发本轮 `sched-urgent-2026-12-12`（顶部 `da4a6f99fd04a91f5e27b829668a726df8bbf376`），含 Chuyi Zhou、Chen Yu、K Prateek Nayak、Jingyi Sun 四枚修复；lkp 报该 commit BUILD SUCCESS。
- **2026-12-13（今天）**：pr-tracker-bot 回帖确认 pull request 已合并进 `torvalds/linux.git`，merge commit `368c8aaaef5e76664339c54d364cd65e0a1970b0`；本轮 pull 完成合入，无后续回复。

## Maintainer 意见与讨论焦点

- **Ingo Molnar（sched 维护者）**：本轮 pull 的发送者，将四枚修复汇总到 `sched-urgent-2026-12-12` 并请 Linus 拉取，commit message 明确列出四个修复的一句话描述；本日缓存未见新增评论或争议。
- **Linus Torvalds（主线维护者）**：pr-tracker-bot 确认 pull 已合并到 torvalds/linux.git（`368c8aaaef5e76664339c54d364cd65e0a1970b0`），即 Linus 接受并拉取了本轮四枚修复；无附加评论。
- **kernel test robot（lkp）**：此前报告 `[tip:sched:urgent] BUILD SUCCESS da4a6f99fd04a91f5e27b829668a726df8bbf376`，即 pull 顶部 commit 在 lkp 构建中成功，无失败。
- 相关修复此前已由各自评审收敛：sched-20261207-005（PELT delayed wakeup，Peter Zijlstra 确认并顺手重命名 `requeue_delayed_task()`、Kayra R-b）；sched-20261207-006 与 sched-20261209-005（SIS_UTIL，Vincent Guittot/Christian Loehle/Andrea Righi/James Buck/K Prateek/Li kunyu 的 R-b/T-b，Chen Yu 另在 12-09 回复 Usama 的 idle-hint bypass RFC）；K Prateek 与 Jingyi 两枚无讨论细节。无 NAK、无未决争议。

## 合入评估

*likelihood=merged*。pr-tracker-bot 已确认整个 pull request 合并进 `torvalds/linux.git`（merge commit `368c8aaaef5e76664339c54d364cd65e0a1970b0`），四枚修复进入主线：Chuyi Zhou 的 PELT delayed wakeup、Chen Yu 的 SIS_UTIL 小 LLC 修复、K Prateek Nayak 的 core-wide pick zero_vruntime_fi、Jingyi Sun 的 accumulate_sum 32 位溢出。*blocking_issues*：无。*next_action*：跟踪这四枚修复的 stable 回合（PELT delayed wakeup 带 `Fixes: 85570f10a4c6`、SIS_UTIL 带 `Fixes: 61ea17a63719`），以及 K Prateek/Jingyi 两枚的 Fixes 标记与后续同类回归报告。

## 效果评估

无新增 benchmark。pull message 将四枚归类为修复：PELT 延迟唤醒 tracking bug、小 LLC 系统 LLC 调度性能回归、core-scheduling 唤醒延迟回归、PELT `accumulate_sum()` 32 位溢出。此前各修复的效果数据：SIS_UTIL 修复 Orange Pi 6/Radxa O6 等小 LLC 平台回退，AMD Milan 上 redis/mysql 无明显差异、hackbench/schbench 略有改善，CIX P1 等平台给出 Tested-by；PELT delayed wakeup 为正确性修复、无量化基准；K Prateek 与 Jingyi 两枚无性能数据。今日只有 lkp 构建成功信息（`da4a6f99fd04a91f5e27b829668a726df8bbf376` BUILD SUCCESS）与合并确认，无性能数字。

## 我可以参与的点

- **testing**：在合入后的主线/next 上回归四枚修复：小 LLC 系统（如 Orange Pi 6/Radxa O6、LLC 8/12/16 CPU）SIS_UTIL 场景的吞吐与延迟；CFS bandwidth 节流组下 delayed wakeup 任务的 PELT `load_avg` 正确性；带 core-sched 的 SMT 唤醒延迟；以及 32 位/边界 period 值下 `accumulate_sum()` 的溢出测试。
- **review**：核对主线合并 commit `368c8aaaef5e` 与各修复此前 tip-bot 记录（如 PELT `0cc4c16b`、SIS_UTIL `c8d7d895`）的内容是否一致，以及 K Prateek `zero_vruntime_fi` 与 Jingyi `accumulate_sum` 两枚的 Fixes 标签与风险边界。
- **discussion**：跟踪四枚修复的 stable 回合（尤其带 `Fixes:` 的 PELT/SIS_UTIL 修复），并在列表确认是否还有同类小 LLC/width 或 32 位 PELT 溢出场景的 follow-up。

## 参考链接

- 本轮 pr-tracker 合并确认（今天）: https://lore.kernel.org/all/179709484424.1401694.11094363197389868017.pr-tracker-bot@kernel.org/
- 本轮 pull 请求（sched-20261212-013）: https://lore.kernel.org/all/ax0e36dzV-jdR-N7@gmail.com/
- lkp BUILD SUCCESS da4a6f99（前序）: https://lore.kernel.org/all/20261212014606.TaufTCK1-lkp@intel.com/
- 上一轮 pull（sched-urgent-2026-12-06）: https://lore.kernel.org/all/axWe1AH5Ww7UEtHr@gmail.com/
- 上一轮 pr-tracker 合并确认: https://lore.kernel.org/all/179658083122.2707407.5906189746722839857.pr-tracker-bot@kernel.org/
- tip-bot commit（本轮 pull 顶部）: 未获取到（pull 邮件给出 commit id `da4a6f99fd04a91f5e27b829668a726df8bbf376`）
- stable backport: 未获取到

---
id: sched-20261213-001
date: '2026-12-13'
subject: "scheduler fixes"
subsystem: sched
type: fix
status: merged_tip
severity: high
thread_root_msgid: "<ax0e36dzV-jdR-N7@gmail.com>"
lore_url: "https://lore.kernel.org/all/179709484424.1401694.11094363197389868017.pr-tracker-bot@kernel.org/"
authors: [Ingo Molnar]
maintainers_involved: [Ingo Molnar]
current_version: null
patch_series: []
upstream_commit: "368c8aaaef5e76664339c54d364cd65e0a1970b0"
fixes_commit: null
merged_branch: "tip/sched/urgent"
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: "跟踪四枚修复的 stable 回合（PELT Fixes 85570f10a4c6、SIS_UTIL Fixes 61ea17a63719 等）并关注后续同类回归报告"
contribution_opportunities:
  - kind: testing
    description: "在合入后主线回归小 LLC SIS_UTIL、CFS bandwidth delayed wakeup PELT、core-sched 唤醒延迟与 accumulate_sum 32 位溢出场景"
  - kind: review
    description: "核对主线合并 commit 368c8aaaef5e 与此前 tip-bot 记录 0cc4c16b/c8d7d895 等是否一致，并检查 K Prateek 与 Jingyi 两枚的 Fixes 与风险边界"
  - kind: discussion
    description: "跟踪四枚修复的 stable 回合并确认是否还有小 LLC/32 位 PELT 的 follow-up"
generated_at: "2026-12-13T23:59:00+08:00"
source_email_count: 1
related_articles: [sched-20261122-008, sched-20261123-026, sched-20261129-012, sched-20261130-007, sched-20261207-001, sched-20261212-013]
tags: [cfs, load_balance, core_sched, perf, regression]
---
