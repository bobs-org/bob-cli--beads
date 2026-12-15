# Bead: bob-cli-gu — bob periods brief Still open reports today's vault for closed periods (blocked projects, keeps, no-linked-minutes rows)

[Bead Pages](../README.md) / bob-cli-gu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** large
**Created:** 2026-11-03 22:26:47 EST · **Closed:** 2026-11-05 19:55:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gx][1] | Both edit still_open_section in brief.rs |
| related | [bead:bob-cli-iy][2] | Both edit still_open_section in brief.rs; gu fixed as-of-date, this covers lane filter and cap tail |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gx/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-iy/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs still_open_section`

In a past-week brief such as `bob periods brief 2026-W42 -f md` (and W39–W27), every `## Still open, as of today` list shows the vault as of today:
- **Blocked projects** listed sase_better_plans, sase_goals, sase_projects, and sase_remote. None was blocked at the W42 week-end vault commit 67dc4f288 (bob-cli-gr.2 note #1).
- **Kept 3+ times** listed two sase_memory_plan refs that were kept for the third time on 2026-11-02. Their note did not exist at the W39 week-end commit (bob-cli-gr.1 note #2).
- **No linked minutes** listed the 2026-11-03 Disney Movie Night calendar Event Task, plus tasks created 2026-10-27 or later (bob-cli-gr.1 note #4).

From W34 back to W27, every Still open item failed that week's end-of-week snapshot.

Root cause: `still_open_section` builds every list from the live vault and never checks the span end (`ctx.observed_end`). It uses `freshness::scan::scan(&ctx.vault)`, `is_open`, `is_blocked` (today's `#prj_is_blocked` tag), and `parse_keeps` (today's `[keeps:: N]`). Some of this history is recoverable: keeps from dated ROTTEN LOG entries, creation from `[created::]`. Blocked state is not recoverable without history, so the fix needs a semantics decision. Options include gating each list at the span end, or omitting or flagging lists that can't be reconstructed for periods that ended more than N days ago.


The weekly v1 callout asks for "Still open" items, but for any backfilled or older closed period the brief's list is wrong. The bob-cli-gr phases left Still open out of most W39–W27 drafts. Monday automation (bob-cli-gp) drafts the week that just closed, so it would see this problem at a smaller scale.

## Notes

[2026-11-06T00:55:12Z · bob-cli-h8.land] Fixed by bob-cli-h8.10 in a3aa2149 (decision still_open_past=rebuild). For ended periods, the section is titled as of span end. Kept 3+ counts dated Rotten Log entries up to span end. No linked minutes is rebuilt as created on or before the end, open at the end, with no linked minutes. Blocked projects is omitted with as_of/omitted_reason. Documented in docs/periods.md. Brief tests pass on master 723af324.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gu: bob periods brief Still open reports today's vault for closed periods (blocked projects, keeps, no-linked-minutes rows) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.10][2] | need gu task details for still-open semantics | 1 |
| read-by | [agent:bob-cli-h8.land][3] | Verify close results | 2 |
| read-by | [agent:research.3b.cdx][4] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.mus][6] | research top beads needs final ranking details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.10/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
