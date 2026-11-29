# Bead: bob-cli-s1 — Required prose summaries

[Bead Pages](../README.md) / bob-cli-s1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.ge](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.ge.md) · **Assignee:** `bob-cli-s1.land`
**Created:** 2026-11-29 11:53:05 EST
**Plan:** [202611/prose\_summaries.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prose_summaries.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/prose_summaries.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/prose_summaries.md

<!-- sase:links:end -->

## Description

Every prose note carries a one-line `summary:` that bob checks, cards and cabinets show, and conversions preserve. Prose sections can hold an optional one-line summary that renders as a dek under the heading. Extract lifts a section summary into frontmatter, or prompts for one when the section has none. Inline lowers the note's summary back into its section. The vault's existing prose notes all have summaries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s1.1](bob-cli-s1.1.md) | bob summary model, findings, and outline fields | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-s1.2](bob-cli-s1.2.md) | Summaries through extract, inline, and adopt | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-s1.3](bob-cli-s1.3.md) | Bob Prose modals and section deks | ✓ closed | medium | 2026-11-29 | 1 | 2 |
| [bob-cli-s1.4](bob-cli-s1.4.md) | Prose Card, Prose cabinet, and Outline cabinet summaries | ✓ closed | medium | 2026-11-29 | 1 | 1 |
| [bob-cli-s1.5](bob-cli-s1.5.md) | Summaries for the vault's prose notes | ✓ closed | xsmall | 2026-11-29 | 1 | 0 |
| [bob-cli-s1.6](bob-cli-s1.6.md) | Glossary and decision memory | ◐ in_progress | small | 2026-11-29 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s1: Required prose summaries [in_progress]"]
    n1["bob-cli-s1.1: bob summary model, findings, and outline fields [closed]"]
    n2["bob-cli-s1.2: Summaries through extract, inline, and adopt [closed]"]
    n3["bob-cli-s1.3: Bob Prose modals and section deks [closed]"]
    n4["bob-cli-s1.4: Prose Card, Prose cabinet, and Outline cabinet summaries [closed]"]
    n5["bob-cli-s1.5: Summaries for the vault's prose notes [closed]"]
    n6["bob-cli-s1.6: Glossary and decision memory [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n4
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n6
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.1/README.md) | [bob-cli-s1.1](bob-cli-s1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-s1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s1.2.md) | [bob-cli-s1.2](bob-cli-s1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-s1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.3/README.md) | [bob-cli-s1.3](bob-cli-s1.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-s1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.4/README.md) | [bob-cli-s1.4](bob-cli-s1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-s1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.5/README.md) | [bob-cli-s1.5](bob-cli-s1.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-s1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.6/README.md) | [bob-cli-s1.6](bob-cli-s1.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-s1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.land/README.md) | [bob-cli-s1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba21ee1`](https://github.com/bobs-org/bob-cli/commit/ba21ee137bddb60f502a968552e35ab59eec8fc6) | feat(prose): add required summaries, findings, and outline fields | [bob-cli-s1.1](bob-cli-s1.1.md) | 2026-11-29 12:27:46 EST |
| bob-plugins | [`bob-plugins@ca33fe3`](https://github.com/bobs-org/bob-plugins/commit/ca33fe37a06e61ab3009fb9bddd7378a219de8da) | feat(prose): add Prose Card ghost, cabinet summaries, and outline deks | [bob-cli-s1.4](bob-cli-s1.4.md) | 2026-11-29 12:47:05 EST |
| bob-cli | [`ba3abf8`](https://github.com/bobs-org/bob-cli/commit/ba3abf84dae1d1f3c58584da3fbacdf005f46ad3) | feat(prose)!: require summaries on extract and adopt writes | [bob-cli-s1.2](bob-cli-s1.2.md) | 2026-11-29 13:35:01 EST |
| bob-cli | [`6cea76b`](https://github.com/bobs-org/bob-cli/commit/6cea76bc758b33c08f925e124ca208c21fdf7693) | docs(glossary): define prose summaries and cabinet behavior | [bob-cli-s1.3](bob-cli-s1.3.md) | 2026-11-29 14:28:08 EST |
| bob-plugins | [`bob-plugins@daa1632`](https://github.com/bobs-org/bob-plugins/commit/daa1632d1cf8f68d43da0154c3512be42017916c) | feat(prose): add summary modals and section deks | [bob-cli-s1.3](bob-cli-s1.3.md) | 2026-11-29 14:28:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1i0--code][1] | Determine whether the active prose summaries epic owns this unchanged docs-check word-budget regression | 2 |
| read-by | [agent:bob-cli-s1.4][2] | Need epic scope for phase s1.4 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1i0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s1.4/README.md

<!-- sase:referenced-by:end -->
