# TODO

Seeded 2026-12-29 by tracker-discipline-hook: this root has AGENTS.md/CLAUDE.md,
so it is a control surface and must record what it is working on.

- [x] Documentation sweep, branch `docs/sweep-2026-12-28` (2026-12-28):
  - Assessed every plan/analysis doc against code and `git log`; no doc fully
    completed, so nothing moved to `docs/archive/` (archive created, empty).
  - Struck completed items in `docs/plans/2026-02-20-tests-and-todos.md` and
    `docs/plans/2026-02-20-tests-and-todos-design.md`; open remainder: tests for
    `cli/gateway.rs`, `cli/hooks.rs`, `cli/cron.rs`, `builtin/routine.rs`,
    `llm/mod.rs` (+ `channels/mod.rs`, `channels/wasm/mod.rs`, `agent/mod.rs`,
    `lib.rs`).
  - Re-measured and revised `TEST_COVERAGE_ANALYSIS.md` (2,196 tests / 209
    files; Priorities 2/3/5/7 done, 1/4 partial, 6 + coverage tooling open),
    `SECURITY_ANALYSIS.md` (49 findings, 19 remediated, 30 open; section
    headings, risk table, conclusion corrected), `GAP_ANALYSIS.md` (30 modules,
    test count), `docs/architecture/TEST_COVERAGE.md` (totals + wrong Yes/No
    rows; gate `repo-tools check --docs` green, 33 claims), `README.md` and
    `docs/user-guide.html` (stale test counts).
  - Added `docs/README.md` index; no files moved, so no links broke.
    `tools/` does not exist; unchanged.
  - Left uncommitted in the working tree and no CHANGELOG entry, per the task
    instruction.
