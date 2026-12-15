# Bead: bob-cli-mq — Obsidian Bases cells edit record frontmatter raw, bypassing bob validation and leaving the \[!records\] index stale

[Bead Pages](../README.md) / bob-cli-mq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.55.final` · **Size:** large
**Created:** 2026-11-17 10:53:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ng][1] | Both concern record frontmatter integrity; no evidence establishes Bases as the cause of this one-record parent mismatch. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ng/README.md

<!-- sase:links:end -->

## Description

Obsidian Bases views (e.g. sase_blog_zettel.base) let a cell edit write a record's frontmatter key directly. That path is schema-blind: it can store a non-choice value (Ready instead of ready), skips required/bounds/URL checks, never rebuilds the parent album's [!records] callout (stale until the next bob albums sync), and re-serializes the whole frontmatter block, the hazard bob-plugins already avoids by forbidding processFrontMatter. The planned Record Card makes concurrent Bases edits safe for its own writes via an expect fingerprint (a stale save refuses), but the Bases edit itself still lands invalid values and a stale index. Remediation is a design choice, e.g. lint surfacing via bob records check on vault change, a reconcile pass, or retiring Bases cell editing for record folders.

---

\## Bug

- **Location:** `Obsidian Bases files over record folders (e.g. sase_blog_zettel.base); contrast src/native/records/{plan,check}.rs validation and the [!records] rebuild in bob records update`

Open an album's .base view in Obsidian, edit a choices cell (e.g. status) to an arbitrary string, then run bob records check -f json (reports record_invalid_value) and compare the album note's [!records] callout, which still shows the old grouping until bob albums sync.

Any Bases cell edit can silently create an invalid record and a stale album index; the upcoming record sheet/card hides native Properties, making the stale/invalid state less visible unless the sheet lints it.

## References

- file:explicit:a592f378b44cf974e42091a7

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mq: Obsidian Bases cells edit record frontmatter raw, bypassing bob validation and leaving the [!records] index stale [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-n7.land--a][1] | Determine current statuses and scope for T5 Landing triage | 4 |
| read-by | [agent:research.6i.cdx][2] | Check additional broad-impact candidates before final ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
