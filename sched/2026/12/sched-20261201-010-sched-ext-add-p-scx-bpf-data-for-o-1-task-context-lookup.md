# sched_ext: Add p->scx.bpf_data for O(1) task context lookup

## TL;DR
Changwoo Min 的 5 补丁系列为 sched_ext 增加 `p->scx.bpf_data`（opaque u64，由任务所属调度器通过 `scx_bpf_task_set_data()` 设置，通常是 task context 的 arena 指针），任意 BPF 程序（含 tracing）可用一次普通 load 读取，替代每次回调中的 `bpf_task_storage_get()`；配合 `scx_bpf_sched_id()` / `scx_bpf_task_sched_id()` 在 sub-scheduler 场景识别自己的值。带 `scx_qmap` 示例、2 个 selftest 与 scx_lavd/共享库侧实现；作者给出 192-CPU AMD EPYC 上 sysbench/MariaDB 的 `bpf_stats` 改善数据（`ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 便宜 12%，scx_lavd BPF 程序占用总 CPU 时间少 6%）。**Andrea Righi 当日评审肯定方向并提出 3 点修改**（改名为 bpf_priv、`ops.exit_task()` 可重新写入导致泄漏、把 ENABLED 状态转移移到 `__scx_enable_task()`），作者全部接受，v2 尚未发出。设计简洁且有数据，值得跟进 v2。

## 背景与问题
BPF 调度器把每任务上下文放在 task local storage，或放在通过它可达的 arena 分配中，并在几乎每个回调里查找。每次查找都是一次 `bpf_task_storage_get()` 调用，成为高频回调的开销。与此同时：

- 任意 BPF 程序（包括 tracing 程序）若想读取当前任务的调度器私有上下文，也需要先查询 task storage。
- 在 sub-scheduler（层级调度）场景下，一个调度器经 waker、tracing 程序或迭代触及的任务可能属于另一个调度器；某调度器存进任务的值对其它调度器没有意义，需要区分「谁的」值。
- 现有的 `p->scx.dsq_vtime` 等字段被某些调度器当私有 hack 使用（Andrea 提到「Then I can finally remove the ugly p->scx.dsq_vtime hack」）。

## 技术方案
5 补丁（基于 `sched_ext/for-next`，`7c9543b954aa`）：

- **1/5 `sched_ext: Add scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：每个 `scx_sched` 已有从 1 开始单调递增且永不复用的 id；新增两个 kfunc：`scx_bpf_sched_id()` 返回调用者调度器 id，`scx_bpf_task_sched_id(p)` 返回拥有 `@p` 的调度器 id，无则均为 0，任意上下文可调。`compat.bpf.h` 提供 `___new` 弱符号 + `bpf_ksym_exists()` 兼容 wrapper（旧内核返回 0）。
- **2/5 `selftests/sched_ext: Test scx_bpf_sched_id() and scx_bpf_task_sched_id()`**：加载 partial-switch 调度器并把测试任务移到其上；任务 owner id 须等于调度器 id 且非 0；卸载后两者均须读 0；第二个实例须得到更大的 id。
- **3/5 `sched_ext: Add p->scx.bpf_data for O(1) task context lookup`**：新增 `u64 p->scx.bpf_data` 与 `scx_bpf_task_set_data()`。值在 `@p` 于设置它的调度器上 enabled 期间有效；`scx_reset_task_fields()` 在 `ops.disable()` 后清零（涵盖离开 ext class、移动到另一个 sub-scheduler、退出），`@p` 回来时 `ops.enable()` 会再次运行。`scx_bpf_task_set_data()` 遵循 `scx_bpf_task_set_dsq_vtime()` 的规则：接受任意调用者，但拒绝不在调用调度器上的、或既未 enabled 且非 `ops.enable()` 正在 enable 的任务（`ops.enable()` 时 `@p` 仍为 `SCX_TASK_READY` 但已在 ext class 上）；写操作可与离开竞争并存活到清零之后，同步责任在 BPF 调度器（同 `dsq_vtime`）。`compat.bpf.h` 提供 `scx_bpf_task_set_data___new` wrapper 与 `scx_bpf_task_data(p)`（基于 `bpf_core_field_exists()`，旧内核返回 0）。
- **4/5 `sched_ext: scx_qmap: Cache task_ctx in p->scx.bpf_data`**：`lookup_task_ctx()` 出现在多数 qmap 回调里且每次都做 task storage 查询；`qmap_enable()` 现在把 task_ctx 的 arena 指针缓存进该字段，`lookup_task_ctx()` 用一次 load 取回，取不到时回退到 task storage。由于字段中保存的是拥有该任务的调度器存的值，而 qmap 调度器也会看到其 sub-sched 的任务（如 dump 时），缓存值用 `scx_bpf_sched_id()` 打 tag：高 32 位存 arena 指针共享的上半部分/带 bit 31 置位的 id，低 32 位存指针低部/id。id 永不复用，故其它调度器（含已卸载）的值永不匹配；指针高 32 位由 arena 所有指针共享而重建；arena 指针是用户态地址，最高位恒 0，tag 的 bit 31 作为缓存值的最高位置 1 使其成为无效用户态地址（foolproofing）。
- **5/5 `selftests/sched_ext: Test p->scx.bpf_data across class changes`**：partial-switch 调度器在 `ops.enable()` 设置 `p->scx.bpf_data`，测试任务在 SCHED_EXT → SCHED_FIFO → SCHED_EXT 之间切换后卸载；每步之后 syscall program 无 rq 锁读取并再次设置该值；任务在 SCHED_EXT 上时值须存在，否则须被清零且写入必须失败；任务在 SCHED_EXT 上 fork 时，`ops.enable()` 对每个它 enable 的任务（包括子任务）须看到值已清零。

**作者在 scx 侧的使用**：该字段已用于 scx 共享 task data 库和 scx_lavd（`https://github.com/multics69/scx/tree/changwoo/taskc-caching`）。

**Andrea Righi 当日评审意见（作者已全部接受）**：

1. 建议改名为 `p->scx.bpf_priv`，配 `scx_bpf_task_set_priv()` / `scx_bpf_task_priv()`，更清楚表达调度器私有所有权。
2. `ops.exit_task()` 可用该 kfunc 在内核清零后重新填充 `bpf_data`：sub-scheduler handoff 时任务仍是 READY/ext 且关联旧调度器，现有检查会接受该写入，于是新调度器的 `ops.enable()` 会收到旧调度器的值而非 0；他在没有并发写者的情况下复现。作者同意：`scx_reset_task_fields()` 应改在 `ops.exit_task()` 之后调用，以防泄漏 `bpf_priv`（以及 `dsq_vtime` 和 slice）给另一个 scx 调度器。
3. 把 ENABLED 状态转移移入 `__scx_enable_task()`、紧接在 enable 回调前并去掉 wrapper，则 `scx_bpf_task_set_data()` 的检查可简化为 `if (scx_get_task_state(p) != SCX_TASK_ENABLED) return false;`；Andrea 在 virtme-ng 复现并验证该改法修复问题（附 +7/-17 diff）。作者同意，v2 将照改。

## 版本演进与当前进展
*current_version: v1（2026-12-01，`<20261201054850.780664-1-changwoo@igalia.com>`，5 补丁）*。

- 2026-12-01：Changwoo Min 发出 v1（5 补丁：kfunc/字段/示例/selftest），附 scx_lavd 与共享库侧实现、benchmark 数据。
- 2026-12-01：Andrea Righi 评审，提出 3 点（改名为 bpf_priv；`ops.exit_task()` 可重填导致 sub-sched handoff 泄漏；ENABLED 转移移到 `__scx_enable_task()`），附复现与验证 diff。
- 2026-12-01：Changwoo 回复全部接受（改名、把 `scx_reset_task_fields()` 移到 `ops.exit_task()` 之后、移动 ENABLED 转移并简化检查），v2 尚未发出。

## Maintainer 意见与讨论焦点
- **Andrea Righi（sched_ext 维护者）**：欢迎该系列（「thanks for working at this! Then I can finally remove the ugly p->scx.dsq_vtime hack. :)」）；提出三点建设性修改：命名改为 `bpf_priv`/`set_priv`/`priv` 以明确调度器私有所有权；指出 `ops.exit_task()` 可在清零后重新写入导致 sub-scheduler handoff 时旧值泄漏给新调度器（已复现）；建议把 ENABLED 转移放入 `__scx_enable_task()` 并把检查简化为 `state != SCX_TASK_ENABLED`（已用 virtme-ng 验证）。均为认可方向的改进要求，无 NAK。
- **Changwoo Min（作者）**：逐条同意并承诺 v2：改名 bpf_priv/set_priv/priv；`scx_reset_task_fields()` 改到 `ops.exit_task()` 之后执行以防泄漏 `bpf_priv`/`dsq_vtime`/slice；采用更简洁的 ENABLED 状态检查。
- **Tejun Heo**：当日缓存未见其表态。
- 未决点：命名方案（bpf_priv vs bpf_data）、`ops.exit_task()` 与 `scx_reset_task_fields()` 顺序调整对其它字段（dsq_vtime/slice）的影响、以及 API/ABI 细节需 v2 评审；无原则分歧。

## 合入评估
*likelihood=medium*。设计动机明确、带完整 selftest 与真实 workload 数据，维护者 Andrea Righi 已深入评审并验证修复；但 v1 存在 sub-scheduler handoff 的泄漏问题与命名/状态转移调整，需 v2 落实，且 Tejun Heo 尚未表态。*blocking_issues*：① v2 未发出（需落实改名、`scx_reset_task_fields()` 移到 `ops.exit_task()` 之后、ENABLED 转移移入 `__scx_enable_task()` 并简化检查）；② 需评审命名与兼容 wrapper 策略以及 tracing 程序任意读取 `bpf_data` 的语义；③ Tejun 作为 sched_ext 主维护者尚未 review。*next_action*：作者发 v2 并按 Andrea 意见修改、更新 selftest 覆盖 ops.exit_task()/sub-sched handoff 场景；Andrea 与 Tejun 复核后决定合入分支。

## 效果评估
作者给出基准（2-socket AMD EPYC 9R45，192 CPUs，SMT off，7.4-rc4 + 本系列；对比 scx 侧分支有无）：
- sysbench OLTP 对 MariaDB、固定请求率为饱和吞吐的 60%：`bpf_stats` 显示 `ops.select_cpu()` 每次调用便宜 9%、`ops.running()` 每次调用便宜 12%；scx_lavd 的 BPF 程序占用总 CPU 时间少 6%。
- 其它 workload：MariaDB（固定 80%、每 CPU 一个闭环连接）、memcached under memtier、schbench、stress-ng futex/fork/exec、kernel builds、rt-app 均未变差；stress-ng futex 吞吐改善 10%、memtier p99 延迟改善 12%。
- Andrea 的复现（非 benchmark）：无并发写者时可复现 `ops.exit_task()` 重填导致新调度器 `ops.enable()` 读到旧值；在 virtme-ng 验证其 ENABLED 转移改法修复该问题。

## 我可以参与的点
- **review**：审阅 v2 的命名（`bpf_priv`/`set_priv`/`priv`）、`scx_reset_task_fields()` 与 `ops.exit_task()` 顺序调整是否影响 `dsq_vtime`/slice 语义，以及 compat wrapper 的 `bpf_core_field_exists()` 兼容策略。
- **testing**：在 virtme-ng/QEMU 上运行 `sched_id` 与 `task_bpf_data` selftest，并补充 sub-scheduler handoff 时 `ops.exit_task()` 重填 `bpf_priv` 的用例验证不再泄漏；在更多 workload（MariaDB、memtier、stress-ng）上复现作者的数据。
- **extend**：基于该字段扩展 scx 调度器（例如 lavd/shared task data）以进一步减少 task storage 查找，并检查 arena 指针 tag 方案在 32/64 位地址与 arena 多指针高 32 位不一致时的边界。

## 参考链接
- v1 cover（含数据与 scx 分支链接）: https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/
- patch 1/5（sched/task sched id）: https://lore.kernel.org/all/20261201054850.780664-2-changwoo@igalia.com/
- patch 2/5（sched_id selftest）: https://lore.kernel.org/all/20261201054850.780664-3-changwoo@igalia.com/
- patch 3/5（bpf_data）: https://lore.kernel.org/all/20261201054850.780664-4-changwoo@igalia.com/
- patch 4/5（scx_qmap 示例）: https://lore.kernel.org/all/20261201054850.780664-5-changwoo@igalia.com/
- patch 5/5（task_bpf_data selftest）: https://lore.kernel.org/all/20261201054850.780664-6-changwoo@igalia.com/
- Andrea Righi 评审: https://lore.kernel.org/all/aw57uMvkiKrLBBBI@gpd4/
- Changwoo Min 回复（接受修改）: https://lore.kernel.org/all/915123d2-d173-4a1a-974e-7474ef523203@igalia.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261201-010
date: '2026-12-01'
subject: "sched_ext: Add p->scx.bpf_data for O(1) task context lookup"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261201054850.780664-1-changwoo@igalia.com>"
lore_url: "https://lore.kernel.org/all/20261201054850.780664-1-changwoo@igalia.com/"
authors: [Changwoo Min]
maintainers_involved: [Andrea Righi]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261201054850.780664-1-changwoo@igalia.com>"
    date: '2026-12-01'
    summary: "5 补丁：新增 scx_bpf_sched_id()/task_sched_id() 与 p->scx.bpf_data/scx_bpf_task_set_data()，转换 scx_qmap 并加两个 selftest"
    review_outcome: "Andrea 提出改名 bpf_priv、ops.exit_task() 重填泄漏、ENABLED 转移移入 __scx_enable_task()；作者全部接受，v2 待发"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v2 未发出：需改名 bpf_priv、把 scx_reset_task_fields() 移到 ops.exit_task() 之后、ENABLED 转移移入 __scx_enable_task()"
    - "命名、兼容 wrapper 与 tracing 任意读取 bpf_data 的语义待评审"
    - "Tejun Heo 尚未 review"
  next_action: "作者发 v2 并按 Andrea 意见修改与补测；Andrea/Tejun 复核后决定合入分支"
contribution_opportunities:
  - kind: review
    description: "审阅 v2 的命名、scx_reset_task_fields() 与 ops.exit_task() 顺序对 dsq_vtime/slice 的影响及 compat wrapper 策略"
  - kind: testing
    description: "运行 sched_id/task_bpf_data selftest 并补 sub-sched handoff 泄漏用例；复现作者各 workload 数据"
  - kind: extend
    description: "基于该字段扩展 scx 调度器减少 task storage 查找，并检查 arena tag 在多指针高 32 位下的边界"
generated_at: "2026-12-01T23:59:00+08:00"
source_email_count: 8
related_articles: []
tags: [sched_ext, perf]
---
