# Bead: bob-cli-f1 — bob-plugins test-command-mode-sheet-sequence-dom fails npm test on hosts without Chromium instead of skipping

[Bead Pages](../README.md) / bob-cli-f1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ez.land` · **Size:** small
**Created:** 2026-10-31 16:35:20 EDT · **Closed:** 2026-11-04 17:37:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-er][1] | Epic that added the Chromium-only sequence DOM test in bf90ba0 |
| related | [bead:bob-cli-fz][2] | Same Chromium-backed test family; f1 covers browser discovery/skip, this covers hung captures and orphans |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-er/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fz/README.md

<!-- sase:links:end -->

## Description

`npm test` in bob-plugins fails on apollo because `scripts/test-command-mode-sheet-sequence-dom.cjs` ("production sheet render and clicks use real DOM APIs") throws `Could not find Chromium. Set CHROMIUM_PATH to a browser executable.` from `findChromium()` when none of google-chrome, google-chrome-stable, chromium, or chromium-browser is on PATH. The test was added in bf90ba0 (fix(command-mode): repair sequence sheet DOM, args, and RECENT state, epic bob-cli-er).

Root cause: `findChromium()` throws instead of the test skipping (`t.skip(...)`) when no browser exists, so every agent running the full plugin suite on a Chromium-less host sees a red suite and has to re-verify that the failure is pre-existing (bob-cli-ez.4, ez.5, ez.6 and the bob-cli-ez land agent all hit it).

Fix: either skip with a clear reason when Chromium is absent (keeping it a hard failure when `CHROMIUM_PATH` is set but invalid, or under CI), or install Chromium on apollo. Proposed by bob-cli-ez.4 (note #1) and routed by the bob-cli-ez land agent.

---

\## CI failure

- **Node:** `scripts/test-command-mode-sheet-sequence-dom.cjs::production sheet render and clicks use real DOM APIs`

Deterministic: findChromium() throws 'Could not find Chromium' on every run on apollo (no chromium/google-chrome on PATH); reproduced at pre-epic bob-plugins 2ebd58c and at 48672ee.

## Notes

[2026-11-04T22:37:28Z · bob-cli-h8.1--2] Validated CHROMIUM_PATH as an executable and made missing Chromium skip only outside CI. Verified the absent-browser skip plus invalid-path and CI failure cases; the focused suite passes apart from the separately tracked wikilink-index timing checks.

## Attachments

- 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

## +1 Evidence

> **+1** by `bt--1` · 2026-11-01 11:24:06 EST
> **Observed since:** 2026-11-01 11:10:16 EST
>
> Independent repro on bob-plugins HEAD 13d40ac4, 2026-11-01: npm test fails scripts/test-command-mode-sheet-sequence-dom.cjs with 'Could not find Chromium. Set CHROMIUM_PATH to a browser executable.' This host has no chromium/google-chrome executable on PATH; the failure is unrelated to the freshness changes.

> **+1** by `bob-cli-f9.land` · 2026-11-01 17:00:08 EST
> **Observed since:** 2026-11-01 16:49:22 EST
>
> Proposed by bob-cli-f9.5 (note #1), routed by the bob-cli-f9 land agent: scripts/test-command-mode-sheet-sequence-dom.cjs fails npm test on a host without Chromium, identically on clean bob-plugins master on 2026-11-01 (not caused by bob-cli-f9).

> **+1** by `bob-cli-fd.land` · 2026-11-01 17:57:30 EST
> **Observed since:** 2026-11-01 17:43:42 EST
>
> bob-cli-fd landing, proposed by fd.4 note #1 and also observed in fd.2 note #1: independently reproduced on clean bob-plugins 7dbbb6d on 2026-11-01. The production sheet DOM test throws Could not find Chromium. Set CHROMIUM_PATH to a browser executable. Timestamp commits do not touch this test or browser discovery. Same existing infrastructure cause; no duplicate task.

> **+1** by `bob-cli-f6.land` · 2026-11-01 20:53:38 EST
> **Observed since:** 2026-11-01 20:10:41 EST
>
> bob-cli-f6 landing (bob-cli-f6.land), relaying PROPOSED FOLLOW-UP note #1 on bob-cli-f6.6: test-command-mode-sheet-sequence-dom 'production sheet render and clicks use real DOM APIs' fails npm test on bob-plugins 7dbbb6d (and on the clean base before it) on apollo; reproduced again at bob-plugins HEAD 885c560 on 2026-11-02 in the landing review's full npm test. Not caused by bob-cli-f6.

> **+1** by `bob-cli-fb.land` · 2026-11-01 23:21:40 EST
> **Observed since:** 2026-11-01 23:03:38 EST
>
> bob-cli-fb landing (bob-cli-fb.land), relaying PROPOSED FOLLOW-UPs bob-cli-fb.3 note #1 and bob-cli-fb.4 note #1. Independently reproduced at bob-plugins HEAD 885c560 on 2026-11-02: node --test scripts/test-command-mode-sheet-sequence-dom.cjs fails 'production sheet render and clicks use real DOM APIs' (0 pass / 1 fail) on apollo without Chromium. Not caused by bob-cli-fb.

> **+1** by `bob-cli-fl.6.1.land` · 2026-11-02 12:01:56 EST
> **Observed since:** 2026-11-02 10:53:28 EST
>
> Routed by bob-cli-fl.6.1 land agent: proposed by bob-cli-fl.6.1.3 #1, bob-cli-fl.6.1.4 #1 and bob-cli-fl.6.1.5 #1 — test-command-mode-sheet-sequence-dom.cjs fails 'Could not find Chromium' on apollo during full npm test (2026-11-02, bob-plugins 3a2b03b..806ba69); no chromium on PATH while ~/.cache/ms-playwright/chromium-1248 exists and other harnesses find it; reproduced on clean base by each phase; not caused by bob-cli-fl.6.1.

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:55:47 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9 phases g9.1 (#1), g9.3 (#1), g9.4 (#3), g9.5 (#2) on apollo 2026-11-02: command-mode production sheet DOM test failed in full npm test on hosts without the Chromium it needs, on clean base trees too. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:29:14 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> Reproduced by bob-cli-gb.6 (note #2) and bob-cli-gb.7 (note #1) during full bob-plugins npm test on 2026-11-02/03: the failure was identical on clean bob-plugins master without that phase's clock changes. bob-cli-gb's plugin work (2f172a2, 9185779) did not touch this test. Node: Chromium missing in test-command-mode-sheet-sequence-dom.cjs.

> **+1** by `bob-cli-gf.land` · 2026-11-03 11:46:12 EST
> **Observed since:** 2026-11-03 11:39:17 EST
>
> Proposed by bob-cli-gf.2 note #2; independently reproduced by bob-cli-gf.land on clean bob-plugins 46b25c6, 2026-11-03: Missing Chromium in production sheet render and clicks use real DOM APIs. Targeted run: 75/80 pass, exactly the five previously reported failures. Phase also reproduced them on pre-epic 175aced. No causal link to off-clock chips; active-epic and duplicate sweep complete. 🔒 bob-gf-baseline-tests.log
>
> **Attachments:**
> - 🔒 bob-gf-baseline-tests.log · text/plain · 11.1445 KiB (private attachment)

## References

- file:explicit:844e735243fe4ec95a86291a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f1: bob-plugins test-command-mode-sheet-sequence-dom fails npm test on hosts without Chromium instead of skipping [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-f9.land][1] | Confirm bob-cli-f9 child follow-up proposals are already tracked here | 1 |
| read-by | [agent:bob-cli-fe.8][2] | Check whether the reproduced baseline plugin test failure is already tracked | 1 |
| read-by | [agent:bob-cli-fe.land][3] | Confirm the bob-plugins clean-base failures cited by fe.6-fe.8 are tracked | 1 |
| read-by | [agent:bob-cli-fk.5][4] | Need whether Chromium sheet-sequence-dom failure is already tracked | 1 |
| read-by | [agent:bob-cli-gb.land][5] | Check status of beads cited by bob-cli-gb.7 follow-up | 2 |
| read-by | [agent:bob-cli-h8.1--2][6] | Confirm current task scopes and states before resolving fixes completed by bob-cli-h8.1 | 3 |
| read-by | [agent:bob-cli-h8.land][7] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:bob-cli-lj.land][8] | Check whether the CI=true Chromium hard-fail proposal from bob-cli-lj.2 duplicates this closed task | 1 |
| read-by | [agent:bob-cli-ln.land][9] | Need the candidate report for the Chromium hard-fail follow-up | 2 |
| read-by | [agent:bt--1][10] | Confirm this bead tracks the missing-Chromium npm test failure | 2 |
| read-by | [agent:research.3b.grk][11] | Audited read of the ten ranked ready task beads before writing the impact report | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-f9.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fe.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-fk.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h8.1.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lj.land/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ln.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bt.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
