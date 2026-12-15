# Bead: bob-cli-s1.4 — Prose Card, Prose cabinet, and Outline cabinet summaries

[Bead Pages](../README.md) / [bob-cli-s1](README.md) / bob-cli-s1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ge` · **Assignee:** `bob-cli-s1.4` · **Size:** medium
**Created:** 2026-11-29 11:53:06 EST · **Closed:** 2026-11-29 12:45:47 EST
**Plan:** [202611/prose\_summaries.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prose_summaries.md)

## Description

card-plugin: in bob-ledger-tools, add the Prose Card's ＋ Add summary ghost. Give Prose cabinet rows muted summaries, add-summary ghosts, a missing-summary chip, and summary-aware repaint. Show section summaries in the Outline cabinet. Ship docs, tests, version, and sync.

## Notes

[2026-11-29T17:45:27Z · bob-cli-s1.4] PROPOSED FOLLOW-UP: bob-cli docs-check budget overage — docs/reference/json-outputs.md at 6012 words over the 6000 cap on the clean tree (from s1.1 outline additions), fails npm run docs:check in bob-plugins; needs a trim or cap change

[2026-11-29T17:45:47Z · bob-cli-s1.4] card-plugin done in bob-ledger-tools 1.180.0: Prose Card + Add summary ghost (shares notebook ghost class, opens Property Editor on summary, = still focuses title); Outline rows show section.summary.text as a muted second line with tooltip (feature-detected, summary-only sections still read to write); Prose cabinet rows keep link — summary shape with muted dek plus inline ghost (apiNotebookOpenSummary), header attention {no summary +N} with problems summary-missing:N (never opens cabinet); repaint stays summary-aware via existing digest + foot metadata refresh. Verified: stub 16/16, cabinets-prose 27/27, chrome/keys/host-catalogs/reading-paint + stub 49/49, home/notebook suites 72/72, build:check + validate + inventory clean, vault synced to 1.180.0. Not verified: real-Obsidian e2e cabinets (no xvfb harness here). Pre-existing docs-check budget failure recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-s1.1](bob-cli-s1.1.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-s1.6](bob-cli-s1.6.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.4/README.md) | [bob-cli-s1.4](bob-cli-s1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ca33fe3`](https://github.com/bobs-org/bob-plugins/commit/ca33fe37a06e61ab3009fb9bddd7378a219de8da) | feat(prose): add Prose Card ghost, cabinet summaries, and outline deks | [bob-cli-s1.4](bob-cli-s1.4.md) | 2026-11-29 12:47:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s1.4][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-s1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s1.land/README.md

<!-- sase:referenced-by:end -->
