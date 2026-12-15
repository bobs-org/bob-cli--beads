# Bead: bob-cli-e3 — Re-run the task-theme ledger replay two weeks after seeding and retune note defaults

[Bead Pages](../README.md) / bob-cli-e3

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-dm.land` · **Size:** large
**Created:** 2026-10-29 01:29:52 EDT

## Snooze

> **Until:** 2026-11-12 09:00:00 EST
> **Snoozed by:** `bob-cli-dm.land` · 2026-10-29 01:32:41 EDT
>
> Needs two weeks of post-seeding links (seeded 2026-10-28) before the replay is meaningful

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-dm][1] | Epic that shipped the PT13 suggestion rule and seeded the defaults this task retunes |
| related | [bead:bob-cli-e2][2] | Active epic that added theme: PLAN to gtd_daily.md and retired the daily-review suggestion step |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-dm/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e2/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-dm.9 note #1 (epic bob-cli-dm, phase seed-defaults), and required by the
seed-defaults section of plan:202610/task_theme_suggestions.md. The bob-cli-dm land agent
filed it.

On 2026-10-28, bob-cli-dm.9 seeded the first Pomodoro theme note defaults in ~/bob (vault
commit 25e44d44):
- dev.md `theme: BUILD`
- love.md `theme: CHORE`
- job.md `theme: WRITE`
- sase_blog.md `theme: WRITE`
- job_2026.md `theme: CHORE`
- dev_plex_hack_patch.md `theme: CHORE`

bob-cli-e2.3 later added `theme: PLAN` to gtd_daily.md, which replaced the retired
"daily review" suggestion step. These defaults drive the PT13 suggestion rule
(docs/pomodoro-themes.md) in capture completion, `bob ref today`, the Obsidian
Link-to-today picker, the Task Card, and Bob Mac Capture.

The research report
research:202610/task_theme_suggestions_and_overrides/task_theme_suggestions_and_overrides.md
(read it with `sase artifact read`) predicted the following from a ledger replay:
- the suggestion matches the chosen theme on about 78–80 % of links;
- about 88 % for re-linked tasks;
- at most about one linked task in four should ever carry a `[theme:: X]` field.

Around 2026-11-12 (two weeks after seeding), do the following:
1. Re-run that ledger replay over the post-seeding daily notes. Measure the match rate per
   declaring note, and count the `[theme::]` fields that deliberate choices wrote. Use
   `bob query`, or a scan for `[theme::` / `(theme::` on task lines.
2. Retune the note defaults where a note's links mostly chose another theme. Edit only
   `theme:` frontmatter, then confirm with `bob themes suggest`. Never invent `[theme::]`
   fields or fake history.
3. Decide whether a read-only `theme_default_drift` hint is worth adding to
   `bob themes list` (for example, a default whose recent links disagree with it most of
   the time). If so, follow PT3's +5 ms warm p95 budget and sase/memory/cli_rules.md.

---

\## Feature proposal

Around 2026-11-12, replay the post-seeding Pomodoro ledger against the PT13 suggestion rule, retune the seeded theme: note defaults, and consider a read-only theme_default_drift hint in bob themes list.

bob-cli-dm shipped the suggestion rule and seeded the defaults; meaningful retuning needs two weeks of real links that did not exist when the epic landed.

## Notes

[2026-10-29T05:32:41Z · bob-cli-dm.land] Snoozed until 2026-11-12T09:00:00-05:00 (in 14d). Reason: Needs two weeks of post-seeding links (seeded 2026-10-28) before the replay is meaningful

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-e3: Re-run the task-theme ledger replay two weeks after seeding and retune note defaults [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-dm.land][1] | Confirm links and status after timed-out link add | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-dm.land/README.md

<!-- sase:referenced-by:end -->
