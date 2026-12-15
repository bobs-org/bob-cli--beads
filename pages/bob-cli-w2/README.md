# Bead: bob-cli-w2 — Hide #hide notes in ordinary, notebook, area, and project ref create snapshots

[Bead Pages](../README.md) / bob-cli-w2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-w1.land` · **Size:** large
**Created:** 2026-12-08 19:55:58 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-w1][1] | Epic that built the shared #hide predicate and record-body hiding this extends |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w1/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend #hide note hiding (epic bob-cli-w1, plan plan:202612/hide_tag_note_bullets.md) from record bodies to ordinary, notebook, area, and project `bob ref create` snapshots. Proposed by phase bob-cli-w1.4 (PROPOSED FOLLOW-UP note #2) and listed as follow-up 1 in the epic plan.

- Add an AST pass in `src/native/highlights_ref/note_snapshot/visibility.rs` over `Block::List` items using `ListItem.source` and the shared predicate `crate::native::markdown::hidden_notes::marker_line_hides` (currently `#[allow(dead_code)]`, kept for exactly this caller). Do not add another `#hide` matcher.
- Follow task anatomy (decisions:task-block-anatomy): checkbox items, `#task` lines, everything nested under a `#task` line, and any tagged note subtree holding a real task stay visible and uncounted, matching the record rule documented in docs/records.md "Hidden notes" and the vectors in tests/fixtures/hidden_notes/vectors.json.
- Make `-U/--show-hidden` restore those notes on these kinds (today `-U` is accepted on ordinary vault notes and changes nothing), and print the masthead/dry-run `N hidden notes (-U restores)` segment and `hidden_notes` marker extra the same way album/track/record editions do.
- Open notebook capture: exempt exact `#hide` from `notebook_marker_unsupported` on notebook note lines in `capture_language/notebook.rs` (the epic chose capture_scope = records, so notebooks still refuse until they hide).
- Update docs/records.md "Hidden notes" ("v1 covers record bodies only") and docs/highlights-create.md accordingly.


The epic's reviewer-approved scope was records only (v1); the plan's settled question Q10 deferred ordinary, notebook, area, and project snapshots to a follow-up, so this work was never part of bob-cli-w1.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w2: Hide #hide notes in ordinary, notebook, area, and project ref create snapshots [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w1.land][1] | Confirm links and status after timed-out update | 1 |
| read-by | [agent:research.6v.cdx][2] | Confirm coverage of hidden-note suppression on ordinary and task-bearing notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-w1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6v.cdx/README.md

<!-- sase:referenced-by:end -->
