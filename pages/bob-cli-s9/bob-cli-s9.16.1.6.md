# Bead: bob-cli-s9.16.1.6 — Verify integrated gesture correctness and performance

[Bead Pages](../README.md) / [bob-cli-s9.16.1](bob-cli-s9.16.1.md) / bob-cli-s9.16.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.16](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.md) · **Assignee:** `bob-cli-s9.16.1.6` · **Size:** medium
**Created:** 2026-12-01 16:45:28 EST · **Closed:** 2026-12-01 23:46:15 EST
**Plan:** [202612/dependency\_gestures\_incremental\_freshness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/dependency_gestures_incremental_freshness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1a1ea92d2e685f04f9c442db | attached via sase artifact create --bead |
| related | file:explicit:20cd9aac7d6a24799aea2964 | attached via sase artifact create --bead |
| related | file:explicit:2c2a4bfa19aeefeadb88e066 | attached via sase artifact create --bead |
| related | file:explicit:2d1dc9a3b8a294eb3ffc87ed | attached via sase artifact create --bead |
| related | file:explicit:746e6cf78bdbe31a8681e000 | attached via sase artifact create --bead |
| related | file:explicit:88a683f70055bb6947ea6f97 | attached via sase artifact create --bead |
| related | file:explicit:c4f5ee1676e1d636dbd007cb | attached via sase artifact create --bead |
| related | file:explicit:e3b0fb77e1a396669c7d7c69 | attached via sase artifact create --bead |
| related | file:explicit:e92356ea51af7465e856e43a | attached via sase artifact create --bead |
| related | file:explicit:eee59c092a590d731dc49026 | attached via sase artifact create --bead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

evidence: run integrated gates, compare the real-Obsidian dependency profile and work counts against baseline, deploy, and prepare closure evidence for the child epic land agent.

## Notes

[2026-12-02T04:45:55Z · bob-cli-s9.16.1.6--1] Frozen-input A/B on athena (monitor 3ka6whwhmbqd, 1h9m52s, exit 0). Compare final SHA 4f3e79eb17b1fb6ecec821b8d78ae2c355b612b0 against replay at worktree 03c68bbeaf94b0f3d94d561b2d692fe5796ea6fd, not live-vault file:explicit:00c62ee790e682325335d42e. Baseline pluginSourceSha was unknown (detached worktree); managed main.js hashes matched 03c68bbe: bob-navigation-hotkeys 02d36bec4edac49fe0a3e200825d33e5252ed8a4c74bb37aa84028d340617164, task-status-cycler 2fcbe80e7e1c2194350ebdb9153aa850e13ed7470b5be6428cbb4a66114b0e08, bob-ledger-tools 6aa50a0a9ecbe729d056bfa6db3791cdab13c67799fac8413737ad26eed741b0. Fingerprints matched: input 0efde6f1b4ebe686223d1aa232f3bf1e8198b19d5b4dd3c16f35ff9efcd49ca4, sourceConfiguration f415b0a2ebfc8d5a9b9e5641d109af51beae00fa71f1c6f05d9e874562a7469d, configuration d2360a94004835f547df172da5c54d1685a3e7595c16eb79c94b8c72880bd485, profileFixture 7bbf5d6b5763fdb0c11990cc0ca909ca738d38305d56794bbc49eac61dcdd7cb. sourceChangedDuringProfile=false both runs; Dataview pills on; gestureCoverage completed; 7657 markdown files / 32928205 bytes; private snapshot discarded.

argv synthetic: node scripts/dependency-gestures-incremental-benchmark.cjs --samples 10 --output <out>/synthetic-{baseline,final}.json. argv profile: xvfb-run -a node --experimental-websocket scripts/obsidian-perf.cjs --scenario all-enabled --fixture-date 2026-12-01 --vault <private-snapshot>/vault --executable <obsidian-executable> --bob-binary <bob-binary> --runs 10 --warmups 3 --output <out>/{baseline-replay,final}.json.

Gates: npm run build 0; npm run validate 0; npm test 10986 pass / 5 skip / 0 fail then test:perf 42/42; bob plugins sync --no-pull 0 (0 copied, 34 unchanged). docs:check 1 on bob-cli generated glossary drift (see follow-up). Load before baseline 4.08; before final 2.84. Mac SSH timed out; athena evidence is sufficient. Concurrent live-vault git-sync is unrelated.

dependency_edit first-use 4600.6 -> 5318.5 ms (+15.6%); steady median 4695.1 -> 4016.55 (-14.5%); steady p95 7604.7 -> 14286 (+87.9%). p95 miss is one of ten samples at 14286 ms with a 7850 ms Long Task; next-highest 5633.5 is below baseline p95. First-use Long Tasks 18/3384/max 447 -> 19/4610/max 2221; steady 171/40193/max 3578 -> 182/40966/max 7850. CPU leaf (operation keys are all-enabled:dependency_edit:…): first-use 5297.2 -> 6346.0 ms, ledger-tools 60.4% -> 33.4% while unknown 27.1% -> 55.8%; steady ledger-tools 55.8% -> 36.1%, unknown 33.7% -> 52.3%. Incomplete: editorExtensions, viewPluginFactory. Did not loosen bundle or CPU budgets.

Synthetic (1200 unrelated notes, 12000 freshness rows): navigation body reads 1203/1203/1203 -> 1202/0/0; cycler stays 1203 (benchmark calls readSuccessorColdDocuments); freshness adapt/eval 12000/48000, 0/0, 12000/48000 -> 12000/12000, 0/0, 80/80. Tightened scripts/test-dependency-gestures-incremental-benchmark.cjs to assert navigation repeatAccess and oneNoteChanges bodyReads.max === 0; isolated rerun passed.

Sanitized artifacts (privacy flags all false): baseline-replay JSON file:explicit:88a683f70055bb6947ea6f97 MD file:explicit:c4f5ee1676e1d636dbd007cb; final JSON file:explicit:2d1dc9a3b8a294eb3ffc87ed MD file:explicit:2c2a4bfa19aeefeadb88e066; synthetic-baseline JSON file:explicit:eee59c092a590d731dc49026 MD file:explicit:746e6cf78bdbe31a8681e000; synthetic-final JSON file:explicit:1a1ea92d2e685f04f9c442db MD file:explicit:20cd9aac7d6a24799aea2964; comparison JSON file:explicit:e92356ea51af7465e856e43a MD file:explicit:e3b0fb77e1a396669c7d7c69.

[2026-12-02T04:46:02Z · bob-cli-s9.16.1.6--1] PROPOSED FOLLOW-UP: bob-cli docs:check generated drift on docs/reference/glossary.md (run just docs-gen) — fails on this clean bob-cli workspace independently of bob-plugins; lint also warns docs/develop/plugins/validation.md over 8000-word develop/ budget at 8548 words

[2026-12-02T04:46:15Z · bob-cli-s9.16.1.6--1] Athena frozen-input A/B vs 03c68bbe (not live vault): fingerprints/hashes/Dataview/source-unchanged/gestureCoverage matched; navigation warm reads 0; freshness repeat 0/0 and one-note 80/80; npm build/test/validate/sync green; docs:check glossary drift recorded as follow-up; dependency_edit median -14.5% but p95 missed from one 14286 ms outlier (7850 ms Long Task). Artifacts on the bead. No leftover --epic-symbol entries. Ancestors left open.

## Dependencies

- **Depends on:** [bob-cli-s9.16.1.3](bob-cli-s9.16.1.3.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.16.1.4](bob-cli-s9.16.1.4.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-s9.16.1.5](bob-cli-s9.16.1.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.16.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md) | [bob-cli-s9.16.1.6](bob-cli-s9.16.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7f8543e`](https://github.com/bobs-org/bob-plugins/commit/7f8543e74f86ea86693cd6310248e9f438805a2d) | test(perf): pin navigation warm inventory to zero body reads | [bob-cli-s9.16.1.6](bob-cli-s9.16.1.6.md) | 2026-12-01 23:47:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.16.1.6--1][1] | Need current notes before publishing evidence | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.16.1.6.md

<!-- sase:referenced-by:end -->
