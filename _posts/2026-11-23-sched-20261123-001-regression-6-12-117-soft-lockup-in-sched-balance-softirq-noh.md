---
id: sched-20261123-001
date: '2026-11-23'
subject: '[REGRESSION] 6.12.117: soft lockup in sched_balance_softirq / _nohz_idle_balance
  on KVM guest without NUMA'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <CAOhmvYXVox0HKyvf4ypMXnojfSbMmiD43meSvVrhTpDqRjzfGg@mail.gmail.com>
lore_url: https://lore.kernel.org/all/CAOhmvYXVox0HKyvf4ypMXnojfSbMmiD43meSvVrhTpDqRjzfGg@mail.gmail.com/
authors:
- Topaz Tatiana
maintainers_involved:
- Vincent Guittot
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - 缺少上一个正常版本与回归范围
  - 缺少触发负载/配置对比
  - 无 stable/mainline 修复线索
  next_action: 报告者确认上一正常版本并补 bisect，社区在可复现配置上分析 NOHZ idle balancing 路径
contribution_opportunities:
- kind: testing
  description: 在无 NUMA 大 vCPU 数 KVM guest 上复现，并对比 6.12.116 / 6.12.117 / upstream 定位回归起点
- kind: discussion
  description: 补充版本差分、负载与配置数据，帮助维护者判断根因
generated_at: '2026-11-24T09:00:00+08:00'
source_email_count: 3
related_articles: []
tags:
- load_balance
- nohz
- regression
title: '[REGRESSION] 6.12.117: soft lockup in sched_balance_softirq / _nohz_idle_balance
  on KVM guest without NUMA'
layout: article
---

## TL;DR

Topaz Tatiana 报告 Debian 6.12.117 内核在无 NUMA、200 vCPU 的 KVM guest 上出现大面积调度器 soft lockup（CPU 99% idle、内存充足、load 很低却触发 watchdog 60-97 秒延迟，栈在 `sched_balance_softirq` / `sched_balance_update_blocked_averages` / `_nohz_idle_balance`）。Vincent Guittot 仅追问“上一个正常版本是哪个”，并列出 6.12.116 附近 3 个 kernel/sched commit 认为与描述无关；尚无根因定位或修复，属于需要补版本对比信息的新回归报告。

## 背景与问题

报告环境（均来自来信正文）：

- 虚拟化：KVM（QEMU Standard PC），无 NUMA 配置（Faking a node），200 vCPUs、4 sockets、1 thread per core。
- 内核：`6.12.117+deb12-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.117-1~deb12u1 (2026-11-14) x86_64`；cmdline 为 `BOOT_IMAGE=/vmlinuz-6.12.117+deb12-amd64 root=/dev/mapper/vg1-lv--root ro ipv6.disable=1 quiet`。
- `watchdog_thresh: 10`；`nohz_full: (null)`（未使用 NOHZ_FULL）。
- 症状：CPUs 99% idle、419 GiB 空闲内存、load average 低，但 watchdog 在 `swapper/N` 和 `kworker/N` 上触发 60-97 秒延迟，soft lockup 栈直接指向调度器：`sched_balance_softirq`、`sched_balance_update_blocked_averages`、`_nohz_idle_balance`。
- 两次 trace 之一：CPU#6 `swapper/6` 卡 50s，RIP 在 `sched_balance_update_blocked_averages+0x62b/0x7b0`，调用链 `_nohz_idle_balance.isra.0+0x31a/0x3c0` → `do_idle` → `cpu_startup_entry` → `start_secondary` → `common_startup_64`；另一处 `_nohz_idle_balance.isra.0+0x31a/0x3c0` 同栈。
- 报告者怀疑是“大 KVM 系统无 NUMA 场景下的 NOHZ idle balancing 回归”，询问 6.12 stable 或 mainline 是否有已知修复。

## 技术方案

本邮件为回归报告，无补丁。报告给出了完整的环境信息、cmdline、watchdog 阈值与 soft lockup 调用栈，但没有给出触发负载、bisect 结果或与上一版本的对照。

已有线索来自 Vincent Guittot 的回复：他先问“What do you mean by previous version?”（到底指 6.11、6.12.116 还是 6.12.115+deb12-amd64），随后列出 6.12.116 一带 kernel/sched 的 3 个 commit 并认为都与描述无关：

- `2bd4d21066ef` cpufreq: schedutil: Serialize sugov_start() against rate limit updates
- `521afd30851c` sched/fair: Reset NUMA fault locality after scan period update
- `48d34dc062eb` sched_ext: Fix exit_task leak on fork failure during enable

## 版本演进与当前进展

*current_version: null（回归报告，无补丁）*。11-23 报告者发出报告（同一内容在缓存中出现两份，msgid 分别为 `<CAOhmvYXVox0HKyvf4ypMXnojfSbMmiD43meSvVrhTpDqRjzfGg@mail.gmail.com>` 与 `<CAOhmvYWzq8MOg2C=kkKU5oXSquxXOjCxQNd=ZS0rEt92HxKZgg@mail.gmail.com>`），Vincent Guittot 当日回复。尚无修复补丁，也未确认从哪个版本开始回退。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched 维护者）**：追问上一个正常内核版本；指出他快速检查 6.12.116 附近 3 个 kernel/sched commit，认为都与症状无关。尚未给出根因判断。
- 报告者（Topaz Tatiana）：怀疑 NOHZ idle balancing 回归，请维护者告知 6.12 stable / mainline 已知修复。
- 分歧/未决：缺少“上一个正常版本”的确切版本号；无法判断是 6.12.117 新引入还是长时间潜伏，亦未验证 Debian 6.12.117 相对 upstream 的差异。

## 合入评估

*likelihood=unknown*。当前没有补丁、没有 bisect、也没有维护者确认根因。*blocking_issues*：缺少上一个正常版本与回归范围；缺少触发负载/配置对比；无 stable/mainline 修复线索。*next_action*：报告者回答 Vincent 的版本问题并补 bisect（例如 6.12.116 vs 6.12.117、Debian 补丁队列），社区在可复现配置上分析 `_nohz_idle_balance()` / `sched_balance_update_blocked_averages()` 在大无 NUMA KVM 上的行为。

## 效果评估

暂无性能 benchmark；症状级数据为：CPU 99% idle、419 GiB 空闲内存、load average 低，仍出现 60-97 秒 watchdog 延迟、单次 soft lockup 卡顿 50s；栈落在 `_nohz_idle_balance` / `sched_balance_update_blocked_averages`。属正确性/稳定性问题，无吞吐提升数据。

## 我可以参与的点

- **testing**：按报告环境（无 NUMA、大 vCPU 数 KVM guest）复现，并在 6.12.116 / 6.12.117 与 upstream 对比，确认回归起点。
- **discussion**：提供版本差分与负载/配置数据，帮助维护者判断是否与 disabled `nohz_full` 下的 NOHZ idle balance 路径或大 CPU 数下的 balance mask 遍历有关。

## 参考链接

- lore thread（报告）: https://lore.kernel.org/all/CAOhmvYXVox0HKyvf4ypMXnojfSbMmiD43meSvVrhTpDqRjzfGg@mail.gmail.com/
- 同内容另一份报告: https://lore.kernel.org/all/CAOhmvYWzq8MOg2C=kkKU5oXSquxXOjCxQNd=ZS0rEt92HxKZgg@mail.gmail.com/
- Vincent Guittot 回复: https://lore.kernel.org/all/CAKfTPtCgYYV0vopSHbWWsW1EJKDAjnuiivoVPxJWagM24RggaQ@mail.gmail.com/
