# Bead: bob-cli-8o — bob ref create can mint ids that differ from stems and collide across ref types

[Bead Pages](../README.md) / bob-cli-8o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.10v--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.10v.md) · **Size:** large
**Created:** 2026-10-17 06:59:14 EDT · **Closed:** 2026-10-23 17:14:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-b8][1] | 8o fixed creation-time ids; this covers existing data and the optional doctor check |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b8/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/highlights_ref/create.rs` reference ID allocation, output naming, and default-target collision walk

With `bob ref create` and `--output`, choose an output basename that differs from the generated base stem and inspect the note frontmatter and PDF marker: the id remains the base stem. Also create same-stem references in different type directories; the default collision walk is scoped per type directory and can leave duplicate ids across `ref/`.

The created reference id must match its note stem, with a numeric suffix only to avoid a duplicate across the whole `ref/` directory. Violations break `bob ref find`, preserve mismatches that `bob ref rename` then has to repair, and allow ambiguous IDs.

---

\## Bug

- **Location:** `src/native/highlights_ref/create.rs reference ID allocation and output naming`

Run bob ref create with --output whose basename differs from its base stem; then create same-stem refs across type directories. Compare note id, PDF marker id, and note basenames across the whole ref directory.

Creates reference IDs that diverge from filenames or duplicate across ref/, breaking lookup and the vault identity rule.

## Notes

[2026-10-17T12:11:28Z · 10v--6] Live vault corroboration after the approved same-stem id repairs on 2026-10-17: harness_engineering still exists in both ref/blogs (id harness_engineering, added 2026-10-01) and ref/papers (repaired to harness_engineering_2; was a duplicate id, added 2026-10-07), matching plan_default_target/default_stem_occupants walking only the per-type xlib/lib/ref directories. create.rs still keeps the unsuffixed base stem as id when --output is set, which is how BryanBugyi_CV_extended_v{2,3,4,5} all recorded id BryanBugyi_CV_extended; v3–v5 are now repaired, v2 remains a duplicate because rename refused not_in_sync. Optional doctor check for id/stem mismatches and duplicate ids is still in scope. Evidence: 🔒 bob-ref-create-id-collision-live-audit.md

[2026-10-23T21:14:46Z · bob-cli-an.6.land] Verified by bob-cli-an.6 lander 2026-10-23: commit 9885bde1 makes every created id the final output basename, including explicit --output; an --output id already used under ref/ is refused with a clear message, because an exact path cannot be suffixed. Default-target collision walks now treat files, sidecars, and notes in every xlib/lib/ref type directory, plus any id recorded anywhere under ref/ (case-insensitive), as occupied. clip, collection, ingest, and create callers are covered by regressions; docs/ref.md and highlights-create.md document the contract. CI on 9885bde1 is green, and the lander's just check on the integrated master (134016ce) exits 0. Later bob-cli-at commits do not touch allocation. Existing data was intentionally not re-keyed: a live read-only scan finds 1 duplicate id and 3 id/stem mismatches, and those repairs plus the optional doctor check are filed as bob-cli-b8.

## Attachments

- 🔒 bob-ref-create-id-collision-live-audit.md · text/markdown · 1.66113 KiB (private attachment)

## References

- [plan:202610/ref\_rename\_id\_follows\_stem](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/ref_rename_id_follows_stem)
- [plan:202610/ref\_rename\_id\_follows\_stem.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/ref_rename_id_follows_stem.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8o: bob ref create can mint ids that differ from stems and collide across ref types [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:10v--6][1] | Need the candidate report to decide whether the create-id collision is a duplicate | 1 |
| read-by | [agent:bob-cli-an.6.5--1][2] | Need the assigned reference-ID defect and acceptance evidence for phase bob-cli-an.6.5 | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.3][3] | Need creation-time id context | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Confirm close landed | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.10v.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.5.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
