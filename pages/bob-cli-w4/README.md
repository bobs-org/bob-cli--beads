# Bead: bob-cli-w4 — Property-card = editors cover authored type-specific fields

[Bead Pages](../README.md) / bob-cli-w4

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8q.plan.md) · **Assignee:** `bob-cli-w4.land`
**Created:** 2026-12-09 08:12:27 EST
**Plan:** [202612/property\_card\_editor\_completeness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/property_card_editor_completeness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/property_card_editor_completeness.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/property_card_editor_completeness.md

<!-- sase:links:end -->

## Description

The Album Schema Card edits `numbered` and shows only settings bob accepts (Minimum/Maximum on Number fields only). A bob-cli parity test fails CI when an authored property-card key has no recorded editor route, and an accepted decision records the rule.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w4.1](bob-cli-w4.1.md) | Album Schema Card kind gating | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-w4.2](bob-cli-w4.2.md) | Numbered track sections from the Schema Card | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-w4.3](bob-cli-w4.3.md) | bob-cli editor-coverage parity test | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-w4.4](bob-cli-w4.4.md) | Card-editor coverage decision record | ✓ closed | small | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w4: Property-card = editors cover authored type-specific fields [in_progress]"]
    n1["bob-cli-w4.1: Album Schema Card kind gating [closed]"]
    n2["bob-cli-w4.2: Numbered track sections from the Schema Card [closed]"]
    n3["bob-cli-w4.3: bob-cli editor-coverage parity test [closed]"]
    n4["bob-cli-w4.4: Card-editor coverage decision record [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w4.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.1/README.md) | [bob-cli-w4.1](bob-cli-w4.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-w4.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.2/README.md) | [bob-cli-w4.2](bob-cli-w4.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-w4.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.3/README.md) | [bob-cli-w4.3](bob-cli-w4.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-w4.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.4/README.md) | [bob-cli-w4.4](bob-cli-w4.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-w4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.land/README.md) | [bob-cli-w4](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4690a5e`](https://github.com/bobs-org/bob-plugins/commit/4690a5e15960a1f17deb7090afeeeb90ee190d7f) | feat(ledger-tools): gate Album Schema Card fields by kind | [bob-cli-w4.1](bob-cli-w4.1.md) | 2026-12-09 08:45:07 EST |
| bob-cli | [`965e61c`](https://github.com/bobs-org/bob-cli/commit/965e61c3b64590ad4bee7344128cfd538dbbefee) | feat(props): guard authored editor coverage | [bob-cli-w4.3](bob-cli-w4.3.md) | 2026-12-09 09:05:08 EST |
| bob-cli | [`e19d7dc`](https://github.com/bobs-org/bob-cli/commit/e19d7dcb228b1b890f2e10e08025c8d2d40c95db) | docs(records): make Schema Card the primary route for numbered track sections | [bob-cli-w4.2](bob-cli-w4.2.md) | 2026-12-09 09:15:58 EST |
| bob-plugins | [`bob-plugins@0d01a73`](https://github.com/bobs-org/bob-plugins/commit/0d01a73872f355928191ef30a54914fb21b6fd09) | feat(ledger-tools): number and unnumber track sections from the Album Schema Card | [bob-cli-w4.2](bob-cli-w4.2.md) | 2026-12-09 09:16:32 EST |
| bob-cli | [`a77f43f`](https://github.com/bobs-org/bob-cli/commit/a77f43fa1fef55372d5ef517af610af34a50a7ae) | docs(memory): record that card editors cover authored type-specific fields | [bob-cli-w4.4](bob-cli-w4.4.md) | 2026-12-09 09:24:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w4.2][1] | need epic context for w4.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w4.2/README.md

<!-- sase:referenced-by:end -->
