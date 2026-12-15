# Bead: bob-cli-se — Bob Mac Capture: dangling Work Log star shows close-list pending copy

[Bead Pages](../README.md) / bob-cli-se

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.gp.f0--code` · **Size:** small
**Created:** 2026-11-30 14:07:25 EST

## Description

\## Bug

- **Location:** `bob-mac-capture CapturePanelModel.closePendingTrim`

Repro: with new bob supporting inline star, type `x *` or `x\n- *` (need `pomodoro_close_log_text`). The pending row treats the dangling `*` placeholder as a close-list separator, showing "Type a task number after _ — Close is disabled".

Impact: Bryan sees a task-number prompt for a Work Log star that needs text after `*`, not a task number; Close stays disabled with the wrong guidance.

---

\## Bug

- **Location:** `bob-mac-capture CapturePanelModel.closePendingTrim`

Type x * or x with child - *; need is pomodoro_close_log_text, pending shows task-number copy

Misleading pending copy for dangling Work Log star; fix is to distinguish needsLog scope and show Work Log prompt, stripping trailing space as for a log index.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-se: Bob Mac Capture: dangling Work Log star shows close-list pending copy [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gp.f0--code][1] | Verify new bead | 1 |
| read-by | [agent:research.6i.grk][2] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.f0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
