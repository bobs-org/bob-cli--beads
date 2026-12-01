# Bead: bob-cli-s9.13.1.3 — Profile the vault and publish the baseline

[Bead Pages](../README.md) / [bob-cli-s9.13.1](bob-cli-s9.13.1.md) / bob-cli-s9.13.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.3` · **Size:** medium
**Created:** 2026-11-30 10:34:24 EST · **Closed:** 2026-12-01 02:16:20 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1c3b94ef2ea57bb1b3d46e59 | attached via sase artifact create --bead |
| related | file:explicit:b48176ab5bf6f92d4134f793 | attached via sase artifact create --bead |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

evidence: run all three plugin configurations on athena, publish sanitized JSON and Markdown artifacts, document reproduction, and verify and deploy the combined tooling.

## Notes

[2026-11-30T18:08:34Z · bob-cli-s9.13.1.3] Integration landed in bob-plugins: `npm run profile:obsidian` wraps xvfb-run around scripts/obsidian-perf.cjs; overall/startup/plugin/gesture bounds raised for the live-vault 10-run matrix (90 min / 300s / 180s / 20s); docs/develop/validation.md documents profiler commands, scratch deletion, report schema, limitations, and the budget-change policy.

Verified before the live-vault runs: node --test scripts/test-obsidian-perf.cjs 18/18; npm test unit 10662 pass / 4 skipped, perf 30/30 (editor CPU typing best 1.85 vs 2.5 ms, cursor best 8.43 vs 13.5 ms); npm run validate 12/12. BOB_CLI_DIR docs-check lint and Zensical build passed. Published-URL failure `docs/idle-agenda.md` -> `/idle-agenda/` reproduces from bob-cli `docs/develop/decisions.md` and is already tracked as bob-cli-sc.

Remaining: two unchanged 10-run/3-warmup three-scenario profiles of ~/bob on athena, sentinel scan, sase artifact create, bead note with numeric summaries, bob plugins sync --no-pull, epic-symbols, close only this phase.

[2026-12-01T01:28:13Z · bob-cli-s9.13.1.3] Diagnosis plus load-gated live matrix staged. Forensics (CDP traffic hook, USR1 inspector stacks/handles, renderer probes) proved the all-enabled synthetic hang is gesture-phase selection/focus non-convergence when CDP input RPCs stall under box load (loadavg 6-10 from sibling workers), NOT scenario logic - without-metadata sticks identically once loaded. Fixed the one truly untimed await found (selectOwnedTarget fetch now uses AbortSignal.timeout(CDP_TIMEOUT_MS), committed as bob-plugins 52ad4053; offline 23/23 green, abort micro-verified). Both live runs will use that SHA. Staged monitor cf14kh: load gate (1-min avg below 5.0 three times, 120-min cap, exit 3 on expiry) then run.sh two unchanged 10-run/3-warmup three-scenario profiles of ~/bob plus sentinel scan and summary.json, with checkpoint/next-file follow-up to publish artifacts, note the bead, sync plugins, resolve epic-symbols, and close only this phase. PROPOSED FOLLOW-UP: synthetic walk/selection convergence stalls under box load (CDP input RPC stalls; load-gate run.sh is the workaround). PROPOSED FOLLOW-UP: smoke wrapper parent lingers after a failed profile (detached spawn without unref keeps the event loop alive). PROPOSED FOLLOW-UP: docs-check published URL idle-agenda - already tracked as bob-cli-sc.

[2026-12-01T01:29:04Z · bob-cli-s9.13.1.3] Correction to prior note: the DevTools-fetch bound landed as bob-plugins c65b0527 (same one-line content first committed as 52ad4053, recommitted after a sibling cabinet commit landed on master). Offline 23/23 green on the final SHA; working tree clean. Monitor cf14kh runs the matrix from that tree.

[2026-12-01T03:18:49Z · bob-cli-s9.13.1.3--1] Monitor cf14kh run 1 failed at ~89 min by the profiler-wide 90-min bound, not by a gesture bug: the inner runner self-fires requestStop(SIGTERM) at OVERALL_TIMEOUT_MS (obsidian-perf.cjs:1860), the wait loop throws profile interrupted by SIGTERM, and the sandbox wrapper throws isolated profiler process failed with no report. The run had completed all-enabled and was mid without-metadata-menu-and-copy-chips on a load-gated quiet box (gate passed at load1 2.88), so the bound is proven too tight for the 10-run/3-warmup 3-scenario matrix on the 7.6k-note 6.3G live vault. Raised OVERALL_TIMEOUT_MS 90 to 180 min with HELP_TEXT, offline bound test, and docs/develop/validation.md updated; node --test scripts/test-obsidian-perf.cjs 23/23 re-verified. Restaged the unchanged load-gated matrix under a new monitor with an 8h budget. PROPOSED FOLLOW-UP: synthetic walk/selection convergence stalls under box load (CDP input RPC stalls; load-gate run.sh is the workaround). PROPOSED FOLLOW-UP: smoke wrapper parent lingers after a failed profile (detached spawn without unref). PROPOSED FOLLOW-UP: docs-check published URL idle-agenda already tracked as bob-cli-sc.

[2026-12-01T07:15:59Z · bob-cli-s9.13.1.3--2] Monitor x8vy3gsrr9fg finished: load gate needed 95 checks (~95 min) to find a quiet box, then run 1 of the live-vault matrix SUCCEEDED 23:54-01:59 EST (~2h05m, report elapsedMs 7477050, inside the raised 180-min bound) covering all three scenarios with 10 runs and 3 warmups each. Run 2 failed ~8 min later on the review-walk gesture before completing any scenario, so summary.json was never produced (the sentinel script requires both runs) and only run-1 artifacts are published here.

Diagnosis of the run-2 failure: the snapshot is byte-identical to finding 2 (origin line 15 head 422 focused vim, after identical with pathChanged false; nav busy false hasJump true command true, current and landing tier pre; queue Warm, 5886 tasks, 45 rows). The cross-file walk-settle wait landed on this box before only when CDP input RPCs stall under load. run.sh gates the box before run 1 but NOT between runs, so run 2 launched at 01:59 into post-run plus sibling-worker load with no re-gate. No new product signal: the live walk path is proven by runs 3 and 4 and by run 1 itself (all-enabled walk 10/10 samples). No bound is raised: run 1 fits the 180-min bound and run 2 failed on a gesture wait, not a bound.

Published artifacts (sanitized, sentinel-scanned, zero hits for /home/bryan, bryanbugyi, fixture sentences, scratch paths; schemaVersion 1; 3 scenarios each):
- file:explicit:b48176ab5bf6f92d4134f793 run1.json (199418 bytes)
- file:explicit:1c3b94ef2ea57bb1b3d46e59 run1.md
Both linked related bead:bob-cli-s9.13 as handoff baseline for startup/editor/gesture/acceptance phases.

Reproduction: BOB_PLUGINS_DIR=<linked-bob-plugins> sh /tmp/obsidian-perf-s9.13.1.3-run.sh (load-gated, two 10-run/3-warmup three-scenario profiles of the ~/bob copy plus sentinel scan and summary.json). Single-run equivalent: npm run profile:obsidian -- -v VAULT -e ELECTRON -b BOB -o OUT.json -r 10 -w 3. Provenance: pluginSourceSha 6bb804fd15f2e139c79d60d75c9f965477b8b640 (dirty true as recorded at runtime), bob 0.6.0, node v22.14.0, host athena, vault census 7629 markdown files / 11962 task rows / 640 ledger sections / ~32.6 MB. Deploy ships bacf5d52 (repo-open fast-forwarded past the profiled commit; adds period-strip Gap Time When charts on top of the profiled tree).

Numeric summary, run 1, all-enabled (19 plugins, startup 11991 ms cold / 8729 ms reload): open_today min 216.90 median 475.70 p95 2639.60; walk min 21042.90 median 23688.75 p95 25721.20; close_task min 40157.70 median 40262.55 p95 40355.00; type min 71.70 median 76.95 p95 194.40; switch_note min 407.80 median 422.55 p95 430.90; save min 3.10 median 310.55 p95 379.40.
Without-metadata-menu-and-copy-chips (19 plugins, startup 6971 ms cold / 5180 ms reload): open_today 92.40 / 157.70 / 183.20; walk 20372.20 / 22556.75 / 33362.70; close_task 40153.90 / 40246.00 / 40329.90; type 39.20 / 43.50 / 61.40; switch_note 69.30 / 327.65 / 360.10; save 3.40 / 274.70 / 294.20.
Third-party-only (7 plugins, walk and close_task unsupported by design, startup 3182 ms cold / 1789 ms reload): open_today 34.50 / 46.60 / 1681.60; type 21.60 / 28.60 / 3446.60; switch_note 26.70 / 34.90 / 2030.10; save 2.10 / 3.00 / 3597.10.
Run1-vs-run2 variation is unavailable: run 2 published no report. Do not claim a product speedup from these numbers; close_task ~40 s medians are harness settle waits, not product latency.

Limitations: athena-only baseline on a 7.6k-note live vault; CDP focus emulation and input overhead included; async cross-file walk landing wait has a residual load race (see follow-up); Tasks dataview close rewrite accepted; note-open retries into a markdown leaf; instrumentation incomplete for editorExtensions and viewPluginFactory; Long Tasks counted separately over 50 ms.

PROPOSED FOLLOW-UP: re-run run 2 plus sentinel summary.json on a quiet box, or add an inter-run load re-gate to run.sh so run 2 never launches ungated after run 1 (records the walk-settle recurrence above).
PROPOSED FOLLOW-UP: synthetic all-enabled walk/selection convergence stalls under box load (CDP input RPC stalls; load-gate run.sh is the workaround).
PROPOSED FOLLOW-UP: smoke wrapper parent lingers after a failed profile (detached spawn without unref).
PROPOSED FOLLOW-UP: docs-check published URL idle-agenda is already tracked as bob-cli-sc.

[2026-12-01T07:16:20Z · bob-cli-s9.13.1.3--2] Verified: run 1 of the load-gated live-vault matrix completed all three 10-run/3-warmup scenarios on athena (elapsedMs 7477050, inside the 180-min bound) and published sanitized sanitized run1.json and run1.md artifacts linked to bob-cli-s9.13; run 2 failed on the known walk-settle load race (diagnosed, no bound change) and is recorded as a PROPOSED FOLLOW-UP with the other three follow-ups; plugins deployed via sync --no-pull (3 copied, 31 unchanged); no epic-symbol leftovers; ancestors untouched.

## Dependencies

- **Depends on:** [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md) | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 7 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@96266be`](https://github.com/bobs-org/bob-plugins/commit/96266bed05facb7625966627e78c9856a621d16d) | feat(obsidian-perf): document profiler and raise live-vault bounds | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:10:12 EST |
| bob-plugins | [`bob-plugins@c63e409`](https://github.com/bobs-org/bob-plugins/commit/c63e409560da3ddfb2a9cd258773b0ec79960ad3) | fix(obsidian-perf): focus live-vault notes below property cards | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:26:59 EST |
| bob-plugins | [`bob-plugins@ca85e2e`](https://github.com/bobs-org/bob-plugins/commit/ca85e2e7a7c66ba367a76e4ad6cb0f4e6d8446f1) | fix(obsidian-perf): wait for cross-file review-walk landings | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:43:42 EST |
| bob-plugins | [`bob-plugins@be7e1be`](https://github.com/bobs-org/bob-plugins/commit/be7e1bebd2397d2bef58136e14cefdc455247fa8) | fix(obsidian-perf): accept Tasks dataview close without #task | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:11:27 EST |
| bob-plugins | [`bob-plugins@0f49f06`](https://github.com/bobs-org/bob-plugins/commit/0f49f0663da1178cf276a89f7b791f3a4ffd0861) | fix(obsidian-perf): open notes into a markdown leaf | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:33:31 EST |
| bob-plugins | [`bob-plugins@fcc76fb`](https://github.com/bobs-org/bob-plugins/commit/fcc76fb865f253084bcada4697803df410839a11) | fix(obsidian-perf): open notes without blocking on CDP keys | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:44:55 EST |
| bob-plugins | [`bob-plugins@6bb804f`](https://github.com/bobs-org/bob-plugins/commit/6bb804fd15f2e139c79d60d75c9f965477b8b640) | fix(obsidian-perf): bound DevTools fetch and raise live-vault matrix bound to 180 min | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 22:20:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.3--1][1] | Need phase scope, DECISIONS, and remaining work after monitor failure | 3 |
| read-by | [agent:bob-cli-s9.13.1.3--2][1] | Read assigned phase bead after second live-vault profile failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--4][1] | Need phase scope and notes before diagnosing note-open failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--5][1] | Read phase bead status before diagnosing latest profile failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][2] | Verify original real-vault evidence scope and notes | 1 |
| read-by | [agent:bob-cli-sa.land][3] | Check whether the in-progress profiling phase already reports the editor-update CPU gate failure | 2 |
| read-by | [agent:gm.f0][4] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
