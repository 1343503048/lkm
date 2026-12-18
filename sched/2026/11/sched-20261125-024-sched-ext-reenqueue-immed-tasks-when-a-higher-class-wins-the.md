# sched_ext: Reenqueue IMMED tasks when a higher class wins the pick

## TL;DR

Kuba Piecuch 的 RFC（2 补丁，sched_ext/for-7.4-fixes）修 `SCX_ENQ_IMMED` 任务在「更高调度类赢得 pick」时滞留在本地 DSQ 的问题：IMMED 任务依赖 `rq->next_class` 与 `wakeup_preempt_scx()` 检测高优先级类即将运行，但多条路径（调度策略提升到 RT/DL、DL replenish、CFS/RT 带宽解除节流、ext dl_server 选到 SCX 任务后 RT 接管、core scheduling forced-idle 后的 RT 唤醒）绕过该钩子；开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部情况，未开启时没有机制处理。补丁 1 在 `__schedule()` 的统一 pick 路径后新增 `scx_settle_pick()`，当 SCX 启用、有 `nr_immed` 且有更高类赢得 pick 时调度延迟的本地 DSQ reenqueue，使 IMMED 任务回到 BPF scheduler；补丁 2 新增 `immed_strand` selftest（forced-idle + core scheduling 场景）。属 RFC，无当日评审回复。

## 背景与问题

`SCX_ENQ_IMMED`（commit `98d709cba319` "sched_ext: Implement SCX_ENQ_IMMED"）依靠 `rq->next_class` 检测更高调度类即将接管 CPU：`rq_is_open()` 在 `next_class` 高于 ext 时拒绝 IMMED 插入，`wakeup_preempt_scx()` 在唤醒抬高 `next_class` 时调度 reenqueue。但以下路径让高优先级任务变为 runnable 或赢得 pick 时没有经过 `wakeup_preempt_scx()`，导致 IMMED 任务滞留于本地 DSQ 直到该高优先级任务自行让出 CPU：

1. `sched_setscheduler()` 或 PI boost 把排队中的任务提升为 RT/DL：`sched_change_end()` 对非 running 任务不调 `wakeup_preempt()`，`switched_to_rt()` 只 `resched_curr()`，`switched_to_dl()` 直接调 `wakeup_preempt_dl()`。
2. DL replenishment、CFS 带宽解除节流（partial 模式）、RT group 解除节流通过 enqueue 入队而不经过 `wakeup_preempt()`。
3. ext dl_server 选到 SCX 任务时 `rq->next_class` 变为 ext，尽管有 RT 任务在排队；server 用完预算后 RT 接管但不触发 wakeup。
4. core scheduling 下 forced-idle pick 把 `rq->next_class` 重置为 idle，而本地 DSQ 上仍有任务；之后的 RT 唤醒走 `wakeup_preempt_idle()` 而非 `wakeup_preempt_scx()`。

开启 proxy execution 时 `scx_proxy_reenqueue_retry()` 已覆盖全部这些情况：`__schedule()` 在调用它之前根据 pick 出的任务设置 `rq->next_class`，因此无论高优先级任务是否经过 `wakeup_preempt()` 都能触发 IMMED 任务 reenqueue；但 `CONFIG_SCHED_PROXY_EXEC=n` 或 `sched_proxy_exec=0` 时没有任何机制做这件事。

## 技术方案

- **Patch 1（`sched_ext: Reenqueue IMMED tasks when a higher class wins`，正文未在缓存中，cover 有完整描述）**：从 ops.cpu_acquire/release RFC 中抽取（Tejun 要求，见 `657547efeaea54276c50a0c106399366@kernel.org`）。在 `__schedule()` 中 proxy 解析之后、所有 pick 都会经过的位置新增 `scx_settle_pick()`：当 SCX 启用、`nr_immed` 非零、且 `rq->next_class`（proxy execution 下取 donor 的类）高于 ext 时，调度一个延迟的本地 DSQ reenqueue。该 reenqueue 在上下文切换后运行，此时 `rq_is_open()` 为 false，IMMED 任务被退回 BPF scheduler。core-sched sibling 在各自的 `__schedule()` 中应用 remote pick，因此也被覆盖。原 `scx_proxy_reenqueue_retry()` 中的 IMMED 检查变为冗余并被移除。forced-idle CPU 仍不会 reenqueue IMMED 任务，这与 `rq_is_open()` 在 forced idle（`rq->next_class` 为 idle）时返回 true 一致，本地 DSQ 头部的 IMMED 任务会等下一次 core pick。
- **Patch 2（`selftests/sched_ext: Add immed_strand test`）**：新增 `immed_strand` selftest 覆盖第 4 类 forced-idle 情形；因 forced-idle 是唯一在无其他非默认选项时就能确定性使 IMMED 任务滞留的情形，selftest 配置启用 `CONFIG_SCHED_CORE`；无 SMT sibling 或未开启 core scheduling 时跳过。无 patch 1 且 `sched_proxy_exec=0` 时测试失败，输出示例：

  ```
  immed_strand: CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us
  Expected bss->nr_strands == 0 (1 == 0)
  ```

  其他情形（提升、DL replenishment、dl_server）会立即 resched CPU，只在竞态时滞留；CFS/RT group 解除节流需要 `CONFIG_CFS_BANDWIDTH`/`CONFIG_RT_GROUP_SCHED`。

作者注明补丁在 AI 编码助手协助下完成。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-25，`<20261125114932.3198836-1-jpiecuch@google.com>`）*。当日发出 RFC 2 补丁，无评审回复、无后续版本。

## Maintainer 意见与讨论焦点

- 当日缓存无维护者或 reviewer 回帖。该 RFC 是从 Tejun 要求拆分 `ops.cpu_acquire/release()` RFC 中抽出的 IMMED 修复部分（依据 cover 引用的 Tejun 消息 `657547efeaea54276c50a0c106399366@kernel.org`），但该拆分本身尚无新表态。
- 无 NAK、无分歧记录；属待评审 RFC。

## 合入评估

*likelihood=low*。方案设计完整、有 selftest 复现失败输出，且补齐了非 proxy execution 配置下的真实漏洞；但仍是 RFC、当日无人评审，`scx_settle_pick()` 放在 `__schedule()` 通用 pick 路径后的开销/与 proxy 路径的关系需维护者认可。*blocking_issues*：① 需要 Tejun/Peter 等评审 RFC；② `scx_settle_pick()` 在每次 `__schedule()` 的检查与延迟 reenqueue 机制需确认开销与语义；③ 失败用例仅覆盖 forced-idle 确定性场景，其他路径为竞态。*next_action*：作者根据评审转为正式 PATCH 并补齐其他路径测试；维护者评审。

## 效果评估

无性能数据。作者给出 selftest 失败输出（无 patch 1 + `sched_proxy_exec=0`）：`CPU 3: inserts=1 reenqs=0 hazards=1 strands=1 max=200419us`，`nr_strands == 0` 断言失败（1 != 0），说明 IMMED 任务滞留最长达约 200ms。开启 proxy execution 或打上 patch 1 后该测试应通过（作者未在邮件中贴通过输出）。

## 我可以参与的点

- **testing**：在 SMT + core scheduling 环境运行 `immed_strand` selftest，确认 patch 1 修复 forced-idle 滞留；并在非 proxy 配置下构造 RT/DL 提升、CFS/RT 带宽解除节流等竞态场景补充测试数据。
- **review**：审阅 `scx_settle_pick()` 在 `__schedule()` 中的调用点、延迟 reenqueue 与 `rq_is_open()`/`rq->next_class` 的交互，以及移除 `scx_proxy_reenqueue_retry()` IMMED 检查的后向兼容性。
- **testing**：测量 `__schedule()` 新增检查在常见场景的开销。

## 参考链接

- RFC cover: https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/
- RFC 2/2 selftest: https://lore.kernel.org/all/20261125114932.3198836-3-jpiecuch@google.com/
- Tejun 要求拆分该修复的消息（cover 引用）: https://lore.kernel.org/all/657547efeaea54276c50a0c106399366@kernel.org/

---
id: sched-20261125-024
date: '2026-11-25'
subject: "sched_ext: Reenqueue IMMED tasks when a higher class wins the pick"
subsystem: sched
type: fix
status: rfc
severity: medium
thread_root_msgid: "<20261125114932.3198836-1-jpiecuch@google.com>"
lore_url: "https://lore.kernel.org/all/20261125114932.3198836-1-jpiecuch@google.com/"
authors: [Kuba Piecuch]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261125114932.3198836-1-jpiecuch@google.com>"
    date: '2026-11-25'
    summary: "在 __schedule 统一 pick 路径新增 scx_settle_pick()，高类赢得 pick 时延迟 reenqueue IMMED 任务"
    review_outcome: "RFC 刚发出，暂无评审"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "RFC 尚无维护者评审"
    - "scx_settle_pick 在 __schedule 的开销与延迟 reenqueue 机制待确认"
    - "selftest 仅确定性覆盖 forced-idle 情形"
  next_action: "作者转正式 PATCH 并补充其他路径测试；维护者评审"
contribution_opportunities:
  - kind: testing
    description: "SMT+core scheduling 跑 immed_strand，并补 RT/DL 提升与带宽解除节流竞态测试"
  - kind: review
    description: "审阅 scx_settle_pick 调用点与 scx_proxy_reenqueue_retry 清理的语义"
  - kind: testing
    description: "度量 __schedule 新增检查的常见场景开销"
generated_at: "2026-11-26T00:51:00+08:00"
source_email_count: 2
related_articles: []
tags: [sched_ext, core_sched]
---
