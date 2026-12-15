# Bead: bob-cli-fg — Refresh Bob Mac Capture idle-agenda docs images with the Calendar band once master CI is green

[Bead Pages](../README.md) / bob-cli-fg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-f6.land` · **Size:** small
**Created:** 2026-11-01 20:59:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-fp][1] | Docs image refresh waits on green macOS master CI, which this task helps restore |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fp/README.md

<!-- sase:links:end -->

## Description

Epic bob-cli-f6 added the Calendar band and day rail to Bob Mac Capture's idle agenda (bob-mac-capture 28293b2, c4d8cf0) and render fixtures `agenda-events-{760,620}` (light/dark) plus `agenda-events-high-contrast-*` in `Tests/BobMacCaptureTests/CaptureAgendaDesignTests.swift`. `docs/idle-agenda.md` documents the band but its images were not refreshed: `just docs-media` imports reviewed synthetic panel images only from the latest *successful* master CI, and master CI has been red.

Proposed by bob-cli-f6.8 (note #2, PROPOSED FOLLOW-UP) and routed by the bob-cli-f6 land agent. The f6 landing tale fixes the epic's own CI breakages (the CaptureAgendaDesignTests compile error and the Command-J router test); the remaining red baseline is bob-cli-f3.

Once master CI is green: run `just docs-media` in bob-mac-capture, confirm the imported idle-agenda images show the Calendar band (header with countdown and sync stamp, day rail, gap row, untracked dashed row, conflict row), add or update the `docs/idle-agenda.md` image references (and `docs/media.yml`), run `just docs-check`, and commit. Do not refresh before master CI is green.

---

\## Bug

- **Location:** `bob-mac-capture docs/idle-agenda.md, docs/media.yml, docs images imported by Scripts/docs-media.sh`

bob-mac-capture docs/idle-agenda.md shows no Calendar band image although CaptureAgendaDesignTests renders agenda-events fixtures since c4d8cf0; gh run list --branch master shows every master CI run since 28293b2 failed, so just docs-media has no successful run to import from.

The published Bob Mac Capture docs show the idle agenda without the Calendar band, day rail, and untracked rows that shipped.

## +1 Evidence

> **+1** by `1jl--code` · 2026-12-03 14:31:54 EST
> **Observed since:** 2026-12-03 14:19:53 EST
>
> Additional impact from plan:202612/gap_work_red_green.md: the approved styling changes make the agenda headline's settled Gaps figure bold red and its Worked figure bold green. docs/media.yml records capture-agenda.png and capture-agenda-dark.png as agenda-headline renders from run 44334788283 / commit 504531ef, so they will show the old styling. The approved plan defers regeneration until green master CI; the existing post-green just docs-media task covers this same refresh, so I corroborated it instead of filing a duplicate.
>
> **References:** [plan:202612/gap\_work\_red\_green.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_work_red_green.md)

## References

- [plan:202612/gap\_work\_red\_green.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_work_red_green.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fg: Refresh Bob Mac Capture idle-agenda docs images with the Calendar band once master CI is green [ready]"]
```

## Dependencies

- **Depends on:** [bob-cli-f3](../bob-cli-f3/README.md) ✓ · ⧖ 2026-10-31

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jl--code][1] | Check whether the existing idle-agenda docs-media task covers this plan's post-CI hero refresh | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jl.md

<!-- sase:referenced-by:end -->
