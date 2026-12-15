# Bead: bob-cli-y8 — bob ref show panics on a non-transitive reading-family comparator, so research-highlights never runs bob ref create

[Bead Pages](../README.md) / bob-cli-y8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.9c.linker.f0` · **Size:** medium
**Created:** 2026-12-14 20:35:04 EST · **Closed:** 2026-12-14 22:31:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cm][1] | bob-cli-cm built the bob_research_capture adapter, whose bob ref show pre-check is the call that panics here |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cm/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/ref_library/resolve.rs:88 compare_primary (via title_candidates :288 and sort_primary :113)
`

On apollo with bob 0.9.0+24.g2f5437d and the live vault (2026-12-15):

    bob ref show bob_sase_delegation_design -f json
    bob ref show bob_task_agent_delegation -f json

Both panic with `user-provided comparison function does not correctly implement a total order` (core/src/slice/sort/shared/smallsort.rs:860). RUST_BACKTRACE=1 shows resolve::title_candidates <- resolve_query <- show::resolve_show. Other unknown stems (e.g. `nonexistent_probe_xyz`) still return `unknown_reference`. The panic depends on which title candidates a query collects, because Rust only detects an inconsistent comparator some of the time.

Root cause: compare_primary is not transitive. Rows in the same reading family that both carry `reading` sort by reading number, newest first. Every other pair sorts by (reading_state_rank, path). A family whose newer readings have a later-ranked state than v1 therefore closes a cycle through any third row. From the live vault, for the query above (all three score 17):

- A = ref/chat/pypi_release_reliability_design_and_work_split.md (no reading, queued, rank 2)
- B = ref/notes/sase_blog_zettel_section_close_261209__v3.md (reading 3, dropped, rank 3)
- C = ref/notes/sase_blog_zettel_section_close_261209.md (reading 1, finished, rank 0)

So A<B by rank, B<C by family reading, and C<A by rank: A<B<C<A. The keep_moving_link_marks family (v1 finished, v2 dropped) closes the same cycle for the `bob_task_agent_delegation` query. The comparator came from 16f86b7d (feat(ref): reading families in the library read model).

Fix direction: give compare_primary a real total order. One option is a per-row sort key: rank and position the whole family by a single family-level key (for example its root or newest member's state rank and root path), then order members within the family by reading number, newest first. Add a regression test with the three-row shape above plus a property test that checks transitivity over random rows. After the fix, rerun `bob_research_capture <report.md>` (or re-trigger the file hook) for the two reports that missed capture.


The SASE research-highlights file hook (`bob_research_capture`, set in chezmoi sase.yml) calls `bob ref show <stem> -f json` before every `bob ref create`. When show panics, stdout is empty, the adapter exits 1 with "empty JSON from bob ref show", and no ref note or Highlights PDF is created. The failure appears only in ~/.sase/file_hooks/runs/*.log. Two research reports have already missed capture: sase 202612/bob_sase_delegation_design (batch 1ed5bd05396f4e73d97673f9, 2026-12-14 20:03 EST) and bob-cli 202612/bob_task_agent_delegation (20:28 EST). Every hook run earlier in December exited 0. Any later report whose title tokens overlap these mixed-state families (e.g. "sase", "bob", "design") will fail the same way, and so will any `bob ref show`/resolve caller that hits a title search on those queries.

## Notes

[2026-12-15T03:31:11Z · 1mt--code] Fixed by d25c60bf7 (fix(ref): make primary-match order a total order), on origin/master. compare_primary now compares one per-row key (superseded, family_rank, family, Reverse(reading), state rank, path); family_rank is set in build_row and apply_families. Verified at that SHA: cargo test --lib ref_library 128/128 (incl. resolve_tests proptests) and cargo test --test cli ref_library 222/222 pass, including show_miss_survives_mixed_state_families_among_many_candidates. GitHub CI for the SHA was still in progress at close time. Missed research-highlights captures still need a rerun once hosts run the release (out of scope per plan).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y8: bob ref show panics on a non-transitive reading-family comparator, so research-highlights never runs bob ref create [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9c.linker.f0.f0--code][1] | Full reproduction for the ref primary-order plan I'm implementing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.9c.linker.f0.f0.md

<!-- sase:referenced-by:end -->
