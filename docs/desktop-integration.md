<!-- Copyright 2026 jhckevin; SPDX-License-Identifier: Apache-2.0 -->

# Codex Desktop 连接指南

## Windows 原生模式

1. 将 Release 中的 `codex.exe` 放到 `%LOCALAPPDATA%\Programs\codex-compaction\codex.exe`。
2. 验证：
   ```powershell
   $bin = "$env:LOCALAPPDATA\Programs\codex-compaction\codex.exe"
   & $bin --version
   & $bin app-server --help
   ```
3. 设置：
   ```powershell
   [Environment]::SetEnvironmentVariable("CODEX_CLI_PATH", $bin, "User")
   ```
4. 完全退出并重开 Desktop。
5. 检查：
   ```powershell
   Get-CimInstance Win32_Process -Filter "Name='codex.exe'" |
     Select-Object ProcessId, ExecutablePath, CommandLine
   ```

Desktop 仍负责 UI 与辅助程序；指定 CLI 提供 app-server。配置和会话仍位于用户的 `.codex` 目录。

## 回退

```powershell
[Environment]::SetEnvironmentVariable("CODEX_CLI_PATH", $null, "User")
```

## 限制

- `CODEX_CLI_PATH` 是当前兼容入口，不是稳定公开设置。
- 不要覆盖 `C:\Program Files\WindowsApps`。
- WSL 模式需要 Linux ELF，不能指向 Windows EXE。
- Desktop 与 CLI 共用配置，修改前建议备份。
- 无法启动时先移除变量，再检查 `codex app-server --help`。

相关上游问题：[Windows/WSL 与 CODEX_CLI_PATH](https://github.com/openai/codex/issues/28086)。
