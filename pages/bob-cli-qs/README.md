# Bead: bob-cli-qs — Today 🍅 never attaches to task definitions in real-Obsidian Reading view

[Bead Pages](../README.md) / bob-cli-qs

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-q5.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.5.1.land.md) · **Size:** large
**Created:** 2026-11-26 22:25:48 EST · **Closed:** 2026-12-12 19:55:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gi][1] | Adjacent real-Obsidian Reading-view ledger mark defect; may share postprocessor/cache timing |
| related | [bead:bob-cli-q5.5.1.6][2] | Visual-proof phase whose e2e surfaced the defect |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gi/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-q5/bob-cli-q5.5.1.6.md

<!-- sase:links:end -->

## Description

\## Bug

Proposed by bob-cli-q5.5.1.6 (note #1, PROPOSED FOLLOW-UP); triaged and independently
reproduced by the bob-cli-q5.5.1 land agent.

In real Obsidian Reading view, a task definition that is linked under one of today's
open Pomodoros never shows its Today 🍅. Live Preview of the same note shows it.

Evidence from `scripts/obsidian-snooze-marks-e2e.cjs` (bob-plugins, isolated scratch
vault under xvfb + CDP):

- `reading-tomato-stamps`: the active Reading leaf has 7 `li[data-bob-today-key]` rows
  stamped. The only `.bob-today-mark` hosts are 3 invisible ones with no `li` ancestor,
  which are the hidden Live Preview widgets.
- `reading-tomato-regression`: 0 visible Reading tomatoes for the `sz-plain` Today
  row, even after reopening the note with warm caches.
- `lp-tomato-regression` passes (3 Live Preview tomatoes).

It reproduces on the **pre-snooze-display bundle** at bob-plugins `feaa5b42` (land-agent
run, report `file:explicit:9c81ddbaa8df1a6b70768210`) as well as at `73d028e5`/`a4bd99f2`.
The snooze display epic (bob-cli-q5.5.1) did not cause it. The Today Reading fragments
were last changed 2026-10-19 (bob-cli-9r, `035296a2`/`ef1a63c2`).

Root cause not localized. Rows get stamped, so source mapping reaches
`todayMarkStampRow`; the mark is then never inserted. Suspects in
`src/276-plugin-today-marks-reading.js`: `todayMarkDesiredForRow` returning null
(`isTodayCacheReady`, `todayMarkRenderedStatus`/`todayMarkStatusIsOpen`, or empty
`todayDetailsForKey` at postprocess time) with no later refresh repainting stamped rows,
or `todayMarkApplyToRow`/`todayMarkInsertAnchor` failing on real Reading DOM. The unit
suite `scripts/test-ledger-tools-today-marks-reading.cjs` passes on mocked DOM, so it
does not cover this. `docs/today-marks.md` "Live verification" already says to file a
follow-up rather than add title matching if Reading view shows no marks.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/276-plugin-today-marks-reading.js (todayMarkDesiredForRow / todayMarkApplyToRow)`

In bob-plugins: TMPDIR=<non-full dir> xvfb-run -a node scripts/obsidian-snooze-marks-e2e.cjs --out <dir> --report <file>; check reading-tomato-stamps (7 stamped li[data-bob-today-key], no visible .bob-today-mark under an li) and reading-tomato-regression (tomatoes=0). Same result on feaa5b42 with the current e2e scripts copied in.

Reading view (and any rendered surface using the 276 postprocessor) never shows which tasks are on Today, so the Today marks contract's Reading-view promise is unmet; Live Preview is unaffected.

## Notes

[2026-12-13T00:55:52Z · bob-cli-x9.10] Before: xvfb scripts/obsidian-snooze-marks-e2e.cjs on bob-plugins 27ad994a failed reading-tomato-regression (stamped=7 li[data-bob-today-key], tomatoes=0; only 3 invisible Live Preview widgets). Cause held: Tasks replaces Reading rows after the postprocessor paints, and the stamp survives. After: 276a-plugin-today-marks-reading-refresh.js re-applies marks on a bounded frame pass (279 queue/retry/teardown, no MutationObserver). Same e2e passes reading-tomato-regression (tomatoes=3) with visible Reading marks on stamped rows; unit test replaces a stamped row after first paint and keeps one tomato. npm test, npm run docs:check, and bob plugins sync succeeded.

## +1 Evidence

> **+1** by `bob-cli-q5.9.1.land` · 2026-11-28 09:49:02 EST
> **Observed since:** 2026-11-28 09:29:43 EST
>
> Independent reproduction relayed by bob-cli-q5.9.1.land from bob-cli-q5.9.1.9 note #3 (2026-11-27 22:29 EST): real-Obsidian xvfb run of scripts/obsidian-snooze-marks-e2e.cjs on bob-plugins b23ccaee plus the case-8 runner change (91db00d3) went 66/67. The one failure was reading-tomato-regression: Reading-view Today tomatoes visible:false (tomatoes=0) while Live Preview showed 3. The phase guessed a near-midnight fixture flake, because clocks.stable=false skipped 15 clock asserts at minute 1323. But the same check failed on feaa5b42, 73d028e5, and a4bd99f2 per this bead, so it is this deterministic Reading-view defect. Evidence: marks report file:explicit:837ae5c4646af6ac95e9bc57 and reading screenshot file:explicit:199e86ddbcd46f13bf524afa.
>
> **References:** file:explicit:837ae5c4646af6ac95e9bc57, file:explicit:199e86ddbcd46f13bf524afa

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:33 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Proposed by bob-cli-s9.15.1.8.1.2 note #2: snooze-marks reading-tomato-regression failed identically on baseline 52934af1 and current cdba25d6 in both environments. Same Reading Today-mark case already tracked here. Attributed phase evidence; no new lander CDP run.

## References

- file:explicit:9c81ddbaa8df1a6b70768210
- file:explicit:837ae5c4646af6ac95e9bc57
- file:explicit:199e86ddbcd46f13bf524afa

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qs: Today 🍅 never attaches to task definitions in real-Obsidian Reading view [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q5.5.1.land][1] | Confirm links and status after a hung command | 1 |
| read-by | [agent:bob-cli-q5.9.1.land][2] | Need the candidate report for q5.9.1 follow-up triage | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][3] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |
| read-by | [agent:bob-cli-x9.10][4] | Need the original bug bead evidence and whether it is already fixed | 1 |
| read-by | [agent:research.6i.final][5] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][6] | Verify highest-impact product-bug task beads against current code | 1 |
| read-by | [agent:research.6i.mus][7] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.5.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.10/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
