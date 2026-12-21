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

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11y.1](bob-cli-11y.1.md) | bob-cli relation closed scope, vectors, and contract docs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.2](bob-cli-11y.2.md) | Shared JS scope helpers, the (( modal, and api.taskLinks v2 | ✓ closed | medium | 2026-12-21 | 1 | 2 |
| [bob-cli-11y.3](bob-cli-11y.3.md) | Task Card Links to / Linked from scope | ✓ closed | medium | 2026-12-21 | 1 | 2 |
| [bob-cli-11y.4](bob-cli-11y.4.md) | (( LINK band scope for every proseField host | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.5](bob-cli-11y.5.md) | Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-11y.6](bob-cli-11y.6.md) | Unified copy, Closed capsule, and the session snapshot cache | ◐ in_progress | medium | 2026-12-21 | 1 | 0 |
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
    n6["bob-cli-11y.6: Unified copy, Closed capsule, and the session snapshot cache [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-11y.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.2/README.md) | [bob-cli-11y.2](bob-cli-11y.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-11y.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.3/README.md) | [bob-cli-11y.3](bob-cli-11y.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-11y.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.4/README.md) | [bob-cli-11y.4](bob-cli-11y.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.5/README.md) | [bob-cli-11y.5](bob-cli-11y.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md) | [bob-cli-11y.6](bob-cli-11y.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.7/README.md) | [bob-cli-11y.7](bob-cli-11y.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md) | [bob-cli-11y.8](bob-cli-11y.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-11y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.land/README.md) | [bob-cli-11y](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c06fb5b`](https://github.com/bobs-org/bob-cli/commit/c06fb5b2e7037703bce80f2e7e9340f0dcb83007) | feat(capture): order ~ / ~~ -C newest close first with closed fields | [bob-cli-11y.1](bob-cli-11y.1.md) | 2026-12-21 11:26:36 EST |
| bob-cli | [`77ebab7`](https://github.com/bobs-org/bob-cli/commit/77ebab70cf10c1b7f29c26e57c6ced8ce73ee96e) | docs(decisions): record closed task picker scope | [bob-cli-11y.2](bob-cli-11y.2.md) | 2026-12-21 12:13:44 EST |
| bob-plugins | [`bob-plugins@6ff32a9`](https://github.com/bobs-org/bob-plugins/commit/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd) | feat(task-picker)!: add closed scope and taskLinks API v2 | [bob-cli-11y.2](bob-cli-11y.2.md) | 2026-12-21 12:14:20 EST |
| bob-cli | [`10e312a`](https://github.com/bobs-org/bob-cli/commit/10e312a5a9b5a81de1d9b3b01b69eb61ed6d6f49) | docs: document Open and Closed relation picker scope | [bob-cli-11y.3](bob-cli-11y.3.md) | 2026-12-21 13:05:28 EST |
| bob-plugins | [`bob-plugins@36acd18`](https://github.com/bobs-org/bob-plugins/commit/36acd181e31a218b3dadb72b1f0d1240ab2b9cff) | feat(navigation): add Open and Closed relation picker scope | [bob-cli-11y.3](bob-cli-11y.3.md) | 2026-12-21 13:06:04 EST |
| bob-plugins | [`bob-plugins@f146a96`](https://github.com/bobs-org/bob-plugins/commit/f146a96bcc95d00dcc3736610d1fd66dcd1b9ff1) | feat(prose-tasks): add per-token Open/Closed scope to (( LINK band | [bob-cli-11y.4](bob-cli-11y.4.md) | 2026-12-21 13:29:17 EST |
