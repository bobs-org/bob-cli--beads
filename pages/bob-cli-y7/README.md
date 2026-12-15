# Bead: bob-cli-y7 — Merge Beats into the Outline cabinet, with Align and album links

[Bead Pages](../README.md) / bob-cli-y7

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6q.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6q.plan.md) · **Assignee:** `bob-cli-y7.land`
**Created:** 2026-12-14 20:28:12 EST
**Plan:** [202612/merge\_beats\_outline.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/merge_beats_outline.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/merge_beats_outline.md

<!-- sase:links:end -->

## Description

On a bound prose note, one Outline cabinet shows the authored heading tree with album section coverage and beats folded in. It links to its album, and the album links back. `gB` / `bob prose align` lines the album's section choices up with the post's headings in a previewed, undoable write that touches only the album, never the post.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-y7.1](bob-cli-y7.1.md) | Align planner and report contract (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.2](bob-cli-y7.2.md) | bob prose align command and prose\_align\_v1 (bob-cli) | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.3](bob-cli-y7.3.md) | Plugin heading-words parity (bob-plugins) | ✓ closed | small | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.4](bob-cli-y7.4.md) | Album link on Outline and the album's way back (bob-plugins) | ✓ closed | small | 2026-12-14 | 1 | 1 |
| [bob-cli-y7.5](bob-cli-y7.5.md) | Merged Outline cabinet (bob-plugins) | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y7.6](bob-cli-y7.6.md) | Align sheet, gB, and Align entry points (bob-plugins + vault vimrc) | ✓ closed | medium | 2026-12-14 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y7: Merge Beats into the Outline cabinet, with Align and album links [in_progress]"]
    n1["bob-cli-y7.1: Align planner and report contract (bob-cli) [closed]"]
    n2["bob-cli-y7.2: bob prose align command and prose_align_v1 (bob-cli) [closed]"]
    n3["bob-cli-y7.3: Plugin heading-words parity (bob-plugins) [closed]"]
    n4["bob-cli-y7.4: Album link on Outline and the album's way back (bob-plugins) [closed]"]
    n5["bob-cli-y7.5: Merged Outline cabinet (bob-plugins) [closed]"]
    n6["bob-cli-y7.6: Align sheet, gB, and Align entry points (bob-plugins + vault vimrc) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y7.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md) | [bob-cli-y7.1](bob-cli-y7.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.2/README.md) | [bob-cli-y7.2](bob-cli-y7.2.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.3/README.md) | [bob-cli-y7.3](bob-cli-y7.3.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md) | [bob-cli-y7.4](bob-cli-y7.4.md) | 1 |
| [bbugyi200.athena.bob-cli-y7.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md) | [bob-cli-y7.5](bob-cli-y7.5.md) | 2 |
| [bbugyi200.athena.bob-cli-y7.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.6/README.md) | [bob-cli-y7.6](bob-cli-y7.6.md) | 2 |
| [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) | [bob-cli-y7](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@875e7bc`](https://github.com/bobs-org/bob-plugins/commit/875e7bcc57d9e793c80cff576c50685463ac59a0) | feat(prose): link a bound post and its album from both ends | [bob-cli-y7.4](bob-cli-y7.4.md) | 2026-12-14 20:58:28 EST |
| bob-cli | [`6cb7d2f`](https://github.com/bobs-org/bob-cli/commit/6cb7d2fbaefaa934adc18a23e4d6b03e14dd8caf) | feat(prose): plan album alignment against the post's headings | [bob-cli-y7.1](bob-cli-y7.1.md) | 2026-12-14 21:31:09 EST |
| bob-plugins | [`bob-plugins@da008a7`](https://github.com/bobs-org/bob-plugins/commit/da008a70a5caf3b3b77184e28e745425fcd7243f) | fix(beats): read heading words exactly as bob does | [bob-cli-y7.3](bob-cli-y7.3.md) | 2026-12-14 21:49:45 EST |
| bob-cli | [`d68a131`](https://github.com/bobs-org/bob-cli/commit/d68a131d785de0475917a75cd49b0ca0e6f8fcc6) | feat(prose): align an album's sections with its note's headings | [bob-cli-y7.2](bob-cli-y7.2.md) | 2026-12-14 22:49:52 EST |
| bob-cli | [`72aec4e`](https://github.com/bobs-org/bob-cli/commit/72aec4ea313646c425d97520987e47c844d96d54) | docs(memory): describe the merged Outline in the prose glossary | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:13 EST |
| bob-plugins | [`bob-plugins@2aa7b16`](https://github.com/bobs-org/bob-plugins/commit/2aa7b16c670319555e3b811ce6ab15745be7f594) | feat(ledger-tools): merge the album's beats into the Prose Card Outline | [bob-cli-y7.5](bob-cli-y7.5.md) | 2026-12-14 23:24:46 EST |
| bob-cli | [`222c6df`](https://github.com/bobs-org/bob-cli/commit/222c6df2784c9d92e6dfbd526752be43f1c13783) | docs(memory): add gB and the Align sheet to the prose glossary | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:13:19 EST |
| bob-plugins | [`bob-plugins@84b96e1`](https://github.com/bobs-org/bob-plugins/commit/84b96e1e12870baf565f49b07a354435538b8304) | feat(ledger-tools): add the Align sheet that previews and applies bob prose align | [bob-cli-y7.6](bob-cli-y7.6.md) | 2026-12-15 00:14:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.1][1] | Need epic context and notes | 1 |
| read-by | [agent:bob-cli-y7.4][2] | Need epic context and phase list | 1 |
| read-by | [agent:bob-cli-y7.5][3] | Check phase statuses for what gB/Align exists before glossary edit | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.5/README.md

<!-- sase:referenced-by:end -->
