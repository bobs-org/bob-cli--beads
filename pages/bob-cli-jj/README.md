# Bead: bob-cli-jj — Unattended bob task reconcile failures mail daily-note-missing and vault-changed stops

[Bead Pages](../README.md) / bob-cli-jj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ar--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ar.md) · **Size:** large
**Created:** 2026-11-10 07:06:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-6z][1] | both concern unattended bob task reconcile: 6z warns when it has not run, this bead asks whether its existing failure exits should mail |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6z/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/task_status_hooks/sync.rs` (`sync_task_statuses`) and `src/native/task_status_hooks_write/model.rs` (`vault_changed`)

Mac cron job `bob-task-reconcile` (`bob task reconcile --retry-timeout 120`) mailed three failures to `MAILTO` on 2026-11-10:

1. **08:44Z and 10:56Z:** `daily note does not exist: .../2026/20261110.md`. `sync_task_statuses` returns this as soon as today's daily note is missing. It is not retryable, so `--retry-timeout` does not help. This happens when the Mac is awake before the day's daily note exists.
2. **11:10Z:** `applied 13 note(s) then stopped because the vault changed`. That is a partial apply. `is_retryable` allows `vault_changed` only when `applied_files` is empty; a partial apply is terminal, so `--retry-timeout` does not retry it.

Once Mac cron mail is relayed through athena, these exits will reach Gmail whenever they happen while the Mac is awake.

Should an unattended run treat either of these as a non-failure (exit 0, no MAILTO), retry vault-changed partial applies, or keep mailing them as real failures?

Do not change `cronrun`, `cronctl`, `MAILTO`, or the job schedule as part of this bead.

Related: `bob-cli-6z` (PRE-tier notice when reconcile has not run since midnight) is about stale reconcile, not these exit codes.

---

\## Bug

- **Location:** `src/native/task_status_hooks/sync.rs (sync_task_statuses); src/native/task_status_hooks_write/model.rs (vault_changed)`

Mac cron: bob task reconcile --retry-timeout 120 while today's daily note is missing, or while another writer mutates the vault during a partial apply (2026-11-10 08:44Z, 10:56Z, 11:10Z).

cronrun mails stderr to MAILTO; after the Mac Postfix relay lands, Bryan receives those failures in Gmail whenever the Mac is awake.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jj: Unattended bob task reconcile failures mail daily-note-missing and vault-changed stops [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ar--code][1] | Confirm the filed reconcile-noise follow-up before staging postfix sudo | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ar.md

<!-- sase:referenced-by:end -->
