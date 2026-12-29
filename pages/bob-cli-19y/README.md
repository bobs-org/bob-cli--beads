# Bead: bob-cli-19y — sase init prints an unresolved memory link as \[\] because Rich reads the link as markup

[Bead Pages](../README.md) / bob-cli-19y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-19r](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-19r/README.md) · **Size:** small
**Created:** 2026-12-28 22:40:24 EST

## Description

`sase init` prints each warning and blocker through Rich with markup turned on, so
bracketed text inside the message is read as a style tag and dropped. A warning about
`[[task-drawer]]` comes out as `unresolved memory link []`, which hides the one thing
the reader needs: which link is broken.

Found while planning bob-cli-19r, whose pasted output shows two such lines. The message
itself is right: `sase.memory.web.validation.validate_memory_webs` returns
`unresolved memory link [[task-drawer]] (did you mean glossary:task-drawer)`.

Cause: `render_plans` in `src/sase/main/_init_onboarding_rendering.py` calls
`console.print(f"  init {plan.command}: {warning}")`, and the blocker loop below it does
the same. Rows built with `Text` in the same function are not affected. Other
`console.print(f"...")` calls that print outside text in `init_onboarding.py` (scope
errors and reasons) and `_render_row` (plan summaries) look exposed to the same problem;
they were not reproduced.

Suggested fix: print these messages as `Text` or with `markup=False`, and add a test
beside `test_warning_without_changes_is_visible_and_successful` in
`tests/main/test_init_onboarding_reporting.py` with a warning and a blocker that contain
`[[task-drawer]]`.

Seen on sase 3ac0a510de.

---

\## Bug

- **Location:** `src/sase/main/_init_onboarding_rendering.py: render_plans`

Run `sase init memory --check` in a project where a memory note has an unresolved link
such as `[[task-drawer]]` (bob-cli at 7191b1995 has two). The line reads
`unresolved memory link []`. Smaller: `Console().print("[[task-drawer]]")` prints `[]`,
and `Console().print("[/x]")` raises `MarkupError`.


Anyone reading sase init warnings cannot see which link is broken. By the same cause, a message holding text like [/x] would stop the command with a MarkupError.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-19y: sase init prints an unresolved memory link as [] because Rich reads the link as markup [open]"]
```
