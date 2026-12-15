# Bead: bob-cli-us — Ship bob-cli's next release: green master, a race-proof train, and the report

[Bead Pages](../README.md) / bob-cli-us

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.land`
**Created:** 2026-12-06 06:49:49 EST · **Closed:** 2026-12-06 13:39:01 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ship_bob_cli_release_train.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-v1][2] | Proposed by bob-cli-us.4; the epic shipped the merge-back integration this task's conflict-odds argument builds on |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v1/README.md

<!-- sase:links:end -->

## Description

bob-cli's next version (release-plz expects 0.7.0) ships through release.yml from a green exact SHA, with tag, GitHub Release, and binaries verified. The train no longer drops a green release when master moves during CI. A research report in the research sidecar explains, with data-driven figures, why the train stalled and what fixed it.

## Notes

[2026-12-06T18:39:01Z · bob-cli-us.land] Landed. VERIFIED (step 1): all 4 phases closed and their work is real on master.
- us.1 green-master: ba961817 test(ob) drives the lock-wait diagnostics test through acquire_lock_waiting_with_clock with a fake clock and real contention. f0e1dbca fix(vault-sync) converges core.fsmonitor to false, keeps hook paths, and stops the daemon. Root cause: hard-link installs plus macOS FSEvents hid deletions. Acceptance dry run 47666049423 was green on all 4 CI jobs, guard GO, preview 0.6.0 -> 0.7.0.
- us.2 train-race: 14d02c19 adds integrate_bump.py, wired into the release.yml bump step and as --dry-run in preview; read both. The release docs (how-the-release-train-works, reference, recover-a-failed-release) describe merge-back. decisions:release-bumps-merge-back was added and daily-train was marked superseded-in-part with a back-link, per memory_release_decision=yes; race_fix=merge_back was honored.
- us.3 ship: v0.7.0 shipped on the first dispatch (run 47672725238). I checked locally that tag v0.7.0 -> ce758da7, whose parent is the CI-tested 73676be1, and that merge 3d82320a (parents e2e9705a, ce758da7) is on origin/master.
- us.4 report: confirmed in the research sidecar at 202612/bob_cli_release_train_recovery (commit 8e96132d): report, diagrams, infographic, 7 figures SVG+PNG, data/; artifact link to the plan exists.
INTEGRATED (step 2): reviewed all 13 non-epic commits since 14d02c19 (albums descriptions, note-snapshot, stats/gap docs, project-cancel series through b0cf3efb). None touch release.yml, tools/release, release docs, vault_sync, or ob lock-wait, and none conflict with or duplicate the epic. No stale fast-forward-only wording remains in docs or tools.
EPIC-CAUSED FIXES done in this landing (tools/release/integrate_bump.py plus 5 new tests; just check-release-tools 127/127 OK):
- us.1 note #6: --dry-run stdout now says 'dry run, would push' and never 'pushed'.
- us.3 note #4: the merge subject strips the bump's 'chore(release): ' prefix, giving 'chore(release): merge v0.7.0 into master'; the test asserts the exact subject.
FOLLOW-UP TRIAGE:
- us.1 note #3 (hard-link no-clobber installs -> atomic rename): routed as a DISCOVERED ISSUE supplement to the causally related active epic bob-cli-s9, whose s9.5 enabled fsmonitor and which us.1 had already notified. No task: with fsmonitor off it has no standalone defect.
- us.2 note #2 (install_ui live PTY StopIteration): duplicate of the flake bob-cli-rf, +1 recorded. The suite passed 152/152 on b0cf3efb.
- us.4 note #1 (host-cron dispatch at a quiet hour): new feature task bob-cli-v1 (large, ready).
No epic-symbol entries. just check was not run: only Python under tools/release changed, which cargo fmt/clippy/test never see.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-us.1](bob-cli-us.1.md) | Make an exact master SHA pass the train's full gate | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-us.2](bob-cli-us.2.md) | Stop a moving master from dropping a green release | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-us.3](bob-cli-us.3.md) | Dispatch, shepherd, and verify the release | ✓ closed | medium | 2026-12-06 | 0 | 0 |
| [bob-cli-us.4](bob-cli-us.4.md) | Research report with figures | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-us: Ship bob-cli's next release: green master, a race-proof train, and the report [closed]"]
    n1["bob-cli-us.1: Make an exact master SHA pass the train's full gate [closed]"]
    n2["bob-cli-us.2: Stop a moving master from dropping a green release [closed]"]
    n3["bob-cli-us.3: Dispatch, shepherd, and verify the release [closed]"]
    n4["bob-cli-us.4: Research report with figures [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md) | [bob-cli-us.1](bob-cli-us.1.md) | 2 |
| [bbugyi200.athena.bob-cli-us.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md) | [bob-cli-us.2](bob-cli-us.2.md) | 1 |
| [bbugyi200.athena.bob-cli-us.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md) | [bob-cli-us.4](bob-cli-us.4.md) | 1 |
| [bbugyi200.athena.bob-cli-us.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md) | [bob-cli-us](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`14d02c1`](https://github.com/bobs-org/bob-cli/commit/14d02c199cd1609e7a83c442c70f70a1ebef71b9) | feat(release): merge the version bump back into a moved master | [bob-cli-us.2](bob-cli-us.2.md) | 2026-12-06 07:20:34 EST |
| bob-cli | [`ba96181`](https://github.com/bobs-org/bob-cli/commit/ba9618177464faab3f1026a2136bd3fb590d5e5b) | test(ob): drive lock-wait diagnostics with a fake clock | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 09:39:27 EST |
| bob-cli | [`f0e1dbc`](https://github.com/bobs-org/bob-cli/commit/f0e1dbca6fb79998ce99b8050123520d8cf5b9e2) | fix(vault-sync): never enable Git fsmonitor | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 10:17:27 EST |
| bob-cli--research | [`bob-cli--research@8e96132`](https://github.com/bobs-org/bob-cli--research/commit/8e96132d2f31a8d4f78f4751b92f9a81ca35081b) | docs(research): add bob-cli release train recovery report | [bob-cli-us.4](bob-cli-us.4.md) | 2026-12-06 13:28:18 EST |
| bob-cli | [`2e94f00`](https://github.com/bobs-org/bob-cli/commit/2e94f00f7d4024cb22373bd3244a1f29eb4d0ded) | fix(release): stop dry-run integration claiming a push and repeating chore(release) in the merge subject | [bob-cli-us](README.md) | 2026-12-06 13:40:25 EST |
| bob-cli--plans | [`bob-cli--plans@adfdf8e`](https://github.com/bobs-org/bob-cli--plans/commit/adfdf8ea52b7a0734a19beb201591af3bd3c58b1) | chore(plans): mark ship\_bob\_cli\_release\_train done | [bob-cli-us](README.md) | 2026-12-06 13:40:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.1--2][1] | Need parent epic scope and decision context before continuing phase work | 1 |
| read-by | [agent:bob-cli-us.2][2] | need epic scope for phase us.2 | 1 |
| read-by | [agent:bob-cli-us.4][3] | Need epic context and sibling phase notes for the report phase | 1 |
| read-by | [agent:bob-cli-us.land][4] | Need the parent link | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md

<!-- sase:referenced-by:end -->
