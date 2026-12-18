---
id: sched-20261126-012
date: '2026-11-26'
subject: 'sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues'
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: <20261023220431.1106611-2-jstultz@google.com>
lore_url: https://lore.kernel.org/all/CANDhNCqFJac-9U7F9-4bPpJpQB6Z62OX4gBtdW8DT0qirxLH1g@mail.gmail.com/
authors:
- John Stultz
maintainers_involved:
- Tejun Heo
current_version: v33
patch_series:
- version: v33
  msgid: <20261023220431.1106611-2-jstultz@google.com>
  date: '2026-10-23'
  summary: 1/7：off-CPU sleeping dequeue 保留 sleep-persistent PSI 标志，按 psi_task_switch()
    的 runnable→sleeping 转换处理
  review_outcome: Tejun 给 Tested-by 并证明非 proxy 触发路径；K Prateek 提 nit 与 DEQUEUE_DELAYED
    建议（作者将采纳）；Zhan 的 wake_clock 问题作者尚未理解
upstream_commit: null
fixes_commit: c2ae8b0df2d1
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 下一版未发出（K Prateek 的 nit 重构与 DEQUEUE_DELAYED 早退待落实）
  - Zhan 提出的 psi_avgs_work() worker wake_clock 问题未澄清
  - 属 RFC 阶段的 v33 系列，需随整体推进
  next_action: 作者发下一版（含建议与 Tejun 标签）；与 Zhan 澄清 wake_clock 场景
contribution_opportunities:
- kind: discussion
  description: 分析 psi_avgs_work() worker 入睡时 wake_clock 丢失，是否需区分 wake_clock=false
- kind: testing
  description: 在 CONFIG_SCHED_PROXY_EXEC=n 下复测 iowait+delay-dequeue+sched_setscheduler
    触发路径
- kind: review
  description: 审阅下一版 psi_task_change(p, clear, set) 统一调用与 DEQUEUE_DELAYED 早退的覆盖范围
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 4
related_articles:
- sched-20261024-001
- sched-20261026-006
- sched-20261030-020
tags:
- psi
- proxy_execution
title: 'sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>：John Stultz 的 proxy execution 第 5 阶段「Sleeping Owner Handling」v33（7 补丁）中的 1/7——`psi_dequeue()` 在 `DEQUEUE_SLEEP` 且 `TSK_ONCPU` 已清时把 sleep-persistent 的 `TSK_MEMSTALL` 等标志整片清掉，导致唤醒时 `TSK_MEMSTALL_RUNNING` 无对应 `TSK_MEMSTALL`、psi.mem.full 超过 psi.mem.some、`get_recent_times()` 下溢；修法是按 `psi_task_switch()` 的 runnable→sleeping 转换处理，保留这些标志（`Fixes: c2ae8b0df2d1`，Reported-by David Stevens）。
- <a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>：K Prateek Nayak 与 Zhan Xusheng 对 1/7 提出补充意见——K Prateek 建议 blocked donor 入睡需补设 PSI flags（做 `psi_sched_switch()` 漏掉的事）、可用 `DEQUEUE_DELAYED` 早退；Zhan 指出 `psi_task_switch()` 在 `psi_avgs_work()` worker 入睡时会清 `wake_clock`，而 `psi_task_change()` 恒传 `wake_clock=true`，该检查在这里丢了。
- <a class="article-ref" href="/lkm/2026/10/30/sched-20261030-020-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261030-020</a>：Tejun Heo 对 1/7 给出 `Tested-by`，并证实该补丁还修掉一个不依赖 proxy execution 即可触发的 PSI 告警路径（fair 任务 iowait 睡眠 + delay-dequeue 后被 `sched_setscheduler()` 移到 SCHED_FIFO，`switching_from_fair()` 以 `DEQUEUE_SLEEP | DEQUEUE_DELAYED` dequeue 时清掉 `TSK_IOWAIT`，唤醒即报 `psi: inconsistent task state!`）；无补丁 10/10 次 boot 一秒内复现，仅应用 1/7 后 0/10 次复现。
- sched-20261126（今天）：John Stultz 集中回复四位评审者——对 **K Prateek Nayak** 的 nit（把 clear/set 声明提前、最后统一调用一次 `psi_task_change()`）回「Ack. I'll rework it as you suggest!」；对 K Prateek 另一条「blocked donor 入睡补设 PSI flags / 用 `DEQUEUE_DELAYED` 早退」的建议回「That looks like it is working. I'll include it in my next iteration!」；对 **Tejun Heo** 的 `Tested-by` 与 reproducer 表示感谢并会把标签纳入下一版；对 **Zhan Xusheng** 的 `psi_avgs_work()` worker `wake_clock` 问题表示尚未完全理解，请对方展开说明（并称看不到在这里加类似 `PF_WQ_WORKER` 检查如何生效）。下一版尚未发出。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a> / 20261030-020）`psi_dequeue()` 在 `DEQUEUE_SLEEP` 且 `TSK_ONCPU` 已清时，原本沿用「迁移」的处理整片清掉 sleep-persistent 的 PSI 标志（`TSK_MEMSTALL`、`TSK_IOWAIT` 等）。这使唤醒路径 `psi_enqueue()` 看到不对称的任务状态并触发 `psi: inconsistent task state!`；Tejun 进一步证明该缺陷**不依赖 proxy execution**：一个 fair 任务在 iowait 中睡眠并被 delay-dequeue，随后 `sched_setscheduler()` 把它改为 SCHED_FIFO，`switching_from_fair()` 以 `DEQUEUE_SLEEP | DEQUEUE_DELAYED` dequeue 时 `TSK_ONCPU` 已清，自 `c2ae8b0df2d1`（"sched/core: Fix psi_dequeue() for Proxy Execution"）起 `psi_dequeue()` 会清掉全部 PSI 标志（含 `TSK_IOWAIT`），唤醒时立即告警。

## 技术方案

（承接 v33 的 1/7）1/7 `sched/psi: Preserve sleep-persistent PSI flags on off-CPU sleeping dequeues`（`Fixes: c2ae8b0df2d1`）：在 off-CPU sleeping dequeue 时**保留** sleep-persistent 的 `TSK_MEMSTALL` 等标志，按 `psi_task_switch()` 的 runnable→sleeping 转换处理，避免迁移式整片清零导致的 `psi.mem.full > psi.mem.some` 与 `get_recent_times()` 下溢。

今日无新代码；作者确认将纳入下一版的改动：

- 按 K Prateek 的 nit 重构：在函数顶部声明 `clear`/`set`（`clear` 初值取 `p->psi_flags`），按条件覆盖，最后统一调用一次 `psi_task_change(p, clear, set)`，去掉当前的提前返回/就地调用；
- 按 K Prateek 的另一建议处理 blocked donor 睡眠场景（补设 PSI flags；利用 `DEQUEUE_DELAYED` 早退），作者称「That looks like it is working」；
- 保留 Tejun 的 `Tested-by` 与 reproducer 到下一版；
- 关于 Zhan Xusheng 提出的 `psi_avgs_work()` worker 入睡时 `wake_clock` 会被 `psi_task_switch()` 清掉（`psi_task_change()` 恒传 `wake_clock=true`）的问题，作者表示尚未看懂具体链路，请其进一步说明。

## 版本演进与当前进展

*current_version: v33（2026-10-23，`<20261023220431.1106611-2-jstultz@google.com>`，7 补丁系列中的 1/7）*。

- 10-24 / 10-26：v33 发出并收到 K Prateek、Zhan Xusheng 的 review。
- 10-30：Tejun 给出 `Tested-by` 与非 proxy 触发路径的强证据。
- 11-26（今天）：作者逐条回复评审者（并承诺按 K Prateek 建议 rework、把 Tejun 的测试签纳入下一版、向 Zhan 追问细节）；下一版尚未发出。

## Maintainer 意见与讨论焦点

- **Tejun Heo（维护者）**：给出 `Tested-by` 并指出该补丁修复了非 proxy-exec 的通用 PSI 告警路径（fair/iowait + delay-dequeue + `sched_setscheduler()` 改类），10/10 复现 vs 0/10，是极强的必要性论证；作者将把其标签与 reproducer 纳入下一版。
- **K Prateek Nayak（reviewer）**：两条意见——① 代码风格 nit（统一 `psi_task_change(p, clear, set)`，作者 `Ack` 采纳）；② blocked donor 入睡时补设 PSI flags / 用 `DEQUEUE_DELAYED` 早退（作者称验证可行，将纳入）；另此前曾质疑 `wake_clock` 相关问题。
- **Zhan Xusheng（reviewer）**：指出 `psi_task_switch()` 在 `psi_avgs_work()` worker 入睡时会清 `wake_clock`（防 worker 重新武装自己的 work），而 `psi_task_change()` 恒传 `wake_clock=true`，该检查在此路径丢失——**该问题作者今日仍未理解、尚未解决**，需 Zhan 进一步展开。
- 无 NAK；主要未闭环点是 Zhan 的 `wake_clock` 问题。

## 合入评估

*likelihood=medium*。补丁本身获维护者 `Tested-by` 且有独立于 proxy-exec 的复现证据，必要性充分；但它属于仍处 RFC 阶段的 v33 proxy-exec 系列的一部分，作者下一版才落实 K Prateek 的两条建议，且 Zhan 的 `wake_clock` 问题未澄清。

*blocking_issues*：① 下一版尚未发出（含 nit 重构与 `DEQUEUE_DELAYED` 早退）；② Zhan Xusheng 的 `psi_avgs_work()` worker `wake_clock` 问题未澄清；③ 作为 v33 系列一部分，需随整体 RFC 推进。

*next_action*：作者发出下一版（含 K Prateek 建议与 Tejun 标签）；作者与 Zhan 澄清 `wake_clock` 场景；维护者确认。

## 效果评估

- Tejun Heo 的验证：无补丁 10/10 次 boot 一秒内复现 `psi: inconsistent task state!`；仅应用 1/7 后 0/10 次复现（并附 reproducer，声称该路径无需 proxy execution）。
- 无性能数据。

## 我可以参与的点

- **review / discussion**：帮助分析 Zhan Xusheng 提出的 `psi_avgs_work()` worker 入睡时 `wake_clock` 丢失问题，确认新路径是否应区分 `wake_clock=false`。
- **testing**：在非 proxy-exec 配置（`CONFIG_SCHED_PROXY_EXEC=n`）下按 Tejun 的思路（iowait + delay-dequeue + `sched_setscheduler()` 改 SCHED_FIFO）复测并回帖。
- **review**：审阅下一版 `psi_task_change(p, clear, set)` 统一调用后的逻辑等价性，及 blocked donor 路径用 `DEQUEUE_DELAYED` 早退是否覆盖所有进入该函数的 dequeue 来源。

## 参考链接

- 今日作者回复（K Prateek nit）: https://lore.kernel.org/all/CANDhNCqFJac-9U7F9-4bPpJpQB6Z62OX4gBtdW8DT0qirxLH1g@mail.gmail.com/
- 今日作者回复（Zhan）: https://lore.kernel.org/all/CANDhNCraG6YsrtJiGhosGKfaSXGYYNddAp90jdSnRKVwZwhdgA@mail.gmail.com/
- 今日作者回复（Tejun）: https://lore.kernel.org/all/CANDhNCqFgEoim3h4L34836g7gRrBUoOYcKZH3JB--KN0hJVvwg@mail.gmail.com/
- 今日作者回复（K Prateek 另一建议）: https://lore.kernel.org/all/CANDhNCrxuWTohB_Vs+cmKyhNVbfiRMRhmdgLZ+2OoRHWh3cYPQ@mail.gmail.com/
- 前几日文章: <a class="article-ref" href="/lkm/2026/10/24/sched-20261024-001-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261024-001</a>、<a class="article-ref" href="/lkm/2026/10/26/sched-20261026-006-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261026-006</a>、<a class="article-ref" href="/lkm/2026/10/30/sched-20261030-020-sleeping-owner-handling-for-proxy-execution-v33.html">sched-20261030-020</a>
