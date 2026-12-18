# sched/fair: Skip PELT on !CONFIG_SMP

## TL;DR

Mehmet Fide 的 RFC 单补丁希望在 `CONFIG_SMP=n` 内核上重新跳过 fair class 的 PELT 更新（`update_load_avg()`、`{attach,detach,remove}_entity_load_avg()`、`util_est_{enqueue,dequeue}()` 等），理由是自 `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 起 UP 内核开始跑完整的 PELT 记账，而单核没有负载均衡、schedutil 与 UCLAMP_TASK 又都依赖 SMP，这些平均值无人使用。作者在单核 Cortex-A5 的 Toradex Colibri VF50 上给出 7%–22% 的往返延迟改善；Christian Loehle 质疑此举把 SMP ifdef 以更糟的方式加回来，K Prateek Nayak 认为 schedutil UP 化才是正确方向，Peter Zijlstra 明确表示「为 UP 投入毫无意义」并推荐已有的全局 PELT 降开销补丁；**作者最终撤回 RFC**，并附 4.4 → 7.4-rc4 单核性能回退数据留档。

## 背景与问题

自 commit `cac5cefbade9 ("sched/smp: Make SMP unconditional")` 之后，`CONFIG_SMP=n` 内核也执行 fair class 的 PELT 更新；在此之前 `!SMP` 对 `update_load_avg()`（仅调 `cfs_rq_util_change()`）、`{attach,detach,remove}_entity_load_avg()`、`util_est_{enqueue,dequeue}()` 都有 stub。作者认为单 CPU 上没有任何东西需要这些平均值：

- 没有负载均衡；
- schedutil（以及它依赖的 `UCLAMP_TASK`）在 Kconfig 里依赖 SMP，UP 内核没有 schedutil；
- 组调度虽读 runnable average，但单 CPU 下 runnable 组在任何 cgroup_mode 都拿到 `tg->shares`，只有 `"tasks"` 模式会用 runnable average 缩放 `tg->shares`。

因此作者提议在这些函数入口用 `IS_ENABLED(CONFIG_SMP)` 提前返回，让 `detach_entity_cfs_rq()` 恢复对 `se->avg.last_update_time` 的判断（无更新时保持 0，仅 SMP 需要）。作者在 cover 备注中明确这是 RFC：不确定 UP 上 PELT 是否还有遗漏用途，也不确定 RT/DL/IRQ/HW pressure 的平均值是否应同样处理（它们此前也是 `!SMP` stub，目前仍在跑，而作者只测了 fair class）。

## 技术方案

单补丁（`kernel/sched/fair.c`，+24/-5）：

- `attach_entity_load_avg()`、`detach_entity_load_avg()`、`remove_entity_load_avg()` 开头加 `if (!IS_ENABLED(CONFIG_SMP)) return;`；
- `update_load_avg()` 在 `!IS_ENABLED(CONFIG_SMP)` 时只调用 `cfs_rq_util_change(cfs_rq, 0)` 后返回，不再取 `cfs_rq_clock_pelt()` 与做衰减；
- `util_est_enqueue()` / `util_est_dequeue()` 的判断改为 `if (!IS_ENABLED(CONFIG_SMP) || !sched_feat(UTIL_EST)) return;`；
- `detach_entity_cfs_rq()` 的早退条件改为 `if (IS_ENABLED(CONFIG_SMP) && !se->avg.last_update_time) return;`。

补丁在 `kernel/sched/fair.c` 共 7 处加 `IS_ENABLED(CONFIG_SMP)` 开关（作者回复中提到的数量）。作者说明副作用：打补丁后 `/proc/<pid>/sched` 与 sched debugfs 显示初始平均值，cgroup_mode `"tasks"` 退化为每组一个任务。作者验证了 VF50 上 cgroup v2 `cpu.weight 100:300` 的 1:3 划分、`cpu.max` 20% 得到 2010/10000 ms、cgroup 迁移、policy/nice 变更、fork/exec；PROVE_LOCKING 与 DEBUG_ATOMIC_SLEEP 内核无报告；ARM multi_v7_defconfig、x86_64 defconfig、x86_64 SMP=n、FAIR_GROUP_SCHED+CFS_BANDWIDTH、tinyconfig 编译 W=1 无新警告。备选方向（邮件未写成代码）：作者曾问「若七个 `IS_ENABLED` 太多，是否有可接受的形式」，讨论中指向的替代路线是让 schedutil 支持 UP、或采用 Peter 建议的通用 PELT 降开销补丁。

## 版本演进与当前进展

*current_version: v1（RFC，2026-11-30，`<20261129191929.854496-1-mehmet.fide@gmail.com>`，单补丁）*。

- 2026-11-30 03:19：RFC 发出，附 VF50 基准、系统调用/构建验证矩阵。
- 03:25 Christian Loehle 质疑 UP 上仍可能给 schedutil 用、且该方向把 SMP ifdef 加得更糟；03:32 作者澄清 `CPU_FREQ_GOV_SCHEDUTIL` 仍依赖 SMP，故当前 UP 无 schedutil，并反问是否有可接受形式；03:53 Christian 承认作者正确，但指出「现在大概只是去掉 Kconfig 依赖」，并称 scheduler folks 其实梦想彻底放弃 `CONFIG_SMP=n`。
- 11:54 K Prateek Nayak 认为「well-placed !IS_ENABLED(CONFIG_SMP)」在调度热路径里很丑，支持让 schedutil 支持 UP。
- 16:13 Peter Zijlstra 明确表态：99% 以上内核跑 SMP，投资 UP 毫无意义，只会产生无人关心的（多为琐碎）构建失败；并推荐此前一个让 PELT 全局更省的开销补丁（「a win for everybody」）。
- 23:39 作者回复「Fair enough, I withdraw the RFC」，并附单核 VF50 从 4.4 到 7.4-rc4 的性能退化数据。

## Maintainer 意见与讨论焦点

- **Peter Zijlstra（sched 维护者）**：否定为 UP 做专门优化的价值——「99% (probably more) of the Linux kernels out there run SMP. It makes absolutely no sense to invest in UP. All it generates are (mostly trivial) build failures that nobody cares about.」并转而指向一个对所有内核都有收益的 PELT 减负补丁（patch.msgid.link 链接，未转为 lore msgid）。
- **Christian Loehle（reviewer）**：先质疑 UP 上是否还需要 PELT 给 schedutil、并批评引入更糟的 SMP ifdef；在作者澄清 schedutil 依赖 SMP 后承认其正确，同时认为合理方向是去掉 schedutil 的 SMP 依赖（他还提到「scheduler folks dream of dropping support for CONFIG_SMP=n altogether」）。
- **K Prateek Nayak（reviewer）**：同意调度路径里撒 `!IS_ENABLED(CONFIG_SMP)` 很难看，认为让 UP 能编 schedutil 才是正确方向。
- **Mehmet Fide（作者）**：坚持测量数据真实（UP 板往返延迟 7%–22%），但接受维护者判断并撤回 RFC；留下性能回退历史数据供参考。
- 分歧焦点：UP 是否值得单独优化；最终由维护者明确否定，RFC 被作者撤回。

## 合入评估

*likelihood=rejected*。维护者 Peter Zijlstra 明确否决为 UP 专门投入，Christian 与 K Prateek 也都反对在调度路径继续堆 SMP ifdef，作者本人已撤回 RFC，补丁不可能以当前形式合入。*blocking_issues*：① 维护者明确反对为 `CONFIG_SMP=n` 做优化；② 方向建议改为让 schedutil 独立支持 UP 或减少 PELT 全局开销；③ 作者已撤回。*next_action*：无（RFC 已撤回）；相关优化可转向 schedutil UP 支持（见同日 cpufreq: schedutil 补丁）或通用 PELT 降开销工作。

## 效果评估

作者给出的数据（Toradex Colibri VF50：单核 Cortex-A5，`CONFIG_SMP=n`、PREEMPT_VOLUNTARY、HZ=100、FAIR_GROUP_SCHED；单位 us；default build 取三次启动均值，`-falign-functions=32` 取两次启动均值）：

| 测试 | default before | default after | align=32 before | align=32 after |
|------|---------------:|--------------:|----------------:|---------------:|
| pipe | 224 | 178 | 189 | 148 |
| futex | 272 | 221 | 248 | 213 |
| unix stream | 397 | 367 | 372 | 322 |
| sched_yield, 2 calls | 35 | 40 | 43 | 28 |

- 每次往返指令数：pipe 由 11800–11840 降到 10170；sched_yield 由 4805 降到 4020。
- sched_yield 对代码布局敏感：每次往返 L1 I-cache miss 在 default build 由 66 升到 98，在 `-falign-functions=32` build 由 98 降到 45。
- systemd 报告启动快 0.18 s（0.6%），为十次中位数。
- 作者撤回时附的单核历史回退数据（VF50，同一 initramfs 与编译器、各内核产品配置）：

| 测试 | 4.4 | 6.12 | 7.4 |
|------|----:|-----:|----:|
| pipe round trip, us | 72 | 106 | 196 |
| sched_yield, 2 calls | 12 | 22 | 38 |
| fork and exec, ms | 12.4 | 16.4 | 17.5 |

作者指出 7.4 这步中 `cac5cefbade9` 单独把 pipe 从 95–100 us 抬到 137–142 us。以上均为作者自测，无第三方独立复现。

## 我可以参与的点

- **discussion**：跟进 Peter 推荐的通用 PELT 降开销补丁，在 x86/arm64 上复跑其收益数据，判断是否足以覆盖 UP 场景的退化。
- **new_patch**：基于同日 `cpufreq: schedutil: Allow use on UP kernels` 的方向，评估去掉 schedutil 的 SMP 依赖后 UP 上 PELT/schedutil 的交互与测试覆盖。
- **testing**：若维护者考虑彻底去除 `CONFIG_SMP=n`，可汇总各架构 UP 构建失败清单作为讨论输入（当前阶段该 RFC 已撤回，无 patch 级测试需求）。

## 参考链接

- RFC 原帖: https://lore.kernel.org/all/20261129191929.854496-1-mehmet.fide@gmail.com/
- Christian Loehle 质疑: https://lore.kernel.org/all/f5f09e6d-a69e-497f-a740-a24849b75b6c@arm.com/
- 作者回复（澄清 schedutil 依赖 SMP）: https://lore.kernel.org/all/20261129193248.858301-1-mehmet.fide@gmail.com/
- Christian Loehle 后续回复: https://lore.kernel.org/all/cbddd151-dd01-4884-a485-8cda8cac789d@arm.com/
- K Prateek Nayak 回复: https://lore.kernel.org/all/4c3bf78f-55e3-411c-92fe-4eabaff6a23c@amd.com/
- Peter Zijlstra 回复: https://lore.kernel.org/all/20261130081348.GJ2668804@noisy.programming.kicks-ass.net/
- 作者撤回 RFC: https://lore.kernel.org/all/20261130153921.1569491-1-mehmet.fide@gmail.com/

---
id: sched-20261130-002
date: '2026-11-30'
subject: "sched/fair: Skip PELT on !CONFIG_SMP"
subsystem: sched
type: feature
status: stalled
severity: none
thread_root_msgid: "<20261129191929.854496-1-mehmet.fide@gmail.com>"
lore_url: "https://lore.kernel.org/all/20261129191929.854496-1-mehmet.fide@gmail.com/"
authors: [Mehmet Fide]
maintainers_involved: [Peter Zijlstra]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261129191929.854496-1-mehmet.fide@gmail.com>"
    date: '2026-11-30'
    summary: "在 fair.c 7 处加 IS_ENABLED(CONFIG_SMP) 早退，UP 上重新跳过 PELT/util_est 更新"
    review_outcome: "Christian/K Prateek 反对堆 SMP ifdef；Peter 明确否定为 UP 投入并推荐通用 PELT 降开销补丁；作者撤回 RFC"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: rejected
  blocking_issues:
    - "维护者 Peter Zijlstra 明确反对为 UP 专门优化"
    - "Christian Loehle 与 K Prateek Nayak 认为应让 schedutil 支持 UP 而非加 SMP ifdef"
    - "作者已撤回 RFC"
  next_action: "无（RFC 已撤回）；转向 schedutil UP 支持或通用 PELT 降开销补丁"
contribution_opportunities:
  - kind: discussion
    description: "复跑 Peter 推荐的通用 PELT 降开销补丁在 x86/arm64 的收益，评估能否覆盖 UP 退化"
  - kind: new_patch
    description: "基于同日 schedutil Allow use on UP kernels 方向，评估 UP 上 PELT 与 schedutil 的交互与测试覆盖"
generated_at: "2026-11-30T23:59:00+08:00"
source_email_count: 7
related_articles: []
tags: [cfs, perf]
---
