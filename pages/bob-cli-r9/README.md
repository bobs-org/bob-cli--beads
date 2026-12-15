# Bead: bob-cli-r9 — task\_type completion offers #\<type\> on a body-less project-note item (@route^id@ #f) that capture refuses

[Bead Pages](../README.md) / bob-cli-r9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hh](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hh.md) · **Size:** small
**Created:** 2026-11-27 15:00:25 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/tree_note_link_walks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/tree_note_link_walks.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/capture_complete/task_types.rs::subject_refusal`

Reproduced with installed bob 0.6.0 against the live vault config (FIX configured):

\```sh
bob capture-complete --all-tasks --cursor 13 --format json -- '@dev^foo@ #f'
\# task_type, subject new, FIX row: replacement "#fix ", refused: null
bob capture --dry-run --format json -- '@dev^foo@ #fix Fix it'
\# {"code":"type_marker_not_applicable","error":"... this capture creates a project note; set `task_type:` in the new note","ok":false}
\```

Root cause: `subject_refusal` (src/native/capture_complete/task_types.rs) probes the draft with `#bob-type` and refuses only when `parse_for_editor` reports `type_marker_not_applicable` for the item. For a body-less project-note item (`@dev^foo@ #bob-type`) the editor parse reports only `type_marker_needs_task`; it reports `type_marker_not_applicable` once a body exists (`bob capture-parse -- '@dev^foo@ #fix Fix '` → mode project_note with type_marker_not_applicable). So completion's refusal depends on whether a title has been typed yet, while capture always refuses.

Fix direction: make the editor parse report `type_marker_not_applicable` for a type marker on a project-note (and other non-task) item regardless of body, or make `subject_refusal` probe with a placeholder body; add a `complete_task_types.rs` test that `@route^id@ #f` rows carry `refused: "type_marker_not_applicable"`.


Bob Mac Capture's Task type menu shows FIX/BUILD/... as acceptable on a new project-note draft; accepting and capturing then fails with type_marker_not_applicable, so the menu disagrees with capture until a title is typed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-r9: task_type completion offers #&lt;type&gt; on a body-less project-note item (@route^id@ #f) that capture refuses [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-r8.land][1] | Review new and highest-priority remaining task scopes for the next burn-down | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md

<!-- sase:referenced-by:end -->
