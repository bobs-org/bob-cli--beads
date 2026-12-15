# Bead: bob-cli-4o — Mac pom glossary strand describes a stale NO POMODORO flash schedule

[Bead Pages](../README.md) / bob-cli-4o

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.5e` · **Size:** small
**Created:** 2026-10-06 11:03:24 EDT

## Description

The `NO POMODORO` sentence in this strand is stale and should be rewritten to match the chezmoi README "Pomodoro menu bar" section, which is the mac pom spec.

Current text: "...which flashes as a green pill for its first minute on screen and then for one minute in every ten, restarting that cycle whenever the label reappears or the Mac wakes or unlocks."

Why it is wrong:

1. chezmoi commit 39f24434 (`feat(hammerspoon): flash NO POMODORO green every five minutes`, plan:202610/no_pomodoro_five_minute_flash.md) changed `MISSING_REMINDER_EVERY_SECONDS` from 600 to 300. That plan deliberately left this strand alone, so "one minute in every ten" has been wrong since then.
2. A follow-up tale proposed on 2026-10-06 (`sase_plan_no_pomodoro_delayed_first_flash.md`) keeps the label steady for its first minute on screen, flashes it for the second minute, and then keeps the existing one-minute-every-five-minutes windows. Those windows start at 5:00, 10:00, and so on after the label appears.

Proposed wording, once that tale has landed (check the chezmoi README first):

"...which stays steady for its first minute on screen, flashes as a green pill for its second minute, and then flashes for one minute every five minutes, counted from when it appeared. The cycle restarts whenever the label reappears or the Mac wakes or unlocks."

If that tale was rejected, describe the shipped behavior instead: "...for its first minute on screen and then for one minute in every five...".

---

\## Memory update

- **Path:** `glossary/mac-menu-bar-pomodoro-indicator.md`

The `NO POMODORO` sentence in this strand is stale and should be rewritten to match the chezmoi README "Pomodoro menu bar" section, which is the mac pom spec.

Current text: "...which flashes as a green pill for its first minute on screen and then for one minute in every ten, restarting that cycle whenever the label reappears or the Mac wakes or unlocks."

Why it is wrong:

1. chezmoi commit 39f24434 (`feat(hammerspoon): flash NO POMODORO green every five minutes`, plan:202610/no_pomodoro_five_minute_flash.md) changed `MISSING_REMINDER_EVERY_SECONDS` from 600 to 300. That plan deliberately left this strand alone, so "one minute in every ten" has been wrong since then.
2. A follow-up tale proposed on 2026-10-06 (`sase_plan_no_pomodoro_delayed_first_flash.md`) keeps the label steady for its first minute on screen, flashes it for the second minute, and then keeps the existing one-minute-every-five-minutes windows. Those windows start at 5:00, 10:00, and so on after the label appears.

Proposed wording, once that tale has landed (check the chezmoi README first):

"...which stays steady for its first minute on screen, flashes as a green pill for its second minute, and then flashes for one minute every five minutes, counted from when it appeared. The cycle restarts whenever the label reappears or the Mac wakes or unlocks."

If that tale was rejected, describe the shipped behavior instead: "...for its first minute on screen and then for one minute in every five...".

## Notes

[2026-10-08T16:59:03Z · 0yc.f0] The overdue minute pulse is now the first ten seconds, not five. When refreshing glossary:mac-menu-bar-pomodoro-indicator from the chezmoi README Pomodoro menu bar section, say the red +MM:SS count flashes at 1 Hz for +00:01 through +00:10 and then +MM:00 through +MM:10 each minute, and holds steady red from :11, until the continuously flashing OVERDUE badge at ten minutes. The 2026-10-08 +1's :00 to :05 wording is superseded. Do not revive the five-second window.

[2026-10-08T17:24:14Z · 0yc.f0--2] The overdue minute pulse is now the first ten seconds, not five. When refreshing glossary:mac-menu-bar-pomodoro-indicator from the chezmoi README Pomodoro menu bar section, say the red +MM:SS count flashes at 1 Hz for +00:01 through +00:10 and then +MM:00 through +MM:10 each minute, and holds steady red from :11, until the continuously flashing OVERDUE badge at ten minutes. The 2026-10-08 +1's :00 to :05 wording is superseded. Do not revive the five-second window.

[2026-10-23T21:19:19Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): the title defect (stale NO POMODORO flash schedule) was fixed by ba717105, which rewrote it to the Fibonacci φ Nm cadence. Still missing: the strand says the overdue count 'turns red' but omits the 1 Hz pulse in the first 10 s of each overdue minute (chezmoi README.md:78-82). Remaining scope is that one sentence.

[2026-11-17T16:10:32Z · 1dh] 2026-11-17 triage (re-scope): the NO POMODORO flash part was fixed by ba717105. Remaining: the overdue 1 Hz pulse in the first ten seconds of each overdue minute (chezmoi README L179-180) is still missing from the mac pom glossary strand, which only says the count turns red.

## +1 Evidence

> **+1** by `0xl` · 2026-10-06 18:28:15 EDT
> **Observed since:** 2026-10-06 18:22:20 EDT
>
> Independent report 2026-10-06: the strand still says 'one minute in every ten'; chezmoi pomodoro_countdown.lua currently flashes 1:00-2:00 then 1 min every 5 (MISSING_REMINDER_EVERY_SECONDS=300, FIRST_AFTER=60). A new tale (sase_plan_mac_pom_fibonacci_reminders.md) replaces that cadence with Fibonacci rests (1m, 1m, 2m, 3m, 5m, 8m, ... uncapped) between 60-second flash steps, and the label reads 'NO POMODORO φ 5m' during a step. Once it lands, rewrite the sentence from the chezmoi README 'Pomodoro menu bar' section, roughly: '...which rests for Fibonacci-many minutes (1, 1, 2, 3, 5, ...) between one-minute green-pill flash steps, showing the rest just taken as NO POMODORO φ Nm during each step, and restarts at φ 1m whenever the label reappears or the Mac wakes or unlocks.' If that tale is rejected, use the bead's existing five-minute wording.

> **+1** by `0yc` · 2026-10-08 10:44:47 EDT
> **Observed since:** 2026-10-08 10:39:50 EDT
>
> Independent check 2026-10-08: 'sase memory read glossary:"mac pom"' still says the NO POMODORO pill flashes 'for its first minute on screen and then for one minute in every ten', but chezmoi master already ships the Fibonacci steps (commit 9d4fbc06: missing_reminder_step, 'NO POMODORO φ 5m'). Use the Fibonacci wording from the previous +1. Bead bob-cli-57 covers the same strand's polling sentence, so one worker should refresh both from the chezmoi README 'Pomodoro menu bar' section. A new tale (sase_plan_mac_pom_overdue_minute_pulse.md, proposed 2026-10-08) will also make the overdue sentence stale. If it lands, change 'the +MM:SS count turns red' to say the red count also flashes at 1 Hz while its seconds read :00 to :05 each minute (+00:01 to +00:05, then +01:00 to +01:05, and so on), before the continuously flashing OVERDUE badge from ten minutes overdue.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4o: Mac pom glossary strand describes a stale NO POMODORO flash schedule [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0yc.f0--2][1] | checking existing notes before appending the ten-second pulse update from the approved plan | 3 |
| read-by | [agent:bob-cli-56.land][2] | See how a glossary memory task records its path field | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.0e.cdx][4] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][5] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0yc.f0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-56.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
