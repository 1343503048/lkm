---
id: sched-20261130-011
date: '2026-11-30'
subject: 'sched_ext: Fix kernel OOB memory read in scx_bpf_x_bstr kfuncs'
subsystem: sched
type: fix
status: under_review
severity: high
thread_root_msgid: <20261129093555.3890002-1-maghasi@disroot.org>
lore_url: https://lore.kernel.org/all/20261130075303.1261456-1-arighi@nvidia.com/
authors:
- Masoud Aghasi
- Andrea Righi
maintainers_involved:
- Andrea Righi
- Tejun Heo
current_version: v2
patch_series:
- version: v1
  msgid: <20261129093555.3890002-1-maghasi@disroot.org>
  date: '2026-11-29'
  summary: 给四个 scx_bpf_*_bstr kfunc 的 fmt 加 __str/const、内部上限 UINT_MAX 改 INT_MAX，并同步
    headers/sub.c
  review_outcome: Andrea 要求澄清 OOB 不限于 >INT_MAX、___fmt 需 const、修 kernel-doc 参数名；作者将改入
    v2
- version: v2
  msgid: <20261130054957.570822-1-maghasi@disroot.org>
  date: '2026-11-30'
  summary: 落实 const、kernel-doc 与描述澄清；但 __str 双向破坏已有 BPF 调度器兼容性
  review_outcome: Andrea 指出兼容性问题并另发快照方案；Masoud 认可；Tejun 复现快照方案引入的 KASAN null-ptr-deref
    重入，要求在补丁内修复
upstream_commit: null
fixes_commit: f0e1a0643a59
merged_branch: null
merge_assessment:
  likelihood: high
  blocking_issues:
  - Andrea 快照方案引入的 bpf_bprintf_prepare() fexit 重入导致 KASAN null-ptr-deref 尚未在补丁内修复
  - v2 __str 方案与 Andrea 快照方案二选一待定稿（倾向快照方案保兼容）
  - 更新后的验证/selftest 证据尚未提供
  next_action: Andrea 更新补丁封住重入（如拒绝 tracing 程序调 scx_bpf_dump_bstr）并回复 Tejun；Tejun 确认后由
    sched_ext 树收取并进 stable
contribution_opportunities:
- kind: testing
  description: KASAN 下跑 Tejun 的 fexit 重入用例；并用旧 .data / 新 .rodata 格式串调度器在新旧内核验证兼容性
- kind: review
  description: 审阅快照缓冲生命周期、strncpy_from_kernel_nofault 边界与 -E2BIG 处理
- kind: discussion
  description: 排查其它可从 tracing 程序调用且共享 buf->fmt 的入口，帮助一次封全重入
generated_at: '2026-11-30T23:59:00+08:00'
source_email_count: 7
related_articles:
- sched-20261129-009
tags:
- sched_ext
- crash
title: 'sched_ext: Fix kernel OOB memory read in scx_bpf_x_bstr kfuncs'
layout: article
---

## TL;DR

本文为增量更新，完整脉络见下。

- <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-009-sched-ext-fix-kernel-oob-memory-read-in-scx-bpf-x-bstr-kfunc.html">sched-20261129-009</a>：Masoud Aghasi 发 `sched_ext/for-7.4-fixes` 单补丁修 `scx_bpf_exit_bstr()`、`scx_bpf_error_bstr()`、`scx_bpf_dump_bstr()`、`scx_bpf_sub_kill_bstr()` 的 `fmt` 参数越界读：这些 kfunc 的 `fmt` 定义为动态字符串指针、长度任意，会在 `bpf_bprintf_prepare()` 中发生内核 OOB 读（作者原描述为传入长度超过 `INT_MAX` 的字符串；补丁给 `fmt` 加 `__str` 后缀并改内部 `bpf_bprintf_prepare()` 上限 `UINT_MAX`→`INT_MAX`，让 verifier 拒绝非法字符串），`Fixes: f0e1a0643a59`。Andrea Righi 评审指出 OOB 不需要 >INT_MAX——verifier 只检查 `fmt` 一个字节，未终止缓冲在初始 `strnchr()` 就会溢出，要求澄清描述；并指出 `___fmt` 需为 `const`（否则现有 wrappers 验证失败，sashiko 亦报告），还要求修 kernel-doc 参数名。作者附 BPF+用户态 reproducer，回复将在 v2 修改。
- <a class="article-ref" href="/lkm/2026/11/30/sched-20261130-011-sched-ext-fix-kernel-oob-memory-read-in-scx-bpf-x-bstr-kfunc.html">sched-20261130-011</a>（今天）：**v2 发出，但 Andrea Righi 指出 `__str` 方案双向破坏既有 BPF 调度器兼容性并另发一套不动原型/头文件的快照方案**——v2 按昨日意见补了 `const`、kernel-doc 参数名与描述澄清，Andrea 仍指出 `__str` 要求只读 NUL 终止字符串，旧调度器用 `static char ___fmt[]` 落在可写 `.data` 会在打补丁内核加载失败，新头文件把格式放 `.rodata` 又会在旧内核失败。Andrea 的新补丁（`sched_ext: Fix unbounded format string reads in the bstr kfuncs`）改用 `strncpy_from_kernel_nofault()` 把格式快照进私有内核缓冲（上限 `SCX_BSTR_FMT_LEN=1024`）再用于 `bpf_bprintf_prepare()` 与 `bstr_printf()`，kfunc 原型与 BPF 侧 wrapper 不变；Masoud 认可兼容性顾虑并接受，但提出「边界仍取不到真实对象范围」「快照拷贝期间可能被并发修改」两点疑问，Andrea 逐条解释（MMAPABLE map 有填充/guard page，快照只需自洽、prepare 与 printf 看到相同字节即可）。Tejun Heo 最后复现 sashiko 指出的重入问题：在 `bpf_bprintf_prepare()` 挂 fexit 调 `scx_bpf_dump()` 会让内层 `bstr_printf()` 用 NULL `bin_args` 触发 `KASAN: null-ptr-deref`（`strlen+0x25`），这是共享 `buf->fmt` 引入的新 oops，要求 Andrea 在本补丁内封掉而非另发 follow-up。

## 背景与问题

（承接 <a class="article-ref" href="/lkm/2026/11/29/sched-20261129-009-sched-ext-fix-kernel-oob-memory-read-in-scx-bpf-x-bstr-kfunc.html">sched-20261129-009</a>）sched_ext 提供四个格式化输出 helper（`scx_bpf_exit_bstr`、`scx_bpf_error_bstr`、`scx_bpf_dump_bstr`、`scx_bpf_sub_kill_bstr`），用于向 BPF 调度器退出/错误/dump 路径输出格式化字符串。原定义把 `fmt` 声明为 `char *fmt`（动态字符串指针），verifier 只检查 `fmt` 指向可读一个字节；未终止的格式串会让 `bpf_bprintf_prepare()` 的初始 `strnchr()` 越界读取内核内存，长度超过 `INT_MAX` 时还会让解析循环的 `int` 下标有符号溢出，造成 OOB 访问。

v1 的方案是给 `fmt` 加 `__str` 让 verifier 检查 NUL 终止字符串并把内部上限从 `UINT_MAX` 改为 `INT_MAX`；昨日 Andrea 已要求修正 `const`、kernel-doc 参数名与描述。今日 Andrea 进一步指出 v2 的 `__str` 方案存在**前后向兼容性问题**：

- `__str` 要求格式串是只读内存中的 NUL 终止字符串；现有调度器用当前 `common.bpf.h` 编译时定义 `static char ___fmt[]`，落在可写 `.data`，在打了本补丁的内核上会全部加载失败；
- 反过来，用新头文件重新编译的调度器把格式放进 `.rodata`，在未打补丁的旧内核上又因 kfunc 仍期望可写 `char *fmt` 而加载失败。

今日 Tejun 又确认快照方案引入新的重入缺陷：`scx_bpf_dump_bstr()` 的格式快照与输出共享 `buf->fmt`，若 BPF 程序在 `bpf_bprintf_prepare()` 上挂 fexit 并在 dump CPU 上调用 `scx_bpf_dump()`，外层无参数调用时内层 `bstr_printf()` 会拿 NULL `bin_args` 格式化，触发 KASAN null-ptr-deref。

## 技术方案

**Masoud v2（`<20261130054957.570822-1-maghasi@disroot.org>`，单补丁）** 延续 v1 思路并落实昨日评审：

- 四个 kfunc 的 `fmt` 改为 `const char *fmt__str`（`scx_bpf_exit_bstr`/`error`/`dump` 在 `kernel/sched/ext/ext.c`，`scx_bpf_sub_kill_bstr` 在 `sub.c`），`__bstr_format()` 与 `scx_exit_bstr()` 的 `fmt` 同步改 `const`；
- `__bstr_format()` 中 `bpf_bprintf_prepare(fmt, UINT_MAX, ...)` 改为 `INT_MAX`，防解析循环 signed 溢出；
- `sched/ext/internal.h` 同步 `const char *fmt`；`tools/sched_ext/include/scx/common.bpf.h` 四个声明改 `const char *fmt__str`，`scx_bpf_bstr_preamble()` 中 `static char ___fmt[]` 改 `static const char ___fmt[]`；
- kernel-doc 参数名 `@fmt` 改为 `@fmt__str`；描述澄清未终止字符串在 `strnchr()` 即可越界、超 `INT_MAX` 会在格式化循环符号溢出；`Fixes: f0e1a0643a59`。

**Andrea 的替代补丁（`<20261130075303.1261456-1-arighi@nvidia.com>`，单补丁，`sched_ext/for-7.4-fixes`）**：保持 kfunc 原型与 BPF 侧 wrappers 完全不变，兼容新旧调度器：

- 新增 `scx_snapshot_fmt(char *dst, size_t size, const char *fmt)`：用 `strncpy_from_kernel_nofault(dst, fmt, size)` 做有界、fault-safe 拷贝；`ret < 0` 返回错误，`ret == size`（截断或 NUL 在最后一字节）返回 `-E2BIG`；
- `SCX_BSTR_FMT_LEN = 1024`（`kernel/sched/ext/types.h`），格式 ≥1024 字节（含 NUL）即拒绝，作者说明不影响任何现实格式（消息本身已限 `SCX_EXIT_MSG_LEN`）；
- 快照过大不能放栈（这些 kfunc 可能在 NMI 运行），改为放在既有输出缓冲旁：`struct scx_exit_info` 新增 `char *fmt`（按调度器分配，仅 `scx_claim_exit()` 胜者写），`struct scx_bstr_buf` 新增 `char fmt[SCX_BSTR_FMT_LEN]`（由 `scx_dump_lock` 串行化）；`free_exit_info()`/`alloc_exit_info()` 相应释放/分配 `ei->fmt`；
- `__bstr_format()` 增加 `fmt_buf` 参数，先快照再调用 `bpf_bprintf_prepare(fmt_buf, SCX_BSTR_FMT_LEN, ...)` 与 `bstr_printf(..., fmt_buf, ...)`，`scx_error` 日志也改用 `fmt_buf`；exit 路径传 `ei->fmt`，dump 路径传 `buf->fmt`；
- `Fixes: f0e1a0643a59`、`Cc: stable@vger.kernel.org # v6.12+`、`Reported-by: Masoud Aghasi`、`Link` 指向 Masoud v2。

**今日评审往来**：

- Andrea 对 v2 的兼容性分析（`<aw0k2SsiRs5NRtAv@gpd4>` / `<aw0sePKGSuoI1Erk@gpd4>`）；
- Masoud（`<ee0ac918-ff18-486b-91de-2b8770cbe4dd@disroot.org>`）：指出该方案两个潜在限制（① 有界 nofault 读不建立真实可读对象边界；② 快照拷贝期间源可能被用户态通过可写数组并发修改），但认可兼容性顾虑真实存在、「我信任你的判断」；确认 INT_MAX 溢出问题已解决；
- Andrea（`<aw1YAdyZNHuvYW1m@gpd4>`）：解释由 `scx_bpf_exit/error/dump()` 生成的格式是 `.data` 静态变量，libbpf 创建为 `BPF_F_MMAPABLE` array map，背后是页对齐零初始化 vmalloc 区加 guard page，未终止拷贝会命中零填充或 guard page 返回 `-EFAULT`，不越出 map；只有显式传其它内存指针才可能读到相邻对象，但读仍有界且程序已有 CAP_PERFMON。快照不需要原子——关键是 `bpf_bprintf_prepare()` 与 `bstr_printf()` 看到完全相同且已终止的私有字节，并发写入最多产生乱码或被 prepare 拒绝；同时承认 sashiko 指出的重入有效，原计划另发 follow-up 把 `scx_bpf_dump_bstr()` 加入 `scx_kfunc_ids_no_tracing` 在加载时拒绝 tracing 程序；
- Tejun（`<9a62510c0dd0fe29ed5a40e89aa80e83@kernel.org>`）：重入可复现——

```
  KASAN: null-ptr-deref in range [0x0000000000000000-0x0000000000000007]
  RIP: 0010:strlen+0x25/0x70
  Call Trace:
   <IRQ>
   bstr_printf+0x182/0x8d0
   __bstr_format+0x12e/0x1b0
   scx_bpf_dump_bstr+0xe2/0x310
```

  无补丁时同样测试只会丢 dump 行，新 oops 是共享 `buf->fmt` 带来的；`scx_kfunc_ids_no_tracing` 是本周期新增且要进 stable，要求 Andrea 在本补丁里一并封掉而非 follow-up。

## 版本演进与当前进展

*current_version: v2（2026-11-30，`<20261130054957.570822-1-maghasi@disroot.org>`，单补丁）*。

- v1（2026-11-29，`<20261129093555.3890002-1-maghasi@disroot.org>`）：加 `__str`、`const`、上限 `INT_MAX`，附 reproducer；Andrea 要求澄清描述/const/kernel-doc，作者承诺进 v2（<a class="article-ref" href="/lkm/2026/11/29/sched-20261129-009-sched-ext-fix-kernel-oob-memory-read-in-scx-bpf-x-bstr-kfunc.html">sched-20261129-009</a>）。
- **v2（2026-11-30 13:49，Masoud）**：按昨日意见完成修改；15:25/15:57 Andrea 指出双向兼容性问题并指向自己 15:53 发出的替代补丁。
- **Andrea 补丁（2026-11-30 15:53）**：快照方案，保持 kfunc/头文件不变；18:49 Masoud 回应两点限制并认可；19:03 Andrea 逐条解释并提到 sashiko 的重入发现；23:36 Tejun 复现 KASAN null-ptr-deref，要求在补丁内修复而非另发 follow-up。尚无 v3 或 Andrea 补丁的更新版本。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：明确反对 `__str`/`const` 路线因破坏前后向兼容——「this breaks compatibility with existing BPF schedulers in both directions」；提出快照方案并解释其安全边界；同意 sashiko 关于重入的发现，原提议 follow-up 拒绝 tracing 程序调用 `scx_bpf_dump_bstr()`，但在 Tejun 要求后需并入本补丁。
- **Tejun Heo（sched_ext 维护者）**：以实测复现 sashiko 的重入问题（KASAN null-ptr-deref in `strlen`，调用链 `bstr_printf <- __bstr_format <- scx_bpf_dump_bstr <- ops.dump`），指出这是共享 `buf->fmt` 引入的新 oops 且本周期 `scx_kfunc_ids_no_tracing` 要进 stable，要求「close it in this patch instead of a follow-up」。
- **Masoud Aghasi（作者）**：认可兼容性顾虑，接受 Andrea 的方案立场；保留对对象边界与并发拷贝的技术疑问但认为不构成阻塞；同意 INT_MAX 溢出已解决。
- 未决焦点：Andrea 补丁如何封住重入（`scx_bpf_dump_bstr()` 拒绝 tracing 程序、或把 dump 快照/准备改为不可重入的局部状态），以及该修复是否与 `scx_kfunc_ids_no_tracing` 一起进 stable。

## 合入评估

*likelihood=high*。两个维护者都在积极收敛，方向已从破坏兼容的 `__str` 明确转向保持 kfunc/wrapper 不变的快照方案；剩余是一处已被维护者本地复现的重入 oops 需要在 Andrea 补丁内修掉（例如将 `scx_bpf_dump_bstr()` 从 tracing 程序可调集合排除）。*blocking_issues*：① Andrea 补丁尚未更新以修复 Tejun 报告的 `bpf_bprintf_prepare()` fexit 重入导致 KASAN null-ptr-deref；② Masoud v2 与 Andrea 方案二选一需定稿（维护者倾向 Andrea 方案以保兼容）；③ 需要补上更新后的 selftest/验证证据。*next_action*：Andrea 更新补丁封住重入并回复 Tejun；Tejun 确认后由 sched_ext 树收取（带 `Cc: stable`）。

## 效果评估

无性能数据；属安全/稳定性修复。本日可复现证据：
- 兼容性：Andrea 分析指出既有调度器（`static char ___fmt[]` 在 `.data`）在 v2 内核上加载失败、新头文件调度器（`.rodata`）在旧内核加载失败（未附实测日志）。
- 重入 oops（Tejun 实测）：fexit `bpf_bprintf_prepare()` 调 `scx_bpf_dump()` + 外层无参数调用，触发 `KASAN: null-ptr-deref in range [0x0000000000000000-0x0000000000000007]`，`RIP: strlen+0x25/0x70`，调用栈含 `bstr_printf`、`__bstr_format`、`scx_bpf_dump_bstr`、`bpf__sched_ext_ops_dump`、`scx_dump_state`、`scx_disable_irqworkfn`；无补丁时只丢 dump 行。

## 我可以参与的点

- **testing**：在 KASAN 内核上运行 Tejun 的 fexit 重入用例（`bpf_bprintf_prepare()` 上挂 fexit 调 `scx_bpf_dump()` + 外层无参数），验证更新后的 Andrea 补丁不再触发 null-ptr-deref；同时用旧 `.data` 格式串与新 `.rodata` 格式串调度器分别在新旧内核加载，确认兼容性。
- **review**：审阅 Andrea 补丁的快照生命周期（`scx_exit_info->fmt` 由 `scx_claim_exit()` 独占；`scx_bstr_buf.fmt` 是否在 `scx_dump_lock` 下始终单实例、`bpf_prog_aux`/NMI 上下文重入路径）、`strncpy_from_kernel_nofault()` 返回 `size` 的边界，以及 `scx_snapshot_fmt()` 与 `-E2BIG` 的处理。
- **discussion**：在列表上确认除 `scx_bpf_dump_bstr()` 外是否还有从 tracing 程序可调且共享 `buf->fmt` 的入口，帮助 Andrea 一次封全。

## 参考链接

- v1 补丁（前序）: https://lore.kernel.org/all/20261129093555.3890002-1-maghasi@disroot.org/
- v2 补丁（今天）: https://lore.kernel.org/all/20261130054957.570822-1-maghasi@disroot.org/
- Andrea 兼容性评审: https://lore.kernel.org/all/aw0k2SsiRs5NRtAv@gpd4/
- Andrea 指向替代补丁: https://lore.kernel.org/all/aw0sePKGSuoI1Erk@gpd4/
- Andrea 替代补丁: https://lore.kernel.org/all/20261130075303.1261456-1-arighi@nvidia.com/
- Masoud 回复（两点限制）: https://lore.kernel.org/all/ee0ac918-ff18-486b-91de-2b8770cbe4dd@disroot.org/
- Andrea 回复（快照语义/重入说明）: https://lore.kernel.org/all/aw1YAdyZNHuvYW1m@gpd4/
- Tejun Heo 重入复现与要求在补丁内修复: https://lore.kernel.org/all/9a62510c0dd0fe29ed5a40e89aa80e83@kernel.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到
