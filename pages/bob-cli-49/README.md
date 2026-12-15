# Bead: bob-cli-49 — Vault-sync conflict notification invokes the Pomodoro loop with missing arguments

[Bead Pages](../README.md) / bob-cli-49

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-46.land` · **Size:** large
**Created:** 2026-10-04 09:47:37 EDT · **Closed:** 2026-10-21 12:42:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-81][1] | Same resolve_conflicts path: run_notify fires on each conflict cycle, so this loop also re-triggers that notification bug every ~20s |
| related | [bead:bob-cli-9w][2] | Same vault_sync.rs cycle; each failed loop cycle re-runs run_notify |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-81/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9w/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-46.3 note #1. src/native/vault_sync.rs::run_notify synchronously runs bob notify with no PRE_CHECK_SLEEP or POST_NOTIFY_SLEEP, discards both output streams, and accepts every Ok exit status. Native notify::parse_args requires exactly two timing arguments: bob pomodoro notify with none reproduced exit 2 during bob-cli-46 landing on 2026-10-04. The identical run_notify code exists in pre-epic fc438bc. Determine the intended one-shot vault-conflict notification contract and implement it with an observable failure path. Do not merely supply sleeps: notify::run_loop is an endless Pomodoro watcher, so a synchronous call would hang vault sync. Cover a resolved conflict, a missing notifier, and failed notification without mutating production vault state. The legacy bob notify spelling is intentionally retained for mixed installed binary versions.

---

\## Bug

- **Location:** `src/native/vault_sync.rs::run_notify and src/native/notify.rs::parse_args/run_loop`

Run bob pomodoro notify with no args: exit 2, usage requires PRE_CHECK_SLEEP POST_NOTIFY_SLEEP. Inspect run_notify: invokes equivalent bob notify with no args, null stderr, ignores nonzero status; identical on fc438bc.

Resolved Git conflicts never deliver the intended notification and the caller hides the usage error.

## Notes

[2026-10-21T16:42:45Z · 12v] 2026-10-21 backlog audit at bob-cli 2f0751d4: source/history review verifies scoped force-add of quarantine paths, recovery of an interrupted fast-forward before staging or committing, bounded lock retries, foreground Git maintenance in ob::git_command, and a halt after a second interrupted merge of the same SHA. The broken run_notify calls are removed; cross-host alerts remain the distinct feature bob-cli-9x. tests/cli/vault_sync.rs includes ignored-journal conflict, HEAD.lock recovery/retry, and repeated-merge halt regressions; ob.rs covers maintenance argv. Reviewed tests rather than claiming a new suite run. Historical quarantine cleanup remains explicitly user-gated and is not part of these code fixes.

## References

- [bead:bob-cli-46.3](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-46/bob-cli-46.3.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-49: Vault-sync conflict notification invokes the Pomodoro loop with missing arguments [closed]"]
```
