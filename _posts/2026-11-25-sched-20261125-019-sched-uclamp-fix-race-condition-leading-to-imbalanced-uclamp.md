---
id: sched-20261125-019
date: '2026-11-25'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261121041507.39582-2-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved: []
current_version: v6
patch_series:
- version: v5
  msgid: <20261103005953.56271-1-qyousef@layalina.io>
  date: '2026-11-03'
  summary: 4 补丁：竞态修复 + UCLAMP_FLAG_IDLE wrapper + RFC revert RT nr_running 越界 + 移出
    core.c 配对
  review_outcome: 无外部 review
- version: v6
  msgid: <20261121041507.39582-2-qyousef@layalina.io>
  date: '2026-11-21'
  summary: 3 补丁：进 idle 校正竞态、wrapper 化、uclamp_rq_{inc,dec} 移出 core.c 与 nr_running 配对；删
    RFC RT revert
  review_outcome: 2/3 获 Kayra Reviewed-by；Christian 给出三平台数据并预告 active check 上移版
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 无调度维护者 review
  - 3/3 需按 Christian 发现调整 active check 位置以消除 always-on 性能回退
  - RT group 节流遗留未闭环
  next_action: 整合 Christian 的 uclamp_rq_dec() 修正版与数据；等 Peter 等维护者评审 1/3、3/3
contribution_opportunities:
- kind: testing
  description: 多平台复跑 mainline/dequeue-only/always-on 对比并验证 active check 上移版本
- kind: review
  description: 审阅 3/3 与 nr_running 配对中 uclamp_rq_dec active 检查顺序与开销
- kind: testing
  description: 开启 uclamp 与 RT/CFS 带宽节流验证计数不失衡、无 idle 回归
generated_at: '2026-11-26T00:36:00+08:00'
source_email_count: 1
related_articles:
- sched-20261102-021
- sched-20261103-016
- sched-20261121-009
tags:
- uclamp
- rt
- cgroup
title: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/25/sched-20261025-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261025-001</a>：Qais Yousef 修 uclamp static key 非原子翻转导致的 rq 计数失衡竞态。
- <a class="article-ref" href="/lkm/2026/10/26/sched-20261026-002-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261026-002</a>（v2）：修链接错误、idle 检测改 WARN_ON。
- <a class="article-ref" href="/lkm/2026/10/29/sched-20261029-001-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261029-001</a>（v4）：拆 1/2（竞态）+2/2（wrapper）；Christian 指出 CFS 带宽节流不调 `uclamp_rq_dec()`。
- <a class="article-ref" href="/lkm/2026/10/30/sched-20261030-004-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261030-004</a>：上升为 CFS/RT 带宽节流 partial-dequeue 绕过 core {en,de}queue 的「薛定谔任务」；Peter 提议节流路径自补 uclamp_rq_{dec,inc}。
- <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a>：Qais 给出新方案——把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对，确保增删即 uclamp 增删；RT 侧需部分 revert `f4ebcbc0d7e00`。
- <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a>（v5）：扩为 4 补丁（含 RFC revert RT nr_running 越界管理），暂无外部 review。
- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：**v6 收敛为 3 补丁**——1/3 竞态修复（进 idle 时校正）、2/3 UCLAMP_FLAG_IDLE wrapper（已获 Kayra Cizmeci Reviewed-by）、3/3 把 `uclamp_rq_{inc,dec}()` 移出 core.c 并与 `{add,sub}_nr_running()` 配对；不再含 v5 的 RFC RT revert。仍无调度维护者 review。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261125-019</a>（今天）：Christian Loehle 给出 MeteorLake / Xeon / Orion 三平台对比矩阵（mainline、dequeue-only fix、always-on `uclamp_is_used()` 即去掉 static branch 优化）：always-on 在多处出现回退（tcp-stream-64 达 +10.86%/+15.31%/+2.96%，pipe-processes usec_per_op +1.42%/+1.86%/+1.68%，Xeon/Orion 的 schbench-256k wakeup_p99 +11.06%/+9.45%），dequeue-only fix 基本中性且 MeteorLake/Xeon 的 schbench wakeup_p99 明显改善（-18.72%/-19.12%、-11.03%）。他补充：把 active check 上移到 `uclamp_rq_dec()` 可消除回退，将另发该版本与数据。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> → <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v5 起方案从「事后纠错」升级为「结构性配对」；v6 用 idle 校正与 nr_running 配对收敛。今日补充的是移除 static branch 优化（`uclamp_is_used()` 恒真）与仅 dequeue 修复对性能的影响评估。

## 技术方案

（承接 v6，3 补丁）：

- **1/3**：接受 static key 翻转的非原子性，改在**进入 idle 时**做校正动作，保证该瞬态只在 `uclamp_sched_used` 使能后短暂存在（`init_uclamp_rq()` 改为非 static 供 idle 路径调用）。
- **2/3**：用 `uclamp_rq_is_idle()/set_idle()/clear_idle()` wrapper 替换 `UCLAMP_FLAG_IDLE` 的 open coding（可读性）。
- **3/3**：把 `uclamp_rq_{inc,dec}()` 从 core.c 移出并与 `{add,sub}_nr_running()` 配对——每个关心 uclamp 的类在更新 nr_running 时同步更新 rq uclamp 状态；RT 侧用 `{inc,dec}_tasks()`；RT group 节流因「不真正 dequeue、只对 nr_running 撒谎」留待后续（有提案标记其 broken）；顺带删掉 `sched_delayed` 守卫与 `flags` 参数（现已在恰当时机做操作）。

今日 Christian 的测试方案与结论：对比 mainline vs 「dequeue-only fix」 vs 「`uclamp_is_used()` always true（完全不用于 static branch 优化）」；并指出把 active check 上移到 `uclamp_rq_dec()` 就能消除 always-on 带来的回退，将单独发该版本及数字。

## 版本演进与当前进展

*current_version: v6（2026-11-21，`<20261121041507.39582-2-qyousef@layalina.io>`，3 补丁）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）：删 RFC RT revert，1/3 改为 idle 进入时校正，2/3 已获 Reviewed-by。
- 今天（2026-11-25）：v6 线程内 Christian Loehle 发布新 benchmark 数据并提出 `uclamp_rq_dec()` 上移 active check 的后续版本（尚未发出）。

## Maintainer 意见与讨论焦点

- **Christian Loehle（reviewer）**：用三平台对比证明「always-on 去掉 static branch 优化」会带来多个指标回退（具体数字见效果评估），而 dequeue-only fix 基本无回退；并提出改进：把 active check 上移到 `uclamp_rq_dec()` 可消除回退，将另发版本与数据。暗示 3/3 与 nr_running 配对方案需注意 `uclamp_rq_dec()` 内 active 判断的位置/开销，不能简单退回 always-on。
- **Kayra Cizmeci（reviewer）**：前情对 2/3 wrapper 化给 Reviewed-by。
- 调度维护者（Peter 等）今日仍未直接评审 v6；无 NAK。焦点是修正实现的性能影响（static branch 优化与 active check 放置）。

## 合入评估

*likelihood=medium*。v6 结构收敛、2/3 已有 Reviewed-by，且今日新的 benchmark 数据为性能影响提供量化依据；但 1/3 与 3/3 仍缺调度维护者 review，且 Christian 预告的 `uclamp_rq_dec()` active check 修正版尚未发出，v6 的 3/3 可能需相应调整。*blocking_issues*：① 无调度维护者 review；② 3/3 需按 Christian 的发现调整 active check 位置以消除性能回退；③ RT group 节流遗留未闭环。*next_action*：作者等待/整合 Christian 的新版本与数据，结合 Peter 意见更新；维护者评审 1/3、3/3。

## 效果评估

Christian Loehle 在三台机器（MeteorLake、Xeon、Orion）上相对 mainline 的实测（dequeue-only fix / always-on）：

- `messaging-processes / seconds`：MeteorLake -1.00% / (+0.02%)；Xeon (-0.11%) / +0.67%；Orion (+0.02%) / (+0.34%)。
- `messaging-threads / seconds`：MeteorLake (+0.06%) / (+0.58%)；Xeon (+0.04%) / (-1.04%)；Orion (-0.10%) / (-0.08%)。
- `pipe-processes / usec_per_op`：MeteorLake (-0.06%) / +1.42%；Xeon (+0.33%) / +1.86%；Orion +1.29% / +1.68%。
- `pipe-threads / usec_per_op`：MeteorLake (+0.16%) / +1.18%；Xeon (+0.22%) / +1.99%；Orion +3.46% / +2.42%。
- `schbench-256k / wakeup_p99_us`：MeteorLake -18.72% / (-1.45%)；Xeon (+2.63%) / (+11.06%)；Orion (-3.65%) / (-2.36%)。
- `schbench-4096k / wakeup_p99_us`：MeteorLake -19.12% / (-7.35%)；Xeon -11.03% / (-6.98%)；Orion (+0.14%) / (+9.45%)。
- `tcp-stream-64 / Mbps`：MeteorLake (+0.81%) / +10.86%；Xeon (-0.67%) / +15.31%；Orion +3.98% / +2.96%。
- 其余 `tcp-stream`/`udp-stream`/`tcp_rr`/`udp_rr`/`schbench-*/rps` 多数在 ±3% 内波动（括号表示统计上不显著）。

结论：always-on 在 `pipe-*` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 上出现明确回退；dequeue-only fix 大体中性，且在 MeteorLake/Xeon 的 schbench wakeup_p99 上有显著改善。Christian 表示将 active check 上移后另发版本与数据。

## 我可以参与的点

- **testing**：在更多平台复跑 Christian 的三组对比（mainline / dequeue-only fix / always-on），特别验证把 active check 上移 `uclamp_rq_dec()` 后是否保留 dequeue-only 的改善且消除回退。
- **review**：审阅 3/3 把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对时 `uclamp_rq_dec()` 的 active 检查顺序/开销是否满足 Christian 的修正要求。
- **testing**：开启 uclamp + RT/CFS 带宽节流的负载验证计数不再失衡、无 idle 路径回归。

## 参考链接

- v6 1/3: https://lore.kernel.org/all/20261121041507.39582-2-qyousef@layalina.io/
- Christian 今日数据: https://lore.kernel.org/all/f607fd0e-64ff-4b1e-92b0-88cd04fd6ffb@arm.com/
- v5 cover: https://lore.kernel.org/all/20261103005953.56271-1-qyousef@layalina.io/
- v4 线程: https://lore.kernel.org/all/20261029131354.11030-1-qyousef@layalina.io/
