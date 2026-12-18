# sched/cache: Introduce per-task affinity group via BPF detector

## TL;DR

Luo Gengkun 发 RFC 系列（7 补丁），提出把 cache-aware scheduling 的分组单位从「mm（地址空间）」扩展为独立对象——**per-task affinity group**，由 BPF 程序根据 IPC（pipe/socket/共享内存等）提交「某两个任务在通信」的 hint，从而让不共享 mm 的通信双方也能落在同一 LLC。设计要点：patches 1-2 纯准备（把 cache group 生命周期迁到 `kernel/sched/cache_sched.c`、新增精确 `nr_threads`）；patches 3-4 引入无 mm 的 affinity group（有 type/parent/rank，合并是 O(1) 的指针挂接，任务记账沿 parent 走到 root）；patches 5-6 提供无锁 per-CPU hint 队列与两个 BPF kfunc（`scg_bpf_submit_hint(tid1, tid2)`、`scg_bpf_submit_hint_tsk(t1, t2)`）；patch 7 是参考 detector（对 `anon_pipe_read`/`anon_pipe_write` 做 fentry，按共享的 `pipe_inode_info` 记录小集合 writer 与已 hinted 对的 bitmap）。作者在 2 socket AMD EPYC 9654（Genoa，4 NUMA，6 CCD/node，16 CPU/CCD、32MB LLC，SMT on）上测试：**process 模式 hackbench 相比基线 CAS 提升 15.6%-37.9%**；threads 模式因本已共享 mm，只体现 BPF 与 hint 机制的额外开销（约 -0.1% 到 -21.6%，典型 ~5-10%）；pinned 8 CPU 隔离测试显示 noop BPF 本身约 -7.8%、hint 机制再加约 -4.8%（总计 -12.6%）。作者明确「a hint says 'these two talk', never 'put them here'」，错误 hint 只损性能不损正确性。仍为 RFC，当日无 review。

## 背景与问题

（作者动机）Cache-aware scheduling 当前按 mm 分组任务：LLC 聚合目标放在 `mm_struct`，地址空间就是分组单位；唯一旋钮是一个系统级 debugfs 开关。这对一类负载是错的——线程不是共享工作的唯一方式，进程间通过 IPC（pipe、socket、共享 buffer）同样频繁且紧密地交互，IPC 两端有理由落在同一 LLC，但它们从不共享 mm，调度器唯一的「分组信号」对它们从不触发，也无法请求这种配对。

作者因此提出把分组做成独立对象——不归任何 mm 所有（与 Tim 的 prctl 系列 [1] 从用户态构造的对象相同），由 BPF 程序改为提交 hint，从而不需要应用改动、策略也不进内核。一个 hint 是一对「据信在通信」的任务：程序观察 IPC，两端成为一对，由调度器决定怎么用。

## 技术方案

7 补丁：

- **1/7 `sched/cache: Move the cache group lifecycle to cache_sched.c`**：把 cache group 的分配/初始化/引用生命周期从 `fair.c`（`CONFIG_SCHED_CACHE` 块内）移到 `kernel/sched/cache_sched.c`（编入 `build_utility.o`），新增 `kernel/sched/cache_sched.h`；把分配器从 `mm_init_sched()` 拆出为 `sched_cache_alloc_group()`，`sched_cache_group_put()` 改为全局；除分配器拆分外无功能变化。
- **2/7 `sched/cache: Add thread count to cache group`**：`struct sched_cache_group` 增加 `atomic_t nr_threads`，在 fork/exec/exit/失败 fork 清理中维护；`invalid_llc_nr()` 改用 `grp->nr_threads`；`sched_cache_group_free_rcu()` 加 `WARN_ON_ONCE(atomic_read(&grp->nr_threads))` 以抓 attach/detach 配对 bug（为后续 mm-less 组做准备，`get_nr_threads()` 无法判断无 mm 组是否有效）。
- **3/7 `sched/cache: Introduce the task affinity group`**：cache group 增加 type；affinity group 是不拥有 mm 的类型，增加 `parent` 与 `rank` 两成员；合并只是对 loser 做一次指针挂接（`A->parent = B`），本补丁先只建立数据结构、暂不让任务跟随。
- **4/7 `sched/cache: Converge task accounting to the affinity root`**：让合并生效——任务记账沿 parent 走到 root 并切换（每个成员每次合并至多切一次）；不在任何 affinity group 中的任务在记账路径上只多付一个 type 读与一个 parent 读；合并本身 O(1)，与两侧成员数无关。
- **5/7 `sched/cache: Add the per-CPU hint queue`**：`sched_cache_hint()` 会睡眠、还要拿被 hint 任务的 rq 锁（wakeup 路径上的调用者可能已持锁），故加无锁 per-CPU llist 队列——producer 从 per-CPU 池取 slot 后 `llist_add()`，per-CPU smpboot worker 用 `llist_del_all()` 批量取走调用 `sched_cache_hint()`；队列持有任务引用，worker 消费时释放；producer 仅在工作线程未运行时以 `irq_work` 唤醒；`SCG_HINT_LIMIT` 同时限定池与队列，队列满或特性关闭时 hint 丢弃（hint 是 advisory，观察者会再次提交）。
- **6/7 `sched/cache: Add BPF-facing hint submitters`**：暴露两个 kfunc——`scg_bpf_submit_hint(u32 tid1, u32 tid2)`（按 vpid，在调用者 pid namespace 解析）与 `scg_bpf_submit_hint_tsk(struct task_struct *t1, struct task_struct *t2)`（按任务指针，`tryget_task_struct()` pin 住）；两者都 pin 住任务再提交（worker 持有引用直到消费完）；注册到 tracing、kprobe、tracepoint、syscall BPF 程序类型。
- **7/7 `sched/cache: Introduce the task affinity group via BPF detector`（参考 detector，非策略）**：对 `anon_pipe_read`/`anon_pipe_write` 做 fentry，以两端共享的 `pipe_inode_info` 为 key；hackbench 风格的一组 sender 共享一个 sender 上下文——一个 pipe 被多个任务轮流写、一个任务读，若只记最后一个 writer 会在每次切换丢失 reader 状态并几乎每次 read 重复排队同一对，因此 per-pipe 记录保留一个小而有界的 writers 集合 + 已 hinted 对的 bitmap（先测 bitmap 再解析任务），并用 ancestor check 避免 start/finish barrier 把 coordinator 链到其所有 worker。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-26，`<cover.1795691926.git.luogengkun2@huawei.com>`，7 补丁）*。

- v1 刚发出（缓存中 7 封邮件即 RFC 本体：cover + 7 个补丁中 1/2/3/4/5/6 与 cover，共 7 封），暂无 review 回复。
- 作者在 2 socket AMD EPYC 9654 上以 commit `97d73c825122` 测试（见效果评估）。

## Maintainer 意见与讨论焦点

- 今日无维护者/评审者在缓存中回帖；无 NAK。
- 作者自陈的设计取舍/争议点：
  - hint 是 advisory，不携带放置位置，错误 hint 只损性能；
  - 合并用 union-find 式（parent 指针 + rank）且 O(1)；
  - BPF 提交接口是 kfunc（为安全 pin 任务、per-CPU worker 上下文中转换 vpid）；
  - 参考 detector 刻意只做「sample, not a policy」，采用小集合 writer + bitmap 抑制重复 hint；
  - 代价：threads 模式下 BPF 探测与 hint 机制本身带来约 5-10% 额外开销（需维护者判断是否值得/是否应以 opt-in 方式启用）。

## 合入评估

*likelihood=low*。这是 RFC 阶段的新机制：依赖 `CONFIG_SCHED_CACHE`（cache-aware scheduling 仍在推进中）、新增 BPF kfunc 接口、改动 sched core 记账路径以及新的层级分组语义（affinity group 合并），且尚无任何 review 或维护者表态。

*blocking_issues*：① 无任何 review；② 依赖 `CONFIG_SCHED_CACHE` 的落地方向；③ 新增 kfunc ABI 需 BPF 维护者评审；④ threads 模式下 BPF/hint 开销（典型 ~5-10%）的接受度与 opt-in 策略；⑤ affinity group 合并后记账路径的正确性（迁移、exec、exit、cgroup 交互）需细审。

*next_action*：维护者与 BPF 社区给出 RFC 反馈；作者据此收敛补丁 5-7 的接口与参考 detector。

## 效果评估

作者测试（commit `97d73c825122`；2 socket AMD EPYC 9654，4 NUMA node，48 cores/96 CPU per node，NPS2，SMT on，每 node 6 CCD，每 CCD 8 cores/16 CPU、32MB LLC、`sd_llc_size = 16`；`cas` = 仅 CONFIG_SCHED_CACHE 无 BPF 程序，`bpf hint` = 本系列 + pipe detector）：

- **hackbench process 模式**：`bpf hint` 相对 `cas` 全面改善，提升 15.6%-37.9%（如 fd4 g1 +37.8%、fd4 g8 +37.9%、fd2 g2 +37.6%，最低 fd8 g8 +15.6%；cv 2.2%-21.7%）。
- **hackbench threads 模式**：任务本就共享 mm，基线 CAS 已能分组，detector 只贡献 BPF 程序与 hint 机制开销，结果 -0.1% 到 -21.6%（典型 ~5-10%，如 fd6 g2 -19.0%、fd2 g8 -21.6%，个别 fd6 g8 +1.8%）。
- **pinned 到单 LLC 内 8 CPU 的开销隔离测试**（`hackbench -g 2 --process --pipe -l 3000000 -f 2`）：`cas` 3.155s（+0.0%）、`bpf noop` 3.401s（-7.8%）、`bpf hint` 3.554s（-12.6%）——说明无操作 BPF 程序本身约 -7.8%，hint 机制再加约 -4.8%。
- **process bpf-hint vs threads cas**：BPF hint 甚至优于 threads 模式的基线 CAS（如 fd4 g1 +24.4%、fd8 g2 +25.2%、fd4 g4 +30.3%），作者解释为 hints 提供更细粒度的分组信息，让每个通信 IPC 组成为独立的 sched cache group，而不必将整个负载归入同一个 mm。

## 我可以参与的点

- **review**：审阅 patch 3-4 的 affinity group 合并与记账收敛（`parent`/`rank`、union-find 路径、迁移/exec/exit/cgroup 交互），确认「合并至多一次切换」的假设成立。
- **review**：审阅 patch 6 两个 kfunc 的安全属性（`tryget_task_struct()`、vpid 在调用者 namespace 解析、队列引用计数、BPF 程序类型注册范围）。
- **testing**：在其它拓扑（NUMA/多 LLC、SMT on/off）与真实 IPC 负载（nginx、TCP/RPC、共享内存）上复测 hint 机制收益与 threads 模式开销，验证 pipe detector 的 bitmap/ancestor 逻辑不会漏 hint 或过度开销。
- **discussion**：讨论是否应把 hint 机制默认 opt-in、以及 `CONFIG_SCHED_CACHE` 成熟前该系列的推进路径（是否拆出 patch 1-2 先合）。

## 参考链接

- RFC cover: https://lore.kernel.org/all/cover.1795691926.git.luogengkun2@huawei.com/
- 1/7: https://lore.kernel.org/all/5c7b27a9434ab577fd24454d1335ac1c47c01d94.1795691926.git.luogengkun2@huawei.com/
- 6/7: https://lore.kernel.org/all/e01c1e6d627ceec97664ee5a0bb2c7a1d76dbe9d.1795691926.git.luogengkun2@huawei.com/

---
id: sched-20261126-026
date: '2026-11-26'
subject: "sched/cache: Introduce per-task affinity group via BPF detector"
subsystem: sched
type: feature
status: rfc
severity: none
thread_root_msgid: "<cover.1795691926.git.luogengkun2@huawei.com>"
lore_url: "https://lore.kernel.org/all/cover.1795691926.git.luogengkun2@huawei.com/"
authors: [Luo Gengkun]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<cover.1795691926.git.luogengkun2@huawei.com>"
    date: '2026-11-26'
    summary: "7 补丁：cache group 生命周期迁移 + nr_threads；引入无 mm 的 affinity group（parent/rank 合并）；per-CPU hint 队列与 2 个 BPF kfunc；参考 pipe detector"
    review_outcome: "RFC 刚发出，暂无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
    - "RFC 阶段，无任何 review"
    - "依赖 CONFIG_SCHED_CACHE 的落地方向"
    - "新增 BPF kfunc ABI 需 BPF 维护者评审"
    - "threads 模式下 BPF/hint 开销（典型 ~5-10%）的接受度"
    - "affinity group 合并后记账路径正确性需细审"
  next_action: "维护者与 BPF 社区反馈 RFC，作者收敛接口与参考 detector"
contribution_opportunities:
  - kind: review
    description: "审阅 affinity group 合并/记账收敛在迁移、exec、exit、cgroup 下的正确性"
  - kind: review
    description: "审阅两个 BPF kfunc 的引用计数、vpid 解析与程序类型注册范围"
  - kind: testing
    description: "在其它拓扑与真实 IPC 负载下复测收益与 threads 模式开销"
  - kind: discussion
    description: "讨论 hint 机制 opt-in 策略与 patch 1-2 是否先合"
generated_at: "2026-11-26T23:55:00+08:00"
source_email_count: 7
related_articles: []
tags: [cfs, load_balance, perf, affinity]
---
