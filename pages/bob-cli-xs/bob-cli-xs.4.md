# Bead: bob-cli-xs.4 — The \`prose.set\` album op, scaffolding and contract locks

[Bead Pages](../README.md) / [bob-cli-xs](README.md) / bob-cli-xs.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6k.plan.md) · **Assignee:** `bob-cli-xs.4` · **Size:** medium
**Created:** 2026-12-13 18:15:10 EST · **Closed:** 2026-12-13 20:44:58 EST
**Plan:** [202612/prose\_albums.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_albums.md)

## Description

prose_schema_op: bind, rebind and unbind through `bob albums update`, scaffold missing contract fields in the same preview, lock them while bound, and return exact inverses.

## Notes

[2026-12-14T01:44:28Z · bob-cli-xs.4] PROPOSED FOLLOW-UP: undoing a schema edit on an album field written as inline YAML is refused. On a field like `section: {values: {one: One, two: Two}}`, `choice.set` applies (the write turns the mapping into a block) but its own `inverse_ops` refuse with `schema_restore_invalid` ("restore bytes do not match the requested prior span record.fields.section.values.two"). Reproduced on the installed bob 0.8.0, so it predates this epic. `prose.set` is not affected: it restores the inline bytes exactly. Fixing the other ops means giving their inverses the same whole-container restore that `prose.set` uses (`reshaped_containers` in update/spans.rs). No live album writes fields inline today as far as I saw, so this is low priority.

[2026-12-14T01:44:33Z · bob-cli-xs.4] HAND-OFF for bob-cli-xs.9 (Schema Card row) and bob-cli-xs.12 (migration). WIRE: {"op":"prose.set","note":"[[post]]"|null,"section_field"?,"sections"?:{choice:"preamble"|heading words}}. `note` is required. An omitted section_field or sections keeps its current value; null goes back to the default; neither is allowed with note null. Changing only section_field drops the exceptions. Sending the same note again fills gaps. PREVIEW: per_op[].scaffolded is [{field, choice|null, label}] in the order added, and only prose.set entries have it. UNDO: replay inverse_ops as returned; `restore_absent` in them is undo-only and keeps anything in use by then. LOCKS: field.remove and choice.remove refuse `prose_contract_locked` (key_path names the entry, the message names the note) only while albums[].prose.state is `ready`; a held block locks nothing. A beat field name used for another kind refuses `prose_contract_conflict`. Bind errors reuse the finding codes, for example album_prose_note_not_prose and album_prose_note_duplicate. MIGRATION: on a copy of the live pilot, binding with sections {"intro":"preamble"} adds exactly status.to_write, role, host, placement and order (28 lines, one file). The next `bob albums sync -d` then plans 5 notes (3 new track pages: status/to_write, role/anchor, role/fold, plus 2 updates). index_facets still has no op, so `role` goes there by YAML edit. The bind does not reword the existing `status.placed` and other descriptions; use choice.set for those. Until the records move off status anchor/fold, `albums check` reports 72 warnings.

[2026-12-14T01:44:58Z · bob-cli-xs.4] `prose.set` binds, rebinds and unbinds an album through `bob albums update`. It adds missing beat fields and choices in the same write, locks them while bound, and returns exact inverses.

CHECKS: `just check` exit 0. `just docs-gen` run; `just docs-check` exit 0, rerun after the last docs wording change. New tests cover a bare album, an album with its own status, a copy of the pilot schema, rebind, unbind, a held block, undo to original bytes, redo, undo with entries in use, each lock, every refusal, protocol parsing, and a CLI test that previews, commits and undoes in a git vault.

LIVE VAULT (read-only, installed bob 0.8.0 against this build): `albums check`, `albums sync -d` and `records check` are byte-identical, and so are the `albums update -d` previews for eat, movies and sase_blog_zettel. `albums list -f json` went from 69,153 to 69,189 bytes. The only difference is the two capability names that earlier phases added.

PILOT COPY (scratch vault): the bind added status.to_write, role, host, placement and order, 28 lines in one file. Undo restored both the file and the list JSON exactly, and the post was never written. Bind preview takes about 1.7 s on a debug build; release was not timed.

OVER BUDGET: once bound, the list JSON is 147,689 bytes, 78 KB more than unbound, against a 40 KB budget. This phase does not change that report. The figure is inflated because the copy was not migrated, so 71 beats each carry a warning. The bob-cli-xs.1 notes already track the overage with an estimate of about 45 KB after migration; remeasure in migrate_pilot.

No memory notes were edited. One pre-existing defect is recorded as a PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-xs.1](bob-cli-xs.1.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.12](bob-cli-xs.12.md) ✓ · ⧖ 2026-12-13
- **Blocks:** [bob-cli-xs.9](bob-cli-xs.9.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xs.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.4/README.md) | [bob-cli-xs.4](bob-cli-xs.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f36036e`](https://github.com/bobs-org/bob-cli/commit/f36036e4e226ca9882b4b8f55eb06af7c01cf2f7) | feat(albums): bind a prose album with prose.set | [bob-cli-xs.4](bob-cli-xs.4.md) | 2026-12-13 20:45:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xs.4][1] | Need the phase scope and design file | 4 |
| read-by | [agent:bob-cli-xs.9][2] | Prerequisite/sibling phase progress for schema_prose_row | 1 |
| read-by | [agent:bob-cli-xs.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:ir--code][4] | Check child notes for the same bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xs.9/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
