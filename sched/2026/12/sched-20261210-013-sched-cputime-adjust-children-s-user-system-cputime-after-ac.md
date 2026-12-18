# sched/cputime: Adjust children's user/system cputime after accumulation

## TL;DR
Keisuke Nishimura（INRIA）发单补丁改 children cputime 的累计方式：`cputime_adjust()` 依据已记账 user/system 时间比例把调度 runtime 拆成 user/system，而 kernel 对 children 时间一直是把每个已调整的（adjusted）子进程值直接相加；短命子进程可能未收到任何记账 tick 就退出，此时 `cputime_adjust()` 会把其全部 runtime 归为 user time，从而系统性偏置累积的 children 时间。修法改为在 reap 子进程时累计**原始** user/system 时间与 runtime（`signal_struct` 用 `task_cputime ccputime` 与 `prev_cputime cprev_cputime` 取代 `cutime/cstime` 累计），在读取时（`/proc/<pid>/stat`、`getrusage(RUSAGE_CHILDREN)`、ELF core dump、osf_getrusage 等）再对总和做 `cputime_adjust()`；新增 `children_cputime_adjusted()` helper。作者给出 UnixBench spawn/shell1 与 GNU coreutils 9.5 测试数据：修复后 GNU time 的 user/system 与 cgroup v2 `cpu.stat` 一致，吞吐基本不变。属新系列 v1，暂无 review。

## 背景与问题
`cputime_adjust()` 用已记账 user/system 时间比例，把调度器 runtime 拆成 user 与 system cputime。对 subprocesses/children 的累计值，原实现（历史设计）在子进程被 reap 时直接累加已 adjust 过的 `tgutime/tgstime`（`wait_task_zombie()` 中调用 `thread_group_cputime_adjusted()` 后加到 `sig->cutime/cstime`，同时加 `p->signal` 的 `cutime/cstime`）。问题在于：

- 短命子进程可能在获得任何 accounting tick 之前退出，此时其 `utime/stime` 记账为 0、只有 scheduler runtime；`cputime_adjust()` 在缺少已记账比例信息时会把整个 runtime 归为 user time。
- 这类偏差在累加后不会再被重新调整，导致父进程/proc 看到的 children user time 被高估、system time 被低估；`getrusage(RUSAGE_CHILDREN)`、`/proc/<pid>/stat`（cutime/cstime 字段）、ELF core 的 `pr_cutime/pr_cstime` 以及 alpha `osf_getrusage` 都受影响。
- 与 cgroup v2 `cpu.stat`（直接从 raw 记账推导）对比时可观察到 GNU time 展示的 user/system 分布不一致（作者测试中 Before 列 system time 大部分计入 user）。

## 技术方案
单补丁跨 10 文件（+48/−19），基于线程组/信号结构改用 raw 统计并在读取时调整：

- **`include/linux/sched/signal.h`**：`struct signal_struct` 删除 `u64 cutime, cstime;` 与旧 `prev_cputime` 位置调整，新增 `struct task_cputime ccputime;`（累计 children raw user/system/runtime）与 `struct prev_cputime prev_cputime, cprev_cputime;`（children 调整所需 prev 比例）。
- **`include/linux/sched/cputime.h`**：新增 `extern void children_cputime_adjusted(struct signal_struct *sig, u64 *ut, u64 *st);`。
- **`kernel/sched/cputime.c`**：新增 `children_cputime_adjusted()`（对 `sig->ccputime` 与 `sig->cprev_cputime` 调 `cputime_adjust()`）。
- **`kernel/exit.c`**：`wait_task_zombie()` 不再用 `thread_group_cputime_adjusted(p, &tgutime, &tgstime)`，改用 `struct task_cputime tg; thread_group_cputime(p, &tg);`，把 raw `tg` 与 `sig->ccputime` 累加到 `psig->ccputime`（以及同时累计 runtime/cprev 所需数据）。
- **读取点**：
  - `fs/proc/array.c` `do_task_stat()`：锁内取 `children = sig->ccputime`，出锁后 `cputime_adjust(&children, &sig->cprev_cputime, &cutime, &cstime);`。
  - `fs/binfmt_elf.c`、`fs/binfmt_elf_fdpic.c` `fill_prstatus()`：`children_cputime_adjusted(p->signal, &cutime, &cstime)` 后填 `pr_cutime/pr_cstime`。
  - `arch/alpha/kernel/osf_sys.c` `osf_getrusage(RUSAGE_CHILDREN)` 与 `kernel/sys.c` 等：同样改用 `children_cputime_adjusted(...)`。
  - `kernel/fork.c`：新 `signal_struct` 初始化 `ccputime`/`cprev_cputime`（diff 在缓存片段中被截断，具体初始化细节未完整获取到）。
- 作者附注：在 arm 上以 `CONFIG_BINFMT_ELF_FDPIC=y` build-tested 了 `arch/alpha/osf_sys.c` 与 `fs/binfmt_elf_fdpic.c` 的改动。

设计取舍：把「调整」推迟到读取点，使所有短命子进程的 raw runtime 与 raw 已记账时间汇总后统一按最终比例拆分，避免在 reap 时因单个子进程无 tick 记账而永久偏置。改动面较大（signal_struct ABI/布局、6 处读取接口、alpha/fdpic 架构相关路径），但核心逻辑是统一 helper。作者说明 bug 由验证与随机测试发现、用 coding agents 协助编写；未见 `Fixes`/`Cc: stable` 标签（补丁正文无）。

## 版本演进与当前进展
*current_version: v1（2026-12-10，`<20261210145232.362843-1-keisuke.nishimura@inria.fr>`，单补丁）*。

- 2026-12-10（今天）：v1 发出；作者附 5 次运行均值的 UnixBench/coreutils 数据表与 build-test 说明；本日缓存未见 review、无 v2。

## Maintainer 意见与讨论焦点
本日缓存暂无任何维护者或 reviewer 的回复（无 sched/cputime、kernel/exit、proc/elf 相关维护者表态）；无 NAK。潜在评审焦点（尚无邮件讨论）：① `signal_struct` 字段替换（`cutime/cstime` → `ccputime` + `cprev_cputime`）对内核内其它读取者/ABI/工具（如 crash、BPF、老接口）的影响；② 把原始累计推迟到读取时是否与 `wait4()`/`waitid()` 已返回的 children 时间保持兼容（用户可能在 reap 后立即读 `/proc`，但 `getrusage` 与 `wait4` 返回的 rusage 值是另一路径）；③ `cprev_cputime` 的锁保护/并发（`stats_lock` 下读写）与 `prev_cputime` 语义是否正确；④ 未带 `Fixes`/`Cc: stable`，是否需要；⑤ 10 文件跨 arch/alpha、binfmt_elf_fdpic 的维护者确认。是否有人反对未获取到。

## 合入评估
*likelihood=medium*。问题定义清晰，改动有统一的 `children_cputime_adjusted()` helper 且覆盖 `/proc`、ELF、getrusage 等读取点，测试显示与 cgroup v2 一致；但 v1 尚无任何 review，改动跨 `signal_struct` 核心结构与 arch/alpha、binfmt_elf_fdpic、proc、sys、exit、fork、cputime 多子系统，需相关维护者仔细确认，且 `wait_task_zombie` 与信号结构并发语义较敏感。*blocking_issues*：① 尚无 sched/cputime 与 proc/elf 维护者 review；② `signal_struct` 字段替换与多读取点改动面大，需确认未破坏其它用户（含 tools/BPF/crash）与初始化路径；③ 未带 `Fixes`/`Cc: stable` 是否合适；④ 测试只在 tick-based accounting 的 QEMU/KVM guest 上完成。*next_action*：等待维护者评审（另可 CC proc/elf/alpha 维护者）；按意见拆分补丁或补充 `signal_struct` 初始化/并发与 ABI 影响说明。

## 效果评估
作者在 QEMU/KVM guest 上运行 UnixBench（spawn、shell1）与 GNU coreutils 9.5 测试套件（`make -j1 check-TESTS`，tmpfs），工作负载运行在 tick-based accounting vCPU、隔离 cgroup v2 cpuset partition；结果为 5 次运行均值（UnixBench 吞吐 spawn 为 lps、shell1 为 lpm，coreutils 末列为 wall time）：

| 工作负载 | 内核 | GNU time user | GNU time sys | cgroup v2 cpu.stat user | cgroup v2 cpu.stat system | 吞吐/Wall |
|---|---|---|---|---|---|---|
| spawn | Before | 20.57s | 8.97s | 3.46s | 26.10s | 13054 lps |
| spawn | Patch | 3.41s | 26.15s | 3.42s | 26.15s | 12967 lps |
| shell1 | Before | 44.60s | 15.30s | 26.76s | 33.16s | 13338 lpm |
| shell1 | Patch | 26.50s | 33.39s | 26.52s | 33.40s | 13284 lpm |
| coreutils | Before | 31.89s | 19.48s | 19.78s | 32.58s | 87.92s |
| coreutils | Patch | 19.52s | 32.20s | 19.82s | 32.89s | 88.54s |

作者结论：GNU time 中 user+sys 在两内核上基本相同；修复前大部分 system time 被计成 user time，修复后 GNU time 与 cgroup v2 `cpu.stat` 一致。吞吐差异在噪声范围（spawn 13054→12967 lps 约 -0.7%，shell1 13338→13284 lpm 约 -0.4%，coreutils 87.92→88.54s 约 +0.7%）。未提供 `getrusage(RUSAGE_CHILDREN)`、`/proc/<pid>/stat` 字段或 ELF core 的直接对照数据；也未测 generic vtime 配置。

## 我可以参与的点
- **testing**：在 tick-based 与 generic vtime（`CONFIG_VIRT_CPU_ACCOUNTING_GEN=y`）以及不同 HZ/架构上跑大量短命子进程（shell spawn、fork+exec 循环），记录并对比 `getrusage(RUSAGE_CHILDREN)`、`/proc/<pid>/stat` 的 cutime/cstime、`wait4()` rusage、cgroup v2 `cpu.stat` 与 GNU time，验证修复前后 bias 与兼容性。
- **review**：核对 `signal_struct` 用 `ccputime`/`cprev_cputime` 替换 `cutime/cstime` 后，内核树内所有读取者（`fs/proc/array.c`、`fs/binfmt_elf*`、`kernel/exit.c`、`kernel/sys.c`、`arch/alpha`、`kernel/fork.c` 初始化与 copy_signal 路径、`posix-cpu-timers` 等）是否都更新且锁序正确；检查 `wait_task_zombie()` 对 raw `thread_group_cputime(p, &tg)` 与 `sig->ccputime` 累加是否漏掉 `p->signal` 的 runtime 或 prev 字段。
- **discussion**：在列表上确认该修复是否应加 `Fixes`/`Cc: stable`，以及是否需要拆分 `signal_struct` 结构改动与读取点改动以降低 review 难度。

## 参考链接
- v1 补丁: https://lore.kernel.org/all/20261210145232.362843-1-keisuke.nishimura@inria.fr/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261210-013
date: '2026-12-10'
subject: "sched/cputime: Adjust children's user/system cputime after accumulation"
subsystem: sched
type: bug
status: under_review
severity: medium
thread_root_msgid: "<20261210145232.362843-1-keisuke.nishimura@inria.fr>"
lore_url: "https://lore.kernel.org/all/20261210145232.362843-1-keisuke.nishimura@inria.fr/"
authors: [Keisuke Nishimura]
maintainers_involved: []
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261210145232.362843-1-keisuke.nishimura@inria.fr>"
    date: '2026-12-10'
    summary: "signal_struct 改用 task_cputime ccputime + prev_cputime cprev_cputime 累计 children raw 时间，读取时经 children_cputime_adjusted()/cputime_adjust() 调整；更新 exit/proc/elf/fdpic/alpha/sys/fork 等 10 文件"
    review_outcome: "v1 刚发出，本日缓存无 review"
upstream_commit: null
fixes_commit: null
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "尚无 sched/cputime 与 proc/elf 维护者 review"
    - "signal_struct 字段替换与跨 10 文件读取点改动面大，需确认兼容性与初始化/并发"
    - "未带 Fixes/Cc: stable 是否合适待定"
    - "仅 tick-based accounting QEMU/KVM 场景验证"
  next_action: "等待维护者评审（可 CC proc/elf/alpha/exit 维护者），补充 signal_struct 初始化/并发与兼容性说明，按需拆补丁"
contribution_opportunities:
  - kind: testing
    description: "在 tick/generic vtime、不同 HZ/架构上跑短命子进程负载，对比 getrusage(RUSAGE_CHILDREN)、/proc/stat cutime/cstime、wait4 rusage、cgroup cpu.stat 与 GNU time"
  - kind: review
    description: "核对 signal_struct 替换后所有读取者与 fork/exit 初始化/累加、stats_lock 锁序及 prev_cputime 语义"
  - kind: discussion
    description: "确认 Fixes/Cc:stable 需求，以及是否拆分结构改动与读取点改动"
generated_at: "2026-12-10T23:59:00+08:00"
source_email_count: 1
related_articles: []
tags: [cfs]
---
