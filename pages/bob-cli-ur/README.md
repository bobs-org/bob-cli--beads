# Bead: bob-cli-ur — Described album fields: every field says what belongs in it

[Bead Pages](../README.md) / bob-cli-ur

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ht](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ht.md) · **Assignee:** `bob-cli-ur.land`
**Created:** 2026-12-06 03:36:48 EST
**Plan:** [202612/described\_album\_fields.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/described_album_fields.md)

## Description

Every new album field is born with a one-sentence description of what belongs in it and how to decide it; legacy gaps warn without ever holding an album; every surface that asks someone to fill or read a field shows that sentence; and all 44 live fields in the vault are described.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ur.1](bob-cli-ur.1.md) | bob-cli: field.add carries a description, legacy gaps warn, menus and records show say it | ◐ in_progress | medium | 2026-12-06 | 0 | 0 |
| [bob-cli-ur.2](bob-cli-ur.2.md) | bob-plugins: field descriptions on every read surface | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-ur.3](bob-cli-ur.3.md) | Schema Card authoring, then bob requires a description on every new field | ◐ in_progress | medium | 2026-12-06 | 0 | 0 |
| [bob-cli-ur.4](bob-cli-ur.4.md) | Bob Mac Capture: the field list and every active field show their rule | ◐ in_progress | medium | 2026-12-06 | 0 | 0 |
| [bob-cli-ur.5](bob-cli-ur.5.md) | Describe the vault's 40 remaining fields and accept every surface | ◐ in_progress | medium | 2026-12-06 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ur: Described album fields: every field says what belongs in it [in_progress]"]
    n1["bob-cli-ur.1: bob-cli: field.add carries a description, legacy gaps warn, menus and records show say it [in_progress]"]
    n2["bob-cli-ur.2: bob-plugins: field descriptions on every read surface [closed]"]
    n3["bob-cli-ur.3: Schema Card authoring, then bob requires a description on every new field [in_progress]"]
    n4["bob-cli-ur.4: Bob Mac Capture: the field list and every active field show their rule [in_progress]"]
    n5["bob-cli-ur.5: Describe the vault's 40 remaining fields and accept every surface [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-ur.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-ur.2/README.md) | [bob-cli-ur.2](bob-cli-ur.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@189250b`](https://github.com/bobs-org/bob-plugins/commit/189250b90229e686f66b6411285073a175155537) | feat(bob-ledger-tools): paint field descriptions on every read surface | [bob-cli-ur.2](bob-cli-ur.2.md) | 2026-12-06 04:10:06 EST |
