---
id: sched-20261218-006
date: 2026-12-18
subject: 'rwsem: priority boost for holders blocking high-priority waiters'
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: <20261217170850.3003141-1-penghuang@google.com>
lore_url: https://lore.kernel.org/all/20261217170850.3003141-1-penghuang@google.com/
authors:
- Peng Huang
maintainers_involved: []
current_version: v3
patch_series:
- version: v2
  msgid: <20261201062738.1047159-1-penghuang@google.com>
  date: 2026-12-01
  summary: boost 限定 fair load weight、sem->count 打包 waiter 优先级、KUnit 扩展
  review_outcome: Christoph Hellwig 提出 disown/own 读交接；无维护者对路线表态
- version: v3
  msgid: <20261217170850.3003141-1-penghuang@google.com>
  date: 2026-12-18
  summary: disown/own + btrfs 接入、cacheline 对齐、sticky static key、waiter 重算封顶、完整成本数据与四个设计问题
  review_outcome: 当日无评审回复
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - cover 四个设计问题全部开放（路线、范围、存储、PEL 归属）
  - 无任何 Reviewed-by，需 locking 与 sched 双侧认可
  next_action: 等待 rwsem/sched 维护者对路线问题表态后继续迭代
contribution_opportunities:
- kind: discussion
  description: 回应 cover 的四个开放设计问题（等 PE vs 接受 weight boost 等）
- kind: testing
  description: 在真实 x86 硬件补测（cover 自述 QEMU TCG 未按真实速度测、tick 扫描未单独量化）
generated_at: '2026-12-19T15:30:00'
source_email_count: 6
related_articles:
- sched-20261201-011
tags:
- cfs
- eevdf
title: 'rwsem: priority boost for holders blocking high-priority waiters'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/20/sched-20261120-013-sched-boost-rwsem-holders-with-contended-high-priority-waite.html">sched-20261120-013</a>：Peng Huang（Google）发 RFC 3 补丁系列：跟踪每任务持有的 rw_semaphore 与每把 rwsem 的最高优先级 waiter，对「持锁且被高优先级 waiter 竞争」的 fair 任务临时提升 priority 与 EEVDF weight，缓解 rwsem 优先级反转；纯 RFC、无维护者表态。
- <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-011-sched-fair-boost-rwsem-holders-with-contended-high-priority.html">sched-20261201-011</a>：系列扩为 **RFC v2（6 补丁）**：boost 限定 fair 类（`p->rwsem_boost.prio` 喂 `set_load_weight()`、封顶 nice -20、不碰 PI）；tick 扫描 `rq->rwsem_holders` 最多 16 个；KUnit 16 case；pinned-CPU A/B 反转测试（nice -10 writer 约 2s → 40ms）。当日无评审。
- <a class="article-ref" href="/lkm/2026/12/18/sched-20261218-006-rwsem-priority-boost-for-holders-blocking-high-priority-wa.html">sched-20261218-006</a>（今天）：**RFC v3（6 补丁）发出**：新增 `rwsem_disown_read()/rwsem_own_read()` 跨任务读锁交接（Christoph Hellwig 意见）、btrfs io_uring 编码读接入、`sem->count` 打包 top waiter 优先级、cacheline 对齐与 sticky static key 使 `rwsem_sched_boost=0` 时 CFS 热路径零开销；cover 给出完整收益/成本数据与四个设计问题。当日无评审回复。

## 背景与问题

高优先级线程（UI/render）在共享 rwsem（mmap_lock、i_rwsem）上可被低优先级或 SCHED_IDLE 读者阻塞几十到几百毫秒。PREEMPT_RT 之外 rwsem 无 PI、Proxy Execution 只覆盖 mutex、读持有者匿名——服务器（`/proc/pid/cmdline`、后台 MADV_COLD）与手机（nice -10 UI vs 后台 MADV_PAGEOUT 在小核，问题发现地）都受影响。

## 技术方案

RFC v3 六补丁（14 文件 +2890/−61，含 1619 行 KUnit，base `tip/sched/core 74ce3843347b`）：

- 1/6 `locking/rwsem: Track held rwsems per task`：`task_struct` 内 cacheline 对齐的至多 4 个 rwsem 原始指针槽（+64B/task，无原子操作）+ `rwsem_disown_read()/rwsem_own_read()` 跨任务交接（btrfs io_uring 编码读用）。
- 2/6 `btrfs: Use rwsem_disown_read()/rwsem_own_read() for io_uring reads`。
- 3/6 `locking/rwsem: Publish the top waiter priority`：把 top waiter 优先级打包进 `sem->count` bits 3..8（`struct rw_semaphore` 不增长；32 位上读者计数少 1 位，仍 > PID_MAX_LIMIT）。
- 4/6 `sched: Apply rwsem holder boost to the fair load weight`：`set_load_weight()` 应用 boost（`p->prio` 与 PI 不动）；`CONFIG_RWSEM_SCHED_BOOST` opt-in，boot 参数 `rwsem_sched_boost=0`，sticky static key（`rwsem_boost_used_key`）保证关闭时 CFS 热路径完全不受影响（`struct cfs_rq` 现有 padding 放 `rwsem_holders`，+0B/rq）。
- 5/6 `sched/fair: Boost rwsem holders with contended high-priority waiters`：入队/抢占/tick 时重查 queued holders；unlock 时撤销；`rwsem_waiter_prio_recalc_delta()` 上限 64 waiter + O(1) 前缀检查；处理 Proxy Execution donor 与 delayed dequeue。
- 6/6 `locking/rwsem: Add KUnit tests`（16 case / 20 test，含 Proxy Execution blocked-donor 测试）。

已知限制（cover 自述）：weight 不是 PI——只帮 runnable 持锁者（I/O 阻塞者无效，queued holder 最多等一个 tick）；每任务至多 4 把 rwsem；waiter 优先级在入队时采样（rwsem→rwsem 可传播，跨 mutex/futex 不行）；FAIR_GROUP_SCHED 下 boost 留在 cgroup 份额内；PE 下 fair 任务只在其下次入队/抢占时被关联。

cover 明确列出四个待社区裁决的设计问题：per-task 跟踪+weight boost 是否可接受（还是等 PE 覆盖 rwsem）；只跟踪读者还是读写都跟踪；原始指针槽 vs 哈希表；`set_load_weight()`（留 cgroup 份额、动 PELT）vs flattened EEVDF weight 下限（跨 cgroup、跳过 PELT）。

## 版本演进与当前进展

*current_version: v3（RFC，2026-12-18 01:08，`<20261217170850.3003141-1-penghuang@google.com>`）*

- v2→v3：加 disown/own 读交接并转换 btrfs（Christoph Hellwig）；cacheline 对齐 + sticky static key；waiter prio 重算封顶与合并发布点；boost_slot 缓存跳过无关内层解锁；`calc_load_weight()` 单次 cgroup 层级遍历；KUnit 加固（disown/own 覆盖、KCSAN 清洁、PE 测试、HZ=100 边界）。作者按 generated-content 政策披露 LLM（Gemini）辅助起草代码/changelog/KUnit/本信并做 refactoring/test pass，本人逐行审改并负责。

## Maintainer 意见与讨论焦点

12-18 当天无任何评审回复（发出于凌晨 1 点）。此前：v2 曾有 Christoph Hellwig 的 disown/own 意见（已在 v3 落实）。cover 的四个设计问题无人应答——尤其是「是否等 Proxy Execution 覆盖 rwsem」这一根本路线问题。

## 合入评估

*likelihood=unknown*。RFC v3 无维护者表态；四个设计问题全部开放；方案横跨 kernel/locking 与 kernel/sched/fair（+405 行 fair.c），需要 rwsem 维护者（Peter/Waiman）与 sched 侧双重认可，且与 Proxy Execution 的路线选择存在根本性关联。*blocking_issues*：设计问题 1-4 全部待裁定；无任何 Reviewed-by。*next_action*：等待 rwsem/sched 维护者对「weight boost vs 等 PE」表态；在此之前系列停在 RFC。*status=rfc*。

## 效果评估

cover 的数据（v2 实测，v3 无重测声明）：

- 高优先级 writer 平均等待延迟：KUnit UML（nice +19 读者 + 4 nice 0 hog vs nice -10 writer）1813 → 50 ms（-97.2%）；QEMU x86_64 -smp 4 TCG mmap_lock 445.8 → 8.7 ms（-98.1%，max 14.9ms，0/200 超 16ms）；ARM64 手机（6.18 回移）46.95 → 8.89 ms（unpinned，-81.1%）、229.5 → 19.4 ms（mid-pinned，-91.5%）。
- 成本：UML 无竞争快路径 read 16.9 → 20.2 ns/op（boost=0→1）；QEMU madvise +2.4%、mprotect +1.4%；等优先级竞争 -4.3% mean；ARM64 hackbench boot +6.6%（稳定后 -8.7%）；浏览器冷启动 +2.4%（p=0.45，不显著）。
- 限制数据：浏览器场景 91-96% 的反转时间在 D 态（I/O）——weight boost 无能为力，与作者自述限制一致。

## 我可以参与的点

- kind: discussion — cover 的四个设计问题（尤其「等 PE 覆盖 rwsem 还是接受 per-task 跟踪」与「`set_load_weight()` vs EEVDF flattened weight 下限」）当前零回复，是有实质技术含量的可参与讨论点。
- kind: testing — cover 自述「tick 扫描未单独测量」「x86-64 QEMU TCG 未经真实速度测试」；在真实 x86 服务器 + 大规模 mmap_lock 负载下补测是明确缺口。

## 参考链接

- lore thread: https://lore.kernel.org/all/20261217170850.3003141-1-penghuang@google.com/
- v2: https://lore.kernel.org/all/20261201062738.1047159-1-penghuang@google.com/
- v1: https://lore.kernel.org/all/20261119224954.196990-1-penghuang@google.com/
- 相关旧文: <a class="article-ref" href="/lkm/2026/12/01/sched-20261201-011-sched-fair-boost-rwsem-holders-with-contended-high-priority.html">sched-20261201-011</a>（v2）
- tip-bot commit: 未获取到
