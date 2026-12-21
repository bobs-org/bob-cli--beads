# Bead: bob-cli-11y — Open by default, Closed on ⌘X: one scope contract for every Bob task picker

[Bead Pages](../README.md) / bob-cli-11y

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.land`
**Created:** 2026-12-21 10:35:44 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_picker_closed_scope.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md

<!-- sase:links:end -->

## Description

Every closed-capable Bob task picker in Obsidian and Mac Capture opens on open tasks only and switches to newest-first closed history (Done, Cancelled, done/) with one ⌘X / Mod+X. Pickers never merge history in silently, every surface uses the same copy and visual cue, and the verified `~~` / relation scope bugs are fixed.

## Notes

[2026-12-21T19:10:40Z · bob-cli-11z--esc_2288998b] DISCOVERED ISSUE: bob-mac-capture master is red on macOS CI from bob-cli-11y.5 (febc9e01), which landed with no macOS run: its master run 50854983616 was cancelled before any step (no runner). The next master run, 50862267154 on a4b7b2e0 (febc9e01 + bob-cli-11z's hotkey change), fails Test with 5 failures in 3 tests: CapturePickerDesignTests.testKeyHintsDocumentPickerKeyboardContract (:402, hints now include ⌘X where the test expects [↑↓ ↩ ⌃↩ ~ ⌘↩ esc]); CaptureWikilinkTaskPanelTests.testAnOpenFilterMissSendsNoClosedTasksRequest (:804/:808, statusText 'No matches' vs 'No open tasks match “footprint”'); CaptureWikilinkTaskPanelTests.testClosedFilterMissOffersShowOpen (:861/:865, 'No matches' vs 'No closed tasks match “zzz-no-such-task”'). Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall were skipped. Attribution: the same bob-cli-11z diff on e706c641 (pre-febc9e01) is fully green in run https://github.com/bobs-org/bob-mac-capture/actions/runs/50869309454. A bob-cli-11y.6 gate snapshot (ci/precommit/ce1fda36…, based on febc9e01) is already editing both test files; whoever lands next must watch master to green. Failing run: https://github.com/bobs-org/bob-mac-capture/actions/runs/50862267154

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11y.1](bob-cli-11y.1.md) | bob-cli relation closed scope, vectors, and contract docs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.2](bob-cli-11y.2.md) | Shared JS scope helpers, the (( modal, and api.taskLinks v2 | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-11y.3](bob-cli-11y.3.md) | Task Card Links to / Linked from scope | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-11y.4](bob-cli-11y.4.md) | (( LINK band scope for every proseField host | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [bob-cli-11y.5](bob-cli-11y.5.md) | Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.6](bob-cli-11y.6.md) | Unified copy, Closed capsule, and the session snapshot cache | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.7](bob-cli-11y.7.md) | Pull-In reason (( band: Open by default, ⌘X for Closed | ◐ in_progress | small | 2026-12-21 | 1 | 0 |
| [bob-cli-11y.8](bob-cli-11y.8.md) | Cross-surface copy and docs reconciliation | ◐ in_progress | small | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11y: Open by default, Closed on ⌘X: one scope contract for every Bob task picker [in_progress]"]
    n1["bob-cli-11y.1: bob-cli relation closed scope, vectors, and contract docs [closed]"]
    n2["bob-cli-11y.2: Shared JS scope helpers, the (( modal, and api.taskLinks v2 [closed]"]
    n3["bob-cli-11y.3: Task Card Links to / Linked from scope [closed]"]
    n4["bob-cli-11y.4: (( LINK band scope for every proseField host [closed]"]
    n5["bob-cli-11y.5: Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed [closed]"]
    n6["bob-cli-11y.6: Unified copy, Closed capsule, and the session snapshot cache [closed]"]
    n7["bob-cli-11y.7: Pull-In reason (( band: Open by default, ⌘X for Closed [in_progress]"]
    n8["bob-cli-11y.8: Cross-surface copy and docs reconciliation [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n8
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.1/README.md) | [bob-cli-11y.1](bob-cli-11y.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.2/README.md) | [bob-cli-11y.2](bob-cli-11y.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.3/README.md) | [bob-cli-11y.3](bob-cli-11y.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.4/README.md) | [bob-cli-11y.4](bob-cli-11y.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.5/README.md) | [bob-cli-11y.5](bob-cli-11y.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md) | [bob-cli-11y.6](bob-cli-11y.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.7/README.md) | [bob-cli-11y.7](bob-cli-11y.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md) | [bob-cli-11y.8](bob-cli-11y.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.land/README.md) | [bob-cli-11y](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c06fb5b`](https://github.com/bobs-org/bob-cli/commit/c06fb5b2e7037703bce80f2e7e9340f0dcb83007) | feat(capture): order ~ / ~~ -C newest close first with closed fields | [bob-cli-11y.1](bob-cli-11y.1.md) | 2026-12-21 11:26:36 EST |
| bob-mac-capture | [`bob-mac-capture@febc9e0`](https://github.com/bobs-org/bob-mac-capture/commit/febc9e01be09696ede3a5bb2ef0a5cd89b14b978) | feat(capture): share strict Cmd+X scope contract across ~ and ~~ pickers | [bob-cli-11y.5](bob-cli-11y.5.md) | 2026-12-21 12:11:59 EST |
| bob-mac-capture | [`bob-mac-capture@a830ce4`](https://github.com/bobs-org/bob-mac-capture/commit/a830ce43a1b5d5e62e4b67fc8cfb5534c72cf4d8) | feat(capture): present Closed/Open picker chrome with a session snapshot cache | [bob-cli-11y.6](bob-cli-11y.6.md) | 2026-12-21 14:54:48 EST |
