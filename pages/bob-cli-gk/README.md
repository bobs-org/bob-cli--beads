# Bead: bob-cli-gk — capture-parse never reports multi\_note\_marker refusals that bob capture makes

[Bead Pages](../README.md) / bob-cli-gk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.17i](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.17i.md) · **Size:** small
**Created:** 2026-11-03 12:40:26 EST · **Closed:** 2026-12-01 12:58:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-so][1] | Same %c surface-disagreement family: capture-parse stays silent on refusals while the planner refuses or (here) silently drops; the line-owned %c work fixes both |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-so/README.md

<!-- sase:links:end -->

## Description

`bob capture-parse` (the editor resolver Bob Mac Capture reads) never reports the
`multi_note_marker` refusal that `bob capture` makes for a note-less `@route+id`
item with first-level bullets plus an item-wide `s:<N>`, `$<N>`, or `%c`. The
editor shows a clean draft (`needs: []`, `diagnostics: []`), and the error only
appears when the dry-run preview or the commit runs. That breaks the "one
resolver serves the menu, capture-parse, the dry-run preview, and the commit"
claim in decisions:capture-bullets-mirror-the-task-block.

Execution refuses in `resolve_sub_bullet_kind` (src/native/capture_language/item.rs)
and `plan_multi_note_sub_bullet_item` (src/native/capture/plan.rs). On master,
`grep multi_note src/native/capture_language/editor_*.rs` finds no hits, so the
editor never emits this code.

Found while planning `%c` support for note-less `@route+id` (clipboard notes
under an existing task). That plan changes the related `type_marker_needs_task`
editor predicate, but this gap is a separate fix.

---

\## Bug

- **Location:** `src/native/capture_language/editor_parse.rs (missing multi_note_marker diagnostic; execution side in capture_language/item.rs resolve_sub_bullet_kind)`

\```bash
bob capture-parse -f json $'@cash+goog-exit s:2\n- a'   # needs: [], diagnostics: []
bob capture --dry-run -f json $'@cash+goog-exit s:2\n- a'
\# {"code":"multi_note_marker","error":"... `s:2` decorates a single note: ..."}
bob capture-parse -f json $'@cash+goog-exit %c\n- a'    # needs: [], diagnostics: []
bob capture --dry-run --no-clip -f json $'@cash+goog-exit %c\n- a'
\# {"code":"multi_note_marker","error":"... `%c` decorates a single note: ..."}
\```
Run against any vault with a `cash.md` task `^goog-exit`. Reproduced on athena
with the installed bob, and confirmed in master source (no editor emitter).


Bob Mac Capture's editor shows no error for an invalid multi-note draft; Bryan sees the refusal only in the preview or after pressing Capture.

## Notes

[2026-12-01T17:58:10Z · bob-cli-sr.1] capture-parse now reports multi_note_marker for %c, %s2, %p2 on note-less @route+id with bullets, matching the dry-run/commit. Proved by clip_surfaces::refused::gk_multi_note_markers_report_in_capture_parse plus screenshot/multi-note four-surfaces rows.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gk: capture-parse never reports multi_note_marker refusals that bob capture makes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.1][1] | Need gk scope for clip-agree close | 1 |
| read-by | [agent:research.3b.cdx][2] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.72.cld][3] | Related open bug: capture-parse misses multi_note_marker refusal that the %c screenshot shows | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.72.cld/README.md

<!-- sase:referenced-by:end -->
