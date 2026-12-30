# Bead: bob-cli-1b2 — A solo ^ stops offering tasks once the typed bead ID has a dot

[Bead Pages](../README.md) / bob-cli-1b2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1aq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 17:13:00 EST

## Description

Proposed by `bob-cli-1aq.1.1` (note #3) and triaged by the `bob-cli-1aq.1` land agent.

A child bead ID with a dot finds its task in every other capture picker, but not after a solo `^`. `^dev-4j` and `^dev-4j--code` return the `active_task` row, while `^dev-4j.1` returns `context: null`. `:dev-4j.1`, `+dev-4j.1`, `!dev-4j.1` and `capture-complete -g tasks` on `dev-4j.1` all find it.

`caret_completion_field_at` returns no field when `classify_caret_token` calls the token Prose or Invalid, and a dot does that. Completion could keep offering `active_task` for such a partial token without making the token valid to submit.

---

\## Bug

- **Location:** `src/native/capture_language/completion.rs::caret_completion_field_at`

`bob capture-complete -c 9 -f json -- '^dev-4j.1'` returns context null, while `^dev-4j` (cursor 7) returns the active_task row. Use any bead whose task is Next or In Progress.

CLI users and other clients that send the typed token lose the picker at the dot. Mac Capture filters in its own field and is not affected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1b2: A solo ^ stops offering tasks once the typed bead ID has a dot [open]"]
```
