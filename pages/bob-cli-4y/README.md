# Bead: bob-cli-4y — bob ref search: library-wide annotation search across ref notes

[Bead Pages](../README.md) / bob-cli-4y

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4w.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4w.land.md) · **Size:** large
**Created:** 2026-10-07 00:29:43 EDT

## Description

\## Feature proposal

Add library-wide annotation search to `bob ref` (for example `bob ref search <TERMS>`): find highlights, comments, and standalone notes across every ref note, returning matching annotations with their note, page label, quote/comment split, and block link, in the same human/Markdown/JSON (`REF_SCHEMA_VERSION`) envelope as `find`/`list`/`show`. Proposed by phase bob-cli-4w.11 (note #4) of epic bob-cli-4w, recorded by bob-cli-4w.land.

Today an agent or Bryan can read one reference's annotations with `bob ref show <REF> -c`, but there is no way to ask "where did I comment on X?" across the library. The building blocks exist: `src/native/highlights_ref/region.rs` (`parse_managed_region`, `split_note_body`) already separates quote from comment and excludes leaked marker mirrors, preamble blocks, and tombstones, and `src/native/ref_library` builds one read-only row per note in ~35 ms on the real vault (594 notes).


Epic bob-cli-4w's plan explicitly puts "Library-wide annotation search" out of scope; it shipped only find/list/show. Search needs its own design for matching, ranking, and output size.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4y: bob ref search: library-wide annotation search across ref notes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][4] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.0e.mus][5] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][6] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
