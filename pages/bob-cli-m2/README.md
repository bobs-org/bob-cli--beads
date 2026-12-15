# Bead: bob-cli-m2 — Album index\_by on a choices field renders raw keys alphabetically as subgroup headings instead of labels in schema order

[Bead Pages](../README.md) / bob-cli-m2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.4w.cld` · **Size:** small
**Created:** 2026-11-15 20:27:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lz][1] | Both concern choices-field ergonomics in album schemas; a choice rename/merge migration should keep label-based, declaration-ordered subgroups consistent |
| related | [bead:bob-cli-m9][2] | Sibling album index-rendering defect found during the same sase_blog_zettel section-field research; both live in src/native/albums |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lz/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m9/README.md

<!-- sase:links:end -->

## Description

Reproduced with bob 0.5.0 in a scratch vault (album `sase_blog_zettel` with a choices field `section` whose values map keys to emoji labels, e.g. `not_ready: 🛑 Why SASE is still NOT ready`):

1. Add `index_by: section` to the album frontmatter.
2. Create 13+ records with `status: seed` (so the status group exceeds `LARGE_GROUP = 12`) and distinct `section` keys.
3. `bob albums sync -d`

Observed index (excerpt):

\```
> - **🌱 Seed** · 14
>   - **automation** · 1
>     - [[sase_blog_zettel/z12|Z12]] — ⚙️ Automation (service) · c
>   - **demos** · 1
>     - [[sase_blog_zettel/z7|Z07]] — 🎬 The Demos · c
>   - **not_ready** · 1
>     - [[sase_blog_zettel/z13|Z13]] — 🛑 Why SASE is still NOT ready · c
\```

Subgroup headings show the raw stored choice key, sorted alphabetically, while the facet on the very same row renders the choice label. Expected: for a choices-kind `index_by` field, headings use the choice label (as `format_scalar` does for facets) and subgroups follow schema declaration order (as top-level status groups do), with the missing-value `—` group last.

Root cause: `build_subgroups` in `src/native/albums/grouping.rs` only receives the field key; it reads `field_text` + `display_value` (raw scalar, wikilink display text) and sorts subgroups by lowercased display. It never consults the `RecordField` kind, so choices fields get text-field treatment. `uses_subgroups`/`distinct_index_values` share the same raw-key folding (harmless for choices). Fix: pass the `RecordField` for `index_by`; when it is `FieldKind::Choices`, bucket by stored key, display the choice label, order by choice index, and keep unknown/invalid keys after declared ones (before `—`). Update the `index_by` bullet in `docs/records.md` and add a grouping/index test. The Ledger Tools album card renders Bob's subgroup labels verbatim, so no plugin change should be needed.

---

\## Bug

- **Location:** `src/native/albums/grouping.rs build_subgroups (and docs/records.md index_by bullet)`

Reproduced with bob 0.5.0 in a scratch vault (album `sase_blog_zettel` with a choices field `section` whose values map keys to emoji labels, e.g. `not_ready: 🛑 Why SASE is still NOT ready`):

1. Add `index_by: section` to the album frontmatter.
2. Create 13+ records with `status: seed` (so the status group exceeds `LARGE_GROUP = 12`) and distinct `section` keys.
3. `bob albums sync -d`

Observed index (excerpt):

\```
> - **🌱 Seed** · 14
>   - **automation** · 1
>     - [[sase_blog_zettel/z12|Z12]] — ⚙️ Automation (service) · c
>   - **demos** · 1
>     - [[sase_blog_zettel/z7|Z07]] — 🎬 The Demos · c
>   - **not_ready** · 1
>     - [[sase_blog_zettel/z13|Z13]] — 🛑 Why SASE is still NOT ready · c
\```

Subgroup headings show the raw stored choice key, sorted alphabetically, while the facet on the very same row renders the choice label. Expected: for a choices-kind `index_by` field, headings use the choice label (as `format_scalar` does for facets) and subgroups follow schema declaration order (as top-level status groups do), with the missing-value `—` group last.

Root cause: `build_subgroups` in `src/native/albums/grouping.rs` only receives the field key; it reads `field_text` + `display_value` (raw scalar, wikilink display text) and sorts subgroups by lowercased display. It never consults the `RecordField` kind, so choices fields get text-field treatment. `uses_subgroups`/`distinct_index_values` share the same raw-key folding (harmless for choices). Fix: pass the `RecordField` for `index_by`; when it is `FieldKind::Choices`, bucket by stored key, display the choice label, order by choice index, and keep unknown/invalid keys after declared ones (before `—`). Update the `index_by` bullet in `docs/records.md` and add a grouping/index test. The Ledger Tools album card renders Bob's subgroup labels verbatim, so no plugin change should be needed.


Any album that sets `index_by` to a choices field (natural for a `section`/`category`-style vocabulary) gets machine keys like `not_ready` as headings in the generated `[!records]` index and the album card folds, in alphabetical rather than authored order. Today's albums index_by text fields (eat: location), so nothing in the vault is visibly broken yet; it blocked recommending `index_by: section` for the SASE Blog Zettel album.

## References

- file:explicit:50134db213d88521bff2ff03

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m2: Album index_by on a choices field renders raw keys alphabetically as subgroup headings instead of labels in schema order [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4w.cld][1] | Verify bead status and links after timed-out link/update command | 1 |
| read-by | [agent:research.6i.cdx][2] | Compare candidate impact, known evidence, and scope for ranked bug research | 1 |
| read-by | [agent:research.6i.mus][3] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4w.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
