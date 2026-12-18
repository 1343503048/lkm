# [REGRESSION] sched: 333238da9a19 makes 1-CPU TCP loopback ping-pong ~25% slower (lost wakeup preemption)

## TL;DR

Jiri Vozar（Red Hat 内核性能 QE）报告 commit 333238da9a19（"sched: Update time before requeueing delayed entities"）使共享同一 CPU 的两个任务间 TCP loopback ping-pong 慢约 20-25%（Fedora ELN 7.2-rc6→7.3-rc5，以及 RHEL 6.12 的同一 commit 回退），根因是 wakeup 后 waker 不再被抢占（每轮往返从 1 次唤醒变 2 次）。Vincent Guittot 回复「Yes, This is the correct behavior and this is something we discussed there as well」（指向既有讨论线程），报告者核对自己的 trace 与 Tianchen 的分析一致后 `#regzbot resolve: intended behavior per maintainer`，将其定性为**预期行为变化**而非待修回归。无补丁、无后续动作。

## 背景与问题

commit 333238da9a19 把 `update_curr()` 提到 `enqueue_task_fair()` 的 `ENQUEUE_DELAYED` 分支之前（在 7.3 里位于 68e37487810a "sched/fair: Fix flat hierarchy" 之后），使 delayed 实体 requeue 时也用当前 V 计算 lag。作者认为该 commit 本身没错（它正确计算了 requeued 实体的 lag），但观察到显著的性能回归，并询问这是已知 trade-off 还是 requeue 放置行为需要调整。

**复现环境（报告者给出）**：

- 机器：2 x Intel Xeon 6740P，nosmt（96 CPUs），2 NUMA 节点；启动参数 `isolcpus=nohz_full=rcu_nocbs=72,78,84,90`。
- 基准：libmicro "pipe" TCP 模式，两进程（`-x tcp -m mp`）或两线程（`-m mt`），1 字节消息：`nice -n 19 numactl -m<node> -C 72,78,84,90 bench pipe -s 1 -x tcp -m mp`。孤立 CPU 不做负载均衡，两个任务落到同一 CPU 72；普通启动时两任务被分到两个 CPU，则无差异。
- sched 特性：默认（DELAY_DEQUEUE、DELAY_ZERO、PLACE_LAG、RUN_TO_PARITY、PREEMPT_SHORT、NO_NEXT_BUDDY），`base_slice 2.8ms`。
- 抢占模型：内核默认，7.3 为 lazy，RHEL 6.12 为 voluntary。

**机制（报告者的解读，与 Vincent 指向的既有分析一致）**，对两个等权任务 A（运行中，waker）与 B（wakee）：

- 无该 commit 时：B 刚因阻塞留下小的负 lag 而被 delay-dequeued；A 在 loopback 接收路径唤醒它时，`requeue_delayed_entity()` 用**陈旧的 V** 评估 B 的 lag（A 自被选中以来的 runtime 尚未记账），B 保持负 lag 与旧 vruntime/deadline；随后 `wakeup_preempt_fair()` → `update_curr()` 给 A 记账并把 A 推到 B 之后，A 不再 eligible，`pick_eevdf()` 选 B，A 在 `write()` 返回路径被惰性抢占。B 在 A 跑到 `read()` 前就回复，A 从不睡眠——每轮往返只需 1 次唤醒，且该模式自我维持。
- 有该 commit 时：requeue 时 V 是当前的，B 的 lag 被钳到 0 并获得新 deadline（`V + slice`），该 deadline 通常晚于 A 的；即便不晚，A 仍在 `RUN_TO_PARITY` 保护的 slice 内。A 始终 eligible 且受保护，于是继续跑进 `read()` 阻塞，必须由 B 回复时的另一次唤醒拉起——每轮往返 2 次唤醒。在繁忙 CPU 上每次切换多约 +17% 指令、+27% cycles，TCP 每 op 时间 +20-26%。

`regzbot` 标签：`#regzbot introduced: 333238da9a19`。

## 技术方案

无补丁（这是回归报告，不是补丁系列）。报告者提出两个待定问题：（1）若这是「正确计算 requeue lag」的预期后果，1-CPU 同步 ping-pong 场景是否可接受为附带成本；（2）若不是，是否应让「lag 被钳到 0 的 delayed 实体在 requeue 时保留旧 deadline」（而不是拿新 deadline），或对同步唤醒单独处理。

事件收敛过程：Vincent Guittot 以既有讨论线程链接作答复，报告者随后确认自己 trace 与 Tianchen 在该线程中的分析一致（wakee 的 lag 在 requeue 时重置为 0、waker 保持受保护、每轮往返以 voluntary switch 结束），并在报告里标注 `#regzbot resolve: intended behavior per maintainer (correct lag accounting on delayed requeue), see thread`。即最终方案是**接受该行为**，不改代码。

## 版本演进与当前进展

*current_version: 无（回归报告，非补丁系列；关联 commit 333238da9a19）*。

- 2026-12-04 07:25 Jiri Vozar 发出回归报告（含完整环境、数据与机制分析），标注 `#regzbot introduced: 333238da9a19`。
- 2026-12-04 17:15 Vincent Guittot 回复：「Yes, This is the correct behavior and this is something we discussed there as well:」并给出既有线程链接（`CAKfTPtCJVBpZNm7bVUSQZ01Q-iStNZvdz6BiNw1NN9+7y0+=mA@mail.gmail.com`）。
- 2026-12-04 23:12 Jiri Vozar 回复：感谢并致歉漏看该线程；确认 trace 与 Tianchen 的分析一致（lag 重置为 0、waker 受保护、每轮往返以 voluntary switch 结束）；决定把 TCP loopback 数字当作预期变化；`#regzbot resolve: intended behavior per maintainer (correct lag accounting on delayed requeue), see thread`。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：一句话定性——「Yes, This is the correct behavior and this is something we discussed there as well」，即 commit 333238da9a19 在 delayed requeue 时用当前 V 计算 lag 是正确的，1-CPU 同步 ping-pong 的退化属于该正确行为的预期结果，且社区此前已讨论过（指向既有线程，其中含 Tianchen 的分析）。未提出代码修改，也未要求报告者进一步排查。
- **Jiri Vozar（报告者）**：接受维护者结论，并把 regzbot 事项以「intended behavior」关闭；同时保留了「unix-socket 场景为何反应不同尚未搞清」的观察（7.2→7.3 unix 2-proc 有约 -33% 的改善，大部分来自其它改动）。
- **Tianchen**：其既有分析被 Vincent 与报告者引用（分析内容来自邮件转述：wakee 的 lag 在 requeue 时被重置为 0、waker 保持受保护），本日缓存未见其本人发帖。
- 无 NAK，无未决争议；唯一的开放问题是报告者提出的「是否需要让钳到 0 的 delayed 实体保留旧 deadline」——已被维护者结论否定（现行为即预期行为）。

## 合入评估

*likelihood=rejected*。维护者明确表示当前行为正确（`status=stalled`，无补丁在推进；本事项以 regzbot 的「intended behavior」关闭）。*blocking_issues*：无（不是待修回归）；若社区未来改变主意，需先推翻「requeue 时用当前 V 计算 lag」这一既有设计结论，报告者提的两个替代方向（保留旧 deadline / 同步唤醒特判）目前均无跟进。*next_action*：无需动作；关注点转为有真实用户报告 1-CPU 同步唤醒负载的性能退化时，是否重新评估 `RUN_TO_PARITY` 保护与 delayed requeue 的交互。

## 效果评估

报告者给出的实测数据（usecs/op，同机 3 次运行中位数，越低越好；nice 0 时同一批数据为 5794 vs 4514，即 rebuilt 7.3-rc5 未改 vs 回退 commit；"reverted" 指仅回退 333238da9a19、同工具链）：

| 内核 | tcp 2-proc | tcp 2-thr | tcp 1-task | unix 2-proc |
|---|---|---|---|---|
| 7.2-rc6 (Fedora ELN) | 4673 | 4504 | 2086 | 4570 |
| 7.3-rc5 (Fedora ELN) | 5838 | 5693 | 2104 | 3058 |
| 7.3-rc5 rebuilt, unmodified | 5723 | 5572 | 2073 | 3053 |
| 7.3-rc5 rebuilt, commit reverted | 4527 | 4379 | 2064 | 3382 |
| RHEL 6.12 without the backport | 4978 | 4782 | 2393 | 3321 |
| RHEL 6.12 with the backport | 6075 | 5744 | 2393 | 3241 |
| RHEL 6.12 rebuilt, unmodified | 6057 | 5693 | 2403 | 3281 |
| RHEL 6.12 rebuilt, commit reverted | 4880 | 4732 | 2404 | 3255 |

- TCP 2-proc / 2-thr：ELN **+25% / +26%**，RHEL **+22% / +20%**。
- CPU 交接方式（CPU 72 上 2 秒 ping-pong 的 `sched_switch` 计数，R=运行中被抢占，S=在 read() 阻塞）：6.12 无回退 96,407 / 97,169 → 有回退 **7** / 184,512；7.3-rc5 回退后 151,404 / 154,088 → 未回退 **853** / 252,166。
- 唤醒决策（nice 19，整轮 2-proc 的 bpftrace 统计）：wakee 为 sched_delayed 3.2% → 72%；wakeup 置 `NEED_RESCHED_LAZY` 0.5% → 98.6%；delayed wakee 被重新放置（lag→0）99.9% → 0.2%。
- nice 0 全量统计（3,424,085 vs 2,579,611 次 wakeup）：被抢占（A 超过 B）17,229 vs 2,523,946；未被抢占 3,406,741 vs 55,622——两内核均严格遵循「A 超过 B 才抢占」。
- unix-socket ping-pong 不受该 commit 拖累：7.3 上约快 10%（3382 → 3053），RHEL 6.12 中性；原因未查清（报告者注）。

## 我可以参与的点

- **testing**：在其它架构（arm64、不同 core 数）与其它 1-CPU 同步唤醒负载（如 netperf TCP_RR、unix domain ping-pong、futex 互唤）上测量 333238da9a19 前后的差异，确认「预期行为」是否只在特定 `RUN_TO_PARITY` slice 与 `DELAY_DEQUEUE` 组合下出现大幅退化；这能为将来是否重新评估「lag 钳到 0 时保留旧 deadline」提供数据。
- **discussion**：向报告者索取或复现 unix-socket 场景的差异（+10% vs TCP -25%），分析为何 unix 路径不受该延迟 requeue 影响（例如阻塞路径/唤醒路径差异）。
- **new_patch**：若在某类常见负载上确认退化不可接受，可基于报告者的建议（对钳到 0 的 delayed 实体保留旧 deadline）起草 RFC 并附跨负载的 A/B 数据。

## 参考链接

- 回归报告（原始）: https://lore.kernel.org/all/CAMgFczAf+kRMSxM3BLzFMquuhGhqxRbjWDP9DKiuNQaJrt0T2g@mail.gmail.com/
- Vincent Guittot 回复（正确行为 + 既有线程）: https://lore.kernel.org/all/CAKfTPtB+n6vuozMZYV+fBTgFDvP4z0K0o99GfKvzWoyj+jbZYQ@mail.gmail.com/
- Vincent 引用的既有讨论线程: https://lore.kernel.org/all/CAKfTPtCJVBpZNm7bVUSQZ01Q-iStNZvdz6BiNw1NN9+7y0+=mA@mail.gmail.com/
- Jiri Vozar 收尾（regzbot resolve）: https://lore.kernel.org/all/CAMgFczBOz-no8ErNVh9KHyFiXzmqwSFK_37dXAvkAE72xUpPtg@mail.gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261204-010
date: '2026-12-04'
subject: "[REGRESSION] sched: 333238da9a19 makes 1-CPU TCP loopback ping-pong ~25% slower (lost wakeup preemption)"
subsystem: sched
type: regression
status: stalled
severity: high
thread_root_msgid: "<CAMgFczAf+kRMSxM3BLzFMquuhGhqxRbjWDP9DKiuNQaJrt0T2g@mail.gmail.com>"
lore_url: "https://lore.kernel.org/all/CAMgFczAf+kRMSxM3BLzFMquuhGhqxRbjWDP9DKiuNQaJrt0T2g@mail.gmail.com/"
authors: [Jiri Vozar]
maintainers_involved: [Vincent Guittot]
current_version: v1
patch_series:
  - version: v1
    msgid: "<CAMgFczAf+kRMSxM3BLzFMquuhGhqxRbjWDP9DKiuNQaJrt0T2g@mail.gmail.com>"
    date: '2026-12-04'
    summary: "回归报告（无补丁）：333238da9a19 使 1-CPU TCP loopback ping-pong 慢 20-25%，waker 不再被 wakeup 抢占"
    review_outcome: "Vincent Guittot 定性为正确/预期行为并指向既有讨论；报告者以 intended behavior 关闭 regzbot"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues: []
  next_action: "无需动作；若出现真实用户报告的 1-CPU 同步唤醒退化再重新评估 RUN_TO_PARITY 与 delayed requeue 的交互"
contribution_opportunities:
  - kind: testing
    description: "在 arm64 与其它 1-CPU 同步唤醒负载（netperf TCP_RR、unix ping-pong、futex 互唤）上测 333238da9a19 前后差异"
  - kind: discussion
    description: "分析 unix-socket 场景为何快 ~10% 而 TCP 慢 ~25%（唤醒/阻塞路径差异）"
  - kind: new_patch
    description: "若退化不可接受，按「lag 钳到 0 时保留旧 deadline」起草 RFC 并附跨负载 A/B 数据"
generated_at: "2026-12-04T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [eevdf, regression, cfs]
---
