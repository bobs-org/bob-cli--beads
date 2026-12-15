# Bead: bob-cli-m9 — Album index\_facets written as an unindented YAML block list (column-0 '- field') is silently read as no facets

[Bead Pages](../README.md) / bob-cli-m9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ee` · **Size:** small
**Created:** 2026-11-16 08:09:23 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m2][1] | Sibling album index-rendering defect found during the same sase_blog_zettel section-field research; both live in src/native/albums |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m2/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/albums/mod.rs parse_top_level_list (index_facets)`

Reproduced on bob 0.5.0 (bob-cli master d3702330), 2026-11-16, in a scratch copy of the live `sase_blog_zettel` album (`bob albums list -b <scratch> -f json`, reading the album's `index_facets`):

| `index_facets` spelling | Parsed facets | Findings |
| --- | --- | --- |
| `index_facets: [claim]` | `['claim']` | none about facets |
| `index_facets:` + `  - claim` (indented) | `['claim']` | none about facets |
| `index_facets:` + `- claim` (column 0) | `['part']`, the **default** facets | **none** |

Root cause: `parse_top_level_list` in `src/native/albums/mod.rs` (around lines 455-460) breaks on the first non-indented line after `index_facets:`. A column-0 `- claim` (YAML's compact block-sequence form, which is valid inside a mapping) ends the scan at once. The function then returns `Ok(Some(vec![]))`, which callers treat as "no explicit facets", so they fall back to the default facets without any finding.

Expected behaviour: accept column-0 `- item` lines as list items, matching what YAML allows. Alternatively, report an `album_schema_invalid` error instead of silently using the defaults. Add a unit test for the unindented form beside the existing inline and indented cases.


A valid YAML spelling of `index_facets` that many YAML emitters and hand edits produce is silently ignored. The album index then shows the wrong facets and `bob albums check` stays clean. The `field.remove` guard in `bob albums update` ("field is named by index_facets") reads the same parsed list, so it would also let a field named only in an unindented list be removed. Low severity: Obsidian's Properties UI writes the indented form. Workaround: keep `index_facets` inline.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m9: Album index_facets written as an unindented YAML block list (column-0 '- field') is silently read as no facets [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Compare candidate impact, known evidence, and scope for ranked bug research | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
