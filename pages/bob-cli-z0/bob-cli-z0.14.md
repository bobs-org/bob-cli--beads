# Bead: bob-cli-z0.14 — Snapshots cabinet on every eligible card

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.14` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-15 23:32:20 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshots_cabinet: mount the derived cabinet on Prose, Album, Track, Record, Project, Area, and Notebook cards at the decided rank. Kind-native census and rows, per-target reading chips, the abandoned chip fix, and track/record cards showing the album history filtered to their target.

## Notes

[2026-12-16T04:31:48Z · bob-cli-z0.14] PROPOSED FOLLOW-UP: snapshots_v1 live.targets carries only {changed, unchanged_since}, so a Track/Record card header can say "Close changed since v7" but not the plan's "Close · 1 edited since v6", and filtered rows omit a measure because version.measure is album-wide (76 records, not the 9 in Close). Add per-target members and measure (additive) to live.targets and to readings/version rows, then show them in 241toa cabinetSnapshotsTargetSummary and the filtered rows.

[2026-12-16T04:31:54Z · bob-cli-z0.14] PROPOSED FOLLOW-UP: flake in bob-plugins `npm run docs:check` — its "documentation unit tests" stage (bob-cli tools/docs/tests/test_compatibility.py::test_assemble_exposes_build_and_compatibility_flag) failed once with shutil "File exists"/"No such file" errors under the shared ~/.cache/bob-plugins-docs/bob-cli/target/docs tree, then passed 449/449 on an unchanged rerun. Concurrent docs checks from two workspaces race on that one cache dir; give each run its own target dir or lock it.

[2026-12-16T04:32:03Z · bob-cli-z0.14] COORDINATION (for bob-cli-z0.13 / land agent): on non-prose cards the cabinet's ＋ Snapshot button renders only when plugin.proseSnapshotSheetEligible(path) === true and calls plugin.openProseSnapshotSheet({ path }) (241toa cabinetSnapshotsCanOpenSheet). Today those accept prose only, so the button stays hidden on Album/Track/Record/Project/Area/Notebook cards and lights up when snapshot_sheet generalizes them in place. If z0.13 renames them, update cabinetSnapshotsCanOpenSheet. Retry / Create reading task on non-prose rows already run through api.snapshots retry (bob snapshots keep -s) without the sheet.

[2026-12-16T04:32:20Z · bob-cli-z0.14] snapshots_cabinet done in bob-plugins (Bob Ledger Tools 1.187.36, deployed with bob plugins sync). cabinet_rank = top: snapshots is rank 5 in 240wa, first in every stack; tested propertyCardCabinetNumbering on Prose, Album, Track, Record, Project, Area, and Notebook extras before and after history appears: Snapshots takes the top number and no other cabinet number moves (prose-outline-merged numbering updated to match). The derived cabinet now mounts on Album, Track, Record, Project (incl. terminal), Area, and Notebook cards from the shared SnapshotService cache (new 241toa model, 241tpa rows), and Prose keeps the Bob Prose path unchanged (all original prose cabinet and sheet tests pass unchanged except the rank assertion). Kind-native census: album "v3 · 2h ago · 76 records · 1 edited", project/area "12 open · 4 fewer", notebook "+12 words"; album rows show records plus member changes (+2 ✎5) and one reading chip per printed target (Close ✓ 31 notes, Album ✓ 73 notes, options named); Track/Record cards list only the album versions that printed that page, headed "album history · Close unchanged since v2" or "Close changed since v3" from live.targets. Their paint key carries only the target state, so an unrelated sibling edit repaints the album card but not the Close card (tested). The abandoned chip fix: status abandoned/dropped reads "⊗ abandoned" in the shared chip mapper (Prose too), with bob's listed status as fallback until Obsidian caches the reference. Kept Show older (n) and Retry, and Create reading task on md-only rows (non-prose via api.snapshots retry → bob snapshots keep -s). Non-prose rows open their reading copy until version_sheet. Repaint: the provider subscribes to the service and repaints only mounts whose service paint key changed; album/record/track/notebook foot digests fold the key in (unchanged when no history). Verified: npm test 12599 unit (0 fail) + 48 perf pass after rebasing onto 7b276b9; 16 new cabinet tests incl. bob's captured snapshots_v1 fixture and a real stack assembly; npm run docs:check all gates pass (one earlier run hit a cache race, noted). Docs: cabinets.md, prose-card.md, albums.md, area-and-project-cards.md, notebook-card.md, record-card.md, track-card.md. Budgets: card paint zero spawns; per-paint cost on a 300-subject report 1.7 µs (applies, no history) and 3.5 µs (foot-digest fold, no history), 56 µs applies / 49 µs paint key for a 12-version album, 22 µs track-filtered paint key.

## Dependencies

- **Depends on:** [bob-cli-z0.12](bob-cli-z0.12.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.15](bob-cli-z0.15.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md) | [bob-cli-z0.14](bob-cli-z0.14.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@671e634`](https://github.com/bobs-org/bob-plugins/commit/671e6343919c3ac9ea5b06c2ad3ef8b232815cb6) | feat(snapshots): show the Snapshots cabinet on every eligible card | [bob-cli-z0.14](bob-cli-z0.14.md) | 2026-12-15 23:33:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.12][1] | see sibling phase status to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.13][2] | check sibling phase progress to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.14][3] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.15][4] | Sibling phase notes: cabinet details and finish-phase scope | 2 |
| read-by | [agent:bob-cli-z0.16][5] | Extract exact timing figures for each phase from the untruncated notes | 2 |
| read-by | [agent:bob-cli-z0.2][6] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.land][7] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->
