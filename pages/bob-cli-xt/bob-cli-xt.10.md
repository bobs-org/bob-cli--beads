# Bead: bob-cli-xt.10 — What changed, inside the version sheet

[Bead Pages](../README.md) / [bob-cli-xt](README.md) / bob-cli-xt.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.10` · **Size:** medium
**Created:** 2026-12-13 20:24:15 EST · **Closed:** 2026-12-14 06:35:16 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

## Description

version_changes: Add the Changes since and Changes in views to the version sheet, rendering `bob prose diff` by section.

## Notes

[2026-12-14T11:35:03Z · bob-cli-xt.10] PROPOSED FOLLOW-UP: snapshot_sheet e2e (bob-cli-xt.9) should cover Tab cycling Full text / Changes since / Changes in once scripts/obsidian-prose-snapshots-e2e.cjs exists — this phase covered those views in unit tests because xt.9 still owns that script.

[2026-12-14T11:35:16Z · bob-cli-xt.10] Version sheet Changes since (live buffer via --stdin) and Changes in (previous vs this) render bob prose diff JSON by section with del/ins grayscale markers. Unit tests 82/82; docs:check, build:check, docs inventory, and bob plugins sync (bob-articles 0.6.3, bob-ledger-tools 1.187.26) passed. snapshot_sheet e2e remains on still-open bob-cli-xt.9.

## Dependencies

- **Blocks:** [bob-cli-xt.11](bob-cli-xt.11.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.6](bob-cli-xt.6.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xt.8](bob-cli-xt.8.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md) | [bob-cli-xt.10](bob-cli-xt.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@00fe1dd`](https://github.com/bobs-org/bob-plugins/commit/00fe1dd7f48ee2df6c309ed2f096600de59edf57) | feat(snapshots): add Changes since and Changes in to the version sheet | [bob-cli-xt.10](bob-cli-xt.10.md) | 2026-12-14 06:36:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.land][1] | Check follow-ups touching shared Prose Card surfaces | 1 |
| read-by | [agent:bob-cli-xt.10][2] | Need the phase scope and design file | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md

<!-- sase:referenced-by:end -->
