# Bead: bob-cli-136 — Mac Capture: prove that p then a fast Return picks apollo in the MACHINE menu

[Bead Pages](../README.md) / bob-cli-136

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) · **Size:** small
**Created:** 2026-12-22 11:46:07 EST

## Description

Found in the live drills of `bob-cli-122.11` (notes 6 and 8); triaged by the bob-cli-122
land agent.

Bryan typed two drill tasks in Mac Capture on 2026-12-22. Drill A (`%o:a`, `p`, Return)
was saved with `sase @athena`. Drill B (`%o:a`, Return, Return) was saved with
`sase @apollo` (vault commit 00ad4cf1f). That is exactly the reverse of the written
steps. Bryan said both menus behaved as described.

Swapped keys are the likely cause, and no fault was found:

- `bob capture-complete` puts athena first as the default, and `p` leaves only apollo.
- Accepting a stale athena row after `p` would leave the `p` in the draft as recipe text,
  and neither saved fence has any.
- No timing problem explains Drill B, where the untouched default became apollo.

What is missing is proof. `SaseMachineHostedTests` covers Return before the menu arrives,
but not `p` and then Return before Bob answers the `p`.

---

\## Feature proposal

Add hosted tests that type p and then Return before Bob answers the p, and Return on the untouched menu, and check the saved machine. Have Bryan retype one task ending %o:a, then p, and confirm the preview says apollo.

No defect was reproduced in bob or Mac Capture, so this is added proof, not unfinished bob-cli-122 work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-136: Mac Capture: prove that p then a fast Return picks apollo in the MACHINE menu [open]"]
```
