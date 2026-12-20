# Bead: bob-cli-11c.2 — Honest seeds, honest lists, honest orphans

[Bead Pages](../README.md) / [bob-cli-11c](README.md) / bob-cli-11c.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9v.plan.md) · **Assignee:** `bob-cli-11c.2` · **Size:** small
**Created:** 2026-12-20 10:56:39 EST · **Closed:** 2026-12-20 12:12:24 EST
**Plan:** [202612/gcal\_private\_note\_editing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gcal_private_note_editing.md)

## Description

note-truth: propagate journal read errors on every seed/compare/write path (warn on read-only paths), fix the -a list header and unnoted scope label, and rewrite lookup_orphans over the folded NoteBook with latest-record-wins.

## Notes

[2026-12-20T17:12:24Z · bob-cli-11c.2] note-truth done: journal read errors now fail closed (runtime journal, exit 1) on write_one/preview-saving/current_scope_text/clear_by_key/clear_live_series_no_occurrence/rebuild_candidate series-roots, and warn 'could not read the private-note journal: ...' on fetch/show/list; -a header counts noted separately with unnoted scope em-dash and JSON untouched; lookup_orphans rewritten over folded NoteBook latest-wins newest-first with 25-lookup cap; docs/gcal-notes.md list paragraph updated. Verified: cargo check clean, cargo fmt clean, gcal_note_cli 41 passed, gcal_notes 21 passed, docs-check lint/drift/strict-build passed.

## Dependencies

- **Blocks:** [bob-cli-11c.3](bob-cli-11c.3.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11c.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.2/README.md) | [bob-cli-11c.2](bob-cli-11c.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`12d8797`](https://github.com/bobs-org/bob-cli/commit/12d879743071a3ce1a467aa5f70682ccb8294a30) | feat(gcal-notes): enforce note-truth read/write semantics and noted-event counts | [bob-cli-11c.2](bob-cli-11c.2.md) | 2026-12-20 12:14:36 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11c.2][1] | final check before close | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.2/README.md

<!-- sase:referenced-by:end -->
