# Bead: bob-cli-gv — bob periods brief gives no count behind the Finished/Dropped cap, so drafts cannot write the callout's +N more

[Bead Pages](../README.md) / bob-cli-gv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** small
**Created:** 2026-11-03 22:27:01 EST · **Closed:** 2026-11-05 19:54:59 EST

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs finished_section, dropped_section, render_finished`

The weekly v1 callout asks for "`^prj` completions first, then at most 7 tasks, then `+N more`". `bob periods brief 2026-W43 -f md` prints at most 7 Finished rows and 7 Dropped rows but no count of what was cut. The Done fact can't stand in for that count: it excludes the daily `^gtd` rows that Finished includes. W31's vault has 51 completions against Done 48; W30 matched (55 vs 55). Drafters fell back to phrases like "+more of 60 Done" (W29).

Root cause: `finished_section` and `dropped_section` call `truncate(ctx.finish_cap)` without recording the pre-truncation length. The Done fact comes from the stats report on a different basis. Fix: emit `total` (and `more = total - shown`) for Finished and Dropped in JSON, and print `+N more` in `-f md`.


Every weekly Review either omits the +N more tail the callout requires or invents a basis for it.

## Notes

[2026-11-06T00:54:59Z · bob-cli-h8.land] Fixed by bob-cli-h8.9 in 75bb6c62: additive finished_total/finished_more and dropped_total/dropped_more, plus '+N more' in -f md. Its regression tests in tests/cli/periods.rs pass on master 723af324 (h8 land agent just check: 3202/3202 CLI tests, 65 periods tests ok).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gv: bob periods brief gives no count behind the Finished/Dropped cap, so drafts cannot write the callout's +N more [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Confirm whether brief bead was closed by phase h8.9 | 3 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
