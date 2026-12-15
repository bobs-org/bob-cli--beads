# Bead: bob-cli-g0 — preview-day-strip.cjs fails four 410px screenshot-day cells: only 2 roots fit (want at least 3)

[Bead Pages](../README.md) / bob-cli-g0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fl.6.1.land` · **Size:** large
**Created:** 2026-11-02 12:09:25 EST

## Description

`node scripts/preview-day-strip.cjs --out <dir>` (bob-plugins) exits 1 with four failures:

    410px light screenshot-day: screenshotDay shows 2 roots at 410px (want at least 3)
    410px light screenshot-day-roots: screenshotDay shows 2 roots at 410px (want at least 3)
    410px dark screenshot-day: screenshotDay shows 2 roots at 410px (want at least 3)
    410px dark screenshot-day-roots: screenshotDay shows 2 roots at 410px (want at least 3)

The other 260 cells pass and there is no overflow. The bob-cli-fl.6.1 land agent reproduced
the identical four failures on 2026-11-02 at 806ba69 (HEAD), at 75e7875 (before the
bob-cli-fl.6.1.5 Day strip hint), and at the pre-bob-cli-fl.6.1 base 71ae1cb. The cause
predates bob-cli-fl.6.1. bob-cli-fl.6.1.5 saw the same failures and called them
pre-existing in its close note, but filed no follow-up.

Root cause not yet identified. Either the screenshotDay fixture's root labels or the
root-legend fitter now fits only two roots at 410px, or the harness's ≥3-roots
expectation is stale. Bisect between the last green run (bob-cli-bz.2 recorded 84 cells,
0 failures) and 71ae1cb, then fix the fitter, the fixture, or the expectation as the
Day strip contract in bob-cli docs/stats.md requires.

---

\## CI failure

- **Node:** `scripts/preview-day-strip.cjs::410px-screenshot-day-roots`

Identical four failures on three trees (806ba69, 75e7875, 71ae1cb) in consecutive runs, and the harness otherwise completes in about 9 s with 260 passing cells; the failure follows the code, not load.

## Notes

[2026-11-17T16:12:07Z · 1dh] 2026-11-17 triage: preview-day-strip.cjs passes all 264 cells on athena at f6924787 and at the originally failing 806ba69, so the failure looks apollo-specific (likely fonts). No fixing commit and no +1 since filing.

## +1 Evidence

> **+1** by `bob-cli-s8.land` · 2026-12-01 03:48:10 EST
> **Observed since:** 2026-12-01 03:42:55 EST
>
> Relayed from bob-cli-s8.7 note #2 (triaged by bob-cli-s8 land agent): on 2026-11-30 apollo, the bob-plugins preview matrix screenshot-day case showed 2 roots at 410px (want at least 3) in both light and dark, and s8.7 reproduced the identical failure on a clean HEAD worktree at f7a78928 (/tmp/preview-base.log), so the Day ribbon lane did not cause it. s8.7 called it an environmental font-metric difference, which agrees with note #1 (athena passes all cells) and points at host-dependent font metrics on apollo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g0: preview-day-strip.cjs fails four 410px screenshot-day cells: only 2 roots fit (want at least 3) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the candidate report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
