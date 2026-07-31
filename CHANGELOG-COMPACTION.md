# Compaction extension changelog

## 0.146.0-compaction.1

Base: OpenAI Codex CLI `rust-v0.146.0`.

- Add optional `[compaction].base_url` and `[compaction].model`.
- Inherit unspecified values from the active provider and session.
- Preserve provider authentication, headers, retries, and timeouts.
- Enable remote compaction for compatible third-party providers when configured.
- Add configuration, route inheritance, and eligibility tests.
