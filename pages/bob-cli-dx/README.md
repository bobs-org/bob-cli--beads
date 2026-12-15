# Bead: bob-cli-dx — Ledger Tools lane-walk membership test returns five rows instead of three

[Bead Pages](../README.md) / bob-cli-dx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.15c--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.15c.md) · **Size:** large
**Created:** 2026-10-28 16:10:20 EDT · **Closed:** 2026-11-04 17:37:39 EST

## Description

\## CI failure

- **Node:** `scripts/test-ledger-tools-lane-walk.cjs` — `membership: pending/next/ready in, exclusions counted, today dropped`
- **SHA:** `3c84ee3a2cb6cfcbc5dd2ba4a41e71a99dde21e7`

Both `npm test` and a standalone `node --test scripts/test-ledger-tools-lane-walk.cjs` fail at line 173. The test expects 3 queue entries, but `laneWalkQueueFromTasks` returns 5. The failing test and Ledger Tools source were not changed in the bracket-repeat work. Determine whether the extra rows indicate a queue-filtering defect or stale fixture assumptions, fix the underlying cause, and restore the full test gate.

Confirmed on the same tree: both the full npm test gate and the standalone test rerun fail at the same assertion with expected 3 and actual 5; it did not pass on rerun.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-lane-walk.cjs::membership: pending/next/ready in, exclusions counted, today dropped`

Confirmed on the same tree: both the full npm test gate and the standalone test rerun fail at the same assertion with expected 3 and actual 5; it did not pass on rerun.

## Notes

[2026-11-04T22:37:39Z · bob-cli-h8.1--2] Verified the lane-walk membership test in all four full npm test runs; it passed each time. Two runs had one unrelated, separately tracked wikilink-index timing failure.

## +1 Evidence

> **+1** by `15g--code` · 2026-10-28 17:47:14 EDT
> **Observed since:** 2026-10-28 17:37:45 EDT
>
> Independent reproduction from the relation-cancel implementation checkout: npm test failed at this node with expected 3 and actual 5, and rerunning node --test --test-name-pattern='membership: pending/next/ready in, exclusions counted, today dropped' scripts/test-ledger-tools-lane-walk.cjs reproduced the same 5 !== 3 assertion unchanged.
>
> **References:** file:explicit:7a43cc030e2d9cce6bc51236

## References

- file:explicit:7a43cc030e2d9cce6bc51236

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dx: Ledger Tools lane-walk membership test returns five rows instead of three [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:15c--code][1] | Verify the corrected CI failure task scope before making it ready | 2 |
| read-by | [agent:bob-cli-h8.1--2][2] | Verify the scoped plugin-test fix and current state before closing under bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.15c.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md

<!-- sase:referenced-by:end -->
