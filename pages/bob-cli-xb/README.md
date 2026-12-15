# Bead: bob-cli-xb — Cancel prune turns '- \[\[a\]\], \[\[b\]\]' into '-, \[\[b\]\]' and breaks the list item

[Bead Pages](../README.md) / bob-cli-xb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-xa][1] | Same file (task_cancel/prune.rs) and shared vectors; fix together or one after the other |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xa/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-x9.2 (PROPOSED FOLLOW-UP note #2, found by reading the code), reproduced and triaged by the bob-cli-x9 land agent.

**Root cause.** `remove_token_and_normalize_gap` (`src/native/task_cancel/prune.rs`) trims the whitespace before the removed link even when that space belongs to the list marker. When no space follows the link, nothing puts it back, so `- [[a]], [[b]]` becomes `-, [[b]]`.

**Fix.** Never trim into the list marker's own space. `link_removal` in `src/native/task_status_hooks/structure.rs` (reconcile's version) drops only the gap after the link and does not have this defect; reuse its rule. Add a vector to `tests/fixtures/task_cancel/vectors.json` and check whether the bob-plugins mirror of those vectors has the same bug.

---

\## Bug

- **Location:** `src/native/task_cancel/prune.rs remove_token_and_normalize_gap
`

At e697024a, in a scratch vault with `relations.cancel_labels: [duplicate of]` and the day line `  - [[tasks#^alpha]], [[tasks#^beta]]` under an open Pomodoro, run `bob task relate -o -l "duplicate of" -t tasks:gamma tasks:alpha`. The line becomes `  -, [[tasks#^beta]]`.


The line stops being a list item, so the surviving live link no longer counts toward Next or In Progress, and the note renders as a stray paragraph.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xb: Cancel prune turns '- [[a]], [[b]]' into '-, [[b]]' and breaks the list item [ready]"]
```
