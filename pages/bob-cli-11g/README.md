# Bead: bob-cli-11g — Successor close can null out the daily note and write helpers allow empty postimages

[Bead Pages](../README.md) / bob-cli-11g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p9--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p9.md) · **Size:** medium
**Created:** 2026-12-20 13:15:27 EST

## Description

\## Bug

- **Location:** `plugins/task-status-cycler/src/137-plugin-successor-project.js:672-679` and `plugins/task-status-cycler/src/135-plugin-successors.js:547,647`

A throw from `planSuccessorInsertions` is caught at `137:677-678` by resetting `insertion = { splices: [], links: [], skipped: [], text: null }`. The guard at `135:547` (`!insertion || !Array.isArray(insertion.splices)`) still passes because `splices: []` is an array, so the `vault.process` callback at `135:643-648` returns `insertion.text` (`null`) for today's daily note. Separately, none of the shared write helpers refuse a postimage that would empty a non-empty note.

Repro: in `137-plugin-successor-project.js`, force `planSuccessorInsertions` to throw for today's daily note, then run the successor close path and observe the `vault.process` callback returning `null`. Also write a helper-level test that passes an empty postimage for a non-empty note and observes no refusal.

Impact: a failed successor insertion can null out today's daily note; with no empty-postimage guard, the wipe commits and syncs.

Evidence: plan `202612/restore_wiped_daily_note.md` follow-up 2; verified in the linked `bob-plugins` checkout (`sase repo open bob-plugins`).

---

\## Bug

- **Location:** `plugins/task-status-cycler/src/137-plugin-successor-project.js:672-679, plugins/task-status-cycler/src/135-plugin-successors.js:547,647`

1. In plugins/task-status-cycler/src/137-plugin-successor-project.js, force planSuccessorInsertions (line 673) to throw for today's daily note.
2. Run the successor close path; the catch at line 678 resets insertion to { splices: [], text: null }.
3. Observe plugins/task-status-cycler/src/135-plugin-successors.js line 547 passing (splices is an array) and the vault.process callback at line 647 returning null for the daily note.
4. Separately, pass an empty postimage for a non-empty note through the shared write helpers and observe no refusal.


A failed successor insertion can null out today's daily note; with no empty-postimage guard, the wipe commits and syncs to every host.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11g: Successor close can null out the daily note and write helpers allow empty postimages [open]"]
```
