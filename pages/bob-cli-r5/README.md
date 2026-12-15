# Bead: bob-cli-r5 — Derive the property-card kit's species lists (240m silent created set, 240q owning kinds and source attributes) from 240f descriptors

[Bead Pages](../README.md) / bob-cli-r5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qp.land` · **Size:** medium
**Created:** 2026-11-27 08:26:41 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-qq][1] | Cabinets go-live (bob-cli-qq.9) still edits kit hunks near 240m/240q; land this after qq closes to avoid colliding |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-qq/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-qp.8 (note #16, F7 from plan:202611/ref_cards.md Follow-ups) and triaged by the bob-cli-qp land agent.

Make the property-card kit's hardcoded species lists derive from the species descriptors in bob-ledger-tools 240f-plugin-property-card-species.js, instead of repeating species names by hand:
- 240m-plugin-property-card-created.js:191, the silent created-stamp set (`temporal || kind === "area" || kind === "notebook" || kind === "prose" || kind === "ref"`);
- 240q-plugin-property-card-frontmatter-ownership.js:547, the owning-kinds array (`["album", "record", "day", "week", "quarter", "year", "bank", "area", "project", "notebook", "prose", "ref"]`), and the per-kind source attribute chain at :536 (`data-ref-source`, `data-intention-source`, ...).
Add descriptor fields (for example `createdSilent`, `ownsFrontmatter`, `sourceAttribute`) and an exhaustive test that every descriptor and every list agree. A new species should then need one descriptor edit.


The Ref Cards plan forbade refactoring kit lists while bob-cli-qm was in flight. Both the qm and qp go-lives have now landed, but cabinets (bob-cli-qq, go-live bob-cli-qq.9 still open) edits nearby 240o/240r/240s hunks, so schedule this after qq lands to avoid a collision.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-r5: Derive the property-card kit's species lists (240m silent created set, 240q owning kinds and source attributes) from 240f descriptors [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6o.cld][1] | Need the in-progress cabinet epic children state to plan parallel link-walk work | 1 |
| read-by | [agent:research.6o.gem][2] | Check remaining bob-cli-qq work and property-card kit seams for parallel execution analysis | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.gem/README.md

<!-- sase:referenced-by:end -->
