# Bead: bob-cli-z0.13 — Universal gs and the species-aware Snapshot sheet

[Bead Pages](../README.md) / [bob-cli-z0](README.md) / bob-cli-z0.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.13` · **Size:** medium
**Created:** 2026-12-15 10:32:49 EST · **Closed:** 2026-12-15 23:45:04 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

## Description

snapshot_sheet: gs and the open-prose-snapshot command work on every eligible note. The sheet gets Keeps/Version/Prints/Task/Label/Options rows and refused kinds get a teaching notice. bob-project-tasks' two commands route into the sheet, and Command Mode is retitled.

## Notes

[2026-12-16T04:45:04Z · bob-cli-z0.13] Universal gs + species-aware Snapshot sheet landed in bob-plugins (uncommitted, committed via sase_final). Command open-prose-snapshot now 'Snapshot this note'; non-prose notes use the z0.12 SnapshotService (bob snapshots keep) with a pure sheet model (new 241trb fragment): species kicker badge in card accent hue + track/record crumb, Keeps/Version/Prints/Task/Label/Options rows, per-table buttons, unread line, first-keep disclosure, Retry toast; refused species and bob closing codes show bob's sentence as a Notice, never the modal; old bob (no snapshots) keeps the missing-capability notice. Prose sheet unchanged (parity). bob-project-tasks Snapshot-to-Highlights commands open the sheet (closed variant presets -C) when the note is eligible and the capability exists, else fall back to the old ref-create path. Command Mode row retitled. Verified on origin/master 3322fc54 (with z0.14 cabinet + agent-card merged): npm test exit 0 (12,629 unit pass / 0 fail, perf 48/48), build:check, docs:inventory:check, validate-manifests 12/12, npm run docs:check vs bob-cli (449 passed, 1 skipped). New tests: test-ledger-tools-note-snapshot-sheet.cjs 16/16, project-tasks snapshot 13/13 (4 new). Live e2e with bob built from bob-cli master: obsidian-note-snapshots-e2e 29/29 (real command id, cardless ordinary note, generated track page, keyboard-only, light/dark/forced-colors, 320px; budgets sheetLayoutMs 26, sheetNumbersMs 47, closed-note sheet 154 ms); obsidian-prose-snapshots-e2e 33/33 (layout 30 ms, numbers 95 ms) after hardening openPost against z0.12's recorded reload flake. Bundle budget: bob-project-tasks rebaselined to 11040 bytes (ceiling 11592) for the new routing. Deployed via bob plugins sync -n: Ledger Tools 1.187.37, Command Mode 0.7.3, Project Tasks 1.2.2. Athena's installed bob 0.9.1 has no 'bob snapshots', so the live vault stays prose-only until the release train ships it. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-z0.12](bob-cli-z0.12.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z0.16](bob-cli-z0.16.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md) | [bob-cli-z0.13](bob-cli-z0.13.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@3b532cd`](https://github.com/bobs-org/bob-plugins/commit/3b532cd4a4dba01e713cff2b4151815c54c0741e) | feat(snapshots): open the species-aware Snapshot sheet on every eligible note | [bob-cli-z0.13](bob-cli-z0.13.md) | 2026-12-15 23:45:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.12][1] | see sibling phase status to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.13][2] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-z0.14][3] | See sibling phase status, notes, and what the SnapshotService provides to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.15][4] | Sibling phase notes: what SnapshotService, cabinet, sheet, and diff provide, to build version_sheet on top | 1 |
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
