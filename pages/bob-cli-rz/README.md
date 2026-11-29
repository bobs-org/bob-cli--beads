# Bead: bob-cli-rz — Cabinet count thresholds and a child-Prose cabinet

[Bead Pages](../README.md) / bob-cli-rz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.land`
**Created:** 2026-11-29 06:21:04 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

## Description

Each property-card cabinet can start open based on how many items it holds, using `{ open_up_to: N }` rules in Bob's config.yml. The rule is decided once per session, so a cabinet never snaps shut while it is being read. Bryan's chezmoi config ships considered defaults. Area, project, and prose cards gain a derived Prose cabinet that lists their direct child prose notes.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-rz.1](bob-cli-rz.1.md) | Trustworthy cabinet counts and the applied.count contract | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-rz.2](bob-cli-rz.2.md) | open\_up\_to grammar and the per-session default latch | ◐ in_progress | medium | 2026-11-29 | 1 | 0 |
| [bob-cli-rz.3](bob-cli-rz.3.md) | Outline router fix and the derived Prose cabinet | ◐ in_progress | medium | 2026-11-29 | 1 | 0 |
| [bob-cli-rz.4](bob-cli-rz.4.md) | Chezmoi defaults, real-Obsidian acceptance, and memory | ◐ in_progress | medium | 2026-11-29 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rz: Cabinet count thresholds and a child-Prose cabinet [in_progress]"]
    n1["bob-cli-rz.1: Trustworthy cabinet counts and the applied.count contract [closed]"]
    n2["bob-cli-rz.2: open_up_to grammar and the per-session default latch [in_progress]"]
    n3["bob-cli-rz.3: Outline router fix and the derived Prose cabinet [in_progress]"]
    n4["bob-cli-rz.4: Chezmoi defaults, real-Obsidian acceptance, and memory [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.1/README.md) | [bob-cli-rz.1](bob-cli-rz.1.md) | 1 |
| [bbugyi200.athena.bob-cli-rz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.2/README.md) | [bob-cli-rz.2](bob-cli-rz.2.md) | 0 |
| [bbugyi200.athena.bob-cli-rz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.3/README.md) | [bob-cli-rz.3](bob-cli-rz.3.md) | 0 |
| [bbugyi200.athena.bob-cli-rz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.4/README.md) | [bob-cli-rz.4](bob-cli-rz.4.md) | 0 |
| [bbugyi200.athena.bob-cli-rz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.land/README.md) | [bob-cli-rz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a89017b`](https://github.com/bobs-org/bob-plugins/commit/a89017b2fca693d123eaf7f4c3c5b33b79d40d5a) | feat(ledger-tools): trustworthy cabinet counts and applied.count | [bob-cli-rz.1](bob-cli-rz.1.md) | 2026-11-29 06:39:55 EST |
