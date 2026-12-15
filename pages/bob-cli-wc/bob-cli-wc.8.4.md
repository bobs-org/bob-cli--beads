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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.4--1][1] | Need the phase scope, design file, and prior notes while recovering the failed macOS gate | 1 |
| read-by | [agent:bob-cli-wc.8.4--2][1] | Review phase scope and existing follow-up notes while continuing gate repairs | 1 |
| read-by | [agent:bob-cli-wc.8.4--3][1] | Check current task status before continuing its verification | 1 |
| read-by | [agent:bob-cli-wc.8.4--5][1] | Inspect assigned bead scope and its existing follow-up notes after exact-SHA verification failed | 1 |
| read-by | [agent:bob-cli-wc.8.5.land][2] | Need the child scope and notes for parent readiness recheck | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][3] | Reread descendant notes for full nested closeout review | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][3] | Re-read parent and sibling bead notes before deciding nested epic readiness | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.4.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
