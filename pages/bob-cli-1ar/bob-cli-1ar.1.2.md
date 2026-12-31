# Bead: bob-cli-1ar.1.2 — Split client and lossless draft recovery

[Bead Pages](../README.md) / [bob-cli-1ar.1](bob-cli-1ar.1.md) / bob-cli-1ar.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.2` · **Size:** medium
**Created:** 2026-12-30 01:31:31 EST · **Closed:** 2026-12-30 14:38:53 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

## Description

held-draft: in bob-mac-capture, add the split client and a testable held draft that can rejoin edits safely or preserve both parts through stash and restore.

## Notes

[2026-12-30T16:38:45Z · bob-cli-1ar.1.2--1] PROPOSED FOLLOW-UP: Mac CI run 52779211261 reproduced bob-cli-171 — CaptureRangeSelectionHostedTests.testShiftLeftExtendsRangeWithoutCollapse timed out at line 55 in 12.634 s waiting for a new capture-parse after Shift-Left. The selection assertions passed.

[2026-12-30T16:39:03Z · bob-cli-1ar.1.2--1] PROPOSED FOLLOW-UP: Check the 200 ms sleep in CaptureSeparatorToggleTests.testBlankDraftSlashAsksOldBobAndStaysLiteralWithoutAPicker — Mac CI 52779211261 saw 0 rather than 1 recorded rewrite at line 2112 after the slash parse. The literal text and picker assertions passed. Base 024170fd passed CI 52730163094. The suite already has rewriteWasForwarded for waiting on fake-bob.

[2026-12-30T19:38:53Z · bob-cli-1ar.1.2--3] SASE committed and pushed bob-mac-capture b4a19f1fbc6a6218a92c8e305cae8a24d8f98c6e to master. The 13-file split client, lossless recovery and paired stash patch matches pre-landing snapshot 792b4764 across the rebase. No key or submit changes. Pre-landing run https://github.com/bobs-org/bob-mac-capture/actions/runs/52794155266 passed (91rca5qbspd7). Scripts/macos-ci-check --landed exited 0 (rgfan894evq9). GitHub confirms https://github.com/bobs-org/bob-mac-capture/actions/runs/52811697682 was the push run for b4a19f1f. Both test shards and all required steps passed on both runs. Athena portable-check, hypnos scratch bundle and typecheck-tests, and mounted docs-check with BOB_BIN passed (qk8qz23bmmz7). No Mac checks skipped. Split contract checked against bob-cli 18778a709. Installed bob still lacks capture-split. Reran epic-symbols with no entries.

## Dependencies

- **Depends on:** [bob-cli-1ar.1.1](bob-cli-1ar.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [bob-cli-1ar.1.3](bob-cli-1ar.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.2.md) | [bob-cli-1ar.1.2](bob-cli-1ar.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@b4a19f1`](https://github.com/bobs-org/bob-mac-capture/commit/b4a19f1fbc6a6218a92c8e305cae8a24d8f98c6e) | feat(capture): split a draft and preserve both parts through recovery | [bob-cli-1ar.1.2](bob-cli-1ar.1.2.md) | 2026-12-30 13:19:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.2--2][1] | Recheck assigned held-draft scope and prior evidence before staged landing | 1 |
| read-by | [agent:bob-cli-1ar.1.5][2] | Check completed sibling phase notes and commits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->
