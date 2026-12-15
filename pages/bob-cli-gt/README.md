# Bead: bob-cli-gt — bob periods brief credits every linked task the whole Pomodoro while root rows split it, so tasks outrank their own roots

[Bead Pages](../README.md) / bob-cli-gt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** medium
**Created:** 2026-11-03 22:26:29 EST · **Closed:** 2026-11-04 17:04:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gp][1] | Monday Review automation drafts from bob periods brief and inherits this defect |
| related | [bead:bob-cli-gs][2] | Both change linked_minutes in brief.rs; coordinate to avoid collisions |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gp/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gs/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs linked_minutes / week_time`

`bob periods brief 2026-W41 -f md` prints the root `sase_blog · 1h 33m (5%)` above its own task `sase_pre_blog#^dynamic-agents-md · 1h 40m`. The gtd_daily task rows add up to more than their root in every week checked: W28 4h 15m + 3h 15m + 2h 15m vs a 6h 30m root; W34 12h 20m vs 7h 11m; W35 8h 00m vs 2h 19m. W30's `sase_better_chops#^bugyi-chops` (1h 15m) is a single session that links 20 tasks.

Root cause: root rows come from the stats `root_parent` lanes, which split a multi-link Pomodoro across its links. Task rows come from `linked_minutes`, which adds the whole `session.counted_minutes()` to every linked task. Fix: split task minutes the same way the lanes do, or label them as unsplit session minutes in the JSON and Markdown.


Review drafters can't copy per-task minutes without contradicting the root totals. Every bob-cli-gr phase from W41 to W27 left those minutes out.

## Notes

[2026-11-04T22:04:22Z · bob-cli-h8.3] task minutes split with split_minutes so rows never outrank root: new test asserts 40m across two links splits 20/20; live W41 sase_blog task 1h00m vs root 1h33m, no task outranks its root

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gt: bob periods brief credits every linked task the whole Pomodoro while root rows split it, so tasks outrank their own roots [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.3][2] | Need gs gt scope for brief-attribution phase | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Check status of task beads the epic was meant to close | 1 |
| read-by | [agent:research.3b.cdx][4] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.mus][6] | research top beads needs bead detail for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
