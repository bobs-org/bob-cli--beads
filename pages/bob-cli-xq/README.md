# Bead: bob-cli-xq — Datetime stamps on notes added to existing tasks

[Bead Pages](../README.md) / bob-cli-xq

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1md](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1md.md) · **Assignee:** `bob-cli-xq.land`
**Created:** 2026-12-13 14:53:35 EST
**Plan:** [202612/note\_bullet\_datetimes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/note_bullet_datetimes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md

<!-- sase:links:end -->

## Description

A note bullet added to a task that already exists starts with the minute it was added, as `- *YYYY-MM-DD HH:MM* — text`, whether it comes from capture or from a Bob note gesture in Obsidian. Notes written together with a new task stay plain, and a stamp never leaks into a task title, block ID, or Gmail watch.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xq.1](bob-cli-xq.1.md) | Shared note-stamp grammar and stamp-free splits | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xq.2](bob-cli-xq.2.md) | Capture stamps notes filed under existing tasks | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xq.3](bob-cli-xq.3.md) | Obsidian readers and note gestures | ✓ closed | medium | 2026-12-13 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xq: Datetime stamps on notes added to existing tasks [in_progress]"]
    n1["bob-cli-xq.1: Shared note-stamp grammar and stamp-free splits [closed]"]
    n2["bob-cli-xq.2: Capture stamps notes filed under existing tasks [closed]"]
    n3["bob-cli-xq.3: Obsidian readers and note gestures [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xq.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xq.1.md) | [bob-cli-xq.1](bob-cli-xq.1.md) | 1 |
| [bbugyi200.athena.bob-cli-xq.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.2/README.md) | [bob-cli-xq.2](bob-cli-xq.2.md) | 1 |
| [bbugyi200.athena.bob-cli-xq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md) | [bob-cli-xq.3](bob-cli-xq.3.md) | 0 |
| [bbugyi200.athena.bob-cli-xq.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.land/README.md) | [bob-cli-xq](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2421dbf`](https://github.com/bobs-org/bob-cli/commit/2421dbf2e704ae9aaeea92a56f8a7fd752585a1d) | feat(split): drop the note stamp when a note becomes a task | [bob-cli-xq.1](bob-cli-xq.1.md) | 2026-12-13 15:45:19 EST |
| bob-cli | [`6b4b905`](https://github.com/bobs-org/bob-cli/commit/6b4b9054f77488bf0f49097a70d54920d7938e0b) | feat(capture): stamp notes added to existing tasks | [bob-cli-xq.2](bob-cli-xq.2.md) | 2026-12-13 19:33:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xq.3][1] | Need sibling phase status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.3/README.md

<!-- sase:referenced-by:end -->
