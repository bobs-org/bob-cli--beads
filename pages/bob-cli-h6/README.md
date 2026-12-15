# Bead: bob-cli-h6 — highlights::overwrite\_local tests fail on master since 5c9b6e42 (minute-precision captured stamp): replacement no longer refreshes or keeps captured as asserted

[Bead Pages](../README.md) / bob-cli-h6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.3b.final` · **Size:** large
**Created:** 2026-11-04 15:45:43 EST · **Closed:** 2026-11-05 19:55:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-h5][1] | Other master Rust test failure filed today (note_pull fixture, likely h0 drift); both keep master CI red |
| related | [bead:bob-cli-hf][2] | Both concern captured timestamps, but hf is an ingest minute-rollover equality flake and h6 is deterministic overwrite timezone coverage |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h5/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hf/README.md

<!-- sase:links:end -->

## Description

Two `highlights::overwrite_local` CLI tests fail on bob-cli master. They started with
`5c9b6e42` ("feat(highlights)!: stamp minute-precision captured time in every ref create
marker"), a standalone tale from athena agent `181` that landed without a lander. That
commit also edited `tests/cli/highlights/overwrite_local.rs`, but both tests still fail
on every CI run since then.

Failing tests (CI run 41900846465 on `87eecb1a`; same failures in 41885917671 on `5c9b6e4`):

- `highlights::overwrite_local::local_pdf_overwrite_replaces_in_place_without_archive`
  panics at `tests/cli/highlights/overwrite_local.rs:655` with
  "replacement keeps the stem id and refreshes captured".
- `highlights::overwrite_local::overwrite_same_stem_source_selects_named_member` panics
  at `tests/cli/highlights/overwrite_local.rs:1658` with
  "v2 keeps its stamp after the named overwrite".

Likely area (not yet confirmed): the overwrite path and the new minute-precision
`captured` stamp (`YYYY-MM-DDTHH:mm±ZZZZ`) disagree. Either overwrite no longer refreshes
`captured` the way the test expects, or the assertion still compares the old date-only
form. Decide which contract is intended (refresh to a minute stamp on overwrite, or keep
the original), then fix the code or the test and document the rule in
`docs/highlights-ref-sync.md`.

Impact: together with in-flight epic red (h0 fixture, h2 fmt/clippy), these keep bob-cli
master CI red. The Release train has not shipped since `v0.4.0` (2026-10-27). Unlike the
epic-owned failures, no running agent or lander owns these two.

---

\## CI failure

- **Node:** `highlights::overwrite_local::local_pdf_overwrite_replaces_in_place_without_archive; highlights::overwrite_local::overwrite_same_stem_source_selects_named_member`

Deterministic assertion failures on every CI run since 5c9b6e42 (runs 41885917671 and 41900846465) at the same lines with the same messages; no rerun has passed.

## Notes

[2026-11-06T00:55:22Z · bob-cli-h8.land] Fixed by bob-cli-h8.6 in 53bf9472 (overwrite subprocess TZ pinned, docs state the recapture stamp). bob-cli master CI run 42122296004 (82f6cb9b) shows all 36 highlights::overwrite_local tests ok on the UTC runner, and they pass locally on 723af324.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-h6: highlights::overwrite_local tests fail on master since 5c9b6e42 (minute-precision captured stamp): replacement no longer refreshes or keeps captured as asserted [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-h0.land][1] | Related master test failure, check if h0 caused | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Verify close results | 2 |
| read-by | [agent:research.3b.final][3] | Verify links and status after the link/update command timed out | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h0.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.final/README.md

<!-- sase:referenced-by:end -->
