# Bead: bob-cli-1aj — A held queue change is answered and reopened every minute, so three machines flood the vault with commits

[Bead Pages](../README.md) / bob-cli-1aj

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.kellys\_mbp.bob-cli-1ai](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.kellys_mbp.bob-cli-1ai/README.md) · **Size:** large
**Created:** 2026-12-29 15:20:26 EST

## Description

Found while checking whether `bob-cli-15a` was done (work on `bob-cli-1ai`). bob 0.10.0+358.gbb22b20.

One queued `refuse_task` cannot be made, so the enrolled Mac holds it as a conflict with
cause `queue`. From then on two rules disagree about that conflict:

- Every sync, on every machine, answers it `fixed` (`src/native/vault_sync/records.rs`,
  the `Reply::answered(…, FIXED, …)` near line 649).
- The enrolled Mac's next delivery finds the change still pending with an answered hold, and
  writes `reopened` (`hold` in `src/native/note_queue/delivery.rs`).

Each write is its own vault commit, and each push makes the other machines merge and answer
again. Measured on the live vault for conflict `c-3af7be624ad5`, queue item
`q-8b66c71000d2`, from 2026-12-28 13:15 to 2026-12-29 15:16 EST:

| Event | Host | Count |
| --- | --- | ---: |
| `reopened` | Mac | 1,648 |
| `answered: fixed` | Mac | 1,648 |
| `answered: fixed` | athena | 1,542 |
| `answered: fixed` | apollo | 1,519 |

The vault got about 10,350 commits since 2026-12-28 00:00, against 2,265 on the day before.
The journals of the three hosts are at 1.2 MB and growing.

The loop also hides the held change: `bob conflicts list` says "No conflicts" while
`bob vault-sync status` says `pending: 1, 1 held (see bob conflicts)`.

Not traced: which condition makes the scan call a held refusal fixed. The refusal's
`before` and `proposed` texts are both set and `current` is null.

To stop it now, Bryan can answer the held change with `bob conflicts resolve` (`dismiss`) at a
moment when it is listed. An agent may not answer conflicts.

---

\## Bug

- **Location:** `src/native/vault_sync/records.rs (save_fixes) and src/native/note_queue/delivery.rs (hold)`

On the enrolled Mac: `bob vault-sync status` shows `1 held`. Then, in the vault,
`git log --since='1 hour ago' --format=%s | grep -c 'queue(.*hold q-8b66c71000d2'` keeps growing by about one a
minute, and each of those commits appends one `reopened` event to the Mac's file in `_conflicts/journal/`.


Thousands of vault commits and merges a day on three machines, growing journals, and a held change Bryan cannot see.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1aj: A held queue change is answered and reopened every minute, so three machines flood the vault with commits [open]"]
```
