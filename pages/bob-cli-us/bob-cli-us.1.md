# Bead: bob-cli-us.1 — Make an exact master SHA pass the train's full gate

[Bead Pages](../README.md) / [bob-cli-us](README.md) / bob-cli-us.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.1` · **Size:** medium
**Created:** 2026-12-06 06:49:49 EST · **Closed:** 2026-12-06 11:21:05 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

## Description

green-master: root-cause the two macOS flakes, sweep every remaining red node at the tip, and prove the full gate green with a release dry run.

## Notes

[2026-12-06T13:57:27Z · bob-cli-us.1] PROGRESS (2026-12-06 14:00Z): Both "flakes" are near-deterministic on macOS, not flakes. Baseline: dry run https://github.com/bobs-org/bob-cli/actions/runs/47646226134 on 53da7f259 — lint/ubuntu/package green, macOS red on exactly these two nodes; scratch loop run 47651615560 (branch ci/macos-flake-loops): lock-diagnostics 28/30 fail, edited-track 30/30 fail. (1) sase-1wm root cause: real thread::sleep overshoots on macOS runners (3 probes in 337-473 ms vs budget 325), so probe count varies; fix = drive the test through acquire_lock_waiting_with_clock with a fake clock (real contention), asserting sleeps [150,150,25], probes 4, waited == 325 ms; proven 30/30 on macOS (run 47655809142). props::lock_wait_* already use lsof readiness and assert no probe counts; no other real-clock probe-count asserts exist. (2) sase-1wn: vault sync sets core.fsmonitor=true on macOS only (vault_sync.rs desired_git_tuning_keys); with GIT_CONFIG override core.fsmonitor=false the test passes 5/5, and inserting a few diagnostic git calls before commit_all also makes it pass -> a git builtin-fsmonitor timing race right after bob exits. Plain git with fsmonitor in TMPDIR/RUNNER_TEMP/HOME works. Investigating exact trigger on scratch branch ci/macos-fsmonitor-diag.

[2026-12-06T14:37:25Z · bob-cli-us.1] ROOT CAUSE sase-1wn (2026-12-06 14:40Z): product bug, not a flake. The failing commit_all is the DELETE step ("delete edited track"), not the edit. bob installs new notes via hard_link(temp,target)+unlink(temp) (capture::commit install_new_file; also vault_rewrite, periods/ensure, gmail attach/save, capture_clip persist), and vault sync set core.fsmonitor=true on macOS only (2bdc8265a, bob-cli-s9.5). macOS FSEvents never reports deleting a file that was once hard-linked, so git builtin fsmonitor marks it clean and git status/add -A never see the deletion. Evidence: traced run 47657959537 (GIT_TRACE_FSMONITOR: no fsevent for the unlink; cookie seen; response lists no paths; 3/3 fail); plain-git run 47659659070 on macOS 26 / git 2.56.1: ln tmp f; rm tmp; commit; rm f -> deletion missed 20/20 (0s and 1s waits), while rename- or plain-installed files and edits of hard-linked files are never missed (0/100). Real impact: deleting a bob-created note on the Mac never syncs. FIX: vault sync never enables core.fsmonitor; converges a local core.fsmonitor=true (left by earlier bob on macOS) to false and best-effort stops the daemon; leaves non-boolean hook paths alone (previously a hook-path value made every macOS cycle fail on git config --type=bool). Docs: docs/vault-git-sync.md. Lands as its own fix(vault-sync) commit after the 30x macOS proof run 47661897652 (patch kept at /tmp/us1/vault_sync_fix.patch on athena and on scratch branch ci/macos-fsmonitor-diag). Lock fix lands separately as test(ob).

[2026-12-06T14:37:53Z · bob-cli-us.1] PROPOSED FOLLOW-UP: Replace hard-link no-clobber installs with an atomic no-clobber rename — capture::commit install_new_file, vault_rewrite install_create, periods/ensure, gmail attach/save, and capture_clip persist all use hard_link(temp,target)+unlink(temp); macOS FSEvents then never reports deleting those files, which is why vault sync can no longer enable Git fsmonitor (bob-cli-us.1 root cause). renamex_np(RENAME_EXCL) on macOS (already used by highlights_ref/io.rs) and renameat2(RENAME_NOREPLACE) on Linux give the same no-clobber guarantee without a second link; only after that (plus rewriting already hard-linked notes) could fsmonitor be reconsidered for the bob-cli-s9 Mac-speed goal.

[2026-12-06T15:16:12Z · bob-cli-us.1--1] PROGRESS (2026-12-06 15:20Z): macOS proof run https://github.com/bobs-org/bob-cli/actions/runs/47661897652 (sha 639fadcf4, scratch branch since deleted) green: vault_sync::+albums_sync:: 75/75, and 30x loops each 0/30 failures for albums_sync::edited_track_is_preserved_and_deleting_it_allows_regeneration, native::ob::tests::diagnostics_notify_on_contention_and_once_at_the_terminal_outcome, and vault_sync::vault_sync_turns_off_an_fsmonitor_earlier_bob_enabled (total 0/90). Lock fix landed as ba9618177 test(ob). Vault-sync fix re-applied on master e9183a112 (identical to the proven branch), Linux fmt + 75 tests + just lint green; lands as "fix(vault-sync): never enable Git fsmonitor", after which a monitor dispatches the release dry run for acceptance.

[2026-12-06T16:20:02Z · bob-cli-us.1--2] ACCEPTANCE (2026-12-06 16:20Z): release dry run https://github.com/bobs-org/bob-cli/actions/runs/47666049423 (workflow_dispatch dry_run=true on master) is fully green on head SHA f0e1dbca6fb79998ce99b8050123520d8cf5b9e2 = "fix(vault-sync): never enable Git fsmonitor", which contains ba9618177 test(ob). Guard (plan job): "dry run: last release was 2026-11-22 (New York), today is 2026-12-06; the next scheduled run would ship" -> preview summary "guard: GO"; preview resolves bob-obsidian 0.6.0 -> 0.7.0 (tag v0.7.0), bob-obsidian-assets 0.1.0 unchanged. Per-job durations (startedAt->completedAt): plan 0m08s; ci / lint 6m48s; ci / package 3m17s; ci / test (ubuntu-latest) 16m43s; ci / test (macos-latest) 56m26s (critical path); preview 1m14s; release, binaries, binaries-retry skipped (dry run). Run wall 57m58s (15:17:59Z-16:15:57Z). Master moved twice during the gate (aa488a1cc docs, 73676be1d feat(project-cancel)), and the preview's integrate_bump --dry-run merged the local chore(release): v0.7.0 bump back over those 2 raced commits with no conflict - nothing was pushed (preview job has contents: read; origin has no 3800cc0 commit and no v0.7.0 tag).

[2026-12-06T16:20:08Z · bob-cli-us.1--2] PROPOSED FOLLOW-UP: Make integrate_bump.py stdout honest under --dry-run — main() prints "merge-back: pushed <sha> over N raced commits" (and "fast-forward: pushed ...") even with --dry-run, so dry-run run 47666049423's preview log claims a push of 3800cc0 that never happened (only the step summary says "dry run: no push made"). Print "would push"/"dry run" wording when args.dry_run, and assert it in tools/release/test_integrate_bump.py.

[2026-12-06T16:21:05Z · bob-cli-us.1--2] green-master done. Both macOS "flakes" were root-caused and fixed on master: ba9618177 test(ob) (fake-clock lock-wait diagnostics; sase-1wm) and f0e1dbca6 fix(vault-sync): never enable Git fsmonitor (hard-link installs + macOS FSEvents hid deletions from Git fsmonitor; real product bug; sase-1wn). Proof: macOS loops 47655809142/47657959537 (lock 60/60) and 47661897652 (0/90 failures across edited-track, lock-diagnostics, fsmonitor-reset; vault_sync+albums_sync 75/75). Acceptance: release dry run https://github.com/bobs-org/bob-cli/actions/runs/47666049423 on f0e1dbca6 is green on lint, package, full Ubuntu, and macOS; guard GO; preview names bob-obsidian 0.6.0 -> 0.7.0; merge-back dry run cleanly merged over 2 raced commits. Durations in note #5. Closed sase-1wm, sase-1wn (filed in the wrong project) and bob-cli-sy (fixed by 29654ba9f, now green on both OSes). Open proposals: note #3 (replace hard-link no-clobber installs) and note #6 (honest integrate_bump dry-run stdout).

## Dependencies

- **Blocks:** [bob-cli-us.3](bob-cli-us.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md) | [bob-cli-us.1](bob-cli-us.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba96181`](https://github.com/bobs-org/bob-cli/commit/ba9618177464faab3f1026a2136bd3fb590d5e5b) | test(ob): drive lock-wait diagnostics with a fake clock | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 09:39:27 EST |
| bob-cli | [`f0e1dbc`](https://github.com/bobs-org/bob-cli/commit/f0e1dbca6fb79998ce99b8050123520d8cf5b9e2) | fix(vault-sync): never enable Git fsmonitor | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 10:17:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.1--1][1] | Re-check acceptance criteria before staging the dry-run monitor | 1 |
| read-by | [agent:bob-cli-us.1--2][1] | Need the complete prior phase notes and instructions before continuing | 2 |
| read-by | [agent:bob-cli-us.4][2] | Need prior phase evidence for the report | 1 |
| read-by | [agent:bob-cli-us.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md

<!-- sase:referenced-by:end -->
