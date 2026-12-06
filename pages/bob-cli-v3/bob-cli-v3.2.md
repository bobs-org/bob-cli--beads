# Bead: bob-cli-v3.2 — bob-cli bullet sync planner, gaps.track\_empty, and bob gaps sync

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.2` · **Size:** medium
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 17:31:25 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

sync-engine: add the pure idempotent planner that inserts, prunes, and re-pins childless empty bullets, the gaps.track_empty opt-out, the explicit `bob gaps sync` command, stale-bullet lint fixes, and Rust-only sync vectors.

## Notes

[2026-12-06T22:30:51Z · bob-cli-v3.2] PROPOSED FOLLOW-UP: just lint fails on clean base with clippy::collapsible_if at src/native/capture_complete/cancel.rs:88 (55c2f49f / bob-cli-ux); distinct from closed bob-cli-tf sites

[2026-12-06T22:31:00Z · bob-cli-v3.2] PROPOSED FOLLOW-UP: just test on this host: 26 lib + 6 CLI highlights/ref failures from pandoc alerts unsupported for commonmark_x (bob-cli-uj / bob-cli-tz.5); 2 CLI capture tests from bob-cli-ux (merge_project_open_work vs merge_source_project; project-source dry-run JSON)

[2026-12-06T22:31:25Z · bob-cli-v3.2] Shipped the empty-bullet planner, gaps.track_empty, bob gaps sync, stale_empty check fix, and 12 Rust-only sync vectors. Verified: cargo fmt; 67 gap_notes lib tests; 31 gap_notes CLI tests including 7 sync cases; catalog 120; just docs-gen + docs-check. just lint/test still red on clean-base collapsible_if (cancel.rs:88), pandoc alerts, and two ux capture tests — recorded as PROPOSED FOLLOW-UP. Memory left for closeout.

## Dependencies

- **Depends on:** [bob-cli-v3.1](bob-cli-v3.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.3](bob-cli-v3.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.2/README.md) | [bob-cli-v3.2](bob-cli-v3.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ca29d5f`](https://github.com/bobs-org/bob-cli/commit/ca29d5f030127953aab34cc72fa7f9bd2b7106d7) | feat(gap-notes): add empty-bullet planner and bob gaps sync | [bob-cli-v3.2](bob-cli-v3.2.md) | 2026-12-06 17:33:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.2][1] | Need the phase scope, design file, notes, and epic DECISIONS | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.2/README.md

<!-- sase:referenced-by:end -->
