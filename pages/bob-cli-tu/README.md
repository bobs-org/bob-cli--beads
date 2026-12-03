# Bead: bob-cli-tu — Stamped record notes

[Bead Pages](../README.md) / bob-cli-tu

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jo](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jo.md) · **Assignee:** `bob-cli-tu.land`
**Created:** 2026-12-03 13:32:02 EST
**Plan:** [202612/stamped\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/stamped_record_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/stamped_record_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/stamped_record_notes.md

<!-- sase:links:end -->

## Description

Every first-level `## Notes` bullet in a `dated_notes: true` album reads `*YYYY-MM-DD HH:MM* — body`. New notes carry the minute they were written, every existing note in the vault carries a `00:00` stamp, the stamp renders in italics everywhere Bryan reads a record, and the vault keeps itself in that shape.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tu.1](bob-cli-tu.1.md) | Minute stamps in the record-note writers | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tu.2](bob-cli-tu.2.md) | bob records tidy restamps date-colon notes | ◐ in_progress | medium | 2026-12-03 | 1 | 4 |
| [bob-cli-tu.3](bob-cli-tu.3.md) | One-time vault migration | ◐ in_progress | small | 2026-12-03 | 1 | 0 |
| [bob-cli-tu.4](bob-cli-tu.4.md) | Italic stamps in Mac Capture record previews | ◐ in_progress | small | 2026-12-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tu: Stamped record notes [in_progress]"]
    n1["bob-cli-tu.1: Minute stamps in the record-note writers [closed]"]
    n2["bob-cli-tu.2: bob records tidy restamps date-colon notes [in_progress]"]
    n3["bob-cli-tu.3: One-time vault migration [in_progress]"]
    n4["bob-cli-tu.4: Italic stamps in Mac Capture record previews [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n4
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tu.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.1/README.md) | [bob-cli-tu.1](bob-cli-tu.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tu.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tu.2.md) | [bob-cli-tu.2](bob-cli-tu.2.md) | 4 |
| [bbugyi200.athena.bob-cli-tu.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.3/README.md) | [bob-cli-tu.3](bob-cli-tu.3.md) | 0 |
| [bbugyi200.athena.bob-cli-tu.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-tu.4.md) | [bob-cli-tu.4](bob-cli-tu.4.md) | 0 |
| [bbugyi200.athena.bob-cli-tu.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md) | [bob-cli-tu](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d127f55`](https://github.com/bobs-org/bob-cli/commit/d127f550af7e5504a257532d88b36bbda4a58594) | feat(records)!: shared note stamp writer with backdate support | [bob-cli-tu.1](bob-cli-tu.1.md) | 2026-12-03 14:49:28 EST |
| bob-cli | [`3d1908e`](https://github.com/bobs-org/bob-cli/commit/3d1908e6fad4bfd92e83a79b440a693e3e088235) | feat(records): tidy restamps date-colon notes | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:25:18 EST |
| bob-cli | [`1d4b7e0`](https://github.com/bobs-org/bob-cli/commit/1d4b7e0d09c49a8a253dfb9b3c8a93884ef28805) | test(records): assert restamp diff bullet prefixes | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:36:24 EST |
| bob-cli | [`369985d`](https://github.com/bobs-org/bob-cli/commit/369985d592612595a4bda528ed954ba30c5938e7) | test(records): trim tidy commit subject output | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 15:50:45 EST |
| bob-cli | [`4840038`](https://github.com/bobs-org/bob-cli/commit/48400385ccca455f3d23aeeb147961a6d321f850) | fix(check): clear clippy blockers and align nightly assertions | [bob-cli-tu.2](bob-cli-tu.2.md) | 2026-12-03 16:31:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tu.1][1] | Need epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.1/README.md

<!-- sase:referenced-by:end -->
