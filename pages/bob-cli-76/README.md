# Bead: bob-cli-76 — Bob Mac Capture copy for project pull-in (trigger: project\_empty) rows

[Bead Pages](../README.md) / bob-cli-76

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-74.land` · **Size:** medium
**Created:** 2026-10-13 02:15:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-73][1] | 73 is another Bob Mac Capture rendering change for bob capture project-blocking results |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-73/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Bob Mac Capture should render bob capture `unblocked[]` / `still_blocked[]` rows whose `trigger` is `project_empty` with their own copy instead of as ordinary linked successors: in the live preview and in the post-submit notification line, a linked pull-in reads like `🔓 Next in FIX: Ship the outcome! · project has no open tasks`, a surfaced row (`link: null`, status unchanged, `hide_removed: true`) reads `🔓 Surfaced: Ship the outcome! (Ready) · project has no open tasks`, and still-blocked project rows add `· no open tasks` (docs/task-dependencies.md §12.10 Reporting → Notice text, which already names the Mac notification line). The JSON is additive and already shipped by bob-cli-74 (bob-cli 309e98a: `trigger`, `hide_removed`). Root cause: the Mac app ignores `trigger` and so pull-in rows render as plain linked successors (by design for bob-cli-74).


Proposed by bob-cli-74.6 note #2. bob-cli-74's plan listed Bob Mac Capture code as out of scope (the JSON change is additive and pull-in rows render acceptably as linked successors), so the distinct copy is a separate Swift change in the bob-mac-capture repo.

## Notes

[2026-10-13T21:33:32Z · bob-cli-7c.land] INTEGRATION (bob-cli-7c land agent): since bob-cli-7c.7 (bob-mac-capture 395c521/6c4209b), project pull-ins arrive as offer.group == project_finished. The in-panel pull-in choice step already labels trigger project_empty rows 'project finished' (CapturePullInChoice.swift). CaptureCore/CaptureSuccessorPresentation.swift (preview cards and notification line) still ignores trigger. A linked pull-in now happens only when picked; an unpicked one reports not_linked: not_selected ('not pulled in'). Remaining scope is the preview/notification copy, rewritten for picked vs not-pulled-in pull-ins.

[2026-11-17T16:11:32Z · 1dh] 2026-11-17 triage (re-scope): only the preview and notification copy in CaptureSuccessorPresentation.swift remain; the pull-in choice step already labels these rows.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-76: Bob Mac Capture copy for project pull-in (trigger: project_empty) rows [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7c.land][1] | Check whether this pre-Successor-Offers task conflicts with or is superseded by bob-cli-7c | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
