# Bead: bob-cli-14t — Link picker footer promises to keep a task's type when a new Pomodoro will retype it

[Bead Pages](../README.md) / bob-cli-14t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13r.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13r.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 12:41:54 EST

## Description

Proposed by bob-cli-13r.1.8 (note 1), triaged by the bob-cli-13r.1 land agent. For an ordinary WRITE task in a new BUILD Pomodoro the footer reads '→ BUILD + WRITE · keeps WRITE · ⌥↵ retype to BUILD', but Enter creates BUILD and writes [type:: BUILD]. describePomodoroThemeFooterPreview only gets the row's name, never that the row is new. It predates the question epic, and questions are unaffected: their footer and commit agree. Pass the new-row fact to the preview and test footer against commit for both row kinds.

---

\## Bug

- **Location:** `bob-plugins plugins/block-id-prompt/src/077* describePomodoroThemeFooterPreview, called from src/085* updateThemeFooter`

In the link picker, link an ordinary task typed WRITE into a new Pomodoro named BUILD and compare the footer with the task afterwards.

A task loses its type although the picker said it would keep it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-14t: Link picker footer promises to keep a task's type when a new Pomodoro will retype it [open]"]
```
