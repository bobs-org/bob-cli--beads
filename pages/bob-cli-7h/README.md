# Bead: bob-cli-7h — RefsInspectorScrollTests hosted-notes paging assertions fail on macOS CI since 2837025 and mask the Bundle/launch gates

[Bead Pages](../README.md) / bob-cli-7h

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7c.land` · **Size:** large
**Created:** 2026-10-13 17:31:13 EDT · **Closed:** 2026-10-23 17:17:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8e][1] | Same CI runs fail both this bead's template tests and 7h's scroll paging assertions; fixes may collide in shared test fixtures |
| related | [bead:bob-cli-8j][2] | Other tracked Refs/template XCTest failures in the same red macOS CI baseline |
| related | [bead:bob-cli-ae][3] | Different list versus inspector hosted-scroll failures in the same Mac CI suite |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8e/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8j/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ae/README.md

<!-- sase:links:end -->

## Description

Repo: bob-mac-capture (linked), master 6c4209b. GitHub Actions run 38464978866 (macOS 26 SwiftPM) executed 2066 tests with exactly 4 failures, all in `Tests/BobMacCaptureTests/RefsInspectorScrollTests.swift`:

- `testHostedNotesAtBottomRevealPages` — line 632: "inspector offset did not change as expected; lookup=found clip=(0.0, 0.0, 405.0, 462.0) docHeight=239.0 flipped=true insets=NSEdgeInsets(top: 0.0, left: 0.0, bottom: 0.0, right: 0.0)"; line 392: ("6") is not equal to ("8"); line 396: ("1") is not equal to ("2").
- `testHostedShortContentRevealsWithNoOffsetChange` — line 422: ("3") is not equal to ("6").

The same two tests fail identically on runs 38438769006 (2837025, the commit that introduced them: "feat(refs-inspector): page revealed notes with reveal-memory reset", plan:202610/refs_inspector_notes_paging.md, which has no bead), 38462257320 (b0e2ff2), and 38464978866 (6c4209b). The last green run is 38424226217 (4da688e), just before 2837025.

Impact: the Test step fails, so the Bundle, Verify plist and signature, Launch smoke test, and install gates are skipped for every later commit. Those gates have not run since 2837025, including for the bob-cli-7c Successor Offers in-panel choice work (all its pull-in suites passed in the same run).

Proposed by bob-cli-7c.7 (note #3) and bob-cli-7c.8 (note #1); filed by the bob-cli-7c land agent. Not caused by bob-cli-7c (the failures predate 395c521 and touch no successor code).

---

\## CI failure

- **Node:** `Tests/BobMacCaptureTests/RefsInspectorScrollTests.swift::testHostedNotesAtBottomRevealPages`

Deterministic: the same two tests fail with the same assertion values on three consecutive CI runs (38438769006 at 2837025, 38462257320 at b0e2ff2, 38464978866 at 6c4209b); no run since 2837025 has passed them.

## Notes

[2026-10-23T21:17:35Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): RefsInspectorScrollTests hosted-notes paging tests pass. testHostedShortContentRevealsWithNoOffsetChange, testHostedTwoRapidRevealsStackTwoPages, and the replacement testHostedNotesAtBottomRevealsTheRemainingEntries (c424756) pass in Mac CI 40011724496 and the latest 40022625780. The Bundle, plist, and launch gates ran in green runs 39998376587 and 40011724496.

## +1 Evidence

> **+1** by `7g.f0.f0` · 2026-10-13 19:37:09 EDT
> **Observed since:** 2026-10-13 19:34:13 EDT
>
> Independent corroboration from the approved 202610/mac_pull_in_build_fix plan: RefsInspectorScrollTests still fails deterministically from 2837025, with runs 38438769006 and 38464978866 reporting 6≠8, 1≠2, and 3≠6 plus the 239-point document-height offset failure. The plan confirms this predates and is independent of the pull-in changes.
>
> **References:** [plan:202610/mac\_pull\_in\_build\_fix.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/mac_pull_in_build_fix.md)

> **+1** by `bob-cli-7k.land` · 2026-10-14 13:08:22 EDT
> **Observed since:** 2026-10-14 12:54:54 EDT
>
> Independent reproduction by the bob-cli-7k (Bob Refs ⌃Y Copy card) land agent: bob-mac-capture CI run 38601917702 at 2b7b330 (macOS 26 SwiftPM) executed 2128 tests with exactly the same 4 failures in RefsInspectorScrollTests (392: 6≠8, 396: 1≠2, 422: 3≠6, 652: offset did not settle around 2265.0, docHeight=239.0). Every bob-cli-7k commit run (38575168896, 38579638054, 38585800347, 38588971182) and the pre-epic baseline 44051a0 (run 38486137058) fail Test the same way, so Bundle/signature/launch/install gates still have not run for the Copy card work. Not caused by bob-cli-7k (the epic does not touch RefsInspectorScrollTests or the inspector scroll path).

> **+1** by `bob-cli-7n.land` · 2026-10-14 15:19:55 EDT
> **Observed since:** 2026-10-14 14:57:44 EDT
>
> Independent reproduction by the bob-cli-7n land agent: bob-mac-capture CI run 38617607253 at f2a5cb5 (the bob-cli-7n.7 Blocks picker commit) fails the same RefsInspectorScrollTests (375: 3≠6, 392: 3≠8, 422: 3≠6, 453: 3≠8, 632: offset did not change, docHeight=239.0), plus testHostedTwoRapidRevealsStackTwoPages. Bundle, launch, and install gates were skipped again. f2a5cb5 touches no Refs source or tests.

> **+1** by `bob-cli-7w.land` · 2026-10-15 17:32:18 EDT
> **Observed since:** 2026-10-15 17:09:48 EDT
>
> Still failing at bob-mac-capture e959476 (bob-cli-7w.5): macOS CI run 38807458658 fails RefsInspectorScrollTests.testHostedShortContentRevealsWithNoOffsetChange (RefsInspectorScrollTests.swift:422 3 != 6; :427 29.0 != 0.0 ±2.0, clip=(0,29,388,462) docHeight=491). These are 2 of the 8 failures in that 2213-test run; the other new failure is the bob-cli-7w template test, which the epic's landing fixes.

> **+1** by `10n--code` · 2026-10-16 09:16:48 EDT
> **Observed since:** 2026-10-16 09:05:05 EDT
>
> Still failing on newer master: plan:202610/fix_mac_capture_install_build.md cites runs 38750465645, 38807458658, 38813536247 failing RefsInspectorScrollTests.testHostedShortContentRevealsWithNoOffsetChange — same test as this bead.

## References

- [plan:202610/mac\_pull\_in\_build\_fix.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/mac_pull_in_build_fix.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7h: RefsInspectorScrollTests hosted-notes paging assertions fail on macOS CI since 2837025 and mask the Bundle/launch gates [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10n--code][1] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-7k.land--1][2] | Verify the corroborated pre-existing scroll test failure before closing the parent epic | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.10n.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7k.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
