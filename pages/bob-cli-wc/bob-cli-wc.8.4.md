# Bead: bob-cli-wc.8.4 — Bob Mac Capture record\_ref follow-through

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Assignee:** `bob-cli-wc.8.4` · **Size:** medium
**Created:** 2026-12-09 19:32:12 EST · **Closed:** 2026-12-10 00:28:44 EST
**Plan:** [202612/record\_links\_landing\_fixes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_landing_fixes.md)

## Description

mac-record-fixes: in bob-mac-capture, decode the new record_ref group shape, scope the comma restore to record_ref, render bob's links copy and refusal messages, test the A9 input states against real bob fixtures, fix the #hide row hint and the stateless span color, update the docs, and watch exact-SHA macOS CI.

## Notes

[2026-12-10T02:02:37Z · bob-cli-wc.8.4] PROPOSED FOLLOW-UP: Finish existing bob-cli-s2 JSON-output word-budget task — clean-base and current docs-check fail only because docs/reference/json-outputs.md is 6013/6000 words; Mac Capture reference pages now pass.

[2026-12-10T02:02:38Z · bob-cli-wc.8.4] PROPOSED FOLLOW-UP: Fix grammar-48 comma rewrite policy for record-note text — Mac Bob returns alias.id=parent_task for @eat/nagi\n- note , while rewriting to +. Load record policy for this comma rewrite, return record_ref, and restore real-rewrite coverage for one-step undo, empty-list Space/Escape, and the record_ref completion tip. No open duplicate task found; related original contract is bob-cli-wc.5.

[2026-12-10T05:28:44Z · bob-cli-wc.8.4--6] Verified: portable-check passed 3,297 tests with 0 failures (1 skipped). On mac, just bundle passed and typecheck-tests passed all four targets: BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, and RefsCoreTests. Grammar-48 probes measured 6.5–20.8 ms. Exact-SHA macOS CI run 48475346241 passed at snapshot 8ea1cea63a69d014fd3a6dddf41ac358a9320f81; all required macOS 26 SwiftPM steps passed and temporary ref ci/precommit/52f0864c5ee92548d5c876361fb1a2fe was deleted. Preserved both proposed follow-ups: finish bob-cli-s2 JSON-output word-budget work (json-outputs.md at 6013/6000 words while Mac Capture reference pages pass); fix grammar-48 comma rewrite policy for record-note text, return record_ref, and restore one-step undo, empty-list Space/Escape, and completion-tip coverage. Parent epics remain open.

## Dependencies

- **Depends on:** [bob-cli-wc.8.3](bob-cli-wc.8.3.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.4.md) | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@300d694`](https://github.com/bobs-org/bob-mac-capture/commit/300d69452d2522cb726268055c5df58f9c2941b2) | feat(capture): finish record\_ref Mac Capture follow-through | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 21:07:28 EST |
| bob-mac-capture | [`bob-mac-capture@055f3b2`](https://github.com/bobs-org/bob-mac-capture/commit/055f3b215553ebf5c30021fc5fa1b1dd18a69588) | fix(capture): repair Mac record completion gate failures | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 21:54:26 EST |
| bob-mac-capture | [`bob-mac-capture@8e07757`](https://github.com/bobs-org/bob-mac-capture/commit/8e077570baedfdcf99b60f5b50562bf2e1febd6a) | fix(capture): stabilize record\_ref and File-under CI fixtures | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 22:35:19 EST |
| bob-mac-capture | [`bob-mac-capture@2235ea3`](https://github.com/bobs-org/bob-mac-capture/commit/2235ea31ef80f60049f47f9bf2d0d0715746abc7) | test: expose completion context to record-ref test | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 22:52:59 EST |
| bob-mac-capture | [`bob-mac-capture@283a8af`](https://github.com/bobs-org/bob-mac-capture/commit/283a8afc6d393f5c3e9b459dc5b869bee881f2de) | fix(capture): honor Bob route needs for bare @ completion | [bob-cli-wc.8.4](bob-cli-wc.8.4.md) | 2026-12-09 23:43:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.4--1][1] | Need the phase scope, design file, and prior notes while recovering the failed macOS gate | 1 |
| read-by | [agent:bob-cli-wc.8.4--2][1] | Review phase scope and existing follow-up notes while continuing gate repairs | 1 |
| read-by | [agent:bob-cli-wc.8.4--3][1] | Check current task status before continuing its verification | 1 |
| read-by | [agent:bob-cli-wc.8.4--5][1] | Inspect assigned bead scope and its existing follow-up notes after exact-SHA verification failed | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Reread descendant notes for full nested closeout review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Re-read parent and sibling bead notes before deciding nested epic readiness | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
