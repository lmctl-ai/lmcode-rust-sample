# AGENTS.md

Native Rust host sample for compiled lmscript bytecode (lmcode Rust SDK, vendored in `vendor/lmcode-rust`). Not an interpreter.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-rust-sample
depends_on: lmctl-ai/lmcode-rust
```

## Start here

- Read `durable-memory/index.md` first (pins, protocol ownership, status).
- Code: `src/shop.rs` (domain and bindings), `src/main.rs` (CLI and result protocol).
- Contract and corpus: `sample-suite/CONTRACT.md`, `sample-suite/`.

## Build and test

- Needs Rust stable, Python 3, Bash, Node 24 and an lmscript compiler: `LMSCRIPT_BIN=/path/to/lmscript ./test.sh`.
- `python3 scripts/sync.py check` verifies vendored files against `sdk.lock` and `suite.lock`.

## Rules for agents

- Never edit vendored SDK source, expectations or locks by hand; use `scripts/sync.py`.
- No crates.io dependencies; keep the build self-contained.
- Do not touch `.github/workflows` unless asked. Never commit secrets.
- Documentation must be Markdown, no emoji, no transcripts.
