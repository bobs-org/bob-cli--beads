# Bead: bob-cli-1j — Let bob nightly run maintenance steps when the shared sync gate fails

[Bead Pages](../README.md) / bob-cli-1j

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1e.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1e.land.md) · **Size:** medium
**Created:** 2026-08-27 09:17:31 EDT · **Closed:** 2026-08-27 17:33:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1i][1] | 1i is the sync outage that makes 1j's abort-on-gate-failure behavior bite; 1j closing would remove 1i's 'no automatic vault Git commits' impact. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1i/README.md

<!-- sase:links:end -->

## Description

See the feature proposal below. Discovered while landing epic bob-cli-1e; the epic's wait-for-quota decision leaves the sync gate failing for up to ~2 weeks, which stops all automatic vault Git commits.

---

\## Feature proposal

Let `bob nightly` run its wrapped maintenance steps when the shared Obsidian
sync gate fails, instead of aborting the whole run.

`src/native/nightly.rs` runs `ob sync` as a gate and returns early on failure:

\```rust
let sync_label = match run_sync_gate(&styler, &vault, &child_env) {
    Ok(label) => label,
    Err(code) => {
        print_abort_summary(&styler);
        return code;
    }
};
\```

so neither `move-done-tasks` nor `bulk-git-commit` runs. The module doc states
this is deliberate ("A failure here aborts the whole run before any wrapped step
touches the vault"), and it is right for a transient sync error. It is wrong for
a multi-day outage: `bulk-git-commit` is the vault's only durable off-machine
backup path, and it has no dependency on sync succeeding.

Options worth weighing: a `--continue-on-sync-failure` flag; running
`bulk-git-commit` unconditionally while still gating `move-done-tasks` (which
does mutate notes and is the step the gate really protects); or failing the gate
only for errors that indicate the vault is mid-transfer, treating a quota
rejection as non-blocking.

Discovered while landing epic bob-cli-1e (Remove old_lib from Obsidian Sync and
restore the vault under quota).


Epic bob-cli-1e was scoped to removing `old_lib/` from Obsidian Sync and getting
the remote back under the 1 GB quota. Changing `bob nightly`'s failure semantics
is a behavior change to a different subsystem with real safety trade-offs — the
gate exists so wrapped steps never mutate a half-synced vault — so it needs its
own design decision rather than a drive-by edit during a landing.

It surfaced now because the epic's Q2 decision (wait for version history to
expire rather than rebuild the remote vault, tracked in bob-cli-1i) leaves sync
red for up to ~2 weeks, which turns a normally-invisible design choice into ~2
weeks with no automatic vault Git commits.

## Notes

[2026-08-27T21:33:22Z · bob-cli-1n.land] Superseded by epic bob-cli-1n (retire phase, commit 4051bf5). The requested behavior is now unconditional rather than opt-in: src/native/nightly.rs no longer runs an 'ob sync' gate at all. Its STEPS list is vault-sync, move-done-tasks, vault-sync, and the run loop is documented and implemented as 'a failing step does not stop later steps' — every step runs and nightly exits with the first non-zero step code. The bulk-git-commit step this task wanted protected no longer exists; vault-sync is the durable off-machine commit path and it runs first and last. No --continue-on-sync-failure flag is needed. Verified by reading src/native/nightly.rs at 4c00ada. Closed by bob-cli-1n.land.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1j: Let bob nightly run maintenance steps when the shared sync gate fails [closed]"]
```
