# Bead: bob-cli-sr.3 — Exact preview rows on the capture JSON wire

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.3` · **Size:** medium
**Created:** 2026-12-01 12:12:52 EST · **Closed:** 2026-12-01 14:18:38 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

preview-rows: add an additive `preview_rows[]` ({text, depth, role}) to every capture item that writes a new block. The rows are a projection of the exact staged bytes, roles survive requirement canonicalization, and human output prints from them. This fixes today's requirement Notes-drawer preview drift.

## Notes

[2026-12-01T18:38:07Z · bob-cli-sr.3] PROPOSED FOLLOW-UP: Resolve the clean-base rustfmt drift tracked by bob-cli-24; cargo fmt --all -- --check still reports formatting changes in the previously landed capture-clip files, and no files from this phase appear in that diff.

[2026-12-01T18:52:30Z · bob-cli-sr.3] PROPOSED FOLLOW-UP: Resolve the clean-base just lint failure in the already landed capture resolver: -D unused rejects unreferenced re-exports in capture_language/mod.rs and dead helpers in clip_placement.rs and drawer_bullet.rs. No files from this phase appear in those diagnostics; bead search found no existing task tracking this lint issue.

[2026-12-01T19:18:38Z · bob-cli-sr.3] Implemented exact preview_rows with text, depth, and role for new blocks, preserved provenance through requirement canonicalization, and rendered rows once in human output. Verified notebook clip rows match committed bytes, the CLI target passes 4479 tests, and just docs-check passes. Clean-base fmt/clippy failures are recorded as PROPOSED FOLLOW-UP notes; fmt cites bob-cli-24.

## Dependencies

- **Depends on:** [bob-cli-sr.1](bob-cli-sr.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.4](bob-cli-sr.4.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.3/README.md) | [bob-cli-sr.3](bob-cli-sr.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ee2dd35`](https://github.com/bobs-org/bob-cli/commit/ee2dd35e8cf18fbf2819444baef54b6992228c82) | feat(capture): add exact preview rows to capture JSON | [bob-cli-sr.3](bob-cli-sr.3.md) | 2026-12-01 14:20:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.3][1] | Verify the formatter follow-up note was recorded | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.3/README.md

<!-- sase:referenced-by:end -->
