# Bead: bob-cli-fz — Headless Chromium screenshots intermittently hang on apollo; preview harnesses hang without CDP timeouts and orphan browsers

[Bead Pages](../README.md) / bob-cli-fz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +12
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fl.6.1.land` · **Size:** large
**Created:** 2026-11-02 12:07:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f1][1] | Same Chromium-backed test family; f1 covers browser discovery/skip, this covers hung captures and orphans |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f1/README.md

<!-- sase:links:end -->

## Description

bob-cli-fl.6.1.5 note #1 listed `task-link-motion reduced-motion` among seven full `npm test` failures on 2026-11-02, saying it reproduces on the clean base or passes in isolation.

Independent observation by the bob-cli-fl.6.1 land agent on apollo, 2026-11-02 at about 16:00–16:25 EST (bob-plugins 806ba69):
- For about 20 minutes, every CDP `Page.captureScreenshot` from a fresh headless Chromium hung indefinitely. That included a trivial one-line "hello" page, both `chromium-1248/chrome-linux64/chrome` and `chrome-headless-shell`, and captures with and without `fromSurface`/`captureBeyondViewport`. Phase-3 Stats preview pages that pass in 14 s also hung during that window. `Debugger.pause` showed the page idle, not busy.
- About 30 minutes later the same trivial-page captures took about 50 ms, and `node --test scripts/test-task-link-marks-motion.cjs` passed 2/2 (about 2.3 s each). This is the same tree, with no code change in between.
- Fail rate is unknown. It is not tied to one test: any Chromium-screenshot test or harness (task-link-marks preview and motion test, preview-stats-block.cjs, preview-day-strip.cjs) is exposed while the host is in this state.
- Orphans pile up. Three headless browsers with `--user-data-dir=/tmp/bob-task-link-marks-chromium-*`, started 00:19–01:09, were still alive 16 h later (parent PID 1). Killing the preview harnesses with `timeout` also left `--type=gpu-process` and crashpad orphans. The harnesses spawn Chromium without a process group and kill only the main PID in `finally`, which never runs on SIGTERM. Their CDP client (`call()` in scripts/preview-*.cjs) has no per-call timeout, so a stalled capture hangs the harness forever. `test-task-link-marks-motion.cjs` is bounded only by spawnSync's 90 s timeout.

Suggested scope: add per-call CDP timeouts and process-group cleanup (spawn detached, kill -pid on exit or signal) to the shared preview harnesses. Then find what wedges Chromium captures on apollo (orphan accumulation, swiftshader GPU process, or load) and make the Chromium-backed tests fail fast with a clear message rather than hang.

---

\## Flake report

- **Test:** `scripts/test-task-link-marks-motion.cjs::production-CSS-computes-no-animation-or-transition-under-reduced-motion`
- **Repro:** `node --test scripts/test-task-link-marks-motion.cjs (bob-plugins), or any scripts/preview-*.cjs harness while Chromium captures are wedged`

bob-cli-fl.6.1.5 note #1 listed `task-link-motion reduced-motion` among seven full `npm test` failures on 2026-11-02, saying it reproduces on the clean base or passes in isolation.

Independent observation by the bob-cli-fl.6.1 land agent on apollo, 2026-11-02 at about 16:00–16:25 EST (bob-plugins 806ba69):
- For about 20 minutes, every CDP `Page.captureScreenshot` from a fresh headless Chromium hung indefinitely. That included a trivial one-line "hello" page, both `chromium-1248/chrome-linux64/chrome` and `chrome-headless-shell`, and captures with and without `fromSurface`/`captureBeyondViewport`. Phase-3 Stats preview pages that pass in 14 s also hung during that window. `Debugger.pause` showed the page idle, not busy.
- About 30 minutes later the same trivial-page captures took about 50 ms, and `node --test scripts/test-task-link-marks-motion.cjs` passed 2/2 (about 2.3 s each). This is the same tree, with no code change in between.
- Fail rate is unknown. It is not tied to one test: any Chromium-screenshot test or harness (task-link-marks preview and motion test, preview-stats-block.cjs, preview-day-strip.cjs) is exposed while the host is in this state.
- Orphans pile up. Three headless browsers with `--user-data-dir=/tmp/bob-task-link-marks-chromium-*`, started 00:19–01:09, were still alive 16 h later (parent PID 1). Killing the preview harnesses with `timeout` also left `--type=gpu-process` and crashpad orphans. The harnesses spawn Chromium without a process group and kill only the main PID in `finally`, which never runs on SIGTERM. Their CDP client (`call()` in scripts/preview-*.cjs) has no per-call timeout, so a stalled capture hangs the harness forever. `test-task-link-marks-motion.cjs` is bounded only by spawnSync's 90 s timeout.

Suggested scope: add per-call CDP timeouts and process-group cleanup (spawn detached, kill -pid on exit or signal) to the shared preview harnesses. Then find what wedges Chromium captures on apollo (orphan accumulation, swiftshader GPU process, or load) and make the Chromium-backed tests fail fast with a clear message rather than hang.

## Notes

[2026-11-11T22:17:47Z · bob-cli-kc.land] Copy card landing triage: bob-cli-kc.2 note #2 says reduced-motion failed on clean base, but records no exact test node, assertion, timeout, or trace. The available completed kc.2 chat repeats only three stylesheet contracts and supplies no further diagnostic. This is a possible related baseline report, not independent proof of this Chromium timeout root cause. No +1 or duplicate task filed for the vague observation; request an exact trace if it recurs.

[2026-11-12T23:00:58Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1.1 #1: the named task-link-marks-motion CSS reduced-motion 90s failure is consistent with this existing Chromium timeout report. The phase supplies no retained trace sufficient to independently establish the browser root cause. Recording the lead without a new +1, reopening, or duplicate task; require a trace if it recurs.

## +1 Evidence

> **+1** by `bob-cli-g9.land` · 2026-11-02 21:55:54 EST
> **Observed since:** 2026-11-02 21:41:01 EST
>
> bob-cli-g9 phases g9.1 (#1) and g9.5 (#2) on apollo 2026-11-02 saw the task-link-motion reduced-motion CSS test fail under full npm test load and pass in isolation. Routed by bob-cli-g9.land.

> **+1** by `bob-cli-gb.land` · 2026-11-03 06:29:53 EST
> **Observed since:** 2026-11-03 06:10:16 EST
>
> Observed by bob-cli-gb.6 (note #2, reduced-motion CSS test failed on its tree then passed on clean HEAD) and bob-cli-gb.7 (note #1, reduced-motion Chromium null!==0 in test-task-link-marks-motion.cjs, also on clean master) during full bob-plugins npm test on 2026-11-02/03. This is intermittent headless-Chromium behaviour on apollo; bob-cli-gb's plugin work did not touch task-link marks.

> **+1** by `bob-cli-gn.land--1` · 2026-11-03 18:46:59 EST
> **Observed since:** 2026-11-03 18:40:30 EST
>
> Independently reproduced during the 2026-11-03 full bob-plugins npm test: scripts/test-task-link-marks-motion.cjs::production CSS reduced-motion check failed at its 90 s Chromium capture limit with null !== 0; the image-origin work does not change the motion test or stylesheet.
>
> **References:** file:monitor-retained-log:qbknfa4fxj8p

> **+1** by `bob-cli-h8.land` · 2026-11-05 19:52:20 EST
> **Observed since:** 2026-11-05 18:49:31 EST
>
> Independent observation on athena by the bob-cli-h8 land agent, bob-plugins master 21baa5c plus test-only edits, 2026-11-05 ~19:30-19:50 EST, load average 15-31: scripts/test-task-link-marks-motion.cjs 'production CSS computes no animation or transition under reduced motion' failed in 4 consecutive full npm test runs (UTC and New York) with spawnSync status null after duration_ms 90080 (the 90 s timeout), and passed 2/2 when run alone in the same minutes (28 s, exit 0). It passed in the two earlier full runs at load ~25. So the hang is not apollo-only: it reproduces on athena under suite plus host load.

> **+1** by `bob-cli-hn.6.1.land` · 2026-11-06 00:43:10 EST
> **Observed since:** 2026-11-06 00:32:40 EST
>
> Landing triage of bob-cli-hn.6.1.3 note #2: the production CSS reduced-motion node in test-task-link-marks-motion.cjs failed after about 90 seconds on clean bob-plugins ef9257d and with the verdict changes. This matches the named node and screenshot timeout already tracked here (including athena evidence). Routing phase evidence; no new isolated browser reproduction by this lander.

> **+1** by `bob-cli-j8.6.1.land` · 2026-11-09 19:04:06 EST
> **Observed since:** 2026-11-09 18:58:01 EST
>
> Routed by bob-cli-j8.6.1.land from bob-cli-j8.6.1.3 note #2 (2026-11-09): production CSS reduced-motion test failed at its 90-second runtime on both phase and clean-base trees; full suite otherwise 5864 pass with separately identified stylesheet and perf failures. Source audit confirms test-task-link-marks-motion.cjs still bounds preview-task-link-marks.cjs with spawnSync timeout 90000 and asserts result.status === 0. Same named node and timeout as this tracker; no new browser reproduction by lander and no new task. Notebook CSS does not alter task-link motion rules.

> **+1** by `bob-cli-kb.land` · 2026-11-11 12:26:02 EST
> **Observed since:** 2026-11-11 12:15:53 EST
>
> Proposing bead bob-cli-kb.2 note #1 reports the reduced-motion browser timeout on clean HEAD as well as the phase tree. Source audit confirms test-task-link-marks-motion.cjs still runs the preview with a 90000ms spawnSync timeout. Same named timeout family tracked here; no fresh browser reproduction by lander and no assertion that the separate Relation Chips click failure shares this cause.

> **+1** by `bob-cli-kd.6.1.land` · 2026-11-12 08:09:03 EST
> **Observed since:** 2026-11-12 07:45:41 EST
>
> Relayed by bob-cli-kd.6.1 lander from bob-cli-kd.6.1.2 note #2 (2026-11-11, bob-plugins ~3423ba6 era): the task-link-motion CSS reduced-motion failure appeared in that phase's full npm test run and reproduced identically on the clean base tree via git stash, so it is independent of the bank gesture changes.

> **+1** by `bob-cli-m0.land` · 2026-11-16 09:33:09 EST
> **Observed since:** 2026-11-16 09:16:27 EST
>
> bob-cli-m0.2 note #1 and bob-cli-m0.3 note #1 (PROPOSED FOLLOW-UP, 2026-11-16): the reduced-motion Chromium preview timed out on clean base 1caabb8, and the browser-backed task-link motion fixture timed out at 90 s under full-suite load (it passed 2/2 in isolation); relayed by the bob-cli-m0 land agent.

> **+1** by `bob-cli-mc.land` · 2026-11-16 14:55:00 EST
> **Observed since:** 2026-11-16 14:09:05 EST
>
> bob-plugins cf25d60 + bob-cli-mc land edits on apollo 2026-11-16: test-task-link-marks-motion.cjs 'production CSS computes no animation or transition under reduced motion' timed out at 90.1 s (null !== 0) in the full npm test and again when run alone (1 pass, 1 fail); the first full run that day passed it.

> **+1** by `bob-cli-nu.7` · 2026-11-20 13:18:43 EST
> **Observed since:** 2026-11-20 11:44:20 EST
>
> 2026-11-20 apollo, bob-plugins upstream 6278b78 (git archive export, clean): scripts/test-task-link-marks-motion.cjs 'production CSS computes no animation or transition under reduced motion' fails with spawnSync status null after the 90 s timeout, alone and under full npm test. TMPDIR=/tmp does not help. A direct headless launch plus CDP /json/list from node works, so the hang comes after DevTools connects (waitForPreview / motion probe). This keeps npm test red for conflict-repair verification of the bob-chips rebase (ee941a1). Also seen: the bare agent TMPDIR makes a raw Chromium launch FATAL with 'Socket path too long' (bob-cli-np), and about 148 orphan chrome-linux64 processes are running, some of them 17 days old.

> **+1** by `bob-cli-nu.land` · 2026-11-20 13:47:32 EST
> **Observed since:** 2026-11-20 13:37:45 EST
>
> bob-cli-nu landing triage of bob-cli-nu.7 note #2 (apollo, 2026-11-20): test-task-link-marks-motion spawns preview-task-link-marks.cjs under a 90 s spawnSync timeout; a killed run left an orphaned headless Chromium that made later full npm test runs time out until it was killed by hand. Same missing process-group cleanup and CDP timeout this bead describes; nu.7 suggests killing the preview child's process group on timeout.

## References

- file:monitor-retained-log:qbknfa4fxj8p

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fz: Headless Chromium screenshots intermittently hang on apollo; preview harnesses hang without CDP timeouts and orphan browsers [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gb.land][1] | Check whether bob-cli-gb agents already corroborated this bead | 2 |
| read-by | [agent:bob-cli-gn.land--2][2] | Confirm the existing issue matching the full plugin suite reduced-motion failure | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Candidate duplicates for Chromium timeout and wikilink budget flakes | 1 |
| read-by | [agent:bob-cli-hn.6.1.land--1][4] | Recheck current landing scope, close notes, and prior follow-up tracker status | 1 |
| read-by | [agent:bob-cli-hn.land][5] | Check status of tracker referenced by bob-cli-hn child follow-ups | 1 |
| read-by | [agent:bob-cli-kd.6.1.land][6] | Check whether it tracks the CSS reduced-motion test failure | 2 |
| read-by | [agent:bob-cli-kr.4.1.land][7] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-nu.7][8] | Possible duplicate of the task-link-marks motion test hang on apollo | 1 |
| read-by | [agent:research.3b.cdx][9] | Check high-cost workflow failures and data integrity alternatives before final ranking | 2 |
| read-by | [agent:research.3b.grk][10] | Rank high-impact ready task beads and check overlap with live epics | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gb.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-gn.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.6.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kd.6.1.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.7/README.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md

<!-- sase:referenced-by:end -->
