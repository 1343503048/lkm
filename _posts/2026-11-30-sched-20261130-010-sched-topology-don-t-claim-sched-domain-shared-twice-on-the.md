---
id: sched-20261130-010
date: '2026-11-30'
subject: 'sched/topology: don''t claim sched_domain_shared twice on the same domain'
subsystem: sched
type: fix
status: merged_tip
severity: medium
thread_root_msgid: <20260810-b4-sched_shared_leak-v1-1-3eacd249d0a3@debian.org>
lore_url: https://lore.kernel.org/all/179570766806.92412.520239026073811401.tip-bot2@tip-bot2/
authors:
- Breno Leitao
maintainers_involved:
- Peter Zijlstra
current_version: v1
patch_series:
- version: v1
  msgid: <20260810-b4-sched_shared_leak-v1-1-3eacd249d0a3@debian.org>
  date: '2026-08-10'
  summary: 仅在域尚无 sd->shared 时才为 LLC 域 claim sched_domain_shared，避免同一域被 claim 两次导致
    32 字节对象泄漏
  review_outcome: André Draszik 在 Pixel 10 Pro 上 Tested-by；11-26 合入 tip/sched/urgent；11-30
    K Prateek 给 Tested-by 并建议 early return 形式与补 Closes
upstream_commit: 40fddc398878c2cf661b7f16d783bfc5b0000642
fixes_commit: null
merged_branch: tip/sched/urgent
merge_assessment:
  likelihood: merged
  blocking_issues: []
  next_action: 无（已合入 tip/sched/urgent 并随 pull 进入主线）
contribution_opportunities:
- kind: review
  description: 若后续按 K Prateek 建议把判重移入 init_sched_domain_shared 作为 early return，可审阅覆盖场景
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261126-017
tags:
- topology
- arm64
title: 'sched/topology: don''t claim sched_domain_shared twice on the same domain'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-017-sched-topology-don-t-claim-sched-domain-shared-twice-on-the.html">sched-20261126-017</a>：Breno Leitao 修 `build_sched_domains()` 中一个 `sched_domain_shared` 重复 claim 导致的内存泄漏：非对称容量路径在最低的 `SD_ASYM_CPUCAPACITY_FULL` 祖先上 claim 了一个 `sched_domain_shared`，随后又无条件为最顶层 `SD_SHARE_LLC` 域 claim 一个；当两者是同一个 sched_domain（例如单 LLC 跨越不同 capacity 的 arm64 机器）时，`init_sched_domain_shared()` 在同一域上跑两次，第二次覆盖 `sd->shared` 而不释放第一次的引用，asym blob 的 refcount 等于 CPU 数且无人指向，`claim_allocations()` 因 refcount 非零清掉 per-CPU 槽、`__sds_free()` 也不回收——每次 `build_sched_domains()` 泄漏一个 32 字节对象（kmemleak 可见）。修复只在域尚无 shared 对象时才为 LLC 域 claim。当日 André Draszik 在 Pixel 10 Pro（Tensor G5，8 个非对称 CPU 共享单 LLC）上给出 `Tested-by` 确认修复；tip-bot2 宣布该提交已合入 **tip/sched/urgent**（commit `40fddc398878c2cf661b7f16d783bfc5b0000642`，Peter Zijlstra 提交）。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-010-sched-topology-don-t-claim-sched-domain-shared-twice-on-the.html">sched-20261130-010</a>（今天）：**合入后收到 K Prateek Nayak 的 `Tested-by` 与两点建议**——他更倾向于把判重做成 `init_sched_domain_shared()` 里的 early return（「but this works too」），并建议补一条 `Closes:` 指向原始报告链接（`https://lore.kernel.org/lkml/akeMbyZGmbjWSZqp@gmail.com/`）以备记录。补丁已在 tip/sched/urgent，本日无代码变更。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-017-sched-topology-don-t-claim-sched-domain-shared-twice-on-the.html">sched-20261126-017</a>）`build_sched_domains()` 的路径：

1. 非对称容量路径（asym path）在最低的 `SD_ASYM_CPUCAPACITY_FULL` 祖先上 claim 一个 `sched_domain_shared` 对象（带 `SD_ASYM_CPUCAPACITY` 的 alloc flag）；
2. 之后又**无条件**为最顶层的 `SD_SHARE_LLC` 域 claim 一个。

当这两个是同一个 sched_domain 时（例如单 LLC 跨越不同 capacity 的 arm64 机器：一个 MC 域覆盖全部 CPU，同时带 `SD_SHARE_LLC` 与 `SD_ASYM_CPUCAPACITY_FULL`），`init_sched_domain_shared()` 会在同一域上执行两次：第二次覆盖 `sd->shared`，却不 drop 第一次拿到的引用，于是 asym blob 的 refcount 等于 CPU 数、没有任何指针指向它；`claim_allocations()` 看到非零 refcount 就清掉 per-CPU 槽，`__sds_free()` 也就不会回收它，对象泄漏。

kmemleak 报告（每次 `build_sched_domains()` 一个 32 字节对象，来自 tip 提交信息）：

```
unreferenced object 0xffff0000c02432a0 (size 32):
  comm "swapper/0", pid 1, jiffies 4294667436
  backtrace (crc f4478cb7):
    kmemleak_alloc+0x44/0xd8
    __kmalloc_cache_node_noprof+0x344/0x5d0
    build_sched_domains+0x2f8/0x2110
    sched_init_domains+0xec/0x160
    sched_init_smp+0x48/0x108
    kernel_init_freeable+0x1cc/0x2b8
```

作者复现环境：QEMU/virtme-ng on arm64，两个 capacity 档（`capacity-dmips-mhz` 0x400 用于 cpu0-3、0x200 用于 cpu4-7），MC 域横跨全部 CPU 且同时带 `SD_SHARE_LLC` 与 `SD_ASYM_CPUCAPACITY_FULL`。

## 技术方案

修复（`sched/topology.c`，tip commit 正文）：

> Only claim a shared object for the LLC domain when the domain does not already have one. sd_init() zero initialises sd->shared for every domain it builds, so a non-NULL sd->shared here means the asym path already claimed this very domain. Cache aware scheduling still finds a shared object on sd_llc, the same one, covering the same span.

即给「为 LLC 域 claim shared 对象」加一个 `sd->shared == NULL` 的前置判断；由于 `sd_init()` 对每个域都把 `sd->shared` 零初始化，此处非 NULL 就意味着非对称容量路径已经为该域 claim 过。Cache-aware scheduling 在 `sd_llc` 上仍能找到 shared 对象（同一个、覆盖相同 span），功能不变。未提及被放弃的备选方案。

今日 K Prateek 的评论只涉及实现风格/记录完整性：建议把判重放进 `init_sched_domain_shared()` 作为 early return（「I would prefer pushing that as an early return into init_sched_domain_shared() but this works too」），并建议添加 `Closes:` 标签指向 `https://lore.kernel.org/lkml/akeMbyZGmbjWSZqp@gmail.com/`。

## 版本演进与当前进展

*current_version: v1（2026-08-10，作者 AuthorDate；`<20260810-b4-sched_shared_leak-v1-1-3eacd249d0a3@debian.org>`）*。

- 2026-08-10：补丁发出（v1）。
- 2026-11-23（next 基线）：André Draszik 在 Pixel 10 Pro 上仍能命中该 kmemleak，验证补丁可消除。
- 2026-11-26：André Draszik 给出 `Tested-by`；tip-bot2 宣布提交 `40fddc398878c2cf661b7f16d783bfc5b0000642` 已合入 `sched/urgent`（Committer: Peter Zijlstra，CommitterDate: Thu, 26 Nov 2026 16:37:18 +01:00）。
- **2026-11-30（今天）**：K Prateek Nayak 补充 `Tested-by`，提出 early-return 风格偏好与补 `Closes:` 的建议；补丁已合入，无代码改动。

## Maintainer 意见与讨论焦点

- **André Draszik（Linaro）**：`Tested-by`——在 Pixel 10 Pro（Google Tensor G5 / arm64，8 个非对称 CPU 共享单 LLC）上确认 next-20261123 仍能命中完全相同的 kmemleak，打补丁后 boot 与 hotplug rebuild 均 0 leak。
- **K Prateek Nayak（AMD）**：今日给 `Tested-by: K Prateek Nayak <kprateek.nayak@amd.com>`；偏好把判重写成 `init_sched_domain_shared()` 的 early return（但认可当前 `sd->shared == NULL` 检查也可工作）；建议补充 `Closes:` 链接记录原报告。
- **Peter Zijlstra（sched 维护者）**：作为 committer 将提交合入 `tip/sched/urgent`；无额外讨论文字。
- 无争议、无 NAK；今日反馈均为非阻塞建议。

## 合入评估

*likelihood=merged*。提交已合入 `tip/sched/urgent`（commit `40fddc398878c2cf661b7f16d783bfc5b0000642`），拥有 Pixel 10 Pro 与今日 K Prateek 两方 `Tested-by`；后续走常规 tip → Linus 主线（并已进入 11-29 的 `sched-urgent-2026-11-29` pull → 11-30 已被 Linus 合并，与本日 GIT PULL 文章一致）。*merged_branch=tip/sched/urgent*。*blocking_issues*：无。*next_action*：无（已合入）；K Prateek 的 early-return 偏好可在后续拓扑清理中考虑，不必为此回退已合入提交。

## 效果评估

- 定量效果：kmemleak 报告中每次 `build_sched_domains()` 泄漏 1 个 32 字节对象（asym blob refcount = CPU 数）；打补丁后在 Pixel 10 Pro 上 boot 与 CPU hotplug rebuild 均 0 leak（André Draszik 实测）。
- K Prateek 的 `Tested-by` 未在邮件正文附数据，仅表示测试通过。无性能数据。

## 我可以参与的点

- 当前阶段暂无明显参与空间，补丁已合入 tip/sched/urgent 并将随 pull 进主线；若手头有单 LLC 跨多 capacity 的 arm64 设备，可补充热插拔压测下的 kmemleak 回归确认。
- **review**：若后续有人按 K Prateek 建议把判重移到 `init_sched_domain_shared()`，可审阅 early return 是否覆盖 `sd->shared` 已由其它路径分配的场景。
- **new_patch**：补 `Closes:` 标签需由原作者在后续 rebase/维护时处理，外部贡献者可协助提供原始报告链接确认。

## 参考链接

- André Draszik 的 Tested-by: https://lore.kernel.org/all/f8cc38f1e2b6f4ca5d8f504b100c41d11fc25f76.camel@linaro.org/
- tip-bot2 合入通知: https://lore.kernel.org/all/179570766806.92412.520239026073811401.tip-bot2@tip-bot2/
- 原始补丁: https://lore.kernel.org/all/20260810-b4-sched_shared_leak-v1-1-3eacd249d0a3@debian.org/
- K Prateek Nayak Tested-by 与建议（今天）: https://lore.kernel.org/all/ba8ca63d-c8db-4922-9cb7-480d2958cbb9@amd.com/
- K Prateek 建议补的 Closes 链接: https://lore.kernel.org/all/akeMbyZGmbjWSZqp@gmail.com/
