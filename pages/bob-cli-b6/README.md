# Bead: bob-cli-b6 — just docs-check fails: docs/develop/decisions.md not regenerated after the open-pdf-writes-are-coordinated decision

[Bead Pages](../README.md) / bob-cli-b6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** xsmall
**Created:** 2026-10-23 17:10:09 EDT · **Closed:** 2026-11-17 11:05:55 EST

## Previously Closed

> ↺ Closed 2026-10-24T08:27:45Z · done
>
> (none)
>
> Reopened 2026-11-04T18:09:37Z by a +1 from @bob-cli-h3.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-at][1] | bob-cli-at.7 added the decision strand without regenerating docs |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-at/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just docs-check (generated drift: docs/develop/decisions.md)`

`docs/develop/decisions.md` is generated from `sase/memory/decisions/`. Commit 134016ce
(epic bob-cli-at phase .7, closed) added the decision strand
`open-pdf-writes-are-coordinated` but did not regenerate the page, so on master 7e3bdb2e:

\```
$ just docs-check
bob-docs lint: ok
out of date: docs/develop/decisions.md (run just docs-gen)
docs-check: FAILED (generated drift, exit 1)
\```

`grep -c open-pdf-writes-are-coordinated docs/develop/decisions.md` returns 0. Deterministic:
it is a stale generated file, not intermittent. Fix: run `just docs-gen`, review that only
the decisions page changes, and confirm `just docs-check` passes. Found by the bob-cli-an.6
lander. (The six undocumented `BOB_REF_*` controls that bob-cli-an.6.5 reported earlier no
longer fail `bob-docs lint`; 134016ce's docs consolidation covered them.)

## Notes

[2026-10-24T08:27:45Z · bob-cli-an.6.6.land] Resolved on master by a08581d8 (13i, 2026-10-23 18:54 EDT), which regenerated docs/develop/decisions.md (+50 lines; grep -c open-pdf-writes-are-coordinated now 1). Lander bob-cli-an.6.6 reran just docs-check on master a08581d8 plus its landing diff: 'generated contract content is up to date', 'docs-check: all implemented gates passed'. Phases bob-cli-an.6.6.3 #1 and bob-cli-an.6.6.4 #4 proposed this same follow-up; routed here and closed as done.

[2026-11-17T16:05:55Z · 1dh] Obsolete: 3e33c5ce (2026-11-04 19:21Z, after the 18:09Z +1) regenerated docs/develop/decisions.md; `bob-docs gen --check` exits 0 at f6924787. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-h3.land` · 2026-11-04 13:09:37 EST
> **Observed since:** 2026-11-04 13:09:37 EST
>
> Proposed by bob-cli-h3.2 note #1; independently reproduced during h3 landing on bob-cli cf2e3c9f: just docs-check passes lint, then exits 1 at generated drift with only docs/develop/decisions.md out of date. This is the same missing generated-page refresh remediation as b6. New source change bbb5856f (2026-11-04) added ended-synced-meetings-are-born-done and updated synced-meetings-link-by-phase without updating the generated decisions page; it is unrelated to h3. Checked same-type/all-type searches, last-week tasks, and active epic scopes: no causal active epic owns that standalone gcal commit. No duplicate task created.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b6: just docs-check fails: docs/develop/decisions.md not regenerated after the open-pdf-writes-are-coordinated decision [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.land][1] | Lander bob-cli-an.6.6: verify whether b6 is resolved before triaging duplicate follow-ups | 2 |
| read-by | [agent:bob-cli-ea.land][2] | Check whether generated-docs drift task b6 is resolved | 1 |
| read-by | [agent:bob-cli-h3.2--1][3] | Confirm the existing closed task reference for unchanged docs-check drift | 1 |
| read-by | [agent:bob-cli-my.land][4] | Determine whether generated glossary drift duplicates the existing generated-doc drift report | 1 |
| read-by | [agent:bob-cli-qm.2--2][5] | Check prior tracking and resolution for docs-check drift in docs/develop/decisions.md | 1 |
| read-by | [agent:gp--code][6] | Compare the current regenerated decision link issue with this previous generated-doc freshness task | 1 |
| read-by | [agent:research.3b.cld][7] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ea.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-h3.2.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qm.2.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
