# Bead: bob-cli-11d — Bob beads become intent-complete, fail-closed mirrors of their Obsidian task

[Bead Pages](../README.md) / bob-cli-11d

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.7d.plan.md) · **Assignee:** `bob-cli-11d.land`
**Created:** 2026-12-20 11:01:38 EST
**Plan:** [202612/bob\_bead\_task\_mirror.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_bead_task_mirror.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/bob_bead_task_mirror.md

<!-- sase:links:end -->

## Description

A bead drafted from a Bob task by dispatch, redo, or claim carries all of the task's authored content: structure, requirements, notes, drawers, checklists, code, links, relations, metadata, and every embedded attachment, video included. Each item is rendered by meaning or shown as a labelled placeholder. Anything the bridge cannot mirror safely holds the request with a typed reason instead of shipping a silent `·`.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11d.1](bob-cli-11d.1.md) | sase-core: ISOBMFF/MP3 classification and the task-attachment import decision | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.2](bob-cli-11d.2.md) | bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11d.3](bob-cli-11d.3.md) | sase: generalized task-attachment import entrypoints | ◐ in_progress | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.4](bob-cli-11d.4.md) | bob-cli: managed relations and guarded --attachment-index export | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [bob-cli-11d.5](bob-cli-11d.5.md) | sase-bob: one canonical fail-closed renderer for every task projection | ✓ closed | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.6](bob-cli-11d.6.md) | sase-bob: attachment lane through the generalized import, audience = bead store | ◐ in_progress | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.7](bob-cli-11d.7.md) | sase-bob: link policy, Related section, locator header, and harvest leak trip | ◐ in_progress | medium | 2026-12-20 | 1 | 0 |
| [bob-cli-11d.8](bob-cli-11d.8.md) | sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs | ◐ in_progress | medium | 2026-12-20 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11d: Bob beads become intent-complete, fail-closed mirrors of their Obsidian task [in_progress]"]
    n1["bob-cli-11d.1: sase-core: ISOBMFF/MP3 classification and the task-attachment import decision [closed]"]
    n2["bob-cli-11d.2: bob-cli: ordered rows, inline parts, attachments, and metadata in agents requests [closed]"]
    n3["bob-cli-11d.3: sase: generalized task-attachment import entrypoints [in_progress]"]
    n4["bob-cli-11d.4: bob-cli: managed relations and guarded --attachment-index export [closed]"]
    n5["bob-cli-11d.5: sase-bob: one canonical fail-closed renderer for every task projection [closed]"]
    n6["bob-cli-11d.6: sase-bob: attachment lane through the generalized import, audience = bead store [in_progress]"]
    n7["bob-cli-11d.7: sase-bob: link policy, Related section, locator header, and harvest leak trip [in_progress]"]
    n8["bob-cli-11d.8: sase-bob: sase bob mirror preview, persisted mirror digest, E2E proofs, and docs [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n2 -.-> n5
    n3 -.-> n6
    n4 -.-> n6
    n4 -.-> n7
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11d.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.1/README.md) | [bob-cli-11d.1](bob-cli-11d.1.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.2/README.md) | [bob-cli-11d.2](bob-cli-11d.2.md) | 1 |
| [bbugyi200.athena.bob-cli-11d.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.3/README.md) | [bob-cli-11d.3](bob-cli-11d.3.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.4/README.md) | [bob-cli-11d.4](bob-cli-11d.4.md) | 1 |
| [bbugyi200.athena.bob-cli-11d.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.5/README.md) | [bob-cli-11d.5](bob-cli-11d.5.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.6/README.md) | [bob-cli-11d.6](bob-cli-11d.6.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.7/README.md) | [bob-cli-11d.7](bob-cli-11d.7.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.8/README.md) | [bob-cli-11d.8](bob-cli-11d.8.md) | 0 |
| [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) | [bob-cli-11d](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`430bab8`](https://github.com/bobs-org/bob-cli/commit/430bab8bbc108860a1dd26825371e88613f1290f) | feat(agents): include ordered task rows, inline parts, attachments and metadata in request snapshots | [bob-cli-11d.2](bob-cli-11d.2.md) | 2026-12-20 11:48:35 EST |
| bob-cli | [`7b267c7`](https://github.com/bobs-org/bob-cli/commit/7b267c781df61e1484c7aa8355056772c42ff187) | feat(agents): report managed task relations and export guarded request attachments | [bob-cli-11d.4](bob-cli-11d.4.md) | 2026-12-20 12:24:52 EST |
