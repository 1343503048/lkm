---
id: sched-20261205-009
date: '2026-12-05'
subject: 'sched/idle: Don''t handle polling idle as dynticks idle'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20261112163813.524336-3-marco.crivellari@suse.com>
lore_url: https://lore.kernel.org/all/20261112163813.524336-3-marco.crivellari@suse.com/
authors:
- Marco Crivellari
maintainers_involved:
- Frederic Weisbecker
- Thomas Gleixner
current_version: v3
patch_series:
- version: v2
  msgid: <20261111114406.346953-1-marco.crivellari@suse.com>
  date: '2026-11-11'
  summary: 四补丁：idle=poll 时只在 cpuidle 路径进入 dynticks idle、polling 前离开，避免 nohz_full 上
    tick 被重启
  review_outcome: Frederic 建议该方向并 Reviewed-by；K Prateek 建议 guard(irqsave)() 简化
- version: v3
  msgid: <20261112163813.524336-1-marco.crivellari@suse.com>
  date: '2026-11-13'
  summary: 5 补丁：采纳 guard(irqsave)()，tick_nohz_idle_enter() 移入 cpuidle_idle_call()、exit
    放到 cpu_idle_poll() 前
  review_outcome: Frederic Reviewed-by；今日以 9a4096ac1229 合入 tip timers/nohz，Aaron Tomlin
    Tested-by
upstream_commit: 9a4096ac122968008f4ef7215b67ee92d242c3fe
fixes_commit: null
merged_branch: timers/nohz
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 等待随 timers 树进入 mainline/stable；关注 tick_nohz_idle_exit() 在非 dynticks
    idle 上下文与 guard(irqsave)() 的其它调用者回归
contribution_opportunities:
- kind: testing
  description: 在 nohz_full + idle=poll 环境验证 tick 停止/重启、唤醒延迟与用户态打断，并回归非 nohz_full 配置
- kind: review
  description: 核对 guard(irqsave)() 与 enter/exit 新调用语义对 cpuidle/其它调用者的影响
- kind: testing
  description: 跟踪 stable 回合并在目标 stable 内核回归
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261111-004
- sched-20261112-017
- sched-20261113-019
tags:
- idle
- nohz
title: 'sched/idle: Don''t handle polling idle as dynticks idle'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-004-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261111-004</a>：Marco Crivellari（SUSE）发 v2 四补丁（当日仅收到 patch 2/4），修 `idle=poll` 与 nohz_full 的交互缺陷——polling 期间 `TS_FLAG_INIDLE` 被误置导致 tick 在 nohz_full CPU 上被重启、唤醒后持续打断用户态。方案由 Frederic Weisbecker 建议。
- <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-017-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261112-017</a>：Frederic 给 Reviewed-by；K Prateek 提 nit（用 `guard(irqsave)()` 简化）；Peter 表示「只收到四封里的一封，所以一直没看」，Marco 道歉并承诺下一版 CC 完整系列。
- <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-019-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261113-019</a>：**v3 发出（当日仅见 patch 2/5）**——采纳 `guard(irqsave)()` 简化，patch 2 的 `tick_nohz_idle_enter()` 移到 `cpuidle_idle_call()` 前、`tick_nohz_idle_exit()` 在 `cpu_idle_poll()` 前，并附 Frederic 的 Reviewed-by。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-009-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261205-009</a>（今天）：**该补丁已由 Thomas Gleixner 提交进 tip 的 `timers/nohz` 分支**（commit `9a4096ac122968008f4ef7215b67ee92d242c3fe`，AuthorDate 2026-11-12，CommitterDate 2026-12-04），带 `Suggested-by: Frederic Weisbecker`、`Reviewed-by: Frederic Weisbecker`、`Tested-by: Aaron Tomlin`、`Signed-off-by: Marco Crivellari` 与 `Signed-off-by: Thomas Gleixner`；修改 `kernel/sched/idle.c` 与 `kernel/time/tick-sched.c`。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/11/sched-20261111-004-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261111-004</a> / <a class="article-ref" href="/lkm/2026/11/12/sched-20261112-017-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261112-017</a> / <a class="article-ref" href="/lkm/2026/11/13/sched-20261113-019-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261113-019</a>）`TS_FLAG_INIDLE` 告诉 nohz 框架「CPU 的 tick 由 idle 循环还是 IRQ 出口管理」。`idle=poll` 时该标志在 polling 期间被置起，但 `cpu_idle_poll()` 不在中断后重新评估 nohz 状态：nohz_full 的 kick 或已停 tick 的到期直到 `TIF_NEED_RESCHED` 置位才被重新评估，tick 在 polling 前被重启，nohz_full CPU 上唤醒后持续打断用户态（v3 已采纳 K Prateek 的 `guard(irqsave)()` 建议并由 Frederic 给出 Reviewed-by）。今日合入的 commit 采用同一说明：`TS_FLAG_INIDLE` 在 `idle=poll` 下 polling 期间被置位，但 `cpu_idle_poll()` 不会在中断后重跑 idle loop。

## 技术方案
今日合入方案（`kernel/sched/idle.c` 与 `kernel/time/tick-sched.c`，合计 +24/−13）：

- **进入 dynticks idle 限定在 cpuidle 路径**：`cpuidle_idle_call()` 开头（`cpuidle_not_available()` 检查之前）调用 `tick_nohz_idle_enter()`；从 `do_idle()` 的 `__current_set_polling();` 处删除原来的 `tick_nohz_idle_enter()`。
- **polling 前离开 dynticks idle**：`do_idle()` 中 `if (cpu_idle_force_poll || tick_check_broadcast_expired())` 分支把 `tick_nohz_idle_restart_tick()` 改为 `tick_nohz_idle_exit()`，再 `cpu_idle_poll()`。注释说明 polling 不是 dynticks idle：离开后 tick 按运行中任务在 IRQ 出口管理；nohz_full CPU 上尽可能保持停止，唤醒后没有 tick stop 的残留工作拖慢任务；其它 CPU 上离开 dynticks idle 会像以前一样重启 tick。
- **`tick_nohz_idle_enter()`**：改为 `lockdep_assert_irqs_disabled()`，可每次 idle loop 迭代调用，但若 `TS_FLAG_INIDLE` 已置位则直接返回（只有首次真正进入 dynticks idle），不再在内部局部开关中断；保留 `WARN_ON_ONCE(ts->timer_expires_base)`、置 `TS_FLAG_INIDLE`、记录 `idle_entrytime`、`tick_nohz_clock_sleep(ts)`。
- **`tick_nohz_idle_exit()`**：用 `guard(irqsave)()` 替代 `local_irq_disable()/local_irq_enable()`；若 `!TS_FLAG_INIDLE` 则直接返回（可能在任何上下文中被调用，含 dynticks idle 之外），并移除原先的 `WARN_ON_ONCE(!TS_FLAG_INIDLE)`；保留 `tick_nohz_dyntick_stop()`/`tick_nohz_idle_update_tick()` 逻辑。
- 历史 v3 的改动要点与此一致（v2→v3 采纳 `guard(irqsave)()`、调整调用位置与注释），本 commit 在此基础上带全链标签。

## 版本演进与当前进展

*current_version: v3（2026-11-12，`<20261112163813.524336-3-marco.crivellari@suse.com>`，patch 2/5，系列 5 补丁）*。

- 2026-11-11：v2（4 补丁）发出；Frederic 给 Reviewed-by，K Prateek 建议 `guard(irqsave)()`（<a class="article-ref" href="/lkm/2026/11/11/sched-20261111-004-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261111-004</a>）。
- 2026-11-12：Frederic Reviewed-by 与作者回应；Peter 反映分发不全（<a class="article-ref" href="/lkm/2026/11/12/sched-20261112-017-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261112-017</a>）。
- 2026-11-13：v3 发出，采纳 `guard(irqsave)()` 简化并调整 `tick_nohz_idle_enter()/exit()` 位置（<a class="article-ref" href="/lkm/2026/11/13/sched-20261113-019-sched-idle-don-t-handle-polling-idle-as-dynticks-idle.html">sched-20261113-019</a>）。
- **2026-12-05**：tip-bot2 通知 commit `9a4096ac122968008f4ef7215b67ee92d242c3fe` 已合入 `timers/nohz`（Thomas Gleixner 提交，CommitterDate 2026-12-04 22:12:44 +01:00），带 Frederic 的 Suggested-by/Reviewed-by 与 Aaron Tomlin 的 Tested-by。

## Maintainer 意见与讨论焦点
- **Frederic Weisbecker（nohz 维护者）**：该方案由他提出（`Suggested-by`），此前给 `Reviewed-by`，并在合入的 commit 中保留两项标签。
- **Thomas Gleixner（timers/nohz 维护者）**：将补丁提交进 tip `timers/nohz` 分支（`Signed-off-by`、`CommitterDate 2026-12-04`）。
- **Aaron Tomlin**：`Tested-by`。
- **Peter Zijlstra**：此前仅指出自己只收到四封里的一封未看到完整系列（分发问题，作者已修正），非技术异议。
- 无 NAK、无未决技术争议；此前历史 nit（`guard(irqsave)()`）已在 v3 采纳。

## 合入评估
*likelihood=merged*。补丁已合入 tip `timers/nohz` 分支（commit `9a4096ac122968008f4ef7215b67ee92d242c3fe`），带 Suggested-by/Reviewed-by/Tested-by 与两位维护者 Signed-off-by。*merged_branch=timers/nohz*。*blocking_issues*：无。*next_action*：等待随 timers 树合入 mainline 及后续 stable 回合；可关注 `tick_nohz_idle_exit()` 在 dynticks idle 之外调用（如 `cpu_idle_poll()` 前）在其它路径的回归。

## 效果评估
无 benchmark 数据；属 nohz_full 下 tick 行为修复（消除 `idle=poll` polling 后持续打断用户态、避免唤醒后为 tick stop 付费）。commit 记录仅含 `Tested-by: Aaron Tomlin`，未见具体数字；作者此前 v2/v3 邮件亦无量化测试数据。

## 我可以参与的点
- **testing**：在 `nohz_full` + `idle=poll` 环境验证本 commit 后 tick 停止/重启行为、唤醒延迟与 interrupted userspace 现象，并回归 `tick_nohz_idle_enter()` 每次 idle 循环迭代调用、`tick_nohz_idle_exit()` 在非 dynticks idle 上下文调用的边界。
- **review**：核对 `kernel/sched/idle.c` 与 `kernel/time/tick-sched.c` 中 `guard(irqsave)()` 与 lockdep 断言（now IRQs disabled for enter、exit 可关中断/开中断调用）是否影响其它调用者（如 cpuidle 驱动、tick broadcast 路径）。
- **testing**：在非 nohz_full 与 idle=poll/nohz 常规配置上回归（确认其它 CPU 上离 dynticks idle 仍如旧重启 tick），并跟踪 stable 回合后回帖结果。

## 参考链接
- tip-bot2 合入通知（commit `9a4096ac1229`）: https://lore.kernel.org/all/179641916334.2082270.13345766416757529497.tip-bot2@tip-bot2/
- v3 patch 2/5: https://lore.kernel.org/all/20261112163813.524336-3-marco.crivellari@suse.com/
- v2 cover: https://lore.kernel.org/all/20261111114406.346953-1-marco.crivellari@suse.com/
- 方案建议邮件（commit Link，aQiWfnnSzxsnwa2o@tpad）: https://lore.kernel.org/all/aQiWfnnSzxsnwa2o@tpad/
- stable backport: 未获取到
