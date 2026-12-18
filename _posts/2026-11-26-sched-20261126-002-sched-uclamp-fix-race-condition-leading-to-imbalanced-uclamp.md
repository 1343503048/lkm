---
id: sched-20261126-002
date: '2026-11-26'
subject: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261126012836.15205-1-qyousef@layalina.io>
lore_url: https://lore.kernel.org/all/20261126012836.15205-2-qyousef@layalina.io/
authors:
- Qais Yousef
maintainers_involved:
- Vincent Guittot
current_version: v7
patch_series:
- version: v6
  msgid: <20261121041507.39582-2-qyousef@layalina.io>
  date: '2026-11-21'
  summary: 3 补丁：idle 校正竞态、UCLAMP_FLAG_IDLE wrapper、uclamp_rq_{inc,dec} 移出 core.c 并与
    nr_running 配对
  review_outcome: 2/3 获 Kayra Reviewed-by；Christian 复现 group 配置 WARN 并给出 active check
    方案；Vincent 在 rb5 测得 little 核 -6.53%
- version: v7
  msgid: <20261126012836.15205-2-qyousef@layalina.io>
  date: '2026-11-26'
  summary: 1/3 init_uclamp_rq 改 memset+uclamp_rq_set 并在 set_next_task_idle 校正；2/3
    wrapper 化；3/3 移出 core.c、配对 nr_running、删 sched_delayed 守卫与 flags 参数
  review_outcome: Vincent 给 v6 1/3 的 rb5 数据；Christian 对 v7 1/3 提缩进 nit、复现 CONFIG_UCLAMP_TASK_GROUP
    WARN_ON 并预告独立提案；Qais 回应愿并存两方案
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
  - 1/3 在 CONFIG_UCLAMP_TASK_GROUP=y 下仍漏 decrement，触发 WARN_ON_ONCE(!bucket->tasks)
  - little 核上 v6 1/3 有 -6.53% 性能回退，v7 是否有改善未提供新数据
  - Christian 预告的 active-check 提案未发出，与 v7 的关系待定
  - 缺 Peter 等调度核心维护者 review
  next_action: Christian 发出提案，作者合并后发 v8 并补测小核与 group 配置；维护者评审 1/3、3/3
contribution_opportunities:
- kind: testing
  description: 在 CONFIG_UCLAMP_TASK_GROUP=y 下复跑 Christian 的复现路径，确认 v7 1/3 是否仍触发 WARN_ON_ONCE(!bucket->tasks)
- kind: testing
  description: 在 big.LITTLE 上对比 v6 1/3 与 v7 1/3 的 perf sched pipe -T，确认 little 核 -6.53%
    是否修正
- kind: review
  description: 审阅 3/3 各调度类部分 dequeue、group throttling 下的 uclamp/nr_running 对称性
- kind: discussion
  description: 在 active check 早退与 idle 校正+配对两种方案间给出权衡意见
generated_at: '2026-11-26T23:55:00+08:00'
source_email_count: 7
related_articles:
- sched-20261121-009
- sched-20261123-005
- sched-20261124-007
- sched-20261125-019
tags:
- uclamp
- cfs
- rt
- perf
title: 'sched/uclamp: Fix race condition leading to imbalanced uclamp_rq'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>：**v6 收敛为 3 补丁**——1/3 竞态修复（接受 `sched_uclamp_used` static key 翻转的非原子性，在进入 idle 时校正）、2/3 用 `uclamp_rq_{is,set,clear}_idle()` wrapper 替换 `UCLAMP_FLAG_IDLE` open coding（获 Kayra Cizmeci `Reviewed-by`）、3/3 把 `uclamp_rq_{inc,dec}()` 从 core.c 移出并与 `{add,sub}_nr_running()` 配对（RT 用 `{inc,dec}_tasks()`；RT group 节流明确不处理）；仍无调度维护者 review。
- <a class="article-ref" href="/lkm/2026/11/23/sched-20261123-005-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261123-005</a>：Christian Loehle 对 v6 1/3 给出设计反馈——若只需 decrement 正常工作，可依赖 `p->uclamp_se.active` 无条件 decrement（附了一个补丁）；提醒 `init_uclamp_rq()` 至少对 `.value` 用 `WRITE_ONCE()`。
- <a class="article-ref" href="/lkm/2026/11/24/sched-20261124-007-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261124-007</a>：围绕「`sched_uclamp_used` static key 是否应移除」争论——Christian 认为 static key 检查几乎免费，Vincent Guittot 坚持 static key 为不启用 uclamp 的用户避免开销；Qais 给出 `init_uclamp_rq()` 改用 `memset(bucket, 0)` + `uclamp_rq_set()` 的示意，Vincent 回「Yes, this should be ok」。
- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-019-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261125-019</a>：Christian 给出 MeteorLake / Xeon / Orion 三平台对比（mainline vs dequeue-only fix vs always-on `uclamp_is_used()`）：always-on 在 `pipe-processes` usec_per_op、`tcp-stream-64`、部分 schbench wakeup_p99 出现明确回退，dequeue-only fix 基本中性且 MeteorLake/Xeon 的 wakeup_p99 明显改善；他提出把 active check 上移到 `uclamp_rq_dec()` 可消除回退，将另发该版本与数据。
- sched-20261126（今天）：**v7 发出（3 补丁）**——1/3 采用 `init_uclamp_rq()` 的 `memset(bucket,0)` + `uclamp_rq_set()`，并在 `set_next_task_idle()` 里当 `uclamp_is_used() && !rq->nr_running && !uclamp_rq_is_idle(rq)` 时重置 rq uclamp；2/3 wrapper 化；3/3 移出 core.c 并与 nr_running 配对、删 `sched_delayed` 守卫与 `flags` 参数。评审方面：Vincent 在 dragonboard rb5（big/medium/little）给出 v6 1/3 的 `perf sched pipe -T` 数据（-0.7% / -1.85% / -6.53%）；Christian 表示与 Orion 结果一致并贴出「在 `uclamp_rq_dec()` 开头检查 `p->uclamp[UCLAMP_MIN].active`」的 diff；随后对 v7 1/3 提出缩进 nit，并在 `CONFIG_UCLAMP_TASK_GROUP=y` 下复现了 `WARN_ON_ONCE(!bucket->tasks)`，称未见好的缓解办法、将另发提案。Qais 回复称以为已修过该问题，请 Christian 在 patch 2/3 之上发提案，认为两方案不互斥。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/02/sched-20261102-021-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261102-021</a> → <a class="article-ref" href="/lkm/2026/11/03/sched-20261103-016-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261103-016</a> → <a class="article-ref" href="/lkm/2026/11/21/sched-20261121-009-sched-uclamp-fix-race-condition-leading-to-imbalanced-uclamp.html">sched-20261121-009</a>）static key `sched_uclamp_used` 非原子翻转使各 CPU/调用点对 `uclamp_is_used()` 返回不一致，`uclamp_rq_inc` 与 `dec` 不对称（inc 无 dec 会留下损坏的 uclamp_rq，Corrupt state；dec 无 inc 按代码注释是安全的）；同时 CFS/RT 带宽节流绕开 core enqueue/dequeue 造成 partial-dequeue 计数错乱。v6 起方案收敛为 3 补丁：1/3 接受 static key 翻转的竞态、在进入 idle 时校正；2/3 wrapper 化；3/3 把 uclamp 计数与 `nr_running` 结构性配对。

今日的新问题是 v6 1/3 校正路径本身的完备性：Christian 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下复现 `WARN_ON_ONCE(!bucket->tasks)`，指出该配置依赖 `uc_se->active`（任务侧）与 `bucket->active`（rq 侧）保持同步，而 static-key 竞态会漏掉 decrement；Vincent 的 rb5 数据则补充了 v6 1/3 在小核上约 -6.5% 的性能影响。

## 技术方案

（承接 v6 的 3 补丁结构，v7 内容如下，差异见版本演进）：

- **1/3 `sched_uclamp: Fix race condition leading to imbalanced uclamp_rq`**：接受 static key 在 CPU/调用点间不同步翻转的竞态（补丁引用的讨论 `CANDhNCqyXsZ6G77z+9s=rTO6BZifRG9+hVxMTah+tAv6pB6h3w@mail.gmail.com`），改在**进入 idle 时**做校正，保证错误状态只短暂存在：
  - `init_uclamp_rq()` 改为非 static（供 idle 路径调用），并用 `memset(uc_rq[clamp_id].bucket, 0, ...)` + `uclamp_rq_set(rq, clamp_id, uclamp_none(clamp_id))` 初始化（`uclamp_rq_set()` 用 `WRITE_ONCE()` 更新 `.value`，满足 KCSAN）；
  - `set_next_task_idle()` 中：`if (uclamp_is_used() && !rq->nr_running && unlikely(!uclamp_rq_is_idle(rq))) init_uclamp_rq(rq);`——在仍有任务排队的 forced-idle 路径上保持谨慎；注释承认这会丢掉 `uclamp_idle_value()` 的 `uclamp_max` 保留值，但失衡状态下无从判断，直接清理。
- **2/3 `sched/uclamp: Use wrappers instead of open coding UCLAMP_FLAG_IDLE`**：新增 `uclamp_rq_set_idle()/uclamp_rq_clear_idle()`，替换 `uclamp_idle_value()`/`uclamp_idle_reset()`/`uclamp_rq_inc()`/`uclamp_rq_reinc_id()`/`init_uclamp_rq()` 中的手写位操作（`Reviewed-by: Kayra Cizmeci`）。
- **3/3 `sched/uclamp: Move uclamp_rq_{inc, dec}() from core.c`**：把 `uclamp_rq_{inc,dec}()` 改成非 static 并移出 core.c，与 `{add,sub}_nr_running()` 配对——每个关心 uclamp 的调度类在更新 nr_running 时同步更新 rq uclamp 状态（fair.c、rt.c、ext.c 相应调整；RT 用 `{inc,dec}_tasks()`，因为 RT 的 nr_running 管理更复杂）；RT group 节流「不真正 dequeue、只对 nr_running 撒谎」更复杂，有提案标记其 broken，本系列明确不处理；删掉 `sched_delayed` 守卫与 `flags` 参数（不再需要关心该细节）。

今日 Christian 提出的备选实现（尚未并入 v7）：在 `uclamp_rq_dec()` 开头用任务侧状态早退——

```c
if (!p->uclamp[UCLAMP_MIN].active)
	return;
```

取代依赖 `p->sched_class->uclamp_enabled` 的判断；他认为两种方案不互斥，Qais 也同意可由维护者同时取用。

## 版本演进与当前进展

*current_version: v7（2026-11-26，`<20261126012836.15205-2-qyousef@layalina.io>`，3 补丁）*。

- v5（2026-11-03，4 补丁）→ v6（2026-11-21，3 补丁）：删掉 RFC RT revert，1/3 改为 idle 校正，2/3 获 Reviewed-by。
- 11-23/11-24：设计讨论——Christian 提议用 `p->uclamp_se.active` 驱动 decrement，Vincent 为 static key 辩护，Qais 吸收 `init_uclamp_rq()` 的 `memset` + `uclamp_rq_set()` 写法。
- 11-25：Christian 给出三平台 benchmark 数据并要求把 active check 上移。
- v7（今天）：按 11-24 讨论落地 `init_uclamp_rq()` 改写与 idle 校正；3/3 保持 nr_running 配对并移除 `sched_delayed` 守卫/flags 参数；1/3 未包含 Christian 的 `p->uclamp[UCLAMP_MIN].active` 早退。
- 今日评审：Vincent 给出 rb5 数据（对 v6 1/3）；Christian 对 v7 1/3 提缩进 nit、复现 group 配置下的 `WARN_ON_ONCE(!bucket->tasks)` 并表示将单独发提案；Qais 回帖讨论。

## Maintainer 意见与讨论焦点

- **Vincent Guittot（sched/fair 维护者）**：在 dragonboard rb5 上以 `perf sched pipe -T`、`perf cpufreq gov`、仅 WFI 条件实测 v6 1/3：big -0.7%（±0.30%）、medium -1.85%（±0.20%）、little -6.53%（±0.15%）——小核上回退明显；此前他坚持保留 `sched_uclamp_used` static key 以免影响未启用 uclamp 的用户。
- **Christian Loehle（reviewer）**：
  - 表示 rb5 结果「与我的 Orion 结果一致」；
  - 给出在 `uclamp_rq_dec()` 中用 `p->uclamp[UCLAMP_MIN].active` 早退的 diff，认为「两个 active 标志都在 rq 锁下更新，任意一个都足够」；
  - 对 v7 1/3：指出一处缩进 nit；报告在 `CONFIG_UCLAMP_TASK_GROUP=y` 下复现了 `WARN_ON_ONCE(!bucket->tasks)`（该配置依赖 `.active` 与 `bucket->active` 同步），并称「看不到好的办法来缓解漏掉的 `.active` decrement，若有人看到请告诉我」，将立即发自己的提案。
- **Qais Yousef（作者）**：回 Christian——「Hmm I thought I fixed that before posting」，请对方给更多细节；请 Christian 至少在 patch 2、3 之上发提案（「它们是好用的清理，我希望保留」），认为两种方案可以并存由维护者挑选；对 `WARN_ON_ONCE()` 认为该失衡最多在启动后发生一次、只要 fail-safe 就无严重后果，只是公平地使调试更难。
- **Peter Zijlstra 等核心维护者**当日仍未直接评审 v7；无 NAK。

## 合入评估

*likelihood=medium*。v7 结构收敛、2/3 有 Reviewed-by、1/3 吸收了 Vincent 认可的 `init_uclamp_rq()` 写法，并有了量化性能数据；但 v6 1/3 在 little 核上的 -6.53% 回退、以及 Christian 在 group 配置下复现的 `WARN_ON_ONCE(!bucket->tasks)`，都指向 1/3 仍需再改一版（很可能合并 Christian 的 active check 提案），且仍缺调度核心维护者 review。

*blocking_issues*：① 1/3 在 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍会漏 decrement，触发 `WARN_ON_ONCE(!bucket->tasks)`；② little 核上 v6 1/3 有 -6.53% 的性能回退（v7 1/3 是否改善未给出新数据）；③ Christian 预告的独立提案尚未发出、与 v7 的关系待定；④ 缺 Peter 等维护者 review。

*next_action*：Christian 发出其 diff/提案；作者合并后发 v8 并在小核与 group 配置下补测；维护者评审 1/3 与 3/3。

## 效果评估

- **Vincent Guittot，dragonboard rb5，`perf sched pipe -T` + `perf cpufreq gov`，仅 WFI，v6 1/3 相对基线**：big -0.7%（±0.30%）、medium -1.85%（±0.20%）、little -6.53%（±0.15%）。
- **Christian Loehle**：称该结果与 Orion 上的数据一致（其 11-25 三平台矩阵：dequeue-only fix 基本中性，MeteorLake/Xeon 的 schbench wakeup_p99 明显改善，always-on 在 pipe-* usec_per_op、tcp-stream-64、部分 wakeup_p99 出现明确回退）。
- **功能层面**：Christian 报告 `CONFIG_UCLAMP_TASK_GROUP=y` 下仍可触发 `WARN_ON_ONCE(!bucket->tasks)`（未给出复现频次/负载细节）；无其他新性能数字。

## 我可以参与的点

- **testing**：在 `CONFIG_UCLAMP_TASK_GROUP=y` 的配置下复跑 Christian 的复现路径，确认 v7 1/3 是否仍触发 `WARN_ON_ONCE(!bucket->tasks)`，并把配置与 trace 回帖。
- **testing**：在 big.LITTLE（如 rb5/Orion）上对比 v6 1/3 与 v7 1/3 的 `perf sched pipe -T`，确认 little 核 -6.53% 是否被 v7 修正。
- **review**：审阅 3/3 把 `uclamp_rq_{inc,dec}()` 与 `{add,sub}_nr_running()` 配对后，各调度类（fair/rt/ext）在 partial dequeue、group throttling 下的对称性。
- **discussion**：在 Christian 与 Qais 的两种方案（active check 早退 vs idle 校正 + 配对）之间给出权衡意见。

## 参考链接

- v7 1/3: https://lore.kernel.org/all/20261126012836.15205-2-qyousef@layalina.io/
- v7 2/3: https://lore.kernel.org/all/20261126012836.15205-3-qyousef@layalina.io/
- v7 3/3: https://lore.kernel.org/all/20261126012836.15205-4-qyousef@layalina.io/
- Vincent 的 rb5 数据: https://lore.kernel.org/all/CAKfTPtAxbSMg2NkNP4t5Edsb2DUkpEOKntno90rPvPwkphpETQ@mail.gmail.com/
- Christian 的 diff（v6 线程）: https://lore.kernel.org/all/3be9a901-ee11-4aa5-b891-889d3bde2221@arm.com/
- Christian 对 v7 的回复: https://lore.kernel.org/all/32f8da5e-adbe-4b91-8bd5-d446a59e0c3b@arm.com/
- Qais 对 Christian 的回复: https://lore.kernel.org/all/awgaK3x8w1z_-Awa@aerith/
