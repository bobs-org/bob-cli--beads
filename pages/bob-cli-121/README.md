# Bead: bob-cli-121 — Capture panel see-through: frost always, Peek on demand

[Bead Pages](../README.md) / bob-cli-121

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.land`
**Created:** 2026-12-21 15:29:51 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_see_through_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md

<!-- sase:links:end -->

## Description

The capture panel hides as little of the screen as possible while its contents stay at least as readable as today. A behind-window frost is always on and reverts to opaque under Reduce Transparency. A self-reverting hold-Option Peek makes the page behind readable on demand. Geometry, eye line, hotkeys, focus, and latency budgets are unchanged.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-121.1](bob-cli-121.1.md) | Frosted capture panel shell with accessibility fallbacks | ◐ in_progress | medium | 2026-12-21 | 1 | 2 |
| [bob-cli-121.2](bob-cli-121.2.md) | Hold-Option Peek quasimode | ◐ in_progress | medium | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-121: Capture panel see-through: frost always, Peek on demand [in_progress]"]
    n1["bob-cli-121.1: Frosted capture panel shell with accessibility fallbacks [in_progress]"]
    n2["bob-cli-121.2: Hold-Option Peek quasimode [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.1.md) | [bob-cli-121.1](bob-cli-121.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-121.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-121.2/README.md) | [bob-cli-121.2](bob-cli-121.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-121.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-121.land/README.md) | [bob-cli-121](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@20b4910`](https://github.com/bobs-org/bob-mac-capture/commit/20b491060e7b34feaa0644c1ab014ffc21c58847) | feat(capture): add frosted panel with accessibility fallbacks | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:12:13 EST |
| bob-mac-capture | [`bob-mac-capture@ed34dba`](https://github.com/bobs-org/bob-mac-capture/commit/ed34dbaa543f97ecf1a184576491c48f8eeb938e) | fix(mac): repair capture test target compilation | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:48:34 EST |
