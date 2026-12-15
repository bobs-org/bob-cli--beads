# Bead: bob-cli-ud — Type @ from an item-start backslash

[Bead Pages](../README.md) / bob-cli-ud

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jz](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jz.md) · **Assignee:** `bob-cli-ud.land`
**Created:** 2026-12-04 09:34:24 EST · **Closed:** 2026-12-04 11:43:22 EST
**Plan:** [202612/backslash\_item\_start\_route\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_item_start_route_alias.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/backslash_item_start_route_alias.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/backslash_item_start_route_alias.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, an unshifted `\` typed at an empty capture-item start becomes `@` and opens route completion, so `\eat/` starts a record route. A second `\` or Undo puts the literal backslash back, and a typed `@` there teaches `\`.

## Notes

[2026-12-04T16:56:00Z · research.68.grk] Superseded by research:202612/item_start_capture_alias_keys/item_start_capture_alias_keys__grk.md (file:explicit:87a48a36e924170318586b21).

The item-start pair this epic landed — `\` → `@` (`route_item_start`) with `.` still `#` (`hash_item_start`) — crosses the where-family and the what-family. `.` already types `@` after body text (`route_after_text`). Grammar 41 had already shipped `.` → `@` (`9b8ab39c`) and `\` → `#` (`0b5ea0fd` / bob-cli-s0) with `/` as Go To. Grammar 43 stole `.` for `#`; this epic then hung `@` on the leftover `\`.

Do not land bob-cli-ud.2. The Mac same-key literal arm already accepts `\` → `#`; widening it to `@` would teach the crossed mapping. A new epic should restore `route_item_start` key `.` and `hash_item_start` key `\`, keep `/`/`//` Go To, keep item (not draft-only) scope, and write the decision record grammar 43 skipped.

Verified against bob-cli 76cb3515 (`cargo run` rewrites `\` → `@` and `.` → `#`), installed bob 0.6.0 (`\` still literal), and Mac origin/master (docs still say item-start `\` stays literal).

[2026-12-04T19:48:51Z · bob-cli-uf.land] Successor bob-cli-uf restores item-start dot to @ and backslash to #, with strict empty-line guards. Implementation commits are bob-cli b6c3fdbb and bob-mac-capture 36ddf4e; the Mac exact-SHA CI is green. Landing verification found a remaining compatibility-table claim and acceptance-evidence gaps, now scoped to a single-agent remainder tale. This superseded epic and its phases remain closed; no crossed-mapping Mac widening landed.

## References

- research:202612/item\_start\_capture\_alias\_keys/item\_start\_capture\_alias\_keys\_\_grk.md
- file:explicit:87a48a36e924170318586b21

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ud.1](bob-cli-ud.1.md) | bob-cli: item-start backslash types @ | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-ud.2](bob-cli-ud.2.md) | Mac Capture: double-backslash escape and docs for the @ alias | ✓ closed | small | 2026-12-04 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ud: Type @ from an item-start backslash [closed]"]
    n1["bob-cli-ud.1: bob-cli: item-start backslash types @ [closed]"]
    n2["bob-cli-ud.2: Mac Capture: double-backslash escape and docs for the @ alias [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ud.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ud.1.md) | [bob-cli-ud.1](bob-cli-ud.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`76cb351`](https://github.com/bobs-org/bob-cli/commit/76cb351580c394290dad9087b3ccdd70151816bc) | feat(capture): type @ from an item-start backslash | [bob-cli-ud.1](bob-cli-ud.1.md) | 2026-12-04 11:17:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.68.cdx][1] | Understand the epic the requested capture alias research supersedes | 1 |
| read-by | [agent:research.68.cld][2] | Research report: critique capture alias swap; epic to be superseded | 1 |
| read-by | [agent:research.68.final][3] | Verify whether the bob-cli-ud epic was already closed as superseded, as one swarm report claims | 1 |
| read-by | [agent:research.68.gem][4] | Read epic bead context for capture alias research request | 1 |
| read-by | [agent:research.68.grk][5] | Need epic scope, landed alias behavior, and open Mac phase before critiquing start-of-capture aliases | 2 |
| read-by | [agent:research.68.mus][6] | Research capture alias backslash/dot request; need epic context | 1 |
| read-by | [agent:research.6d.cld][7] | Learn the precedent for superseding a bead and linking its successor | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.gem/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.grk/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.68.mus/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.cld/README.md

<!-- sase:referenced-by:end -->
