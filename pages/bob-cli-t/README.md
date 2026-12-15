# Bead: bob-cli-t — Multi-item capture for Bob Mac Capture

[Bead Pages](../README.md) / bob-cli-t

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.024.w1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.024.w1.md) · **Assignee:** `bob-cli-t.land`
**Created:** 2026-08-15 09:47:49 EDT · **Closed:** 2026-08-15 13:46:29 EDT
**Plan:** [202608/multi\_capture.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/multi_capture.md)

## Previously Closed

> ↺ Closed 2026-08-15T17:12:46Z · canceled
>
> The bob-cli-t.4.3 sase agent should have close this.
>
> Reopened 2026-08-15T17:45:46Z by `sase bead open`

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/multi_capture.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/multi_capture.md

<!-- sase:links:end -->

## Description

One Bob Mac Capture draft atomically captures every blank-line-separated task or note, with intuitive native editing, complete preview and notification feedback, and backward-compatible Bob protocols.

## Notes

[2026-08-15T15:29:17Z · bob-cli-t.land] DISCOVERED ISSUE: Concurrent epic bob-cli-u landed bob-cli commit 2037307 and bob-mac-capture commit dff08a7 after bob-cli-t began. The implementations preserve Bob current item-aware completion and the mac model stores draft-global replacement ranges, but neither repository has focused coverage for --all-tasks missing-ID completion in a later batch item or for the Add block ID prompt replacing only that later item while preserving the earlier draft and rerunning one-process aggregate preview. Add this cross-feature regression coverage and fix any behavior it exposes before landing bob-cli-t.

[2026-08-15T16:09:04Z · bob-cli-t.4.3] VERIFICATION: bob-cli 3beae5b was fetched at origin/master and verified with just all passing plus scratch-vault manual checks for capture-parse single/two-item UTF-8 and nested authored bullets, capture-complete --all-tasks in a later batch item with draft-global range and separator cursor, and capture --dry-run --format json single/two-item output. bob-mac-capture a9ffab9 was fetched at origin/master after reviewing newer integration commits 3d65b05, a1ae3fd, fc1c16b, 49f0037, db0460d, d877624, and a9ffab9; local git diff --check, bash -n Tests/Fixtures/fake-bob, swift build --target CaptureCore, and swift build --target CaptureCoreTests passed on Linux. Exact-head macOS 26 CI run 31894453684 passed Show toolchain, Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall: https://github.com/bobs-org/bob-mac-capture/actions/runs/31894453684. bob-cli-x was closed with that evidence. Existing unrelated bob-cli-v Clippy and bob-cli-w Sendable warning work remains deferred. Signed installed-app interactive UI and notification matrix could not be directly exercised from this Linux agent; a PROPOSED FOLLOW-UP was recorded on bob-cli-t.4.3 for owner-assisted manual execution.

[2026-08-15T17:46:29Z · 02j] Corrective nested parent handoff repair: after reopening the earlier canceled close, rechecked bob-cli-t.1-.3 and nested epic bob-cli-t.4 are closed done, with bob-cli-t.4.5 also closed done below it. The multi_capture.md plan is marked done; bob-cli has no just symvision recipe; unrelated follow-ups remain as separate ready tasks bob-cli-v, bob-cli-w, and bob-cli-y. Closing bob-cli-t normally with resolution done and no force.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-t.1](bob-cli-t.1.md) | Add Bob's batch grammar, protocol, and atomic transaction | ✓ closed | medium | 2026-08-15 | 1 | 1 |
| [bob-cli-t.2](bob-cli-t.2.md) | Integrate batch results and native editor behavior in the mac app | ✓ closed | medium | 2026-08-15 | 1 | 1 |
| [bob-cli-t.3](bob-cli-t.3.md) | Deliver complete, polished single and batch notifications | ✓ closed | small | 2026-08-15 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-t: Multi-item capture for Bob Mac Capture [closed]"]
    n1["bob-cli-t.1: Add Bob's batch grammar, protocol, and atomic transaction [closed]"]
    n2["bob-cli-t.2: Integrate batch results and native editor behavior in the mac app [closed]"]
    n3["bob-cli-t.3: Deliver complete, polished single and batch notifications [closed]"]
    n4["bob-cli-t.4: Finish and land multi-item capture [closed]"]
    n5["bob-cli-t.4.1: Restore the macOS test and release pipeline [closed]"]
    n6["bob-cli-t.4.2: Integrate later-item task-ID assignment with batch capture [closed]"]
    n7["bob-cli-t.4.3: Validate the integrated CLI and installed macOS experience [closed]"]
    n8["bob-cli-t.4.4: Close bob-cli-t and clean its expired symbol allowances [closed]"]
    n9["bob-cli-t.4.5: Complete the multi-item capture landing [closed]"]
    n10["bob-cli-t.4.5.1: Validate the latest macOS integration tip [closed]"]
    n11["bob-cli-t.4.5.2: Exercise the signed installed-app batch experience [closed]"]
    n12["bob-cli-t.4.5.3: Close bob-cli-t.4 and finish its landing artifacts [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n4 --> n9
    n9 --> n10
    n9 --> n11
    n9 --> n12
    n1 -.-> n2
    n2 -.-> n3
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n8
    n10 -.-> n11
    n11 -.-> n12
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.1/README.md) | [bob-cli-t.1](bob-cli-t.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.2/README.md) | [bob-cli-t.2](bob-cli-t.2.md) | 1 |
| [bbugyi200.athena.bob-cli-t.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.3/README.md) | [bob-cli-t.3](bob-cli-t.3.md) | 1 |
| [bbugyi200.athena.bob-cli-t.4.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.4.1/README.md) | [bob-cli-t.4.1](bob-cli-t.4.1.md) | 1 |
| [bbugyi200.athena.bob-cli-t.4.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.4.2/README.md) | [bob-cli-t.4.2](bob-cli-t.4.2.md) | 2 |
| [bbugyi200.athena.bob-cli-t.4.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t.4.3/README.md) | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 4 |
| [bbugyi200.athena.bob-cli-t.4.5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t.4.5.2.md) | [bob-cli-t.4.5.2](bob-cli-t.4.5.2.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a8c9ad8`](https://github.com/bobs-org/bob-cli/commit/a8c9ad8e8909008a64a1929e97fb831ce7339a69) | feat(capture)!: add atomic batch capture support | [bob-cli-t.1](bob-cli-t.1.md) | 2026-08-15 10:17:05 EDT |
| bob-mac-capture | [`bob-mac-capture@4c22525`](https://github.com/bobs-org/bob-mac-capture/commit/4c2252578bc1c18b629ce369de8d71c2f32d0a5e) | feat: integrate batch capture results in mac app | [bob-cli-t.2](bob-cli-t.2.md) | 2026-08-15 10:44:23 EDT |
| bob-mac-capture | [`bob-mac-capture@c95ba0e`](https://github.com/bobs-org/bob-mac-capture/commit/c95ba0e34b4a63b8c5223f02a2d9983b8253c0ae) | feat: polish batch capture notifications | [bob-cli-t.3](bob-cli-t.3.md) | 2026-08-15 11:18:13 EDT |
| bob-mac-capture | [`bob-mac-capture@fc1c16b`](https://github.com/bobs-org/bob-mac-capture/commit/fc1c16b1aa8ab0f47069eb6c8c5fe0e8398c15a4) | fix: expose pure indentation resolver off main actor | [bob-cli-t.4.1](bob-cli-t.4.1.md) | 2026-08-15 11:37:29 EDT |
| bob-cli | [`3beae5b`](https://github.com/bobs-org/bob-cli/commit/3beae5bf7ee67486d0c721e8beaf92f57847e5d8) | test: cover all-task completion ranges in later batch items | [bob-cli-t.4.2](bob-cli-t.4.2.md) | 2026-08-15 11:47:01 EDT |
| bob-mac-capture | [`bob-mac-capture@49f0037`](https://github.com/bobs-org/bob-mac-capture/commit/49f0037c25038ec44641aab4d6de4229322fab83) | test: cover later batch task ID assignment | [bob-cli-t.4.2](bob-cli-t.4.2.md) | 2026-08-15 11:47:46 EDT |
| bob-mac-capture | [`bob-mac-capture@181a644`](https://github.com/bobs-org/bob-mac-capture/commit/181a64459e96d0be332a58422ff724fa2710ad78) | test: stabilize later batch task completion fixture | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 11:55:29 EDT |
| bob-mac-capture | [`bob-mac-capture@db0460d`](https://github.com/bobs-org/bob-mac-capture/commit/db0460deb89b1b255c29304c045ac4321ad61d2f) | fix: keep task ID route completion cached | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 11:58:22 EDT |
| bob-mac-capture | [`bob-mac-capture@d877624`](https://github.com/bobs-org/bob-mac-capture/commit/d877624ae2e31588600f0217afd1a9307b2b2490) | test: assert later batch live preview state | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 12:00:33 EDT |
| bob-mac-capture | [`bob-mac-capture@a9ffab9`](https://github.com/bobs-org/bob-mac-capture/commit/a9ffab93c260efa684bafed26bf9dbf4b48ca280) | test: avoid brittle unicode argv record matching | [bob-cli-t.4.3](bob-cli-t.4.3.md) | 2026-08-15 12:03:22 EDT |
