# Bead: bob-cli-xs.9 — The Prose row and lock badges on the Schema Card

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.9` · **Size:** medium
**Created:** 2026-12-13 18:15:11 EST · **Closed:** 2026-12-13 22:16:50 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

schema_prose_row: make every authored key of the `prose:` block editable from the album card editor, and badge the contract fields that are locked while bound.

## Notes

[2026-12-14T03:16:44Z · bob-cli-xs.9] PROPOSED FOLLOW-UP: `y` in the album Schema Card misses the YAML line in Live Preview — albumHeaderJumpYaml opens the note with mode "source" but not source: true, so Live Preview stays on and the cursor is pushed out of the hidden frontmatter to the first body line. Seen in real Obsidian on a field row and on the new Prose row; albumHeaderJumpYaml was not changed by this phase. docs/albums.md says y jumps in Source mode.

[2026-12-14T03:16:50Z · bob-cli-xs.9] Shipped in bob-plugins, bob-ledger-tools 1.187.24; deployed with `bob plugins sync` (no -F). No bob-cli change: its editor coverage table already maps album `prose` to `prose.set`.

What it does
- Prose row in the Schema Card: note, section field, count of hand-set headings, placed/active. Same row, read-only with a link, in the Schema cabinet.
- `b` (or All actions) binds; Enter or `b` on the row edits the note, the section field and the heading exceptions; Ctrl+D unbinds. Each edit is a `prose.set` dry run that lists the fields and choices bob would add before Enter saves.
- Locks on status, role, host, placement, order, the section field, and the contract choices, with a tooltip naming the note. `prose_contract_locked` shows a plain sentence plus an Unbind button. Other refusals keep bob's sentence.
- Docs: "Prose binding" in docs/albums.md, pointer from docs/prose-card.md.

Verified
- 21 new tests replay answers recorded from a bob built from master: bind, headings, rebind, unbind, held, locks. An op bob was never asked fails the test.
- Real Obsidian + that bob on a scratch vault, light and dark, 1000px and 375px: bind, hand-set headings, locked removal, unbind. Undo of a bind restored the original YAML bytes. The rebind to another note was checked in the recorded session, not in the app. The prose notes were never written.
- npm test: 12027 unit pass, 0 fail, 6 skipped; 48/48 perf. validate, docs:check and the real-bob writer self-test pass (the writer self-test does not cover prose.set).

Numbers (before -> after, Schema Card build in the test DOM)
- Without prose_albums_v1: identical DOM, unbound 132 nodes and bound 207.
- Unbound with it: 132 -> 136 nodes (only the `b` hint); median 1.70 -> 1.78 ms and 1.67 -> 1.70 ms over two runs.
- Bound: median 2.68 -> 2.98 ms (one run, before the last small layout change).
- Other epic budgets (list JSON, capture lanes, prose card, beat gesture, sync -d) are not touched by this phase and were not remeasured.

Known limits
- Released bob 0.9.0 advertises prose_albums_v1 but has no prose.set; the editor then says to update bob-cli.
- Right after a save the card ignores keys for about half a second while the report refreshes, as for every other Schema Card edit.

## Dependencies

- **Blocks:** [bob-cli-xs.13](bob-cli-xs.13.md) ✓ · ⧖ 2026-12-13
- **Depends on:** [bob-cli-xs.4](bob-cli-xs.4.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md) | [bob-cli-xs.9](bob-cli-xs.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7f879b3`](https://github.com/bobs-org/bob-plugins/commit/7f879b37267fcef95aeeb97a1f11ed8a58478170) | feat(ledger-tools): bind an album to a prose note from its editor | [bob-cli-xs.9](bob-cli-xs.9.md) | 2026-12-13 22:17:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.13][1] | Prior phase closing notes for finish | 1 |
| read-by | [agent:bob-cli-xs.9][2] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-xs.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][4] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.13/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
