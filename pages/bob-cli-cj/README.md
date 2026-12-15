# Bead: bob-cli-cj — bob ref rename -b \<vault\> pre-syncs BOB\_DIR/~/bob instead of the selected vault

[Bead Pages](../README.md) / bob-cli-cj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md) · **Size:** medium
**Created:** 2026-10-26 12:53:50 EDT · **Closed:** 2026-10-27 02:56:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bx][1] | bx would move rename onto vault_rewrite's shared lock/sync/commit transaction; fix the -b vs BOB_DIR pre-sync in whichever transaction rename ends up using |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bx/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/highlights_ref/rename/plan.rs pre-sync via vault_sync::run_cycle_with_existing_lock_report (syncs bob_env::bob_dir(), not config.bob_dir)`

`bob ref rename <REF> <NAME> -b /path/to/vault-A` with `BOB_DIR` unset (or pointing at a different vault B):

1. `src/native/highlights_ref/rename/plan.rs` builds `Config::from_matches` (honoring `-b`), takes the maintenance and scan locks and commits in `config.bob_dir` (vault A).
2. Its pre-sync (`rename/plan.rs` ~L268) calls `crate::native::vault_sync::run_cycle_with_existing_lock_report(&child_env, true)`, which syncs `bob_env::bob_dir()` (`src/native/vault_sync.rs` `run_cycle_with_env_report`: `let vault = bob_env::bob_dir();`) — i.e. `BOB_DIR` or `~/bob`, not vault A.

So the pre-sync pulls/commits/pushes the wrong vault (on athena: Bryan's real `~/bob`) and vault A is never synced before the rename commit. The same mechanism made `bob ref create -b <test-vault> -f overwrite` pre-sync `/home/runner/bob` in CI (`pre-sync failed: Bob directory does not exist: /home/runner/bob`, CI run 40351653996, test highlights_create_collection_overwrites_exact_set_with_listen); bob-cli-c9.land fixed only the overwrite path by refusing with `intake_unavailable` when the `-b` vault differs from `BOB_DIR` (reusing intake's `validate_vault_identity`, now exposed as `intake::vault_identity_problem`). Ordinary create intake already queues with `other_vault` in this case.

Fix direction: make rename refuse (or sync the selected vault) when the canonical `-b` vault differs from canonical `BOB_DIR`, with a regression test that sets `-b` to a temp vault and `BOB_DIR` to another temp dir. Also audit the other `run_cycle_with_existing_lock_report` callers that accept `-b`/a vault override (task move, randomize, vault_rewrite, migrate_tasks, migrate_zorg) for the same mismatch.


Anyone running `bob ref rename -b <vault>` against a vault other than `BOB_DIR` (agents in scratch vaults, tests, a second vault) silently syncs and may commit/push the default vault instead, and the selected vault's rename commit is made without the required pre-sync. Tests that pass `-b` without `BOB_DIR` touch the developer's real `~/bob`.

## Notes

[2026-10-27T06:56:47Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land] Fixed by batch-15 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.1, bob-cli dc040b02 (fix(vault-sync)!: refuse online writes to a different vault). Lander verified in source: vault_sync::vault_identity_problem compares the canonical -b vault with the canonical BOB_DIR. It refuses with vault_mismatch before any lock or pre-sync in ref rename (rename/plan.rs run_live), migrate-tasks, migrate-zorg, and vault_rewrite (themes/relations rename). Intake and create --force share the helper. task_move, randomize, and nightly take their vault only from bob_env::bob_dir() and expose no -b, so they cannot mismatch. Every remaining run_cycle_with_existing_lock_report caller is either guarded or BOB_DIR-only. The concurrent ct.3 bob ref recatalog commits locally and never pre-syncs. Two-vault CLI regressions prove neither vault, remote, status, sync state, nor lock files change; the CLI test helper isolates BOB_DIR. Evidence: bob-cli CI green on dc040b02 (run 40439739710) and on 0a5f0793 (run 40462474420, ubuntu and macOS); lander just check on 2f004d77 passed 6171 tests; just docs-check passed all gates.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cj: bob ref rename -b &lt;vault&gt; pre-syncs BOB_DIR/~/bob instead of the selected vault [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][1] | Confirm target task closed | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][2] | Rank batch-15 candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md

<!-- sase:referenced-by:end -->
