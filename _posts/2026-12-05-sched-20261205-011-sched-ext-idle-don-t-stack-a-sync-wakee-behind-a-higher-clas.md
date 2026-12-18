---
id: sched-20261205-011
date: '2026-12-05'
subject: 'sched_ext: idle: Don''t stack a sync wakee behind a higher-class task'
subsystem: sched
type: fix
status: stalled
severity: medium
thread_root_msgid: <20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com>
lore_url: https://lore.kernel.org/all/20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com/
authors:
- Hang Zhengyang
maintainers_involved:
- Andrea Righi
current_version: v1
patch_series:
- version: v1
  msgid: <20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com>
  date: '2026-11-20'
  summary: 2 补丁：更高 class waker 不走 sync 捷径，新增 sync_wake_rt selftest
  review_outcome: Andrea 认为应保持捷径、修调用方或由 BPF 调度器自行处理并建议 drop；作者 12-05 同意放弃
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues:
  - 维护者不接受在 scx_select_cpu_dfl() sync 捷径处按 waker class 跳过（应修调用方或由 BPF 调度器自行清 SCX_WAKE_SYNC/自实现选核）
  - 补丁增加 rq field load 与 class 检查开销并禁用 RT/EXT handoff 捷径
  next_action: 无（补丁已被作者放弃）；可选方向为审计 sync wakeup 调用方契约或在具体 BPF 调度器中实现自定义策略
contribution_opportunities:
- kind: testing
  description: 若出现调用方/调度器层面新方案，在真实多核/大非-SMT 机器复测 pipe 往返代价与 wakee 延迟
- kind: discussion
  description: 梳理 WF_SYNC 使用者是否符合契约，或在 scx 调度器中实现清 SCX_WAKE_SYNC 的替代方案
- kind: review
  description: 审阅潜在修复 pipe_write/sock_def_readable 等调用方 sync hint 的后续补丁
generated_at: '2026-12-05T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261120-006
tags:
- sched_ext
- idle
title: 'sched_ext: idle: Don''t stack a sync wakee behind a higher-class task'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>：Hang Zhengyang 发 2 补丁系列（sched_ext/for-7.5）：sched_ext 默认 idle CPU 选择会把 sync wakee 放到 waker 所在 CPU，即使 waker 是仍在运行的 RT/DL 任务——wakee 在其它 CPU 都空闲时被迫等待（实测最长 1.5s）。patch 1 对更高 class 的 waker 停止该捷径，patch 2 加 selftest。作者给出完整前后对比数据（16/16 迟 169ms-1.5s → ≤0.6ms）。刚发出，未获维护者 review。
- <a class="article-ref" href="/lkm/2026/12/05/sched-20261205-011-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261205-011</a>（今天）：**该系列被作者放弃**。Andrea Righi 评审认为不应在 sched_ext 的 sync 捷径处修：`WF_SYNC` 只是 hint，表达「waker 很快会睡」的预期，预期不成立应修调用者；在捷径处加 class 检查反而会关掉 RT/EXT handoff（waker 立即阻塞）场景并增加 rq load 与每次 sync wakeup 的开销。Hang 说明已查调用方（`pipe_write()`、`sock_def_readable()` 是有意用 sync wakeup、当时无法知道 writer 是否继续运行），若维护者有方向愿实现否则可放弃；Andrea 明确建议「drop the patch for now」，BPF 调度器可自行在 `ops.select_cpu()` 清 `SCX_WAKE_SYNC` 或实现自己的 idle CPU 选择。**作者今日回复「I'll drop the patch then.」**

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>）sched_ext 空闲 CPU 选择捷径为「WF_SYNC」同步唤醒把 wakee 放在 waker 的 CPU 上以利用缓存/近邻。但当 waker 是 RT 或 DL 任务且继续运行时，被唤醒的（fair 类）wakee 只能在同 CPU 排队等待，哪怕其它 CPU 空闲——实测 RT waker 的 pipe 场景下 16/16 次 wakee 留在 CPU 0 且迟 169ms-1.5s。捷径自 sched_ext 引入即存在（故无 Fixes tag），改变了任务运行位置但不算内核正确性 bug。

今日讨论的补充背景（Hang 12-04 回复）：`pipe_write()` 与 `sock_def_readable()` 是有意使用 sync wakeup 以便 reader 尽快运行，调用时无法知道 writer 是否会继续运行；fair 通过 `select_idle_sibling()` 在 waker CPU 忙时把 wakee 移到空闲 CPU，而 ext 捷径在其它 CPU 空闲时仍选 waker CPU，因此 RT/DL waker 后面的 wakee 可能等待 dl_server 长达约一秒。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>）原 v1 两补丁：

- **patch 1/2** `sched_ext: idle: Don't stack a sync wakee behind a higher-class task`（kernel/sched/ext/idle.c，+11 行）：当 waker 是更高调度类（RT/DL）任务时不走该 sync 捷径，让 wakee 落到空闲 CPU。
- **patch 2/2** `selftests/sched_ext: Test sync wakeups from an RT task`：新增 `sync_wake_rt` selftest（257 行），无 patch 1 时失败。

当时指出的代价：更高 class 任务 sync 唤醒后，wakee 不再跑在 waker CPU 上（`WF_SYNC` 本就不承诺这一点）；pipe ping-pong（RT↔EXT）往返从 ~6.5µs 增到 ~9.8µs，但 CFS 同场景约 10µs；大非-SMT 机器差距可能更大。作者用 Claude Code 辅助找问题/写补丁/跑测试，并在 bare metal 复现。

今日评审后的结论：不修改 sched_ext 默认捷径；需要的 BPF 调度器可在 `ops.select_cpu()` 中于调用 `scx_select_cpu_dfl()` 前清 `SCX_WAKE_SYNC`，或完全忽略该 helper 自行实现 idle CPU 选择；`scx_select_cpu_dfl()` 只是内置默认策略。可能的长期方向是审计内核中 sync wakeup 使用者并确保其遵守契约（「probably doable」），但不在本系列范围。

## 版本演进与当前进展

*current_version: v1（2026-11-20，`<20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com>`，2 补丁）*。

- 2026-11-20：v1 发出（2 补丁，附完整前后对比数据），未获维护者 review（<a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>）。
- 2026-12-04：Hang 向 Tejun/Andrea gentle ping（仍适用 sched_ext/for-next `05fb9c3599fa`）；Andrea 回复反对在捷径处修（应修调用方、保留 shortcut、避免每次 sync wakeup 加 rq field load 与 class 检查）；Hang 解释调用方限制（pipe/socket 有意 sync 唤醒、fair 有 `select_idle_sibling()` 兜底、ext 会等 dl_server 约 1s），表示可改或可放弃；Andrea 建议「drop the patch for now」，给出 BPF 调度器侧的替代做法。
- 2026-12-05（今天）：Hang 回复「Thanks for the explanation! I'll drop the patch then.」；系列终止，无新版本。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：明确认为补丁位置不对——「I don't think this is the right place to address that. WF_SYNC is just a hint... If that expectation is wrong, shouldn't we fix the caller?」；指出该改法会禁掉 RT/EXT handoff（waker 马上阻塞）时的捷径，并在每次 sync wakeup 到达捷径时增加一次 rq field load 与 class 检查；倾向「address the incorrect hints at the source and preserve the shortcut for callers that use it properly」。随后建议放弃补丁，并说明 BPF 调度器需要自定义 sync wakeup 处理时可在 `ops.select_cpu()` 清 `SCX_WAKE_SYNC` 再调 `scx_select_cpu_dfl()`，或自行实现 idle CPU 选择；`scx_select_cpu_dfl()` 只是 built-in default，BPF 调度器可自由替换。
- **Tejun Heo**：被 ping，但本日缓存未见回复。
- **Hang Zhengyang（作者）**：承认补丁没修根因，说明已审查调用方（`pipe_write()`/`sock_def_readable()` 无法预知 writer 是否继续运行），`fair` 靠 `select_idle_sibling()` 规避而 ext 捷径没有；如维护者有方向愿实现，否则接受 drop；今日确认放弃。
- 分歧点：作者认为仅改 ext 捷径即可缓解约 1s 的 wakee 等待；维护者认为应保持捷径不变、从调用方或由 BPF 调度器自行处理。最终以作者撤下补丁收束。

## 合入评估

*likelihood=rejected*。维护者 Andrea Righi 明确建议放弃（drop），理由是实现位置/代价不合适并给出了 BPF 调度器侧替代路径；作者今日同意撤下，系列已停止。*blocking_issues*：① 维护者不接受在 `scx_select_cpu_dfl()` sync 捷径处按 waker class 跳过；② 若未来仍要解决，需要审计并修正内核 sync wakeup 调用方对其契约的遵守（或由具体 BPF 调度器自行清 `SCX_WAKE_SYNC`/自实现选择）。*next_action*：无（本补丁已放弃）；可选后续方向是梳理 sync wakeup 调用者契约或在 scx 调度器中采用自定义策略。

## 效果评估
v1 数据（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>，未更新）：8 vCPU KVM guest、非 debug 内核、各 boot 两次：RT waker pipe 16/16 在 CPU 0、迟 169ms-1.5s → 空闲 CPU、≤0.6ms；ALWAYS_ENQ_IMMED 16/16 迟 16-483ms → ≤0.6ms；partial fair waker 一半 ~930ms 迟 → ≤0.6ms；`sync_wake_rt` 8/3/2 vCPUs 由 fail 转 pass；其它 sched_ext selftests 无变化；KASAN+lockdep v7.4-rc2 下同样修复且无告警；bare metal 未打补丁的 distro v7.0 复现（reader 等 168ms+）。代价：pipe ping-pong RT↔EXT 往返 ~6.5µs → ~9.8µs（CFS 同场景约 10µs）。今日无新增数据。

## 我可以参与的点
- **testing**：若未来有调度器或调用方层面的新方案，可在真实多核/大非-SMT 机器上复测 pipe ping-pong 往返代价与 wakee 延迟（验证作者承认的可能更大代价）。
- **discussion**：协助梳理内核中 `WF_SYNC` 使用者（pipe、socket 等）是否真的符合「waker 即将睡眠」契约，或在 scx 调度器（`ops.select_cpu()` 清 `SCX_WAKE_SYNC`、自定义 idle CPU 选择）中给出可复用的替代实现。
- **review**：如有人对调用方（如 `pipe_write()`/`sock_def_readable()`）提出修正 hint 的后续补丁，评估其对公平类与 sched_ext 调度器的共同影响。

## 参考链接
- v1 cover（含复现与对比数据）: https://lore.kernel.org/all/20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com/
- Hang gentle ping（12-04）: https://lore.kernel.org/all/20261204052213.239229-1-hang.zhengyang1010@gmail.com/
- Andrea Righi 首次评审（反对在捷径处修）: https://lore.kernel.org/all/axJk5TQEcU73dz8O@gpd4/
- Hang 回应调用方分析: https://lore.kernel.org/all/20261204122324.579433-1-hang.zhengyang1010@gmail.com/
- Andrea 建议 drop 并给替代方向: https://lore.kernel.org/all/axLiLhjAB9KwpVjp@gpd4/
- Hang 今日确认放弃: https://lore.kernel.org/all/20261204161515.598479-1-hang.zhengyang1010@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
