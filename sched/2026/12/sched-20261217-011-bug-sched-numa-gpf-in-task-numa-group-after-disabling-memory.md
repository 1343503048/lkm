# [BUG] sched/numa: GPF in task_numa_group after disabling memory tiering

## TL;DR
samera liu 报告一个 x86-64 KVM host 上 `task_numa_group()` 的 general protection fault：在基于 Linux 6.6 的 vendor 内核（下行含 DAMOS migration 实现）上，把 `kernel.numa_balancing` 从 3 改为 1（关闭 memory tiering）时，两个仍生效的 DAMOS migrate_hot scheme 正把 DRAM 0/1 与 CXL node 2 之间迁移；作者结合 oops 与主线 `db76e4b3b62c` 源码提出假设——`folio_migrate_flags()` 只在 `NUMA_BALANCING_MEMORY_TIERING` 置位时跨层清除 cpupid，而 DAMOS 的 `migrate_pages()` 不经过 `should_numa_migrate_memory()`，慢层 folio 的旧 cpupid 随后在 DRAM 的 hint fault 中被 `task_numa_fault()` 误判为有效并传入 `task_numa_group()`。SJ Park 指出任何独立于 `should_numa_migrate_memory()` 的 `migrate_pages()` 调用者（如 `move_pages()` 系统调用）理论上都适用，建议用它复现验证；报告者同意并计划在未修改上游复现后回报。

## 背景与问题
报告环境与条件：

- 平台：x86-64 KVM host，vendor 内核 `6.6.0-145.1.24.161.sfc.7.0.3.0068.sf6.x86_64 #27`（含下行 DAMOS migration 实现）。
- 触发操作：`kernel.numa_balancing` 从 3 改为 1，同时保留两个 `migrate_hot` DAMOS scheme（目标为从 CXL node 2 迁移到 DRAM notes 0 和 1）。
- 症状（节选 oops）：

```
general protection fault, probably for non-canonical address
0xf4a60000f1ae: 0000 [#1] SMP NOPTI
CPU: 24 PID: 348683 Comm: CPU 2/KVM ...
RIP: 0010:task_numa_group+0x50/0x2b0
...
RAX: 0000f4a60000e78e RBX: 00000000001454bc
RSI: 00000000001454bc RBP: 0000000000001454
Call Trace:
 task_numa_fault+0x1de/0x310
 do_numa_page+0x2ad/0x490
 __handle_mm_fault+0x2ec/0x810
 ...
 __get_user_pages+0x16c/0x500
 hva_to_pfn_slow+0x64/0x140 [kvm]
 ...
```

- 故障分析：+0x50 处指令为 `xor 0xa20(%rax),%ebx`，读地址 `RAX + 0xa20 = 0xf4a60000f1ae` 与报告地址一致，符合加载 `cpu_rq(cpu)->curr` 后的 PID 检查；按 cpupid 布局 `(0x1454bc >> 8) & 0x1fff = 0x1454`（5204）与 RBP 相符（前序查找索引），CPU 24 正在执行。
- 作者对主线 `db76e4b3b62c` 的源码审查给出可能路径：
  1. `folio_migrate_flags()` in `mm/migrate.c` 只在迁移时 `NUMA_BALANCING_MEMORY_TIERING` 仍置位时才跨层重置 cpupid；
  2. DAMOS 可独立于 `should_numa_migrate_memory()` 调用 `migrate_pages()`，因此慢层 folio 可能在正常 NUMA balancing 替换其时间戳之前被迁走；
  3. `task_numa_fault()` in `kernel/sched/fair.c` 只对非 top-tier `mem_node` 检查 `cpupid_valid()`，随后 DRAM 上的 hint fault 可能把陈旧 cpupid 传给 `task_numa_group()`。
- 作者明确：没有 per-folio trace 把出错页关联到 DAMOS，也未在 fault 时确认 `mem_node`；上述迁移序列是**假设**；未在未修改上游复现崩溃，也未测试上游修复。作者使用 OpenAI Codex 辅助源码比较与起草（文中披露）。

## 技术方案
本线程是 bug report + 根因假设讨论，今日**尚无补丁**。作者提出的方向性问题：

- 是否应在 slow-to-fast 的迁移上清除 cpupid，即使当前 memory tiering 已关闭（即在 `folio_migrate_flags()` 不依赖 `NUMA_BALANCING_MEMORY_TIERING` 置位）？
- 是否还有其它路径应在 scheduler 使用 cpupid 之前使其失效？
- 引用了此前关于 cpupid 检查的讨论：`20260320092251.1290207-1-donettom@linux.ibm.com`。

SJ Park 的回复进一步把理论适用范围扩展到任何不经过 `should_numa_migrate_memory()` 的 `migrate_pages()` 调用者（如 `move_pages()` 系统调用），并建议用 `move_pages()` 在没有下游 DAMOS 修改的上游内核上尝试复现，以验证理论。报告者 samera liu 确认理解一致，计划在未修改上游用 `move_pages()` 复现，有结果再回报。

## 版本演进与当前进展
*current_version: 无补丁（bug report v1，2026-12-17）*。

- 2026-12-17 11:15（samera liu）：发出 bug report 与 oops/假设（`<CAPPqa9=kRy7uJhAeMC+3G23nPgEfaf1+Fr4xEip=fh0bQffhUA@mail.gmail.com>`）。
- 2026-12-17 13:09（SJ Park）：确认理论同样适用于其它 `migrate_pages()` 调用者，建议以 `move_pages()` 复现。
- 2026-12-17 19:22（samera liu）：同意，将在未修改上游用 `move_pages()` 复现并回报结果。
- 尚无上游补丁或修复；尚未确认主线可复现。

## Maintainer 意见与讨论焦点
- **samera liu（报告者）**：给出 oops、寄存器/cpupid 推导与主线源码路径假设；明确未确认 `mem_node`、未复现上游；询问是否应在 tiering 关闭时仍清除 slow-to-fast 迁移的 cpupid。
- **SJ Park（kernel 社区，回复者）**：认为若理论成立，问题不仅限 DAMOS，还包括 `move_pages()` 等所有不经过 `should_numa_migrate_memory()` 的 `migrate_pages()` 调用者；建议用 `move_pages()` 在上游复现以证明理论。
- **sched/numa 维护者（Peter Zijlstra / Ingo Molnar / Raghavendra K T 等）**：今日缓存未见回复；无 NAK。
- 未决焦点：根因尚未确认（fault 页是否真的来自 DAMOS 跨层迁移、fault 时 `mem_node` 是什么），以及若假设成立修复应放在 `folio_migrate_flags()`（无条件跨层清 cpupid）还是 `task_numa_fault()` 的 cpupid 有效性检查。

## 合入评估
*likelihood=unknown*。当前只是基于 vendor 6.6 内核 oops 的根因假设，尚未在上游复现，也无补丁；无法判断合入路径与时间。*blocking_issues*：① 缺少出错页与 DAMOS 迁移的关联证据及 fault 时 `mem_node`；② 未在未修改上游复现；③ 未确认受影响的 cpupid 检查路径与正确修复位置（`folio_migrate_flags()` vs `task_numa_fault()`）。*next_action*：报告者按 SJ Park 建议用 `move_pages()` 在未修改上游复现并回报；若复现成立，需要 sched/numa 与 mm 维护者决定修复点并补测试。

## 效果评估
无性能数据。报告给出 oops 地址、寄存器与 cpupid 索引推导，以及假设的源码路径，但未量化复现次数或影响范围；属正确性/崩溃类 bug 报告，尚未有修复效果可评。

## 我可以参与的点
- **testing**：在未修改上游内核（含 `kernel.numa_balancing=1`、memory tiering 关闭、CXL/多节点环境）上用 `move_pages()` 或 `migrate_pages()` 构造跨层迁移后对 DRAM 页的 NUMA hint fault，尝试复现 GPF 并抓取 per-folio trace 确认 `mem_node` 与 cpupid 来源。
- **review**：分析 `folio_migrate_flags()`、`should_numa_migrate_memory()` 与 `task_numa_fault()` 对 `cpupid_valid()` 的检查逻辑，提出最小修复方案（无条件跨层清 cpupid 或加强 fault 侧校验）。
- **discussion**：在列表上协助明确该问题是否属于上游缺陷、是否需要 `Fixes:`/`Cc: stable`，并追踪报告者的 `move_pages()` 复现结果。

## 参考链接
- bug 报告（今日）: https://lore.kernel.org/all/CAPPqa9=kRy7uJhAeMC+3G23nPgEfaf1+Fr4xEip=fh0bQffhUA@mail.gmail.com/
- SJ Park 回复（今日）: https://lore.kernel.org/all/20261217050948.160703-1-sj@kernel.org/
- samera liu 再回复（今日）: https://lore.kernel.org/all/CAPPqa9=dxMs-v82Ywu2aM_HOV6Ji+RH+OB4V69TH5r7BTz+T2w@mail.gmail.com/
- 作者引用的相关 cpupid 讨论: https://lore.kernel.org/all/20260320092251.1290207-1-donettom@linux.ibm.com/
- 修复补丁: 未获取到（尚无补丁）
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261217-011
date: '2026-12-17'
subject: "[BUG] sched/numa: GPF in task_numa_group after disabling memory tiering"
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: "<CAPPqa9=kRy7uJhAeMC+3G23nPgEfaf1+Fr4xEip=fh0bQffhUA@mail.gmail.com>"
lore_url: "https://lore.kernel.org/all/CAPPqa9=kRy7uJhAeMC+3G23nPgEfaf1+Fr4xEip=fh0bQffhUA@mail.gmail.com/"
authors: [Samera Liu]
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "缺少出错页与 DAMOS 迁移的关联证据及 fault 时 mem_node"
    - "未在未修改上游内核复现"
    - "修复位置未定（folio_migrate_flags 无条件清 cpupid vs task_numa_fault 校验）"
  next_action: "报告者用 move_pages() 在未修改上游复现并回报；复现后由 sched/numa 与 mm 维护者确定修复点"
contribution_opportunities:
  - kind: testing
    description: "在未修改上游用 move_pages()/migrate_pages() 构造跨层迁移后 DRAM hint fault，尝试复现 GPF 并抓 per-folio trace"
  - kind: review
    description: "分析 folio_migrate_flags/should_numa_migrate_memory/task_numa_fault 的 cpupid 检查并提出最小修复"
  - kind: discussion
    description: "协助确认是否上游缺陷、Fixes/Cc stable 需求，并追踪 move_pages 复现结果"
generated_at: "2026-12-17T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [numa_balancing, crash, x86]
---
