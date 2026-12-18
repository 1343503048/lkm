# sched_ext: Fix kernel OOB memory read in scx_bpf_x_bstr kfuncs

## TL;DR

Masoud Aghasi 发 `sched_ext/for-7.4-fixes` 单补丁修 `scx_bpf_exit_bstr()`、`scx_bpf_error_bstr()`、`scx_bpf_dump_bstr()`、`scx_bpf_sub_kill_bstr()` 的 `fmt` 参数越界读：这些 kfunc 的 `fmt` 定义为动态字符串指针、长度任意，会在 `bpf_bprintf_prepare()` 中发生内核 OOB 读（作者原描述为传入长度超过 `INT_MAX` 的字符串；补丁给 `fmt` 加 `__str` 后缀并改内部 `bpf_bprintf_prepare()` 上限 `UINT_MAX`→`INT_MAX`，让 verifier 拒绝非法字符串），`Fixes: f0e1a0643a59`。Andrea Righi 评审指出 OOB 不需要 >INT_MAX——verifier 只检查 `fmt` 一个字节，未终止缓冲在初始 `strnchr()` 就会溢出，要求澄清描述；并指出 `___fmt` 需为 `const`（否则现有 wrappers 验证失败，sashiko 亦报告），还要求修 kernel-doc 参数名。作者附 BPF+用户态 reproducer，回复将在 v2 修改。

## 背景与问题

sched_ext 提供四个格式化输出 helper（`scx_bpf_exit_bstr`、`scx_bpf_error_bstr`、`scx_bpf_dump_bstr`、`scx_bpf_sub_kill_bstr`），用于向 BPF 调度器退出/错误/dump 路径输出格式化字符串。原定义把 `fmt` 直接声明为 `char *fmt`（或内部 `char *fmt`），是动态字符串指针（`bpf_bprintf_prepare()` 前需要读取任意长度字符串）。若 BPF 程序传入的字符串长度超出 verifier 假定/未正确终止，内核在 `bpf_bprintf_prepare()` 循环（以及更早的初始 `strnchr()`）会越界读取内存，造成 kernel OOB memory read。

作者最初描述的触发条件是「传入长度大于 `INT_MAX` 的字符串」导致 `bpf_bprintf_prepare()` for 循环内核越界读；Andrea Righi 在评审中修正了认识：「Actually I think the OOB doesn't require a string longer than INT_MAX, the verifier only checks one byte of fmt, so an unterminated buffer can also overrun in the initial strnchr(), before reaching the loop. We should probably clarify this in the description.」

作者还给了可复现的 BPF 程序与用户态加载程序：BPF 侧定义 `BPF_MAP_TYPE_ARRAY` map，value 为 `char[1000000000]`，在 `enqueue` struct_ops 回调里取 map value 作为 `fmt` 调 `scx_bpf_exit_bstr(0, fmt, params, 0)`；用户态用 libbpf 打开/加载 object、往 map 填 `'A'`、attach `struct_ops`。

## 技术方案

补丁涉及 4 个文件（+18/−18 量级）：

- **`kernel/sched/ext/ext.c`**：
  - 内部 `__bstr_format()` 的 `char *fmt` 改为 `const char *fmt`；`bpf_bprintf_prepare(fmt, UINT_MAX, ...)` 的上限改为 `INT_MAX`；
  - `scx_exit_bstr()` 的 `fmt` 参数改为 `const char *fmt`；
  - 四个 kfunc 中 `scx_bpf_exit_bstr(s64 exit_code, const char *fmt__str, ...)`、`scx_bpf_error_bstr(const char *fmt__str, ...)`、`scx_bpf_dump_bstr(const char *fmt__str, ...)` 给 `fmt` 加 `__str` 后缀并加 `const`，调用内部 helper 时传 `fmt__str`。
- **`kernel/sched/ext/internal.h`**：`scx_exit_bstr()` 声明同步为 `const char *fmt`。
- **`kernel/sched/ext/sub.c`**：`scx_bpf_sub_kill_bstr(u64 cgroup_id, const char *fmt__str, ...)` 同步改名与 `const`。
- **`tools/sched_ext/include/scx/common.bpf.h`**：同步四个 kfunc 声明为 `const char *fmt__str`。

设计目的：通过给参数加 `__str` 后缀（BPF verifier 的可信字符串限定符）让 verifier 检查字符串边界/拒绝非法字符串；把内部长度上限从 `UINT_MAX` 改为 `INT_MAX` 避免有符号/无符号边界问题。`Fixes: f0e1a0643a59 ("sched_ext: Implement BPF extensible scheduler class")`。

评审要求（待 v2 落实）：
- 补丁描述需澄清 OOB 不需要字符串长度 > INT_MAX（verifier 仅检查一个字节约）；未终止缓冲可在初始 `strnchr()` 阶段就溢出；
- 「as reported by Sashiko, `___fmt` needs to be `const`, otherwise the existing wrappers fail verification」；
- 修正 kernel-doc 参数名（原 kernel-doc 中仍写 `fmt`，与函数参数 `fmt__str` 不一致）。

## 版本演进与当前进展

*current_version: v1（2026-11-29，`<20261129093555.3890002-1-maghasi@disroot.org>`，单补丁）*。

- v1（2026-11-29）：Masoud Aghasi 发出补丁；同日附 BPF + 用户态 reproducer；Andrea Righi 给出评审意见；作者回复「I will add these changes to the V2」，尚无 v2。

## Maintainer 意见与讨论焦点

- **Andrea Righi（sched_ext 维护者）**：
  1. 纠正问题范围——OOB 不限于 >INT_MAX 的字符串，verifier 只检查 `fmt` 的一字节，未终止缓冲会在 `strnchr()` 处越界，要求补丁描述澄清；
  2. 指出 `___fmt` 必须为 `const`，否则现有 wrappers 验证失败（sashiko 已报告）；
  3. 要求修正 kernel-doc 参数名。
- **Masoud Aghasi（作者）**：认可 Andrea 关于「字符串短于 INT_MAX 也可越界（没有 `__str` 后缀时）」的说明，承诺把修改放进 v2；附上完整 reproducer。
- 无 NAK；分歧点已明确为描述修正、`const` 与 kernel-doc 名称，均待 v2。

## 合入评估

*likelihood=medium*。问题真实（内核 OOB 读）、修复方向获维护者认可且作者已承诺按意见更新，属较直接的安全/正确性修复；但当前 v1 存在 `const` 验证问题、kernel-doc 参数名与描述不准确，必须等 v2 合入条件才完整。*blocking_issues*：① v2 未发出（需 `const`、kernel-doc 参数名、描述澄清）；② 需确认修复对四个 kfunc 及其 wrappers 的 verifier 行为；③ 未见 Tested-by/KASAN 复现日志。*next_action*：作者发 v2；Andrea 复核 `const` 与 kernel-doc，并推动进入 `sched_ext/for-7.4-fixes`。

## 效果评估

暂无性能数据；属安全/OOB 读修复。作者提供了可复现的 BPF 程序与用户态加载程序（1GB value size 的 map 元素与 `scx_bpf_exit_bstr` 调用），但邮件中未附 KASAN splat 或崩溃日志，修复后的验证结果也未给出。

## 我可以参与的点

- **testing**：在开启 KASAN 的内核上运行作者提供的 BPF+用户态 reproducer，记录修复前后是否报 OOB 读，并验证 v2 下 verifier 能拒绝未终止/非法字符串。
- **review**：核对 v2 中四个 kfunc 的 `const char *fmt__str` 声明、`__bstr_format()`/`scx_exit_bstr()` 的 `const` 传播、kernel-doc 参数名，以及 `tools/sched_ext/include/scx/common.bpf.h` 声明同步。
- **discussion**：在列表上确认是否还有其它带 `fmt` 的 kfunc/helper 有相同问题，以及 `__str` 对 verifier 的具体检查语义是否需要补充说明。

## 参考链接

- 补丁 v1: https://lore.kernel.org/all/20261129093555.3890002-1-maghasi@disroot.org/
- 作者附 reproducer: https://lore.kernel.org/all/057537e6-9ae1-4918-9052-0589590892c1@disroot.org/
- Andrea Righi 评审: https://lore.kernel.org/all/awwymLdpQ105Xw5O@gpd4/
- 作者回复（将修改进 v2）: https://lore.kernel.org/all/8d7f4311-4664-4410-9010-4ebd9baa7365@disroot.org/
- tip-bot commit: 未获取到
- stable backport: 未获取到

---
id: sched-20261129-009
date: '2026-11-29'
subject: "sched_ext: Fix kernel OOB memory read in scx_bpf_x_bstr kfuncs"
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: "<20261129093555.3890002-1-maghasi@disroot.org>"
lore_url: "https://lore.kernel.org/all/20261129093555.3890002-1-maghasi@disroot.org/"
authors: [Masoud Aghasi]
maintainers_involved: [Andrea Righi]
current_version: v1
patch_series:
  - version: v1
    msgid: "<20261129093555.3890002-1-maghasi@disroot.org>"
    date: '2026-11-29'
    summary: "给四个 scx_bpf_*_bstr kfunc 的 fmt 加 __str/const、内部上限 UINT_MAX 改 INT_MAX，并同步 headers/sub.c"
    review_outcome: "Andrea 要求澄清 OOB 不限于 >INT_MAX、___fmt 需 const、修 kernel-doc 参数名；作者将改入 v2"
upstream_commit: null
fixes_commit: "f0e1a0643a59"
merged_branch: null
merge_assessment:
  likelihood: medium
  blocking_issues:
    - "v2 未发出：需修 const、kernel-doc 参数名与描述"
    - "需确认四个 kfunc 及现有 wrappers 的 verifier 行为"
    - "缺少 KASAN 复现/修复验证日志"
  next_action: "作者发 v2；Andrea 复核后推动进入 sched_ext/for-7.4-fixes"
contribution_opportunities:
  - kind: testing
    description: "KASAN 下运行作者 reproducer，验证修复前后 OOB 与 v2 verifier 拒绝非法字符串"
  - kind: review
    description: "核对 const 传播、__str 声明、kernel-doc 参数名及 common.bpf.h 同步"
  - kind: discussion
    description: "排查其它带 fmt 的 kfunc/helper 是否有同类问题，明确 __str 检查语义"
generated_at: "2026-11-29T23:59:00+08:00"
source_email_count: 4
related_articles: []
tags: [sched_ext, crash]
---
