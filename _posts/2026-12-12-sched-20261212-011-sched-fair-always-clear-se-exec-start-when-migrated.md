---
id: sched-20261212-011
date: '2026-12-12'
subject: 'sched/fair: Always clear se->exec_start when migrated'
subsystem: sched
type: feature
status: under_review
severity: medium
thread_root_msgid: <20261211141119.1442608-1-vincent.guittot@linaro.org>
lore_url: https://lore.kernel.org/all/20261211141119.1442608-1-vincent.guittot@linaro.org/
authors:
- Vincent Guittot
maintainers_involved: []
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
  summary: 20 补丁 v4（cover/补丁不在今日缓存）：含 exec_start、reset lag、min slice、push/force push/optimize
    push、EAS 等
  review_outcome: 12-12 Tim Chen 提 idle_seq 两问；Hillf 质疑 slice 判据；lkp 报 patch 11/15
    W=1 锁 warnings；zhidao 指出 patch 12 cpu_active 竞态；Kayra 要求 patch 01 Fixes 并给 R-b
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - lkp patch 11/15 的 W=1 thread-safety-analysis warnings 需修复
  - Tim Chen 对 patch 03 idle_seq 覆盖 RT/DL idle 与非 idle DEQUEUE_SAVE 两问待答复
  - zhidao su 指出 patch 12 cpu_active TOCTOU 需加检查或论证
  - patch 07 min-slice 选 CPU 的设计依据需补充
  - 'patch 01 缺 Fixes: tag'
  - 缺 Peter Zijlstra 对 v4 整体 review
  next_action: Vincent 修 lkp warnings、补 Fixes、回应 Tim/Hillf/zhidao/Kayra 并重发 v5；Peter
    评审 v4 方向与规模
contribution_opportunities:
- kind: testing
  description: 复现/验证 patch 12 cpu_active 窗口（4 vCPU、100us slice、hotplug 循环）并测试含 RT/DL
    任务时 idle_seq 的 Tim 边界场景
- kind: review
  description: 审 patch 03 idle_seq 递增位置（CPU 进入 idle vs fair dequeue）与 DEQUEUE_SAVE
    处理，覆盖 play_idle/sched_ext 路径
- kind: review
  description: 核对 patch 11/15 task_rq_lock 配对与 fair_push_task 锁注解，及 patch 12 cpu_active/is_cpu_allowed
    重构取舍
- kind: discussion
  description: 请 Vincent 补充 patch 07 slice 依据并推动按主题拆分 20 补丁系列以降低评审难度
generated_at: '2026-12-12T23:59:00+08:00'
source_email_count: 6
related_articles:
- sched-20261106-002
- sched-20261107-004
- sched-20261109-002
- sched-20261110-010
- sched-20261111-009
- sched-20261112-015
- sched-20261113-011
- sched-20261120-011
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
- sched-20261212（今天）：**针对 Vincent 的 v4 20 补丁系列（12-11 发出，cover 不在今日缓存）出现 6 封回复**——① **Tim Chen** 对 patch 03/20《Reset lag at wakeup when prev CPU has been idle》提两问：`idle_seq` 的递增只在 fair dequeue 路径，若最后一个 fair 任务睡眠时 rq 上还有 RT/DL 任务，`nr_running` 不为 0，等 RT/DL 离开后 CPU 变 idle 但 `idle_seq` 不变，之前睡眠的 fair 任务会保留 lag（是否应在 CPU 进入 idle 处递增以覆盖所有类？）；且 v3 跳过了 `DEQUEUE_SAVE`，v4 没有，`sched_setattr()`/nice 改变唯一任务会做 dequeue/enqueue 对，`idle_seq` 变化而 CPU 从未 idle，所有 prev CPU 为此 CPU 的睡眠任务会在下次唤醒时失去 lag。② **Hillf Danton** 对 patch 07/20《Add min slice check when selecting CPU》指出：缺失的是「为什么优先选择 slice 更长的 CPU」，在整个 patchset 其余部分没找到答案。③ **kernel test robot** 报 patch 11/20《Add push task mechanism for fair》在 x86_64-kexec、clang 23.1.7、`W=1` 下 3 条 thread-safety-analysis warning（`fair_push_tasks()` 中 `task_rq_unlock(cur_rq, next_task, &rf)` 释放未持有的 `rq_lockp(cur_rq)`，`fair.c:10224` 函数结束仍持有 `_task_rq_lock(next_task, rf)` 锁），并报 patch 15/20《Add force push task mechanism for fair》2 条 warning（`task_tick_fair()` 调 `tick_push_task(curr, rq, rf)` 后 `fair_push_task(rq, p)` 要求独占持有 `rq_lockp(rq)`）。④ **zhidao su（Xiaomi）** 对 patch 12/20《Optimize push task mechanism for fair》指出 `p->pi_lock` 保不住 `cpu_active`：hotplug 可在 `select_task_rq_fair()` 选好 CPU 后清 `cpu_active`，而 `set_task_cpu()` 只对 `!cpu_online` 警告，`__set_task_cpu()` 会提交并在已被 `sched_cpu_deactivate()` drain 并 `balance_push` 的 rq 上激活任务；建议提交前检查 `if (unlikely(!cpu_active(new_cpu))) goto no_push;`（或把 `is_cpu_allowed()` 移入 sched.h），在 tip/master + 该系列上 0 warning，4 vCPU 100 轮 hotplug/100us slice 能走到 `fair_push_task()` 但未命中 warning（代码论证，非 crash 报告）。⑤ **Kayra Cizmeci** 对 patch 01/20《Always clear se->exec_start when migrated》要求加 `Fixes:` tag（称旧版本已提过），并给出场景：TA 限 CPU0/CPU1、TB 在 CPU1，同一 cgroup，两者都被 throttle 后 TA 被 pin 到 CPU1（cgroup 仍 throttled），进入 `enqueue_task_fair()` 快路径离开而未重置 `exec_start`；之后 TA 被 unthrottle/unpin，从 unthrottle 到再次被选中运行之间有窗口，若此时 migrate TA，`task_hot()` 可能读到陈旧错误的 `exec_start` 得出错误结果；Kayra 表示自己发烧未测、凭阅读给出 `Reviewed-by`。本日缓存无 Vincent 回复。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>）短 slice 任务在 EEVDF 下因 slice 短、lag 与调度延迟叠加而排不上队，多任务同时醒来会堆叠同一 idle CPU。Vincent Guittot 的 v3（20 补丁）用「正 lag 衰减 + 选 CPU 考虑 slice + fair 类 push 回调 + feec 按 cost/slice + 修复同时唤醒堆叠」应对；经 Peter/Kayra/K Prateek/Li kunyu 多轮评审在 v3 内收敛了 WRITE_ONCE、min_slice 初值、RT 竞争、push 限界/数据结构、DEQUEUE_CLASS 与 sched_class_above 语义、push 应放 hot path 等问题，10-20 单独发出的 exec_start 修复也被要求补 Fixes 并并入主系列。按 12-11 缓存中的系列编号，v4（20 补丁）把上述修复与新增 push 机制、EEVDF lag/min-slice/EAS 改造合并为一个系列（封面与各补丁正文不在今日缓存，无法逐补丁确认相对 v3 的全部变化）；今日的 6 封回复分别落在 v4 的 patch 01/03/07/11/12/15，问题集中在：① patch 01 的 throttled-migration 路径未清 `exec_start`（Kayra 的场景，原单补丁 11-20 的延续）；② patch 03 的 `idle_seq` 递增条件对 RT/DL 与 DEQUEUE_SAVE 的处理；③ patch 07 的「优先 slice 更长 CPU」依据缺少说明；④ patch 11/12/15 的 push/force-push 实现对线程安全注解与 `cpu_active` 的防护；⑤ kbuild 在 W=1 线程安全分析下报错。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> 至 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>）

- **v3 的 20 补丁骨架**：正 lag 衰减、把 slice 纳入选 CPU（EEVDF `min_slice` 缓存与比较）、为 fair 类新增 `push_task` 回调（`fair_push_tasks()`、`tick_push_task()`、`fair_push_task()`、force push 机制）、`select_idle_sibling()` 支持非 wakeup 场景、feec()/EAS 按 cost 与 slice 选择 CPU、短 slice 任务唤醒未选中后的补救迁移；v3 评审已确定 push 走 hot path（按任务即时响应，不放 load balance）、用 `sched_class_above()` 语义、对 push 列表设遍历上界。
- **patch 01/20 `sched/fair: Always clear se->exec_start when migrated`**（来自 11-20-011 的单补丁）：把 `if (flags & ENQUEUE_MIGRATED) se->exec_start = 0;` 从 `enqueue_entity()` 上移到 `enqueue_task_fair()` 入口（`task_is_throttled(p) && enqueue_throttled_task(p)` 判断之前），使迁移到 throttled cfs_rq 的任务也清 `exec_start`；Kayra 今天给出 TA/TB 同 cgroup 双 throttled、TA pin 到 CPU1 的场景说明该路径会让 `task_hot()` 读到旧 `exec_start`，并要求加 `Fixes:` tag。
- **patch 03/20 `sched/eevdf: Reset lag at wakeup when prev CPU has been idle`**：在 dequeue 路径递增 `idle_seq` 并在 wakeup 时若 prev CPU 的 `idle_seq` 变化则清 lag；今日 Tim Chen 指出两个边界（仅 fair dequeue 路径递增，RT/DL 占用时 CPU 变 idle 不更新 `idle_seq`；v4 不再跳过 `DEQUEUE_SAVE`，`sched_setattr()`/nice 变更会误改 `idle_seq`），建议在 CPU 真正进入 idle 处递增并重新考虑 `DEQUEUE_SAVE`。
- **patch 07/20 `sched/eevdf: Add min slice check when selecting CPU`**：按 slice 长度选择更合适的 CPU；Hillf Danton 要求补充「为什么 slice 更长的 CPU 更优」的依据。
- **patch 11/20 `sched/fair: Add push task mechanism for fair`** 与 **patch 15/20 `sched/fair: Add force push task mechanism for fair`**：新增 `fair_push_tasks()`/`fair_push_task()` 与 `tick_push_task()`/force push。kbuild 的 W=1 线程安全分析指出 patch 11 在 `fair_push_tasks()` 中先 `task_rq_lock(next_task, &rf)` 后又对 `cur_rq` 调 `task_rq_unlock(cur_rq, next_task, &rf)` 造成锁不匹配与函数结尾仍持锁；patch 15 中 `task_tick_fair()` 调 `tick_push_task(curr, rq, rf)` 后继续调用 `fair_push_task(rq, p)` 缺少独占 `rq_lockp(rq)` 注解。
- **patch 12/20 `sched/fair: Optimize push task mechanism for fair`**：zhidao su 指出选好目标 CPU 到提交之间 `cpu_active` 可被 hotplug 清除，`set_task_cpu()` 只 warn `!cpu_online`，导致任务在已被 drain/`balance_push` 的 rq 上激活；建议在提交前 `if (unlikely(!cpu_active(new_cpu))) goto no_push;`（或改用 `is_cpu_allowed()`，但它目前是 core.c 的 static inline，需移到 sched.h 或直接做上述检查）。

## 版本演进与当前进展

*current_version: v4（2026-12-11，`<20261211141119.1442608-1-vincent.guittot@linaro.org>`，20 补丁；原 patch/cover 不在今日缓存）*。

- v3（2026-11-06，`<20261106151947.3991524-1-vincent.guittot@linaro.org>`）：20 补丁，经 Kayra/Peter/K Prateek/Li kunyu 多轮评审（<a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a> … <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-011-sched-fair-add-push-task-mechanism-for-fair.html">sched-20261113-011</a>）；11-20 单独发出 exec_start 补丁 v1（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-011-sched-fair-always-clear-se-exec-start-when-migrated.html">sched-20261120-011</a>）。
- **v4（2026-12-11）**：重新整理为 20 补丁的 v4 系列；本日缓存未见 cover/补丁正文，但包含 patch 01（exec_start）、03（reset lag）、07（min slice）、11/12/15（push/force push/optimize）、13/20（short slice push）等。
- **2026-12-12（今天）**：v4 收到 6 封 review/CI 回复——Tim Chen（patch 03 两问）、Hillf Danton（patch 07 质疑依据）、lkp（patch 11 3 条与 patch 15 2 条 W=1 build warning）、zhidao su（patch 12 `cpu_active` TOCTOU 代码论证）、Kayra Cizmeci（patch 01 要求 `Fixes` 并给带场景的 `Reviewed-by`）；无 Vincent 回复、无 v5。

## Maintainer 意见与讨论焦点

- **Tim Chen（Intel，sched/fair 开发者/长期 reviewer）**：在 patch 03 线程提出两问：① `idle_seq` 只在 fair dequeue 路径递增，若最后一个 fair 任务睡眠时 rq 上还有 RT/DL 任务，`nr_running` 不为 0 此处不会递增，等 RT/DL 任务离开后 CPU 真正进入 idle 时 `idle_seq` 也不会变化，此前睡眠的 fair 任务会保留 lag——是否应在 CPU 进入 idle 的地方递增以覆盖所有调度类？② v3 曾跳过 `DEQUEUE_SAVE`，v4 没有跳过；`sched_setattr()` 或 nice 改唯一任务会触发 dequeue/enqueue 对，`idle_seq` 变化但 CPU 从未 idle，所有 prev CPU 是该 CPU 的睡眠任务会在下次唤醒时丢失 lag。Tim 未给明确 NAK，但指向两个行为边界需作者确认/修改。
- **Hillf Danton（社区 reviewer）**：对 patch 07 只问一句——「What is missing is -- why is a CPU with longer slice is preferred. I failed to find the answer in the rest of the pacthset.」要求补足设计依据（切片更长为何作为选 CPU 判据）。
- **kernel test robot（lkp，CI）**：报告两个 build warning（均为 W=1 thread-safety-analysis，clang 23.1.7，x86_64-kexec config，基于 tip/sched/core 与 peterz-queue/sched/core）：patch 11 的 `fair_push_tasks()` 锁配对问题（`task_rq_lock(next_task)` 后错用 `task_rq_unlock(cur_rq, next_task)`，3 warnings）与 patch 15 的 `tick_push_task()`/`fair_push_task()` 锁注解缺失（2 warnings）；并给出 `Reported-by`/`Closes` 模板指向 lkp 报告。
- **zhidao su（Xiaomi）**：认可 patch 12 思路但指出 `cpu_active` 竞态——`p->pi_lock` 只能稳定 affinity mask，hotplug 仍可在 `select_task_rq_fair()` 之后清 `cpu_active`；`set_task_cpu()` 仅检查 `!cpu_online`；建议加 `cpu_active(new_cpu)` 检查或 `is_cpu_allowed()`；强调这是代码论证而非 crash 报告，构建 0 warnings、100 轮 hotplug 未实际命中 warning。
- **Kayra Cizmeci（社区 reviewer）**：对 patch 01 明确表示需要 `Fixes:` tag（并引用此前旧版本线程「I already told this at the old version」），给出 throttled cgroup 下迁移任务跳过 `exec_start` 清零、后续 `task_hot()` 误判的完整场景；虽然发烧未实测，仍给 `Reviewed-by: Kayra Cizmeci`。
- **Vincent Guittot（作者，sched/fair 维护者）**：本日缓存无回复；需处理 lkp 的 5 条 warning、Tim 的两个 `idle_seq` 边界、zhidao 的 `cpu_active` 检查、Hillf 的依据补充与 Kayra 的 `Fixes:`。
- 无 NAK；未决焦点：① patch 03 `idle_seq` 的递增位置与 `DEQUEUE_SAVE` 语义；② patch 07 min-slice 选 CPU 设计依据；③ patch 11/12/15 push 实现的锁注解与 `cpu_active` 竞态；④ patch 01 是否补 `Fixes:`；⑤ 系列规模大、v4 尚未见 Peter 总体 review。

## 合入评估

*likelihood=medium*。系列方向是 Vincent Guittot（sched/fair 维护者）主推的短 slice 延迟改进，v3 已过 Kayra/Peter/K Prateek/Li kunyu 多轮评审并在 v4 吸收（push 走 hot path、sched_class_above 语义、限界等），执行数据（rb5 1051us→61us、hackbench pipe +15-25%）有说服力；但 v4 仍在 review 阶段，今日收到 2 个 build-warning 报告（5 条线程安全分析 warning）、`idle_seq` 两个行为边界质疑、`cpu_active` 竞态论证与 `Fixes:` 要求，且未见 Peter 对 v4 的整体评估。*blocking_issues*：① lkp patch 11/15 的 W=1 thread-safety warnings 需修复（否则无法进 tip 构建干净）；② Tim Chen 对 patch 03 `idle_seq` 增量覆盖 RT/DL idle 进入与非 idle 的 `DEQUEUE_SAVE` 两问需答复/改代码；③ zhidao 的 patch 12 `cpu_active` 竞态需加检查或论证；④ patch 07 的 min-slice 选 CPU 依据需补充；⑤ patch 01 缺 `Fixes:` tag；⑥ 缺 Peter Zijlstra 对 v4 整体 review。*next_action*：Vincent 修复 lkp 报告、补 `Fixes:`、回应 Tim/Hillf/zhidao/Kayra 的意见并重发 v5；Peter 对系列方向与规模给出评审。

## 效果评估

本日无新增 benchmark；lkp 给出的是构建/静态分析结果（x86_64-kexec、clang 23.1.7、W=1：patch 11 3 warnings、patch 15 2 warnings，均 `-Wthread-safety-analysis`）；zhidao su 给出 0 warnings 与 100 轮 hotplug/100us slice 未触发 warning 的验证（未提供性能数字）。系列此前效果数据（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-002-improving-latency-of-short-slice-tasks.html">sched-20261106-002</a>）：dragonboard rb5 上 4 个短任务同时醒来平均延迟约 1051us→61us；hackbench pipe +15-25%；cyclictest 99.9 分位略回退。今日无新性能/延迟数字。

## 我可以参与的点

- **testing**：按 zhidao su 的 4 vCPU/100us slice/100 轮 hotplug 场景加 `cpu_active` 检查前后复测，尝试构造真实的「选中 CPU 后 `cpu_active` 被清」窗口（如在 `select_task_rq_fair()` 返回后暂停任务或用 fault injection）以从代码论证升级为可复现证据；并在含 RT/DL 任务的 rq 上验证 Tim 的 `idle_seq` 边界。
- **review**：检查 patch 03 `idle_seq` 在 `entity_clear_lag()`/wakeup 与 RT/DL 进出 idle 路径的实现，评估 Tim 建议的「在 CPU 进入 idle 处递增」是否覆盖 `play_idle`/sched_ext/`deactivate` 等路径，以及 `DEQUEUE_SAVE` 跳过是否会导致误清 lag。
- **review**：核对 patch 11/15 的 `task_rq_lock`/`task_rq_unlock` 配对与 `fair_push_task()` 的锁注解（是否应 `lockdep_assert_rq_held(rq)` 或把 `fair_push_tasks()` 调用挪到持锁区），以及 patch 12 `cpu_active` 检查与 `is_cpu_allowed()` 重构的取舍。
- **discussion**：在列表请 Vincent 说明 patch 07「优先 slice 更长 CPU」的设计依据（Hillf 的问题），并协助推动系列按 patch 主题拆分（如 exec_start/min-slice/push/EAS 拆分）以降低 20 补丁评审难度。

## 参考链接

- Tim Chen 对 patch 03 的两问（今天）: https://lore.kernel.org/all/d576a9e3f2885540895860b644f88e9272921e3b.camel@linux.intel.com/
- Hillf Danton 对 patch 07 的质疑（今天）: https://lore.kernel.org/all/20261212062546.591-1-hdanton@sina.com/
- lkp 对 patch 11 的 build warnings（今天）: https://lore.kernel.org/all/20261212064727.32WYNaOO-lkp@intel.com/
- lkp 对 patch 15 的 build warnings（今天）: https://lore.kernel.org/all/20261212095506.AgbhNDEB-lkp@intel.com/
- zhidao su 对 patch 12 的 cpu_active 分析（今天）: https://lore.kernel.org/all/179706986197.2893341.108827878066098104@mi-HP-ProDesk-680-G6-PCI-Microtower-PC/
- Kayra Cizmeci 对 patch 01 的 R-b 与 Fixes 要求（今天）: https://lore.kernel.org/all/ax1iOMho4R5xnBeW@scheduler.schedules/
- v4 patch 01/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-2-vincent.guittot@linaro.org/
- v4 patch 03/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-4-vincent.guittot@linaro.org/
- v4 patch 07/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-8-vincent.guittot@linaro.org/
- v4 patch 11/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-12-vincent.guittot@linaro.org/
- v4 patch 12/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-13-vincent.guittot@linaro.org/
- v4 patch 15/20（被回复）: https://lore.kernel.org/all/20261211141119.1442608-16-vincent.guittot@linaro.org/
- v3 cover: https://lore.kernel.org/all/20261106151947.3991524-1-vincent.guittot@linaro.org/
- tip-bot commit / stable backport: 未获取到
