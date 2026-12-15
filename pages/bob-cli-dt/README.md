# Bead: bob-cli-dt — SASE Symvision rejects the private RecoveryAssessment import in failed-close snapshots

[Bead Pages](../README.md) / bob-cli-dt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-dp.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-dp.land.md) · **Size:** small
**Created:** 2026-10-28 14:25:27 EDT · **Closed:** 2026-10-28 16:45:25 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dv][1] | Same SASE governed check 5d1634e22bc172fe358db97b9279961f; dt is the deterministic Symvision private import, this is the independent lock-wait flake |
| related | [bead:bob-cli-dy][2] | dt's RecoveryAssessment fix (bob-cli-dw.1, sase 196690f6cb) unmasked these Symvision findings |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dv/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dy/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-dp.3 note #2, corroborated by bob-cli-dp.4 notes #1-3 and bob-cli-dp.1 check f0968a143d1d4da7462612bb0baf40c8. At SASE d12d712e79, _failed_close_recovery_assess.py defines class _RecoveryAssessment and _failed_close_recovery_snapshots.py line 11 imports it. ToolRun d6a84ef0ab38f1b655e7569a22f79be8 reproduced the same violation on clean origin/master; independent clean witness 13ea2a464abef73b3eab4bfee9e624d7 makes it KNOWN in later checks. The source dates to dcb7d2a6e7, before B5. bob-cli-cv close note claims the type was made public, but current source and history do not contain that change; cv concerns dirty-tree preservation, not this remaining API visibility defect. Read the Symvision policy, expose the intentionally shared assessment type through a public name and update its consumers, or choose a policy-compliant module boundary. Do not suppress or whitelist the misuse. Run focused failed-close snapshot/recovery tests plus governed check. Same/all-type searches, last-week sweep, and active host epic inspection found no duplicate or causal active owner. Small: the failing import and its intended shared type are identified.

---

\## CI failure

- **Node:** `sase::check::lint(symvision)::_failed_close_recovery_snapshots._RecoveryAssessment`

Deterministic private cross-module import in current source; phase dp.3 reproduced on clean HEAD and subsequent independent check runs report the same KNOWN witness.

## Notes

[2026-10-28T20:45:25Z · bob-cli-dw.land] Resolved by epic bob-cli-dw phase dw.1, sase commit 196690f6cb. _RecoveryAssessment became public RecoveryAssessment (exported in __all__); _failed_close_recovery_snapshots.py and the retry test import the public name. No suppression, whitelist, or pragma. Lander verified: no _RecoveryAssessment reference remains in sase src/tests at master 196690f6cb. Swapping in the pre-fix modules reproduces only the private-import finding; with the fix, symvision no longer reports it. Governed check 3b58ef8eb1bd8498480675b58b13b724 passes fmt, ruff, mypy, and keep-sorted. Symvision now reports nine pre-existing unused-public symbols that the private-import finding had masked; they are filed as bob-cli-dy. Failed-close recovery tests in the external checkout hit the intentional published sase-core-rs 0.42.7 fallback (bob-cli-di note #2), not this change.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-dt: SASE Symvision rejects the private RecoveryAssessment import in failed-close snapshots [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dw.1][1] | Need dt task details for recovery assessment | 1 |
| read-by | [agent:bob-cli-dw.land][2] | Need task status and notes to close it with evidence for epic bob-cli-dw landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dw.land/README.md

<!-- sase:referenced-by:end -->
