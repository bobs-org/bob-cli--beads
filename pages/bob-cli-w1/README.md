# Bead: bob-cli-w1 — Hide #hide note bullets from album tracks and reading editions

[Bead Pages](../README.md) / bob-cli-w1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8n.plan.md) · **Assignee:** `bob-cli-w1.land`
**Created:** 2026-12-08 14:29:05 EST
**Plan:** [202612/hide\_tag\_note\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/hide_tag_note_bullets.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/hide_tag_note_bullets.md

<!-- sase:links:end -->

## Description

A record note bullet tagged #hide stays in its record but drops, with its whole subtree, out of stored album tracks and out of bob ref create album, track, and record editions. Every one of those surfaces says how many notes it hid. `bob ref create --show-hidden` brings back today's output exactly, and bob capture accepts #hide on record note lines.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w1.1](bob-cli-w1.1.md) | Shared hidden-note predicate and subtree pass | ✓ closed | medium | 2026-12-08 | 1 | 0 |
| [bob-cli-w1.2](bob-cli-w1.2.md) | Make the edition omitted line print on every record-bearing edition | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.3](bob-cli-w1.3.md) | Accept #hide on record note lines in bob capture | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w1.4](bob-cli-w1.4.md) | Hide notes in bob ref create editions and add --show-hidden | ◐ in_progress | medium | 2026-12-08 | 1 | 0 |
| [bob-cli-w1.5](bob-cli-w1.5.md) | Carry the hidden-note count into the reference note | ◐ in_progress | small | 2026-12-08 | 1 | 0 |
| [bob-cli-w1.6](bob-cli-w1.6.md) | Hide notes in stored album tracks | ◐ in_progress | medium | 2026-12-08 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w1: Hide #hide note bullets from album tracks and reading editions [in_progress]"]
    n1["bob-cli-w1.1: Shared hidden-note predicate and subtree pass [closed]"]
    n2["bob-cli-w1.2: Make the edition omitted line print on every record-bearing edition [closed]"]
    n3["bob-cli-w1.3: Accept #hide on record note lines in bob capture [closed]"]
    n4["bob-cli-w1.4: Hide notes in bob ref create editions and add --show-hidden [in_progress]"]
    n5["bob-cli-w1.5: Carry the hidden-note count into the reference note [in_progress]"]
    n6["bob-cli-w1.6: Hide notes in stored album tracks [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n4
    n1 -.-> n6
    n2 -.-> n4
    n4 -.-> n5
    n4 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w1.1.md) | [bob-cli-w1.1](bob-cli-w1.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-w1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.2/README.md) | [bob-cli-w1.2](bob-cli-w1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.3/README.md) | [bob-cli-w1.3](bob-cli-w1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-w1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.4/README.md) | [bob-cli-w1.4](bob-cli-w1.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-w1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.5/README.md) | [bob-cli-w1.5](bob-cli-w1.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-w1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.6/README.md) | [bob-cli-w1.6](bob-cli-w1.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-w1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w1.land/README.md) | [bob-cli-w1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9ca9e2e`](https://github.com/bobs-org/bob-cli/commit/9ca9e2e17ab30dfffad65bc3bea9202b4ed7f901) | feat(capture): accept #hide on record note lines | [bob-cli-w1.3](bob-cli-w1.3.md) | 2026-12-08 15:27:12 EST |
| bob-cli | [`64c8199`](https://github.com/bobs-org/bob-cli/commit/64c8199bc34fe703bc14d2a62f3b12b9b3e0b003) | feat(highlights): report bob-omitted independently of bob-stats | [bob-cli-w1.2](bob-cli-w1.2.md) | 2026-12-08 16:26:06 EST |
