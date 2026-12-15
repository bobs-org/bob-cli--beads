# Bead: bob-cli-t2.1 — Gaps section grammar, writer, vectors, and config

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.1` · **Size:** medium
**Created:** 2026-12-02 13:32:20 EST · **Closed:** 2026-12-02 14:29:51 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

grammar: add `src/native/gap_notes/` with the `## Gaps` parser and row writer, shared vectors, the `gaps.note_prompt` config key, and the vault-format contract.

## Notes

[2026-12-02T19:29:38Z · bob-cli-t2.1] PROPOSED FOLLOW-UP: just check is red at HEAD independent of this phase — 6 clippy-gate errors (albums/sync.rs:988, capture_complete/cli.rs:584, capture_drawers.rs:491,648, relation_labels/scan.rs:224,490) and 4 lib test failures (pomodoro_themes ttl sweep, prose relocate round_trip, prose extract_then_inline, relation_labels catalog_scan_prunes) reproduce identically on the clean base tree

[2026-12-02T19:29:43Z · bob-cli-t2.1] PROPOSED FOLLOW-UP: docs-check budget collision needs a seal-phase/Bryan decision — plan-mandated reference updates add 48 words to configuration.md (5996/6000 headroom) and 95 to vault-format.md (6000/6000, zero headroom), so docs-check lint fails 2 budget errors with the faithful updates in place; options are raising reference caps or moving mature reference prose into the budget-exempt contract pages

[2026-12-02T19:29:51Z · bob-cli-t2.1] Grammar phase done and verified: src/native/gap_notes/{parse,write,vectors}.rs with ## Gaps parser (colon pins, children, duplicate_pin/too_long/duplicate-section diagnostics) and upsert/clear writer; tests/fixtures/gap_notes/vectors.json (11 rows + 16 write vectors, rust+js runners); Gaps structural H2 with drawer test; gaps.note_prompt config (1-240/off, default 15); docs/gap-notes.md registered as contract order 64 with regenerated nav/README/contracts index. Verified: cargo fmt clean, 70 gap + 256 config + 36 capture_drawers lib tests pass, cli docs_reference golden unchanged, epic-symbols clean. Known reds, all pre-existing or escalated: 6 clippy-gate errors + 4 lib failures reproduce on clean tree (follow-up noted); docs-check carries 2 budget errors from the plan-mandated reference updates (5996->6044 and 6000->6095 vs 6000 cap, follow-up noted for seal).

## Dependencies

- **Blocks:** [bob-cli-t2.2](bob-cli-t2.2.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t2.3](bob-cli-t2.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.1/README.md) | [bob-cli-t2.1](bob-cli-t2.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`159f5c3`](https://github.com/bobs-org/bob-cli/commit/159f5c36256d82c9d70b2b3fae770586f809139d) | feat(gap-notes): add ## Gaps parser, writer, vectors, config and contract docs | [bob-cli-t2.1](bob-cli-t2.1.md) | 2026-12-02 14:31:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
