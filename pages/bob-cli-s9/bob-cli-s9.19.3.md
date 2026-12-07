# Bead: bob-cli-s9.19.3 — Time-slice the burst refresh coordinator's flush

[Bead Pages](../README.md) / [bob-cli-s9.19](bob-cli-s9.19.md) / bob-cli-s9.19.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.land.md) · **Assignee:** `bob-cli-s9.19.3` · **Size:** medium
**Created:** 2026-12-04 04:01:46 EST · **Closed:** 2026-12-06 12:23:57 EST
**Plan:** [202612/s9\_landing\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_landing_remainder.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:016c3155b2b33eb3d9bf9272 | attached via sase artifact create --bead |
| related | file:explicit:06274b661c9dccafaa09624d | attached via sase artifact create --bead |
| related | file:explicit:06348ed915c5d21e33640fdf | attached via sase artifact create --bead |
| related | file:explicit:086c29a28a433b50de6e7a3d | attached via sase artifact create --bead |
| related | file:explicit:1065cdbc5de19dee67d4f1e0 | attached via sase artifact create --bead |
| related | file:explicit:1562440cfdb1fb61b4611646 | attached via sase artifact create --bead |
| related | file:explicit:17c29306311995cb6ab77a86 | attached via sase artifact create --bead |
| related | file:explicit:1cab04c2d01a996116984dd3 | attached via sase artifact create --bead |
| related | file:explicit:1d76bf8088eaef28f6474103 | attached via sase artifact create --bead |
| related | file:explicit:1dfd12d27b10852c22f8000f | attached via sase artifact create --bead |
| related | file:explicit:277f29ddac084f9a868ccbc2 | attached via sase artifact create --bead |
| related | file:explicit:31ef8423f442dcf078be26a9 | attached via sase artifact create --bead |
| related | file:explicit:35902869913857156e413885 | attached via sase artifact create --bead |
| related | file:explicit:37270fc30d261e96db5bfb9e | attached via sase artifact create --bead |
| related | file:explicit:38572b3e71297a01f7e37068 | attached via sase artifact create --bead |
| related | file:explicit:3b638c1fd1bf220b85e1366e | attached via sase artifact create --bead |
| related | file:explicit:3d0b50d996378e3558afcf0e | attached via sase artifact create --bead |
| related | file:explicit:401e9c3e5ab468bb22224d16 | attached via sase artifact create --bead |
| related | file:explicit:406387da1e67a4a268e6ad84 | attached via sase artifact create --bead |
| related | file:explicit:41ca1a16fac8375c07ce7898 | attached via sase artifact create --bead |
| related | file:explicit:43d3c404cae723c5b5acf272 | attached via sase artifact create --bead |
| related | file:explicit:44281b96f70150434523bfd5 | attached via sase artifact create --bead |
| related | file:explicit:58a7694fd9e980fe900804e5 | attached via sase artifact create --bead |
| related | file:explicit:5931ab528717bc398cffa304 | attached via sase artifact create --bead |
| related | file:explicit:5f87d4995359d549157b6179 | attached via sase artifact create --bead |
| related | file:explicit:647bc5801fc39f887f54f2e6 | attached via sase artifact create --bead |
| related | file:explicit:6545671bf0196984203630df | attached via sase artifact create --bead |
| related | file:explicit:6626bd061a18f40ce29ee9bd | attached via sase artifact create --bead |
| related | file:explicit:6732a17da9918c11f21eb8f8 | attached via sase artifact create --bead |
| related | file:explicit:6d5d0fa4861022de978f1537 | attached via sase artifact create --bead |
| related | file:explicit:72cd4f1b34f1a3e7dc8aa2f0 | attached via sase artifact create --bead |
| related | file:explicit:769eaad7985b7250cd05fc85 | attached via sase artifact create --bead |
| related | file:explicit:7d6a6bc572d5cac57b6c75d5 | attached via sase artifact create --bead |
| related | file:explicit:8117a0487f9d86f0e338ddb2 | attached via sase artifact create --bead |
| related | file:explicit:8454d753aa0b90b19e5c134a | attached via sase artifact create --bead |
| related | file:explicit:848e14fdcd6ee712f1e4ecd8 | attached via sase artifact create --bead |
| related | file:explicit:a02514ae6bb8ef83da9d0aa7 | attached via sase artifact create --bead |
| related | file:explicit:a2eb8859e0d66bfcbb17e4bb | attached via sase artifact create --bead |
| related | file:explicit:ae01becd63ad3224f1df1d6b | attached via sase artifact create --bead |
| related | file:explicit:b4748c3c3dc090f12e5ed2ee | attached via sase artifact create --bead |
| related | file:explicit:b78bcd9828fb66102a7eb5d7 | attached via sase artifact create --bead |
| related | file:explicit:baf9c05669218cef2231564d | attached via sase artifact create --bead |
| related | file:explicit:c61790aa2f4e3e9dd8ab228b | attached via sase artifact create --bead |
| related | file:explicit:cff9dff67317565a302d4159 | attached via sase artifact create --bead |
| related | file:explicit:d093d1fc5ac0cf3628614f6c | attached via sase artifact create --bead |
| related | file:explicit:d12f563dbd02d0d257fe8241 | attached via sase artifact create --bead |
| related | file:explicit:d834b8cb24298cfba89fee17 | attached via sase artifact create --bead |
| related | file:explicit:e10ac32996ad695afe27c8cd | attached via sase artifact create --bead |
| related | file:explicit:e32c07177b8759cd18ce7dfb | attached via sase artifact create --bead |
| related | file:explicit:e5a9b2cd64cd857752520baa | attached via sase artifact create --bead |

_… and 5 more_

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

burst-slicing: in bob-plugins, make the bob-ledger-tools burst coordinator run queued refresh lanes one per macrotask instead of in one synchronous flush, with fake-timer tests, a deploy, and a matched real-Obsidian background profile showing idle Long Tasks back near the pre-coordinator level.

## Notes

[2026-12-04T09:29:32Z · bob-cli-s9.19.3--1] PROPOSED FOLLOW-UP: Make fresh-checkout test setup explicit — `npm test` failed the dependency preflight in this checkout and reproduced the same way on clean base 75441d40, which also instructs `npm ci`; dependencies are now installed in the working checkout so phase verification can continue.

[2026-12-04T16:55:16Z · bob-cli-s9.19.3--4] Verification result from monitor 984vsmttxehf (Dec 4, athena): npm test passed (11221 tests), performance suite passed (47), validate passed (12/12), and bob plugins sync completed (0 copied, all current). Matched background profiles used fixture date 2026-12-03 and input SHA 35b935cf3943aa7fe38b193a0299a57a11b9f63ed3fc4aa3fb93e21917fe925e; plugin source 75441d40 baseline vs 512e65b9 final. Long Task count median was 24 -> 24, failing the 7-11 target. LongTaskMaxMs median was 387 -> 364 ms (pass); idleCpu:bob-ledger-tools was 17115.269 -> 17135.271 ms (final under 18833.65). The earlier 9-count control reports used input SHA 2584cc534068830d09c57696a71b5341a667cb5a5ba89f183b5deef6eada61d0, so the current result does not match that historical fixture; no incremental Long Task count change appears between these measured builds. Gesture results: walk 155.80 ms / 1 Long Task vs s9.18 1755.85 ms / 42; close_task 2446.60 ms / 7 vs 2148.05 ms / 25. Walk does not exceed 30. Background Long Task target remains unresolved; sanitized artifacts were not registered and this phase remains in progress.

[2026-12-04T17:30:40Z · bob-cli-s9.19.3] Attribution (file:explicit:1dfd12d27b10852c22f8000f; scratch lane trace + CPU stacks, 7 single background samples on the 35b935 fixture, unlocked host load 5-20): slicing works, but each coordinator idle Long Task is ONE lane, freshness-status-bar/freshness-marks (~135 ms, once per 2 s max-deferral flush while Obsidian cold-indexes the vault copy), so slicing cannot split it. Root cause: freshnessSnapshotDateField (src/225-plugin-freshness-note-cache.js) treats Tasks 8.6 TasksDate wrappers with a null moment (task.due/task.start of undated tasks) as unrepresentable, so every freshnessBuildMemo clears the per-note cache and re-evaluates all ~5,100 tasks (110-125 ms). Coordinator samples: 23-27 Long Tasks = 7 startup + 8-10 freshness lanes + 8-11 indexing work it does not schedule (Dataview, block-id-prompt basename index, navGroupsTreeHandleChanged, relationIndexApplyFile, a bank spawn). Coordinator-off control on the same fixture: 9 and 32, so the historical 9 (fixture 2584cc) is not a matched baseline. The remainder goes to a child epic.

[2026-12-04T20:52:54Z · bob-cli-s9.19.3.1.3--1] burst-acceptance result (bob-cli-s9.19.3.1.3, acceptance = matched_control): 1 of 4 targets PASS, so this phase's land condition is not met. Matched 5+5 lane-traced background run (run-obsidian-perf-repeat.cjs --background-only --lane-trace, monitor 2q4vr5xs8x53, athena, each sample under xvfb-run -a). CONTROL = scratch worktree of bob-plugins 90187e52 with only this.setupBurstRefreshCoordinator() removed (bob-ledger-tools main.js 73d8eb2e; never committed or deployed; worktree removed). FINAL = bob-plugins master 90187e52 with both earlier phases (main.js 3083da8e, byte-identical to the vault deploy when the run started). Shared: frozen input 060dc48b (7,892 files), fixture date 2026-12-03, Obsidian 1.15.1 (snap), bob 0.6.0 (995f2e7c), tool 86140aca. Samples ran control-first (18:54-19:42Z), then final (19:46-20:23Z); each waited for load < 5 on 3 checks 60 s apart, and load reached 22 between samples.

| Metric | Control median / p95 (raw) | Final median / p95 (raw) | Target | Result |
| --- | --- | --- | --- | --- |
| laneLongTaskCount | n/a, no coordinator | 10 / 11 (11,10,6,10,8) | median 0 | FAIL |
| longTaskCount | 10 / 22 (10,22,17,9,9) | 26 / 28 (28,26,23,27,26) | within 2 of 10 | FAIL (+16) |
| longTaskMaxMs | 370 / 385 | 395 / 403 | median <= control p95 385 | FAIL (+10 ms) |
| idleCpu:bob-ledger-tools ms | 26666.4 / 27190.1 | 17495.6 / 17684.4 | >= 30% below 26666.4 | PASS (-34.4%) |
| idleLongTaskCount | 2 / 15 (2,15,10,2,2) | 19 / 21 (21,19,16,20,19) | none | info |
| longTaskTotalMs | 1180 / 1970 | 2711 / 3157 | none | info |

Per-lane idle medians, final (runs / total ms / max ms / Long Tasks, raw): freshness-status-bar 12 / 1196 / 182.2 / 9 (9,9,6,9,7); freshness-marks 12 / 141.7 / 93.6 / 1 (2,1,0,1,1); relation-index-publish 29 / 88.9 / 9.8 at p95 / 0; the other 19 lanes are each at most 1.7 ms total and 0.2 ms max, with 0 Long Tasks. 501-553 lane runs traced per sample, 0 dropped, coordinator never replaced.

What this shows:
- The whole Long Task gap is in the idle window. Startup and census Long Tasks are 7 in every final sample and 7 median in the control (8,7,7,7,7).
- Lane target: freshness-status-bar owns 9 of the median 10 lane Long Tasks (about 100 ms per run, max 241 ms). Most of its remaining cost is the O(all tasks) freshnessNoteInputSignature pass left after the freshness-snapshot fix. This matches the existing follow-ups in bob-cli-s9.19.3.1.1 note #2 and bob-cli-s9.19.3.1.2 note #2.
- Unattributed idle Long Tasks in the final: median 10 (10,9,10,10,11), 621-729 ms total, max 116-127 ms per sample. None overlaps even a short lane run. The control's whole idle count is 2 in 3 of 5 samples (max 115-128 ms). Its 15 and 10 samples match note #3's per-event relation-index-publish swing. The sanitized report has no stacks; subsystem follow-ups below use note #3's stacks.
- longTaskMaxMs comes from a startup Long Task in both builds. The final's idle maxima (178-241 ms) are below its overall maxima (350-403 ms). That target misses by 10 ms outside the idle window, where the two builds differ only by the coordinator setup.
- The coordinator build does 34% less bob-ledger-tools idle CPU (about 9.2 s per sample) but concentrates it into more tasks over 50 ms.

Gesture re-check: one all-enabled run of 90187e52 (obsidian-perf.cjs --runs 1 --warmups 0, plugin root 90187e52, own snapshot input 2fe6ca82; the source vault changed during the copy; load 2.77 at start). Long Tasks are summed over the operation's first-use and steady windows, as in the s9.18 matrix. walk 3128.50 ms / 4 Long Tasks, vs note #2 155.80 / 1 and s9.18 file:explicit:9461c779fdc904873f2f2a4b final 426ff11b 1755.85 / 42 (baseline 4518975a 2226.70 / 30). close_task 2536.90 / 7, vs note #2 2446.60 / 7 and s9.18 final 2148.05 / 25 (baseline 2156.30 / 47). First-use: walk 1921.2, close_task 2693.1. Walk Long Tasks (4) are under the 30 limit, so no walk follow-up is needed. The single walk steady sample is one 2918 ms Long Task: 3480 ms of unknown (non-plugin) self time vs 21 ms in bob-ledger-tools. It is within the s9.18 walk spread (final p95 8036.70), and note #2's 155.80 was also a single sample.

Provenance caveat: another bob-plugins checkout deployed an uncommitted bob-ledger-tools build to the vault at 19:50:37Z, between final samples 1 and 2. It is stamped 90187e5, and the vault main.js is now b9a528e8. Every final sample and the gesture run loaded plugins from the 90187e52 checkout (managedBuildHashes main.js 3083da8e), so the measured build is the intended one. Only "final = what is deployed now" no longer holds.

Artifacts registered on this bead (sanitized; no raw profiles or snapshots):
- comparison: file:explicit:d12f563dbd02d0d257fe8241 (JSON), file:explicit:17c29306311995cb6ab77a86 (MD)
- control samples: file:explicit:d093d1fc5ac0cf3628614f6c (JSON), file:explicit:016c3155b2b33eb3d9bf9272 (MD)
- final samples: file:explicit:647bc5801fc39f887f54f2e6 (JSON), file:explicit:b4748c3c3dc090f12e5ed2ee (MD)
- gesture: file:explicit:58a7694fd9e980fe900804e5 (JSON), file:explicit:e32c07177b8759cd18ce7dfb (MD)

[2026-12-04T20:53:17Z · bob-cli-s9.19.3.1.3--1] PROPOSED FOLLOW-UP: Stop block-id-prompt rebuilding its whole basename index on every metadata change. Its task-wikilink metadataCache "changed" handler calls ingestNote, then markBasenameDirty, then rebuildBasename, which runs buildBasenameIndex over every entry because the handler runs outside beginBatch/endBatch. That is O(all notes) per event, and a cold index sends about 5,400 changed events per 70 s (plugins/block-id-prompt/src/036-task-wikilink-index.js: ingestNote ~139, markBasenameDirty ~128, rebuildBasename ~124, handler ~582). Note #3 (file:explicit:1dfd12d27b10852c22f8000f) found ingestNote -> rebuildBasename/buildBasenameIndex in the stacks of the idle Long Tasks that no lane explains. burst-acceptance (note #4) counted 9-11 of those per final sample, max 116-127 ms. The sanitized report has no stacks, so this subsystem's share is not separable. Candidate fix: coalesce live ingests into a batch or update the basename index incrementally per path. Related but distinct: bob-cli-kn, which covers only the post-warm-up endBatch tail.

[2026-12-04T20:53:23Z · bob-cli-s9.19.3.1.3--1] PROPOSED FOLLOW-UP: Make bob-ledger-tools navGroupsTreeHandleChanged incremental or move it into a burst lane. It is a direct metadataCache "changed" handler outside the coordinator. Every event runs navGroupsTreeResolveParents over all tables.nodes (plugins/bob-ledger-tools/src/296i-plugin-nav-groups-tree-index.js ~468), which is O(all notes) per event during a cold index. Note #3 (file:explicit:1dfd12d27b10852c22f8000f) found it in the stacks of the idle Long Tasks that no lane explains. burst-acceptance (note #4) counted 9-11 such Long Tasks per final sample in total; this subsystem's share cannot be separated from the sanitized report. Before filing, check overlap with bob-cli-s9.19.4, which routes Branches cabinet refreshes through relevance filters and lanes.

[2026-12-04T20:53:27Z · bob-cli-s9.19.3.1.3--1] PROPOSED FOLLOW-UP: Bound bob-ledger-tools relationIndexApplyFile work per task during cold indexing. relationIndexScheduleFileRead resolves one cachedRead per changed file, and each continuation runs parseTaskRelationFile and then schedules a publish (plugins/bob-ledger-tools/src/171-rel

… and 9871 more characters

## Dependencies

- **Blocks:** [bob-cli-s9.19.4](bob-cli-s9.19.4.md) ◐ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@902161c`](https://github.com/bobs-org/bob-plugins/commit/902161c0e8a35004b8857fdcaa2a3271c74d3265) | perf(ledger-tools): slice burst refresh lanes across tasks | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2026-12-04 04:23:07 EST |
| bob-plugins | [`bob-plugins@cdefbc4`](https://github.com/bobs-org/bob-plugins/commit/cdefbc4d4ed14398a45c56a2af92bd2bbb50c8df) | fix(bob-ledger-tools): coalesce burst lanes between slices | [bob-cli-s9.19.3](bob-cli-s9.19.3.md) | 2026-12-04 06:01:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.3--2][1] | Need current acceptance notes and status before evaluating verification results | 1 |
| read-by | [agent:bob-cli-s9.19.3.1.2][2] | Find the exact obsidian-perf invocation (executable, bob binary, xvfb) used by earlier background runs | 1 |
| read-by | [agent:bob-cli-s9.19.7.3--4][3] | Review the destination bead for acceptance report registration | 1 |
| read-by | [agent:bob-cli-s9.19.7.3--6][3] | Inspect coordinator bead for artifact registration targets | 1 |
| read-by | [agent:bob-cli-s9.19.7.3.1.3--2][4] | verify close status and the appended close note rendered | 3 |
| read-by | [agent:bob-cli-s9.19.7.3.1.land][5] | Need latest closeout notes to see whether corrective evidence was appended | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.3.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.3.1.land/README.md

<!-- sase:referenced-by:end -->
