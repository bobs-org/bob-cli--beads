# Bead: bob-cli-13q.1.7 — Show set-aside changes where they belonged in the note

[Bead Pages](../README.md) / [bob-cli-13q.1](bob-cli-13q.1.md) / bob-cli-13q.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13q--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.md) · **Assignee:** `bob-cli-13q.1.7` · **Size:** medium
**Created:** 2026-12-22 18:33:40 EST · **Closed:** 2026-12-23 05:48:24 EST
**Plan:** [202612/conflict\_recovery.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/conflict_recovery.md)

## Description

note: In bob-conflicts, add the red banner on affected notes and read-only ghost rows at the exact place each change was lost, for any Markdown note.

## Notes

[2026-12-23T10:47:53Z · bob-cli-13q.1.7] Added the banner and ghost rows to plugins/bob-conflicts in bob-plugins (src/085-marks-model.js, src/105-marks.js). The banner is a CodeMirror top panel in Live Preview and Source mode, and a pinned element in Reading view. Ghosts are block widgets, in the two editors only. A line number from bob is trusted only when note_revision matches the editor's text; after that the place moves along with edits and hides when its line is gone. A change to a property hangs right below the properties. Embeds, hover previews and table cells have no marks.

For the prove phase: npm run test:e2e:conflict-marks runs it all in a real Obsidian (BOB_BIN needs bob conflicts), and scripts/obsidian-conflicts-e2e-lib.cjs makes the clones for both conflict runs. bob-conflicts is still not in the real plugins.sync allowlist, so it is not in the live vault yet.

[2026-12-23T10:48:00Z · bob-cli-13q.1.7] PROPOSED FOLLOW-UP: The area Property Card also mounts inside an open table cell — bob-ledger-tools takes the table cell's nested editor for the note's own editor, so clicking a cell in an area note draws a second card in the cell. state.field(editorEditorField) !== tab.editor.cm tells the two apart; bob-conflicts uses that check.

[2026-12-23T10:48:06Z · bob-cli-13q.1.7] PROPOSED FOLLOW-UP: The Vim cursor is drawn 180 px off its line the first time a note with a Property Card opens — if the cursor moves while the card is still mounting, the drawn block cursor stays at the old height until the next move. Seen in a real Obsidian with bob-conflicts turned off too.

[2026-12-23T10:48:24Z · bob-cli-13q.1.7] Added the red banner and the read-only ghost rows to bob-conflicts, for any Markdown note. Verified on the final build: 10 new unit tests; the full unit suite (14164 pass, 0 fail, 8 skipped); the performance suite (65 pass), where ten open conflicts in a 20,000-line note add about 0.01 ms per keystroke or less, nothing open adds nothing measurable, and first paint takes about 4 ms; build check, validate and the docs gate. Real Obsidian with real bob over real syncs in scratch clones: Live Preview, Source mode and Reading view, light, dark, forced colors and narrow; cursor keys, copy and folds; typing, deleting and undoing around a ghost; a write from outside; clicks; splits, a window of its own, an embed, a table cell, a property card and the end of a 2,500-task note; answering, and turning the plugin off. The Conflict Card run still passes. bob plugins sync ran without force and skips bob-conflicts until the prove phase allowlists it. Not run: macOS, canvas nodes and hover previews.

## Dependencies

- **Blocks:** [bob-cli-13q.1.12](bob-cli-13q.1.12.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13q.1.6](bob-cli-13q.1.6.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13q.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.7/README.md) | [bob-cli-13q.1.7](bob-cli-13q.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@f53bdd0`](https://github.com/bobs-org/bob-plugins/commit/f53bdd0b27d77731888270f04802a9627f5fd443) | feat(bob-conflicts): show set-aside changes where they belonged in the note | [bob-cli-13q.1.7](bob-cli-13q.1.7.md) | 2026-12-23 05:49:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13q.1.12][1] | Need the notes earlier phases left for the drill | 1 |
| read-by | [agent:bob-cli-13q.1.7][2] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13q.1.12.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13q.1.7/README.md

<!-- sase:referenced-by:end -->
