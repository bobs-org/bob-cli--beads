# Bead: bob-cli-125.1.2 — Teach macos-ci-check to retry dead runners and reuse green trees

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.2` · **Size:** medium
**Created:** 2026-12-21 21:02:47 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

gate: give each repo its own check list, retry confirmed runner misses and verify green runs before reusing them.

## Notes

[2026-12-22T02:31:47Z · bob-cli-125.1.2] Implemented, uncommitted until the live gates pass: shared macos-ci-check rewritten in bob-cli and bob-mac-capture (byte-identical, as are the tests), .github/ci-gate.json in each repo encoding today's layout, both docs/develop/ci.md pages. Verified offline: 79 tests pass in both repos; 24 hand mutations of retry/reuse/landed logic are all caught. Verified read-only against GitHub: run 50885618106 attempt 1 classifies as an unverified miss and its annotation confirms it; Mac master afc004b1 matches green precommit 292506c3; nope.yml returns the unregistered path. Added -f/--fresh (not in the plan) because mac-lanes needs two fresh passes on one tree, and reuse would answer the second from the first.

[2026-12-22T02:31:55Z · bob-cli-125.1.2] For mac-lanes and bob-lanes: (1) update .github/ci-gate.json in the same commit as the workflow; unknown keys, empty lists and repeats are refused. (2) Do not run a dependent job (such as the shard check) under always(): when a shard gets no runner it would fail for real and block the retry. (3) After a partial rerun GitHub copies finished siblings into the new attempt with new job IDs but their original startedAt (seen on sase run 50720541770), so freshness is judged by start time. (4) Use --fresh when a second real run of the same files is needed.

[2026-12-22T02:32:04Z · bob-cli-125.1.2] Checks that fail on the clean base too: just docs-check stops at lint because bob-plugins pages bob-ledger-tools.md (6029/6000) and bob-navigation-hotkeys.md (6026/6000) are over budget; the first is tracked by bob-cli-zb, build and links pass. install_ui test_live.py test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter missed a progress frame once under load and passed 2 of 2 reruns alone; phase green already covers it.

## Dependencies

- **Blocks:** [bob-cli-125.1.3](bob-cli-125.1.3.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-125.1.4](bob-cli-125.1.4.md) ◐ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md) | [bob-cli-125.1.2](bob-cli-125.1.2.md) | 0 |
