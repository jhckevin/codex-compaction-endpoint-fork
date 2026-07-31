# Codex CLI Compaction Endpoint

[English](README_EN.md) · [上游说明](README_UPSTREAM.md)

这是基于 OpenAI Codex CLI **0.146.0** 的兼容扩展，为 OpenAI Responses API 兼容中转站、反向代理或独立压缩服务增加可配置的远程上下文压缩路由。

> 非 OpenAI 官方发行版。除下述 compaction 扩展外，尽量保持与上游 0.146.0 一致。

## 新增功能

在 `~/.codex/config.toml` 中加入：

```toml
[compaction]
base_url = "https://compact.example.com/v1"
model = "gpt-5.6-mini"
```

`base_url` 是 API 根地址，不要写完整的 `/responses/compact`。Codex 会按原有 Responses API 规范自动拼接 compact 路由。

| 配置 | 压缩端点 | 压缩模型 |
|---|---|---|
| 未配置 `[compaction]` | 上游行为 | 当前会话模型 |
| 空的 `[compaction]` | 主提供商 `base_url` | 当前会话模型 |
| 只写 `model` | 主提供商 `base_url` | 指定模型 |
| 只写 `base_url` | 指定端点 | 当前会话模型 |
| 两项都写 | 指定端点 | 指定模型 |

认证、请求头、重试和超时继承当前主模型提供商；不会新增或保存第二份 API Key。显式配置 `[compaction]` 也会为兼容的第三方 Responses 提供商启用远程压缩。

## 常用配置

同一中转站，只更换压缩模型：

```toml
model_provider = "relay"
model = "gpt-5.6"

[model_providers.relay]
name = "My Responses Relay"
base_url = "https://api.example.com/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"

[compaction]
model = "gpt-5.6-mini"
```

独立压缩端点：

```toml
[compaction]
base_url = "https://compact.example.com/v1"
model = "gpt-5.6-mini"
```

密钥请放在环境变量中，不要提交到仓库或公开截图。

## 安装与普通使用

从 [Releases](../../releases) 下载 x86_64 包。

Windows x64：将 `codex.exe` 放入 `%LOCALAPPDATA%\Programs\codex-compaction`，然后运行：

```powershell
& "$env:LOCALAPPDATA\Programs\codex-compaction\codex.exe" --version
$env:OPENAI_API_KEY = "your-api-key"
& "$env:LOCALAPPDATA\Programs\codex-compaction\codex.exe"
```

Linux x86_64：

```bash
tar -xzf codex-x86_64-unknown-linux-gnu.tar.gz
install -m 0755 codex "$HOME/.local/bin/codex"
codex --version
```

配置仍为 `~/.codex/config.toml`，原有登录、会话和命令用法不变。

## 连接 Codex Desktop

Windows 原生模式可让 Desktop 使用本版本的 app-server：

```powershell
$bin = "$env:LOCALAPPDATA\Programs\codex-compaction\codex.exe"
if (!(Test-Path $bin)) { throw "codex.exe not found: $bin" }
[Environment]::SetEnvironmentVariable("CODEX_CLI_PATH", $bin, "User")
```

完全退出 Codex Desktop（包括托盘进程）后重开。验证：

```powershell
Get-CimInstance Win32_Process -Filter "Name='codex.exe'" |
  Select-Object ExecutablePath, CommandLine
```

该变量是当前 Desktop 的兼容入口，不是稳定公开设置；升级后应复查。不要改写 WindowsApps。回退：

```powershell
[Environment]::SetEnvironmentVariable("CODEX_CLI_PATH", $null, "User")
```

WSL 模式必须使用 Linux ELF，不能指向 Windows EXE。详见 [Desktop 连接指南](docs/desktop-integration.md)。

## 构建与验证

```bash
cd codex-rs
cargo fmt --all -- --check
cargo test --locked -p codex-config compaction_config --lib
cargo test --locked -p codex-core compaction_route_ --lib
cargo build --locked --release -p codex-cli --bin codex
```

Release 只构建 Windows x86_64 和 Linux x86_64。

## 上游与许可

基于 `rust-v0.146.0`。完整原始说明见 [README_UPSTREAM.md](README_UPSTREAM.md)，上游为 [openai/codex](https://github.com/openai/codex)。沿用 Apache-2.0 许可证。
