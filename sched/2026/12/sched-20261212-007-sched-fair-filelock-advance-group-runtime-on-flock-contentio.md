# sched/fair, filelock: Advance group runtime on flock contention

## TL;DR

Tianyi Chen 发出 RFC 2 补丁（sched/fair + filelock）提出一个实验性机制：当 cgroup 限流中的 flock 持有/争用路径发生冲突时，允许被限流的组提前支取下一次 refill 的一部分 runtime（`cpu.max.lock_advance_us`，每层都要 opt-in、最多提前每层配额的一半、只走 slack timer 分配、不在 reader 侧记账），并由 filelock 在 `LOCK_NB` 冲突时给被限流的取得者一个 hint。原型在 GDBM 写入者被限到 5% CPU 的场景下把 reader p99 从 81.48–85.66 ms 降到 2.95–4.11 ms（>50 ms 的次数 484→1），但 busy sibling 共存时 tradeoff 明显（p99 193–389→83–96 ms，50–100 ms 区间次数 195→366，sibling 少拿 CPU）。作者明确是 RFC、问「是否值得允许 opted-in 组在 flock 冲突时提前用下一 refill」，knob 与 `cpu.stat` 计数器均为实验性，原型与测试在 coding assistants 帮助下开发；v1 刚发出，暂无 review。

## 背景与问题

作者场景：用一个 cgroup 把 GDBM 写入者限制到单 CPU 的 5%，reader 不限流；writer 在持有 exclusive flock 时耗尽配额被 throttle，而 reader 反复重试 `LOCK_NB` 仍能花掉 100 ms period 的大部分时间（writer 需在用户态运行才能释放 lock）；简单把 throttling 推迟到返回用户态无效，因为 writer 必须回到用户态才能 drop lock。于是出现「未限流的 reader 等待已被限流的 writer 归还锁」的优先反转/长尾：stock 配置（`cpu.max.burst=5000`）下读操作 p99 81.48–85.66 ms、3000 次中 >50 ms 有 484 次。

这是一个针对 CFS bandwidth controller 的开放设计问题：是否允许 opted-in 的受控组在明确的外部锁冲突（flock）场景借用其下一个 period 的 refill；约束是每个 capped 层级都必须显式 opt-in、每层最多提前其 quota 的一半、若某层有多个 runqueue 处于 throttled 则不生效、不能豁免任务的 throttling 或把 runtime 记到 reader 头上。

## 技术方案

2 补丁（cover 给出，patch 2 filelock 不在今日缓存）：

- **1/2 `sched/fair: Let a throttled group draw on its next refill`**（`kernel/sched/{core,fair}.c`、`include/linux/sched.h`、`kernel/sched/sched.h`、`Documentation/admin-guide/cgroup-v2.rst`，+297/−9）：
  - 新增 per-cgroup 可写旋钮 `cpu.max.lock_advance_us`（实验性），要求路径上每个 capped 层级都 opt-in，取整条路径上的最小限制，且任何层最多只能提前其 quota 的一半；若某一层超过一个 runqueue 处于 throttled 则跳过该 hint。
  - 在发放任何 credit 前先 trylock bandwidth 路径，防止 refill 或策略变更令部分 grant 失效；runtime 经 slack timer 分配，不豁免任务的 throttling、不向 reader 收费。
  - unlock 时按匹配的债务回收可用 runtime；若清空 local slice，在返回用户态前重新检查 throttling；refill 时扣除余额；较小 quota 需要多次 refill 时保持 timer 活跃；移除 quota 时取消债务并禁用 advance。
  - 文档更新 cgroup-v2（`cpu.stat` 在原有五个 CFS bandwidth 统计之外新增 `nr_lock_advances` 与 `lock_advance_usec`，且说明这两项只统计 advance 次数与 refill 时扣除量，不是某任务的 CPU 使用）；`cpu.stat` 报告 grants 次数与 refill 扣除 runtime。
  - 作者称设计尝试过「先 account whole tick 后在 kernel_cpustat 更新处留空」类替代思路（前序 cputime 讨论的类似做法），但认为当前 `trylock` + slack timer + debt 方案满足不破坏限流/不计到 reader 的要求。
- **2/2 `filelock: Hint at a throttled flock acquirer on LOCK_NB conflicts`**（`fs/locks.c`、`include/linux/filelock.h`）：当 `flock()` 以 `LOCK_NB` 冲突返回时，若当前任务所在组被 throttle 且路径满足 opt-in，则给调度器一个 hint，让持有锁的组可在其下一次 refill 中提前支取；本日缓存未含该 patch 邮件正文，细节仅能从 cover 的 commit 列表与文件清单确认。

## 版本演进与当前进展

*current_version: v1（2026-12-12，`<20261212074308.558818-1-hi@tychen.cc>`，RFC 2 补丁；缓存仅含 cover 与 patch 1/2）*。

- 2026-12-12（今天）：RFC 首发，cover 给出 GDBM 实验数据与 tradeoff 讨论，patch 1/2 附完整 diff（patch 2 仅 cover 摘要，正文未在今日缓存）；本日无 review 回复、无 v2。

## Maintainer 意见与讨论焦点

本日缓存暂无维护者或社区 review 意见。作者在 cover 主动提出核心取舍供讨论：① 在 writer 与 busy sibling 共享 quota 时，提前支取把 reader p99 从 193–389 ms 降到 83–96 ms、>100 ms 的读从 91/2250 降到 0，但 50–100 ms 区间的读从 195 增至 366，且 sibling 在 3 次运行中有 2 次少拿 CPU——即「借未来的 runtime 给锁争用」会把成本转移给同组/同层其它任务；② 作者还测试了极端情况（writer 在 `LOCK_UN` 后立刻 spin 5 ms），12 次试验中 reader 拿到锁但在 spin 期间无进展，直到 refill；说明该机制只解决「writer 需要回用户态释放锁」的阻塞，不保证立即运行。作者明言 knob、`cpu.stat` 两类计数与 prototype/tests 是实验性并由 coding assistants 参与，问「Would it make sense to let an opted-in group use part of its next refill early on a flock conflict, given that tradeoff?」。

## 合入评估

*likelihood=unknown*。系列是探索性 RFC：新增 cgroup v2 用户可见旋钮与 `cpu.stat` 字段、跨 scheduler/filelock 两个子系统、改变带宽公平性的核心语义，且作者自己指出显著的 sibling tradeoff 与实验性定位；没有维护者 review。技术上 patch 1 已考虑多层级 opt-in、最小配额限制、trylock 防部分 grant、债务与 refill 回收、移除 quota 清理等边界，数据也显示对目标场景效益很大，但能否被接受取决于 Peter/Ingo（cgroup 与 fair bandwidth 维护者）及 filelock 维护者对「用锁冲突 hint 预支未来带宽」这一机制的设计判断。*blocking_issues*：① 跨子系统设计尚未被 sched/cgroup/filelock 维护者评审；② sibling/同组任务承担提前支取成本的 tradeoff 未被证明可接受（作者数据中 sibling 有变慢）；③ 新增 ABI（`cpu.max.lock_advance_us`、`nr_lock_advances`、`lock_advance_usec`）需要稳定接口与文档评审；④ 仅测 GDBM 单一 workload 与 4 vCPU KVM guest，缺少更多文件锁/数据库与大规模 CPU 数据；⑤ patch 2 正文未在今日缓存，无法核对 filelock 侧细节。*next_action*：等待 sched/cgroup 与 filelock 维护者评审 RFC 方向（尤其 tradeoff 是否可接受）；若方向获认可，作者再收敛 knob/统计语义、补齐 patch 2 与更多 workload 数据并考虑拆出实验性接口。

## 效果评估

cover（及 patch 1/2 说明）中的数据（libgdbm 1.23，v7.4-rc6，4-vCPU KVM guest，`cpu.max = 5000 100000`，writer 每 open 做 1000 次 replace 后 close 并 sleep 5 ms，reader 目标 50 reads/s、每 0.5 ms 重试 open，3 boots per kernel，stock 单独测试）：

- **主场景**（writer 限 5%，reader 不限）：
  - stock，`cpu.max.burst=5000`：read p99 **81.48–85.66 ms**，>50 ms 次数 **484** / 3000；
  - patched，advance off：p99 68.97–84.90 ms，>50 ms **488**；
  - patched，2500 us advance：p99 **2.95–4.11 ms**，>50 ms **1**；
  - 开启 advance 后 writer 实际使用单 CPU 的 4.99–5.01%（不超过配额）。
- **busy sibling 场景**：reader p99 从 **193–389 ms** 降到 **83–96 ms**；2250 次读中 >100 ms 从 **91** 降到 **0**，但 50–100 ms 从 **195** 增至 **366**；sibling 的 CPU 时间（15s/run，3 次）advances off 489/519/361 ms vs on 484/492/413 ms（两次更少、一次更多）。
- **其它观察**：缩短 period 也有帮助——stock `1000 20000` + 1000 us burst 时 p99 36.27–46.44 ms；`5000 100000` 下 writer 完成批次数 advances off 475/459/399 vs 2500 us limit 502/490/387。
- **极端 spin 实验**：writer 在 `LOCK_UN` 后立刻 spin，12 次中 reader 拿到锁但后续 5 ms 内无进展（直到 refill）。
- 以上为作者自测；无其它独立复现，patch 1 的 cgroup-v2 `cpu.stat` 新字段未见测试输出。

## 我可以参与的点

- **testing**：在更多文件锁/数据库 workload（SQLite WAL、LMDB、PostgreSQL/MySQL 行锁、NFS 文件锁）与不同 CPU 数/多 NUMA 上复测 `cpu.max.lock_advance_us`，量化目标场景收益与 sibling/同组成本分布，尤其是 50–100 ms 尾部与 sibling 公平性。
- **review**：审 patch 1 的债务模型——advance 发放（trylock bandwidth path）→ unlock 回收可用 runtime → refill 扣余额 → 小 quota 多次 refill 保持 timer → quota 移除取消债务，检查与 `cpu.max.burst`、`cfs_rq` throttling、slack timer、迁移/换类并发下是否会重复扣减或漏扣。
- **review**：审 patch 2 filelock 侧在 `LOCK_NB` 冲突时给 hint 的安全性与是否有信息泄漏/ABI 风险（因正文未在今日缓存，需到列表取原文）。
- **discussion**：在列表回应作者的核心 tradeoff 问题——是否值得为 flock 争用预支下一 refill、是否应限制为单层级或仅当同组无 busy sibling、是否应把 hint 推广到 futex 等其它同步点；并评估 `nr_lock_advances`/`lock_advance_usec` 作为 `cpu.stat` 永久字段的命名与语义。

## 参考链接

- RFC cover（今天）: https://lore.kernel.org/all/20261212074308.558818-1-hi@tychen.cc/
- RFC patch 1/2（今天）: https://lore.kernel.org/all/20261212074308.558818-2-hi@tychen.cc/
- RFC patch 2/2（filelock，正文未在今日缓存）: 未获取到
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261212-007
date: '2026-12-12'
subject: "sched/fair, filelock: Advance group runtime on flock contention"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<20261212074308.558818-1-hi@tychen.cc>"
lore_url: "https://lore.kernel.org/all/20261212074308.558818-1-hi@tychen.cc/"
authors: [Tianyi Chen]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261212074308.558818-1-hi@tychen.cc>"
    date: '2026-12-12'
    summary: "RFC 2 补丁：cgroup 限流组在 flock 争用时可提前支取下一 refill（cpu.max.lock_advance_us，逐层 opt-in、最多半额），filelock LOCK_NB 冲突给 hint；cpu.stat 增 nr_lock_advances/lock_advance_usec"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "跨 sched/cgroup/filelock 两子系统设计尚未被维护者评审"
    - "提前支取成本转移给 sibling/同组任务的 tradeoff 未被证明可接受"
    - "新增 ABI（cpu.max.lock_advance_us、nr_lock_advances、lock_advance_usec）需接口与文档评审"
    - "仅 GDBM 单一 workload 与 4-vCPU KVM 数据，缺更多文件锁/数据库与大规模 CPU 测试"
    - "patch 2 filelock 正文未在今日缓存，细节无法核对"
  next_action: "等待 sched/cgroup 与 filelock 维护者评审 RFC 方向；若认可再收敛 knob/统计语义、补 patch 2 与更多 workload 数据"
contribution_opportunities:
  - kind: testing
    description: "在 SQLite WAL/LMDB/PostgreSQL/MySQL/NFS 等锁争用 workload 及多 CPU/NUMA 上复测，量化目标收益与 sibling/同组成本分布"
  - kind: review
    description: "审 patch 1 的 advance 债务/回收/refill 扣减/timer 保持/quota 移除路径与 burst/throttling/迁移并发"
  - kind: review
    description: "审 patch 2 filelock LOCK_NB 冲突 hint 的安全性与 ABI 风险"
  - kind: discussion
    description: "回应 core tradeoff：是否值得预支下一 refill、是否限制单层或仅无 busy sibling、是否推广到 futex 等同步点，及 cpu.stat 新字段命名"
generated_at: "2026-12-12T23:59:00+08:00"
source_email_count: 2
related_articles: []
tags: [cgroup, cfs]
---
