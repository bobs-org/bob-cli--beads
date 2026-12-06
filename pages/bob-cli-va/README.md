# Bead: bob-cli-va — Numbered sections on generated track and subtrack pages

[Bead Pages](../README.md) / bob-cli-va

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.land`
**Created:** 2026-12-06 16:18:37 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/track_section_numbering.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md

<!-- sase:links:end -->

## Description

Track pages of an opted-in Choices field carry prose-style section numbers (1., 3.4) on their generated outline headings, written by bob albums sync and styled like prose's muted hanging numbers, while every other page stays byte-identical.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-va.1](bob-cli-va.1.md) | Parse, validate, fingerprint, report, and update the numbered field key | ◐ in_progress | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-va.2](bob-cli-va.2.md) | Render page-local prose-grammar numbers on numbered-field track pages | ◐ in_progress | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-va.3](bob-cli-va.3.md) | Teach the Track Card model to classify and de-number numbered headings | ◐ in_progress | medium | 2026-12-06 | 1 | 3 |
| [bob-cli-va.4](bob-cli-va.4.md) | Give track section numbers prose's muted hanging look | ◐ in_progress | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-va.5](bob-cli-va.5.md) | Number structured track PDF editions with the same tokens | ◐ in_progress | large | 2026-12-06 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-va: Numbered sections on generated track and subtrack pages [in_progress]"]
    n1["bob-cli-va.1: Parse, validate, fingerprint, report, and update the numbered field key [in_progress]"]
    n2["bob-cli-va.2: Render page-local prose-grammar numbers on numbered-field track pages [in_progress]"]
    n3["bob-cli-va.3: Teach the Track Card model to classify and de-number numbered headings [in_progress]"]
    n4["bob-cli-va.4: Give track section numbers prose's muted hanging look [in_progress]"]
    n5["bob-cli-va.5: Number structured track PDF editions with the same tokens [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n5
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.1/README.md) | [bob-cli-va.1](bob-cli-va.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-va.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.2/README.md) | [bob-cli-va.2](bob-cli-va.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-va.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.3.md) | [bob-cli-va.3](bob-cli-va.3.md) | 3 |
| [bbugyi200.apollo.bob-cli-va.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.4/README.md) | [bob-cli-va.4](bob-cli-va.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-va.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.5/README.md) | [bob-cli-va.5](bob-cli-va.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-va.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-va.land/README.md) | [bob-cli-va](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`62d4efb`](https://github.com/bobs-org/bob-cli/commit/62d4efb59b39b8dacafbe029a89500d1eaba2e50) | docs(memory): define numbered album heading semantics | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:58:24 EST |
| bob-plugins | [`bob-plugins@9dfe01d`](https://github.com/bobs-org/bob-plugins/commit/9dfe01d1e11725987392bd503905fd6231980ff8) | feat(track-card): support gated numbered headings | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 16:59:10 EST |
| bob-cli | [`fba71ef`](https://github.com/bobs-org/bob-cli/commit/fba71ef9bf6e4844e54b7b081a022dd779d7e062) | docs(reference): regenerate numbered track glossary | [bob-cli-va.3](bob-cli-va.3.md) | 2026-12-06 17:18:00 EST |
