# Bead: bob-cli-w9 — Record-to-record links — Links cabinet and

[Bead Pages](../README.md) / bob-cli-w9

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6b.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6b.plan.md) · **Assignee:** `bob-cli-w9.land`
**Created:** 2026-12-09 10:39:32 EST · **Closed:** 2026-12-09 11:48:00 EST
**Plan:** [202612/record\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_links.md][1] | derived from the plan's `bead_id:` frontmatter field |
| superseded-by | [bead:bob-cli-wc][2] | Record refs respelled +stem (alias ,); # keeps record sections; cabinet phases carried over |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/README.md

<!-- sase:links:end -->

## Description

Linking a record note to a sibling record in the same album takes a `#` and a few letters in capture, always stores an ordinary titled wikilink, and never mints an accidental tag; every record card shows its same-album outbound and inbound links in a beautiful, live Links cabinet.

## Notes

[2026-12-09T16:48:00Z · research.6d.final] SUPERSEDED by research:202612/record_ref_plus_and_sections/record_ref_plus_and_sections__final.md: record refs move from #stem (alias /) to +stem (alias ,) because a bullet-start # already names drawers and must become the record H2 section selector. Phases w9.1/w9.2 (index, Links cabinet) carry over to the successor with corrections; tag-hygiene policies are dropped. Nothing landed (bob-cli c3340e04, bob-plugins a20290fe). Do not resume this epic; the successor plan adds the typed supersedes links once its bead exists.

[2026-12-09T17:12:53Z · bob-cli-wc.1] Successor: bob-cli-wc (plan:202612/record_ref_plus_and_sections.md).

## References

- research:202612/record\_ref\_plus\_and\_sections/record\_ref\_plus\_and\_sections\_\_final.md

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w9.1](bob-cli-w9.1.md) | Record Link index model (bob-plugins) | ✓ closed | medium | 2026-12-09 | 0 | 0 |
| [bob-cli-w9.2](bob-cli-w9.2.md) | Links cabinet on record cards and the Walk footer rename (bob-plugins) | ✓ closed | large | 2026-12-09 | 0 | 0 |
| [bob-cli-w9.3](bob-cli-w9.3.md) | #stem record refs in capture grammar (bob-cli, grammar 44, !) | ✓ closed | large | 2026-12-09 | 1 | 0 |
| [bob-cli-w9.4](bob-cli-w9.4.md) | record\_ref completion context (bob-cli) | ✓ closed | medium | 2026-12-09 | 0 | 0 |
| [bob-cli-w9.5](bob-cli-w9.5.md) | Bob Mac Capture record\_ref rows, spans, and preview Links row | ✓ closed | medium | 2026-12-09 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w9: Record-to-record links — Links cabinet and [closed]"]
    n1["bob-cli-w9.1: Record Link index model (bob-plugins) [closed]"]
    n2["bob-cli-w9.2: Links cabinet on record cards and the Walk footer rename (bob-plugins) [closed]"]
    n3["bob-cli-w9.3: #stem record refs in capture grammar (bob-cli, grammar 44, !) [closed]"]
    n4["bob-cli-w9.4: record_ref completion context (bob-cli) [closed]"]
    n5["bob-cli-w9.5: Bob Mac Capture record_ref rows, spans, and preview Links row [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-w9.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-w9.3.md) | [bob-cli-w9.3](bob-cli-w9.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |
| read-by | [agent:research.6d.cdx][2] | Understand stopped record-capture epic before recommending its replacement | 1 |
| read-by | [agent:research.6d.cld][3] | Research superseding the w9 epic with a better capture symbol | 1 |
| read-by | [agent:research.6d.final][4] | Understand the epic this research supersedes: original # drawer-sigil record-link capture design | 1 |
| read-by | [agent:research.6d.grk][5] | Need the bob-cli-w9 epic scope that this research should supersede | 1 |
| read-by | [agent:research.6d.mus][6] | Research superseding epic for drawer symbol choice | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.grk/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6d.mus/README.md

<!-- sase:referenced-by:end -->
