---
id: sched-20261123-022
date: '2026-11-23'
subject: 'sched/fair: Don''t let task_tick_cache() IPI dyntick CPUs'
subsystem: sched
type: fix
status: under_review
severity: low
thread_root_msgid: <20261119203825.2732984-1-vschneid@redhat.com>
lore_url: https://lore.kernel.org/all/20261119203825.2732984-1-vschneid@redhat.com/
authors:
- Valentin Schneider
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20261119203825.2732984-1-vschneid@redhat.com>
  date: '2026-11-19'
  summary: task_tick_cache() 识别远程 tick 并 bail，避免 IPI 打断 dyntick CPU
  review_outcome: Peter 质疑信号与 NUMA 路径；11-23 Valentin 接受完整 CPU 隔离前提
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 实现未按 Peter 建议改版（信号与 task_tick_numa 路径）
  - 无正式 Ack/Reviewed-by
  - 无明确新版本
  next_action: Valentin 发 v2（明确完整隔离前提并覆盖 NUMA 路径/正确信号），等 Peter ack
contribution_opportunities:
- kind: review
  description: 判断 NOHZ_FULL+tick 已关信号与远程 tick 的等价性及对 task_tick_numa 的适用性
- kind: testing
  description: isolcpus/NOHZ_FULL 环境复现 ipi_send_cpu 并验证改版效果及非完整隔离场景行为
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-005
tags:
- cfs
- nohz
- idle
title: 'sched/fair: Don''t let task_tick_cache() IPI dyntick CPUs'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-005-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261120-005</a>：Valentin Schneider 发单补丁：在 NOHZ_FULL / isolcpus 场景下，housekeeping CPU 周期性地替 dyntick CPU 跑 `sched_tick_remote()`，从而触发 `task_tick_cache()` 的 `task_work_add()` 把纯用户态任务 IPI 踢出 userspace。补丁让 `task_tick_cache()` 识别「远程 tick」并直接 bail。Peter Zijlstra 连续追问「那 `task_tick_numa()` 怎么就不一样？」，Valentin 回应信号应是「任务在 NOHZ_FULL CPU 且 tick 已关」。方向仍在收敛。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-022-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261123-022</a>（今天）：**Valentin 接受「完整 CPU 隔离」前提**——回帖「I think I can live with that. It means we mandate complete CPU isolation for NOHZ_FULL to work, but then again that's what you should do in a sane setup.」。这回应了 Peter 此前「若 root domain 里多于 1 个 CPU 就会有 balancing，deal with it」的立场：作者认可要 NOHZ_FULL 生效就要求完整 CPU 隔离；无新版本，仍 v1，无维护者明确 ack/收取。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-005-sched-fair-don-t-let-task-tick-cache-ipi-dyntick-cpus.html">sched-20261120-005</a>）作者在测试 CPU isolation / NOHZ_FULL 时抓到 `ipi_send_cpu` 调用链：`task_tick_fair → task_work_add → kick_process` 由 `sched_tick_remote`（housekeeping CPU 替隔离 CPU 执行的周期性远程 tick）触发。此时隔离 CPU 上跑的单个纯 userspace SCHED_OTHER 任务被 `task_cache_work()` 踢出 userspace，破坏了 dyntick 隔离的初衷——本应充分利用 dynticks 的任务被反复打断。Peter 的反问是为何只挡 `task_tick_cache()` 而不挡同样由远程 tick 触发的 `task_tick_numa()`，并给出替代 diff（`task_tick_numa` 加 `sched_numa_balancing` 早退、`!rq->rd` 早退、调整 `task_tick_fair` 调用顺序）；他明确「If you have a root domain with more than 1 CPU in it, you get balancing, deal with it.」

## 技术方案

（承接）在 `task_tick_cache()` 里加一个判断：若 `cpu_of(rq) != smp_processor_id()`（即本次 tick 是远程执行），直接 `return`，不再给 dyntick CPU 上的任务排 `task_work()` IPI。作者主张的信号是「任务是否在 NOHZ_FULL CPU 且 tick 已关」，若如此则什么也不做，让 LLC/RD 内其它 CPU 去均衡；若全 dyntick 则本就无事可做。

今日无新代码/新版本。Valentin 的表态等于接受 Peter 的要求所隐含的约束：要 NOHZ_FULL 生效，用户需要做完整 CPU 隔离（把 root domain 里其它 CPU 也隔离开），否则存在 root domain balancing 时不能指望跳过相关路径。

## 版本演进与当前进展

*current_version: v1（2026-11-19 发出、11-20 收件，`<20261119203825.2732984-1-vschneid@redhat.com>`，单补丁）*。今日（11-23）仅为 Valentin 对 Peter 立场的接受/表态，无新版本、无新 diff。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：此前两条评论——「how is `task_tick_numa()` different here?」与「I'm not sure `sched_tick_remote()` is the right condition here」，并给出替代 diff；后一条「If you have a root domain with more than 1 CPU in it, you get balancing, deal with it.」表明不接受简单按「远程 tick」一刀切。
- **Valentin Schneider（作者）**：今日回应「I think I can live with that. It means we mandate complete CPU isolation for NOHZ_FULL to work, but then again that's what you should do in a sane setup.」——接受将「完整 CPU 隔离」作为 NOHZ_FULL 生效前提，间接认可 Peter 对 root domain 有 >1 CPU 就会 balancing 的约束。
- 无 NAK；分歧表面上收敛为「接受前提」，但仍未见 Valentin 按 Peter 建议改版（覆盖 `task_tick_numa()` / 使用「NOHZ_FULL + tick 已关」信号），也未见 Peter 对 v1 或该表态给出正式 Ack。

## 合入评估

*likelihood=medium*。作者已接受维护者关于「完整 CPU 隔离」的前提，方向分歧缩小；但实现仍未按 Peter 建议修改（`sched_tick_remote()` 判定 vs 「NOHZ_FULL + tick 已关」信号，及是否需一并处理 `task_tick_numa()`），且无明确 Ack/新版本。*blocking_issues*：① 仍需作者给出改版或维护者明确接受 v1；② `task_tick_numa()` 是否一并处理未决；③ 无正式 Reviewed-by/Acked-by。*next_action*：Valentin 发 v2（按 Peter 建议的信号并覆盖 NUMA 路径，或在 commit message/回复中明确依赖完整隔离前提），等 Peter ack 后收取。

## 效果评估

作者此前给出复现栈（`ipi_send_cpu` 由 `task_work_add` 触发），未给出量化「被打断次数/开销」数据；Peter 未要求基准。今日无新数据。属开销/隔离正确性问题，无性能数字。

## 我可以参与的点

- **review**：判断「任务在 NOHZ_FULL CPU 且 tick 已关」这一信号在 `sched_tick_remote` 语义下是否等价于 `cpu_of(rq) != smp_processor_id()`，及对 `task_tick_numa()` 的适用性。
- **testing**：在 isolcpus/NOHZ_FULL 环境复现 `ipi_send_cpu` 调用链，验证改版后 dyntick CPU 不再被 IPI 打断；并测试未做完整 CPU 隔离（root domain >1 CPU）时的行为与预期文档/警告。

## 参考链接

- lore thread（patch）: https://lore.kernel.org/all/20261119203825.2732984-1-vschneid@redhat.com/
- Valentin 今日回应: https://lore.kernel.org/all/xhsmhse0rohlg.mognet@vschneid-thinkpadt14sgen2i.remote.csb/
