# Bead: bob-cli-ud — Type @ from an item-start backslash

[Bead Pages](../README.md) / bob-cli-ud

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jz](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jz.md) · **Assignee:** `bob-cli-ud.land`
**Created:** 2026-12-04 09:34:24 EST
**Plan:** [202612/backslash\_item\_start\_route\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_item_start_route_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/backslash_item_start_route_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_item_start_route_alias.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, an unshifted `\` typed at an empty capture-item start becomes `@` and opens route completion, so `\eat/` starts a record route. A second `\` or Undo puts the literal backslash back, and a typed `@` there teaches `\`.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ud.1](bob-cli-ud.1.md) | bob-cli: item-start backslash types @ | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-ud.2](bob-cli-ud.2.md) | Mac Capture: double-backslash escape and docs for the @ alias | ◐ in_progress | small | 2026-12-04 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ud: Type @ from an item-start backslash [in_progress]"]
    n1["bob-cli-ud.1: bob-cli: item-start backslash types @ [closed]"]
    n2["bob-cli-ud.2: Mac Capture: double-backslash escape and docs for the @ alias [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ud.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ud.1.md) | [bob-cli-ud.1](bob-cli-ud.1.md) | 1 |
| [bbugyi200.athena.bob-cli-ud.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ud.2/README.md) | [bob-cli-ud.2](bob-cli-ud.2.md) | 0 |
| [bbugyi200.athena.bob-cli-ud.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ud.land/README.md) | [bob-cli-ud](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`76cb351`](https://github.com/bobs-org/bob-cli/commit/76cb351580c394290dad9087b3ccdd70151816bc) | feat(capture): type @ from an item-start backslash | [bob-cli-ud.1](bob-cli-ud.1.md) | 2026-12-04 11:17:42 EST |
