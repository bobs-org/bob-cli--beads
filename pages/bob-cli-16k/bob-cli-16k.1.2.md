# Bead: bob-cli-16k.1.2 — REVIEW walk group in bob

[Bead Pages](../README.md) / [bob-cli-16k.1](bob-cli-16k.1.md) / bob-cli-16k.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-16k--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-16k.md) · **Assignee:** `bob-cli-16k.1.2` · **Size:** medium
**Created:** 2026-12-25 08:28:29 EST · **Closed:** 2026-12-25 09:50:50 EST
**Plan:** [202612/better\_review\_lane.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/better_review_lane.md)

## Description

walk_rule: add the in_review tier, its order, row words, and schema 18 output to bob freshness, teach bob walks the eleventh group, and publish shared vectors and docs.

## Notes

[2026-12-25T14:50:40Z · bob-cli-16k.1.2] PROPOSED FOLLOW-UP: release builds warn about an unused import in src/native/gkeep/batch.rs:29 — `env as bob_env` is used only by #[cfg(debug_assertions)] test hooks, so `cargo build --release` prints an unused_imports warning that the debug check gate cannot see. Not caused by this phase; the file is untouched here.

[2026-12-25T14:50:50Z · bob-cli-16k.1.2] REVIEW group is in bob freshness (schema 18, tier in_review, per-row agent, in_review_due) and bob walks (schema 1), between PROJECTS and PENDING. Verified: sase tool run check passed (run e2dfa1a0adc71f108add49a24ecd5783); just docs-check and just docs-tutorial passed; shared vectors IR1-IR16 in tests/fixtures/freshness_in_review/vectors.json pass through a real scan, and dropping the agents leaves rows, totals and decide unchanged; walks vectors S10-S12 pass. Live vault, read-only, old and new binary at one BOB_NOW: same 78 rows, same decide, walk 78 and commitments 61, old PENDING 7 = REVIEW 3 + PENDING 4. Inside PENDING one row moved, because note grouping now follows only the rows still there. Median of 6 runs: freshness list 1.918s before, 1.844s after; walks 1.659s before, 1.583s after. For the plugin phases: copy vectors.json byte-for-byte; docs/freshness.md still says namespace v15 has no REVIEW group. No memory notes edited.

## Dependencies

- **Blocks:** [bob-cli-16k.1.3](bob-cli-16k.1.3.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.4](bob-cli-16k.1.4.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.5](bob-cli-16k.1.5.md) ✓ · ⧖ 2026-12-25
- **Blocks:** [bob-cli-16k.1.6](bob-cli-16k.1.6.md) ✓ · ⧖ 2026-12-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-16k.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.2/README.md) | [bob-cli-16k.1.2](bob-cli-16k.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`080a0ca`](https://github.com/bobs-org/bob-cli/commit/080a0cad1342191819e13c652c5bbbd683707465) | feat(freshness)!: walk returned tasks in a REVIEW group before PENDING | [bob-cli-16k.1.2](bob-cli-16k.1.2.md) | 2026-12-25 09:52:01 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-16k.1.2][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-16k.1.3][2] | See what the walk_rule phase landed and its notes | 1 |
| read-by | [agent:bob-cli-16k.1.5][3] | Notes from upstream phases for walk_ledger | 1 |
| read-by | [agent:bob-cli-16k.1.7][4] | Notes on waiting_in agent facts lookup API | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-16k.1.7/README.md

<!-- sase:referenced-by:end -->
