# Bead: bob-cli-gp — Monday athena job drafts closed period Reviews once pilot drafts prove useful

[Bead Pages](../README.md) / bob-cli-gp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gh.land/README.md) · **Size:** large
**Created:** 2026-11-03 17:32:38 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gh][1] | Proposed by bob-cli-gh.9 rollout; uses bob periods brief/draft and the v1 agent callouts |
| related | [bead:bob-cli-gs][2] | Monday Review automation drafts from bob periods brief and inherits this defect |
| related | [bead:bob-cli-gt][3] | Monday Review automation drafts from bob periods brief and inherits this defect |
| related | [bead:bob-cli-j2][4] | Monday automation should wait for v2 drafts; these follow-ons improve the brief it would use |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gs/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gt/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j2/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

An athena job that runs every Monday and drafts the `## Review` of each closed week whose Review is still `empty`, plus each closed quarter on the first Monday of a new quarter and the closed year on the second Monday of January, by launching an agent with the note's own instructions ("Update 2026/2026-W45.md") so it takes every number from `bob periods brief <id> -f md` and saves only through `bob periods draft`. Enable it only after four pilot weeks in which at least 50% of agent drafts were kept or edited (review state `drafted`/`edited`/`reflected`, not deleted). Proposed by bob-cli-gh.9 (PROPOSED FOLLOW-UP #1); the epic plan's rollout phase asked for this automation follow-up to be filed. Evidence: plan:202611/period_notes_and_stats_strips.md (rollout phase), pilot drafts for 2026-W44 and 2026-Q3 committed in the vault by bob-cli-gh.9.


The bob-cli-gh epic deliberately shipped manual review rituals (gtd_daily.md Monday weekly review, calendar-anchored quarterly and yearly reviews) and two pilot drafts; it never scoped unattended agent launches. Whether automation is worth it depends on four weeks of pilot evidence that does not exist yet.

## Notes

[2026-11-04T03:32:21Z · bob-cli-gr.land] bob-cli-gr (2026-11-03) backfilled 17 weekly Reviews, W27–W43, through bob periods brief/draft. These are backfill drafts, not the Monday pilot weeks this task's gate counts. Brief defects those phases found, which an automated drafter would inherit: bob-cli-gs (done/ archive paths), bob-cli-gt (unsplit task minutes), bob-cli-gu (Still open uses today's vault), bob-cli-gv (no +N more basis), bob-cli-gw (Bryan's words dedup, order, and truncation), bob-cli-gx (md rendering). bob-cli-gy covers the plan-archive leak when agents commit vault edits with /sase_git_commit.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gp: Monday athena job drafts closed period Reviews once pilot drafts prove useful [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Need the candidate report: may depend on pilot drafts produced by bob-cli-gr and on brief quality | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3u.final][3] | Check the pilot gate for automating period reviews | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3u.final/README.md

<!-- sase:referenced-by:end -->
