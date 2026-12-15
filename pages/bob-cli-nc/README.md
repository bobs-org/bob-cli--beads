# Bead: bob-cli-nc — Switch the gtd\_daily #pre #sync chore to bob tick -a after the bob-tick soak week

[Bead Pages](../README.md) / bob-cli-nc

**Status:** ◈ snoozed · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nb.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nb.land/README.md) · **Size:** small
**Created:** 2026-11-18 18:55:02 EST

## Snooze

> **Until:** 2026-11-26 09:00:00 EST
> **Snoozed by:** `bob-cli-nb.land` · 2026-11-18 18:55:12 EST
>
> Wait for the one-week bob-tick soak on the Mac (cut over 2026-11-18) before retiring the manual sync chore

## Description

\## Feature proposal

After a one-week soak of the Mac's new `*/5 bob-tick` cron job (cut over 2026-11-18 by epic bob-cli-nb), change the recurring morning chore in the Bob vault note `gtd_daily.md` from `#task #gtd #pre #sync Run `gcal sync -n 2` + `gkeep pull` + `gmail sync`` to run `bob tick -a` instead. `bob tick -a` runs every non-off step now (gcal with yesterday on the day's first run, gmail, the manual gkeep step, refs, projects, tasks) in the fixed order and reports one receipt.

Before editing, confirm the soak was clean: `cronctl logs bob-tick --machine mac` shows gcal runs at least 60 minutes apart, readiness waits instead of mail overnight, and `ssh mac 'bob tick -s'` shows every step succeeding. Edit only the open (unchecked) recurring instance; read `sase/memory/obsidian.md` (via /sase_memory_read) first for vault conventions.

Proposed by bob-cli-nb.5 note #1 (PROPOSED FOLLOW-UP), recorded by the bob-cli-nb land agent.


The bob-cli-nb plan deliberately deferred this chore change until the new tick schedule had soaked for a week on the Mac; changing it in the epic would have retired the manual fallback before the cron path was proven.

## Notes

[2026-11-18T23:55:12Z · bob-cli-nb.land] Snoozed until 2026-11-26T09:00:00-05:00 (in 8d). Reason: Wait for the one-week bob-tick soak on the Mac (cut over 2026-11-18) before retiring the manual sync chore

[2026-11-20T18:33:04Z · bob-cli-nu.8] Coordination from bob-cli-nu.8 (command chips adopt, 2026-11-20): the gtd_daily.md #pre #sync open row is now a command chip — `Run `run[Sync calendar and inboxes]: bob gcal sync -n 2 && bob gkeep pull && bob gmail sync``. When this task switches the chore to bob tick -a, keep the chip form: write `run: bob tick -a` inside the code span (for example `Run `run: bob tick -a``), so the row stays one click or ⌘↵ through Command Mode. Edit only the open instance, as before; the Done & Canceled history keeps the old text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nc: Switch the gtd_daily #pre #sync chore to bob tick -a after the bob-tick soak week [snoozed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nu.8][1] | Leave command-chip coordination notes per adopt phase step 8 | 1 |
| read-by | [agent:research.5k.cld][2] | GTD sync row may change to bob tick -a; affects command chip adoption | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5k.cld/README.md

<!-- sase:referenced-by:end -->
