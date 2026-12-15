# Bead: bob-cli-gw — bob periods brief Bryan's words duplicates Work Log lines, truncates later days, sorts by link text, and mangles link-only notes

[Bead Pages](../README.md) / bob-cli-gw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-gr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md) · **Size:** medium
**Created:** 2026-11-03 22:27:19 EST · **Closed:** 2026-11-05 19:55:03 EST

## Description

\## Bug

- **Location:** `src/native/periods/brief.rs bryans_words_section, work_log_entries, pomodoro_notes`

`bob periods brief 2026-W37 -f md` shows exactly 40 `## Bryan's words` entries (Sep 7: 11, Sep 8: 7, Sep 9: 22) and none for Thu Sep 10 – Sun Sep 13. W36 and W35 also stop at exactly 40, losing the last days. Four defects in `bryans_words_section` / `pomodoro_notes`:
1. **Duplicates + truncation** (bob-cli-gr.7 note #1): `work_log_entries` (a task's mirrored WORK LOG, linked as `done/bob_done` with no block anchor) and `pomodoro_notes` (the daily-note Pomodoro child) both emit the same line. Nothing dedups them before `truncate(40)`.
2. **Order** (bob-cli-gr.12 note #1): the sort key is `(date, link)`, so same-day entries come out alphabetical by link text. W32 Aug 9 shows 0920, then 1605, then 0725. Sort by date only, with a stable sort.
3. **Mangled bare links** (bob-cli-gr.10 note #1): `trim_start_matches(['[', ']', 'x', ' '])` strips the `[[` from a link-only child such as `- [[sase_better_tasks]]` (2026/20260817), which yields `[[2026/20260817|sase_better_tasks]]]]`. The same trim eats a leading `x` from real notes ("xprompt …"). Trim only a checkbox prefix, and skip children that are only a wiki-link.
4. **Nested links** (bob-cli-gr.17 note #2): a W27 line containing `[[sase]]` renders as the stray fragment `[[2026/20260629|sase]]]] · sase]]` because `note_link` nests the raw text inside an alias. Strip or escape wiki-links in alias text.
Fix: dedup by (date, text) and prefer the block-anchored daily-note link. Cap per day, or report what was cut.


Drafters lose the second half of the week's verbatim quotes and must work around corrupted link text. The Review rule 'quote Bryan only verbatim, with a link' becomes unsafe.

## Notes

[2026-11-06T00:55:03Z · bob-cli-h8.land] Fixed by bob-cli-h8.9 in 75bb6c62. Bryan's words are deduped by (date, text) preferring daily-note links, sorted stably by date only, capped at 10 per day and 40 overall round-robin, with an exact checkbox trim, link-only children skipped, and wikilink aliases flattened. Regression test passes on master 723af324.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gw: bob periods brief Bryan's words duplicates Work Log lines, truncates later days, sorts by link text, and mangles link-only notes [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-gr.land][1] | Check links and status after creation | 1 |
| read-by | [agent:bob-cli-h8.land][2] | Check status of task beads the epic was meant to close | 2 |
| read-by | [agent:research.3b.cdx][3] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][4] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3b.mus][5] | research top beads needs final ranking details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-gr.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-h8.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
