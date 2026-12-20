# Bead: bob-cli-11f — Vault task-loss guard misses daily-note losses

[Bead Pages](../README.md) / bob-cli-11f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1p9--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1p9.md) · **Size:** large
**Created:** 2026-12-20 13:14:25 EST

## Description

\## Bug

- **Location:** `src/native/vault_task_loss.rs::detect_candidates`

In `vault_task_loss::detect_candidates`, an ID present on any task line anywhere in the worktree counts as "moved". Daily-note IDs (`^gtd`, recurring event slugs such as `^yestercades`) recur in other daily notes, so a wiped daily note never reports a loss. The 2026-12-20 wipe of `2026/20261220.md` (0 bytes, commit `c2c398076`) reported no loss because its open task IDs also appear in `2026/20261219.md` and `2026/20261129.md`.

Repro: commit a daily note with a `^gtd` open task, truncate the note to 0 bytes, run `bob vault-sync` (with the emptied-note guard disabled or on the pre-guard tree), and observe no task-loss report.

Impact: a wiped daily note loses open tasks silently; the guard only fires for uniquely-referenced IDs. Telling a move apart from a reused ID needs design — use size large.

Evidence: plan `202612/restore_wiped_daily_note.md` § "Why no guard fired" and tale bead `bob-cli-11e`.

---

\## Bug

- **Location:** `src/native/vault_task_loss.rs::detect_candidates`

1. Commit a daily note (e.g. `2026/20261220.md`) containing an open task with a reused block ID such as `^gtd`.
2. Ensure the same ID appears on a task line in another daily note (e.g. `2026/20261219.md`).
3. Truncate the first note to 0 bytes.
4. Run `bob vault-sync` and observe no task-loss report for the wiped note's tasks.


A wiped daily note loses open tasks silently. The task-loss guard only fires for uniquely-referenced IDs, so recurring daily-note IDs never report a loss.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11f: Vault task-loss guard misses daily-note losses [open]"]
```
