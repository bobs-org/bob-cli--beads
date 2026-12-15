# Bead: bob-cli-82 — Record the decision that bulk capture templates are a declared expansion before parsing

[Bead Pages](../README.md) / bob-cli-82

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-7w.land` · **Size:** small
**Created:** 2026-10-15 17:30:33 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7w][1] | Source epic whose phases proposed this decisions strand (memory_template_decision=no auto-decision) |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7w/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `decisions/bulk-templates-are-declared-expansion.md`

Proposed by every bob-cli-7w phase (.1, .2, .3, .4 and .5, as PROPOSED FOLLOW-UP notes).
It was deferred because epic bob-cli-7w's auto decision (planner default, no human
review) was `memory_template_decision = no`. Bryan must explicitly approve before any
memory edit.

Add a new strand to the `decisions` web, for example
`sase/memory/decisions/bulk-templates-are-declared-expansion.md`, titled "Bulk Templates
Are A Declared Expansion Before Parsing", recording:

- **Claim.** Capturing a template draft `D` is exactly capturing `expand(D)`. The draft
  must open with an explicit `@@template:` header; bob never detects implicit `{N}`
  templates (the `template_header_missing` capture-parse warning only hints). Expansion
  lives only in bob; Bob Mac Capture decodes and presents the additive `template` /
  `template_row` fields. Planner, atomic commit, duplicate-ID checks, reference jobs, and
  plan budget are unchanged. Clipboard markers, `@@` declarations, and Pomodoro session
  operators are refused because they cannot safely repeat per row.
- **Why.** Runs of near-identical captures ("Apply to 29 job openings") repeated typos
  per item. Rejected alternatives: implicit header-less templates (ambiguous with prose
  containing `{0}`), a new CaptureKind or per-row subprocess, Mac-side expansion.
- **Cost.** A 12-character header line; the `:` vs `^` trade-off (`@route:{1}` links
  every row under one Pomodoro and can exceed `plan.max_links`).
- **Reopens when.** The header proves too costly in daily use, or rows need per-row child
  bullets or named placeholders.

Evidence: `research:202610/bulk_capture_template_drafts/bulk_capture_template_drafts.md`,
`plan:202610/bulk_capture_templates.md`, `docs/capture.md` § Bulk templates, bob-cli
commits 946c9b7d, 8f0baa76, 84085621, 3f2b775a, and bob-mac-capture e959476 (plus the
bob-cli-7w land tale's commits). Link `[[decisions:mac-capture-is-a-thin-client]]` and
`[[glossary:bulk-capture]]`. Run `sase memory init`.

## Notes

[2026-11-01T00:29:46Z · bob-cli-ey.1.1.5] bob-cli-ey.1.1.5 (cli-directives): the old template header form is gone. The `%t` directive on the draft's first item replaced it (`template_directive_misplaced` replaced `template_header_misplaced`; the `template_header` span is now a `directive` span with directive=template). Shelf content IDs are unchanged (canonical text already excluded the header), and `bob capture-templates show` / the `draft` field now render the definition with " %t" appended to its first line, then a blank line. Reword any text here that still says "@template:" to "%t".

[2026-11-17T16:10:46Z · 1dh] 2026-11-17 triage (re-scope): templates are now spelled %t, not the older template-route spelling; write the record against %t.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-82: Record the decision that bulk capture templates are a declared expansion before parsing [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-ey.1.1.5][2] | Need status and template mentions to decide whether to add a note | 2 |
| read-by | [agent:research.1n.grk][3] | Need the template decision follow-up | 1 |
| read-by | [agent:research.2x.final][4] | Check overlap between open template decision-record task and %t redesign | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ey.1.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.1n.grk/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2x.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
