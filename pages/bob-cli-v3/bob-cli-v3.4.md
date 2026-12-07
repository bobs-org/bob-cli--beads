# Bead: bob-cli-v3.4 — bob-plugins empty-row paint, flag layers, and ghost dedup

[Bead Pages](../README.md) / [bob-cli-v3](README.md) / bob-cli-v3.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.84.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.84.final.w0.md) · **Assignee:** `bob-cli-v3.4` · **Size:** medium
**Created:** 2026-12-06 13:55:53 EST · **Closed:** 2026-12-06 16:48:10 EST
**Plan:** [202612/empty\_gap\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/empty_gap_bullets.md)

## Description

plugin-paint: update the JS row/write twins from the shared vectors, paint empty and stale bullets in Live Preview and Reading view, add the quiet needs-note flag to the heading chip and Day Strip, show the live tail as an unflagged open row, and suppress duplicate ghosts.

## Notes

[2026-12-06T21:36:20Z · bob-cli-v3.4] PROPOSED FOLLOW-UP: Triage clean-base plugin gate failures — test-ledger-tools-choice-pickers.cjs still fails the Parent action/p-key assertion; test-editor-update-cpu-performance.cjs reports 36.78 ms/op > 34.5 on untouched master (tracked by bob-cli-um).

[2026-12-06T21:47:49Z · bob-cli-v3.4] PROPOSED FOLLOW-UP: Fix clean-base clippy deny in src/native/capture_complete/cancel.rs:88 — just check fails on collapsible_if in the unchanged CLI checkout; no matching task bead found.

[2026-12-06T21:48:10Z · bob-cli-v3.4] Implemented empty-row parsing/writing, warning counts and paint, deduped ghosts, and live-tail info rows in bob-plugins; copied CLI vectors byte-for-byte, built, passed 91 targeted tests and all docs gates (449 passed, 1 skipped), synced plugin to vault. Full npm test has two clean-base failures; just check hits an unchanged clean-base collapsible_if. Recorded all three follow-ups. epic-symbols reported none.

## Dependencies

- **Depends on:** [bob-cli-v3.1](bob-cli-v3.1.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-v3.5](bob-cli-v3.5.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-v3.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.4/README.md) | [bob-cli-v3.4](bob-cli-v3.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f99fe6f`](https://github.com/bobs-org/bob-plugins/commit/f99fe6f14a4d3a7d34df7b89e3f018abef655bb6) | feat(gaps): paint empty rows and suppress duplicate ghosts | [bob-cli-v3.4](bob-cli-v3.4.md) | 2026-12-06 16:49:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v3.4][1] | Need the phase scope, earlier work notes, epic decisions, and design file | 1 |
| read-by | [agent:bob-cli-v3.5][2] | check if plugin-paint dependency landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-v3.5/README.md

<!-- sase:referenced-by:end -->
