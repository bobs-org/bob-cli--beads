# Bead: bob-cli-1bq.1.14 — End-to-end drills and the guide

[Bead Pages](../README.md) / [bob-cli-1bq.1](bob-cli-1bq.1.md) / bob-cli-1bq.1.14

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.14` · **Size:** medium
**Created:** 2026-12-31 13:25:49 EST · **Closed:** 2027-01-01 22:23:38 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

## Description

drill: test interrupted, repeated and two-machine runs, rehearse sase and bob on a scratch vault copy, and write the user guide with the turn-on steps.

## Notes

[2027-01-02T03:23:12Z · bob-cli-1bq.1.14] PROPOSED FOLLOW-UP: a server edit that arrives after the Mac moved the task leaves the task in both notes (feature) — vault sync merges each note alone, so the edited old copy stays beside the moved one. Nothing is lost: bob conflicts has an open item and bob ideas check says in_both_notes, but Bryan must merge the copies by hand. The sync merge could apply the edit to the copy in the partner note instead. Pinned by tests/cli/ideas_drill.rs; steps are in the new guide.

[2027-01-02T03:23:20Z · bob-cli-1bq.1.14] PROPOSED FOLLOW-UP: just docs-check can fail while the host is busy (flake) — its tutorial gate gives cargo build --locked --bin bob 10 minutes, and time spent in the apollo compile queue counts. It failed twice here, then passed once the binary was already built.

[2027-01-02T03:23:29Z · bob-cli-1bq.1.14] Rehearsal on a private clone of the vault (athena, release 4ae435d30, 2027-01-02; no live note changed). enable bob: 73 tasks, 28 other notes repaired, 11.3 s. enable sase, after renaming the old notebook: 74 tasks, 21 notes, 11.3 s. Nothing to do: 0.25 s. One task: 8.0 s. disable: 13.4 s and 10.6 s, both idea notes deleted. No task lost, no link newly broken (83 were broken before), all lines the same afterwards except that some [[#^id]] links now name the note. Reconcile after enable only reorders LINKED FROM in two notes, as bob-cli-1bq.1.10 noted. Lines: sase 1218 to 629, bob 943 to 334.
Capture bench, same binary, vault whole vs both pairs on, 14 samples each: 14 lanes between -4% and +6% (complete-tilde 194 to 206 ms, complete-bang 150 to 157, dry-run-routed 16.6 to 17.2).
Profile again, whole to split: sase typing 119 to 78 ms, indexed 370 to 272, Alt+P 315 to 228; bob typing 99 to 71, indexed 318 to 253, Alt+P 280 to 221. Alt+P freezes (bob-cli-1bq.1.1 note 2) came back, on the whole notes only: up to 11 s. Tables in bob-plugins docs/develop/editor-performance.md.
Cards in real Obsidian 1.16.2 on the enabled copies, two tasks per note made due: the counts on all four cards equal bob ideas list.

[2027-01-02T03:23:38Z · bob-cli-1bq.1.14] Added tests/cli/ideas_drill.rs (9 drills: stopped after every write, repeated, server edits before, during and after the move, every way in and out, midnight, project block/cancel/reopen), the guide docs/guides/keep-parked-tasks-in-an-idea-note.md with the turn-on steps, and the two-machine rule in docs/idea-notes.md. Alt+P and a decay step are drilled as the lines they write, not as key presses. Verified: sase tool run check passed (42394242491714f9654f71c0e6d9bd11); docs checks pass in both repos; vault rehearsal, bench, profile and card counts are in the notes. bob plugins sync refused bob-ledger-tools because another checkout (bob-cli_11) has an uncommitted build deployed; this phase changes only docs there, so nothing was left to deploy.

## Dependencies

- **Depends on:** [bob-cli-1bq.1.12](bob-cli-1bq.1.12.md) ✓ · ⧖ 2026-12-31
- **Depends on:** [bob-cli-1bq.1.13](bob-cli-1bq.1.13.md) ✓ · ⧖ 2026-12-31
- **Blocks:** [bob-cli-1bq.1.15](bob-cli-1bq.1.15.md) ✓ · ⧖ 2026-12-31

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md) | [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`35b77ac`](https://github.com/bobs-org/bob-cli/commit/35b77aca5eebb1d68caeaaa77f0b988089ce2ae6) | test(idea-notes): drill idea notes end to end and add the guide | [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) | 2027-01-01 22:24:58 EST |
| bob-plugins | [`bob-plugins@2bf1317`](https://github.com/bobs-org/bob-plugins/commit/2bf13175bd1976045ab0c22060b87d50e72c623b) | docs(performance): record big-note times after idea notes landed | [bob-cli-1bq.1.14](bob-cli-1bq.1.14.md) | 2027-01-01 22:25:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.14][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-1bq.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.14/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
