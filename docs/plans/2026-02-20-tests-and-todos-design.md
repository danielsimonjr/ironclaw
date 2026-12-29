# Tests & Feasible TODOs Design

Date: 2026-02-20

> **Status 2026-12-28:** all 3 TODO implementations shipped. 16 of the 25 test
> targets shipped. Still untested: `src/llm/mod.rs`, `src/channels/wasm/mod.rs`,
> `src/channels/mod.rs`, `src/agent/mod.rs`, `src/lib.rs`,
> `src/tools/builtin/routine.rs`, `src/cli/gateway.rs`, `src/cli/hooks.rs`,
> `src/cli/cron.rs`.

## Scope

3 TODO implementations + unit tests for ~25 untested files.

## TODO Implementations

### ~~1. OAuth nonce lookup (`channels/wasm/router.rs:431`)~~ (done, e991c282d)
Convert TODO to explanatory doc comment. The OAuth flow already uses local callbacks via `authorize_mcp_server()` which handles the full flow synchronously. The nonce-based lookup is a future iteration that isn't needed with the current design.

### ~~2. WIT description/schema extraction (`tools/wasm/runtime.rs:256,269`)~~ (done, 0e9b5d386)
Parse the WAT/WIT component type information to extract tool description and JSON schema instead of returning hardcoded defaults. Use wasmtime's component type introspection API to read exported function signatures and doc annotations.

### ~~3. Edge TTS WebSocket (`media/edge_tts.rs:212`)~~ (done, 0e9b5d386)
Implement the WebSocket connection to Microsoft Edge TTS endpoint using tokio-tungstenite. The protocol: connect to `wss://speech.platform.bing.com/consumer/speech/synthesize/readaloud/edge/v1`, send SSML payload, receive binary audio chunks. The existing `build_ssml()` and voice selection logic is already implemented.

## Test Strategy

### Pure function files (9 — 4 tested, 5 open)
- ~~`estimation/mod.rs` — EMA calculation, cost estimation helpers~~ (done, 0e9b5d386)
- ~~`cli/mod.rs` — CLI arg parsing~~ (done, 10479b7c9)
- `llm/mod.rs` — Provider construction helpers (open)
- ~~`channels/wasm/error.rs` — Error type conversions~~ (done, 0e9b5d386)
- `channels/wasm/mod.rs` — WASM channel routing (open)
- `channels/mod.rs` — Channel type helpers (open)
- ~~`extensions/mod.rs` — Extension manager helpers~~ (done, 10479b7c9)
- `agent/mod.rs` — Agent construction (open)
- `lib.rs` — Module re-exports (smoke test) (open)

### Async files (10 — all tested)
- ~~`llm/provider.rs` — Default trait method behavior, message formatting~~ (done, 0e9b5d386)
- ~~`channels/channel.rs` — Channel trait default implementations~~ (done, 0e9b5d386)
- ~~`media/transcription.rs` — Transcription config, error paths~~ (done, 0e9b5d386)
- ~~`media/vision.rs` — Vision config, error paths~~ (done, 0e9b5d386)
- ~~`channels/repl.rs` — Input parsing, command detection~~ (done, 75abc3b94)
- ~~`sandbox/mod.rs` — Config construction, availability checks~~ (done, 75abc3b94)
- ~~`channels/manager.rs` — Manager construction, channel registration~~ (done, 75abc3b94)
- ~~`channels/webhook_server.rs` — Webhook config, signature verification helpers~~ (done, 10479b7c9)
- ~~`tools/wasm/mod.rs` — WASM tool loading config~~ (done, 75abc3b94)
- ~~`tools/builtin/restaurant.rs` — Input parsing, parameter validation~~ (done, 1ecb7adaf)

### Infra-light files (6 — 2 tested, 4 open)
- `tools/builtin/routine.rs` — Cron expression parsing, routine parameter validation (open)
- ~~`cli/doctor.rs` — Health check item construction, status formatting~~ (done, 75abc3b94)
- ~~`channels/web/mod.rs` — Web gateway config, route matching~~ (done, 75abc3b94)
- `cli/gateway.rs` — Gateway command parsing (open)
- `cli/hooks.rs` — Hook command parsing (open)
- `cli/cron.rs` — Cron command parsing (open)

### Skipped (infra-heavy, ~20 files)
- `history/store.rs`, `workspace/repository.rs`, `db/postgres.rs`, `db/mod.rs`, `db/libsql_migrations.rs` — require live database
- `main.rs` — integration test territory
- `error.rs` — error types tested transitively

## Out of Scope
- Sandbox execution TODOs (user decision)
- Stub service tools (ecommerce, marketplace, restaurant, taskrabbit API implementations)
- Database integration tests
- main.rs tests
