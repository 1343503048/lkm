# sched/psi: Save IRQ accounting a trip to the clock

## TL;DR

Chris Down 的 3 补丁 PSI 性能优化系列（`[PATCH 1/3]` 至 `[PATCH 3/3]`）：① `psi_account_irqtime()` 去掉每次 tick/上下文切换里的 `cpu_clock()` 读取与 `record_times()` 调用（IRQ delta 本就直接进入 `PSI_IRQ_FULL`，剩余时间由 `get_recent_times()` 补齐）；② 调整 `struct psi_group` 布局把调度器频繁访问的字段收进第一个 cacheline，并把 `avgs_work` 的 work_struct 与 timer 按 cacheline 拆开避免 timer wheel 邻居操作污染热 cacheline；③ 强制 inline `psi_group_change()` 让 GCC 针对调用点特化。Johannes Weiner 对 1/3、2/3 给出 `Reviewed-by`，但对 3/3 的 i-cache 膨胀（+0.83% text、约 1.3k）表示担忧并要求在更真实文本段负载（如 web service）上测试。作者在三个补丁中都给出了 i9-14900HX 上的中位 RTT 数据（5215→5112 ns、5815→5622 ns、1864→1815 ns）。系列方向获认可、前两个补丁已有维护者 R-b，第三个补丁需补真实负载数据后可推进。

## 背景与问题

PSI（Pressure Stall Information）的 IRQ 时间记账与 group 状态变更路径位于每次 tick、上下文切换与任务状态变化的热路径上，是内核调度可观测性的主要开销来源之一：

- `psi_account_irqtime()` 在每个 tick 和上下文切换时运行；若自上次以来有 IRQ 时间，它会读取 `cpu_clock()` 并对层级上每一级调用 `record_times()`，再把 delta 加到 `PSI_IRQ_FULL`。该路径在 commit `b0bc1c75f304`（"sched/psi: skip irqtime accounting when no new irq time has elapsed"）中已被优化过一次，说明生产环境对其开销敏感。
- `psi_group_change()` 读取 `struct psi_group` 首 cacheline 的 `parent`、`pcpu`、`enabled`（同时首 cacheline 还放着 `avgs_lock`）、第二 cacheline 的 `avgs_work` pending bit 和第 11 个 cacheline 的 `rtpoll_states`；跨 cacheline 访问 + 相邻 timer 修改导致的 cacheline 抖动增加了热路径开销。
- `psi_task_change()`/`psi_task_switch()` 对每一级 hierarchy 调用 `psi_group_change()`，而后者体积较大且有 5 个调用点，编译器默认不会内联，从而失去按调用点常量折叠掩码的机会。

今天（12-15）本日缓存中收到的是 Johannes Weiner 对这三个补丁的回复（补丁正文以引用形式包含），讨论焦点集中在 3/3 的代码膨胀与 i-cache 压力，以及 1/3 的历史合理性、2/3 的布局技巧是否稳健。

## 技术方案

- **1/3 `sched/psi: Save IRQ accounting a trip to the clock`**：
  - `psi_account_irqtime()` 的 IRQ delta 来自 `irq_time_read()` 并直接累加到 `PSI_IRQ_FULL`；`record_times()` 的作用只是把活跃任务状态已经过去的时长提前搬入各自 bucket，而 `get_recent_times()` 在读取时本来就会补上尚未记录的 elapsed 时间。因此删除 `cpu_clock()` 读取与对每一级 hierarchy 的 `record_times()` 调用。
  - 效果数据（作者）：两个任务 pin 到同一 CPU、各自在 5 层深 cgroup 中，通过 loopback 互相收发 UDP datagram；i9-14900HX 上中位往返延迟 **5215 ns → 5112 ns**。
  - 作者附 `Signed-off-by`；Johannes 回帖指出从历史看 `PSI_IRQ_FULL` 的 delta 一直由外部来源提供、从未通过 `test_states()`/`record_times()` 机制计算，这很可能是无人注意到的模式复制，并给 `Reviewed-by: Johannes Weiner`。
- **2/3 `sched/psi: Mind cachelines when laying out psi_group`**：
  - 把 `pcpu`、`enabled`、`rtpoll_states`、`avgs_work` 移到 `parent` 之后，使 `psi_group_change()` 访问的字段集中在第一个 cacheline；`rtpoll_min_period` 随之移动以保证 `avgs_work` 被拆在正确位置——`work_struct`（含 pending bit）结束第一 cacheline，其 timer 从第二 cacheline 开始，避免 timer wheel 在移除邻居 pending timer 时写其 list 指针而弄脏每个 CPU 都在读的 cacheline。
  - 结构体总体大小保持 768 字节（作者机器）。效果数据：让一个任务在单 CPU 上通过 pipes 依次唤醒 1500 个其他任务，每个任务位于独立 9 层深 cgroup；i9-14900HX 上中位往返延迟 **5815 ns → 5622 ns**。
  - Johannes：`Ack.` + `Reviewed-by: Johannes Weiner`，并评论「Lol, that's clever if not very robust. Thanks for adding the comment in the code for posterity.」
- **3/3 `sched/psi: Inline psi_group_change()`**：
  - `psi_task_change()` 与 `psi_task_switch()` 对每级 hierarchy 调用 `psi_group_change()`；强制 inline 让 GCC 能为每个调用点特化——例如 `psi_task_switch()` 为传入任务设置 `TSK_ONCPU` 时，clear/set masks 在编译期已知，GCC 可消掉对其中位的两个循环。普通 `inline` 下 GCC 因函数较大且有 5 个调用点仍保持 out-of-line。
  - 代码体积代价（作者，x86_64 GCC 16.2.1 `bloat-o-meter` on `kernel/sched/build_utility.o`，不计仅移动的字符串常量）：`psi_task_switch` 730→1707（+977）、`psi_task_change` 256→760（+504）、`psi_cgroup_restart` 283→567（+284）、新增 `test_states` 201、`.cold` 段 +256、`psi_group_change` −727（out-of-line 版消失）等，**Total 164409→165766，+0.83%**；clang 23.1.5 下同三个函数约增长 **2.0k**。
  - 效果数据：i9-14900HX 上两任务 pin 到一个 CPU、各自 5 层深 cgroup，`perf bench sched pipe -l 500000 -G <cgroup>,<cgroup>` 中位 **1864 ns → 1815 ns**。
  - Johannes 回复表示担忧：对文本段更真实的负载来说 i$（instruction cache）压力会上升，问「Would you be able to test this on, say, a web service?」——尚未回应，也未给 R-b。

## 版本演进与当前进展

*current_version: v1（2026-12-14 发出，cover `<cover.1797236338.git.chris@chrisdown.name>`；本日缓存收到 12-15 凌晨 Johannes 的逐补丁回复）*。

- v1（2026-12-14）：三补丁系列同时发出，每补丁带完整设计说明与 i9-14900HX 中位延迟数据；12-15 凌晨（00:07–00:31 CST）Johannes Weiner 连续回复 1/3、2/3、3/3。
- 1/3：Johannes 给 `Reviewed-by`，并补充了历史背景（`PSI_IRQ_FULL` delta 一直外部来源、`record_times()` 从未参与，可能是模式复制）。
- 2/3：Johannes `Ack` + `Reviewed-by`，认可 cacheline 拆分技巧（并提示其稳健性有限，肯定作者写了注释）。
- 3/3：Johannes 未给 R-b，提出 i$ 压力担忧并要求补 web service 类真实负载测试。
- 本日无新版本、无作者的后续回复。

## Maintainer 意见与讨论焦点

- **Johannes Weiner（PSI 维护者）**：
  - 1/3：认可并给 `Reviewed-by`；解释从 git 历史看 `PSI_IRQ_FULL` delta 一直由外部来源提供、从不经过 `test_states()`/`record_times()` 机制，这处逻辑很可能是无人发现的历史遗留模式复制——支持删除。
  - 2/3：`Ack` + `Reviewed-by`；评论这处「把 work_struct 与 timer 跨 cacheline 拆开、避免 timer wheel 邻居写指针弄脏热 cacheline」的做法「clever if not very robust」，感谢在代码里留注释。
  - 3/3：唯一反对/保留意见——`Hrmm. I'd be worried about i$ pressure on workloads with a more realistic text segment.` 并要求在 web service 类负载上测试；在给出真实负载数据前未认可该补丁。
- **Chris Down（作者）**：三个补丁均提供了 i9-14900HX 上的中位延迟测量（3 个微基准），但尚未回应 3/3 的 web service 测试要求。
- **争议与未解决点**：① 3/3 的代码膨胀（x86_64 GCC +0.83%、clang ~2.0k，主要使 `psi_task_switch`/`psi_task_change`/`psi_cgroup_restart` 变大）是否会在真实大文本段负载上造成 i-cache 回退——这是当前唯一未决点；② 2/3 的 cacheline 拆分依赖 `work_struct` 布局与 timer 起点（Johannes 称「not very robust」），其长期可维护性需靠注释与结构体断言维系；③ 系列无其他维护者（如 Peter Zijlstra）表态；④ 三补丁的性能数据均来自同一台 i9-14900HX 与微基准，缺服务器/其它架构数据。

## 合入评估

*likelihood=high*。系列为纯性能优化、体积小（3 补丁），1/3 与 2/3 已有维护者 Johannes Weiner 的 `Reviewed-by`，方向与数据均被接受；仅 3/3 被要求补真实负载（i-cache 压力）测试，且 Johannes 的担忧属条件性而非 NAK。

*blocking_issues*：① 3/3 需在更多真实文本段负载（web service 等）上验证 i$ 压力/性能，目前只有微基准；② 2/3 的 cacheline 布局技巧稳健性依赖注释与布局细节（Johannes 提示「not very robust」）；③ 缺 Peter Zijlstra 等其它 sched 维护者表态；④ 三补丁的收益数据仅来自单一 i9-14900HX 微基准，缺其它平台（含服务器、arm64）验证；⑤ 1/3 删除 `record_times()` 后若有依赖其对活跃状态提前入桶的外部消费者（如非 `get_recent_times()` 路径）需确认无影响。*next_action*：Chris Down 回应 3/3 的 web service 测试请求并附真实负载数据（或同意 drop 3/3 单独推进 1/3、2/3）；Johannes/其它维护者评审 3/3 后收取。

## 效果评估

三个补丁均给出了作者的微基准数字（i9-14900HX，均为两个任务 pin 到同一 CPU 的 loopback/pipe 场景）：

- 1/3（UDP loopback，5 层 cgroup，中位 RTT）：**5215 ns → 5112 ns**。
- 2/3（单任务通过 pipe 依次唤醒 1500 个任务，每任务独立 9 层 cgroup，中位 RTT）：**5815 ns → 5622 ns**。
- 3/3（`perf bench sched pipe -l 500000 -G <cgroup>,<cgroup>`，两任务各 5 层 cgroup，中位）：**1864 ns → 1815 ns**；代码体积：x86_64 GCC 16.2.1 `build_utility.o` total 164409→165766（**+0.83%**），clang 23.1.5 同三函数约 **+2.0k**。

注意：3/3 的收益是单 CPU 微基准数字，作者未测大文本段/真实服务负载下的 i-cache 影响（Johannes 要求补测）；1/3、2/3 的数字为单机单次场景中位值，未见跨架构/跨机器重复验证。

## 我可以参与的点

- **testing**：在更真实文本段负载下测试 3/3 的 i-cache 影响——例如 web 服务（nginx/h2o/数据库代理）、多进程吞吐型服务或带大量代码路径的用户态/内核态混合负载，对比 inline 前后 `perf bench`/吞吐/`iTLB`/L1i miss 指标并回帖，直接回应 Johannes 的担忧。
- **testing**：在服务器平台（x86 多核服务器、arm64）与不同并发/层级 cgroup 深度下复跑 1/3、2/3 的 loopback/pipe 场景，验证收益是否可迁移；补 `perf stat` 观察 `psi_group_change()` 热 cacheline 的 L1d miss。 
- **review**：审阅 2/3 的结构体布局（`struct psi_group` 字段顺序、`avgs_work` 跨 cacheline 拆分的静态断言/注释是否足够防止后续字段插入破坏布局）；核对 1/3 删除 `record_times()` 后所有 `PSI_IRQ_FULL` 读取路径（`psi_show`/trigger/`get_recent_times`）仍能得到等价 elapsed 时间。
- **discussion**：在列表支持把已有 R-b 的 1/3、2/3 与有争议的 3/3 拆分推进（或补测后再合并），并请 Peter Zijlstra 等对 inline 策略给出意见。

## 参考链接

- cover: https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/
- patch 1/3 线程与 Johannes 的 Reviewed-by: https://lore.kernel.org/all/ayAUXN-mIOVMDEbg@cmpxchg.org/
- patch 2/3 线程与 Johannes 的 Reviewed-by: https://lore.kernel.org/all/ayAV_AMexfDO0FtM@cmpxchg.org/
- patch 3/3 线程与 Johannes 的质疑: https://lore.kernel.org/all/ayAZ4uNpKZVXLpJE@cmpxchg.org/
- patch 3/3 原帖: https://lore.kernel.org/all/f5ba3a23fceb81df08a3fad2db5ab987cfd96e48.1797236338.git.chris@chrisdown.name/
- tip-bot commit / stable backport: 未获取到

---
id: sched-20261215-012
date: '2026-12-15'
subject: "sched/psi: Save IRQ accounting a trip to the clock"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<cover.1797236338.git.chris@chrisdown.name>"
lore_url: "https://lore.kernel.org/all/cover.1797236338.git.chris@chrisdown.name/"
authors: [Chris Down]
maintainers_involved: [Johannes Weiner]
current_version: v1
patch_series:
  - version: v1
    msgid: "<cover.1797236338.git.chris@chrisdown.name>"
    date: '2026-12-14'
    summary: "3 补丁 PSI 热路径优化：1/3 psi_account_irqtime 去掉 cpu_clock() 与 record_times()；2/3 psi_group 字段按 cacheline 重排并拆分 avgs_work work_struct/timer；3/3 强制 inline psi_group_change() 供 GCC 特化调用点"
    review_outcome: "Johannes 对 1/3、2/3 给 Reviewed-by；对 3/3 担忧 i$ 压力并要求在 web service 类真实负载测试；作者尚未回应 3/3 要求"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
    - "3/3 需在真实文本段负载（web service 等）验证 i$ 压力/性能，目前仅微基准"
    - "2/3 cacheline 布局技巧稳健性依赖注释与布局细节（Johannes：not very robust）"
    - "缺 Peter Zijlstra 等其它 sched 维护者表态"
    - "收益数据仅单机 i9-14900HX 微基准，缺服务器/其它架构验证"
    - "需确认删除 record_times 后所有 PSI_IRQ_FULL 读取路径等价"
  next_action: "Chris 回应 3/3 的 web service 测试要求并附真实负载数据（或拆分先推进 1/3、2/3）；维护者评审 3/3 后收取"
contribution_opportunities:
  - kind: testing
    description: "在 web 服务/大文本段负载下测 3/3 inline 的 i-cache 影响（吞吐、L1i/iTLB miss），回应 Johannes"
  - kind: testing
    description: "x86 服务器/arm64 与不同 cgroup 层级深度复跑 1/3、2/3 loopback/pipe 并测 L1d miss"
  - kind: review
    description: "审 psi_group 布局静态断言/注释与 avgs_work 跨 cacheline 拆分；核对删除 record_times 后 PSI_IRQ_FULL 读取路径等价"
  - kind: discussion
    description: "建议把已有 R-b 的 1/3、2/3 与有争议的 3/3 拆分推进，并请 Peter 等对 inline 策略表态"
generated_at: "2026-12-15T23:59:00+08:00"
source_email_count: 3
related_articles: []
tags: [psi, perf]
---
