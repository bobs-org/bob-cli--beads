# Bead: bob-cli-s9.19.3.1.3 — Matched control profile and closeout evidence for bob-cli-s9.19.3

[Bead Pages](../README.md) / [bob-cli-s9.19.3.1](bob-cli-s9.19.3.1.md) / bob-cli-s9.19.3.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.md) · **Assignee:** `bob-cli-s9.19.3.1.3` · **Size:** medium
**Created:** 2026-12-04 12:33:16 EST · **Closed:** 2026-12-04 15:54:04 EST
**Plan:** [202612/burst\_long\_task\_remainder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_long_task_remainder.md)

## Description

burst-acceptance: in bob-plugins, run the matched 5+5 lane-traced background profile of the deployed build against a scratch coordinator-disabled control, rerun the gesture check, register sanitized reports on bob-cli-s9.19.3, and record the result table there.

## Notes

[2026-12-04T20:54:04Z · bob-cli-s9.19.3.1.3--1] Matched 5+5 lane-traced background run done (monitor 2q4vr5xs8x53, athena, input 060dc48b, fixture 2026-12-03, Obsidian 1.15.1, bob 0.6.0). Scratch coordinator-off control vs final bob-plugins 90187e52. Result: 1 of 4 matched_control targets pass. laneLongTaskCount median 10 vs target 0: FAIL; 9 of the 10 are freshness-status-bar (signature pass, see bob-cli-s9.19.3.1.1 note #2). longTaskCount 26 vs control 10: FAIL; the whole gap is idle (startup 7 vs 7). longTaskMaxMs 395 vs control p95 385: FAIL; it is a startup Long Task. idleCpu:bob-ledger-tools -34.4%: PASS. Gesture (1 run): walk 3128.50 ms / 4 Long Tasks (at most 30, so no follow-up), close_task 2536.90 / 7. Result table in bob-cli-s9.19.3 note #4; subsystem follow-ups in notes #5-#9. 8 sanitized reports registered on bob-cli-s9.19.3 (comparison file:explicit:d12f563dbd02d0d257fe8241 / file:explicit:17c29306311995cb6ab77a86). Control worktree removed; bob-plugins checkout clean at 90187e52. bob-cli-s9.19.3 stays open for the land agent.

## Dependencies

- **Depends on:** [bob-cli-s9.19.3.1.1](bob-cli-s9.19.3.1.1.md) ✓ · ⧖ 2026-12-04
- **Depends on:** [bob-cli-s9.19.3.1.2](bob-cli-s9.19.3.1.2.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.3.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.3.1.3.md) | [bob-cli-s9.19.3.1.3](bob-cli-s9.19.3.1.3.md) | 0 |
