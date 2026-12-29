# Bead: bob-cli-19o.1.1 — bob reads the vault root's file name from config

[Bead Pages](../README.md) / [bob-cli-19o.1](bob-cli-19o.1.md) / bob-cli-19o.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19o--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.md) · **Assignee:** `bob-cli-19o.1.1` · **Size:** medium
**Created:** 2026-12-28 16:18:15 EST · **Closed:** 2026-12-28 21:45:25 EST
**Plan:** [202612/vault\_root\_named\_life.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_named_life.md)

## Description

cli-name: resolve `vault.root_file` in bob-cli, key three caches by the name, rehearse host mismatches and add a host probe.

## Notes

[2026-12-29T01:28:24Z · bob-cli-19o.1.1--2] HANDOFF: cli-name (bob-cli-19o.1.1) verification and cutover rehearsal summary.

1. Two-direction config-mismatch rehearsal (tests/cli/vault_root_file.rs):
   Rehearsed both vault=life/config=root and vault=root/config=life with both root album schemas (values: area and values: root), automatic walks whose root_default order differs from title order, and a Choices track.
   - bob albums sync -d -f json: 0 index edits, 0 track writes, 0 track removals (tracks.state="held"), and 6 walk edits across the 2 three-record root albums reordering to title order because walk_by_origin=root_default is lost during mismatch.
   - bob capture -d: refuses both values: area and values: root record captures with exit 2 (album_schema_invalid).
   - Restoring config agreement returns cleanly to the matched control plans.

2. Live vault-root-file host probe (scripts/dev/bob-host-currency):
   - Candidate local-install/bob: PASS (root.path=life.md, counts.top_level=1).
   - Pre-change installed bob (0.10.0+334.g34d1ae7): FAIL (expected).

3. A/B bench_capture vs installed bob (decisions:capture-keystrokes-have-latency-budgets, <=20% p95 gate):
   - Initial 16-lane sequential A/B on temp clone of ~/bob (runs=10, warmup=2, low-RSS LTO=off CODEGEN_UNITS=32): 13/16 lanes passed immediately (parse-plain +1.6%, parse-typed -1.8%, parse-link -8.3%, complete-hash +14.5%, complete-eq -35.9%, complete-colon -7.7%, complete-slash -3.9%, complete-at -12.6%, dry-run-routed +19.1%, dry-run-start +15.9%, dry-run-link +0.5%, capture-targets -19.0%, parse-after-commit +17.6%; +35 stdout bytes on parse-* are from master spelling.words already landed after installed 34d1ae7).
   - Randomized interleaved A/B re-bench (runs=25, warmup=3, default local-install profile vs installed bob + baseline control copy, clean temp clone of ~/bob) on the 3 noisy + 2 borderline lanes: INTERLEAVED_GATE=PASS, byte-identical stdout across all 5 lanes:
     complete-plus p50 387.9->379.9ms (-2.0%), p95 451.1->436.2ms (-3.3%, ctrl -5.7%);
     dry-run-plain p50 33.3->30.0ms (-10.0%), p95 47.4->40.0ms (-15.6%, ctrl -10.9%);
     dry-run-routed p50 71.8->64.8ms (-9.7%), p95 82.8->81.9ms (-1.1%, ctrl -4.7%);
     dry-run-typed p50 69.5->63.7ms (-8.4%), p95 89.5->77.6ms (-13.3%, ctrl -5.6%);
     dry-run-start p50 136.2->118.3ms (-13.1%), p95 173.3->193.9ms (+11.9%, ctrl -9.7%).
   - All 16 lanes clear the 20% p95 budget gate.

4. Docs gates (bob-docs):
   - Passed: gen --check (up to date), lint (0 errors, 3 pre-existing word-budget warnings), strict Zensical build (no issues), edit-links (321 OK), search-smoke (150 OK), tutorial (passed), media --check (byte-stable), pytest tools/docs/tests (449 passed, 1 skipped for absent --group fonts).
   - Cross-repo skew note: published URLs / offline links (127,024 OK, 1 error) flagged only target/docs/docs/reference/plugins/agent-log.md:8 -> https://bobs-org.github.io/task-anatomy/#agent-log, caused by mounted bob-plugins master (ff156faa) referencing #agent-log already landed on bob-cli origin/master (a754ce9f0/1e51de276) after this workspace base (512bc9be9). Earlier run prior to bob-plugins update passed 330 pages / 126,016 links cleanly.

5. Acceptance self-tests, packaging, and script/release-tool suites:
   - scripts/dev/highlights_coordination_acceptance --self-test: 13/13 checks passed.
   - scripts/dev/ref_agent_acceptance --self-test: 6/6 passed, 0 skipped.
   - package_check.py --no-verify: passed.
   - Script/release-tool suites: test_bob_host_currency.py (16/16), test_bench_capture.py (26/26), just check-release-tools (148/148), Python script/CI/install suites (452/452), and shell syntax/migration/gate tests passed.

[2026-12-29T02:45:25Z · bob-cli-19o.1.1--2] Verified cli-name phase: sase tool run check (ToolRun 39cb4cf653b31bcbd5722c9855d2e277) succeeded with exit 0 (cargo fmt, cargo clippy --workspace --all-targets --all-features, and full cargo test --workspace --no-fail-fast: 11,612 unit + 6,103 cli + all integration suites passed, 0 failed); live vault-root-file host probe passed on candidate local-install/bob and failed as expected on pre-change installed bob; all 16 bench_capture lanes cleared the <=20% p95 gate (13/16 initial + 5/5 randomized interleaved A/B re-bench with baseline control copy, INTERLEAVED_GATE=PASS); two-direction config-mismatch rehearsal, bob-docs gates (lint/gen/build/edit-links/search-smoke/tutorial/media/449 pytest, noting unrelated bob-plugins agent-log.md skew), acceptance self-tests (13/13 + 6/6), package_check --no-verify, and script/release-tool suites all passed. Full details recorded in HANDOFF note on bob-cli-19o.1.1.

## Dependencies

- **Blocks:** [bob-cli-19o.1.3](bob-cli-19o.1.3.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19o.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.1.md) | [bob-cli-19o.1.1](bob-cli-19o.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`adea154`](https://github.com/bobs-org/bob-cli/commit/adea15469193ddec64289b8237d80e004b7e7cd9) | feat(vault): let config name the vault root note | [bob-cli-19o.1.1](bob-cli-19o.1.1.md) | 2026-12-28 21:47:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19o.1.1--2][1] | Inspect existing notes and details on bob-cli-19o.1.1 before recording HANDOFF note | 1 |
| read-by | [agent:bob-cli-19o.1.2][2] | Need phase 1 status and verification notes to align with phase 2 | 1 |
| read-by | [agent:bob-cli-19o.1.3--4][3] | Get landed cli-name commit SHA for decision record citations | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19o.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19o.1.3.md

<!-- sase:referenced-by:end -->
