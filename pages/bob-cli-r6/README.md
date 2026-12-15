# Bead: bob-cli-r6 — Pin the property-card title-block actions to the kicker row so they stop wrapping under the dek at narrow widths

[Bead Pages](../README.md) / bob-cli-r6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qp.land` · **Size:** medium
**Created:** 2026-11-27 08:30:19 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-to][1] | Adjacent narrow-width property-card title-block layout work; a fix could collide. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-to/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-qp.7 (note #6, PROPOSED FOLLOW-UP) and triaged by the bob-cli-qp land agent.

At narrow pane widths (about 420px and below), the shared title-block actions row from the property-card kit (240g-plugin-property-card-title-block-dom.js: the fold toggle and its siblings) wraps onto its own line beneath the dek on every family card: album, record, day/period, bank, area, project, notebook, prose, and ref. qp.7's light/dark narrow screenshot matrix shows this; the screenshots were approved because the layout is readable, not because it is right. Pin the actions to the kicker row (right-aligned, no wrap) so the title and dek keep the full width. Re-run the family screenshot matrix (light/dark, narrow/wide, LP/Reading, forced-colors) before and after. Evidence: the qp.7 screenshots in file:explicit:4f6ec6de1f7e3ef296d67c86.


The title-block layout is shared kit code that serves every family card. The Ref Cards epic accepted the existing narrow layout rather than restyling the whole family mid-flight beside bob-cli-qm and bob-cli-qq.

## References

- file:explicit:4f6ec6de1f7e3ef296d67c86

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-r6: Pin the property-card title-block actions to the kicker row so they stop wrapping under the dek at narrow widths [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ra.land][1] | Check whether the project card icon-tile clip duplicates this title-block narrow-width task | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ra.land/README.md

<!-- sase:referenced-by:end -->
