# Bead: bob-cli-hk — Re-stamp the running Pomodoro clock when Obsidian block-id-prompt naming retypes its linked tasks

[Bead Pages](../README.md) / bob-cli-hk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hc.land` · **Size:** medium
**Created:** 2026-11-05 17:23:32 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hc.4][1] | Proposed this follow-up; its commit d751cf3 in bob-plugins added the shared offclock_types clock resolver to reuse |
| related | [bead:bob-cli-j1][2] | Both touch block-id-prompt gesture writers; preserve the independent naming clock work |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hc/bob-cli-hc.4.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-j1/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-hc.4 (PROPOSED FOLLOW-UP note #1, 2026-11-05), triaged by the bob-cli-hc land agent.

Since bob-cli-hc (offclock_types), a task's effective type can decide its clock: an area/project note's `offclock_types:` list sends only listed types off the clock (live vault: `love.md` and `body.md` carry `offclock_types: [MEET]`). bob-cli's `bob capture-pomodoro-name` re-stamps a running entry's `[t::]` / `[off::]` key after naming retypes its linked tasks (commit e6122f7a, bob-cli-hc.2).

The Obsidian naming path has no matching clock writer: bob-plugins `plugins/block-id-prompt/src/078-pomodoro-theme-write.js` retypes linked tasks through `api.themes.setTaskTheme` (set/clear/merge outcomes), and nothing in `plugins/block-id-prompt/src/` stamps `[off::]` or calls ledger-tools' `taskEffectiveOffClock`. So naming a running love entry `MEET` from Obsidian leaves it `[t::]` until the close re-stamps it, and the Now card, home chips, and Mac menu-bar indicator show Worked meanwhile. Closed rows are unaffected because the close re-stamps from the links it keeps.

Desired: when block-id-prompt naming renames a timed open entry and retypes its linked tasks, recompute that entry's clock key from its counted Task Links after the retypes, in the same write. Reuse ledger-tools' shared counted-links resolver (`taskEffectiveClockResolution` / `taskEffectiveOffClock` in `plugins/bob-ledger-tools/src/036-pomodoro-clock.js`) rather than adding a second clock rule, and match bob-cli's `capture-pomodoro-name` behavior. See docs/capture.md "What counts" (row: "Naming a timed open entry ...").

---

\## Feature proposal

When block-id-prompt naming renames a timed open Pomodoro and retypes its linked tasks, recompute that entry's [t::]/[off::] key from its counted Task Links in the same write, reusing ledger-tools' shared clock resolver, matching bob capture-pomodoro-name.

The approved bob-cli-hc plan (plan:202611/offclock_types.md, plugin-mirror phase) explicitly said to leave the Obsidian naming path alone and record this as a follow-up; the epic's plugin scope was only the shared clock resolver and vectors.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hk: Re-stamp the running Pomodoro clock when Obsidian block-id-prompt naming retypes its linked tasks [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hc.land][1] | Confirm the link and ready status landed after a timeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hc.land/README.md

<!-- sase:referenced-by:end -->
