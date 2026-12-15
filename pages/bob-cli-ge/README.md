# Bead: bob-cli-ge — Audit and refresh stale capture grammar fixtures and generator floors

[Bead Pages](../README.md) / bob-cli-ge

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.17a--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.17a.md) · **Size:** large
**Created:** 2026-11-03 09:50:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-fu][1] | The current CI failure bead includes the clip and submit tests whose grammar-5 gate exposed this broader fixture drift. |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fu/README.md

<!-- sase:links:end -->

## Description

Audit the remaining hand-written fake-bob capture-parse responses, fixture JSON, and generator floors against the grammar-5 gate. Preserve deliberate below-gate tests; refresh real-Bob fixtures from current Bob where needed and make generators reject stale grammar. The approved plan measured 65 inline grammar-3 capture-parse bodies, 107 fixture JSON grammar values at 4 or lower, and a directive fixture generator floor of 3.

---

\## Bug

- **Location:** `Tests/Fixtures/fake-bob capture-parse; Tests/Fixtures/**/*.json; Scripts/generate-directive-fixtures.sh`

On current master, count hard-coded capture-parse grammar 3 responses in fake-bob and JSON fixture grammar values <= 4; both remain below CaptureGrammarGate.minimumRevision (5). Scripts/generate-directive-fixtures.sh still validates grammar >= 3. A future submit test using one of these responses silently exercises the outdated-Bob gate.

Future fixture-backed tests and capture submit flows can be blocked by stale grammar metadata, masking intended behavior or creating unrelated failures. Audit intentional gate-negative fixtures separately and prevent stale fixtures from being regenerated.

## Notes

[2026-11-06T00:52:46Z · bob-cli-h8.land] Narrowing note from the bob-cli-h8 land agent (per the h8 audit plan), measured on bob-mac-capture master 3ba25d6: after 933091b, Tests/Fixtures/fake-bob has 0 inline grammar-3 capture-parse bodies, and Scripts/generate-directive-fixtures.sh now validates against CaptureGrammarGate.minimumRevision instead of a floor of 3. What remains is 65 fixture JSON grammar values below the gate, all under Tests/Fixtures: 47 at grammar 3 and 18 at grammar 4.

## +1 Evidence

> **+1** by `17m--1` · 2026-11-03 15:34:06 EST
> **Observed since:** 2026-11-03 15:23:50 EST
>
> Independent reproduction in macOS 26 SwiftPM run 41709503302 on SHA 788806a7a20989cd0aa20584ad413ef0b2852789: CapturePullInChoiceTests.testMixedBobGroupOrderKeepsHandOffBeforeRelation failed because its expected hand-off context was nil. The fixture is relation-successor-mixed-x-star-dependency.json; it passes its rows but loses the cause text in the combined choice presentation.
>
> **References:** file:explicit:b8de9d2e1ad7e25ea841ac15

> **+1** by `bob-cli-hl.5.1.land` · 2026-11-06 07:40:58 EST
> **Observed since:** 2026-11-06 07:27:01 EST
>
> bob-cli-hl.5.1 lander: bob-mac-capture a3e533b raised CaptureGrammarGate.minimumRevision to 15 (merge-in), so the stale set grew. Fixture JSON grammar counts now: 47x3, 18x4, 20x6, 24x12, 7x14, 129x15; fake-bob inline parse grammar is all 15. Newly below the gate: list-parse-*/list-complete-* and relation-successor-authoring-* (6), move-parse-*/move-complete-*, capture-parse-transfer-*, parent-task-complete-comma-*, pomodoro-past-parse-close-assist (12), pomodoro-past-parse-*/complete-* (14). Generator floors still >=6 (generate-list-fixtures.sh) and >=4 (generate-drawer-fixtures.sh). No current test fails from this (exact-tree CI shows only the pre-existing bob-cli-h7 cluster), but any future submit test on these parse fixtures exercises the outdated-Bob gate.

## References

- [plan:202611/mac\_capture\_ci\_green.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/mac_capture_ci_green.md)
- file:explicit:b8de9d2e1ad7e25ea841ac15

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ge: Audit and refresh stale capture grammar fixtures and generator floors [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17m--1][1] | Verify the new CI fixture failure evidence was recorded | 2 |
| read-by | [agent:bob-cli-h8.land][2] | Need ge scope for narrowing note | 3 |
| read-by | [agent:bob-cli-q5.3.1.2][3] | Identify existing task beads covering unchanged full-check failures before recording phase follow-up evidence | 1 |
| read-by | [agent:bob-cli-sr.13][4] | Check whether it already tracks the directive fixture generator failures found in sr.13 | 1 |
| read-by | [agent:g4--code][5] | Compare the current full-check capture and drawer test failures with this stale grammar fixture audit. | 1 |
| read-by | [agent:research.3b.cdx][6] | Check high-cost workflow failures and data integrity alternatives before final ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.17m.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.3.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sr.13/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md

<!-- sase:referenced-by:end -->
