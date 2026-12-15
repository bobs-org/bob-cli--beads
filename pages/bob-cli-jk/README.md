# Bead: bob-cli-jk — Mac CaptureAliasTipPanelTests.testSecondEligibleSigilInASessionShowsNoTip times out waiting for the first tip on some CI runs

[Bead Pages](../README.md) / bob-cli-jk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-jf.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jf.1.land/README.md) · **Size:** large
**Created:** 2026-11-10 08:08:02 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-j9][1] | Closed epic that introduced Capture alias typing tips and CaptureAliasTipPanelTests |
| related | [bead:bob-cli-jb][2] | Same Mac capture XCTest timing-under-CI-load class (relation equals alias); seen in the same red restore run 42813392077, different test |
| related | [bead:bob-cli-jf][3] | Observed during the bob-mac-capture history restore verification (phase bob-cli-jf.1.1) |
| related | [bead:bob-cli-jx][4] | Same CaptureAliasTipPanelTests suite; jk tracks the testSecondEligibleSigilInASessionShowsNoTip timing flake, which may share the tip wait root cause |
| related | [bead:bob-cli-xv][5] | Sibling hosted capture-panel picker test that times out on some macOS CI runs. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j9/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jb/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jf/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jx/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xv/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureAliasTipPanelTests.swift::testSecondEligibleSigilInASessionShowsNoTip`
- **Repro:** `scripts/dev/macos-ci-check (bob-mac-capture exact-SHA macOS CI, swift test)`

Proposed by bob-cli-jf.1.1 (note #6, agent bob-cli-jf.1.1--3) while verifying the bob-mac-capture history restore; triaged by the bob-cli-jf.1 lander.

- FAIL: exact-SHA macOS CI run 42813392077 at restored master af604c6d9e05ec6440bfce5fa15ced97e388035c (https://github.com/bobs-org/bob-mac-capture/actions/runs/42813392077). The test timed out waiting for its first tip (9.595s), then the didShowTip/tipsShown assertions failed as a cascade.
- PASS: run 42816665790 at direct child 28aa5b32a62011266459e13723236e4caeda2478 (https://github.com/bobs-org/bob-mac-capture/actions/runs/42816665790) passed in 0.679s. That child only changed CaptureEditorHighlightTests.swift, so the production code and this test file were identical between the two runs.
- CaptureAliasTipPanelTests.swift and the alias sources match pre-incident GOOD 29147289 exactly, so the restore did not cause this.
- Fail rate: 1 of 2 observed CI runs. It has not been reproduced serially or locally (it is macOS-only, so GitHub Actions is the only gate). The precise cause is unproven. The pattern (waiting on the first tip under CI load) matches other Mac UI timing flakes such as bob-cli-hv, bob-cli-hu, and bob-cli-jb, but it is a different test and wait.
- Evidence artifacts: file:explicit:9c06ef579a77645b1ef8134e (original failure log) and file:explicit:56505b5871a0c00d9ec89aa2 (green run and source comparison).

## References

- file:explicit:9c06ef579a77645b1ef8134e
- file:explicit:56505b5871a0c00d9ec89aa2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jk: Mac CaptureAliasTipPanelTests.testSecondEligibleSigilInASessionShowsNoTip times out waiting for the first tip on some CI runs [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-jf.1.land][1] | Confirm links and status after a timed-out link command | 1 |
| read-by | [agent:bob-cli-ji.7.1.4--6][2] | See if the alias-tip CI flake bead already tracks the three CaptureAliasTipPanelTests timeouts | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--1][3] | Compare the failed check diagnostics with previously recorded CI failures | 1 |
| read-by | [agent:bob-cli-ji.7.1.land--5][3] | Review recorded known verification failure scope for approved closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-jf.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ji.7.1.land.md

<!-- sase:referenced-by:end -->
