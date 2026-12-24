# Bead: bob-cli-15g.1.8 — Prove the crash and two-machine cases, and write the guide

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.8` · **Size:** medium
**Created:** 2026-12-23 21:07:34 EST · **Closed:** 2026-12-24 07:02:58 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

drill: run the whole flow against a stateful fake Keep on two hosts with a crash at every step, and add the phone guide.

## Notes

[2026-12-24T12:02:44Z · bob-cli-15g.1.8] PROPOSED FOLLOW-UP: vault-sync stops when two machines rename one note differently — Git reports the old name as DD (both deleted), and src/native/vault_sync/merge.rs `settle` has no case for it, so the cycle ends with "conflict_state: unhandled conflict DD at old.md", exit 1, on every run until somebody merges by hand. Reproduced with two scratch clones (old.md → mine.md here, old.md → theirs.md there). Older than this epic. The drill hit the same case with Keep import records, and only those are fixed here. For notes Git also writes its merged text, conflict markers included, under both new names, so the fix has to read each side from its commit.

[2026-12-24T12:02:50Z · bob-cli-15g.1.8] Drill: tests/cli/gkeep_drill.rs runs 16 tests on real clones for the Mac, athena and apollo, with real vault-sync, real bob agents claims and starts, and one stateful fake Keep account. All 8 cases in the plan are covered, with a crash after each of the 6 sync steps (retitle included) followed by a Mac pull. It found one bug, fixed here: when two machines settled the same stopped run, vault-sync reported a red conflict on the import record, or stopped on DD when both had written a new record. Vault-sync now merges .bob/gkeep/imports/*.json by its own rule: the finished record wins, Git rename detection is ignored, nothing is set aside. Known limit, pinned by a test and documented: if a sync dies between writing its record and the task, and the note is edited before the next run, sync exits 1 and names the record; when the vault has no such task, delete that record and the next run files it. No live Keep command was run and the vault was not touched. For rollout (.1.9): every machine that syncs the vault needs this commit, not only the ones that pull.

[2026-12-24T12:02:58Z · bob-cli-15g.1.8] Two-machine drill added and passing; the receipt-merge bug it found is fixed in vault-sync; phone guide written and linked from the Keep guide, docs/gkeep.md and docs/agents.md; decision keep-notes-launch-one-agent recorded. Verified: sase tool run check succeeded (run 50062c66a0ae66006f5d9f42c3cf6c87, 6830 tests passed), just docs-check passed on the final docs, just check-adapter self-test ok. Fake Keep and synthetic notes only.

## Dependencies

- **Depends on:** [bob-cli-15g.1.7](bob-cli-15g.1.7.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15g.1.9](bob-cli-15g.1.9.md) ◐ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md) | [bob-cli-15g.1.8](bob-cli-15g.1.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f354f4a`](https://github.com/bobs-org/bob-cli/commit/f354f4a1e5e3b8683892fdca67784612b07c38dc) | fix(vault-sync): settle Keep import records that two machines finished | [bob-cli-15g.1.8](bob-cli-15g.1.8.md) | 2026-12-24 07:03:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.8][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md

<!-- sase:referenced-by:end -->
