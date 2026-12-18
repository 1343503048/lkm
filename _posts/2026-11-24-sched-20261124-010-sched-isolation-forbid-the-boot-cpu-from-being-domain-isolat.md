---
id: sched-20261124-010
date: '2026-11-24'
subject: 'sched/isolation: Forbid the boot CPU from being domain isolated'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261121031329.240177-3-longman@redhat.com>
lore_url: https://lore.kernel.org/all/20261124042802.532633-3-longman@redhat.com/
authors:
- Waiman Long
maintainers_involved:
- Frederic Weisbecker
current_version: v3
patch_series:
- version: v1
  msgid: <20261121031329.240177-3-longman@redhat.com>
  date: '2026-11-21'
  summary: PATCH-next 2/3：从 isolcpus 范围清除 boot CPU 并打印警告，更新文档
  review_outcome: 暂无 review
- version: v2
  msgid: <20261123041209.382726-3-longman@redhat.com>
  date: '2026-11-23'
  summary: 同 v1 方案，进入评审
  review_outcome: Frederic Reviewed-by、Ridong Reviewed-by（建议 Fixes）、Guopeng Acked/Tested；作者拒绝
    stable/Fixes
- version: v3
  msgid: <20261124042802.532633-3-longman@redhat.com>
  date: '2026-11-24'
  summary: 用 boot_cpu 局部变量并加 HK_FLAG_DOMAIN 分支，附文档与全部 Review/Ack 标签重发
  review_outcome: 已获 Frederic/Ridong Reviewed-by、Guopeng Acked/Tested
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues: []
  next_action: 由 Frederic/隔离维护者收取 v3 2/3（连同 1/3）
contribution_opportunities:
- kind: testing
  description: 在 PowerPC 及不同 isolcpus domain/managed_irq 组合参数下验证清除逻辑与警告
- kind: review
  description: 确认仅 HK_FLAG_DOMAIN 时清除、不误伤显式把 CPU0 放入 managed_irq/nohz 隔离列表的配置
generated_at: '2026-11-25T09:00:00+08:00'
source_email_count: 7
related_articles:
- sched-20261121-007
tags:
- topology
- nohz
title: 'sched/isolation: Forbid the boot CPU from being domain isolated'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-007-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261121-007</a>：Waiman Long 发 PATCH-next 2/3，是 [BUG] select_fallback_rq 启动崩溃（isolcpus=domain 隔离 boot CPU）的正式修复：启动参数里若把 boot CPU 放进 isolcpus，就把它从隔离范围清除并打印警告，同时更新 kernel-parameters.txt。该改动属用户可见行为变更，需维护者确认取舍。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-010-sched-isolation-forbid-the-boot-cpu-from-being-domain-isolat.html">sched-20261124-010</a>（今天）：**v2 获三方背书、v3 随即发出**——Frederic Weisbecker 给 `Reviewed-by`；Ridong Chen 给 `Reviewed-by` 并建议加 Fixes 标签（修复启动 BUG），Waiman 明确拒绝走 stable（「The boot time bug reported by Mathieu requires a rather special config that is not common and I doubt it will be used at all in production... I don't intend for this to go to stable... It is also a long standing issue that is hard to pinpoint a Fixes tag.」）；Guopeng Zhang 在 32-vCPU x86-64 VM 上分别以 `CONFIG_CPUSETS=y/n` 验证 CPU0 在组合/拆分 domain、managed_irq 参数下的处理，确认 `CONFIG_CPUSETS=n` + `isolcpus=domain,0` 可正常启动、cpuset selftest 通过，给 Acked-by/Tested-by。**v3 2/3 发出**：以 `boot_cpu = smp_processor_id()` 统一处理并在 `HK_FLAG_DOMAIN && cpumask_test_cpu(boot_cpu, non_housekeeping_mask)` 时清零 boot CPU、打印警告，附文档说明与全部 Ack/Review 标签。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-007-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261121-007</a>）`CONFIG_CPUSETS=n` 的内核以 `isolcpus=domain,0` 启动时，boot 时 CPU 0 是唯一 online CPU，unbound kworker 无法在域隔离的 CPU 上运行，`select_fallback_rq()` 触发 BUG() 致 panic（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-020-bug-sched-bug-in-select-fallback-rq-at-boot-with-isolcpus-do.html">sched-20261120-020</a> 的回归定性，`bf5b0c27fad2`）。Sashiko 还报告域隔离 boot CPU 会破坏系统 suspend 并触发 BUG_ON()。多数子系统都不考虑 boot CPU 可被域隔离的情况。当前 housekeeping 规则要求 isolcpus 与 nohz_full 若同时给出须一致；既然 boot CPU 大概率被排除在 nohz_full 之外，也应禁止它在 isolcpus 中出现。v3 提交信息重申：若用户希望 boot CPU 进入 managed_irq/nohz 隔离列表，需使用独立的 isolcpus 参数，而不是在与 domain 合并的同一参数里。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-007-sched-isolation-forbid-the-boot-cpu-from-being-isolated.html">sched-20261121-007</a>）把 boot CPU 从 isolcpus 范围中清除（当命令行指定它时），并打印一条警告；同步更新 kernel-parameters.txt 说明 boot CPU 不能被域隔离。作者明言这是用户可见的行为变更。这是对 [BUG] 线程「拒绝 boot CPU 域隔离 + 打印信息 + 继续启动」方向（Frederic/Mathieu 前日达成一致）的落地。

v3 2/3 的具体实现（kernel/sched/isolation.c +22/-7，Documentation/admin-guide/kernel-parameters.txt +7/-3）：

- `housekeeping_setup()` 用 `int boot_cpu = smp_processor_id();` 统一替换原先 `smp_processor_id()` 的多次调用；
- 在 `first_cpu >= nr_cpu_ids || first_cpu >= setup_max_cpus` 的 fallback 分支同样用 `boot_cpu`；
- 新增分支：`else if ((flags & HK_FLAG_DOMAIN) && cpumask_test_cpu(boot_cpu, non_housekeeping_mask))` → `pr_warn("Housekeeping: Boot CPU must not be domain isolated, clearing %d from isolcpus range\n", boot_cpu);` 并把 boot CPU 加入 `housekeeping_staging`、从 `non_housekeeping_mask` 清除；注释说明同一 isolcpus 参数同时覆盖 domain 与 managed_irq/nohz 时 boot CPU 也会被移出后者，需拆分参数才能让 boot CPU 进 managed_irq/nohz 隔离；
- kernel-parameters.txt 的 isolcpus 段新增说明：`<cpu number>` 从 0 开始，但 boot CPU (cpu 0) 不能被域隔离，否则可能给部分内核子系统带来问题。

## 版本演进与当前进展

*current_version: v3（2026-11-24，`<20261124042802.532633-3-longman@redhat.com>`，PATCH-next 2/3）*。

- v1（2026-11-21，`<20261121031329.240177-3-longman@redhat.com>`）：首版，当日无 review。
- v2（2026-11-23，`<20261123041209.382726-3-longman@redhat.com>`）：今日收到 Frederic `Reviewed-by`、Ridong `Reviewed-by`、Guopeng Acked-by/Tested-by，以及 Ridong 关于 Fixes 的建议与 Waiman 的回应。
- v3（今天）：带齐 Reviewed/Acked/Tested 标签重发，实现上与 v2 一致，补齐 `boot_cpu` 局部变量与注释。

## Maintainer 意见与讨论焦点

- **Frederic Weisbecker（NO_HZ/隔离方向维护者）**：给 `Reviewed-by: Frederic Weisbecker`。
- **Ridong Chen（reviewer）**：认为「This fixes a boot-time BUG(), so it seems worth a Fixes?」，给 `Reviewed-by: Ridong Chen`。
- **Waiman Long（作者）**：拒绝 stable 与 Fixes 标签——该启动 bug 需很特殊的配置、不太可能在量产中用；本改动还带轻微用户可见行为变化；属长期存在问题、难以定位 Fixes 提交（「So I don't intend for this to go to stable」）。
- **Guopeng Zhang**：32-vCPU x86-64 VM、`CONFIG_CPUSETS=y/n` 构建并启动测试，验证组合与拆分 domain/managed_irq 参数下 CPU 0 的处理、`CONFIG_CPUSETS=n` + `isolcpus=domain,0` 成功启动，`CONFIG_CPUSETS=y` 下 cpuset selftest 通过；给 `Acked-by`/`Tested-by`。
- 无 NAK；分歧仅在是否加 Fixes/走 stable（作者已明确理由）。

## 合入评估

*likelihood=high*。方向此前已由 Frederic/Mathieu 一致确认，现获得 Frederic、Ridong 的 Reviewed-by 与 Guopeng 的 Acked-by/Tested-by，实现清晰、文档同步；唯一取舍（放弃 `isolcpus=domain,0` 配置、不走 stable）作者已说明。*blocking_issues*：无实质阻塞；维护者需接受「不加 Fixes/不进 stable」的决定。*next_action*：由 Frederic/隔离维护者经相应树收取 v3 2/3（与 1/3 同系列）。

## 效果评估

无性能数据。Guopeng 的测试验证：含/不含 `CONFIG_CPUSETS` 的 32-vCPU x86-64 VM 上，`isolcpus=domain,0` 启动不再 panic、CPU 0 被正确清出隔离范围并打印警告，cpuset selftest 通过。正确性收益是关闭启动期 BUG()/panic 与 suspend 的 BUG_ON() 风险。

## 我可以参与的点

- **testing**：在 PowerPC（`CONFIG_PM_SLEEP_SMP_NONZERO_CPU` 相关）以及不同 `isolcpus=domain` 与 managed_irq/nohz 组合参数下验证清除逻辑与警告输出。
- **review**：确认只有 `HK_FLAG_DOMAIN` 且 boot CPU 落在 `non_housekeeping_mask` 时才清除（不误伤仅 managed_irq/nohz 隔离列表里显式包含 CPU0 的配置）。

## 参考链接

- v3 2/3: https://lore.kernel.org/all/20261124042802.532633-3-longman@redhat.com/
- v2 2/3: https://lore.kernel.org/all/20261123041209.382726-3-longman@redhat.com/
- v1 2/3: https://lore.kernel.org/all/20261121031329.240177-3-longman@redhat.com/
- Frederic Reviewed-by: https://lore.kernel.org/all/awSxeYqAB3FfMdDq@pavilion.home/
- Guopeng 测试/Ack: https://lore.kernel.org/all/ed325697-76b3-4859-906c-8755532bb54c@linux.dev/
- Ridong Reviewed-by: https://lore.kernel.org/all/7dbec7f4-35d0-4351-a61d-ab0a649c41d6@linux.dev/
- 作者说明不走 stable: https://lore.kernel.org/all/790b34ba-17da-47c8-8416-ad0b7d721415@redhat.com/
