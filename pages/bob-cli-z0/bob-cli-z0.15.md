# Bead: bob-cli-z0.15 — Contents-first version sheet and the Ref Card Printed-from strip

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.15

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.15` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-16 00:13:03 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

version_sheet: generalize the prose version sheet (Contents-first for the album family, a frozen outline plus labelled diff for projects/areas, inert rendering of kept bytes) and add the Ref Card "Printed from" strip.

## Notes

[2026-12-16T05:12:25Z · bob-cli-z0.15] PROPOSED FOLLOW-UP: Make the prose version sheet inert too — ProseSnapshotVersionModal (bob-plugins 241tq) still renders kept Markdown through Obsidian MarkdownRenderer, so Dataview blocks, live embeds, and task checkboxes in a kept prose version can run or act; reuse snapshotInertRender (241tqa) as NoteSnapshotVersionModal does. Left unchanged here because the phase said prose stays unchanged.

[2026-12-16T05:12:30Z · bob-cli-z0.15] PROPOSED FOLLOW-UP: Fix a stale-answer race in the prose version sheet — in ProseSnapshotVersionModal (241tq), switching to a synchronously blocked view (a first version's Changes in) does not bump snapshotRequest, so a late in-flight Changes since answer overwrites the status/body. NoteSnapshotVersionModal (241tqb) fixes it by incrementing snapshotRequest at the top of snapshotLoadCurrentView; apply the same to the prose sheet.

[2026-12-16T05:12:35Z · bob-cli-z0.15] PROPOSED FOLLOW-UP: bob snapshots diff (prose/words engines) reports sections as state renamed when from_title equals title — bob-cli diff should emit changed there; the plugin normalizes it in snapshotVersionSections (241trb) for now.

[2026-12-16T05:12:41Z · bob-cli-z0.15] PROPOSED FOLLOW-UP: Add a live Obsidian e2e for the note version sheet and Ref Card Printed-from strip — album/track Contents with lazy bodies, project Outline, inert page (Dataview/embeds/tasks), Tab/[ ]/y/Esc keys, Changes since from the strip, light/dark/forced-colors/320px. This phase proved them with unit fixtures captured from real bob output plus the existing note-snapshots e2e as a load smoke test.

[2026-12-16T05:12:46Z · bob-cli-z0.15] PROPOSED FOLLOW-UP: Album-family Changes since reads saved files only — the version sheet passes an unsaved buffer via stdin for single-file subjects, but for an album it does not save dirty record/track editors first (keep does via the SnapshotService pre-flush); consider flushing open album editors before bob snapshots diff.

[2026-12-16T05:13:03Z · bob-cli-z0.15] Implemented in bob-plugins (Ledger Tools 1.187.38, rebased on z0.13's 3b532cd): SnapshotService show/diff/canCompare readers (bob snapshots show [-F], bob snapshots diff -f json, -s stdin for single-file buffers, snapshot_diff_v1 gate); NoteSnapshotVersionModal for every non-prose kind (album/track open on Contents via diff vN vN with grouped titles and lazy record bodies, track filtered to its page; record/notebook/ordinary full text; project/area frozen Outline + labelled line diff; Changes since/in with records ＋✎⇄− marks); an inert renderer (no Dataview, embeds, task toggles, or link rewrites); Snapshots-cabinet rows open the sheet; Ref Card Printed-from strip (PRINTED FROM vN · day · standing · Changes since) from the service cache, repainted on new lists, spawning nothing; prose sheet behavior unchanged. Verified: new suite test-ledger-tools-snapshot-version-sheet 16/16 on fixtures captured from a real bob; full npm test 12630 pass/0 fail/6 skipped + perf 48/48; build:check, docs:check passed; fragments <=1000 lines; live obsidian-note-snapshots-e2e 29/29 on the rebuilt plugin; bob plugins sync deployed. Docs: cabinets, ref-card, plugin-apis snapshots v1, album/track/record/area-project/notebook cards. Five PROPOSED FOLLOW-UPs recorded.

## Dependencies

- **Depends on:** [bob-cli-z0.10](bob-cli-z0.10.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [bob-cli-z0.14](bob-cli-z0.14.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.16](bob-cli-z0.16.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.15](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md) | [bob-cli-z0.15](bob-cli-z0.15.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@dc00557`](https://github.com/bobs-org/bob-plugins/commit/dc0055726a3440a70f25e80f4ea91a4b552887e1) | feat(snapshots): open every kind's kept version in an inert, Contents-first version sheet and add the Ref Card Printed-from strip | [bob-cli-z0.15](bob-cli-z0.15.md) | 2026-12-16 00:13:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.13][1] | check sibling phase progress to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.14][2] | See sibling phase status, notes, and what the SnapshotService provides to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.15][3] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z0.16][4] | Collect closing-note measurements and verification for the finish budget table | 1 |
| read-by | [agent:bob-cli-z0.2][5] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.land][6] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-z0.land.md

<!-- sase:referenced-by:end -->
