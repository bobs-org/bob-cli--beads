# Bead: bob-cli-yk — Cycler Done on a line with an unclosed \[cancelled:: drops the new completion date and authored text

[Bead Pages](../README.md) / bob-cli-yk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:05:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yl][1] | Same JS close-field twin (taskCloseSet) and fixture; the two fixes should update the twin copies and vectors together |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yl/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.3 (PROPOSED FOLLOW-UP note #1), triaged by the bob-cli-y6 land agent. Pre-existing; not caused by bob-cli-y6.

---

\## Bug

- **Location:** `bob-plugins plugins/task-status-cycler/src/022-task-close-fields-twin.js taskCloseSet (Done re-append), copied to nav 016`

In bob-plugins at master 1b03da71 (task-status-cycler `src/022-task-close-fields-twin.js`, byte-copied to nav `016`):

    node -e 'const {helpers:c}=require("./scripts/task-status-cycler-harness.cjs");
      console.log(JSON.stringify(c.taskCloseSet("- [ ] #task Unclosed [cancelled:: oops","x","2026-12-15",null)))'
    → "- [ ] #task Unclosed"

The new `[completion:: 2026-12-15]` and the authored text `oops` are both gone. Root cause: the Done re-append adds `[completion:: d]` first and then strips `[cancelled::…]` with `/[ \t]*\[cancelled::\s*[^\]\n]*\]/`, which on an unclosed `[cancelled::` runs through to the new field's `]`. It predates bob-cli-y6 (old `removeCancelledField(addOrReplaceCompletionField(...))`); y6.3 pinned the current bytes in `plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json`.

Fix: strip `[cancelled::]` before appending `[completion::]` (or anchor the strip so it cannot cross a `[`), then update the twin copies and the fixture together.


A Done close on a malformed line silently loses its completion date and user-authored text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yk: Cycler Done on a line with an unclosed [cancelled:: drops the new completion date and authored text [ready]"]
```
