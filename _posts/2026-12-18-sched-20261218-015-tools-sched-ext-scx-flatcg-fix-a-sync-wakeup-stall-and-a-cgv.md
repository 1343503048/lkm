---
id: sched-20261218-015
date: 2026-12-18
subject: 'tools/sched_ext: scx_flatcg: Fix a sync wakeup stall and a cgv_node stash
  error'
subsystem: sched
type: bug
status: under_review
severity: high
thread_root_msgid: <20261216200145.99303-1-alizademhdi@gmail.com>
lore_url: https://lore.kernel.org/all/20261216200145.99303-1-alizademhdi@gmail.com/
authors:
- Mahdi Alizadeh
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261216200145.99303-1-alizademhdi@gmail.com>
  date: 2026-12-16
  summary: 2 补丁：fcg_select_cpu 清 SCX_WAKE_SYNC；cgroup exit 释放 cgv_node stash kptr
  review_outcome: 12-18 Tao Cui 给 1/2 Reviewed-by+Tested-by（28.5→5.8ms）；对 2/2 提 xchg
    复用竞态质疑，作者未复现、当日未答复
upstream_commit: null
fixes_commit: a3a81d247651
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - patch 2 的 stash 复用竞态质疑待作者回应
  - 作者预告的 cgroup race 后续修复未发出
  next_action: 作者澄清竞态（或加防复用保护）后经 sched_ext 树收取
contribution_opportunities:
- kind: review
  description: 分析 try_pick_next_cgroup 与 fcg_cgroup_exit 的 xchg 时序，定论 Tao 的竞态质疑
- kind: extend
  description: 跟随作者预告的 cgroup race 修复线索补防御性后续补丁
generated_at: '2026-12-19T15:30:00'
source_email_count: 4
related_articles:
- sched-20261217-006
tags:
- sched_ext
- hang
title: 'tools/sched_ext: scx_flatcg: Fix a sync wakeup stall and a cgv_node stash
  error'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-006-tools-sched-ext-scx-flatcg-fix-a-sync-wakeup-stall-and-a-cgv.html">sched-20261217-006</a>：Mahdi Alizadeh 的 2 补丁系列修 `scx_flatcg` 的两个问题：① `SCX_WAKE_SYNC` 唤醒停顿（唤醒任务插入运行中 waker 的 CPU local DSQ，`ops.dispatch()` 不再被调、pin 在该 CPU 的任务无限等待）；② `cgv_node_stash` 在 cgroup exit 时未释放 kptr，`fcg_cgroup_init()` 复用该 map 元素时触发 `scx_bpf_error`（空 cgroup 创建/删除循环第 6 次稳定复现）。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-015-tools-sched-ext-scx-flatcg-fix-a-sync-wakeup-stall-and-a-cgv.html">sched-20261218-015</a>（今天）：**Tao Cui 完成两枚补丁的 review**：patch 1/2 `Reviewed-by`+`Tested-by`（QEMU 4-vCPU、两任务 pipe ping-pong，1ms sleeper pin 在 waker CPU 上 stock flatcg 最多迟 28.5ms、打两补丁后 5.8ms）；patch 2/2 他**提出一个未被排除的竞态质疑**——`fcg_cgroup_exit()` 运行时 cgroup 本身可能还在（CPU controller 关闭成功），若 stash 元素已被新 cgroup 复用，`try_pick_next_cgroup()` 的 xchg 会把旧节点换回去、仍会命中「unexpected !NULL cgv_node stash」错误；同时确认 mkdir/rmdir 循环 1200 次无退出（stock 数秒内退出）。当日作者未回复。

## 背景与问题

见前文脉络：`scx_flatcg` 的 SYNC 唤醒停顿（与 `scx_simple`/`scx_sdt` 12-17 修复的同源问题）与 `cgv_node_stash` 的 kptr 泄漏（`a3a81d247651` 把 map value 回收改为不取消特殊字段后遗留）。

## 技术方案

两补丁（细节见 <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-006-tools-sched-ext-scx-flatcg-fix-a-sync-wakeup-stall-and-a-cgv.html">sched-20261217-006</a>）：patch 1 在 `fcg_select_cpu()` 清 `SCX_WAKE_SYNC`；patch 2 在 cgroup exit 释放 stash 的 kptr。当日新增信息是 patch 2 的竞态质疑：`fcg_cgroup_exit()`（在 cgroup 还存活时即可运行，Tao 验证 flatcg 运行中关闭 CPU controller 成功）与 `try_pick_next_cgroup()` 对 stash 元素的 xchg 之间，若元素已被复用，旧 cgv_node 会被换回 stash——错误路径并未完全封死。Tao 注明该竞态似乎早于本补丁存在、且自己未能复现。

## 版本演进与当前进展

*current_version: v1（2 补丁系列；12-18 收到 review，无新版本）*

- 12-18：patch 1/2 拿到 `Reviewed-by`+`Tested-by`（Tao Cui）；patch 2/2 获得复现验证（1200 循环存活）但带一个开放竞态问题。

## Maintainer 意见与讨论焦点

- **Tao Cui**：patch 1 review+test（28.5ms→5.8ms）；patch 2 复现验证 + 竞态质疑（`try_pick_next_cgroup()` 的 xchg 与 `fcg_cgroup_exit()` 释放顺序）；问作者「Am I missing some synchronization that rules it out?」。
- Mahdi Alizadeh：当日未回复（12-17 帖内曾说还有 cgroup race 修复未纳入本系列、愿意跟进——Tao 的质疑正指向这一族问题）。
- 未解决：patch 2 的竞态是否真实存在（Tao 未复现、认为早于补丁）；作者此前提到的「cgroup race 修复」尚未发出。

## 合入评估

*likelihood=medium*。patch 1 已有 `Reviewed-by`+`Tested-by` 可直接收取（走 tools/sched_ext，Tejun Heo 管）；patch 2 有 `Tested-by` 级验证但带一个未答复的正确性质疑，合并前应澄清。*blocking_issues*：patch 2 的 xchg 竞态质疑待作者回应；系列作者此前预告的 cgroup race 后续补丁未发。*next_action*：作者答复 Tao 的竞态问题（或补上防复用保护），随后经 sched_ext 树收取两补丁。*status=under_review*。

## 效果评估

Tao Cui 12-18 数据（QEMU 4-vCPU，sched_ext/for-next `8c5152f540fb`，两任务 pipe ping-pong，pin 在 waker CPU 的 1ms sleeper）：

- 延迟：stock flatcg 最多 28.5ms → 两补丁后 5.8ms。
- patch 2 复现：空 cgroup mkdir/rmdir 循环——stock 数秒内 `scx_bpf_error` 退出；带系列 1200 循环仍在跑。

## 我可以参与的点

- kind: review — Tao 的竞态质疑（stash 元素复用 + xchg 顺序）是明确的开放问题；熟悉 BPF kptr/refcount 语义的人可以直接分析 `try_pick_next_cgroup()` 与 `fcg_cgroup_exit()` 的调用时序并回帖，帮助作者定论。
- kind: extend — 作者此前预告的「cgroup race 修复」尚未发出，跟随此线索补一枚防御性修复（如在 exit 路径校验 stash 归属）是自然的后续补丁方向。

## 参考链接

- 系列: https://lore.kernel.org/all/20261216200145.99303-1-alizademhdi@gmail.com/
- Tao 对 1/2 的 review: https://lore.kernel.org/all/6243a59b-6c51-4706-9583-551e3c33e1e8@linux.dev/
- Tao 对 2/2 的质疑: https://lore.kernel.org/all/6385bf21-cc24-413a-86d5-217580ec8144@linux.dev/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-006-tools-sched-ext-scx-flatcg-fix-a-sync-wakeup-stall-and-a-cgv.html">sched-20261217-006</a>、<a class="article-ref" href="/lkm/2026/12/17/sched-20261217-005-tools-sched-ext-scx-simple-scx-sdt-clear-scx-wake-sync-in-se.html">sched-20261217-005</a>（scx_simple/scx_sdt 同源修复）
- tip-bot commit: 未获取到
