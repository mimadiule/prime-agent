# mimi 构建指南(下次合并看这里)

> 个人 fork 自用构建。本文件 + CHANGELOG.md 的 `0.10.5-mimi.1` 条目 + README 顶部
> 徽标横幅,是每次重新合并时唯一需要维护的三处说明。

## 版本规则(重要)

- **Cargo/workspace 版本、tag、`--version` 输出全部保持官方样式(如 `0.10.5`)。**
  两个硬约束:`release.yml` 规定 tag 含 `-` 不真实编译;构建后有 "Livecheck gate"
  断言 `--version` 严格等于 tag 版本(本仓 token 无 workflow scope,改不了门禁)。
- fork 的区分标识在 **TUI 标题栏**:`chrome.rs` 显示 `v0.10.5-mimi.N`。
  升后缀版本只动一处(搜 `-mimi.`):
  `crates/pa-tui/src/chrome.rs` → `let version = format!("v{}-mimi.N", ...)`
  (更新检查、握手、build_id 保持官方版本号,便于和上游 release 比较,也避免
  版本协商误报。)

## 合并流程(0.10.5 实例,2026-11-19 执行)

1. 基座:官方 release tag(`git switch -C mimi-0.10.5 v0.10.5`)。
   0.10.3 起 tag 基座成为默认:官方发布节奏加快,open PR 在下个 tag 前多半会被
   收编或关闭,先查状态再动手,冲突率最低。tag-check 只比较 tag 与 Cargo.toml,
   官方 release commit 已把 Cargo.toml 升到同版本,天然通过。
2. 先查我们旧合入 PR 的上游状态(`gh pr view N --json state,mergedAt`):
   - MERGED 且 mergedAt < tag 时间 → 已随本 tag 收编,跳过;
   - MERGED 且 mergedAt > tag 时间 → 将随下个 tag 收编,跳过(如 0.10.5 轮的
     #3867:合并晚于发布 3 小时,仍要手工带);
   - OPEN → 重跑 squash 合入;
   - CLOSED → 用户决策:带(需在最新基座上重新验证)或不带。
3. 逐个尝试(`merge --squash` 冲突没有 MERGE_HEAD,弃用 `git reset --hard HEAD`):
   ```
   git fetch origin pull/N/head:pr-N   # 注意从上游(origin)拉,不是 fork
   git merge --squash pr-N || { git reset --hard HEAD; }
   git commit -m "PR #N: <subject>"
   ```
   ⚠️ 浅克隆里 `git merge --squash pr-N` 可能报 **"refusing to merge unrelated histories"**
   (本地没有共同祖先记录)。0.10.6 轮改用已验证的旧 squash 提交直接 cherry-pick,
   内容与此前构建完全一致、且全本地无网络:
   ```
   git cherry-pick -n <上一轮的 squash 提交>   # 冲突手工解;无冲突则 -n 后 git commit
   ```
   同理:**任何跨未补全提交的 `git diff` 都会联网补对象而卡住**,排查时只用本地
   `git show <sha>:<path>` / `git ls-tree`,不要 diff 两个远端分支。
   ⚠️ CLOSED 的 PR 在官方重实现后冲突就不要硬上(无本地 Rust 无法编译验证):
   - #3847(内核驻留):0.10.3 轮起放弃——上游 v0.10.3 已用新架构
     (core_state.rs/BuiltHandles)自带 bash 级驻留门控,PR 的 asyncio 级扩展
     (`background_work_probe`)硬合会双机制打架。
   - #3792(customMessage 拒投):0.10.5 轮起放弃——0.10.3 时还能干净合入,
     但 v0.10.5 重写了注入路径(session_engine_impl.rs 加了脱敏安全日志)并把
     回合结算换成 `held_run_end` 新语义,3 个 daemon 文件各 1 处深层冲突,
     属架构分歧而非文本冲突。
4. mimi 专属改动每次都要重放:
   - ConPTY 中文修复:`git checkout <mimi.2-提交> -- crates/pa-types/src/platform/windows_console.rs`
     (上游持续没动这个文件,整文件取回即完整修复,含内置测试);
   - `chrome.rs` 标题栏标记(见版本规则);
   - 本文件 + CHANGELOG + README 横幅三处文档。
5. `git push fork HEAD:refs/heads/mimi-0.10.X` + `git push -f fork HEAD:refs/tags/v0.10.X`
   (tag 指向我们的合并提交而非官方 release commit,覆盖推)。

## 候选 PR 清单(2026-12-01 筛选;2026-12-04 在 0.10.8 轮兑现)

上游 open PR 70 个,其中 55 个是 sethkarten 的沙箱 bots 功能栈(需 Prime 平台,跳过);
官方当天已开 `release: v0.10.7` PR,故 0.10.6 轮不追加,等 0.10.7 再评估。

兑现结果(0.10.8 轮):#4337、#4339 已随官方收编;#4224、#4342 已带;#4263 只摘
onboarding 部分(#4342 语义取代其 trace 部分);#3801、#4302 因上游删除目标模块放弃。

优先带(小而明确的 bug 修):
- #4337 fix(ai): request/压缩摘要 max_tokens 夹到服务商公布上限(240/7 文件)
- #4339 fix(tui): 关闭会话后 dock 的 shell 计数归零(103/5)
- #4224 fix(daemon): 关闭中的守护进程返回明确错误原因,客户端不再干等(95/11)
- #4302 fix: 空闲会话 prompt ack 在 agent_start 之后才应答(233/15)
- #3801 goal budgets: 预算计入子代理花费(129/4)
- #4342 + #4263 trace 上传需全局明确同意(74/2 + 67/3);两者配套

不建议:
- #4340 安静终端(删 1264 行,渲染口味,面太大)
- #4343 ask_user_choice(3063/60,等上游)
- #4004 refactor(tui) one run state(2004? 349/14,重构风险)
- #4199/#4200/#4233 inbox 三件套(上游 inbox 刚重做,叠加会双机制)
- #3768 rlm.respond(mergeable_state=dirty)
- #4333 installers / #4349 release v0.10.7(基础设施工,不需要)
- sethkarten 的 55 个 bots PR(需沙箱平台)

## 构建三坑(每次都会踩)

| 坑 | 解法 |
|---|---|
| fork 的 Actions 没真正启用,tag 推了没 run | `gh api -X PUT repos/mimadiule/prime-agent/actions/permissions -F enabled=true -F allowed_actions=all`(`-F` 不是 `-f`,布尔类型!),然后删 tag 重推触发 |
| `gh run watch` 偶发提前退出 | 用轮询脚本(45s 间隔),等 status=completed |
| SHA256SUMS 是 CRLF,`sha256sum -c` 报错 | `tr -d '\r'` 后手动比对 |
| **nightly(`-beta*`)tag 不走本地编译**,而是去 `continuous.yml` 找「tag 父提交的成功 run」并复用其产物(`reuse-continuous` 作业)→ fork 里永远 absent,报 `no successful continuous run ...` | 已打 fork delta:`.github/workflows/release.yml` 里 `build-gnu`/`build-darwin` 的 `if` 加 `github.repository == 'mimadiule/prime-agent' \|\|`,并让 `reuse-continuous` 在该仓库失效,beta tag 改走自建 5 平台矩阵(与 stable tag 同路) |

- 编译作业全绿、只有 `promotion gate -> release attach` 失败 = **正常**(fork 无
  官方 R2 密钥,publish 步骤 `test -n "$R2_ENDPOINT_URL"` 必挂),artifact 在失败前
  已上传,直接下载;GitHub Release 需手动挂(见 handoff.md 第 6 步)。
- 产物:`gh api repos/mimadiule/prime-agent/actions/runs/<run_id>/artifacts` 找
  `artifacts-<target>`,zip 里是 tar.gz + SHA256SUMS + manifest.json。
- 验证:解压后对二进制搜串(tar.gz 压缩流直接搜无效),`-mimi.` 比 `mimi.N` 稳
  (编译器串池分片);`--version` 应输出官方版本号。
- 2026-11-13 起 token 已带 workflow scope(设备码授权),推上游 workflow 变更、
  merge-upstream 同步 fork main 均可用。

## 历史合入记录

### 0.10.9-beta.3-mimi.1(2026-12-09,基座 nightly v0.10.9-beta.3 = 267db7710)
- 基座 = 官方稳定版 v0.10.8(821925f70)之后 6 个提交(29 文件、+1141/−143),tag-only 提交
  267db7710 的父提交 a6a353db9 为真实源码;`--version` = `0.10.9-beta.3`,tag 沿用官方名。
- 相对 0.10.8-beta.2(上一轮基座)共 54 个提交:beta.2→稳定版 48 个 + 稳定版→beta.3 6 个。
- 旧携带项状态(#4263/#4342 不再带):
  - #4263 已由上游 `ddf4acf1a require global consent for automatic trace uploads (#4263)` 收编(0.10.8);
  - #4342 被上游关闭(维护者:由 #4263 取代,后者连 onboarding 标志也只读全局)。
- 本轮携带(1):#4224(PR 仍 OPEN、未进任何 tag)。带法:cherry-pick 两个实提交
  `bab844a73` + `3543877ff`(跳过 merge 提交)。注意第一个提交里夹带了无关的
  `install-rust.sh` +4 行,第二个提交 `-4` 行抵消;两者一起 pick 后 install-rust.sh 净变化为 0。
- mimi 重放:chrome.rs `format!("v{}-mimi.1", ...)`;windows_console.rs 取上一轮整文件
  (上游 d133afa4f→267db7710 未改动该文件,整文件等价)。
- fork delta 重贴:.github/workflows/release.yml 上游已被 #4367/#4374 改过(+20/−2),
  三处 `if:` 需在新文件上重贴(见上一节 release.yml 段)。
- 观察:上游稳定版与 nightly 的 darwin 作业在本轮 GitHub Actions 降级期出现排队取消,
  win/linux 正常;darwin 不作为发布前置。

- 构建结果(2026-12-10):release run 48445896018(win/linux-x64/linux-arm64 全成功,
  两个 darwin 作业排队后被取消 —— 与上一轮相同,macOS runner 未派发,日志 BlobNotFound)。
  promotion gate 因缺 darwin 被跳过,产物从 artifacts 取。
- 校验:三包 sha256 与各自 SHA256SUMS 一致;解压后二进制各含 1 处 `mimi.1`;
  `prime-agent.exe --version` = `0.10.9-beta.3`。#4224 在三平台均编译通过。
  - win32-x64 `21bac7e456b7133d51195aefd1cf70c334161d4f37837fc432cc96c798c3fe2c` (23,280,063B)
  - linux-x64 `fc5b29921e7d1e4f3cb89efca4462daa36f59cf0b24bcc4234befed791851510` (24,261,030B)
  - linux-arm64 `3bc1632e76fb1f021cffc8a837b339605aff53a75eed3fea4becbc782472dbf6` (24,538,824B)
  - debug: x64 `0036167fc352891b015a023f17909e05702e2ff188ecbc8aaac04d501b4ba2c0`,
    arm64 `dde27019a0fac881403a61f5d3a8527fdb71df0bddd3ca885dfa7a1e79bd6cde`
- Release `v0.10.9-beta.3`(prerelease,8 资产)已创建;alist 目录
  `/测试部/部门共享/prime_agent_win_fix_0.10.9-beta.3-mimi.1/`。
- 坑:artifacts 下载经代理常在中途 `RemoteProtocolError`(peer closed),需流式 + 重试;
  `gh release create` 传 ~150MB 经代理约 4 分钟,期间 `gh release view` 显示 0 资产属正常,
  不要重复执行(重复会因 release 已存在而失败)。

### 0.10.8-beta.2-mimi.1(2026-12-04,基座 nightly v0.10.8-beta.2 = d133afa4f)
- 基座是 nightly tag:`v0.10.8-beta.2` 是 tag-only 提交,父提交 3b8f40e6c 为真实源码;
  该 tag 的 Cargo 版本 = `0.10.8-beta.2`,`--version` 输出与之相同,故 tag 直接沿用
  官方名的 `v0.10.8-beta.2`(release.yml 的 livecheck 断言 tag 去掉 `v` 后与 `--version` 相等)。
- 2026-12-03 前的 nightly 是 beta.2;`v0.10.7..v0.10.8-beta.2` 共 29 提交、171 文件、+10789/−2288。
- 已随 v0.10.8 收编(候选清单里的):#4337(41250e08c)、#4339(596da829e);
  旧携带项 #3872 被 #4420 的 turn-admission abort race 修复取代(PR 也已 CLOSED)、#3893 原生滚动转录已进上游。
- 合入(3):#4224(干净)· #4342(干净)· #4263 仅 onboarding 部分。
  #4263 的 trace 语义与 #4342 冲突:#4342 是有意的不对称门(项目可 veto、`agent_traces_choice_written`
  保持 merged 读),#4263 则要求 choice_written 也只读全局——二者不可同带,保留 #4342,只摘 #4263 的
  `get_onboarding_shown` 全局化 + 其测试。
- 放弃:#3801(目标文件 `crates/pa-core/src/session_engine/rlm_usage.rs` 在 0.10.8 被上游整体删除,
  子代理用量归因机制重构,无法机械移植);#4302(目标文件 `crates/pa-tui/src/session_ui/run_state.rs`
  及 `mod run_state` 在 0.10.8 被删除,PR 是把该模块加回来,已属架构回退)。
- mimi 重放:`crates/pa-tui/src/chrome.rs` 的 `format!("v{}-mimi.1", state.version)` 自动显示
  `v0.10.8-beta.2-mimi.1`;`windows_console.rs` 的 ConPTY 修复在 0.10.6→0.10.8 上游未改动,整文件重放即等价。
- fork delta(本轮新增):`.github/workflows/release.yml` —— beta tag 在 fork 里自建矩阵
  (`build-gnu`/`build-darwin` 的 `if` 加 `github.repository == 'mimadiule/prime-agent' ||`,
  `reuse-continuous` 在本仓库 `github.repository != 'mimadiule/prime-agent'` 时禁用)。
  原因:0.10.7 起 nightly(`-beta*`)tag 走「消费 continuous run」路线,要求 tag 父提交在
  `main` 上有成功 run;fork 没有上游的 continuous 历史,作业硬失败。
- 教训:**差量比对要按目标文件,不只按 PR 状态**。0.10.8 的 29 个提交里完成了一次大重构
  (删除 rlm_usage.rs、session_ui/run_state.rs,新增 pa-daemon 侧用量与 turn 机制),
  open PR 针对已删除模块时,`git apply -3` 会「干净地」把文件重新加回来——看起来无冲突,
  实际是把上游删掉的架构复活,必须放弃。


### 0.10.2-mimi.1(2026-11-02,基座 main)
成功(8):#3769 #3867 #3792 #3888 #3825 #3183 #3847 #3872
冲突放弃(13):#3201 #3311 #3829 #2530 #3615 #3354 #3589 #3328 #3863 #2451 #1146 #3411

### 0.10.3-mimi.1(2026-11-13,基座 v0.10.3 = d649b93cf)
- 已随 v0.10.3 收编:#3769 #3888 #3829;#3825 随 v0.10.4 出
- 合入(4):#3867 #3792 #3183 #3872;放弃:#3847(上游重实现)

### 0.10.5-mimi.1(2026-11-19,基座 v0.10.5 = 033eea170)
- 已随 v0.10.5 收编:#3825;#3867 官方 MERGED 但晚于打点 3 小时,仍手工带
- 合入(3):#3867 #3183 #3872
- 放弃:#3792(注入路径重写+held_run_end,见上);#3847(维持)
- mimi 重放:ConPTY 修复(79a468d78 整文件)+ chrome.rs `v0.10.5-mimi.1` + 三处文档

### 0.10.6-mimi.1(2026-12-01,基座 v0.10.6 = 51f4ce239)
- 上游状态核查结论(逐 PR 特征标记法,不靠 git cherry):
  - 已随 v0.10.6 收编:#3867(改为 Ctrl+G 消息搜索)· #4074(整 PR,含答案抢救/catalog/
    slash-arg-apply)· #4102(abort 偏置)· #4042 · #4061 · #3977+#3980(@语法已在上游,
    且上游自带 `path_token::bare_token` 等价修复)· #4097(highlight/bash.rs 已在上游)
  - 未收编,本轮带(2):#3872(回合启动瞬间 abort/kill)· #3893(原生滚动转录)
  - 跳过:#3183(纯可读性重构,无法确认是否已收编,无行为变化)
- 合并方式:cherry-pick 上一轮已验证的 squash 提交(432bd7053 / 913221186),
  本地完成。唯一冲突:run_once.rs 双方都在同一处插入变量(上游新增 `live` AtomicBool,
  PR 新增 `run_registered` Notify)→ 两者都保留,按顺序排列。
- mimi 重放:windows_console.rs 取 351bd214d 整文件后,再 `git apply` 上游
  0.10.5→0.10.6 的 portable_tests 删除补丁(上游删了非 Windows 测试模块);
  chrome.rs `v0.10.6-mimi.1`;README 横幅 + 本文件 + CHANGELOG。
- 合并提交链:8c8d3e694(mimi delta)→ 01dad2021(#3872)→ 6eaef0a8c(#3893)→ 标记提交

### 0.10.5-mimi.2(2026-11-19,基座 v0.10.5 = 033eea170,mimi.1 之上追加)
- open PR 全量筛选(38 个)后按档级实合 8 个:#4097(bash 高亮)· #4074(答案抢救)·
  #4102(取消必胜 biased)· #4042(幽灵用户行)· #3977+#3980(@引号路径,stacked 树整体)·
  #4061(费用只增不减)· #3893(原生滚动转录)
- 合并方式:trial 分支逐 PR merge --squash;#3980 单树带 #3977;#4097 首败网络抖动重试即过
- #4042 冲突解法(2 文件):admission.rs 保 HEAD 只采纳新注释;turn_stream_tests.rs
  保 HEAD 追加新测试 an_abort_after_admission_keeps_the_admitted_user_row
- 风险记录:#4061(102 文件)#3893(+2926 行)无本地 Rust 无法预验编译,
  若 Actions 编译失败按 #3847 先例弃该 PR 重跑
- fork 标识:TUI 标题栏 `v0.10.5-mimi.2`;--version 仍 0.10.5
