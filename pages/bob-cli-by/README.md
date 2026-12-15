# Bead: bob-cli-by — Provide reliable precommit macOS verification for Linux-launched capture agents

[Bead Pages](../README.md) / bob-cli-by

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-bj.12.land` · **Size:** large
**Created:** 2026-10-24 20:40:17 EDT · **Closed:** 2026-10-27 11:00:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cz][1] | Root cause class: Linux-launched agents land Mac Swift they cannot compile; by tracks reliable precommit macOS verification |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cz/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-bj.1 PROPOSED FOLLOW-UP note 2; corroborating repair notes bob-cli-bj.12.2 and .12.3. Athena portable-check cannot compile BobMacCapture/AppKit targets. The original phase found no Apple lint toolchain on Athena and Mac SSH timed out; bj.12.2 again reported Mac offline. CI on 1001627 found five model compile errors, a2e230e exposed a sixth RelationLabelField capture error, and 569cb36 finally compiled and ran the Mac tests. Design a reliable precommit verification path for Linux-launched agents: a reachable dedicated/scratch macOS environment with pinned toolchain or equivalent remote CI compile gate. Respect the current rule against using Bryan personal checkout or installing the app. Define access, bounded waits, and recovery before provisioning anything. Later Athena lint and portable compilation did pass, so this is about macOS target coverage, not installing another Linux formatter. No duplicate was found across all task statuses, the past-week feature sweep, and active epics; this is not required for bj because its repaired targets have compiled on macOS CI.

---

\## Feature proposal

Make macOS app and XCTest target compilation reliably available before commits from Linux-launched capture agents, with a reviewed scratch-host or equivalent CI workflow.

The relation epic owns its code and tests, which now compile on CI; persistent host/toolchain provisioning and verification workflow design affect every Mac feature and require a separate infrastructure decision.

## Notes

[2026-10-27T15:00:50Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] Resolved by batch-17 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.1 (macos_gate=scratch_ci). bob-cli 79b2859d scripts/dev/macos-ci-check and bob-mac-capture b8ca374 Scripts/macos-ci-check (byte-identical, 40 offline tests at the time, wired into just check-scripts) snapshot the working tree through a temporary GIT_INDEX_FILE, push only to refs/heads/ci/precommit/<id>, wait for the exact-SHA run with bounded deadlines, print every macOS step, always delete the branch, and exit 0/1/2 (pass/fail/unrun). bob-mac-capture CI gained a ci/** push trigger. Live proofs: bob-cli run 40501382150 and bob-mac-capture run 40501379782, both exit 0, branches deleted, HEAD/index/worktree unchanged. Lander follow-through: fixed a settle race (completed run whose macOS job still read in_progress returned exit 2 on passing run 40516192731) in bob-cli b4a5850d / bob-mac-capture 3f70d49 (42 offline tests each); live rerun 40519931954 exit 0 with branch deleted and checkout unchanged. Master CI green on b4a5850d (40524734722) and 3f70d49 (40524220187). Agent-guidance wording is routed to memory task bob-cli-1x (+1 recorded).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-by: Provide reliable precommit macOS verification for Linux-launched capture agents [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][1] | Batch-17 lander: need target task description before closing it | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][2] | Batch-16 ranking: need scope, size, and ownership | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
