---
id: sched-20261217-021
date: '2026-12-17'
subject: '0aabd2a8cd: WARNING:at_kernel/sched/core.c:#ttwu_do_wakeup'
subsystem: sched
type: bug
status: rfc
severity: medium
thread_root_msgid: <20261217102619.b575c73e-lkp@intel.com>
lore_url: https://lore.kernel.org/all/20261217102619.b575c73e-lkp@intel.com/
authors:
- kernel test robot
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
  - sched/proxy 开发分支 0aabd2a8cd 上 ttwu_do_wakeup 不变量被违反（blocked_head 非空或 sleeping_owner
    非空）
  - 需定位 robot rcutorture 告警与 John 的 boot crash 是否同根因
  - 当前无正式 v35 版本与完整测试
  next_action: Peter/John 在 queue.git/sched/proxy 结合日志修 WARN 并跑 rcutorture/压测，再整理
    v35
contribution_opportunities:
- kind: testing
  description: 在 queue.git/sched/proxy 0aabd2a8cd 上跑 rcutorture tasks 与 suspend/hibernate
    抓 dmesg 确认触发条件
- kind: review
  description: 复核 ttwu_do_activate/activate_blocked_waiters/proxy_remove_from_sleeping_owner
    锁顺序与内存序
- kind: testing
  description: 在 rcutorture 下加 trace 捕获不变量违反时的任务状态辅助定位竞态
generated_at: '2026-12-17T23:59:00+08:00'
source_email_count: 1
related_articles:
- sched-20261212-001
tags:
- proxy_execution
- rt
title: '0aabd2a8cd: WARNING:at_kernel/sched/core.c:#ttwu_do_wakeup'
layout: article
---

## TL;DR
本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a>：Mathieu Desnoyers 的 RFC v1 8 补丁系列之 1/8 修 proxy execution 下的唤醒/重调度缺陷：mutex owner（以 donor 调度上下文运行）unlock 唤醒 donor 时，`ttwu_runnable()` 的 `wakeup_preempt()` 把 donor 与 `rq->donor`（即它自己）比较而不重调度，owner 继续占用 FIFO 99 等高优先级上下文；Ramin Moussavi 给出单 CPU 硬件复现（FIFO 任务延迟 51ms 级）与三处 6.18.y 原型，实测降到 5.6ms 级。
- <a class="article-ref" href="/lkm/2026/11/26/sched-20261126-011-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261126-011</a>：John Stultz 回复 Juri Lelli 与 K Prateek Nayak，预告 v34 仍在写的下一版会在 `proxy_set_task_cpu()` 下游调用 `p->sched_class->migrate_task_rq()`，并新增放宽 `migrate_task_rq_dl()` 检查的补丁。
- <a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>：John Stultz 发出 v34（14 补丁）「Sleeping Owner Handling for Proxy Execution」，聚合 PSI 保留、DL/RT blocked 唤醒、blocked_donor 反向指针、`migrate_task_rq()` 调用、core-sched wakeup 路径、`DEACTIVATE_SPECIAL`、`migrate_task_rq_dl()` 放宽、RCU/proxy-exec 死锁等修复并加入初版 chain cycle 检测；K Prateek 评审 03/04/05/07/08（patch 04 给 Reviewed-by），Zhan Xusheng 报 patch 14 wakelist 竞态，K Prateek 补充 owner UAF 分析。
- <a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a> / <a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a> / <a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>：patch 08 与 patch 14 推进未闭环；Peter Zijlstra 首次逐条表态（否定 patch 10、否定 patch 08 的 proxy move 方案并给出直接调用 `migrate_task_rq()` 的改法、patch 09 需重写、patch 05 给修法）；John 撤回 patch 07/10。
- <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>：**Peter Zijlstra 直接重写 v34 patch 14（sleeping owner 处理）并推送到 `queue.git/sched/proxy`**——把 `activate_blocked_waiters()` 移到 `ttwu_do_activate()`，在同一 `rq->lock` 区段先入队真实任务再以 DFS 激活 waiter；`find_proxy_task()` 用 `blocked_head`/`blocked_node`/`sleeping_owner` 把 waiter 挂到 sleeping owner；`ttwu()` 走无锁 `sleeping_owner` 读 + `blocked_lock`；`activate_blocked_waiters()` 用栈式 DFS 与 `get_task` guard。John Stultz 同日报告新方案在其机器上**开机即崩溃**，首先命中 `ttwu_do_wakeup()` 中 `p->blocked_head` 非空的 `WARN_ON`；Peter 自述只 boot 过没怎么测、可能严重损坏。
- <a class="article-ref" href="/lkm/2026/12/17/sched-20261217-021-0aabd2a8cd-warning-at-kernel-sched-core-c-ttwu-do-wakeup.html">sched-20261217-021</a>（今天）：**kernel test robot 在 `peterz/queue.git` 的 `sched/proxy` 分支、commit `0aabd2a8cd2f806c3836ed64780e9d7bd37eef7b`（"sched/proxy: Add deactivated (sleeping) owner handling to find_proxy_task()"）上以 rcutorture（tasks）复现 `WARNING: kernel/sched/core.c:3886 at ttwu_do_wakeup+0x29/0x140`**——CPU#0 上 `rcu_exp_gp_kthr/15` 触发。这与 12-12 John 报告的 boot 崩溃同属该 `sched/proxy` 重写补丁的 `ttwu_do_wakeup()` 不变量告警，且说明无需 suspend/laptop 场景、rcutorture 也可触发；该 commit 尚未合入主线，属 Peter 在 `sched/proxy` 队列中的开发分支 state。

## 背景与问题
（承接 <a class="article-ref" href="/lkm/2026/11/25/sched-20261125-005-sched-proxy-reschedule-when-a-blocked-task-is-woken-under-a.html">sched-20261125-005</a> 至 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）Proxy execution 会把因 mutex 阻塞的 donor 保留在 runqueue 上，让 mutex owner 用 donor 的调度上下文运行。5/7 阶段「Sleeping Owner Handling」处理「任务阻塞在 mutex 上而 owner 本身在睡眠」：此时无法 boost 睡眠 owner，于是改为 deactivate 并把 waiter 挂到 owner 的列表上；owner 唤醒时再在同一 runqueue 上激活 waiter，使其能够 boost owner 运行。waiter 可形成树、中间节点可被唤醒，级联唤醒需要列表管理而避免真递归。此前确认的唤醒缺陷是：owner 的 `mutex_unlock()` 清掉 donor 的 `blocked_on` 并唤醒它，`ttwu_runnable()` 的 `wakeup_preempt()` 却把 donor 与 `rq->donor`（donor 自己）比较，不请求抢占，owner 继续持有 FIFO 99 等上下文直到自己睡眠。

12-12 的核心事件是 Peter 对 v34 patch 14 的重写（`queue.git/sched/proxy`，commit `0aabd2a8cd`）：为关闭竞态，在 `ttwu_do_activate()` 中与真实任务同一 `rq->lock` 区段排空 `blocked_head`，`find_proxy_task()` 用 `sleeping_owner` 挂到睡眠 owner，`ttwu()` 侧无锁读 `sleeping_owner` 并靠 `blocked_lock` 串行化，并在 `ttwu_do_wakeup()` 加 `list_empty(&p->blocked_head)` 与 `!p->sleeping_owner` 的 lockdep 不变量检查（与今日 rcutorture 警告位置一致）。John 当时已报告该新实现开机即在该 `WARN_ON` 处崩溃，今日 robot 的 rcutorture 报告进一步说明该告警在另一路径/负载下也可复现。

## 技术方案
（承接 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a> 的 Peter 重写方案）

- 新增任务字段：`struct task_struct` 在 `CONFIG_SCHED_PROXY_EXEC` 下增加 `blocked_head`（该任务上的 blocked waiter 列表）、`blocked_node`（挂在别人 `blocked_head` 上的节点）、`sleeping_owner`（其 `blocked_node` 所挂的 owner）；`init_task` 与 `copy_process()` 初始化；`DEFINE_GUARD(get_task, ...)` 保持 owner 生命周期。
- `ttwu_do_activate()` 改调 `ttwu_activate_task()`：持 `p->blocked_lock` 调 `activate_task()`、`wakeup_preempt()`，随后 `activate_blocked_waiters(rq, p, wake_flags)`；`activate_task()` 本身不再被包装（migration 路径不受影响）。
- `find_proxy_task()` 在 `!owner->on_rq || owner->se.sched_delayed` 时，若无 `curr_in_chain` 则持双方 `blocked_lock` 复查后调用 `proxy_enqueue_on_owner()`：取 owner/p 引用、`WRITE_ONCE(p->sleeping_owner, owner)`、`list_add(&p->blocked_node, &owner->blocked_head)`、`proxy_resched_idle()`，再 `block_task(..., DEQUEUE_SPECIAL)`。
- `activate_blocked_waiters()`：在 `rq->lock` 下、owner 已 `on_rq` 后把 `owner->blocked_head` 挪到本地栈，释放 owner 的 `blocked_lock` 后以栈式 DFS 逐个 `list_splice_tail_init(&p->blocked_head, &stack)`、`activate_blocked_waiter()`（必要时 `ENQUEUE_MIGRATED`、`psi_ttwu_dequeue()`、`proxy_set_task_cpu()`、修正 `nr_uninterruptible`、`activate_task()`、`wakeup_preempt()`），`smp_wmb()` 后 `__proxy_remove_from_sleeping_owner()`。
- `try_to_wake_up()` 在 `p->pi_lock` 下 `smp_rmb()` 后读 `proxy_sleeping_owner(p)` 并尝试移除；在 `ttwu_state_match()` 后再读一次处理竞态。
- **不变量与清理**：`ttwu_do_wakeup()` 加 `lockdep_assert(list_empty(&p->blocked_head))` 与 `lockdep_assert(!p->sleeping_owner)`；`dequeue_block_task()`/`block_task()` 增加 flags 参数；`proxy_needs_return()`、`try_to_block_task()`、`proxy_deactivate()`、`sched_proxy_block_task()` 相应传 0/`DEQUEUE_SPECIAL`。

**今天 robot 报告**：在 4 vCPU QEMU（`-enable-kvm -cpu Broadwell-noTSX,enforce -smp 4 -m 16G`）、x86_64-randconfig-r2309-20261012（gcc-14）、rcutorture `tasks` 默认 300s 测试中，`ttwu_do_wakeup+0x29/0x140`（`kernel/sched/core.c:3886`）触发 WARNING，CPU#0、PID 15 `rcu_exp_gp_kthr`。反汇编显示函数先检查 `p+0x9f8` 自指针（`list_empty(&p->blocked_head)` 形态）再检查 `p+0xa18` 非零（`p->sleeping_owner` 形态），均以 `ud2` 告警，与 `ttwu_do_wakeup()` 的两条不变量检查吻合；具体哪个条件触发需结合 dmesg/日志（报告附有 dmesg/backtrace，未在今日缓存正文中展开）。

## 版本演进与当前进展
*current_version: 开发分支版本（sched/proxy 分支 commit `0aabd2a8cd2f806c3836ed64780e9d7bd37eef7b`，对应被 Peter 重写的 v34 patch 14；正式 v35 尚未发出）*。

- v34（2026-12-02，`<20261202035248.1210026-1-jstultz@google.com>`，14 补丁）：多轮 review 聚合（<a class="article-ref" href="/lkm/2026/12/02/sched-20261202-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261202-002</a>）。
- 12-03/12-10/12-11：patch 05/08/09/10 评审推进，patch 07/10 撤回、patch 09 待重写（<a class="article-ref" href="/lkm/2026/12/03/sched-20261203-002-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261203-002</a>、<a class="article-ref" href="/lkm/2026/12/10/sched-20261210-001-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261210-001</a>、<a class="article-ref" href="/lkm/2026/12/11/sched-20261211-005-sleeping-owner-handling-for-proxy-execution-v34.html">sched-20261211-005</a>）。
- 12-12：Peter 重写 patch 14 并推到 `queue.git/sched/proxy`（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）；John 报告新方案启动崩溃（先命中 `ttwu_do_wakeup()` 的 `blocked_head` 非空 WARN）。
- **12-17（今天）**：kernel test robot 报告该分支 commit `0aabd2a8cd` 在 rcutorture 下触发 `ttwu_do_wakeup` WARNING（`core.c:3886`）；automated report 为 commit `0aabd2a8cd2f806c3836ed64780e9d7bd37eef7b` 给出 Closes 链接（见参考链接），提示修复可加 `Reported-by`/`Closes`。今日缓存无人类回复、无新 commit 或 v35。

## Maintainer 意见与讨论焦点
- **kernel test robot**：今日报告 rcutorture 触发 `ttwu_do_wakeup()` WARNING，指向 commit `0aabd2a8cd`（sched/proxy 分支）。
- **Peter Zijlstra（sched 维护者）**：12-12 亲自重写 patch 14 并承认存在大量竞态、只 boot 过没怎么测（<a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a>）；今日缓存未见对 robot 报告的回复。
- **John Stultz（作者）**：12-12 报告新方案在其机器上开机即命中 `ttwu_do_wakeup()` 的 `blocked_head` WARN 并崩溃，建议交换清理/取锁顺序、怀疑 `sched_delayed` owner 的 `on_rq` 语义等；今日缓存未见新发言。
- **Zhan Xusheng / K Prateek Nayak / Mathieu Desnoyers / Andrea Righi**：此前参与测试/评审，今日无新发言。
- 无正式 NAK；问题明确集中在 `sched/proxy` 分支 sleeping owner 重写的 `ttwu_do_wakeup()` 不变量被违反（`blocked_head` 非空或 `sleeping_owner` 非空），需区分 robot 此次触发的是哪一个条件及是否与 John 的 boot crash 同根因。

## 合入评估
*likelihood=unknown*（此报告针对开发分支 commit，并非主线补丁系列；整体 sleeping owner 功能短期不具备合入条件，沿用 <a class="article-ref" href="/lkm/2026/12/12/sched-20261212-001-sched-proxy-add-deactivated-sleeping-owner-handling-to-find.html">sched-20261212-001</a> 的 low 判断）。*blocking_issues*：① `sched/proxy` 分支上 `ttwu_do_wakeup()` 不变量被违反（robot rcutorture 与 John 的 boot crash 均为告警，需定位是 `blocked_head` 非空还是 `sleeping_owner` 非空）；② `activate_blocked_waiters()` 清 `blocked_head`/取 `blocked_lock` 顺序、`activate_blocked_waiter()` 时持 `p->blocked_lock`、`sched_delayed` owner 的 `on_rq` 语义仍待修；③ patch 07/10 撤回、09 重写、08 改法等未汇成 v35；④ 缺正式版本与完整测试。*next_action*：Peter/John 在 `queue.git/sched/proxy` 修复该 WARN（结合 dmesg/backtrace 与 John 的怀疑点），跑通 rcutorture 与 mutex/FIFO 压测后再整理 v35；修复 commit 可带 robot 的 `Reported-by`/`Closes`。

## 效果评估
无性能数据。今日 robot 报告给出可复现场景：rcutorture tasks、300s、QEMU 4 vCPU，命中 `ttwu_do_wakeup+0x29/0x140` WARNING；触发频率未给出（dmesg 日志在报告中，正文未展开）。此前 12-12 记录 John 的启动崩溃与 Peter「it boots, it doesn't insta crash」的自述。

## 我可以参与的点
- **testing**：在 `queue.git/sched/proxy` 的 `0aabd2a8cd`（及后续修复）上跑 rcutorture tasks（复现 robot 的 4 vCPU/300s 配置）与 suspend/hibernate 场景，抓完整 dmesg 确认 `ttwu_do_wakeup()` 是 `blocked_head` 非空还是 `sleeping_owner` 非空被触发。
- **review**：复核 `ttwu_do_activate()`/`activate_blocked_waiters()`/`proxy_remove_from_sleeping_owner()` 的锁顺序与内存序（`smp_rmb`/`smp_wmb`），特别是 bot 报告与 John 指出的 `blocked_lock`/清 `blocked_head` 顺序问题。
- **debug**：在 rcutorture 下加临时 trace/自检，捕获违反不变量时任务的 `blocked_head`/`sleeping_owner`/`on_rq`/`sched_delayed` 状态，帮助定位竞态路径。

## 参考链接
- kernel test robot 报告（今日）: https://lore.kernel.org/all/20261217102619.b575c73e-lkp@intel.com/
- robot Closes 链接: https://lore.kernel.org/all/20261217102619.b575c73e-lkp@intel.com/
- 该 commit 所在分支/提交（报告给出）: https://git.kernel.org/cgit/linux/kernel/git/peterz/queue.git sched/proxy
- 前文 Peter 重写 patch 14 与 John 报告: https://lore.kernel.org/all/20261202035248.1210026-1-jstultz@google.com/
- tip-bot commit: 未获取到
- stable backport: 未获取到
