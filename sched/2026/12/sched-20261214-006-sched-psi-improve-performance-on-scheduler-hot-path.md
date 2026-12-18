# sched/psi: Improve performance on scheduler hot path

## TL;DR

Chris Down 发出 3 补丁系列（v1，2026-12-14）削减 PSI 在调度器热路径上的开销：① `psi_account_irqtime()` 不再每次读 clock 并逐层调用 `record_times()`；② 调整 `struct psi_group` 布局，把调度器读取的 `parent`/`pcpu`/`enabled`/`rtpoll_states` 与 `avgs_work` 的 pending 位放进第一条 cacheline；③ 将 `psi_group_change()` 强制内联以让 GCC 对调用点特化（代价约 +1.3K 文本，作者表示不想要可以 drop）。动机是 PSI 调度钩子是 wakeup/上下文切换开销的可见部分（两个任务位于 5 层深 cgroup 时 `perf bench sched pipe` 每操作比 `psi=0` 慢约 19%）。i9-14900HX 上整体系列：`perf bench sched pipe -G` 1861→1815 ns/op、UDP loopback ping-pong 5215→5014 ns/round trip、1500 任务轮流唤醒 5909→5485 ns/round trip。v1 刚发出，暂无 review。

## 背景与问题

PSI（Pressure Stall Information）在任务状态变化、tick、上下文切换等调度器热路径上运行 `psi_task_change()`/`psi_task_switch()`/`psi_account_irqtime()`。作者实测（两个任务分别放在五层深的 cgroup 中）：默认开启 PSI 时 `perf bench sched pipe` 每操作约比 `psi=0` 慢 19%，说明 PSI 钩子开销在频繁唤醒/切换场景下不可忽略。系列定位为「shaves a little off that overhead and does a spot of housekeeping」。

具体可优化的点：

1. **`psi_account_irqtime()` 不必要的 clock 读与逐层记账**：它每个 tick 和上下文切换运行；当有新 IRQ time 时，会读 `cpu_clock()` 并对层级每一级调用 `record_times()` 后才把 delta 加到 `PSI_IRQ_FULL`。作者引用历史提交 `b0bc1c75f304 ("sched/psi: skip irqtime accounting when no new irq time has elapsed")` 说明该路径重要；但 IRQ delta 来自 `irq_time_read()` 并直接进 `PSI_IRQ_FULL`，`record_times()` 只是提前把流逝时间记入活跃任务状态的 bucket，而 `get_recent_times()` 本来就会补上未记录的流逝时间，因此 clock 读与 `record_times()` 可去掉。
2. **`struct psi_group` 缓存行布局差**：`psi_group_change()` 从第一条 cacheline 读 `parent`/`pcpu`/`enabled`、从第二条读 `avgs_work` 的 pending 位、从第十一条读 `rtpoll_states`，且第一条还放着 `avgs_lock`；`avgs_work` 的 timer 指针在第二条 cacheline，timer wheel 在删除相邻 timer 时会写 pending timer 的 list 指针，导致每个 CPU 都把该 cacheline 弄脏。
3. **`psi_group_change()` 未被内联**：`psi_task_change()` 与 `psi_task_switch()` 对层级每级调用它；GCC 因函数较大且有 5 个调用点而保持 out-of-line，plain inline 不足以内联；强制内联后编译器可对已知的 clear/set mask 消除位循环。

## 技术方案

3 补丁（`kernel/sched/psi.c` 与 `include/linux/psi_types.h`，共 20 insertions / 17 deletions；base-commit `af472be82873f9e0f184a44ec22aabb3a88c9577`）：

1. **`sched/psi: Save IRQ accounting a trip to the clock`**（`psi.c` −5 行）：在 `psi_account_irqtime()` 中删除 `u64 now;`、`now = cpu_clock(cpu);` 与循环内的 `record_times(groupc, now);`，只保留 `groupc->times[PSI_IRQ_FULL] += delta;` 及 rtpoll 触发。理由：未记录的流逝时间会由 `get_recent_times()` 补上，`record_times()` 仅是提前落账。
2. **`sched/psi: Mind cachelines when laying out psi_group`**（`psi_types.h` +17/−9）：把 `struct psi_group` 前部重排为 `parent ____cacheline_aligned_in_smp`、`pcpu`、`enabled`、`rtpoll_states`、`rtpoll_min_period`、`avgs_work`、`avgs_lock`，注释说明第一条 cacheline 是调度器每个任务状态变化都读的字段；`rtpoll_min_period` 随之移动以让 `avgs_work` 恰好被切分——其 `work_struct`（含 pending 位）占据第一条 cacheline 结尾、timer 从第二条开始，避免 timer wheel 操作弄脏第一条 cacheline。作者给出的布局：`parent` 0、`pcpu` 8、`enabled` 16、`rtpoll_states` 20、`rtpoll_min_period` 24、`avgs_work` 32（88 字节）、`avgs_lock` 120；结构体整体大小在该系统上保持 768 字节。
3. **`sched/psi: Inline psi_group_change()`**（`psi.c` +3/−3）：把 `static void psi_group_change(...)` 改为 `static __always_inline void psi_group_change(...)`。作者用 bloat-o-meter 在 x86_64 / GCC 16.2.1 的 `kernel/sched/build_utility.o` 上测得总大小 +0.83%（Before 164409 / After 165766；`psi_task_switch` 730→1707、`psi_task_change` 256→760、`psi_cgroup_restart` 283→567、`test_states` 新增 201、`psi_group_change` 727 消失等；不含仅移动的字符串常量）；Clang 23.1.5 下同样三个函数约增大 2.0K。作者明确这是 trade-off，「so I can drop this if not desired」。

备选/取舍：cover 明确 patch 3 的代码体积增长是可选的；patch 2 的字段重排需在保持 768 字节结构体大小下让 `avgs_work` 的 timer 落在第二条 cacheline，作者为此把 `rtpoll_min_period` 一起上移。系列未提及其它被放弃的方案。

## 版本演进与当前进展

*current_version: v1（2026-12-14，`<cover.1797236338.git.chris@chrisdown.name>`，3 补丁）*。

- v1（2026-12-14）：0/3 cover 与 1/3、2/3、3/3 共 4 封邮件发出；带完整 benchmark 数据与 bloat-o-meter 结果。本日无任何 review 回复，无后续版本。

## Maintainer 意见与讨论焦点

本日无维护者或社区成员回复，暂无讨论焦点。作者自己提出的两个可争议点：① patch 3 强制内联带来的文本膨胀（GCC +0.83%、Clang 约 +2.0K），作者主动表示可按维护者偏好 drop；② patch 2 的 cacheline 布局调整依赖 `avgs_work` 的 `work_struct` pending 位与 timer 分居两条 cacheline，需要确认在不同 config/架构（cacheline 大小、`CONFIG_SMP` 与否）下仍成立。维护者（Johannes Weiner、Suren Baghdasaryan、Peter Zijlstra 等）尚未表态。

## 合入评估

*likelihood=medium*。系列小（3 补丁、20+/17− 行）、动机与数字清晰（多处 ns 级改善），且每枚补丁独立可拆（patch 1 纯删除、patch 2 布局、patch 3 可选内联），合入路径简单；但 v1 刚发出、无任何 review/ack，patch 3 的文本膨胀与 patch 2 的 cacheline 布局细节可能需要维护者确认（尤其不同架构/cacheline 尺寸与非 SMP 配置），且 PSI 维护者可能对 `psi_account_irqtime()` 删除 `record_times()` 的语义（rtpoll/trigger 读值时机）要求复核。*blocking_issues*：① 无 PSI/调度维护者 review；② patch 3 文本膨胀取舍待定；③ patch 2 布局在其它配置/cacheline 尺寸下的正确性待确认。*next_action*：作者等待 Johannes/Suren/Peter 评审，按反馈决定是否保留 patch 3、必要时调整 patch 2 对齐方式或拆分为独立补丁收取。

## 效果评估

作者给出完整实测（i9-14900HX，所有任务在同一 CPU）：

- 整体系列（cover）：`perf bench sched pipe -G` 1861→1815 ns/op；loopback UDP ping-pong 5215→5014 ns/round trip；1500 个任务轮流唤醒 5909→5485 ns/round trip。PSI 开销背景：两个任务在 5 层深 cgroup 时 `perf bench sched pipe` 每操作比 `psi=0` 慢约 19%。
- patch 1：两任务 pin 到一个 CPU、各在 5 层深 cgroup，经 loopback 互发 UDP 的中位 round trip 5215→5112 ns。
- patch 2：一个任务经 pipe 轮流唤醒 1500 个任务（各自独占 9 层深 cgroup，全部在一个 CPU 上），中位 round trip 5815→5622 ns；结构体大小保持 768 字节。
- patch 3：`perf bench sched pipe -l 500000 -G <cgroup>,<cgroup>` 中位数 1864→1815 ns；bloat-o-meter 在 x86_64 GCC 16.2.1 上总大小 +0.83%（+1357 字节），Clang 23.1.5 下三个函数约 +2.0K。

以上均为作者自测数据；无第三方复测。

## 我可以参与的点

- **testing**：在不同 CPU/架构（含大 cacheline 如 128B 的 arm64/powerpc 与非 SMP 配置）复跑 patch 2 的 1500 任务轮流唤醒场景，确认 `avgs_work` 的 pending 位与 timer 始终分处两条 cacheline、结构体尺寸与性能收益成立。
- **testing**：复跑 `perf bench sched pipe -G`、UDP ping-pong 与 schbench 等，验证 patch 3 内联在 Clang 构建（+2.0K 文本）与不同分支预测/指令缓存压力下是否净收益。
- **review**：核对 patch 1 删除 `record_times()` 后 PSI trigger/rtpoll 读 `get_recent_times()` 的结果是否与之前一致（尤其 IRQ_FULL 的 accounting 时间与 `psi_avgs_work` 读取时点）。
- **discussion**：在列表请 PSI 维护者明确 patch 3 是否可接受文本膨胀，或是否应改为 `inline` + 重构减少调用点。

## 参考链接

- v1 cover（0/3）: https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/
- patch 1/3 Save IRQ accounting a trip to the clock: https://lore.kernel.org/all/41471f8579793fbccc090038c49cbe848c533a76.1797236338.git.chris@chrisdown.name/
- patch 2/3 Mind cachelines when laying out psi_group: https://lore.kernel.org/all/7c7782c0c86b54ae2259f5833c52ab08e36a0f76.1797236338.git.chris@chrisdown.name/
- patch 3/3 Inline psi_group_change(): https://lore.kernel.org/all/f5ba3a23fceb81df08a3fad2db5ab987cfd96e48.1797236338.git.chris@chrisdown.name/
- 历史提交 b0bc1c75f304（正文引用，lore 链接未获取到）: 未获取到
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261214-006
date: '2026-12-14'
subject: "sched/psi: Improve performance on scheduler hot path"
subsystem: sched
type: feature
status: under_review
severity: low
thread_root_msgid: "<cover.1797236338.git.chris@chrisdown.name>"
lore_url: "https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/"
authors: [Chris Down]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<cover.1797236338.git.chris@chrisdown.name>"
    date: '2026-12-14'
    summary: "3 补丁降低 PSI 热路径开销：psi_account_irqtime 去掉 clock/record_times；psi_group 首 cacheline 布局；psi_group_change 强制内联（可 drop）"
    review_outcome: "v1 刚发出，暂无 review 意见"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "无 PSI/调度维护者 review"
    - "patch 3 强制内联文本膨胀（GCC +0.83%，Clang 约 +2.0K）取舍待定"
    - "patch 2 cacheline 布局在其它架构/cacheline 尺寸/非 SMP 下待确认"
  next_action: "等待 Johannes/Suren/Peter 评审，按反馈决定保留 patch 3 及是否调整 patch 2 布局或拆分收取"
contribution_opportunities:
  - kind: testing
    description: "在 128B cacheline 架构与非 SMP 配置复跑 patch 2 的 1500 任务唤醒场景，核对 avgs_work pending 位与 timer 分处两条 cacheline"
  - kind: testing
    description: "在 Clang 构建与不同负载下复测 patch 3 内联的指令缓存/性能净收益"
  - kind: review
    description: "核对 patch 1 去掉 record_times() 后 PSI trigger/rtpoll 读取 get_recent_times() 的结果一致性"
  - kind: discussion
    description: "请 PSI 维护者明确 patch 3 是否接受文本膨胀或需重构调用点"
generated_at: "2026-12-14T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [psi, perf]
---
