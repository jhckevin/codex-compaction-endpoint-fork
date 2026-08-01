# Codex CLI Compaction Endpoint

[中文](README.md) · [Upstream README](README_UPSTREAM.md)

An OpenAI Codex CLI **0.146.0** compatibility extension adding a configurable remote compaction route for Responses API-compatible relays, reverse proxies, and dedicated compaction services.

This project addresses a common relay pain point: Codex hard-codes recognition of providers allowed to use the native compaction endpoint, so compatible relays can implement native `/responses/compact` yet still remain unusable.

It can also connect to Codex Desktop through `app-server` mode and serve as its compatible backend.

> Not an official OpenAI distribution. It stays close to upstream 0.146.0 except for this extension.

## Configuration

```toml
[compaction]
base_url = "https://compact.example.com/v1"
model = "gpt-5.6-terra-openai-compact"
api_key_env = "COMPACTION_API_KEY"
```

`base_url` is the API root, not the full `/responses/compact` URL. The route is appended using the existing Responses API convention.

| Configuration | Endpoint | Model |
|---|---|---|
| No table | Upstream behavior | Session model |
| Empty table | Main provider URL | Session model |
| Only `model` | Main provider URL | Configured model |
| Same-origin `base_url` | Configured URL; main auth may be inherited | Session model |
| Cross-origin `base_url` | Requires `api_key_env` | Session model |
| Full configuration | Configured URL and separate Bearer key | Configured model |

Same-origin endpoints inherit the active provider's authentication, headers, retries, and timeouts. Main-provider credentials are never forwarded across origins: a cross-origin endpoint must use `api_key_env`. When it is set, inherited custom headers and query parameters are cleared. Keys are read only from the environment.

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
base_url = "https://compact.example.com/v1"
model = "gpt-5.6-terra-openai-compact"
api_key_env = "COMPACTION_API_KEY"
```

Set `COMPACTION_API_KEY` before launching Codex. A third-party compaction service receives the conversation content being compacted, so use only a service you trust. Never commit real API keys.

## Install

Download the archive for your platform from [Releases](../../releases). Windows builds are provided for x64 and 32-bit x86 (`i686-pc-windows-msvc`).

On Linux:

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

Windows x86_64, Windows 32-bit x86, and Linux x86_64 releases are produced.

## Upstream and license

Based on `rust-v0.146.0`. See [openai/codex](https://github.com/openai/codex) and [README_UPSTREAM.md](README_UPSTREAM.md). This is an unofficial fork with no affiliation with or endorsement by OpenAI; “Codex” is used only to describe compatibility and origin. Apache-2.0. Release archives include `LICENSE`, `NOTICE`, modification notes, and third-party license notices.
