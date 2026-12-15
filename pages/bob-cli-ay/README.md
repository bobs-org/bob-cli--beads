# Bead: bob-cli-ay — Flip highlights.coordinate\_pdf\_writes on by default after the Mac acceptance run passes

[Bead Pages](../README.md) / bob-cli-ay

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-at.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-at.land/README.md) · **Size:** small
**Created:** 2026-10-23 16:48:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-at][1] | Follow-up proposed by bob-cli-at.7; builds on the coordinated marker-write executor, hold vocabulary, and decisions:open-pdf-writes-are-coordinated |
| related | [bead:bob-cli-d0][2] | The Mac acceptance run that gates flipping coordinate_pdf_writes on should cover this archive path too |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-at/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-d0/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Flip the shipped default of `highlights.coordinate_pdf_writes` from `false` to `true`
once Bryan's guided real-Highlights acceptance run passes on the Mac.

Gate: run `scripts/dev/highlights_coordination_acceptance` (no arguments) on the Mac.
Its verdict prints the enable line when steps 2 (main case), 3 (frontmost and
background tab), 5 (modal sheet), and 6 (from SSH/cron) pass. If only the page position
jumped, still enable and flag a page-restore follow-up. If annotations were lost or a
conflict dialog appeared, keep the key off (Plan B territory; see
decisions:open-pdf-writes-are-coordinated "Reopens when").

Work once the gate passes: change the default in `HighlightsConfig::coordinate_pdf_writes()`
(`src/native/config/mod.rs`), update its parse tests and the key-off goldens that assume
the default, and update `docs/reference/configuration.md` (Default column, "stays off
until the Mac acceptance test passes" wording) plus the "Enabling" subsection of
`docs/highlights-ref-sync.md` "PDFs open in Highlights". The decisions strand's Cost
paragraph says the shipped default stays off until acceptance passes; write a new
decisions record or ask Bryan rather than editing an accepted record in place.

Proposed by bob-cli-at.7 (PROPOSED FOLLOW-UP #1); filed by the bob-cli-at land agent.


The epic (plan:202610/highlights_coordinated_marker_writes.md, R6) deliberately shipped
the key off and made enabling wait for Bryan's hands-on acceptance run with real
Highlights, which no agent can perform. Flipping the default is the step after that run.

## Notes

[2026-10-23T22:44:12Z · 13i--code] Managed bob config (chezmoi home/dot_config/bob/config.yml) set highlights.coordinate_pdf_writes: true on 2026-10-23 after the Highlights stale-save incident that demoted a Next task and lost an annotation. The shipped default in HighlightsConfig stays false until the Mac acceptance run (scripts/dev/highlights_coordination_acceptance) passes; this bead still gates that default flip.

[2026-10-27T10:05:57Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land] ACCEPTANCE EVIDENCE (batch-16 lander): scratch macOS CI diagnostics with the windowless NSDocument presenter fixture show that AppKit applies coordinated move notifications asynchronously. About 0.5-0.6 s after the bob request ends, the document updates its URL and re-reads the file. In the fixture, an edit made before that re-read was discarded by it, with no error. This held for a plain forward-and-back move and after an annotated-overwrite rollback. Once the document settled, later saves always landed on the right path. During the real-Highlights run, also make an annotation within about a second of a bob rename or overwrite and record whether it survives or a conflict dialog appears. A windowed NSDocument may show a sheet instead of reverting silently. bob-cli c2b69089 made the native rollback test wait for this re-read.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ay: Flip highlights.coordinate_pdf_writes on by default after the Mac acceptance run passes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:13i--code][1] | Add note that managed config enabled coordinate_pdf_writes on 2026-10-23; acceptance still gates shipped default | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][2] | Lander: verify target task scope and notes before closing or routing evidence | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.13i.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
