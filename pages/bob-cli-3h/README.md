# Bead: bob-cli-3h — Per-note ready cap: gesture feedback (picker pills and capacity notices)

[Bead Pages](../README.md) / bob-cli-3h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3f.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3f.land/README.md) · **Size:** large
**Created:** 2026-10-01 19:59:27 EDT

## Description

Deferred phase of epic bob-cli-3f (per-note Ready cap). The accepted design is the
"Deferred: gesture feedback after the freshness trial" section of
plan:202610/per_note_ready_cap.md — plan first (size large) against the code as it
stands when this starts, using that section as the design.

Scope, in short (the plan section is authoritative):

- bob-ledger-tools `api.noteReady` additions (namespace stays v1): `countedRows(path, rows)`,
  `change(before, after)` (warn when after > cap and worsening; progress ▼k or
  `✓ back to cap/cap`), `chips(results)`, and `watch(paths)` receipts.
- bob-navigation-hotkeys Ctrl+Shift+M picker: per-row capacity pills (`3/5`,
  `5/5 full`, red `11/5 +6`, `no cap`) and a `5/5 → 6/5` projection on the
  highlighted row, from one snapshot taken when the picker opens.
- Capacity chips on existing Bob command notices: Ctrl+Shift+M move card,
  Alt+N release and the lane row, Ctrl+Shift+P rolls/cancel/dependsOn/Ctrl+D/Blocked
  recovery, create-project-from-task and convert-note-to-task, and task-status-cycler
  `watch` receipts (standalone notice only for warn or `✓ back to cap`).
- Noise rules, the N1–N8 rule vectors, and the release/keep-rule steps from the plan.
  Close vault task `bob_gtd#^prj-task-count-warn` once verified.

What already shipped (bob-cli-3f): `bob ready`, `api.noteReady` v1 read API
(bob-ledger-tools 1.15.0+), the dash CROWDED chip, crowded.md, the `bob-ready-notes`
block, and the `## Tasks` heading chips.

---

\## Feature proposal

Ctrl+Shift+M picker capacity pills and capacity chips in Bob command notices (move, release, priority/schedule/cancel/dependsOn, cycler receipts), backed by additive api.noteReady countedRows/change/chips/watch members, per the "Deferred: gesture feedback after the freshness trial" section of plan:202610/per_note_ready_cap.md.


Epic bob-cli-3f shipped only the read-only per-note Ready cap surfaces. Its accepted plan deliberately defers the notice work until after the freshness trial and the sase.md triage, so a routine bob plugins sync cannot deploy it early.

## Notes

[2026-10-01T23:59:47Z · bob-cli-3f.land] Snoozed until 2026-10-19T08:00:00-04:00 (in 18d). Reason: Freshness trial runs through 2026-10-18; ship notices after it and after the sase.md triage

[2026-10-04T13:15:23Z · bob-cli-48.1] Bryan (2026-10-04): there is no freshness trial; nothing waits on it. The only remaining precondition from the original snooze is the sase.md triage session (vault task bob_gtd#^prj-task-count-warn).

[2026-10-23T21:19:15Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander, 2026-10-23): the feature is still absent (bob-navigation-hotkeys never reads noteReady; no change/chips/watch API). But the vault task it was filed to close (bob_gtd.md ^prj-task-count-warn) was completed 2026-10-05, and the trial gate is gone. Kept open; Bryan should confirm whether gesture feedback is still wanted before anyone builds it.

[2026-11-17T16:12:38Z · 1dh] 2026-11-17 triage: not built (no change/chips/watch on noteReady). The vault task it was meant to close (^prj-task-count-warn) was completed on 2026-10-05; confirm it is still wanted.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3h: Per-note ready cap: gesture feedback (picker pills and capacity notices) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-3f.land][1] | Confirm the deferred task is snoozed | 1 |
| read-by | [agent:bob-cli-48.1][2] | Phase requires removing its freshness trial gates and rules | 1 |
| read-by | [agent:bob-cli-48.land][3] | Confirm the prep phase woke it and appended the no-trial note | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.05.cld][5] | Check whether it touches the Ctrl+Shift+P picker for related-link and redesign context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-3f.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-48.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-48.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.05.cld/README.md

<!-- sase:referenced-by:end -->
