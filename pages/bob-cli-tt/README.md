# Bead: bob-cli-tt — Callouts print as tinted, iconed, page-breakable boxes in ref PDFs

[Bead Pages](../README.md) / bob-cli-tt

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jj](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jj.md) · **Assignee:** `bob-cli-tt.land`
**Created:** 2026-12-03 11:32:05 EST
**Plan:** [202612/pdf\_callouts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/pdf_callouts.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md

<!-- sase:links:end -->

## Description

Obsidian and GitHub callouts (`> [!type] Title`) print in every Markdown-born `bob ref create` PDF — generic Markdown, `-M` plain notes, and vault-note snapshots — as one consistent, beautiful box style that breaks cleanly across pages, keeps all content, and needs no new TeX packages on athena or the Mac.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tt.1](bob-cli-tt.1.md) | Shared callout engine on the generic Markdown route | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tt.2](bob-cli-tt.2.md) | Vault-note snapshots adopt the shared callout renderer | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tt: Callouts print as tinted, iconed, page-breakable boxes in ref PDFs [in_progress]"]
    n1["bob-cli-tt.1: Shared callout engine on the generic Markdown route [closed]"]
    n2["bob-cli-tt.2: Vault-note snapshots adopt the shared callout renderer [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md) | [bob-cli-tt.1](bob-cli-tt.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.2/README.md) | [bob-cli-tt.2](bob-cli-tt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.land/README.md) | [bob-cli-tt](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4f48b76`](https://github.com/bobs-org/bob-cli/commit/4f48b76932c331843aa2e67c9da4bd3f79e20709) | feat(highlights): render GitHub callouts in ref PDF and HTML output | [bob-cli-tt.1](bob-cli-tt.1.md) | 2026-12-03 12:45:29 EST |
| bob-cli | [`617149f`](https://github.com/bobs-org/bob-cli/commit/617149f805e2b5974b014170ee63e407a07920a6) | feat(ref): route snapshot callouts through shared renderer | [bob-cli-tt.2](bob-cli-tt.2.md) | 2026-12-03 13:36:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tt.1][1] | epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.1/README.md

<!-- sase:referenced-by:end -->
