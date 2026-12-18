---
id: sched-20261125-007
date: '2026-11-25'
subject: 'sched/mmcid: Synchronize MM teardown with affinity updates'
subsystem: sched
type: fix
status: stalled
severity: critical
thread_root_msgid: <20261110183809.3308868-1-bestswngs@gmail.com>
lore_url: https://lore.kernel.org/all/20261110183809.3308868-1-bestswngs@gmail.com/
authors:
- Weiming Shi
maintainers_involved:
- Mathieu Desnoyers
current_version: v3
patch_series:
- version: v1
  msgid: <20261106120846.2405936-1-bestswngs@gmail.com>
  date: '2026-11-06'
  summary: MM-CID 允许掩码更新推迟到 schedule-in，修复 mm/exec 竞速 UAF
  review_outcome: 当日无评审；因 transient affinity expansion 问题转向 v2
- version: v2
  msgid: <20261108132634.2650642-2-bestswngs@gmail.com>
  date: '2026-11-08'
  summary: 改为 exec 侧 runqueue-lock barrier，保持 affinity 更新同步
  review_outcome: Mathieu 要求补文档/时序图/acquire-release 说明
- version: v3
  msgid: <20261110183809.3308868-1-bestswngs@gmail.com>
  date: '2026-11-10'
  summary: 用 p->pi_lock 作 grace period，覆盖 exit_mm/kthread_unuse_mm，补文档与顺序说明
  review_outcome: Mathieu 仅补 Cc tglx，未给实质评审；11-25 作者 ping
upstream_commit: null
fixes_commit: 7e019dcc470f
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - Mathieu/tglx 对 v3 的实质评审缺失，问题已停滞两周
  - p->pi_lock grace period 的合法性与 exit_mm/kthread_unuse_mm 新增路径待确认
  next_action: 作者再次 ping Mathieu/tglx；维护者评审 v3 的 acquire/release 顺序论证
contribution_opportunities:
- kind: review
  description: 复核 exit_mm/kthread_unuse_mm 路径的锁顺序与 set_cpus_allowed_common 一致性
- kind: testing
  description: 用 memfd+execveat PoC 在 CONFIG_FUTEX=n 上验证 KASAN UAF 消除
- kind: discussion
  description: 帮忙推动评审或给出锁副作用同步模式的替代方案意见
generated_at: '2026-11-26T00:02:00+08:00'
source_email_count: 1
related_articles:
- sched-20261106-012
- sched-20261108-004
- sched-20261111-015
tags:
- affinity
title: 'sched/mmcid: Synchronize MM teardown with affinity updates'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-012-sched-mmcid-defer-affinity-updates-until-schedule-in.html">sched-20261106-012</a>：Weiming Shi 修复 MM-CID 亲和性更新路径的 use-after-free（KASAN 抓到、`panic_on_warn` 直接 panic）：`set_cpus_allowed_common()` 把远端任务的 `p->mm` 传给 `mm_update_cpus_allowed()`，但调度锁不稳定该指针——同一 owner 的 `sched_setaffinity()` 与目标任务的 exec（替换并释放旧 mm）竞速；`CONFIG_FUTEX=n` 的合法配置下仍脆弱。v1 把 MM-CID 允许掩码更新推迟到 schedule-in。带 `Fixes: 7e019dcc470f`、`Cc: stable`。
- <a class="article-ref" href="/lkm/2026/11/08/sched-20261108-004-sched-mmcid-synchronize-exec-mm-teardown-with-affinity-updat.html">sched-20261108-004</a>：v2 换思路——不再「推迟到 schedule-in」，改为在 exec 侧「发布新 `p->mm` 后、丢弃旧 mm 前，取放一次 runqueue 锁」作 barrier。Mathieu Desnoyers（MM-CID 作者）要求补充文档、时序图与 acquire-release 内存序说明。
- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-015-sched-mmcid-synchronize-mm-teardown-with-affinity-updates.html">sched-20261111-015</a>：**v3 发出**——按 Mathieu 要求补上 `p->pi_lock` grace period 与 acquire/release 顺序的完整文档说明；改用 `p->pi_lock` 直接同步，并把覆盖范围扩到 `exit_mm()` 与 `kthread_unuse_mm()`（针对 shoot-down lazy TLB MM 的架构）；刷新 KASAN trace 并附带独立 reproducer。Mathieu 当日只补 Cc 了 Thomas Gleixner，尚未给实质评审。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-007-sched-mmcid-synchronize-mm-teardown-with-affinity-updates.html">sched-20261125-007</a>（今天）：Weiming Shi 对 v3 发 gentle ping 催评审，询问是否有想法/反馈/评审意见；当日缓存中无新回复、无新版本。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/06/sched-20261106-012-sched-mmcid-defer-affinity-updates-until-schedule-in.html">sched-20261106-012</a> → <a class="article-ref" href="/lkm/2026/11/08/sched-20261108-004-sched-mmcid-synchronize-exec-mm-teardown-with-affinity-updat.html">sched-20261108-004</a> → <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-015-sched-mmcid-synchronize-mm-teardown-with-affinity-updates.html">sched-20261111-015</a>）KASAN 已抓到 UAF：`set_cpus_allowed_common()` 读远端任务 `p->mm` 时，该任务正在 exec、`setup_new_exec()` 里的 `mmput()` 已释放旧 mm，`Read of size 4` 命中 slab 释放对象，`panic_on_warn` 直接 panic。根本原因是 `p->mm` 的加载到完整使用之间，`p->pi_lock` 没有稳定这个指针对抗 MM 替换；`CONFIG_FUTEX=n` 时 `futex_exec_done()` 不再提供「碰巧」的串行化。v1 曾尝试把 MM-CID 允许掩码更新推迟到 schedule-in，但因 transient affinity expansion 无法同步等问题，v2 改回在 MM teardown 侧做同步，v3 再把同步点改为 `p->pi_lock` 并扩展覆盖路径。

## 技术方案

（承接各版演进）v1（2026-11-06）：把「MM-CID 允许掩码更新」从 `set_cpus_allowed_common()` 推迟到任务下一次 schedule-in，fork 任务首次运行前同步共享 mm，`cpus_allowed_changed` 标记由 rq 锁保护。

v2（2026-11-08）：改为在 `exec_mmap()` 发布新 `p->mm` 之后、旧 mm 被丢弃之前取放一次该任务的 runqueue lock 作 barrier；affinity 更新全程持该锁，从而等待已读旧 mm 的更新完成。

v3（2026-11-10，承接 v2，改走 `p->pi_lock` 作 grace period）：

- 发布新 `p->mm`（或置 NULL）之后、丢弃旧 mm 引用之前，teardown 侧取放一次 `p->pi_lock` 作为 release；affinity updater 的 `__set_cpus_allowed_ptr` 本就跨 `set_cpus_allowed_common()` 持 `p->pi_lock`，其解锁即 release。
- 顺序保证：updater 先取锁读到 `old_mm` → teardown 发布新 mm 后取 `p->pi_lock` 会等待 updater 完成 `mm_update_cpus_allowed()` 并解锁 → 之后才 `mmput/mmdrop(old_mm)`，old_mm 全程存活。若 teardown 先序，其 unlock 的 release 使后来的 updater 观察到 new_mm 或 NULL。
- 该 grace period 只需 `p->pi_lock`（runqueue 锁不参与 `p->mm` 生命周期顺序），置于 `exec_mmap()`、`exit_mm()`、`kthread_unuse_mm()` 三个发布点。
- v3 新增：补 `p->pi_lock` grace period 与 acquire/release 顺序的文档注释；覆盖 `exit_mm()` 与 `kthread_unuse_mm()`（shoot-down 架构上 lazy TLB MM 有同样生命周期缺口）；`Fixes: 7e019dcc470f`、`Cc: stable`。

今日无新代码。

## 版本演进与当前进展

*current_version: v3（2026-11-10，`<20261110183809.3308868-1-bestswngs@gmail.com>`）*。

- v1（2026-11-06）：推迟到 schedule-in；当日无评审。
- v2（2026-11-08）：exec 侧 runqueue-lock barrier；Mathieu 要求补时序图/内存序说明，作者承诺 v3 补齐。
- v3（2026-11-10）：`p->pi_lock` grace period + 扩展覆盖 `exit_mm()`/`kthread_unuse_mm()` + 文档说明 + 独立 reproducer；Mathieu 补 Cc tglx，未实质评审。
- 今天（2026-11-25）：作者 gentle ping（`<CANgPUi2EtQxVR71WMPx3mQ+wrPwW1OC6CwOht1YK=E_quThrhQ@mail.gmail.com>`），无新版本与回复。

## Maintainer 意见与讨论焦点

- **Mathieu Desnoyers（MM-CID 作者）**：在 v2 阶段认可方向但要求文档、时序图与 acquire-release 说明，并反对未经论证的「锁副作用作同步」；v3 已补文档但至今未给实质评审（11-10 仅补 Cc Thomas Gleixner）。
- 今日为作者催评审，无维护者新表态。无 NAK，核心争议仍是 `p->pi_lock` 作 grace period 的模式是否可被接受、lockdep/内存序论证是否充分。

## 合入评估

*likelihood=medium*。真实 UAF、severity 高且带 `Fixes:`/`Cc: stable` 与独立 reproducer，v3 已回应 v2 评审要求；但补丁停在 v3 两周多只剩作者 ping，Mathieu 与 tglx 一直未给实质评审，且「用锁副作用做同步」模式需维护者背书。*blocking_issues*：① Mathieu/tglx 对 v3 的实质评审缺失；② `p->pi_lock` grace period 的合法性、acquire/release 顺序与 `exit_mm()`/`kthread_unuse_mm()` 新增覆盖路径待确认；③ 长期无回应，可能需重新 ping 或分拆。*next_action*：作者再次提醒/私下 ping Mathieu 与 tglx；维护者评审 v3 的同步顺序论证。

## 效果评估

（承接 <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-015-sched-mmcid-synchronize-mm-teardown-with-affinity-updates.html">sched-20261111-015</a>）作者给出确定性 KASAN 复现：`CONFIG_SCHED_MM_CID=y` + `CONFIG_FUTEX=n` + 8 vCPU @ 4 host CPU 2:1 overcommit，约 52.60s 触发 UAF，最后 10 秒窗口已有 2,096,128 次成功 affinity 更新与 18,975 次完成的 exec；附 848 字节 ET_EXEC 的 memfd + execveat 独立 reproducer。修复本身是正确性修复，无性能数据。今日无新增数据。

## 我可以参与的点

- **review**：复核 v3 的 `p->pi_lock` acquire/release 顺序论证——尤其 `exit_mm()` 与 `kthread_unuse_mm()` 两条新增覆盖路径的锁顺序是否与 `set_cpus_allowed_common()` 一致。
- **testing**：用作者附带的 memfd+execveat PoC 在 `CONFIG_FUTEX=n` 配置上验证不再出现 KASAN UAF。
- **discussion**：在列表上帮忙 ping Mathieu/tglx 或给出「锁副作用作同步」是否有先例/替代方案（如 READ_ONCE + 引用计数）的评审意见。

## 参考链接

- v3 lore thread: https://lore.kernel.org/all/20261110183809.3308868-1-bestswngs@gmail.com/
- v3 独立 reproducer: https://lore.kernel.org/all/20261110183809.3308868-2-bestswngs@gmail.com/
- v2 线程: https://lore.kernel.org/all/20261108132634.2650642-2-bestswngs@gmail.com/
- v1 线程: https://lore.kernel.org/all/20261106120846.2405936-1-bestswngs@gmail.com/
- 今日 gentle ping: https://lore.kernel.org/all/CANgPUi2EtQxVR71WMPx3mQ+wrPwW1OC6CwOht1YK=E_quTHrhQ@mail.gmail.com/
