# Bead: bob-cli-st — Named link-start fit/full hints repeat the Pomodoro name inside the duration suffix

[Bead Pages](../README.md) / bob-cli-st

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sm.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sm.land.md) · **Size:** small
**Created:** 2026-12-01 13:46:32 EST

## Description

Original proposal: plan:202612/bare_start_fits_before_next_event.md, Phase cli-default-fit / bob-cli-sm.1 Out of scope (the phase omitted its requested PROPOSED FOLLOW-UP note). On bob-cli source d96ba06a, start_fit_token in event_conflict.rs always spells whole-item tokens. With an open FIX placeholder, Standup 1200-1230, work-item in sase.md, and BOB_NOW=2026-11-01 11:50:00, installed bob dry-run of ^sase:work-item#fix=5 reports event_conflict.fit = =fix2; the uncounted form reports default_fit.full = =fix5. Replacing the existing suffix with the fit gives ^sase:work-item#fix=fix2 and exits 2: names the Pomodoro both before and after =. ^sase:work-item#fix=2 succeeds. The formatter predates this epic (273e09a7, bob-cli-f6.4); sm intentionally reused it. Teach token composition the gesture context, keep whole-item named starts unchanged, and add counted fit/default full tests for named links. Same-type and all-type searches and last-week sweeps found no duplicate; the broad bob-cli-v hit concerns Clippy only. Active epics have no causal owner: bob-cli-28 introduced link grammar, while the defect is the later f6 warning formatter; sm explicitly excluded changing it. Size small: bounded formatter/call-site context and focused CLI regression tests.

---

\## Bug

- **Location:** `src/native/capture/event_conflict.rs::start_fit_token and named link-start call sites`

At 11:50 with FIX placeholder, 1200-1230 Standup, and sase work-item: dry-run ^sase:work-item#fix=5 emits =fix2; replacing its suffix yields ^sase:work-item#fix=fix2, refused as a duplicated name. Correct suffix =2 works. The default form similarly emits full =fix5 instead of a suffix-safe =5.

Named link-start users cannot paste the advertised duration token into the existing link gesture; whole-item replacement can lose the intended link operation.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-st: Named link-start fit/full hints repeat the Pomodoro name inside the duration suffix [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
