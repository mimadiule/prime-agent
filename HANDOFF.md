# HANDOFF — mimi fork 维护交接

> 任何新会话/协作者读完本文即可接手维护。配套文档:[MIMI-BUILD.md](MIMI-BUILD.md)(流程规则)、[CHANGELOG.md](CHANGELOG.md)(各轮差异)。

## 当前状态(2026-12-20)

- 发布线:`mimi` 分支(= `main`),HEAD `b239e2685` = **v0.10.10-mimi.2**,已发布且用户实测通过(PowerShell Shift+Enter ✓、Orca Shift+Enter ✓)。
- 基座:官方 v0.10.10(= v0.10.9 + 2 提交:INTELLECT-4 默认模型、版本提升)。

## 这是什么

`mimadiule/prime-agent` 是上游 `PrimeIntellect-ai/prime-agent` 的自用 fork,发布线叫 mimi:官方版 + 若干官方未收编的社区 PR + mimi 专项修复。

## 核心原则

1. **官方能实现的就不自带**:携带清单每轮逐个复核,官方已收编的一律剔除。
2. **版本规则**(MIMI-BUILD.md):Cargo/tag/`--version` 全部保持官方版本号;TUI 标题栏是唯一 mimi 标识 `v{ver}-mimi.N`(`crates/pa-tui/src/chrome.rs` ~L380),每轮 N+1。
3. 本地无 Rust 工具链:一切编译/测试/lint 验证靠 GitHub Actions(ci.yml 每次推送;continuous.yml 仅 linux/mac;release.yml 仅 tag)。

## 当前携带内容(0.10.10-mimi.2)

**9 个上游未收编 PR**:
| PR | 内容 |
| --- | --- |
| #4472 | compaction 自定义消息场景截断点修复 |
| #4475 | `install-local.sh` 本地构建一条命令安装 |
| #4485 | TUI transcript 搜索浮层与视口内匹配 |
| #4482 | @ 文件补全菜单内联显示路径 |
| #4488 | bash() cell 按其命令摘要命名 |
| #4541 + #4618 | openai-completions 空 assistant 消息发 `""` 而非 null |
| #4566 | 打开链接前解析 `BROWSER` 环境变量 |
| #4621 | RunState 提交与准入按代(generation)关联,修 TUI 竞态 |

**4 项 mimi 专项/携带修复**(全部 Windows 输入链相关):
1. Windows 粘贴中文 UTF-8 修复 + ConPTY 代码页钉定(早期轮次)。
2. `crates/pa-tui/src/sequence_guard.rs`:序列挂起期间跳过 `KeyEventKind::Release` 事件——修 mintty(winpty 类桥)下 Shift+Enter 字面 `[13;2u` 泄漏(mimi.1)。
3. 携带上游 **#4137**(mimi.2):`vendor/crossterm` parse.rs 给"无虚拟键码的 0x1b 记录"恢复 `KeyCode::Esc`(修 Orca/xterm.js+kitty 的 Shift+Enter),`crates/pa-tui/src/keys.rs` AltGr 字符按文本。**⚠ 该 PR 被 vouch 机器人自动关闭未合并,内容在 discussion #4138,上游 main 至今没有此修复——每轮出新官方版都要重新核对是否已被收编。**

**跳过清单**(复核确认官方已自带):#3893、#4487、#4342;更早的 #4224、#4263 随官方 0.10.9 收编。

## 发布标准循环

1. 在 `mimi` 上改代码,同步文档三件套:CHANGELOG 新 `[x.y.z-mimi.N]` 节、README 横幅版本、MIMI-BUILD.md"最近一轮"。
2. `chrome.rs` 标题栏 N+1。
3. `git push origin mimi && git push origin mimi:main`。
4. 盯 ci.yml 全绿:`'/c/Program Files/GitHub CLI/gh.exe' run watch <id> -R mimadiule/prime-agent`。已知 flaky 测试 `program_status_reports_the_run_and_its_settles`(pa-cli e2e)→ `rerun --failed`;clippy `-D warnings` 下测试文档注释里的 `ConPTY`/`AltGr` 等缩写词必须反引号。
5. 删远端官方样式 tag 再重打到 mimi HEAD:`vX.Y.Z`(无 `-`,tag-check 自动跳过校验)→ release.yml(约 13 分钟)出 17 资产含 `prime-agent-x.y.z-win32-x64.tar.gz`。
6. `gh release view vX.Y.Z` 验资产时间戳/字节数确实变了。
7. R2 channel 步骤已打 `continue-on-error: true` 补丁(fork 无 R2 密钥)。

## 环境备忘(本机 Windows)

- gh CLI:`'/c/Program Files/GitHub CLI/gh.exe'`(PATH 里的 `gh` 是坏的 npm shim,绝不用);已登录 mimadiule。
- 代理 Clash 127.0.0.1:7890 已配在 git config(仅 github.com)。
- 提交 unsigned(1Password 签名代理不可用,GitHub 接受)。
- 用户从 GitHub Releases 页下载 win32-x64 包(约 23.6MB;走代理下载易截断,建议浏览器直下)。

## 下轮(官方出新版时)checklist

- [ ] diff 上游 tag vs 本地 tag 时注意:本地 tag 指向自己的发布提交,-N 千行多为误报,先核对真实基座。
- [ ] 重核 #4137 与 9 个携带 PR 是否被官方收编。
- [ ] rebase 携带提交:`git rebase --onto <新官方tag> <旧官方tag> mimi`(上轮 21 提交零冲突)。
- [ ] 走一遍"发布标准循环"。

## 历史轮次

- 0.10.8 线:归档于 `mimi-0.10.8-archive` 分支。
- 0.10.10-mimi.1:基座平移 v0.10.10 + 9 PR + sequence_guard 修复。
- 0.10.10-mimi.2(当前):+#4137 携带(Orca Shift+Enter + AltGr)。
