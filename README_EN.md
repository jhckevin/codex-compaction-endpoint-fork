# Codex CLI Compaction Endpoint

[中文](README.md) · [Upstream README](README_UPSTREAM.md)

An OpenAI Codex CLI **0.146.0** compatibility extension adding a configurable remote compaction route for Responses API-compatible relays, reverse proxies, and dedicated compaction services.

> Not an official OpenAI distribution. It stays close to upstream 0.146.0 except for this extension.

## Configuration

```toml
[compaction]
base_url = "https://compact.example.com/v1"
model = "gpt-5.6-mini"
```

`base_url` is the API root, not the full `/responses/compact` URL. The route is appended using the existing Responses API convention.

| Configuration | Endpoint | Model |
|---|---|---|
| No table | Upstream behavior | Session model |
| Empty table | Main provider URL | Session model |
| Only `model` | Main provider URL | Configured model |
| Only `base_url` | Configured URL | Session model |
| Both | Configured URL | Configured model |

Authentication, headers, retries, and timeouts are inherited from the active provider. No second API key is stored. Explicit configuration enables remote compaction for compatible third-party providers.

## Example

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

Never commit real API keys.

## Install

Download an x86_64 archive from [Releases](../../releases). On Linux:

```bash
tar -xzf codex-x86_64-unknown-linux-gnu.tar.gz
install -m 0755 codex "$HOME/.local/bin/codex"
codex --version
```

## Codex Desktop

For native Windows mode:

```powershell
$bin = "$env:LOCALAPPDATA\Programs\codex-compaction\codex.exe"
[Environment]::SetEnvironmentVariable("CODEX_CLI_PATH", $bin, "User")
```

Fully quit and reopen Desktop. This is a compatibility hook, not a documented stable setting. Never overwrite WindowsApps. Roll back by setting the variable to `$null`. WSL requires a Linux ELF. See [Desktop integration](docs/desktop-integration.md).

## Build

```bash
cd codex-rs
cargo test --locked -p codex-config compaction_config --lib
cargo test --locked -p codex-core compaction_route_ --lib
cargo build --locked --release -p codex-cli --bin codex
```

Only Windows x86_64 and Linux x86_64 releases are produced.

## Upstream and license

Based on `rust-v0.146.0`. See [openai/codex](https://github.com/openai/codex) and [README_UPSTREAM.md](README_UPSTREAM.md). Apache-2.0.
