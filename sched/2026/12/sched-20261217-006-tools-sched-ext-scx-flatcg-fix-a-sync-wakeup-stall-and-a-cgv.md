# tools/sched_ext: scx_flatcg: Fix a sync wakeup stall and a cgv_node stash error

## TL;DR
Mahdi Alizadeh 的 2 补丁系列修 `scx_flatcg` 的两个问题：① 与 `scx_simple`/`scx_sdt` 同源的 `SCX_WAKE_SYNC` 唤醒停顿——唤醒任务被插入仍在运行 waker 的 CPU local DSQ，使 `ops.dispatch()` 不再被调用、FALLBACK_DSQ/DSQ 中的任务（尤其 pin 在该 CPU 的任务）无限等待；② `cgv_node_stash` 在 cgroup exit 时未释放 kptr，自 commit `a3a81d247651` 改为 map value 回收不取消特殊字段后，后续 `fcg_cgroup_init()` 复用该元素时触发 `scx_bpf_error`（"unexpected !NULL cgv_node stash"），空 cgroup 创建/删除循环第 6 次即可稳定复现。两补丁均有复现与测试数据、带 `Fixes:`；同时提出还存在未纳入本系列的 cgroup race 修复，愿意跟进。

## 背景与问题
1. **同步唤醒停顿（patch 1/2）**：`fcg_select_cpu()` 在 `scx_bpf_select_cpu_dfl()` 返回 `is_idle` 时把任务插入 `SCX_DSQ_LOCAL`。`SCX_WAKE_SYNC` 唤醒时 `scx_select_cpu_dfl()` 可在 waker 仍运行于该 CPU（local DSQ 为空且另有 CPU 空闲）时返回 waker 的 CPU 并置 `is_idle`。两个互相唤醒的任务于是可占满该 CPU 的 local DSQ，`dispatch_one()` 不调用 `ops.dispatch()`，FALLBACK_DSQ 或 cgroup DSQ 中的任务、以及只允许在该 CPU 运行的任务无限等待。作者用模型检查 BPF 程序对照 sched_ext dispatch 规则发现，并在 7.3 复现：pinned 线程在三次 45s 运行中分别晚 0.51s / 0.57s / 0.51s（无 watchdog 退出）。`scx_simple`/`scx_sdt` 有同样问题，修复另文分析。
2. **cgv_node stash 错误（patch 2/2）**：自 commit `a3a81d247651`（"bpf: Cancel special fields on map value recycle"）起，删除 preallocated hash map 元素不再释放其 kptrs，元素带 kptr 回到 free list。`cgv_node_stash` 正是此类 map，`fcg_cgroup_exit()` 删除元素时没有取出并释放 node（只要 cgroup 当时不在 `cgv_tree` 上，node 仍在元素中）。后续 `fcg_cgroup_init()` 复用该元素时发现 node，触发 flatcg 退出：

   ```
   scx_bpf_error (scx_flatcg.bpf.c:901: unexpected !NULL cgv_node stash)
   ```

   仅循环创建/删除空 cgroup（root 开 cpu controller）即可触发，`i=0; while :; do mkdir /sys/fs/cgroup/t$i; rmdir /sys/fs/cgroup/t$i; i=$((i+1)); sleep 0.02; done` 在 4/4 次运行的第 6 个周期停在错误；systemd 自身 cgroup 活动在 8 次 45s 运行中触发 4 次。

## 技术方案
系列共 2 补丁（`tools/sched_ext/scx_flatcg.bpf.c`，+31/−8，基于 `8c5152f540fb`，与 7.3 代码相同）：

- **1/2 `tools/sched_ext: scx_flatcg: Clear SCX_WAKE_SYNC in fcg_select_cpu()`**（`Fixes: a4103eacc2ab`）：与 `scx_simple`/`scx_sdt` 修复同构，调用 `scx_bpf_select_cpu_dfl(p, prev_cpu, wake_flags & ~SCX_WAKE_SYNC, &is_idle)`，使 `@is_idle` 置位的 CPU 必为真正空闲且已被 claim，不会插到运行中的 waker 后面；放弃把 wakee 放到繁忙 waker CPU 上。作者也试过 `SCX_ENQ_IMMED` 备选（能消除停顿，但每个无法立即运行的唤醒都要回 `fcg_enqueue()`，unpinned pipe 之外整体代价更大）。
- **2/2 `tools/sched_ext: scx_flatcg: Free the stashed cgv_node on cgroup exit`**（`Fixes: a3a81d247651`）：`fcg_cgroup_exit()` 中先 `bpf_map_lookup_elem(&cgv_node_stash, &cgid)`，`bpf_kptr_xchg(&stash->node, NULL)` 取出 node 后 `bpf_obj_drop(cgv_node)`，再删除元素；`fcg_cgroup_init()` 中不再因为新元素含有旧 node 而报错，而是 `if (cgv_node) bpf_obj_drop(cgv_node)` 直接丢弃（处理 `try_pick_next_cgroup()` 在 exit 删除元素后立刻又把 node 放回的并发窗口）。
- **未纳入本系列的后续工作**：cover 说明测试时还应用了对 `cgrp_enqueued()`/`try_pick_next_cgroup()` 竞态的修复（Tao Cui 的 patch 所针对的问题），否则压测会永久丢失 cgroup（一个 cgroup 每 CPU 一个 spinner、另一 cgroup 八个 sleep 20us 线程时 4/4 次停摆）；Tejun 建议给该竞态加注释（flatcg 并非面向真实使用），因此未纳入本系列。作者表示按需可发送计数版本或注释。

## 版本演进与当前进展
*current_version: v1（2026-12-16 发出、2026-12-17 入缓存，`<20261216200145.99303-1-alizademhdi@gmail.com>`，2 补丁）*。v1 刚发出，今日缓存暂无 review 回复。

## Maintainer 意见与讨论焦点
- **Tejun Heo（sched_ext 维护者）**：作者在 cover 中提及 Tejun 对 cgroup race 修复只建议加注释、因 flatcg 非真实使用场景，故该部分不在本系列（今日缓存未见 Tejun 直接回帖）。
- **Justin / Kumar（BPF map 相关维护者，作者 Cc）**：cover 中被 Cc 说明 flatcg 依赖 `a3a81d247651` 放松之前的 eager freeing 行为；今日未见回复。
- **其他**：无 NAK；无维护者 review 回复。

## 合入评估
*likelihood=medium*。两个 bug 都有明确根因、复现方法与修复后验证数据，并带 `Fixes:`；但刚发出、无 sched_ext 维护者 review；另需确认是否接受「仅修两个问题、把 cgroup race 排除在外」的拆分，以及是否应带上 Tejun 建议的注释。*blocking_issues*：缺 maintainer review；与 `scx_simple`/`scx_sdt` 同类修复需保持策略一致；未纳入的 cgroup race 是否要一并处理需维护者判断。*next_action*：等待 sched_ext 维护者评审；作者可与另文 `scx_simple`/`scx_sdt` 补丁协同推进。

## 效果评估
测试环境为 Linux 7.3（AMD EPYC 9634，168 CPUs，裸机，7.3 树构建；for-next 上仅编译未运行）。

- **patch 1/2（停顿）**：未修复时三次 45s 运行中 pinned 线程分别晚 0.51s/0.57s/0.51s；两补丁（加 race fix）后 90s 运行最多晚 21ms，300s 非 pinned `perf bench sched pipe` 与 `stress-ng --switch/--futex` 下 per-CPU kworker 等待不超过 21ms。
- **patch 1/2 代价**（CPUs 84–167，其它任务在跑；pipe 3 次均值 ops/s；switch 为 10s bogo ops/s；因基准任务限制在 CPUs 84–167，`fcg_enqueue()` 走 FALLBACK_DSQ）：

  | 负载 | fair | unfixed | SCX_ENQ_IMMED | patch 1 |
  |---|---|---|---|---|
  | perf bench sched pipe, pinned to 2 CPUs | 87.9k | 67.1k | 62.5k | 71.0k |
  | perf bench sched pipe | 89.0k | 67.7k | 61.8k | 57.9k |
  | stress-ng --switch 42 | 6.55M | - | 0.29M | 8.75M |

  unpinned pipe 是 patch 1 唯一慢于 SCX_ENQ_IMMED 的用例（56.4k–59.0k 对 59.9k–64.4k ops/s）；hackbench/schbench 在波动内。
- **patch 2/2（cgv_node stash）**：cgroup 建删循环在未修复时 4/4 次第 6 个周期失败；修复后 60s（约 2160 周期）×3 次无错误。systemd 活动触发率未修复 8 次中 4 次，修复后未再出现。

## 我可以参与的点
- **testing**：在 7.3 与 sched_ext/for-next 上用作者复现器（pipe ping-pong + cgroup 建删循环 + systemd 活动）复测两补丁，确认 watchdog 与 `cgv_node stash` 错误均消失。
- **review**：评估 patch 2/2 在 `fcg_cgroup_exit()`/`try_pick_next_cgroup()` 并发下用 `bpf_kptr_xchg` + `bpf_obj_drop` 的正确性，以及是否应把 Tejun 建议的 cgroup race 注释或计数修复作为 follow-up。
- **new_patch**：作者提到可按需发送 `cgrp_enqueued()`/`try_pick_next_cgroup()` 竞态修复或 Tejun 建议的注释，可协助整理验证后发后续 patch。

## 参考链接
- v1 cover（0/2）: https://lore.kernel.org/all/20261216200145.99303-1-alizademhdi@gmail.com/
- patch 1/2: https://lore.kernel.org/all/20261216200145.99303-2-alizademhdi@gmail.com/
- patch 2/2: https://lore.kernel.org/all/20261216200145.99303-3-alizademhdi@gmail.com/
- Andrea 对 sync 唤醒处理方式的建议: https://lore.kernel.org/all/axLiLhjAB9KwpVjp@gpd4/
- Tao Cui 的 flatcg race 补丁: https://lore.kernel.org/all/20261112130934.563321-6-cui.tao@linux.dev/
- 相关 scx_simple/scx_sdt 修复（另文）: https://lore.kernel.org/all/20261216200009.99151-1-alizademhdi@gmail.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261217-006
date: '2026-12-17'
subject: "tools/sched_ext: scx_flatcg: Fix a sync wakeup stall and a cgv_node stash error"
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: "<20261216200145.99303-1-alizademhdi@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261216200145.99303-1-alizademhdi@gmail.com/"
authors: [Mahdi Alizadeh]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261216200145.99303-1-alizademhdi@gmail.com>"
    date: '2026-12-16'
    summary: "2 补丁：fcg_select_cpu 清除 SCX_WAKE_SYNC 修 local DSQ 停顿；fcg_cgroup_exit 释放 cgv_node_stash 中的 kptr 并在 init 丢弃复用元素中的残留 node"
    review_outcome: "刚发出，暂无 review；Tejun 此前建议 cgroup race 加注释、未纳入本系列"
upstream_commit: null
fixes_commit: "a4103eacc2ab"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "缺 sched_ext 维护者 review"
    - "与 scx_simple/scx_sdt 同类修复需保持策略一致"
    - "未纳入的 cgroup race 是否需一并处理/加注释待维护者判断"
  next_action: "等待 sched_ext 维护者评审；与 scx_simple/scx_sdt 补丁协同推进"
contribution_opportunities:
  - kind: testing
    description: "在 7.3 与 for-next 上用 pipe ping-pong、cgroup 建删循环与 systemd 活动复测两补丁"
  - kind: review
    description: "评估 fcg_cgroup_exit/fcg_cgroup_init 的 bpf_kptr_xchg/bpf_obj_drop 在并发下的正确性及 cgroup race 注释需求"
  - kind: new_patch
    description: "协助整理 cgrp_enqueued/try_pick_next_cgroup 竞态修复或 Tejun 建议的注释作为 follow-up"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [sched_ext, hang]
---
