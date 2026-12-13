# Bead: bob-cli-x9.4 — A lone notebook route asks for its note instead of erroring

[Bead Pages](../README.md) / [bob-cli-x9](README.md) / bob-cli-x9.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6i.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6i.plan.md) · **Assignee:** `bob-cli-x9.4` · **Size:** medium
**Created:** 2026-12-12 10:11:58 EST · **Closed:** 2026-12-12 13:25:32 EST
**Plan:** [202612/ten\_bug\_beads.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ten_bug_beads.md)

## Description

notebook-header-need: make `capture-parse` report a pending note for a lone `@notebook` header and drop the workaround (bob-cli-ws).

## Notes

[2026-12-12T18:24:53Z · bob-cli-x9.4] PROPOSED FOLLOW-UP: capture-parse calls an orphaned line under a notebook header clean, or names the wrong error — for "@python" / "  - child" / "- a" the editor parse returns two notebook_note items and no diagnostic, while bob capture refuses with orphaned_nested_bullet; without the "- a" line it reports notebook_holds_no_tasks instead of orphaned_nested_bullet. Strict claim_list_notebook skips ownerless items (src/native/capture_language/notebook.rs); editor_view_for_item does not. Present before this phase.

[2026-12-12T18:25:00Z · bob-cli-x9.4] PROPOSED FOLLOW-UP: a route scope typed on a header above existing bullets opens no menu — capture-complete on "@2py" / "- a note" (also "@7de" / "- a note") with the caret after the scope returns no candidates and no route_scope, for every scope kind, because the header lies outside each list item range. Same on base 9a68035d.

[2026-12-12T18:25:05Z · bob-cli-x9.4] PROPOSED FOLLOW-UP: Mac Shift-Return does not start the first bullet under a lone notebook header — CaptureListHeaderNewline.startsFirstBullet (bob-mac-capture Sources/CaptureCore/CaptureList.swift) accepts the list_item need and note_pull mode but not the notebook_note need, so @python gets a bare newline where @dev gets "\n- ". Now possible because Bob reports the need.

[2026-12-12T18:25:32Z · bob-cli-x9.4] A lone @notebook header now parses as notebook_note with needs ["notebook_note"], the notebook route span, unchanged list metadata, and no diagnostic (also with a trailing newline or an empty "- " bullet). The awaits_first_notebook_note workaround is gone and the route_scope tests pass without it. bob capture still refuses the header and writes nothing. Compared against a base 9a68035d build over 27 drafts: only the lone-header drafts changed. Mac Swift did need a change: the red text came from the panel dry run, so notebook_note is now a calm need that skips it. Verified: just check, docs-check in both repos, portable-check, scratch type-check on the Mac, and Scripts/macos-ci-check on the exact Mac tree (run 49006406328). A monitor watches the post-push Mac run. bob-cli-ws is closed. Three PROPOSED FOLLOW-UP notes are recorded.

[2026-12-12T19:01:57Z · bob-cli-x9.4--1] Post-push macOS CI passed on the landed bob-mac-capture commit f1ccc01ae7d5a2906ed287dea40cd5ed3f8a4b15 (run 49010001337).

## Dependencies

- **Depends on:** [bob-cli-x9.3](bob-cli-x9.3.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [bob-cli-x9.5](bob-cli-x9.5.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-x9.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.4.md) | [bob-cli-x9.4](bob-cli-x9.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a3a3be0`](https://github.com/bobs-org/bob-cli/commit/a3a3be0911f282e64a5516cc58451cb1e6e9a296) | fix(capture): ask for the note on a lone notebook header | [bob-cli-x9.4](bob-cli-x9.4.md) | 2026-12-12 13:26:25 EST |
| bob-mac-capture | [`bob-mac-capture@f1ccc01`](https://github.com/bobs-org/bob-mac-capture/commit/f1ccc01ae7d5a2906ed287dea40cd5ed3f8a4b15) | fix(capture): keep the panel calm while a notebook waits for its note | [bob-cli-x9.4](bob-cli-x9.4.md) | 2026-12-12 13:27:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x9.5][1] | See how the previous phase recorded follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md

<!-- sase:referenced-by:end -->
