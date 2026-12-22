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

## Notes

[2026-12-21T21:49:36Z · dev-1d.1.land] DISCOVERED ISSUE: dev-1d.1.land reproduced an independent mounted docs lint failure at bob-cli 08889b4e + bob-mac-capture 34b27d18. bob_docs.markdown.count_words on docs/capture-panel.md gives 5939 at 94f719df, 6022 at 20b49106 (bob-cli-121.1 Appearance bullet), still 6022 at HEAD. This exceeds the 6000-word reference cap. Please restore headroom in the panel docs, preserving the new guidance.

[2026-12-21T22:04:25Z · bryanbugyi34@gmail.com] The transparency doesn't look great ATM. I haven't tested the 'peek' functionality yet (its not implemented yet). See the 🔒 20261221\_170214.png screenshot for context. The Epic Lander agent should do his best to fix this before landing.

## Attachments

- 🔒 20261221\_170214.png · image/png · 2880×1740 · 1.62278 MiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-121.1](bob-cli-121.1.md) | Frosted capture panel shell with accessibility fallbacks | ✓ closed | medium | 2026-12-21 | 1 | 3 |
| [bob-cli-121.2](bob-cli-121.2.md) | Hold-Option Peek quasimode | ◐ in_progress | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-121: Capture panel see-through: frost always, Peek on demand [in_progress]"]
    n1["bob-cli-121.1: Frosted capture panel shell with accessibility fallbacks [closed]"]
    n2["bob-cli-121.2: Hold-Option Peek quasimode [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.1.md) | [bob-cli-121.1](bob-cli-121.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-121.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.2.md) | [bob-cli-121.2](bob-cli-121.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-121.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-121.land/README.md) | [bob-cli-121](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@20b4910`](https://github.com/bobs-org/bob-mac-capture/commit/20b491060e7b34feaa0644c1ab014ffc21c58847) | feat(capture): add frosted panel with accessibility fallbacks | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:12:13 EST |
| bob-mac-capture | [`bob-mac-capture@ed34dba`](https://github.com/bobs-org/bob-mac-capture/commit/ed34dbaa543f97ecf1a184576491c48f8eeb938e) | fix(mac): repair capture test target compilation | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:48:34 EST |
| bob-mac-capture | [`bob-mac-capture@7d2ea54`](https://github.com/bobs-org/bob-mac-capture/commit/7d2ea54a59940bdf7c267e17e48388451f1c579b) | test(capture): align closed-scope picker empty states | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 17:44:09 EST |
| bob-mac-capture | [`bob-mac-capture@3954122`](https://github.com/bobs-org/bob-mac-capture/commit/39541229a9072f3c8f73c6925feb337e6d0a48aa) | feat(capture): hold Option to peek behind the panel | [bob-cli-121.2](bob-cli-121.2.md) | 2026-12-21 22:12:28 EST |
