# Bead: bob-cli-zg — Per-tag color in capture.tags, and an Obsidian mark for #agent

[Bead Pages](../README.md) / bob-cli-zg

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-yz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.land/README.md) · **Size:** large
**Created:** 2026-12-15 23:30:28 EST

## Description

\## Feature proposal

Let a capture.tags entry carry an optional `color:` (a Hue name from pomodoro_homes/palette.rs). It would feed the task_tag span `hue` and the TAGS row `hue`. Today personal tags get no hue and only the built-ins agent*/on are tinted (src/native/task_tags.rs). Also add an Obsidian mark (bob-plugins) that paints #agent family tags in the vault the way capture paints them. Plan follow-up 3 of plan:202612/percent_o_tag_family.md; proposed on bob-cli-yz.2 (note #3).

The epic shipped the catalog with Bob-fixed hues only; config colors and an Obsidian-side mark are new surfaces (bob-plugins included) the plan explicitly deferred.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-zg: Per-tag color in capture.tags, and an Obsidian mark for #agent [open]"]
```
