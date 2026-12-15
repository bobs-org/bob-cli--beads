# Bead: bob-cli-cz — bob-mac-capture master Build fails since 906a7df: RefsCopyEntry not in scope in BobPanelCoordinator and a public HUD show() takes an internal style

[Bead Pages](../README.md) / bob-cli-cz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md) · **Size:** small
**Created:** 2026-10-27 02:46:23 EDT · **Closed:** 2026-10-27 06:15:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-az][1] | The break hides macOS CI results for az's Mac commit 9db33a6 (rename hint removal, retryable rename feedback test) |
| related | [bead:bob-cli-by][2] | Root cause class: Linux-launched agents land Mac Swift they cannot compile; by tracks reliable precommit macOS verification |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-az/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-by/README.md

<!-- sase:links:end -->

## Description

bob-mac-capture master no longer compiles on macOS CI. 906a7df ("feat(refs): add Highlights code and link copy keys", agent 14k.w0, no bead) broke the Build step. Run 40439969638 on 906a7df and run 40457103786 on 9db33a6, which inherits the break, fail with the same three compile errors:

- Sources/BobMacCapture/BobPanelCoordinator.swift:139:44 cannot find type 'RefsCopyEntry' in scope. RefsCopyEntry is a public enum in RefsCore (Sources/RefsCore/RefsCopy.swift:1211), and BobPanelCoordinator.swift has no `import RefsCore`.
- Sources/BobMacCapture/Refs/RefsCopyHUD.swift:180:17 method cannot be declared public because its parameter uses an internal type. 906a7df added `public func show(title:value:detail:style:centeredOn:)` taking the internal `RefsGlassToastStyle`.
- Sources/BobMacCapture/AppDelegate.swift:180:70 cannot infer contextual base in reference to member 'card'. This is a knock-on of the first error.

Likely fix: add `import RefsCore` to BobPanelCoordinator.swift, and make the new `show(... style: ...)` overload internal (or the style enum public). Compile per bob-mac-capture AGENTS.md: `just portable-check`, then a scratch Mac `Scripts/bundle.sh` plus `just typecheck-tests`. The Mac was offline on 2026-10-27, so the batch-15 lander could not compile and did not land a fix.

Last green master run: 40407215560 on 2764ec5.

Acceptance: master macOS CI green on the fix SHA, with Build, Test, and bundle steps passing. The run must also pass batch-15's uncompiled Mac commit 9db33a6 (bob-cli-az: rename hint removed, retryable rename feedback), including RefsPanelModelTests.testRetryableCoordinationRenameErrorsRetainDraftAndDoNotAnnounceSuccess.

---

\## CI failure

- **Node:** `bob-mac-capture CI 'macOS 26 SwiftPM' Build step (BobPanelCoordinator.swift:139, RefsCopyHUD.swift:180, AppDelegate.swift:180)`

Deterministic Swift compile errors; identical on two consecutive master runs (40439969638 on 906a7df, 40457103786 on 9db33a6), and the parent 2764ec5 run 40407215560 was green.

## Notes

[2026-10-27T10:15:59Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] Resolved by batch-16 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.1. bob-mac-capture d055e4f adds 'import RefsCore' to BobPanelCoordinator.swift and makes the show(title:value:detail:style:centeredOn:) overload in RefsCopyHUD.swift internal. d433166 also makes the second internal-style overload internal. Both merged through PR #8 as 0e7eba4 after PR CI 40468285187 passed. The lander verified master CI run 40469875355 on 0e7eba439a5c: lint, Build, Test (RefsPanelModelTests.testRetryableCoordinationRenameErrorsRetainDraftAndDoNotAnnounceSuccess from batch-15 9db33a6 passed), render-fixture upload, Bundle, plist/signature, launch smoke, and install/reinstall all succeeded. No bob-mac-capture commits have landed since.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cz: bob-mac-capture master Build fails since 906a7df: RefsCopyEntry not in scope in BobPanelCoordinator and a public HUD show() takes an internal style [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][1] | Lander: verify target task scope and notes before closing or routing evidence | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
