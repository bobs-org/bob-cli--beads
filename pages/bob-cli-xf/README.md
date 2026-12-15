# Bead: bob-cli-xf — Ended-period briefs count Rotten Log step, stay, and drop rows as keeps

[Bead Pages](../README.md) / bob-cli-xf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-x9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-x9.land.md) · **Size:** small
**Created:** 2026-12-12 20:15:26 EST

## Description

Proposed by bob-cli-x9.3 (PROPOSED FOLLOW-UP note #2), triaged by the bob-cli-x9 land agent.

`bob periods brief` reports "Kept 3+" two different ways. The current period reads the task's `[keeps:: N]`. An ended period counts every dated Rotten Log entry up to the period's end (`docs/periods.md`: "Ended periods count dated Rotten Log entries"). Rotten Logs also hold step, stay, and drop rows such as "🍂 Next → Ready · after 2 keeps", and each of those adds one to "kept N×".

The phase found a live example: for 2026-W49 one task shows 5 keeps where its log has 4 counted keeps. So the number can change when the week closes, with no edit to the task.

**Fix.** Count only rows that record a keep ("kept N×"), or read the newest "kept N×" tally at or before the period's end. The reader is now in one place, `src/native/periods/rotten_log.rs`. Check the docs wording and the `>= 3` threshold at the same time. This is documented behavior, so confirm the intended meaning at triage.

---

\## Bug

- **Location:** `src/native/periods/rotten_log.rs and src/native/periods/brief.rs still_open_section (ended periods)
`

Give a task a Rotten Log with two "kept N×" rows and one "🍂 Next → Ready · after 2 keeps" row, then run `bob periods brief` for the ended week that contains them: it is listed as kept 3×. The current-week brief uses `[keeps:: 2]` and does not list it.


AI-drafted weekly and quarterly reviews can overstate how often a task was kept.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xf: Ended-period briefs count Rotten Log step, stay, and drop rows as keeps [ready]"]
```
