---
id: sched-20261218-010
date: 2026-12-18
subject: 'sched/deadline: Use active CPUs of root domain for DL affinity checks'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261218002631.799257-1-keisuke.nishimura@inria.fr>
lore_url: https://lore.kernel.org/all/20261218002631.799257-1-keisuke.nishimura@inria.fr/
authors:
- Keisuke Nishimura
maintainers_involved:
- Juri Lelli
- Mathieu Desnoyers
current_version: v2
patch_series:
- version: v1
  msgid: <20261207144504.294612-1-keisuke.nishimura@inria.fr>
  date: 2026-12-07
  summary: rd->online 替代 rd->span 做 DL affinity 检查
  review_outcome: Juri 指出 rd->online 两处语义问题，要求改 span & cpu_active_mask 并空集失败
- version: v2
  msgid: <20261218002631.799257-1-keisuke.nishimura@inria.fr>
  date: 2026-12-18
  summary: dl_rd_active_subset() 检查 active CPUs；空集失败
  review_outcome: Mathieu 发现 isolated 离线 CPU 被排除引入带宽超载绕过路径，给出 cpu_is_isolated 修正 diff
upstream_commit: null
fixes_commit: e4099a5e9294
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Mathieu 的 cpu_is_isolated 修正未落地
  - isolated cpuset partition 场景未验证
  next_action: Keisuke 发 v3 采纳修正，或由 Mathieu 系列携带（保留署名）
contribution_opportunities:
- kind: testing
  description: 用 isolated cpuset partition 复现 hotplug 序列验证修正的 cpu_is_isolated 分支
- kind: review
  description: 复审修正中 any |= cpu_active(cpu) 与 dl_task_check_affinity 的 -EBUSY 组合语义
generated_at: '2026-12-19T15:30:00'
source_email_count: 4
related_articles:
- sched-20261217-026
tags:
- deadline
- affinity
- rt
title: 'sched/deadline: Use active CPUs of root domain for DL affinity checks'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/07/sched-20261207-018-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261207-018</a>：Keisuke Nishimura 发单补丁修 SCHED_DEADLINE affinity 检查：isolated CPU 下线移入 `def_root_domain` 后其 `span` 仍含离线 CPU，partition 内任务 affinity 不可能覆盖它，导致在 `def_root_domain` 上无法创建 DL 任务。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-026-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261217-026</a>：Juri Lelli 肯定方向但指出 `rd->online` 的两个问题（离线 CPU 上睡眠的 DL 任务使 `def_root_domain` 的 online mask 为空 → subset 测试对任意 mask 通过、`set_cpus_allowed_dl()` 还会扣除本就没加过的带宽导致 `total_bw` 回绕；isolated CPU 上线时 `rd->online` 滞后于 `cpu_active_mask`）；要求 v2 改为 `rd->span & cpu_active_mask`、空集时仍失败；并建议并入 Mathieu 系列。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-010-sched-deadline-use-active-cpus-of-root-domain-for-dl-affinit.html">sched-20261218-010</a>（今天）：**v2 发出（按 Juri 意见改为 active CPUs 检查，新增 `dl_rd_active_subset()` helper）**；**Mathieu Desnoyers 回帖发现新边界**——`def_root_domain` 的 span 含两类离线 CPU（housekeeping 与 isolated），v2 把两者都排除后，isolated CPU 回线上线时检查会接受一个实际不覆盖 root domain 的 mask，后续离线可把任务迁进从未准许它的 housekeeping root domain（4 CPU guest `isolcpus=domain,1,2` 复现出 total_bw 2.80/2 CPU 的超载路径）；Mathieu 给出「保留 offline isolated CPUs 在测试内」的修正 diff（`!cpu_active(cpu) && !cpu_is_isolated(cpu)` 跳过 housekeeping 离线 CPU）。

## 背景与问题

DL 准入要求任务 affinity 覆盖其 root domain：`__sched_setscheduler()` 与 `dl_task_check_affinity()` 用 `cpumask_subset(rd->span, mask)`。isolated CPU（cpuset partition 或 `isolcpus=`）属于 `def_root_domain`；别的 CPU 下线被移入 `def_root_domain` 后 span 含离线 CPU，partition 内任务的 mask 无法覆盖 → `EPERM`。v2 改为检查 `rd->span & cpu_active_mask` 并在空集时失败（Juri：rd->online 在两个场景下语义有坑）。`Fixes: e4099a5e9294`。

## 技术方案

v2 单补丁（`kernel/sched/syscalls.c` +25/−5）：新增 `dl_rd_active_subset(rd, mask)`——遍历 `rd->span & cpu_active_mask`，全部在 mask 内返回 true，无任何 active CPU 返回 false；`__sched_setscheduler()` 与 `dl_task_check_affiness()` 的 `cpumask_subset(rd->span, ...)` 替换之。v2 未覆盖的场景（自述）：两个 isolated partition 共享 `def_root_domain` 的情况不修。

Mathieu 的修正（尚未合入，12-18 帖内给出 diff）：`for_each_cpu(cpu, rd->span)` 遍历，`!cpu_active(cpu) && !cpu_is_isolated(cpu)` 跳过（housekeeping 离线 CPU 回线时去别的 root domain，可排除；isolated 离线 CPU 回线回 `def_root_domain`，必须留在检查内），`any` 只由 active CPU 置位。修正后 sched_setattr 对例中任务 A 返回 `EPERM`。

## 版本演进与当前进展

*current_version: v2（2026-12-18，`<20261218002631.799257-1-keisuke.nishimura@inria.fr>`）*

- v1（2026-12-07，rd->online）→ v2（rd->span & cpu_active_mask，Juri/Sashiko 意见）。12-18 Mathieu 提出 v2 的 isolated 离线 CPU 缺口与修正 diff，尚无 Keisuke/Juri 的回应。

## Maintainer 意见与讨论焦点

- Juri Lelli：v2 已按其意见改写（12-17 帖内确认方向并给了测试：`hotplug_isolated`、`hotplug_sleeper_pinned`）。该补丁最终并入 Mathieu 的路线（v17 RFC 01/51 与本补丁同标题，见 12-19 缓存的 v17 系列）。
- Mathieu Desnoyers：12-18 复现 v2 的超载路径并给出修正（A 睡在离线 CPU 1 上被 admit 进 `def_root_domain`，CPU 2 回线后 setaffinity 失败 EBUSY，CPU 1 再离线时 `select_fallback_rq()` 把 A 迁到 housekeeping 域的 CPU 3，housekeeping total_bw 从 1.90 涨到 2.80/2 CPU，B/C 必 miss deadline）；注明修正只在 `isolcpus=domain` 验证过、未用 isolated cpuset partition 测。
- 未解决：Mathieu 的修正 diff 需 Keisuke 发 v3 或并入 Mathieu 系列时采纳；cpuset partition 形态的验证缺失。

## 合入评估

*likelihood=medium*。方向获 Juri 认可，但 v2 被发现引入 isolated 离线 CPU 的准绕过路径，需要吸收 Mathieu 的修正后才能收取；该补丁已出现在 Mathieu v17 RFC 01/51（与本补丁同标题），最终形态取决于两条路线的合流。*blocking_issues*：Mathieu 的 `cpu_is_isolated()` 修正未落地；isolated cpuset partition 场景未验证。*next_action*：Keisuke 发 v3 采纳修正，或由 Mathieu 在其系列中携带并保留 Keisuke 署名（Juri 此前建议的既有模式）。*status=under_review*。

## 效果评估

- Mathieu 的复现（tip sched/core + v2，QEMU 4 CPU，`isolcpus=domain,1,2`）：完整事件表展示 `total_bw` 被 `select_fallback_rq()` 迁移路径推到 2.80/2 CPU 的超载；带修正后 A 的 `sched_setattr` 返回 EPERM。
- Juri 的既有用例（`hotplug_isolated`、`hotplug_sleeper_pinned`）在 v2 与 Mathieu 修正下均通过。

## 我可以参与的点

- kind: testing — Mathieu 自述其修正「只测了 `isolcpus=domain`，没测 isolated cpuset partition」；用 cgroup v1/v2 cpuset partition + `sched_load_balance=0` 复现同等 hotplug 序列验证 `cpu_is_isolated()` 分支，是 v3/合流前明确的测试缺口。
- kind: review — Mathieu 修正中 `any |= cpu_active(cpu)` 的语义（空 active + 有 isolated 离线 CPU 时返回 false 还是 true）与 `dl_task_check_affinity()` 的 `-EBUSY` 行为组合值得复审。

## 参考链接

- v2 lore thread: https://lore.kernel.org/all/20261218002631.799257-1-keisuke.nishimura@inria.fr/
- v1: https://lore.kernel.org/all/20261207144504.294612-1-keisuke.nishimura@inria.fr/
- Mathieu 的边界分析: https://lore.kernel.org/all/1fd8659d-7b3f-4da6-9f51-19748c84d7de@efficios.com/
- 相关文章: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-026-sched-deadline-use-rd-online-for-dl-affinity-checks.html">sched-20261217-026</a>（v1 与 Juri review）、<a class="article-ref" href="/lkm/2026/12/18/sched-20261218-004-a-few-proxy-deadline-offline-migration-fixes.html">sched-20261218-004</a>（Stultz RFC 的 3/4 依赖该补丁族）
- tip-bot commit: 未获取到
