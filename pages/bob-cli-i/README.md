# Bead: bob-cli-i — bob-navigation-hotkeys: plain scheduled-property picker write doesn't thread picker baseDate as today for Blocked marking

[Bead Pages](../README.md) / bob-cli-i

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tu.f0.f0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.tu.f0.f0.md) · **Size:** small
**Created:** 2026-08-06 09:28:21 EDT · **Closed:** 2026-08-06 15:22:12 EDT

## Description

In BulletPropertyPickerModal.applySelectedValue (plugins/bob-navigation-hotkeys/main.js, bob-plugins repo), the generic (non-priority, non-project-frontmatter) branch calls this.plugin.setBulletPropertyValue(...) without a `today` option:

    return await this.plugin.setBulletPropertyValue(
      this.editor,
      this.cursor,
      this.selectedPropertyItem.property.name,
      item.value,
      {
        filePath: this.filePath,
        expectedLine: this.lineText,
        scheduleLog: options.scheduleLog,
      },
    );

setBulletPropertyValue forwards to setInlineBulletPropertyValues, whose blocking check falls back to `options.today instanceof Date ? ... : new Date()` -- i.e. real wall-clock time -- when deciding whether a chosen `scheduled` date is "future" and should mark the task Blocked ([?]).

This is inconsistent with the priority-level write path (setBulletPriorityValue), which explicitly threads `baseDate: this.valueBaseDate` through as `today` so Blocked-marking is reproducible relative to the picker's own fixed base date, not the real clock.

Effect: picking a plain scheduled date (including the pinned priority-roll suggestion row in the `scheduled` value stage, which also goes through this generic branch) produces Blocked-marking that silently depends on when the code actually runs, not on the picker's `valueBaseDate`. A fixture asserting a specific Blocked/[?'] vs unblocked/[ ] outcome for this path will start failing (or silently stop covering the intended case) as real time passes the fixture's hardcoded dates.

Found while implementing bob-cli's plan sase/repos/plans/202608/auto_schedule_reasons.md (deterministic schedule-log reasons for machine-rolled dates). A new test for the pinned priority-roll suggestion ("choosing a priority roll writes immediately with a deterministic reason instead of prompting", scripts/test-navigation-hotkeys.cjs) had to read the actual checkbox status at runtime via helpers.getObsidianTaskCheckboxStatus() instead of asserting a hardcoded [?'] or [ ], specifically to route around this wall-clock dependency -- the plan's own worked example assumed [?'] but the assertion only holds if the test happens to run before the rolled date, which is not guaranteed.

Suggested fix: thread `today: this.valueBaseDate` (falling back to a fresh Date the way the priority path already does) through applySelectedValue's generic property branch, matching the priority branch's existing pattern.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i: bob-navigation-hotkeys: plain scheduled-property picker write doesn't thread picker baseDate as today for Blocked marking [closed]"]
```
