# sched_clock: Potential timestamp inconsistency during sched_clock_poll() after resume

## TL;DR

Jeongho Choi（Samsung）报告一个生产 ARM64 平台（Android Common Kernel 6.18）上的 `sched_clock()` 时间戳不一致 bug：两次意外的 IPC 超时（配置 10 ms，但超时日志时间戳只过了约 33–35 us）都伴随另一 CPU 上执行 `sched_clock_poll()`；驱动用 `sched_clock()` 做超时判断并在打印超时消息时再次读取，推断 `sched_clock()` 曾短暂返回异常偏大的时间戳。作者定位到 `sched_clock_resume()` 只更新 `read_data[0]` 的 `epoch_cyc`，而 commit `1139c71df5ca`（"time/sched_clock: Swap update_clock_read_data() latch writes"）引入的 latch 写顺序会在刷新前把读者导向旧 `read_data[1]`，使 `sched_clock_poll()` 之后的并发 `sched_clock()` 可能读到 suspend 前的 epoch cycle（硬件计数器在 suspend 期间继续计数时时间戳会多出 suspend 期间增量）。作者用临时调试插桩在 odd 拷贝窗口内读到 backward jump 约 7.42 秒（与两 epoch_cyc 差在 25.6 MHz 下吻合），但尚未在原始 IPC 超时中直接捕获错误时间戳；目前没有修复补丁，询问这是否为 `1139c71df5ca` 的回归、以及是否应在 `sched_clock_resume()` 中保证两份拷贝一致。值得关注，属新报告、尚无维护者回复。

## 背景与问题

sched_clock 提供调度/计时相关时间戳，底层通过 seqcount latch（`read_data[0]`/`read_data[1]` 两份拷贝）在更新时允许无锁读取。报告背景：

- 生产 ARM64 平台运行 Android Common Kernel 6.18，出现两次意外 IPC 超时；配置超时 10 ms，但超时日志中的时间戳显示只经过约 33–35 us。
- 两次发生都恰逢另一 CPU 执行 `sched_clock_poll()`。
- 驱动用 `sched_clock()` 做超时决策，并在打印超时消息时再次读取，因此怀疑 `sched_clock()` 在一个窗口内短暂返回了异常偏大的时间戳。

作者排查发现 `sched_clock_resume()` 与 `update_clock_read_data()` 的交互可能有问题：`sched_clock_resume()` 只更新 `read_data[0]` 的 `epoch_cyc`，让 `read_data[1]` 保留 suspend 之前的 epoch cycle；而 commit `1139c71df5ca`（"time/sched_clock: Swap update_clock_read_data() latch writes"）改变了 `update_clock_read_data()` 的 latch 写顺序，先 `write_seqcount_latch_begin(&cd.seq)`，写 `cd.read_data[0] = *rd`，`write_seqcount_latch(&cd.seq)` 将读者切到 odd 拷贝，然后才 `cd.read_data[1] = *rd`，最后 `write_seqcount_latch_end(&cd.seq)`。因此 `sched_clock_poll()` 在 resume 后执行时，另一 CPU 的并发 `sched_clock()` 可能访问尚未刷新的旧 odd 拷贝。在硬件计数器 suspend 期间继续前进的平台上，这会让 `sched_clock()` 临时返回包含 suspend 期间计数器增量的时间戳（本例中表现为向后跳约 7.42 秒）。

影响范围：报告只在单个 ARM64 生产平台与 Android 6.18 上观察到，尚未在原始 IPC 超时中直接抓到错误时间戳；若成立，会影响所有在 suspend/resume 后使用 `sched_clock()` 做超时/延迟判断且平台计数器在 suspend 时不停止的系统，可能造成误超时或单调性破坏（backward jump）。根因是否为 `1139c71df5ca` 引入仍是作者的疑问，需要 timekeeping/sched_clock 维护者确认。

## 技术方案

本日没有补丁或 diff 发出；作者的机制分析如下：

1. `sched_clock_resume()` 只写 `read_data[0].epoch_cyc`，不刷新 `read_data[1]`，两份 seqcount latch 拷贝出现不一致。
2. `update_clock_read_data()` 在 `1139c71df5ca` 后的写顺序为：

```c
write_seqcount_latch_begin(&cd.seq);
cd.read_data[0] = *rd;
write_seqcount_latch(&cd.seq);
cd.read_data[1] = *rd;
write_seqcount_latch_end(&cd.seq);
```

`write_seqcount_latch()` 在刷新 odd 拷贝之前就推进序号，使并发读者进入 odd 拷贝窗口时可读到 suspend 前的 `read_data[1]`。
3. 因此 resume 后 `sched_clock_poll()` 与另一 CPU 的 `sched_clock()` 并发时，后者可能基于旧 `epoch_cyc` 计算时间戳，在「硬件计数器跨 suspend 继续走」的平台上临时多出 suspend 期间的总量（本例约 7.42 秒）。
4. 作者验证实验：在 suspend/resume 后的 odd 序列窗口内用临时调试插桩读取 `sched_clock()`，并打印两个 epoch cycle 与前后值（见效果评估）；结果支持 stale odd 拷贝可以产生不一致时间戳。
5. 作者提出的两个问题而非最终修法：这是否是 commit `1139c71df5ca` 引入的意外回归？是否应在 `sched_clock_resume()` 里保证两份拷贝一致（例如同步更新 `read_data[1]` 或采用正确的 latch 更新顺序）才是合适修复？邮件未给出具体代码补丁、未讨论其它备选（如调整 `update_clock_read_data()` 写顺序、在 resume 路径使用 latch 更新、或对 suspend 期间计数器做补偿）的取舍。

## 版本演进与当前进展

*current_version: null（本日仅 bug 报告，无补丁版本与 patch msgid）*。

- 2026-12-08（今天）：Jeongho Choi 发出 `[BUG]` 报告（msgid `<axfXaC2/uW/INh/C@KORCO121415.samsungds.net>`，18:09 +08:00），描述两次 IPC 超时与 `sched_clock_poll()` 并发、定位到 `sched_clock_resume()`/`update_clock_read_data()` 与 `1139c71df5ca` 的交互，并附临时调试插桩数据；尚无任何回复或补丁。

## Maintainer 意见与讨论焦点

- 本日缓存中没有维护者或社区成员的回复（未获取到任何 review 意见）；timekeeping/sched_clock 相关维护者（如 Thomas Gleixner、John Stultz、Stephen Boyd 等）的态度未知。
- 报告本身提出的疑问即讨论焦点：① commit `1139c71df5ca`（"time/sched_clock: Swap update_clock_read_data() latch writes"）是否为此不一致的引入点；② `sched_clock_resume()` 只更新 `read_data[0]` 而留下 stale `read_data[1]` 是否本就要求同时保证两份拷贝一致；③ `update_clock_read_data()` 的 latch 写序（先 `write_seqcount_latch()` 再写 odd 拷贝）在并发读者下的正确性是否依赖 odd 拷贝始终最新。
- 证据边界：作者明确「While this experiment confirms that the stale odd copy can produce an inconsistent timestamp, we have not yet directly captured the incorrect timestamp during the original IPC timeout.」，因此原始生产超时与 `sched_clock()` 异常返回之间的直接因果尚未闭环。
- 无 NAK（也无回复）；需要维护者判断 regression 归属与修法方向。

## 合入评估

*likelihood=unknown*。当前只有一封 bug 报告，没有修复补丁、没有复现程序或原始超时中直接捕获的错误时间戳，也尚无任何维护者回复；虽然机制分析具体且调试数据支持 stale odd 拷贝能造成 ~7.42s 跳变，但是否为 `1139c71df5ca` 回归、修法应落在 `sched_clock_resume()` 还是 `update_clock_read_data()`/latch 协议，均需 timekeeping/sched_clock 维护者确认。*blocking_issues*：① 无修复补丁与 diff；② 原始 IPC 超时中尚未直接捕获错误时间戳，因果链未完全闭环；③ 需维护者确认 commit `1139c71df5ca` 与 `sched_clock_resume()` 交互是否为回归及正确修法；④ 仅在单一 ARM64/Android 6.18 平台观察，缺跨平台复现数据。*next_action*：等待 timekeeping/sched_clock 维护者评估并回复；作者可补充完整复现环境、suspend/resume 序列与 IPC 驱动超时日志/追踪，以便定位；若确认，可提出保证两份 read_data 一致或调整 latch 更新顺序的修复补丁并加自测。

## 效果评估

- **生产症状**：两次意外 IPC 超时；超时配置 10 ms，但超时日志时间戳显示仅经过约 33–35 us；两次都与另一 CPU 上执行 `sched_clock_poll()` 同时发生（时间相关性，非直接证明）。
- **临时调试插桩数据**（suspend/resume 后在 odd 序列窗口内读取 `sched_clock()`）：

```
epoch_cyc[0] = 2646352343
epoch_cyc[1] = 2456333414

before = 86453233709
odd    = 93875848162
after  = 86453233826
```

`odd` 相对 `before`/`after` 跳变约 7.42 秒，与两个 epoch cycle 之差在 25.6 MHz 计数器频率下的时间一致（(2646352343 − 2456333414) / 25.6e6 ≈ 7.42 s）；`before` 到 `after` 正常前进约 117 个计数。作者明确该实验只确认 stale odd 拷贝可产生不一致时间戳，尚未在原始 IPC 超时中直接抓到错误值。无吞吐/延迟基准数据。

## 我可以参与的点

- **testing**：在 ARM64（及 x86）上使用 suspend/resume 且硬件计数器在 suspend 期间继续运行的平台，复现 `sched_clock_poll()` 与另一 CPU `sched_clock()` 并发的 odd-copy 窗口，直接捕获超时判断中错误的时间戳，回帖完整 trace/日志。
- **review**：审阅 `sched_clock_resume()` 与 `update_clock_read_data()` 的 seqcount latch 协议，确认 `1139c71df5ca` 换序后「odd 拷贝在 `write_seqcount_latch()` 时仍为旧值」是否构成回归，以及对 `sched_clock()` 单调性与 `sched_clock_poll()` 的影响范围。
- **new_patch**：若维护者确认，可提出并测试修复（在 `sched_clock_resume()` 同步刷新两份 read_data 或调整 latch 更新顺序），附 KUnit/selftest 或在 suspend/resume 路径的验证。
- **discussion**：在列表上补充不同 `CONFIG_GENERIC_SCHED_CLOCK`/架构下计数器是否跨 suspend 前进的对比数据，帮助维护者确定回归严重度与是否需 Cc stable。

## 参考链接

- 报告邮件 msgid: `<axfXaC2/uW/INh/C@KORCO121415.samsungds.net>`；lore 链接未获取到（该 Message-ID 含斜杠，无法按 `/all/<msgid>` 单段格式拼接，且本文章不使用非法形状链接）
- 疑似引入提交: `1139c71df5ca`（"time/sched_clock: Swap update_clock_read_data() latch writes"，hash 取自报告正文，未获取到 lore 链接）
- lore thread: 未获取到
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261208-014
date: '2026-12-08'
subject: "sched_clock: Potential timestamp inconsistency during sched_clock_poll() after resume"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<axfXaC2/uW/INh/C@KORCO121415.samsungds.net>"
lore_url: null
authors: [Jeongho Choi]
maintainers_involved: []
current_version: null
patch_series: []
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: unknown
  blocking_issues:
    - "尚无修复补丁与 diff"
    - "原始 IPC 超时中尚未直接捕获错误时间戳，因果链未完全闭环"
    - "需 timekeeping/sched_clock 维护者确认 1139c71df5ca 与 sched_clock_resume() 交互是否为回归及正确修法"
    - "仅在单一 ARM64/Android 6.18 平台观察，缺跨平台复现数据"
  next_action: "等待 timekeeping/sched_clock 维护者评估回复；作者补完整复现环境、suspend/resume 序列与 IPC 超时日志/追踪，确认后提出保证两份 read_data 一致或调整 latch 更新顺序的修复补丁"
contribution_opportunities:
  - kind: testing
    description: "在 ARM64/x86 计数器跨 suspend 前进的平台复现 sched_clock_poll 并发 odd-copy 窗口并直接捕获错误时间戳"
  - kind: review
    description: "审 sched_clock_resume 与 update_clock_read_data 的 seqcount latch 协议，确认 1139c71df5ca 换序是否构成回归"
  - kind: new_patch
    description: "若确认，实现并测试 sched_clock_resume 同步两份 read_data 或调整 latch 写序的修复"
  - kind: discussion
    description: "补充不同架构计数器跨 suspend 行为数据，帮助确定严重度与 stable 需求"
generated_at: "2026-12-08T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [sched_clock, regression, arm64]
---
