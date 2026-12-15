# Bead: bob-cli-cf — A \[fresh::\] stamp lands on a closed Pomodoro ledger line and becomes part of its theme name

[Bead Pages](../README.md) / bob-cli-cf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.14l](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.14l.md) · **Size:** large
**Created:** 2026-10-26 11:38:31 EDT · **Closed:** 2026-10-26 15:32:29 EDT

## Description

\## Bug

- **Location:** `bob-plugins Pomodoro reopen/status gesture (suspected task-status-cycler) writing [fresh::] onto ## Pomodoros lines; vault 2026/20261025.md:38`

Vault commit `dcbe953f` (kellys-mbp, 2026-10-25 10:36:47 -0400) changed the closed Pomodoro
line `- [x] (**1020-1035** [t:: 15m]) — VIBE` in `2026/20261025.md` to
`- [ ] (**1020-1035** [t:: 15m]) — VIBE [fresh:: 2026-10-25]`, stripped the 🍅 marks from
its six Task Link children, and in the same commit moved three linked `sase.md` tasks from
`[/]` to `[*]`. That looks like a Pomodoro reopen gesture (suspected: the bob-plugins
task-status-cycler Pomodoro reopen path) running a generic `fresh` stamper on the ledger
line itself. The line was later re-closed and still carries the stamp
(`git -C ~/bob log -S"VIBE [fresh:: 2026-10-25]" -- 2026/20261025.md`).

Second symptom: Stats reads the stamp as part of the Pomodoro name.
`bob stats show worked -a -f json -g day -r 2026-10-25..2026-10-25` reports a theme part
`VIBE [FRESH:: 2026-10-25]` (15m) beside `VIBE`, and `theme_hues` gains a
`vibe [fresh:: 2026-10-25]` entry with its own hash hue.


Every theme consumer (Stats Themes panel, `bob themes` catalog, plan budget, Recent
suggestions, and the planned Day strip theme lane) sees a bogus theme and splits that day's
VIBE minutes in two. Pomodoro ledger lines must never carry freshness stamps. Fix the stamper
guard; whether name parsing should also ignore inline `[field:: …]` runs is a separate call.

## Notes

[2026-10-26T19:32:29Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Resolved by batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.1. Root cause: task-status-cycler reopenActivePomodoroTask -> setActiveCheckboxStatus -> stampFreshnessOnEditorLine, with canonical placement accepting any open checkbox. Fix: bob-cli c4922e66 (stamp_inner refuses Pomodoro ledger rows via is_pomodoro_ledger_line; docs/freshness.md) and bob-plugins 0bf8920 (canonical JS freshnessStampLine/Keep/SetRefresh guard plus cycler/nav/block-id caller guards; linked task sources still stamp). Live repair through Bryan-approved gate custom-8b415073: 2026/20261025.md:38 is now '- [x] (**1020-1035** [t:: 15m]) — VIBE', vault-sync 0db2992e; stats 2026-10-25 total 205, VIBE 80, polluted theme part and theme_hues key gone. Lander: a later concurrent deploy had overwritten bob-ledger-tools without the guard; lander re-synced from master 35bda67, bob plugins list 8 synced / 0 drift, guards present in all four vault plugins; vault-wide grep finds 0 fresh-stamped Pomodoro ledger lines; just check green on master. theme_field_strip = writers honored (parser unchanged).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cf: A [fresh::] stamp lands on a closed Pomodoro ledger line and becomes part of its theme name [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.1--5][1] | Confirm underlying task remains open for the batch lander | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][2] | Confirm the close was recorded | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][3] | Rank batch-14 candidates and check ownership | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
