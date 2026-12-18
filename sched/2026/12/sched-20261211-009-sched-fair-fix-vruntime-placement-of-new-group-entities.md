# sched/fair: Fix vruntime placement of new group entities

## TL;DR

Chuyi Zhou（ByteDance）发出面向 6.1.y 的稳定分支补丁：CFS 为每个 CPU 分配 group entity 时 `vruntime` 与 `exec_start` 均为 0；当该组内第一个任务在该 CPU 上变为 runnable 时，`enqueue_task_fair()` 以 `ENQUEUE_WAKEUP` 入队该 group entity，而 `exec_start == 0` 使 `entity_is_long_sleeper()` 返回 false；若 wakeup placement base 比 0 超前至少 u64 范围的一半，`max_vruntime()` 的有符号比较会保留组的 0 vruntime，随后组单独运行时 `update_min_vruntime()` 可把 `cfs_rq->min_vruntime` 拉回接近 0，导致跨过该跳变睡眠的任务醒来时 vruntime 远超同伴而饥饿。修法（`kernel/sched/fair.c` 2 行、+2/-1）把 `exec_start == 0` 时的判断改为 `return !entity_is_task(se);`——无执行历史的 group entity 直接放在 wakeup base，而任务（迁移后 `exec_start` 为 0 或 fork 时继承有效 vruntime）保持原比较。作者给出生产 KVM 主机（5.10.200 内核、运行约 657 天）上 cgroup teardown 因 kworker 饥饿而停滞的现场数据与函数级复现；本日只有原补丁与作者补充分析，暂无 maintainer/reviewer 回复。

## 背景与问题

按补丁说明，CFS 为每个 CPU 分配 group entity 时 `vruntime` 与 `exec_start` 都初始化为 0。当组内第一个任务在该 CPU 上变为 runnable，`enqueue_task_fair()` 以 `ENQUEUE_WAKEUP` 入队 group entity：

- `exec_start == 0` 导致 `entity_is_long_sleeper()` 返回 false；
- 如果 wakeup placement base 比 0 超前至少 u64 范围的一半，`max_vruntime()` 里的有符号比较会保留组的 0 vruntime；
- 组单独运行时 `update_min_vruntime()` 可把 `cfs_rq->min_vruntime` 回到接近 0；
- 因该跳变而跨过的一大段休眠任务醒来时，vruntime 会远高于同伴，造成饥饿（starve）。

作者补充的生产现场（`<bbcf379f-74de-4c79-8dff-b42d0b60c07a@bytedance.com>`）：一台运行 5.10.200-based 内核的生产 KVM 主机在 uptime 约 657 天后出现 cgroup teardown 停滞。CPU 29 上 per-CPU worker `kworker/29:1` 已醒来且 runnable，但 vCPU group 持续获得 CPU，teardown 等待该 worker 取得进展。CPU 29 上两个 per-CPU group entity 的 crash 分析值（时间相对快照，`se->vruntime` 为虚拟纳秒）：

```
     Group                  Last ran             se->vruntime
     scanner cgroup         41.34 days earlier         34,370
     init.scope             28.75 days earlier       2.784e17
```

低权重 vCPU group 每执行 1 ns 推进约 256 ns vruntime；两个 last-run 时间之间 12.59 天约对应 2.785e17 virtual ns，与 `rq->cfs.min_vruntime` 在 scanner group 首次于 CPU 29 变为 runnable 时从约 9.8e18 附近移到接近 0、之后再推进的模型吻合（该转折本身由保存的 entity 值推断）。`kworker/29:1` 的 `p->se.vruntime` 约 9.8202e18；当 root `cfs_rq->min_vruntime` 约 8.5e17 时，worker 比 vCPU group 超前约 8.97e18 virtual ns，仍在正 s64 范围内，因此 CFS 保留了 worker 的旧 vruntime 而优先运行 vCPU group；worker 自上次运行估计约 38 天，低于 104 天 long-sleeper cutoff；在低权重 vCPU group 持续需求下，追平约需 406 天。

作者在主机 36 个 CPU 与第二台主机 25 个 CPU 上发现多个 vruntime 超前超过 7e18 virtual ns 的 entity（间隔短于 cutoff）。另在未打补丁的 v6.1.194 上做函数级测试：当 wakeup placement base 达到 2^63 时，`place_entity()` 对新 group 保留 0。该问题由作者借助 verification/testing 发现，并使用 coding agents 辅助写补丁。

## 技术方案

面向 6.1.y 的单补丁（`kernel/sched/fair.c`，+2/-1；base-commit `4560fa720c48d7341a248bbd0d722db71ba6b421`）：

```c
 static inline bool entity_is_long_sleeper(struct sched_entity *se)
 {
 	struct cfs_rq *cfs_rq;
 	u64 sleep_time;
 
+	/* Place a group without execution history at the wakeup base. */
 	if (se->exec_start == 0)
-		return false;
+		return !entity_is_task(se);
 
 	cfs_rq = cfs_rq_of(se);
```

设计取舍与理由（邮件正文）：

- 把组 entity 以 `exec_start` 为 0 的情况视为「long sleeper」直接放在 wakeup base（`return !entity_is_task(se)` 为 true）；
- 任务仍然保留原比较逻辑：任务在迁移后或 fork 时继承有效 vruntime 的情况下也可能出现 `exec_start == 0`，不能简单对所有 `exec_start == 0` 的 entity 都当 long sleeper；
- 作者指出 group entity 固定在它的 CPU 上（"A group entity stays on its CPU."），因此只需要处理「新 group 首次放置」这一场景，防止其把 `rq->cfs.min_vruntime` 拉回接近 0。
- `Fixes: 388c4c1d1212 ("sched/fair: Sanitize vruntime of entity being migrated")`。

## 版本演进与当前进展

*current_version: v1（2026-12-11，`<20261211033238.3256975-1-zhouchuyi@bytedance.com>`，单补丁，面向 6.1.y）*。

- **2026-12-11（今天）**：Chuyi Zhou 发出补丁（含 Signed-off-by）；随后在同线程补充生产 KVM 主机现场分析、函数级测试与统计数据（`<bbcf379f-74de-4c79-8dff-b42d0b60c07a@bytedance.com>`）。本日缓存无 maintainer/reviewer 回复，无新版本。

## Maintainer 意见与讨论焦点

本日缓存暂无维护者或评审者意见（无 Greg KH / Peter Zijlstra / Vincent Guittot 等回复）；作者通过补充邮件给出了现场数据与函数级复现，旨在支持 backport 到 6.1.y 的合理性。无 NAK。潜在讨论点：

- 该修法是否同样适用于主线/其它稳定分支（本补丁基于 6.1.y 的 `base-commit`，且 `Fixes: 388c4c1d1212` 指向的提交在主线也存在，但作者未在本日邮件中说明主线是否已受影响/是否需单独提交主线）；
- 只对 `!entity_is_task(se)` 的特殊处理是否覆盖所有 `exec_start == 0` 的 group 路径（作者论证 group 固定 CPU、任务迁移/fork 保持原逻辑，但未附更多路径分析）。

## 合入评估

*likelihood=medium*。修复目标明确、改动仅 2 行 +2/-1，且作者提供了高度具体的生产现场（657 天 uptime、36/25 个 CPU 出现超前 entity、kworker 被饿约 406 天模型）与函数级复现，理由充分；但本日无任何 stable/sched 维护者 review，且属于 6.1.y 稳定分支补丁，是否同时需要主线修复、以及与 `388c4c1d1212` 相关的其它分支是否需要 backport 尚未明确。*blocking_issues*：① 暂无 maintainer review/ack；② 主线与其它稳定分支是否需同步修复未说明；③ 现场数据为事后 crash 分析推断（作者明确「The transition itself is inferred from the saved entity values」），缺少可重复的触发脚本（仅有函数级测试描述）。*next_action*：等待 6.1.y stable 维护者与 sched 维护者评审；作者可补充主线是否受影响及可复现测试；被接受后按 stable 规则回合。

## 效果评估

正确性修复，无 benchmark 数字。作者给出的量化证据：

- 生产 KVM 主机（5.10.200、约 657 天 uptime）CPU 29 上：scanner cgroup 上次运行 41.34 天前、`se->vruntime` 34,370；init.scope 上次运行 28.75 天前、`se->vruntime` 2.784e17；kworker/29:1 的 `p->se.vruntime` 约 9.8202e18；root `cfs_rq->min_vruntime` 约 8.5e17，worker 比 vCPU group 超前约 8.97e18 virtual ns；worker 估计约 38 天未运行（<104 天 cutoff），在约 256 ns/ns 的虚拟推进率下追平约需 406 天；cgroup teardown 因此停滞。
- 同一主机 36 个 CPU、第二台主机 25 个 CPU 上发现 vruntime 超前 >7e18 virtual ns 且间隔短于 cutoff 的 entity。
- 未打补丁 v6.1.194 函数级测试：wakeup placement base 达 2^63 时 `place_entity()` 对新 group 保留 0。

补丁本身未附打补丁前后的吞吐/延迟对比；上述数据说明问题严重性与机理，效果需在应用后复测。

## 我可以参与的点

- **testing**：在主线与 6.1.y 上构造「新 cgroup group entity 首次在 CPU 上 runnable、wakeup placement base 达 2^63」的函数级/系统级复现（如用超长 uptime 模拟或直接调 `place_entity()` 单测），验证打补丁后新 group entity 被放在 wakeup base、不再把 `min_vruntime` 拉回 0。
- **review**：核对 `entity_is_long_sleeper()` 改为 `return !entity_is_task(se)` 是否影响非任务 entity 的其它路径（如 throttled group、层级 group 的 `exec_start` 语义），以及任务迁移后 `exec_start == 0` 保持原逻辑的论证。
- **discussion**：在列表上确认主线是否同样需要该修复（`Fixes:` 指向的 `388c4c1d1212` 在主线是否存在同样问题）以及需要 backport 的 stable 分支范围。
- **testing**：用 cgroup v2 多 group/CPU 热点场景做长时间压力测试，监测 `se->vruntime` 与 `rq->cfs.min_vruntime` 差值是否出现 >7e18 的跳变。

## 参考链接

- 补丁（今天）: https://lore.kernel.org/all/20261211033238.3256975-1-zhouchuyi@bytedance.com/
- 作者补充生产现场与复现分析（今天）: https://lore.kernel.org/all/bbcf379f-74de-4c79-8dff-b42d0b60c07a@bytedance.com/
- Fixes 指向提交（hash 取自补丁正文）: 388c4c1d1212（"sched/fair: Sanitize vruntime of entity being migrated"）
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261211-009
date: '2026-12-11'
subject: "sched/fair: Fix vruntime placement of new group entities"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261211033238.3256975-1-zhouchuyi@bytedance.com>"
lore_url: "https://lore.kernel.org/all/20261211033238.3256975-1-zhouchuyi@bytedance.com/"
authors: [Chuyi Zhou]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261211033238.3256975-1-zhouchuyi@bytedance.com>"
    date: '2026-12-11'
    summary: "entity_is_long_sleeper() 对 exec_start==0 的 group entity 返回 !entity_is_task(se)，将新 group 放到 wakeup base；面向 6.1.y"
    review_outcome: "本日仅作者补充生产现场分析，无 maintainer/reviewer 回复"
upstream_commit: null
fixes_commit: "388c4c1d1212"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "暂无 maintainer review/ack"
    - "主线及其它稳定分支是否需同步修复未说明"
    - "现场数据为事后推断，缺少可重复触发脚本"
  next_action: "等待 6.1.y stable 与 sched 维护者评审；作者补充主线影响与可复现测试"
contribution_opportunities:
  - kind: testing
    description: "构造新 group entity 首次 runnable 且 wakeup base 达 2^63 的复现，验证补丁后不再拉回 min_vruntime"
  - kind: review
    description: "核对 !entity_is_task(se) 对 throttle/层级 group 的影响及任务迁移路径论证"
  - kind: discussion
    description: "确认主线是否同样需要该修复及稳定分支 backport 范围"
  - kind: testing
    description: "cgroup v2 多 group/CPU 热点长稳测试，监测 vruntime 与 min_vruntime 差值跳变"
generated_at: "2026-12-11T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cfs, cgroup]
---
