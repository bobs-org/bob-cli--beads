# Bead: bob-cli-wg — Obsidian-side + suggester for same-album record links in record note bodies

[Bead Pages](../README.md) / bob-cli-wg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Size:** large
**Created:** 2026-12-09 19:20:20 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wc][1] | Follow-up #1 of the epic that shipped +stem record refs and the Links cabinet |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add an Obsidian-side `+` suggester in record note bodies: typing `+` plus letters inside a record note (an immediate child of an album folder) offers same-album sibling records, mirroring bob's `record_ref` completion rows (walk-order ranking, current record excluded), and accepting writes the titled wikilink `[[<album>/<stem>|<Title>]]` directly (Obsidian has no native `+` suggester, so it is conflict-free). Proposed as follow-up #1 (top-ranked) in plan:202612/record_ref_plus_and_sections.md "Follow-ups (not in this epic)" and the plan's settled defaults; filed by the bob-cli-wc land agent.


bob-cli-wc deliberately scoped `+stem` record refs to bob capture (bob-cli grammar plus Bob Mac Capture) and the read-only Links cabinet; the plan's settled defaults name the Obsidian-side suggester "the top follow-up, not a phase". It needs new bob-plugins editor-suggest work and its own design for how body edits produce the same titled link bob writes.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wg: Obsidian-side + suggester for same-album record links in record note bodies [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
