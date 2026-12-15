# Bead: bob-cli-e5 — Remove the retired review homes kind and daily-review theme phrase from Bob Mac Capture

[Bead Pages](../README.md) / bob-cli-e5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-e2.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-e2.land.md) · **Size:** small
**Created:** 2026-10-29 01:53:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e2][1] | e2 retired homes kind review and theme source review, which made this Swift copy dead |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e2/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-dm.land in bob-cli-e2 note #2, item (3); triaged by the bob-cli-e2 land agent.

bob-cli-e2 (retire-review phase, bob-cli 511c7ad7) retired the homes `kind: "review"` and the PT13 theme suggestion `source: "review"` ("daily review suggests X"). Bob Mac Capture still carries both as dead code:
- Sources/CaptureCore/PomodoroHomes.swift: `CaptureAgendaHomesKind.review` plus its `"review"` decode and encode arms (about lines 179-203).
- Sources/CaptureCore/CaptureTaskThemePresentation.swift: the `case "review": return "daily review suggests ..."` arm (lines 24-25) and the doc comment on line 10, which still cites a `daily review suggests X` phrase that `format_task_theme_row` in bob-cli src/native/capture/output.rs no longer emits.

Remove them. An unknown "review" then decodes to `.other("review")` and renders the "no default here" fallback, which matches bob's current contract. A grep found no `.review` or `daily review` use in Tests/ or elsewhere in Sources/. Verify with the macOS CI build and tests.


The approved bob-cli-e2 plan explicitly scoped Bob Mac Capture out ("It decodes homes.kind and theme source tolerantly (unknown values become .other), so retiring review needs no Swift change"). Runtime behavior is already correct, so this is optional dead-copy cleanup in a separate repo with macOS-only verification, not epic work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e5: Remove the retired review homes kind and daily-review theme phrase from Bob Mac Capture [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
