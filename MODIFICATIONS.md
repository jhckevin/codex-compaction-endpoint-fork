# Modification notice

Copyright 2026 jhckevin

This distribution is an unofficial derivative of OpenAI Codex CLI, licensed
under Apache-2.0. It is based on upstream tag `rust-v0.146.0`, commit
`e363b08c9175ac1cbe5893615dd2cb9ddf95043b`.

The fork modifies the following behavior:

- adds `[compaction].base_url`, `model`, and `api_key_env`;
- enables explicitly configured remote compaction for compatible Responses API
  providers;
- inherits the session model and main endpoint when values are omitted;
- requires separate environment-based Bearer authentication for cross-origin
  compaction endpoints and prevents main-provider credential forwarding;
- adds tests, bilingual documentation, x86_64 packaging, and release automation.

Files changed from the upstream tag are identifiable with Git history. Upstream
Rust source files modified for the feature contain a prominent modification
comment. `README_UPSTREAM.md` preserves the upstream project documentation for
reference.

This fork is not affiliated with or endorsed by OpenAI. OpenAI and Codex names
are used only to identify the upstream project and compatibility target.

See `LICENSE` and `NOTICE` for upstream license and attribution terms.
Generated release archives also contain `THIRD_PARTY_LICENSES.html`.
