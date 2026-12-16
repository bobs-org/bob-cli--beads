# Bead: bob-cli-z1.4 — The Obsidian renderer

[Bead Pages](../README.md) / [bob-cli-z1](README.md) / bob-cli-z1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.4` · **Size:** medium
**Created:** 2026-12-15 13:16:31 EST · **Closed:** 2026-12-15 16:13:39 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

## Description

req-birth-marks: twin the resolver and vectors in bob-plugins and render the req plus date mark in Live Preview and Reading view with tooltip, state-aware ink, and repair-flag exemption; sync plugins.

## Notes

[2026-12-15T21:13:13Z · bob-cli-z1.4] PROPOSED FOLLOW-UP: bob-plugins perf test "api.taskLinks typed keystrokes p95 takes at most 12 ms" is load-sensitive — failed once at 13.00 ms in a full npm test under load avg ~12, passed in isolation at 8.00 and 7.83 ms; the code path was not touched by z1.4 (scripts/test-block-id-prompt-task-links-api-performance.cjs).

[2026-12-15T21:13:20Z · bob-cli-z1.4] PROPOSED FOLLOW-UP: req mark lead may go stale in Live Preview after editing only the owner task created_at — the incremental date-mark rebuild re-plans changed lines, so the req line tooltip lead ("Nm after the task") refreshes only when that req line rebuilds; consider invalidating visible req rows under an owner whose created_at changed.

[2026-12-15T21:13:27Z · bob-cli-z1.4] PROPOSED FOLLOW-UP: bob-plugins docs/develop/plugin-apis.md is over the develop/ 8000-word warning budget (about 8300 words; it was already over before z1.4 added the reqInstants row) — split or trim it.

[2026-12-15T21:13:39Z · bob-cli-z1.4] bob-plugins: added cycler-owned Rust-exact req birth-minute twin (byte-identical in cycler, nav, Block ID Prompt, ledger-tools) plus byte-copied tests/fixtures/req_instants vectors; RQ twins peel created_at in taskReqKeyText and rows carry createdAt; ledger-tools publishes api.reqInstants v1 (resolve/peel/place/remove/stamp/context/gate). Live Preview and Reading view render the req '+' mark (Added ... · lead after the task) with fold, caret reveal, state-aware resting ink (never strikes on dropped rows), marks-off shows raw Dataview, and repair-flag exemption for valid req fields. Verified: scripts/test-req-instants-twin.cjs runs all RI/RP/RR/RK/RF/RG vectors in every plugin plus copy/fixture sync; scripts/test-ledger-tools-date-marks-reqs.cjs (20 pass) covers tooltip/label grammar, LP fold/reveal, reading view carriers, midnight relabel; full npm test unit 12492 pass/0 fail (one load-sensitive perf test passed on isolated reruns); npm run build/build:check, docs:inventory:check, docs:check pass; block-id-prompt bundle ceiling re-baselined; bob plugins sync deployed. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-z1.2](bob-cli-z1.2.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.5](bob-cli-z1.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [bob-cli-z1.6](bob-cli-z1.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.4/README.md) | [bob-cli-z1.4](bob-cli-z1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0e453ee`](https://github.com/bobs-org/bob-plugins/commit/0e453ee738465bc9f1f90f42bcca62388ad4c616) | feat(reqs): render the req birth-minute date mark and twin its resolver in every plugin | [bob-cli-z1.4](bob-cli-z1.4.md) | 2026-12-15 16:14:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.4][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-z1.5][2] | Check sibling phase notes and status | 1 |
| read-by | [agent:bob-cli-z1.6][3] | See what renderer phase did in bob-plugins (resolver twin names) | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md

<!-- sase:referenced-by:end -->
