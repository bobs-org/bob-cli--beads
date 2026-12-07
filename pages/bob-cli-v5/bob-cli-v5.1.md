# Bead: bob-cli-v5.1 — Truthful tracks consequence and outline-aware walk replans in bob

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.1` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 15:48:24 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

cli_truthful_tracks: make bob's dry-run tracks consequence list exactly the pages whose bytes change, skip untracked fields, replan grouped walks when outline pre-order changes, document declared-order positions, and close bead bob-cli-v2.

## Notes

[2026-12-06T20:47:53Z · bob-cli-v5.1] PROPOSED FOLLOW-UP: `cargo test -p bob-obsidian --test cli` has 2 pre-existing failures that reproduce identically on the clean base tree: capture::merge_in::merge_in_source_refusal_matrix_is_atomic and capture::relations_dependents::closing_a_project_source_moves_its_edge_without_linking_residents

[2026-12-06T20:48:00Z · bob-cli-v5.1] PROPOSED FOLLOW-UP: `just check` clippy gate fails pre-existing on untouched src/native/capture_complete/cancel.rs:88 (collapsible_if) — reproduces without this phase change

[2026-12-06T20:48:24Z · bob-cli-v5.1] cli_truthful_tracks done. ops.rs: signature-based rewrites (per-page schema inputs incl. prev/next ring labels, descendant subtrees, parent chain), tracks: selection gating per side, unsafe-key exclusion; plan.rs: walk_needs_replan compares effective-outline pre-order. Tests: 10 cross-check tests asserting consequence == real track-planner byte diffs across 9 op cases, 2 walk C1 direction tests, all 277 albums lib tests green, full workspace green except 2 pre-existing cli failures reproduced on base (noted as follow-ups). docs/records.md updated (declared-order positions, parent-slot pairing, truthful rewrites, pre-order replans). Live dry run: nested-leaf description edit reports exactly 2 rewrites; outline-neutral move reports tracks:null. bob-cli-v2 closed.

## Dependencies

- **Blocks:** [bob-cli-v5.10](bob-cli-v5.10.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.1/README.md) | [bob-cli-v5.1](bob-cli-v5.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`034c348`](https://github.com/bobs-org/bob-cli/commit/034c348cf7f2d590ba4bf608dd4ac58229172d0d) | feat(albums): truthful track consequence pages and pre-order walk replans | [bob-cli-v5.1](bob-cli-v5.1.md) | 2026-12-06 15:50:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-v5.10][2] | Check cli_truthful_tracks landed work for BOB_BIN and docs/records.md | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.10/README.md

<!-- sase:referenced-by:end -->
