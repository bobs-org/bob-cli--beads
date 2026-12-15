# Bead: bob-cli-u0 — note\_snapshot syntax-coverage and projects-catalog projected goldens stale since 617149f80 callout renderer change

[Bead Pages](../README.md) / bob-cli-u0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-tv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md) · **Size:** small
**Created:** 2026-12-03 17:21:59 EST · **Closed:** 2026-12-04 01:50:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ts][1] | Active epic owning the adjacent serializer-contract, pandoc_maps, and album index_by golden failures in the same note_snapshot module |
| related | [bead:bob-cli-tt][2] | Epic whose phase tt.2 (617149f80) changed the projected callout shape without refreshing these goldens |
| related | [bead:bob-cli-u1][3] | Adjacent rendering tests; u0 covers deterministic stale goldens rather than this flake |
| related | [bead:bob-cli-u4][4] | Same note_snapshot projection/serializer module with open golden work |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ts/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-tt/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u1/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-u4/README.md

<!-- sase:links:end -->

## Description

Found by the bob-cli-tv land agent while running `just check` on master @6d5b2c49d.

Two note_snapshot golden tests have failed on every master CI run since 617149f80
(`feat(ref): route snapshot callouts through shared renderer`, bead bob-cli-tt.2,
epic bob-cli-tt now closed). They passed on run 47170172250 @9cf8851d1, the parent
CI run, and are red on 47175652577 @617149f80 and every run since (latest
47211404207 @6d5b2c49d). They also fail locally on athena.

- `native::highlights_ref::note_snapshot::obsidian::tests::syntax_coverage_golden`
  (obsidian.rs:5123, fixture `tests/fixtures/note_snapshot/syntax-coverage.projected.md`)
- `native::highlights_ref::note_snapshot::transclusion::tests::projects_catalog_snapshot_keeps_open_rows_and_omits_closed`
  (transclusion.rs:4304, fixture `tests/fixtures/note_snapshot/bob-projects-catalog-only.projected.md`)

Root cause: tt.2 deliberately changed the projected callout shape, but these two
projected goldens were never regenerated. Actual vs expected:

\```
-::: {.callout kind="note" title="A note"}
+:::: {.callout kind="note"}
+::: {.callout-title}
+A note
+:::
+
 quoted body
-:::
+::::
\```

\```
-::: {.callout kind="projects" title=""}
+::: {.callout kind="projects"}
\```

Fix: confirm the new shape is the intended shared-renderer contract (bob-cli-tt
plan `plan:202612/pdf_callouts.md`), then refresh both projected fixtures and
rerun the two tests. The serializer contract, pandoc_maps, and album index_by
golden failures are separate; they belong to active epic bob-cli-ts (notes on
that bead).

---

\## CI failure

- **Node:** `native::highlights_ref::note_snapshot::obsidian::tests::syntax_coverage_golden; native::highlights_ref::note_snapshot::transclusion::tests::projects_catalog_snapshot_keeps_open_rows_and_omits_closed`

Deterministic golden-string mismatch: green on CI @9cf8851d1, red on every master CI run from @617149f80 through @6d5b2c49d, and red locally on athena; the diff is the intentional callout-shape change in 617149f80, not timing.

## Notes

[2026-12-04T06:50:15Z · bob-cli-tz.land] Resolved on master by bob-cli-tz.10 commits e473614d (test(albums): update stored track expectations — refreshed syntax-coverage.projected.md and bob-projects-catalog-only.projected.md) and be0ab9d0 (outer :::: fence). Verified by bob-cli-tz.land: both native::highlights_ref::note_snapshot::obsidian::tests::syntax_coverage_golden and ::transclusion::tests::projects_catalog_snapshot_keeps_open_rows_and_omits_closed pass locally at be0ab9d0 and in master CI run 47275723123 (ubuntu, job 144849081757). The golden is produced by the Rust serializer, not pandoc, so it is host-independent.

## +1 Evidence

> **+1** by `bob-cli-tu.land` · 2026-12-03 17:56:29 EST
> **Observed since:** 2026-12-03 17:35:56 EST
>
> Independent bob-cli-tu landing reproduction on clean 5249f187: just check ToolRun 17462ffa785d5e8538e358345d2eae29 passed fmt and clippy; the same syntax_coverage_golden and projects_catalog_snapshot_keeps_open_rows_and_omits_closed callout-shape goldens failed. 14454 tests passed; other failures are owned by bob-cli-ts and the separately filed callout flake bob-cli-u1. No stamped-record failures.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-u0: note_snapshot syntax-coverage and projects-catalog projected goldens stale since 617149f80 callout renderer change [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tu.land][1] | Distinguish projected-golden failures from the proposed serializer-contract/Pandoc failures | 1 |
| read-by | [agent:bob-cli-tv.land][2] | Verify links and status after timed-out link command | 1 |
| read-by | [agent:bob-cli-tz.land][3] | Check whether tz.10 golden updates resolved this task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tz.land/README.md

<!-- sase:referenced-by:end -->
