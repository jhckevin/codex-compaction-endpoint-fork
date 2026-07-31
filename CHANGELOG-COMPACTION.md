# Compaction extension changelog

## 0.146.0-compaction.1

Base: OpenAI Codex CLI `rust-v0.146.0`.

- Add optional `[compaction].base_url`, `[compaction].model`, and `[compaction].api_key_env`.
- Inherit unspecified values from the active provider and session.
- Preserve provider authentication and headers for same-origin routes.
- Reject cross-origin compaction routes unless a separate key environment variable is configured.
- Clear inherited custom headers and query parameters when separate compaction authentication is used.
- Enable remote compaction for compatible third-party providers when configured.
- Add configuration, route inheritance, and eligibility tests.
