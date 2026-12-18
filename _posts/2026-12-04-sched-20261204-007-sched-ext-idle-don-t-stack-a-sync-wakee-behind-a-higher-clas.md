---
id: sched-20261204-007
date: '2026-12-04'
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
  review_outcome: 11-20 无 review；12-04 Andrea 反对落点并建议 drop
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - 维护者 Andrea Righi 不接受在 scx_select_cpu_dfl() sync 捷径加更高 class 判断（位置不对、对 RT/EXT handoff
    关捷径、每次 wakeup 多一次 load/class check）
  - RT/DL waker 下 wakee 等 dl_server 的场景无公认上游解法（Andrea 方向是审计 sync wakeup 调用者，尚未有补丁）
  next_action: 按 Andrea 建议 drop 本 patch；若要继续需先在调用方证明 sync wakeup hint 用错并给出通用修法，或改为
    BPF 调度器清 SCX_WAKE_SYNC 自写策略
contribution_opportunities:
- kind: discussion
  description: 审计 pipe_write()/sock_def_readable() 等 WF_SYNC 调用点是否违反 waker 即将睡眠的契约并量化
- kind: testing
  description: 在多核非-SMT 与 RT/DL+ext 混部场景量化 wakee 等 dl_server 的最坏延迟
- kind: new_patch
  description: 写一个清 SCX_WAKE_SYNC 后自写 idle 选择的 BPF 调度器示例与 selftest
generated_at: '2026-12-04T23:59:00+08:00'
source_email_count: 4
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
- sched-20261204（今天）：Hang ping 一轮（仍能 apply 到 `sched_ext/for-next`，`05fb9c3599fa`）；**Andrea Righi 明确反对该修法**（WF_SYNC 只是 hint，认为应在调用方修正错误 hint，且该改法会给 RT/EXT handoff 关掉捷径、每次 sync wakeup 多一次 rq 字段加载与 class 检查）；Hang 回应称查过调用方（`pipe_write()`、`sock_def_readable()` 是有意用 sync wakeup）并给出「RT/DL waker 下 wakee 可能等 dl_server 约 1 秒」的论点；Andrea 最终建议**先 drop 该补丁**，说明正确方向是审计内核里 sync wakeup 调用者并让其遵守契约，而在 scx 侧保持默认行为，需要自定义的 BPF 调度器可在 `ops.select_cpu()` 里清 `SCX_WAKE_SYNC` 后自写策略。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>）sched_ext 空闲 CPU 选择捷径为「WF_SYNC」同步唤醒把 wakee 放在 waker 的 CPU 上以利用缓存/近邻。但当 waker 是 RT 或 DL 任务且继续运行时，被唤醒的（fair 类）wakee 只能在同 CPU 排队等待，哪怕其它 CPU 空闲——实测 RT waker 的 pipe 场景下 16/16 次 wakee 留在 CPU 0 且迟 169ms-1.5s。捷径自 sched_ext 引入即存在（故无 Fixes tag），改变了任务运行位置但不算内核正确性 bug。

今天的讨论把「是否该在 sched_ext 侧修」这个问题摆上台面：

- Hang 补充的动机：`pipe_write()` 与 `sock_def_readable()` 使用 sync wakeup 是**有意**的（希望 reader 尽快运行），而这些调用点在发 wakeup 时无法知道 writer 是否继续运行；fair 类对此有兜底——`select_idle_sibling()` 在 waker CPU 忙时会把 wakee 挪到空闲 CPU；而 ext 的捷径即使在其它 CPU 空闲时也选 waker 的 CPU，于是 waker 为 RT/DL 时 wakee 只能等 `dl_server`，**最长约 1 秒**。
- Andrea 的反驳：`WF_SYNC` 只是 hint，但表达了「waker 很快会睡」的预期；若该预期不成立，应在调用方修正，而不是在 scx 的 idle 选择里补偿。

## 技术方案

（承接 <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-006-sched-ext-idle-don-t-stack-a-sync-wakee-behind-a-higher-clas.html">sched-20261120-006</a>）

- **patch 1/2** `sched_ext: idle: Don't stack a sync wakee behind a higher-class task`（kernel/sched/ext/idle.c，+11 行）：当 waker 是更高调度类（RT/DL）任务时不走该 sync 捷径，让 wakee 落到空闲 CPU。
- **patch 2/2** `selftests/sched_ext: Test sync wakeups from an RT task`：新增 `sync_wake_rt` selftest（257 行），无 patch 1 时失败。

代价（作者 11-20 自述）：更高 class 任务 sync 唤醒后，wakee 不再跑在 waker CPU 上（`WF_SYNC` 本就不承诺这一点）。pipe ping-pong（RT↔EXT）往返从 ~6.5µs 增到 ~9.8µs，但 CFS 同场景约 10µs；大非-SMT 机器差距可能更大。作者提示 Hui Su 的 patch「Honor SCX_PICK_IDLE_CORE」改动了相邻一行，后应用的补丁需小幅 rebase。

**今天 Andrea 提出的替代路径（未成补丁，仅是方向）**：

- sched_ext 侧保持现有默认行为，不改 `scx_select_cpu_dfl()` 的 sync 捷径；
- 需要自定义 sync wakeup 处理的 BPF 调度器可在 `ops.select_cpu()` 里清 `SCX_WAKE_SYNC`，再调用 `scx_select_cpu_dfl()`，从而自行施加策略；或完全忽略该 helper、自己实现 idle CPU 选择（Andrea：「Ultimately, scx_select_cpu_dfl() is just a built-in default and BPF schedulers are free to replace it with their own logic.」）；
- 根本解法（Andrea 认为可做但不是本系列范围）：审计内核内所有 sync wakeup 使用者，确保它们遵守「waker 即将睡眠」这一契约。

## 版本演进与当前进展

*current_version: v1（2026-11-20，`<20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com>`，2 补丁）*。11-20 首版未获 review；本日（12-04）仍为 v1，没有 v2。

- 2026-12-04 13:22 Hang 发出 ping：「Gentle ping on this series. It still applies to sched_ext/for-next (05fb9c3599fa). Happy to resend or change the approach if you prefer.」
- 2026-12-04 14:59 Andrea Righi 回复 patch 1/2：认为「这不是该问题的合适位置」，给出反对理由（见下节）；
- 2026-12-04 20:23 Hang 回应：同意这不是根因，但查过调用方后未找到更适合上游的修法，并重申 fair 有 `select_idle_sibling()` 兜底而 ext 捷径会落到 waker CPU、在 RT/DL waker 下等 `dl_server` 最长约 1 秒；请求给方向，或可直接 drop；
- 2026-12-04 23:54 Andrea 回复：同意暂时 drop，并说明 BPF 调度器可自行清 `SCX_WAKE_SYNC` 或替换 helper。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：明确不认可该 patch 的落点与代价——「I don't think this is the right place to address that. WF_SYNC is just a hint, but it expresses an expectation that the waker will sleep soon. If that expectation is wrong, shouldn't we fix the caller?」；指出该改法还会「disable the shortcut for RT/EXT handoffs where the waker promptly blocks」，并在每次 sync wakeup 到达捷径时增加「another rq field load and class check」；倾向在源头修正错误 hint 并保留对正确使用者的捷径。最终结论（12-04 23:54）：**先 drop 这个补丁**；若要做正确方向需要审计内核 sync wakeup 使用者，scx 侧保持默认行为，BPF 调度器可清 `SCX_WAKE_SYNC` 或自写 idle 选择。
- **Hang Zhengyang（作者）**：接受「不是根因」，但指出上游可行的替代有限（`pipe_write()`/`sock_def_readable()` 是有意 sync wakeup），并强调 wakee 可能等 `dl_server` 约 1 秒的实际影响；表示愿意实现 Andrea 给的方向或直接放弃（「Or I can drop the patch if you prefer to keep it as it is.」）。
- **Tejun Heo（sched_ext 主维护者）**：本日缓存未见其表态（Hang 的 ping 同时发给了 Tejun 与 Andrea）。
- 结论性倾向：**该补丁被要求 drop**，分歧点从「是否修」转为「在哪里修」——Andrea 认为在调用方与 sync wakeup 契约，作者认为调用方有意为之且 fair 有兜底。

## 合入评估

*likelihood=low*。维护者 Andrea Righi 已明确建议 drop，且目前的替代方向（审计 sync wakeup 调用者）尚无补丁、也不属于本系列；作者亦表示可以放弃。*blocking_issues*：① 维护者不接受在 `scx_select_cpu_dfl()` 的 sync 捷径上加更高 class 判断（位置不对 + 对 RT/EXT handoff 关掉捷径 + 每次 wakeup 多一次 load/class check）；② RT/DL waker 下 wakee 等 `dl_server` 的场景没有公认的上游解法。*next_action*：按 Andrea 建议放弃本 patch；若要继续推进，需要先在调用方（`pipe_write()`/`sock_def_readable()` 等）证明 sync wakeup hint 用错并给出通用修法，或在 BPF 调度器侧用 `SCX_WAKE_SYNC` 清除 + 自写策略作为用户空间方案。

## 效果评估

- 作者 11-20 给出的量化对比（8 vCPU KVM guest、非 debug 内核、各 boot 两次）：RT waker pipe **16/16 在 CPU 0、迟 169ms-1.5s → 空闲 CPU、≤0.6ms**；ALWAYS_ENQ_IMMED **16/16 迟 16-483ms → ≤0.6ms**；partial fair waker 一半 ~930ms 迟 → ≤0.6ms；`sync_wake_rt` selftest 8/3/2 vCPUs 由 fail 转 pass；其它 sched_ext selftests 无变化；KASAN+lockdep v7.4-rc2 下同样修复且无告警；bare metal 上未打补丁的 distro v7.0 复现（reader 等 168ms+）。
- 代价（作者自述数字）：RT↔EXT pipe ping-pong 往返 ~6.5µs → ~9.8µs（CFS 同场景约 10µs）。
- 本日讨论未新增实测数据；Andrea 关于「每次 sync wakeup 多一次 rq 字段加载与 class 检查」的开销属其**主观判断，未见测试数据**。

## 我可以参与的点

- **discussion**：按 Andrea 指出的方向，审计 `pipe_write()`、`sock_def_readable()` 等在 `wake_up()` 中传 `WF_SYNC` 的调用点，判断它们是否违反「waker 即将睡眠」契约，并给出可上游化的修法或数据（例如在 waker 继续运行的比例上做实测量化）。
- **testing**：在多核非-SMT 大机器与真实 RT/DL + ext 混部场景下量化「wakee 等 dl_server 最长约 1 秒」的最坏情况，作为推动调用方修复的证据。
- **new_patch**：为需要使用自定义 sync wakeup 语义的 BPF 调度器写示例（清 `SCX_WAKE_SYNC` 后自写 idle 选择）并补 selftest，替代被 drop 的内核侧改动。

## 参考链接

- lore thread（v1 cover）: https://lore.kernel.org/all/20261120-scx-fix75-v1-0-254f782ff9b0@gmail.com/
- Hang 本日 ping: https://lore.kernel.org/all/20261204052213.239229-1-hang.zhengyang1010@gmail.com/
- Andrea Righi 本日第一次回复（反对落点）: https://lore.kernel.org/all/axJk5TQEcU73dz8O@gpd4/
- Hang 本日回应（调用方有意 sync wakeup）: https://lore.kernel.org/all/20261204122324.579433-1-hang.zhengyang1010@gmail.com/
- Andrea Righi 本日结论（建议 drop）: https://lore.kernel.org/all/axLiLhjAB9KwpVjp@gpd4/
- tip-bot commit: 未获取到
- stable backport: 未获取到
