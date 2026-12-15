# Bead: bob-cli-eo — Mac testPomodoroNamePromptUsesConfiguredThemesInConfigOrder expects old themes copy after types rename

[Bead Pages](../README.md) / bob-cli-eo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.163.f0--2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.163.f0.md) · **Size:** small
**Created:** 2026-10-30 14:33:08 EDT · **Closed:** 2026-11-05 19:56:12 EST

## Description

\## CI failure

- **Node:** `BobMacCaptureTests.CapturePanelModelTests/testPomodoroNamePromptUsesConfiguredThemesInConfigOrder`

Fails on macOS CI run 41102288270 (snapshot ed6e160ac3dfe9460c5e85cd2d75f0e17c31ce19): XCTAssertEqual failed - got "SNACK isn't one of your types; tasks here keep their own types" but expected "SNACK isn't one of your configured themes". The copy changed under task-types epic commits 7ac2bd9/2f9a70a; the test expectation was not updated. e6 and ee are closed, so no active epic owns it. Not a flake: deterministic string mismatch, fails on CI while unrelated to wikilink changes.

---

\## CI failure

- **Node:** `BobMacCaptureTests.CapturePanelModelTests/testPomodoroNamePromptUsesConfiguredThemesInConfigOrder`

Deterministic copy mismatch from task-types rename (7ac2bd9/2f9a70a); fails on macOS CI run 41102288270, not intermittent and not caused by wikilink changes.

## Notes

[2026-11-06T00:56:12Z · bob-cli-h8.land] CapturePanelModelTests.testPomodoroNamePromptUsesConfiguredThemesInConfigOrder passes on bob-mac-capture master run 42123822997 on 3ba25d65 (2026-11-05), checked by the bob-cli-h8 land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-eo: Mac testPomodoroNamePromptUsesConfiguredThemesInConfigOrder expects old themes copy after types rename [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:163.f0--4][1] | closeout: confirm eo owns theme-copy failure | 1 |
| read-by | [agent:bob-cli-ex.land--2][2] | Need the candidate report: Mac CI test failure after types rename | 1 |
| read-by | [agent:bob-cli-gb.4.1.1--3][3] | Check whether the existing themes-copy test failure has the same cause as the CLI theme-completion failures found by just check | 1 |
| read-by | [agent:bob-cli-h8.land][4] | Check status of task beads the epic was meant to close | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.163.f0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ex.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gb.4.1.1.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md

<!-- sase:referenced-by:end -->
