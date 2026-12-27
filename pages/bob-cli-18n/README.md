# Bead: bob-cli-18n — An inbox move leaves today's link on the old note when -b and BOB\_DAY\_FILE are relative paths

[Bead Pages](../README.md) / bob-cli-18n

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) · **Size:** medium
**Created:** 2026-12-27 06:33:29 EST

## Description

When a capture moves an inbox task to a new home, Bob repairs the links that named the old note. With a relative `--bob-dir` and a relative `BOB_DAY_FILE`, it skips today's note: the task moves, and today keeps a dead `[[mac_inbox#^mv]]`.

Proposed by `bob-cli-183.1.3` (note #3), which saw it on the base build `72f6cad1f`. The `bob-cli-183.1` land agent reproduced it on `735ed67b8`.

The routed line shows the difference. Absolute paths end with `· 1 link repaired`; relative paths do not. Likely cause: the repair compares today's note by path without resolving both sides to one form. That is not confirmed.

Tagging the task in the same draft (`@mac_inbox+mv %o:agent`) is not affected, because that link is written after the move.

---

\## Bug

- **Location:** `src/native/capture inbox-route move, link repair in today's note`

In a scratch folder make `vault/work.md` (an area note with `## Tasks`), `vault/inbox.md`, `vault/mac_inbox.md` (`type: "[[area]]"`, `parent: "[[inbox]]"`, one task `- [ ] #task Move me ^mv`) and a day note with `## Pomodoros` and one open Pomodoro. Then, from that folder:

`BOB_DAY_FILE=vault/2026/20261227.md BOB_NOW="2026-12-27 10:00:00" bob capture -b vault -i 1=work -- '@mac_inbox:mv'`

The task is in `work.md`, but today's note has `[[mac_inbox#^mv]]`. Use absolute paths for both and today's note has `[[work#^mv]]`.


Scripts and shells that use relative paths. The app and cron use absolute paths, so Bryan rarely meets it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18n: An inbox move leaves today's link on the old note when -b and BOB_DAY_FILE are relative paths [open]"]
```
