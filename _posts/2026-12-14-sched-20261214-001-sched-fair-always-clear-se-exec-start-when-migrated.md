---
id: sched-20261214-001
date: '2026-12-14'
subject: 'sched/fair: Always clear se->exec_start when migrated'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261211141119.1442608-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261211141119.1442608-1-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved:
- Vincent Guittot
current_version: v4
patch_series:
- version: v3
  msgid: <20261106151947.3991524-1-vincent.guittot@linaro.org>
  date: '2026-11-06'
  summary: 20 补丁改进短 slice 延迟：正 lag 衰减、选 CPU 考虑 slice、fair push 回调、feec cost+slice、修复同时唤醒堆叠
  review_outcome: Kayra/Peter/K Prateek/Li kunyu 多轮评审；WRITE_ONCE、min_slice 初值、push
    走 hot path、sched_class_above、12/20 nios2 warning 等
- version: v4
  msgid: <20261211141119.1442608-1-vincent.guittot@linaro.org>
  date: '2026-12-11'
  summary: 20 补丁 v4：含 exec_start、reset lag、min slice、push/force push/optimize push、EAS
    等
  review_outcome: 12-12 Tim 提 idle_seq 两问、Hillf 质疑 slice 判据、lkp 报 patch 11/15 W=1
    warnings、zhidao 指出 patch 12 cpu_active 竞态、Kayra 要求 Fixes；12-14 Kayra 实测 patch
    01 给 Tested-by，Vincent 补 Fixes e1fad12dcb66 并回应 patch 03/07/12 意见
upstream_commit: null
fixes_commit: e1fad12dcb66
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - lkp patch 11/15 的 5 条 W=1 thread-safety-analysis warnings 需修复
  - patch 03 idle_seq 递增位置（idle 类进入 idle vs fair dequeue）、tg_unthrottle_up() 是否保留
    lag、DEQUEUE_SAVE 语义待定稿
  - patch 12 cpu_active 检查待合并进补丁
  - 缺 Peter Zijlstra 对 v4 整体 review
  next_action: Vincent 修 lkp warnings、在 v5 落实 patch 03/12 调整并补全 Fixes/Tested-by 标签；Peter
    评审 v4 方向与规模
contribution_opportunities:
- kind: testing
  description: 构造 cgroup 节流-解除节流（tg_unthrottle_up）边界测试与含 RT/DL 的 idle_seq 边界测试，验证
    patch 03 是否保留 lag
- kind: review
  description: 审 patch 03 把 idle_seq 递增移到 idle 类进入 idle 的覆盖范围（play_idle/sched_ext/forced
    idle）与 DEQUEUE_SAVE 处理
- kind: review
  description: 核对 patch 11/15 锁配对/锁注解修复，以及 patch 12 cpu_active 检查或 is_cpu_allowed()
    重构取舍
- kind: discussion
  description: 建议按主题拆分 20 补丁系列以降低评审难度
generated_at: '2026-12-14T23:59:00+08:00'
source_email_count: 8
related_articles:
- sched-20261106-002
- sched-20261107-004
- sched-20261109-002
- sched-20261110-010
- sched-20261111-009
- sched-20261112-015
- sched-20261113-011
- sched-20261120-011
- sched-20261212-011
tags:
- eevdf
- cfs
- load_balance
- perf
title: 'sched/fair: Always clear se->exec_start when migrated'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>：Vincent Guittot（sched/fair 维护者）的 v3 大系列（20 补丁）改进短 slice 任务调度延迟：正 lag 衰减、选 CPU 考虑 slice、fair 类新增 push 回调、feec() 按 cost+slice 选 CPU、修复多任务同时醒来堆叠同一 idle CPU；dragonboard rb5 上 4 短任务同时醒来平均延迟约 1051us→61us，hackbench pipe +15-25%，cyclictest 99.9 分位略回退。
- <a class="article-ref" href="/lkm/2026/11/07/sched-20261107-004-improving-latency-of-short-slice-tasks.html">sched-20261107-004</a>：Kayra Cizmeci 评审 patch 02–06/20，对 03/04/05 给 Reviewed-by，对 02/20 指出需 WRITE_ONCE 与 03/20 READ_ONCE 配对，对 06/20 提出 min slice 选 CPU 可能选到有 RT 任务在跑的 CPU 的担忧并给 diff。
- <a class="article-ref" href="/lkm/2026/11/09/sched-20261109-002-improving-latency-of-short-slice-tasks.html">sched-20261109-002</a>：Peter Zijlstra 评审——08/20 质疑「为何新增列表 + plist」并建议限界，02/20 判定无 WRITE_ONCE 可行但会 KCSAN 告警，06/20 指出 READ_ONCE 应为 rcu_dereference。
- <a class="article-ref" href="/lkm/2026/11/10/sched-20261110-010-improving-latency-of-short-slice-tasks.html">sched-20261110-010</a>：Vincent 逐条回应——02 补注释并实测 WRITE_ONCE 代价、06 顺带修 `set_idle_cores`、08 解释坚持独立小列表 + 复用 plist 的动机。
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-009-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261111-009</a>：Peter 继续对 08/20 提限界建议（学 `detach_one_task()` 只考虑尾部第一个合适任务，且 plist 对 fair/DL 无意义）；K Prateek Nayak 补问 02/20 是否遗漏 `DEQUEUE_CLASS` 路径。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-015-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261112-015</a>：Kayra 密集评审 patch 02–06 并给 R-b；Peter 提议把 `cfs_tasks` 做成 RB-tree 或按 `{slice, exec_start}` 排序的 augmented list；Vincent 回应可用 RB 树并愿下一版加 slice 排序。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>：Li kunyu 追问 08/20 与 13/20 的类比较应为 `sched_class_above()` 语义、以及 push 是否应移入 load balance 路径；Vincent 逐条回应（push 是按任务即时响应、LB 不合适）；lkp 报 12/20 在 nios2 allnoconfig W=1 下 warning。
- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>：Vincent 单独发出 `sched/fair: Always clear se->exec_start when migrated` v1：把迁移清 `se->exec_start` 从 `enqueue_entity()` 上移到 `enqueue_task_fair()` 入口，覆盖迁移到 throttled cfs_rq 时被提前返回跳过的路径；Kayra 追问 `Fixes` tag 与更明确 changelog。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>：针对 Vincent 的 v4 20 补丁系列（12-11 发出，cover 不在 12-12 缓存）出现 6 封回复——Tim Chen 对 patch 03/20 提 `idle_seq` 两问（RT/DL 占用时 CPU 变 idle 不更新；`DEQUEUE_SAVE` 未跳过）、Hillf Danton 质疑 patch 07/20「为何优先 slice 更长 CPU」、lkp 报 patch 11/20 3 条与 patch 15/20 2 条 W=1 thread-safety-analysis warning、zhidao su 指出 patch 12/20 `cpu_active` TOCTOU、Kayra 为 patch 01/20 要求 `Fixes:` 并给带场景的 `Reviewed-by`；当时无 Vincent 回复、无 v5。
- sched-20261214（今天）：**Vincent Guittot 逐条回复昨日意见并收到实测数据**——① **Kayra Cizmeci 完成实测并给 `Tested-by`**：把 TB 改为 RT 类让 TA 不被调度、`exec_start` 保持不动，在 `task_hot()` 结尾和 `enqueue_task_fair()` 提前返回处加两处 trace，基座中 `exec_start` 任意运行都未被重置/覆盖，打补丁后被重置；② Vincent 接受 patch 01 的 `Fixes:` 并给出 `Fixes: e1fad12dcb66 ("sched/fair: Switch to task based throttle model")`（同时谢测试）；③ **K Prateek Nayak** 追问 patch 03 是否也应保留 `tg_unthrottle_up()` 入队时的 lag（节流后 cfs_rq 空闲会每次重置 lag、总偏向短 deadline 任务），Vincent 回「Fair enough」，并解释自己在 `rq->nr_running` 与 `cfs_rq->h_nr_queued` 间摇摆、考虑把 `idle_seq` 递增放到 idle 类进入 idle 处（forced idle 下任务 pending 时也会递增）；④ Vincent 回复 Hillf：短 slice 任务可打断当前任务的 slice protection 抢占，同长或更长 slice 的任务会等到 slice protection 结束；⑤ Vincent 对 zhidao 的 patch 12 指出回「Good catch」。无 v5。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261212-011</a>）短 slice 任务在 EEVDF 下因 slice 短、lag 与调度延迟叠加而排不上队，多任务同时醒来会堆叠同一 idle CPU。Vincent Guittot 的 v3（20 补丁）用「正 lag 衰减 + 选 CPU 考虑 slice + fair 类 push 回调 + feec 按 cost/slice + 修复同时唤醒堆叠」应对；经 Peter/Kayra/K Prateek/Li kunyu 多轮评审在 v3 内收敛了 WRITE_ONCE、min_slice 初值、RT 竞争、push 限界/数据结构、DEQUEUE_CLASS 与 sched_class_above 语义、push 应放 hot path 等问题，10-20 单独发出的 exec_start 修复也被要求补 Fixes 并并入主系列。v4（20 补丁）把上述修复与新增 push 机制、EEVDF lag/min-slice/EAS 改造合并为一个系列；12-12 的 6 封回复分别落在 v4 的 patch 01/03/07/11/12/15，问题集中在：① patch 01 的 throttled-migration 路径未清 `exec_start`；② patch 03 的 `idle_seq` 递增条件对 RT/DL 与 `DEQUEUE_SAVE` 的处理；③ patch 07 的「优先 slice 更长 CPU」依据缺少说明；④ patch 11/12/15 的 push/force-push 实现对线程安全注解与 `cpu_active` 的防护；⑤ kbuild 在 W=1 线程安全分析下报错。

今天的问题焦点转为作者回应与验证：patch 01 获得实测 `Tested-by` 并补上 `Fixes: e1fad12dcb66`；patch 03 新增「`tg_unthrottle_up()` 入队是否也要保留 lag」的边界（否则节流后 cfs_rq 空闲、每次唤醒重置 lag 会让长 deadline 任务一直排不上），Vincent 倾向把 `idle_seq` 递增移到 idle 类真正进入 idle 处；patch 07 补齐了「slice 保护」的设计依据；patch 12 的 `cpu_active` 竞态被作者认可为真实问题。仍未回应 lkp 的 5 条 W=1 warning，也无 Peter 对 v4 的整体评审。

## 技术方案

- **v3 的 20 补丁骨架**：正 lag 衰减、把 slice 纳入选 CPU（EEVDF `min_slice` 缓存与比较）、为 fair 类新增 `push_task` 回调（`fair_push_tasks()`、`tick_push_task()`、`fair_push_task()`、force push 机制）、`select_idle_sibling()` 支持非 wakeup 场景、feec()/EAS 按 cost 与 slice 选择 CPU、短 slice 任务唤醒未选中后的补救迁移；评审已确定 push 走 hot path（按任务即时响应，不放 load balance）、用 `sched_class_above()` 语义、对 push 列表设遍历上界。
- **patch 01/20 `sched/fair: Always clear se->exec_start when migrated`**（来自 11-20-011 的单补丁）：把 `if (flags & ENQUEUE_MIGRATED) se->exec_start = 0;` 从 `enqueue_entity()` 上移到 `enqueue_task_fair()` 入口（`task_is_throttled(p) && enqueue_throttled_task(p)` 判断之前），使迁移到 throttled cfs_rq 的任务也清 `exec_start`；Kayra 的 TA/TB 同 cgroup 双 throttled、TA pin 到 CPU1 场景让 `task_hot()` 读到旧 `exec_start`。今天 Vincent 补 `Fixes: e1fad12dcb66 ("sched/fair: Switch to task based throttle model")`；Kayra 的验证方法（TB 改 RT 类让 TA 不被运行、两处 trace）确认基座从 `enqueue_task_fair()` 到 `task_hot()` 结束 `exec_start` 从不被重置，打补丁后被重置。
- **patch 03/20 `sched/eevdf: Reset lag at wakeup when prev CPU has been idle`**：在 dequeue 路径递增 `idle_seq` 并在 wakeup 时若 prev CPU 的 `idle_seq` 变化则清 lag；12-12 Tim 指出两处边界（仅 fair dequeue 路径递增、RT/DL 占用时 CPU 变 idle 不更新 `idle_seq`；v4 不再跳过 `DEQUEUE_SAVE` 导致 `sched_setattr()`/nice 误改 `idle_seq`）。今天 K Prateek 追问 `tg_unthrottle_up()` 入队是否也保留 lag（节流使 cfs_rq 空闲后每次唤醒重置 lag 会总偏向短 deadline 任务，长 deadline 任务可能永不运行）；Vincent 认可（"Fair enough"），并讨论递增条件：用 `cfs_rq->h_nr_queued` 时若 DL/RT 任务仍运行而 fair 任务迁移会递增 `idle_seq`；考虑把递增放到 idle 类进入 idle 处，但 forced idle 下仍有任务 pending 也可能递增 `cfs_rq->idle_seq`。
- **patch 07/20 `sched/eevdf: Add min slice check when selecting CPU`**：按 slice 长度选择更合适的 CPU。今天 Vincent 回应 Hillf 的依据：**短 slice 的任务可以取消当前任务的 slice protection 并抢占它，而同长或更长 slice 的任务会等到 slice protection 结束**，因此优先选择 slice 更长的 CPU 以保护当前任务 slice。
- **patch 11/20 `sched/fair: Add push task mechanism for fair`** 与 **patch 15/20 `sched/fair: Add force push task mechanism for fair`**：新增 `fair_push_tasks()`/`fair_push_task()` 与 `tick_push_task()`/force push；lkp 的 W=1 线程安全分析指出 patch 11 在 `fair_push_tasks()` 中先 `task_rq_lock(next_task, &rf)` 后又对 `cur_rq` 调 `task_rq_unlock(cur_rq, next_task, &rf)` 造成锁不匹配与函数结尾仍持锁；patch 15 中 `task_tick_fair()` 调 `tick_push_task(curr, rq, rf)` 后继续调用 `fair_push_task(rq, p)` 缺少独占 `rq_lockp(rq)` 注解。
- **patch 12/20 `sched/fair: Optimize push task mechanism for fair`**：zhidao su 指出选好目标 CPU 到提交之间 `cpu_active` 可被 hotplug 清除，`set_task_cpu()` 只 warn `!cpu_online`，导致任务在已被 drain/`balance_push` 的 rq 上激活；建议提交前 `if (unlikely(!cpu_active(new_cpu))) goto no_push;`（或改用 `is_cpu_allowed()`）。今天 Vincent 回「Good catch」。

## 版本演进与当前进展

*current_version: v4（2026-12-11，`<20261211141119.1442608-1-vincent.guittot@linaro.org>`，20 补丁；cover 不在当日缓存）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`）：20 补丁，经 Kayra/Peter/K Prateek/Li kunyu 多轮评审（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> … <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）；11-20 单独发出 exec_start 补丁 v1（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>）。
- v4（2026-12-11）：重新整理为 20 补丁的 v4 系列，包含 patch 01（exec_start）、03（reset lag）、07（min slice）、11/12/15（push/force push/optimize）等；12-12 收到 6 封 review/CI 回复（Tim/Hillf/lkp/zhidao/Kayra）。
- **2026-12-14（今天）**：v4 线程新增 8 封邮件——Kayra 实测 patch 01 并给 `Tested-by`；Vincent 依次回应：给 patch 01 补 `Fixes: e1fad12dcb66`、谢测试，对 K Prateek 的 `tg_unthrottle_up()` lag 问题回「Fair enough」并说明 `idle_seq` 递增位置的权衡，向 Hillf 解释 patch 07 的 slice protection 依据，对 zhidao 的 patch 12 `cpu_active` 指出回「Good catch」。无 v5，lkp warnings 尚未见修复版本。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（作者，sched/fair 维护者）**：今天逐条回应——① patch 01 接受 `Fixes:` 并定稿为 `e1fad12dcb66 ("sched/fair: Switch to task based throttle model")`；② patch 03 对 K Prateek 的 `tg_unthrottle_up()` lag 问题认可「Fair enough」，并披露实现取舍：曾在 `rq->nr_running` 与 `cfs_rq->h_nr_queued` 间摇摆；用 h_nr_queued 会在 DL/RT 仍在运行而 fair 任务迁移时递增 `idle_seq`；考虑把递增移到 idle 类进入 idle 时，但 forced idle 且有任务 pending 时仍可能递增；③ patch 07 解释设计依据为「短 slice 任务可取消当前任务的 slice protection 并抢占，同长/更长 slice 任务等到 slice protection 结束」；④ patch 12 认可 zhidao 的 `cpu_active` 竞态（"Good catch"）。
- **Kayra Cizmeci（社区 reviewer/测试者）**：退烧后完成 patch 01 的针对性实测——把 TB 改为 RT 类使 TA 不运行、`exec_start` 保持不动，在 `task_hot()` 结尾与 `enqueue_task_fair()` 提前返回处加 trace；基座中从 `enqueue_task_fair()` 到 `task_hot()` 结束 `exec_start` 从未被重置/覆盖，打补丁后被重置，给出 `Tested-by: Kayra Cizmeci <kayracizmeci@gmail.com>`。
- **K Prateek Nayak（AMD，社区 reviewer）**：对 patch 03 提出新的行为边界：`tg_unthrottle_up()` 入队是否也应保留 lag？否则一次 throttle 使 cfs_rq 空闲后，回来时若每次 wakeup 都重置 lag，会一直偏向原 deadline 更短的任务，长 deadline 任务在 cfs_rq 被节流前根本轮不到运行。
- **Hillf Danton（社区 reviewer）**：此前质疑 patch 07「为何优先 slice 更长的 CPU」，今天由 Vincent 给出 slice protection 的明确解释（尚无 Hillf 后续反馈）。
- **zhidao su（Xiaomi）**：此前指出 patch 12 `cpu_active` TOCTOU，今天获作者认可「Good catch」；是否加 `cpu_active(new_cpu)` 检查或改用 `is_cpu_allowed()` 待 v5 落地。
- **Tim Chen（Intel）**：12-12 对 patch 03 的两问（RT/DL 时进入 idle 不更新 `idle_seq`、`DEQUEUE_SAVE` 误清 lag）今天 Vincent 的回复部分覆盖（考虑在 idle 类进入 idle 处递增），尚未见到完整处理方案。
- **kernel test robot（lkp，CI）**：12-12 报的 patch 11/15 W=1 thread-safety-analysis 5 条 warning 今日无新进展，仍待修复。
- 无 NAK；未决焦点：① patch 03 `idle_seq` 最终递增位置（FAIR dequeue / idle 类进入 idle）、`tg_unthrottle_up()` 是否保留 lag、`DEQUEUE_SAVE` 处理；② lkp 的 5 条 W=1 warning；③ patch 12 `cpu_active` 检查落地；④ 缺 Peter Zijlstra 对 v4 整体 review。

## 合入评估

*likelihood=medium*。系列方向是 Vincent Guittot（sched/fair 维护者）主推的短 slice 延迟改进，v4 在 12-12 收到多位 reviewer 意见后，今天作者已逐条回应关键质疑：patch 01 补上 `Fixes:` 并获独立实测 `Tested-by`，patch 07 的设计依据给出，patch 12 的竞态被认可，patch 03 的 `tg_unthrottle_up()` 新边界被接受；但 patch 03 的 `idle_seq` 递增位置仍未定稿，lkp 的 5 条 W=1 thread-safety-analysis warning 未见修复版本，且仍无 Peter Zijlstra 对 v4 整体评审，系列规模 20 补丁仍较大。*blocking_issues*：① lkp 对 patch 11/15 的 5 条 W=1 warning 需修复；② patch 03 `idle_seq` 递增位置（idle 类进入 idle vs fair dequeue）与 `tg_unthrottle_up()` 保留 lag、`DEQUEUE_SAVE` 语义需定稿并更新 patch；③ patch 12 `cpu_active` 检查需合并进补丁；④ 缺 Peter Zijlstra 对 v4 的整体 review。*next_action*：Vincent 修复 lkp 报告、在 v5 中落实 patch 03/12 的调整并补全 `Fixes:`/`Tested-by` 标签，Peter 对系列方向与规模给出评审。

## 效果评估

今天新增 Kayra 的验证性测试结果（定性、非性能数字）：基座中 `exec_start` 从 `enqueue_task_fair()` 到 `task_hot()` 结束在所有运行中均未被重置或覆盖，打上 patch 01 后 `exec_start` 被正确重置；未给出延迟/吞吐数字。系列此前效果数据（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）：dragonboard rb5 上 4 个短任务同时醒来平均延迟约 1051us→61us；hackbench pipe +15-25%；cyclictest 99.9 分位略回退。今日无新性能数字。

## 我可以参与的点

- **testing**：按 K Prateek 指出的 `tg_unthrottle_up()` 场景构造 cgroup 节流—解除节流的边界测试（长/短 deadline 混合任务），比较保留与重置 lag 时各任务的运行机会，给 patch 03 的 `idle_seq` 方案提供数据。
- **testing**：在含 RT/DL 任务的 rq 上复现 Tim Chen 的边界（最后一个 fair 任务睡眠、RT/DL 离开后 CPU 才进入 idle），并在 `sched_setattr()`/nice 变更唯一任务时验证 `DEQUEUE_SAVE` 是否误改 `idle_seq`。
- **review**：核对 patch 03 若把 `idle_seq` 递增放到 idle 类进入 idle 处，是否覆盖 `play_idle`/sched_ext/forced idle 等路径，以及 forced idle 下任务 pending 时递增是否会导致误清 lag。
- **review**：检查 patch 11/15 的 `task_rq_lock`/`task_rq_unlock` 配对与 `fair_push_task()` 锁注解修复，以及 patch 12 `cpu_active` 检查（或 `is_cpu_allowed()` 重构）的引入方式。
- **discussion**：在列表建议按主题拆分 20 补丁系列（exec_start/min-slice/push/EAS 拆分）以降低评审难度。

## 参考链接

- Kayra Cizmeci 的 Tested-by（今天）: https://lore.kernel.org/all/ax66W5CFWDkNcVSA@scheduler.schedules/
- Vincent 补 Fixes: e1fad12dcb66（今天）: https://lore.kernel.org/all/CAKfTPtAMswVyGjtJKSLUyNeDQgdpFYqKE1rmTY0bcev9X1v2mw@mail.gmail.com/
- Vincent 谢测试（今天）: https://lore.kernel.org/all/CAKfTPtACNNpmqH0fyJ-rC7Hqk1QqqhDOUWNRdWfX5e3-b=TfSg@mail.gmail.com/
- K Prateek Nayak 对 patch 03 的 tg_unthrottle_up 追问（今天）: https://lore.kernel.org/all/77d48803-c571-40b9-a3b1-b6ba89356400@amd.com/
- Vincent 关于 idle_seq 条件的说明（今天）: https://lore.kernel.org/all/CAKfTPtCJmLBqS+BJ06i760GGSCXdQRb8oMUQ=RBEENZe-7qRhw@mail.gmail.com/
- Vincent 对 K Prateek 的回复（今天）: https://lore.kernel.org/all/CAKfTPtDYqfrrphVxGtvbwGkhXMOxPZjxRTuLGtrYEiHOf6B-1A@mail.gmail.com/
- Vincent 解释 patch 07 slice protection（今天）: https://lore.kernel.org/all/CAKfTPtAML8sm9FWhfaisT74yi_XHiVCJKsnAY-SSig+0HF0XvA@mail.gmail.com/
- Vincent 回 zhidao「Good catch」（今天）: https://lore.kernel.org/all/CAKfTPtD3otskBWYMVgQMFTNnQNnXxc=niyAJE6+AznKkvyDEyA@mail.gmail.com/
- v4 patch 01/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-2-vincent.guittot@linaro.org/
- v4 patch 03/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-4-vincent.guittot@linaro.org/
- v4 patch 07/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-8-vincent.guittot@linaro.org/
- v4 patch 12/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-13-vincent.guittot@linaro.org/
- tip-bot commit / stable backport: 未获取到
