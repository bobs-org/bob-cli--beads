# Bead: bob-cli-vt — Copy card: copy the bullet's link with B

[Bead Pages](../README.md) / bob-cli-vt

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1l6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1l6.md) · **Assignee:** `bob-cli-vt.land`
**Created:** 2026-12-08 06:53:33 EST
**Plan:** [202612/copy\_card\_bullet\_link.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/copy_card_bullet_link.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/copy_card_bullet_link.md

<!-- sase:links:end -->

## Description

Cmd+Y then B copies the canonical block link of the list item under the cursor (bank rows, notebook notes, note bullets under tasks), and a note bullet with no ID is named through the pre-filled Block ID prompt and copied in one gesture, without disturbing any existing Copy card key, row, or invariant.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vt.1](bob-cli-vt.1.md) | The B Bullet link row (read-only) | ✓ closed | medium | 2026-12-08 | 1 | 2 |
| [bob-cli-vt.2](bob-cli-vt.2.md) | block-id-prompt api.blockIdNaming v1 | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-vt.3](bob-cli-vt.3.md) | B names a bare note bullet, then copies | ✓ closed | small | 2026-12-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vt: Copy card: copy the bullet's link with B [in_progress]"]
    n1["bob-cli-vt.1: The B Bullet link row (read-only) [closed]"]
    n2["bob-cli-vt.2: block-id-prompt api.blockIdNaming v1 [closed]"]
    n3["bob-cli-vt.3: B names a bare note bullet, then copies [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vt.1.md) | [bob-cli-vt.1](bob-cli-vt.1.md) | 2 |
| [bbugyi200.athena.bob-cli-vt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md) | [bob-cli-vt.2](bob-cli-vt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-vt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.3/README.md) | [bob-cli-vt.3](bob-cli-vt.3.md) | 1 |
| [bbugyi200.athena.bob-cli-vt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.land/README.md) | [bob-cli-vt](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@874b569`](https://github.com/bobs-org/bob-plugins/commit/874b5692563e837f0409a175f66611b56acf8595) | feat(block-id-prompt): add api.blockIdNaming v1 nameLine prompt | [bob-cli-vt.2](bob-cli-vt.2.md) | 2026-12-08 07:11:25 EST |
| bob-plugins | [`bob-plugins@45e1ac8`](https://github.com/bobs-org/bob-plugins/commit/45e1ac8c55017a181043c53f8ac0637bdfd8ce41) | feat(copy-card): add read-only bullet link row | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 07:27:32 EST |
| bob-plugins | [`bob-plugins@7cb8d5b`](https://github.com/bobs-org/bob-plugins/commit/7cb8d5b38f8a70941c54c63c58d035acc58b6333) | fix(navigation-hotkeys): clean empty copied bullet titles | [bob-cli-vt.1](bob-cli-vt.1.md) | 2026-12-08 08:08:22 EST |
| bob-plugins | [`bob-plugins@632c54e`](https://github.com/bobs-org/bob-plugins/commit/632c54e9cbd7d32a9edbfac9b1e76fafdef607bc) | feat(copy-card): name bare note bullets before copying links | [bob-cli-vt.3](bob-cli-vt.3.md) | 2026-12-08 08:30:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vt.2][1] | Need epic decisions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vt.2/README.md

<!-- sase:referenced-by:end -->
