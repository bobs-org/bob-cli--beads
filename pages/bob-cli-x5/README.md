# Bead: bob-cli-x5 — Bob Refs ⌘P picker: preselect the selected reference's home when no scope is active

[Bead Pages](../README.md) / bob-cli-x5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-x0.land` · **Size:** medium
**Created:** 2026-12-11 12:55:29 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-x0][1] | The ⌘P scope filter epic that built the picker this task extends |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-x0/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

In Bob Refs (bob-mac-capture), when ⌘P opens the scope picker with no active scope filter and an empty query, preselect the row for the selected reference's home instead of the pinned "All" row, so Return immediately scopes the list to "this ref's project". Which row to pick is a design choice: the direct parent row (parentRoute), or the nearest project entry in its parent_chain when the direct parent is a legacy collection such as sase_ref. A book_<id> parent has no row (A7), so a ref under one should fall back to its nearest ancestor row. When no ref is selected, or its home has no row, keep "All" preselected. This changes A4's "Unfiltered, empty query, Return closes unchanged" rule, so update the RefsScopeFilterPicker commit outcomes, the docs/refs.md ⌘P text, and the RefsScopeFilterTests/RefsScopeFilterPanelTests cases. The filtered case stays as it is: "All" preselected, and a bare Return clears the scope, per the task's R0. Code: Sources/RefsCore/RefsScopeFilterPicker.swift (init selection; selectedRouteKey is nil for All) and the card-open path in Sources/BobMacCapture/Refs/RefsPanelModel.swift. Gate: just portable-check, a scratch Mac typecheck, Scripts/macos-ci-check, and an exact-SHA CI watch. Plan plan:202612/refs_cmd_p_scope_filter.md P2 deferred this explicitly. Proposed by bob-cli-x0.3 note #2 and triaged by the bob-cli-x0 land agent.


The bob-cli-x0 plan settled the unfiltered empty-query Return at "close unchanged" (P2) and listed parent preselection under "Follow-ups (outside this epic)". It changes reviewed A4 behavior and needs its own choice between the direct parent and the nearest project.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x5: Bob Refs ⌘P picker: preselect the selected reference's home when no scope is active [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6m.cld][1] | Check the parallel epic the snapshots task names | 1 |
| read-by | [agent:research.6m.final][2] | Confirm whether x5 is the task's typo for the prose-albums epic | 1 |
| read-by | [agent:research.6m.gem][3] | Check overlap and coordination with bob-cli-x5 epic as noted in ^prose-note-snapshots | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.final/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6m.gem/README.md

<!-- sase:referenced-by:end -->
