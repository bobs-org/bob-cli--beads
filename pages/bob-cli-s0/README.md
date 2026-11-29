# Bead: bob-cli-s0 — Make backslash the item-start alias for hash

[Bead Pages](../README.md) / bob-cli-s0

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.gd](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.gd.md) · **Assignee:** `bob-cli-s0.land`
**Created:** 2026-11-29 11:33:09 EST
**Plan:** [202611/backslash\_hash\_item\_start\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/backslash_hash_item_start_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/backslash_hash_item_start_alias.md

<!-- sase:links:end -->

## Description

Typing `\` at the start of an empty capture item types `#` and opens the task-type menu, so type leads apply with one unshifted key; bob decides the alias and Bob Mac Capture drops its blank-draft `\` -> `/` Go To gesture.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-s0.1](bob-cli-s0.1.md) | bob-cli item-start backslash-to-hash alias and tip | ✓ closed | small | 2026-11-29 | 1 | 1 |
| [bob-cli-s0.2](bob-cli-s0.2.md) | Retire the blank-draft Go To alias and adopt hash\_item\_start | ◐ in_progress | medium | 2026-11-29 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s0: Make backslash the item-start alias for hash [in_progress]"]
    n1["bob-cli-s0.1: bob-cli item-start backslash-to-hash alias and tip [closed]"]
    n2["bob-cli-s0.2: Retire the blank-draft Go To alias and adopt hash_item_start [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.1.md) | [bob-cli-s0.1](bob-cli-s0.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-s0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s0.2.md) | [bob-cli-s0.2](bob-cli-s0.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-s0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s0.land/README.md) | [bob-cli-s0](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0b5ea0f`](https://github.com/bobs-org/bob-cli/commit/0b5ea0fd569620aab3cb6f300092a311732d76bf) | feat(capture): type # from an item-start backslash | [bob-cli-s0.1](bob-cli-s0.1.md) | 2026-11-29 12:47:43 EST |
| bob-cli | [`5858e60`](https://github.com/bobs-org/bob-cli/commit/5858e607e01f86d0fcec86b714ab87558149f04b) | docs(capture): describe item-start backslash hash alias | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:10 EST |
| bob-mac-capture | [`bob-mac-capture@f3f21d6`](https://github.com/bobs-org/bob-mac-capture/commit/f3f21d67aa6bdb40db03ba1cfd7eb929a5e509b2) | feat(capture): retire blank-draft Go To backslash arm | [bob-cli-s0.2](bob-cli-s0.2.md) | 2026-11-29 14:13:36 EST |
