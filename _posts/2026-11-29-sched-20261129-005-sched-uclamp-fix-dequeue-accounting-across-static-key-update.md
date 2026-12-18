---
id: sched-20261129-005
date: '2026-11-29'
subject: 'sched/uclamp: Fix dequeue accounting across static-key updates'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261127083542.3172843-1-christian.loehle@arm.com>
lore_url: https://lore.kernel.org/all/20261127111316.3321502-1-christian.loehle@arm.com/
authors:
- Christian Loehle
- Qais Yousef
maintainers_involved:
- Peter Zijlstra
- Vincent Guittot
current_version: v2
patch_series:
- version: v1
  msgid: <20261127081655.3159258-1-christian.loehle@arm.com>
  date: '2026-11-27'
  summary: uclamp_rq_dec 改用任务有效 UCLAMP_MIN active 标志判断是否释放记账；附 3 平台 benchmark 与 Qais
    的 idle flag wrapper 清理
  review_outcome: Peter 询问与 Qais v7 路线关系；Vincent 实测 little -3.99%；Kayra 给 R-b 并建议删冗余
    active 检查
- version: v2
  msgid: <20261127111316.3321502-1-christian.loehle@arm.com>
  date: '2026-11-27'
  summary: 采纳 Kayra 清理删除 uclamp_rq_dec_id 冗余 active 检查，补入 R-b
  review_outcome: Vincent 对 Patch 2 给 Reviewed-by；11-29 Qais 回复同意 pick up 并处理遗留；待
    Peter 最终确认
upstream_commit: null
fixes_commit: 46609ce22703
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - 是否先于 Qais v7 重构合入需 Peter/维护者拍板（Qais 已口头同意）
  - 去掉 dequeue static key 的非用户性能代价（little 约 -4%）需接受
  - v2 尚待 Peter 最终确认/Acked-by
  next_action: Peter 确认路线并收取 v2，可考虑 Cc stable
contribution_opportunities:
- kind: testing
  description: 复测无 uclamp 用户场景（little 核/嵌入式）patch 1 开销，并验证 static key toggling 时不再泄漏
    rq clamp
- kind: review
  description: 核对删掉 uclamp_rq_dec_id active 检查后所有路径记账仍平衡
- kind: discussion
  description: 推动明确本系列与 Qais v7 系列的分工与合入顺序
generated_at: '2026-11-29T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261127-009
tags:
- uclamp
- rt
- cgroup
- perf
title: 'sched/uclamp: Fix dequeue accounting across static-key updates'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-009-sched-uclamp-fix-dequeue-accounting-across-static-key-update.html">sched-20261127-009</a>：Christian Loehle 的 2 补丁系列修 uclamp static key 更新竞态导致的 rq uclamp 记账泄漏：enqueue 观察到 `sched_uclamp_used` 已启用并增加任务 uclamp bucket，而紧随其后的 dequeue 仍观察到 key 禁用而跳过减计数，留下 stale bucket 引用与 active bit，使任务睡眠/迁移后 rq clamp 仍偏高。Patch 1 把 `uclamp_rq_dec()` 的 static-key 检查换成任务自身有效 `UCLAMP_MIN` active 标志（并删掉 `uclamp_rq_dec_id()` 中冗余的 active 检查）；Patch 2 由 Qais Yousef 贡献，把 `UCLAMP_FLAG_IDLE` 开写分散处改用 `uclamp_rq_is_idle()`/新增 set/clear wrapper。当日从 v1 → RESEND → v2，Peter/Vincent 对去掉 dequeue static key 的性能代价有量测与保留意见，Kayra 与 Vincent 给 R-b。
- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-005-sched-uclamp-fix-dequeue-accounting-across-static-key-update.html">sched-20261129-005</a>（今天）：Qais Yousef 在 `[RESEND][PATCH 0/2]` 线程回复 Peter Zijlstra 的路线提问：各方向都有小问题但都不致命——若只取他系列里的 patch 1（RT group throttling 与 fair bandwidth control 留待后续），前者正在被标记为 broken、后者在 HMP 上 IIRC 是 broken 的且主要由大服务器使用，撞上 uclamp+bw ctl 的概率很小；而 Christian 的 patch 可能让某些 microbenchmark 多一次 cache miss；他认为属主观权衡，并明确「Okay to pick this up for me and I will address the plagues in my patch so that we have the option in case we need it.」

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-009-sched-uclamp-fix-dequeue-accounting-across-static-key-update.html">sched-20261127-009</a>）`sched_uclamp_used` static key 的更新不是跨所有 callsite 原子的：一次 enqueue 可能已观察到 key 启用、对任务的 uclamp bucket 做了 inc，而随后同一任务的 dequeue 仍观察到 key 禁用、跳过 dec。结果留下 stale bucket references 与 active bits，任务睡眠或迁移后 rq clamp 仍被抬高。修复基于 Wei Wang 的报告（`Reported-by`/`Suggested-by: Wei Wang`），`Fixes: 46609ce22703 ("sched/uclamp: Protect uclamp fast path code with static key")`。

今日讨论延伸出的路线权衡（Qais 回复 Peter）：如果只取 Qais 系列里的 patch 1 而不是整套重构，RT group throttling 与 fair bandwidth control 这两条路径仍有「surprises」——前者正在被标记为 broken，后者在 HMP 系统上 IIRC 是 broken 的且主要由大服务器使用，所以 uclamp 与 bandwidth control 同时命中的概率很小，因此单独修 dequeue 记账可能已够用；但 Christian 的 dequeue-only patch 可能让某些 microbenchmark 多一次 cache miss。Qais 的原话：「It does seem every side we turn into has a thorn, but IMO they are all rubbery and don't sting. ... It's subjective which is potentially worse. All are small problems IMO.」

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/27/sched-20261127-009-sched-uclamp-fix-dequeue-accounting-across-static-key-update.html">sched-20261127-009</a>）共 2 补丁（`kernel/sched/core.c`、`kernel/sched/sched.h`）：

- **Patch 1 `sched/uclamp: Always account active clamps on dequeue`**（Christian Loehle）：把 `uclamp_rq_dec()` 的 `if (!uclamp_is_used()) return;` 改为检查任务自身有效 clamp 的 active 标志：

```c
-	if (!uclamp_is_used())
+	if (!p->uclamp[UCLAMP_MIN].active)
 		return;
```

  设计理由：enqueue 与 dequeue 都在 `rq->lock` 下更新两个 effective clamp，对已激活 clamp 的更新在同一锁内先完成 dec 再 inc，因此 dequeue 不会观察到其临时 inactive 状态；进入 `uclamp_rq_dec()` 时任一 active flag 即可判断任务是否有记账需要释放。保留 enqueue 路径的 static key（未用 uclamp 时仍跳过 enqueue 记账），只把 dequeue 改为 early active 检查；同时按 Kayra 建议删除 `uclamp_rq_dec_id()` 中现在冗余的 active 检查（v2 中 `core.c` 变为 +6/-33）。
- **Patch 2 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**（From: Qais Yousef）：把各处的 `rq->uclamp_flags & UCLAMP_FLAG_IDLE` 开写改为 `uclamp_rq_is_idle(rq)`，并在 `sched.h` 新增 `uclamp_rq_set_idle()`/`uclamp_rq_clear_idle()` wrapper，提升可读性。该补丁取自 Qais 的 v7 系列（`<20261126012836.15205-3-qyousef@layalina.io>`）。
- 作者说明：此方案以「dequeue 路径不再有 static branch」为代价，换来 static-key 更新过程中仍能正确释放已记账的 clamp；残余风险是可能瞬时漏掉一次 enqueue 记账，但作者认为此情形罕见且会在下一次 enqueue-dequeue 配对自愈。
- 改动规模（RESEND cover 摘录）：`kernel/sched/core.c | 27 +++++++++++++--------------`、`kernel/sched/sched.h | 10 ++++++++++`，2 文件 +23/−14（v1/RESEND 版）；作者列表：Christian Loehle (1) `Always account active clamps on dequeue`、Qais Yousef (1) `Use wrappers instead of open coding UCLAMP_FLAG_IDLE`。
- 性能测量方法（RESEND cover）：基于 v7.4-rc4、仅 patch 1 相对 unfixed；每格为 fix / always-on 相对 unfixed 的百分比变化，`CONFIG_UCLAMP_TASK=y`；unfixed/fixed 保持 uclamp key disabled，always-on 执行记账；每组变体 9 次 fresh boot、每 boot 20 次测量重复；变化为 paired boot-median ratios 的几何平均；正值时间/延迟更慢，正值吞吐更快。69 个 fix-vs-unfixed 比较经配对 log-ratio t 检验 + Holm 校正后，唯一保留的显著回退是 Xeon UDP_STREAM 8 KiB 吞吐 −1.54%。

## 版本演进与当前进展

*current_version: v2（2026-11-27，`<20261127111316.3321502-1-christian.loehle@arm.com>`，2 补丁）*。

- v1（2026-11-27 16:16，`<20261127081655.3159258-1-christian.loehle@arm.com>`）：2 补丁 + 完整 3 平台 benchmark；同日 16:35 重发 `[RESEND]`（内容相同）。
- 讨论期间：Peter Zijlstra 问是否打算先合这个、再让 Qais 继续处理其方案的问题；Christian 解释当前补丁解决的就是 dequeue 看不到 static branch 的核心问题；Vincent Guittot 用 dragon rb5 复测 patch 1；Kayra Cizmeci 给 Patch 1 `Reviewed-by` 并建议删掉 `uclamp_rq_dec_id()` 中冗余 active 检查。
- v2（2026-11-27 19:13）：Patch 1 采纳 Kayra 的清理与 `Reviewed-by`（`+6/-33`）；Patch 2 不动并已有 Kayra 的 `Reviewed-by`，随后 Vincent 在 21:13 给 Patch 2 `Reviewed-by`。
- 2026-11-29（今天）：Qais 在 RESEND 线程回复 Peter，同意 pick up 并承诺在自己 patch 里处理遗留；本日缓存无新版本。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：询问这是否是「先合此修，再让 Qais 继续处理其方案遗留问题」的计划（「So we're going to do this first and then Qais can work on issues still plaguing his approach? Is that the thinking?」）；未明确反对，但暗示需要理清与 Qais v7 方案的关系。
- **Vincent Guittot（sched/fair 维护者）**：在 dragon rb5 上实测 patch 1（`perf sched pipe -T`、perf cpufreq gov、仅 WFI）：big −0.68%（±0.32%）、medium −1.35%（±0.58%）、little −3.99%（±0.56%）。他表示目前没有更好的方案，虽然一贯倾向于把这类特性放在 static key 后避免惩罚非用户，但若其他人接受，该方案对他也可接受；并对 Patch 2 给 `Reviewed-by`。
- **Kayra Cizmeci（reviewer）**：认为虽看不到更干净的修法、代码正确（active 由 `uclamp_rq_inc_id()` 设置），给 Patch 1 `Reviewed-by`，并 nit 建议删除 `uclamp_rq_dec_id()` 中冗余 active 检查（v2 已采纳）；Patch 2 此前亦获其 `Reviewed-by`。
- **Qais Yousef（Patch 2 作者、v7 方案作者）**：今日回复 Peter——两边都有小问题但都是主观权衡；若只取他系列 patch 1，RT group throttling 与 fair bandwidth control 留有风险但命中概率低；Christian 的 patch 可能带来额外 cache miss；同意先 pick up 由他在自己 patch 中处理遗留问题。
- 争议点：dequeue 路径失去 static branch 带来的非用户性能代价（Vincent 量测 little 上约 −4%）；以及是否应等待 Qais v7 路线收敛（今日 Qais 已表示可先取本系列）。

## 合入评估

*likelihood=high*。核心 bug 明确（static-key 更新跨 callsite 非原子导致记账不平衡）、补丁小且有 Wei Wang 报告、两位经验贡献者 R-b 与完整 3 平台数据；v2 已清理 Kayra 的 nit，今日 Qais 明确同意先 pick up 本方案并在自己 patch 里处理遗留。*blocking_issues*：① 是否先于 Qais v7 重构合入需 Peter/维护者拍板（Qais 已口头同意）；② 去掉 dequeue static key 的非用户性能代价（little 核约 −4%）需维护者接受；③ v2 尚待 Peter 最终确认/Acked-by。*next_action*：Peter 确认路线并收取 v2；可考虑 Cc stable（带 `Fixes`）。

## 效果评估

作者给出 patch 1 在 v7.4-rc4 上的 3 平台（i7-13700K、Xeon、Orion）对照数据：9 次新 boot、每 boot 20 次测量，`fix / always-on` 相对未修复的百分比变化（正值：时间/延迟更慢，吞吐更高更快）：

- `pipe-processes / usec_per_op`：i7-13700K (+0.18%) / +1.56%；Xeon (-0.002%) / +2.41%；Orion -1.17% / +1.19%。
- `pipe-threads / usec_per_op`：i7-13700K -0.78% / +0.88%；Xeon (+0.01%) / +2.91%；Orion (-1.61%) / (+0.53%)。
- `schbench-256k / wakeup_p99_us`：i7-13700K (+0.42%) / (+0.51%)；Xeon (+2.33%) / +10.62%；Orion (-1.44%) / (-0.37%)。
- `schbench-4096k / wakeup_p99_us`：i7-13700K +32.68% / (+12.93%)；Xeon (-10.66%) / (+2.71%)；Orion (+3.03%) / -6.99%。
- `tcp-stream-64 / Mbps`：i7-13700K (+3.05%) / +18.60%；Xeon (+0.12%) / +23.54%；Orion +2.50% / +2.09%。
- `tcp_rr / transactions_per_sec`：i7-13700K (-0.57%) / -1.68%；Xeon (-0.66%) / -1.33%；Orion (+0.10%) / -1.58%。
- `udp-stream-8192 / rx_Mbps`：i7-13700K (-0.25%) / -0.39%；Xeon -1.54% / -1.01%；Orion -0.96% / (+0.15%)。

其余指标多数在 ±3% 内或统计不显著（括号表示不显著）；69 组 fix-vs-unfixed 比较经配对 log-ratio t 检验与 Holm 校正后，仅剩一项显著回退：**Xeon UDP_STREAM 8 KiB 吞吐 −1.54%**。

Vincent Guittot 在 dragon rb5 上独立复测 patch 1（`perf sched pipe -T`，perf cpufreq gov，仅 WFI）：big −0.68%（±0.32%）、medium −1.35%（±0.58%）、little −3.99%（±0.56%）。

## 我可以参与的点

- **testing**：在无 uclamp 用户的常规负载（尤其 little 核、嵌入式）上复测 patch 1 的静默开销，补充 Vincent 的 −4% 数据点；并验证 static key 开关瞬间（`sched_uclamp_used` toggling）不再出现 rq clamp 泄漏。
- **review**：确认 `uclamp_rq_dec()` 用 `p->uclamp[UCLAMP_MIN].active` 判断在 `uclamp_rq_dec_id()` 删掉内部 active 检查后，经 `uclamp_rq_reinc_id()` 等路径仍严格平衡。
- **discussion**：在列表上推动明确该系列与 Qais v7 系列（`sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`）的分工与合入顺序，并确认该系列与 Qais v7 系列的合入顺序。

## 参考链接

- v1 cover: https://lore.kernel.org/all/20261127081655.3159258-1-christian.loehle@arm.com/
- RESEND cover: https://lore.kernel.org/all/20261127083542.3172843-1-christian.loehle@arm.com/
- v2 cover: https://lore.kernel.org/all/20261127111316.3321502-1-christian.loehle@arm.com/
- Peter Zijlstra 提问（被回复邮件）: https://lore.kernel.org/all/20261127094057.GP49833@noisy.programming.kicks-ass.net/
- Qais Yousef 回复（今天）: https://lore.kernel.org/all/44C2CD05-F61F-4529-9705-5EAC382F2A58@layalina.io/
- Christian 回应: https://lore.kernel.org/all/463be079-28c8-4712-b5e6-f1e1b599c7e0@arm.com/
- Vincent Guittot 实测: https://lore.kernel.org/all/CAKfTPtB67yXDi84yXy3=x2znRYt5huQNiHDK-0KYxAcezHhULg@mail.gmail.com/
- Kayra Cizmeci Reviewed-by: https://lore.kernel.org/all/awlRErm6iR2QsWUX@scheduler.schedules/
- Vincent 对 Patch 2 Reviewed-by: https://lore.kernel.org/all/CAKfTPtBJdk86ozXXu89WyV+_An5bm5aMqLqF9V5ht=kp2k2Kmw@mail.gmail.com/
- 邮件正文引用的 Qais v7 idle-flag wrapper 补丁: https://lore.kernel.org/all/20261126012836.15205-3-qyousef@layalina.io/
