# Bead: bob-cli-gi — Reading-view ledger links gain status rings and miss In Progress marks

[Bead Pages](../README.md) / bob-cli-gi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-gf.land` · **Size:** large
**Created:** 2026-11-03 11:47:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qs][1] | Adjacent real-Obsidian Reading-view ledger mark defect; may share postprocessor/cache timing |
| related | [bead:bob-cli-t8][2] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |
| related | [bead:bob-cli-t9][3] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qs/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t8/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-gf.3 notes #2 and #3; triaged by bob-cli-gf.land. The real Obsidian 1.15.0 Athena scratch-vault run reported in bob-cli docs/off-clock-link-chips.md (e9deb7f8) paints status rings on dedicated Reading-view ledger links, including the unchipped parser control, and omits the progress half-ring on the lunch-wip link. Live Preview is correct. The committed e2e harness (bob-plugins 46b25c6) skips those assertions explicitly, so its 88/88 pass does not establish these marks. Both surfaces call progressMarkReadingContext; audit that shared recognition and Reading postprocessor/cache timing first, without assuming a proven common root. The gf change only added an allowed chip class to that classifier; it did not alter renderProgressMarksIn or the ring reading pipeline. Source scope predates gf and no active epic has a credible causal connection. Restore dedicated-ledger exclusion for status rings and the current-day open-row progress mark, then replace the documented skips with assertions. Preserve prose rings, historical row semantics, and off-clock chips. Sized large because the real-DOM/timing root cause is not yet localized and requires investigation before implementation.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/269-plugin-progress-marks-reading.js and src/285-plugin-task-link-marks-reading.js`

Run xvfb-run -a node scripts/obsidian-off-clock-link-chips-e2e.cjs against an isolated scratch vault with Tasks available (never the live vault). Inspect Reading-view parser and lunch-wip rows and report.skipped: ledger status rings also paint on unchipped parser; lunch-wip lacks .bob-progress-mark. Compare Live Preview and chips toggled off. See bob-cli-gf.3 notes #2-4 and docs/off-clock-link-chips.md Live verification.

Reading view misrepresents planned or logged tasks by painting prose-style status rings and hiding In Progress; current e2e skips leave these production gaps uncovered.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gi: Reading-view ledger links gain status rings and miss In Progress marks [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q5.5.1.land][1] | Candidate duplicate: Reading-view ledger-link mark defect vs Today tomato Reading defect | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][2] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |
| read-by | [agent:research.6i.grk][3] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.5.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
