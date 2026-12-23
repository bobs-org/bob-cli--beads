# Bead: bob-cli-13o — Save a new Snipstop snippet from the capture panel

[Bead Pages](../README.md) / bob-cli-13o

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.land`
**Created:** 2026-12-22 15:37:31 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_new_snippet_card.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, selecting a phrase and pressing Control-G, T, a trigger, and Return saves it as a Snipstop snippet that works on the next Tab. The chezmoi source is applied, committed, and pushed automatically, and nothing the card did not show is ever published.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13o.1](bob-cli-13o.1.md) | Make snipstop add and edit safe for a GUI caller | ✓ closed | medium | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.2](bob-cli-13o.2.md) | Add the guarded snipstop publish command | ✓ closed | medium | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.3](bob-cli-13o.3.md) | Install the new snipstop on athena, apollo, and the Mac | ✓ closed | small | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.4](bob-cli-13o.4.md) | Capture-side snipstop client, card state, and verified refresh | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13o.5](bob-cli-13o.5.md) | The New snippet card, Control-G T, receipts, and publishing | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13o.6](bob-cli-13o.6.md) | Edit an existing snippet, create from the picker, docs, and acceptance | ◐ in_progress | medium | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13o: Save a new Snipstop snippet from the capture panel [in_progress]"]
    n1["bob-cli-13o.1: Make snipstop add and edit safe for a GUI caller [closed]"]
    n2["bob-cli-13o.2: Add the guarded snipstop publish command [closed]"]
    n3["bob-cli-13o.3: Install the new snipstop on athena, apollo, and the Mac [closed]"]
    n4["bob-cli-13o.4: Capture-side snipstop client, card state, and verified refresh [closed]"]
    n5["bob-cli-13o.5: The New snippet card, Control-G T, receipts, and publishing [closed]"]
    n6["bob-cli-13o.6: Edit an existing snippet, create from the picker, docs, and acceptance [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.1.md) | [bob-cli-13o.1](bob-cli-13o.1.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.2.md) | [bob-cli-13o.2](bob-cli-13o.2.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13o.3/README.md) | [bob-cli-13o.3](bob-cli-13o.3.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.4.md) | [bob-cli-13o.4](bob-cli-13o.4.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.5.md) | [bob-cli-13o.5](bob-cli-13o.5.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.6.md) | [bob-cli-13o.6](bob-cli-13o.6.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13o.land/README.md) | [bob-cli-13o](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@16adfdc`](https://github.com/bobs-org/bob-mac-capture/commit/16adfdce994c1dde6098d93aa49d33ed4587eff3) | feat(snippets): add the client and card state for saving snippets | [bob-cli-13o.4](bob-cli-13o.4.md) | 2026-12-23 03:59:41 EST |
| bob-mac-capture | [`bob-mac-capture@3373c73`](https://github.com/bobs-org/bob-mac-capture/commit/3373c733d9f30c1eb081ce301362923820740f51) | feat(capture): save a new snippet from the capture panel | [bob-cli-13o.5](bob-cli-13o.5.md) | 2026-12-23 09:04:30 EST |
| bob-mac-capture | [`bob-mac-capture@bf20e51`](https://github.com/bobs-org/bob-mac-capture/commit/bf20e51b0c3fbeaf2ff21431b762aea47c5013ea) | feat(capture): edit snippets and create them from the picker | [bob-cli-13o.6](bob-cli-13o.6.md) | 2026-12-23 15:18:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.land][1] | Check whether this epic already owns the flaky copy-sequence test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md

<!-- sase:referenced-by:end -->
