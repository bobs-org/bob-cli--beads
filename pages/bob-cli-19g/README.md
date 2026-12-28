# Bead: bob-cli-19g — Let bob tick on the Mac add the day summary each morning and the week review on Mondays

[Bead Pages](../README.md) / bob-cli-19g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18s.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18s.1.land/README.md) · **Size:** large
**Created:** 2026-12-28 10:05:46 EST

## Description

Let `bob tick` on the Mac add the day summary each morning and the week review on Mondays, so that two gtd_daily chores disappear. The epic plan (plan:202612/task_templates_and_task_chips_1.md, "Later, not in this epic") puts this off until the task chips have earned trust, and asks the landing to offer it.

What exists: `bob templates add` is safe to repeat, because a dated block ID means "once". An agent run may not add tasks that start agents, so the tick has to run outside one. Only one machine should do it.

Open questions for the plan: which templates to add and when belongs in the config, how a failed add is reported, and what happens to a day on which the Mac never woke.

---

\## Feature proposal

bob tick on the Mac adds the tasks of configured templates on a schedule, so two gtd_daily chores disappear.

The epic plan waits until task chips have earned trust before anything adds agent tasks without a key press.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19g: Let bob tick on the Mac add the day summary each morning and the week review on Mondays [open]"]
```
