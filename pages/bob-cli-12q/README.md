# Bead: bob-cli-12q — bob-plugins task-status-cycler: 'a pane that opens before the vault write takes the edit itself' fails intermittently under a loaded unit run

[Bead Pages](../README.md) / bob-cli-12q

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a5.plan--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a5.plan.md) · **Size:** small
**Created:** 2026-12-22 07:06:05 EST

## Description

Seen in bob-plugins while verifying `plan:202612/gmail_task_envelope_1.md`. That work touches only bob-ledger-tools, not task-status-cycler.

The daily note's open editor kept the live `[[sase#^fix]]` link under the next Pomodoro instead of receiving the struck link under the finished one, so the write appears to have missed the pane that opened during `vault.process`.

---

\## Flake report

- **Test:** `scripts/test-task-status-cycler-today-links.cjs::a-pane-that-opens-before-the-vault-write-takes-the-edit-itself`
- **Repro:** `npm run test:unit`

1 failure in 13 runs at 589d0912 with an unrelated bob-ledger-tools change. It failed in one full test:unit run that shared the machine with validate and docs:check. It passed in the next full test:unit run, in 3 serial runs of the file, and in 8 parallel runs of the file.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12q: bob-plugins task-status-cycler: 'a pane that opens before the vault write takes the edit itself' fails intermittently under a loaded unit run [open]"]
```
