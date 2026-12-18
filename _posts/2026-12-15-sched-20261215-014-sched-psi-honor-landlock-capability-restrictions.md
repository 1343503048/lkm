---
id: sched-20261215-014
date: '2026-12-15'
subject: 'sched/psi: honor Landlock capability restrictions'
subsystem: sched
type: fix
status: under_review
severity: medium
thread_root_msgid: <20261214161951.951902-1-foresthhys@163.com>
lore_url: https://lore.kernel.org/all/20261214161951.951902-1-foresthhys@163.com/
authors:
- Forest Huang
maintainers_involved: []
current_version: v1
patch_series:
- version: v1
  msgid: <20261214161951.951902-1-foresthhys@163.com>
  date: '2026-12-15'
  summary: psi_trigger_create() 用 file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)
    替代直接读 f_cred cap_effective，使 Landlock 等 LSM capability 限制生效；Fixes 97c8386f1d74
  review_outcome: v1 刚发出，本日无 review 意见
upstream_commit: null
fixes_commit: 97c8386f1d74
merged_branch: null
merge_assessment:
  likelihood: low
  blocking_issues:
  - '与既有 Hungyu Lin v2 系列重复（sched/psi: Check CAP_SYS_RESOURCE in the initial user
    namespace，已有 LSM 维护者 Reviewed-by/Tested-by 与 Cc: stable，等待 PSI 维护者收取）'
  - 缺 PSI 与 LSM/Landlock 维护者对本补丁 review
  - 未引用/对齐既有系列的 LSM 确认，且未标注 Cc stable
  - 测试仅 x86-64 v7.4-rc5 两次启动，缺其它配置/LSM 组合
  next_action: 作者撤回或改为在既有 Hungyu Lin 线程补充 Landlock 复现/Tested-by；维护者按既有 v2 系列收取
contribution_opportunities:
- kind: testing
  description: 不同 Landlock 策略/userns/LSM 叠加下对比 file_ns_capable 与旧 cap_raised 行为，验证
    opener 委派语义并回帖日志
- kind: review
  description: 核对 file_ns_capable 对 file->f_cred/init_user_ns 与 security hook 语义及
    PSI 其它权限检查点
- kind: discussion
  description: 询问是否 Cc stable、注释/文档调整与其它 LSM 绕过同类问题，请 PSI/Landlock 维护者表态
- kind: testing
  description: CONFIG_SECURITY_LANDLOCK 关闭等配置下构建运行验证
generated_at: '2026-12-15T23:59:00+08:00'
source_email_count: 1
related_articles: []
tags:
- psi
title: 'sched/psi: honor Landlock capability restrictions'
layout: article
---

## TL;DR

Forest Huang 发单补丁修复 `psi_trigger_create()` 绕过 capability mediation 的问题：当前代码直接读 opener 凭据的 effective capability 位图检查 `CAP_SYS_RESOURCE`（`cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE)`），于是被 Landlock 策略拒绝 `CAP_SYS_RESOURCE` 的任务仍能创建短窗口 PSI trigger 并启动特权轮询路径。改为 `file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)`，保留 opener 委派语义的同时让 userns 范围与 LSM（Landlock）策略成为判定的一部分。作者给出 v7.4-rc5 基线上修前/修后的对照测试（未打补丁两次独立启动均可创建被 Landlock 拒绝的短窗口 trigger，打补丁后被拒绝），带 `Fixes: 97c8386f1d74 ("landlock: Enforce capability restrictions")`。v1 刚发出，本日无 review。

## 背景与问题

`psi_trigger_create()`（`kernel/sched/psi.c`）在创建 PSI trigger 时判断调用者是否具备特权（`CAP_SYS_RESOURCE` 可创建短窗口 trigger，否则 `window_us` 有下限限制，避免非特权用户触发高频轮询）。当前实现：

```c
privileged = cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE);
```

这直接读 `file->f_cred` 的 effective 位图，绕过了内核的 capability mediation，因此：
- 即使任务被 Landlock 策略明确拒绝 `CAP_SYS_RESOURCE`，仍能创建短窗口 PSI trigger 并启动特权轮询路径（特权提升/策略绕过）；
- 也不体现 user namespace 作用域（`init_user_ns` 之外的能力）检查。

作者说明该问题有安全/策略合规含义：注释原本解释「在 file->f_cred 上检查意味着特权用户可 open 文件后把写委派给非特权进程」，即 opener-based delegation 的意图是保留的；问题在于检查方式绕过了 LSM 对 capability 的 mediation。

## 技术方案

单补丁 `kernel/sched/psi.c`（+3/−4）：

```c
 	/*
-	 * Checking the privilege here on file->f_cred implies that a privileged user
-	 * could open the file and delegate the write to an unprivileged one.
+	 * Use the mediated capability check so Landlock restrictions apply.
 	 */
-	privileged = cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE);
+	privileged = file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE);
```

设计取舍：
- 使用 `file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)`：仍然基于 `file->f_cred`（即 opener 的凭据）做判定，从而保留「特权 opener 可把写委派给非特权写入者」的既有语义；同时该 API 走 capability mediation，会把 user namespace 范围（限定 `init_user_ns`）与 LSM（Landlock）策略纳入决定。
- 带 `Fixes: 97c8386f1d74 ("landlock: Enforce capability restrictions")`。
- 作者在下方注明补丁准备过程中使用了 DeepSeek 辅助。

## 版本演进与当前进展

*current_version: v1（2026-12-15，`<20261214161951.951902-1-foresthhys@163.com>`）*。

- v1（2026-12-15）：单补丁首次发出；邮件包含完整 diff、`Fixes:`、测试环境（base commit `d06ce6f1eb5eeffd4ebcfde345dc34a98131d106`、内核 `v7.4-rc5-103-gd06ce6f1eb5e`、x86-64、GCC 14.2.0）与复现日志链接。
- 本日无 review 回复、无新版本。

## Maintainer 意见与讨论焦点

- 本日缓存无维护者（PSI 维护者 Johannes Weiner/Peter Zijlstra、LSM/Landlock 维护者）回复；作者也未在缓存中标注 Cc 对象。
- 潜在讨论焦点（尚未有人提出，属可预见的问题）：
  - `file_ns_capable(file, &init_user_ns, ...)` 相比直接读 effective 位图会走 `ns_capable` + security hook 链，是否会改变原先「file 已 open 后由非特权写入者写入」的委派边界（作者称保留 opener-based delegation，但需 LSM 维护者确认 `file_ns_capable` 对 `f_cred` 的语义与 `cap_raised` 是否完全等价）；
  - 是否需要同时 Cc stable（带 `Fixes:`，当前缓存正文未见 Cc stable）。
- 与既有系列的关系（重要）：PSI 中的同一处检查此前已由 Hungyu Lin 以 `sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace` 系列修复（v1 `<20261106120004.90041-1-dennylin0707@gmail.com>`、v2 `<20261120085135.40368-1-dennylin0707@gmail.com>`），同样是 `cap_raised(file->f_cred->cap_effective, CAP_SYS_RESOURCE)` → `file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)`，且已获得 LSM 维护者 Mickaël Salaün 与报告者 Sieun Yang 的 `Reviewed-by`/`Tested-by`、带 `Fixes` 与 `Cc: stable`，正处于等待 PSI/sched 维护者收取的状态（见 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-014-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261204-014</a>）。Forest Huang 的本补丁与该系列代码层面等价（均写明 `Fixes: 97c8386f1d74 ("landlock: Enforce capability restrictions")` 并引用同一目标），属于同一修复的重复提交，没有新增的 `Tested-by`/`Reviewed-by` 或新的改动；唯一的差别是 changelog 更强调 Landlock 策略绕过的复现测试。
- 是否需回退 stable：作者的补丁正文未见 `Cc: stable`（既有 Hungyu Lin 系列已带 Cc stable）。
- 无 NAK；暂无争议表态。

## 合入评估

*likelihood=low*。补丁本身方向正确、带 `Fixes:` 与修前/修后对照测试，但它与已经过 v1/v2 迭代、获得 LSM 维护者 Mickaël Salaün `Reviewed-by` 与 Sieun Yang `Tested-by`、并已带 `Fixes`+`Cc: stable` 的 Hungyu Lin 系列（`sched/psi: Check CAP_SYS_RESOURCE in the initial user namespace`，见 <a class="article-ref" href="/lkm/2026/12/04/sched-20261204-014-sched-psi-check-cap-sys-resource-in-the-initial-user-namespa.html">sched-20261204-014</a>）代码层面等价，属于重复提交；维护者更可能直接收取既有 v2 系列，本补丁无新代码/新测试，也无 PSI 或 Landlock 维护者的新 review。

*blocking_issues*：① 与既有 Hungyu Lin v2 系列重复（同一行改动、同一 `Fixes`，且既有系列已有 LSM 维护者 `Reviewed-by`/`Tested-by` 与 `Cc: stable`，正在等 PSI 维护者收取）；② 缺 PSI 与 LSM/Landlock 维护者对本补丁的 review；③ `file_ns_capable(file, &init_user_ns, CAP_SYS_RESOURCE)` 与 `cap_raised(file->f_cred->cap_effective, ...)` 在 opener 委派与 userns 场景的语义差异（既有系列已由 LSM 维护者确认，但本补丁未引用）；④ 本补丁未标注 `Cc: stable`；⑤ 测试仅在 x86-64 v7.4-rc5 上两次启动验证，缺其它配置/LSM 叠加场景。*next_action*：作者应撤回或改为在既有 Hungyu Lin 线程下补充 Landlock 复现/Tested-by 而非另起重复补丁；维护者按既有 v2 系列收取即可。

## 效果评估

作者给出的对照测试（v7.4-rc5-103-gd06ce6f1eb5e、x86-64、GCC 14.2.0）：

- 未打补丁：两次独立启动均保留了 Landlock 策略所拒绝的短窗口 trigger，而对「非特权」与「allow 模式」的对照组行为正确；
- 打补丁后：被拒的 trigger 被拒绝。

这是功能正确性验证（策略是否生效），非性能数据；无 benchmark。复现脚本与日志见作者给出的 gist 链接（邮件原文）。

## 我可以参与的点

- **testing**：在不同 Landlock 策略（拒绝/允许 `CAP_SYS_RESOURCE`）、非特权用户、不同 user namespace 与 LSM 组合（SELinux/AppArmor/Landlock 叠加）下验证 `file_ns_capable` 与旧 `cap_raised` 的行为差异，确认 opener 委派语义未被破坏，并把日志回帖。
- **review**：核对 `file_ns_capable()` 的实现（对 `file->f_cred` 与 `init_user_ns` 的处理、是否触发 `security_capable`）与 `psi_trigger_create()` 中的使用是否满足「只检查 opener 凭据」意图；检查 PSI 其它权限检查点是否需要同样修正。
- **discussion**：在列表询问是否应 Cc stable（`Fixes: 97c8386f1d74`）、是否同时需要调整 `psi_trigger_create()` 的注释/文档以及是否有其它 LSM 绕过同类问题；请 PSI 与 Landlock 维护者表态。
- **testing**：在 `CONFIG_SECURITY_LANDLOCK` 关闭、以及 `psi` 仅部分启用等配置下构建与运行，确认没有依赖编译/链接问题。

## 参考链接

- patch: https://lore.kernel.org/all/20261214161951.951902-1-foresthhys@163.com/
- 既有同修复系列 v2（Hungyu Lin）: https://lore.kernel.org/all/20261120085135.40368-1-dennylin0707@gmail.com/
- 既有同修复系列 v1（Hungyu Lin）: https://lore.kernel.org/all/20261106120004.90041-1-dennylin0707@gmail.com/
- tip-bot commit / stable backport: 未获取到
