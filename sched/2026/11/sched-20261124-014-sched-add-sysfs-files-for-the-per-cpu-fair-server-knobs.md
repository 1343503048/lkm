# sched: Add sysfs files for the per-CPU fair_server knobs

## TL;DR

Sebastian Andrzej Siewior 的 RT throttling/接口整理系列 v4 的 patch 3/6：为每个 rq 增加 kobject，在 `/sys/kernel/sched/cpuX/` 下暴露 per-CPU 的 fair_server 带宽旋钮（`fair_server_{period,runtime}`），复用 debugfs 的 set 逻辑，作为替代 debugfs 配置 fair_server（v6.12 起接管 RT throttling 的 SCHED_DEADLINE server）的稳定 sysfs ABI。今日 Juri Lelli 建议统一单位并在文件名带后缀（`fair_server_{runtime,period}_ns`、`dl_{runtime,period}_ns`，仅 procfs 兼容路径从 us 转换），并补充 `Documentation/ABI/testing/sysfs-kernel-sched`；Sebastian 同意改 ns 并加 ABI 文档；Phil Auld 表示至少 fair_server 该加 `_ns`、同单位与否无强偏好；Juri 进一步解释 sub-us 配置在实践中无意义（DEADLINE 最小 runtime 1024ns、最小 period 100us，sub-us 精度不够），倾向全部用 ns。

## 背景与问题

自 v6.12 起写 `-1` 到 `sched_rt_runtime_us` 已不再关闭 RT throttling——该功能由 fair_server（per-CPU 的 SCHED_DEADLINE server）承担，但 fair_server 的 period/runtime 只存在于 debugfs，几乎没有文档。Sebastian 的系列（v2 2026-11-10 起、v3 2026-11-13 的 8 补丁、本次 v4 6 补丁）在把 DL admission control 迁到 sysfs 的同时，为 fair_server 提供稳定的 sysfs 接口。本 patch 为 v4 的 3/6：给每个 CPU 的 rq 加 kobject，暴露 `fair_server_period`/`fair_server_runtime`（当前实现复用 debugfs 的 set 逻辑）。

今日评审集中在两个 ABI 细节：

- **单位与命名不一致**：当前 `/sys/kernel/sched/` 下 `dl_*_us` 用 us，而 `cpuX/fair_server_*` 用 ns 且无后缀；新文件既然要取代 debugfs，应统一并把单位写进名字（`sched_attr` 与 dl_server 参数本身用 ns）。
- **缺少 ABI 文档**：这些文件与 2/6 的 `dl_{period,runtime}_us` 都应有 `Documentation/ABI/testing/sysfs-kernel-sched` 条目，说明单位、默认值、上下限、0/-1 的含义、admission 失败返回 `-EBUSY` 等。

## 技术方案

（承接 v2/v3 系列）patch 3/6 在 `/sys/kernel/sched/cpuX/` 下为每个 rq 建立 kobject，暴露 `fair_server_{period,runtime}` 两个属性并复用 debugfs 的 set 逻辑。作为系列 2/6（DL admission control 迁 sysfs）的配套，共同形成「全局 DL 参数在 `/sys/kernel/sched/dl_*`、per-CPU fair_server 参数在 `/sys/kernel/sched/cpuX/fair_server_*`」的接口布局。

今日讨论形成的修改方向（尚未出新版本）：

- 单位统一为 ns 并写入文件名：`cpuX/fair_server_{runtime,period}_ns`（保留数值与 debugfs 一致，迁移用户无换算）与 `dl_{runtime,period}_ns`，仅在 procfs 兼容路径从 us 转换；
- 新增 `Documentation/ABI/testing/sysfs-kernel-sched` 条目（含单位、默认值、limits、0/-1 语义、`-EBUSY` on admission failure）。

## 版本演进与当前进展

*current_version: v4（2026-11-23，`<20261123-sched_dl-v4-3-d523e4d960d3@linutronix.de>`，v4 6 补丁系列之 patch 3/6）*。该补丁从 v2（命名 `fair_server_{period,runtime}`，复用 debugfs 逻辑）延续到 v4；今日为 v4 评审，作者同意按 Juri 意见改成 ns 后缀并补 ABI 文档，预计随 v5 更新。

## Maintainer 意见与讨论焦点

- **Juri Lelli（sched/deadline 维护者）**：建议先统一单位再定名——`fair_server_{runtime,period}_ns` 与 `dl_{runtime,period}_ns`，只有 procfs 兼容路径做 us→ns 换算；指出当前 `/sys/kernel/sched/` 下 `dl_*_us`（us）与 `cpuX/fair_server_*`（ns 且无后缀）混用；要求补 `Documentation/ABI/testing/sysfs-kernel-sched` 条目（units/defaults/limits/0 与 -1 的含义/admission 失败的 `-EBUSY`）。随后补充：sub-us 配置在实践中无意义——DEADLINE 拒绝 runtime < 1024ns、任务与 dl-server 的 period < 100us，即使接受 ns 值，tick/hrtick 及开销下的执行精度也不足以分辨 sub-us 差异，因此「it's mostly about consistency」；对 fair_server 用 ns 可保持从 debugfs 迁移的值不变并匹配 `sched_attr`，而 `dl_*` 用 us 则匹配 procfs 与 `sched_deadline_period_{min,max}_us` sysctl，但「I'd lean towards ns everywhere」。
- **Sebastian Andrzej Siewior（作者，PREEMPT_RT 维护者）**：同意「I can do both in ns (or us depending what is easier/ more useful). Let me update that then.」；对 ABI 文档建议直接认可「Oh. That is a good one. Yes.」。
- **Phil Auld（reviewer）**：也注意到 fair 文件缺单位，「I'd certainly go along with adding the _ns to those at least. I don't have a strong preference about them both being the same unit if they are properly named.」；对 sub-us 配置是否有意义认为应由更懂 DL 的人决定。
- Juri 提醒 Sebastian 在按他建议改动前最好先听其他人意见（「it would be nice to hear from others in this thread before I make you do changes that others might not agree with」）；无 NAK。

## 合入评估

*likelihood=medium*。方向获 sched/deadline 维护者与 reviewer 支持，剩余为 ABI 命名/单位与文档的细节收敛，且是同系列（2/6、4/6）配套改动；但最终单位选择（全 ns vs dl 保 us）尚需作者与其他维护者确认。*blocking_issues*：单位/后缀命名未最终敲定（Juri 倾向全 ns、Phil 无强偏好、Sebastian 待改）；ABI 文档尚未补充。*next_action*：作者按讨论更新为 `*_ns` 并添加 `Documentation/ABI/testing/sysfs-kernel-sched` 条目，随 v5 重发。

## 效果评估

无性能数据；属 ABI 接口整理。Juri 说明了数值精度边界：DEADLINE 最小 runtime 1024ns、最小 period 100us，sub-us 差异在现有 tick/hrtick 精度下不可分辨，因此统一单位主要为一致性而非精度收益。

## 我可以参与的点

- **review**：核对 `fair_server_*_ns` 与 `dl_*_ns` 的默认值、0/-1 语义及 `-EBUSY` 返回在 ABI 文档与实现中一致；确认从 debugfs 迁移的数值契约（当前为 ns）。
- **testing**：在 debugfs 与 sysfs 并存的内核上对比同一组 period/runtime 值写入后的实际调度行为与回显，确认迁移前后数值无换算偏差。

## 参考链接

- v4 patch 3/6（被回复）: https://lore.kernel.org/all/20261123-sched_dl-v4-3-d523e4d960d3@linutronix.de/
- Juri 建议单位与 ABI 文档: https://lore.kernel.org/all/awVDG-ABOvj7zGRg@jlelli-thinkpadt14gen4.remote.csb/
- Sebastian 同意修改: https://lore.kernel.org/all/20261124080833.0I9HFgtf@linutronix.de/
- Juri 提醒听取他人意见: https://lore.kernel.org/all/awVgALGuilf2FMsT@jlelli-thinkpadt14gen4.remote.csb/
- Phil Auld 看法: https://lore.kernel.org/all/20261124151955.GA1855213@pauld.westford.csb/
- Juri 补充 sub-us 分析: https://lore.kernel.org/all/awWww6oWUrvRDjOV@jlelli-thinkpadt14gen4.remote.csb/

---
id: sched-20261124-014
date: '2026-11-24'
subject: "sched: Add sysfs files for the per-CPU fair_server knobs"
subsystem: sched
type: feature
status: under_review
severity: none
thread_root_msgid: "<20261123-sched_dl-v4-3-d523e4d960d3@linutronix.de>"
lore_url: "https://lore.kernel.org/all/awVDG-ABOvj7zGRg@jlelli-thinkpadt14gen4.remote.csb/"
authors: [Sebastian Andrzej Siewior]
maintainers_involved: [Juri Lelli]
current_version: v4
patch_series:
  - version: v4
    msgid: "<20261123-sched_dl-v4-3-d523e4d960d3@linutronix.de>"
    date: '2026-11-23'
    summary: "为每个 rq 增加 kobject，暴露 /sys/kernel/sched/cpuX/fair_server_{period,runtime}，复用 debugfs set 逻辑"
    review_outcome: "Juri 要求统一 ns 并带后缀、补 ABI 文档；作者同意改；Phil 同意至少加 _ns；sub-us 无实际意义"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues: ["单位/后缀命名待最终敲定", "ABI 文档尚未补充"]
  next_action: "作者更新为 *_ns 命名并补 Documentation/ABI/testing/sysfs-kernel-sched 后随 v5 重发"
contribution_opportunities:
  - kind: review
    description: "核对 *_ns 文件默认值、0/-1 语义、-EBUSY 与 ABI 文档一致"
  - kind: testing
    description: "对比 debugfs 与 sysfs 同值写入后的行为与回显，确认无换算偏差"
generated_at: "2026-11-25T09:00:00+08:00"
source_email_count: 5
related_articles: []
tags: [deadline, rt_bandwidth]
---
