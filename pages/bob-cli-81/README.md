# Bead: bob-cli-81 — vault-sync loops forever when a conflicted .bob/stats journal's \_conflicts/ copy is gitignored

[Bead Pages](../README.md) / bob-cli-81

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.4k.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4k.cld/README.md) · **Size:** medium
**Created:** 2026-10-15 15:29:44 EDT · **Closed:** 2026-10-21 12:42:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-49][1] | Same resolve_conflicts path: run_notify fires on each conflict cycle, so this loop also re-triggers that notification bug every ~20s |
| related | [bead:bob-cli-9w][2] | This lock race is the trigger that feeds bob-cli-81's ignored-conflict-copy loop; fixing either one stops the Oct 15/19 pattern |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-49/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9w/README.md

<!-- sase:links:end -->

## Description

\## What happens

Since 2026-10-15 05:39 EDT, athena's `bob-vault-sync` watcher has been failing every ~20 s.
Each cycle hits a both-modified conflict on `.bob/stats/review/2026-10.kellys-macbook-pro.jsonl`
(plus `bob.md` and `cash.md`). `resolve_conflicts` (src/native/vault_sync.rs) writes the
local stage to `_conflicts/.bob/stats/review/<stem>.athena-<ts>.jsonl` via
`conflict_copy_path`, which mirrors the original's parent directories under `_conflicts/`.
The vault `.gitignore` starts with `*` and only unignores the root-anchored
`!/.bob/stats/**/*.jsonl`, so that mirrored path stays ignored. `git_add_path` then fails with
"The following paths are ignored by one of your .gitignore files". The cycle errors out, the
next cycle reports `interrupted_merge_recovered: true`, and the whole thing repeats.

\## Evidence (athena, 2026-10-15 ~15:25)

- `bob vault-sync status --json`: `last_success_at` 05:38:35, and `last_attempt_at` keeps advancing.
  `last_error` reads "git failed: The following paths are ignored by one of your .gitignore files:
  _conflicts/.bob/stats/review/2026-10.kellys-macbook-pro.athena-2026-10-15T152400-0400.jsonl".
- `journalctl --user -u bob-vault-sync.service` logs the same error first at 05:39:31, then every ~20 s.
- `git check-ignore -v _conflicts/.bob/stats/review/x.jsonl` matches `.gitignore:3:*`.
- `~/bob/_conflicts/` now holds about 3,300 files: 1,642 `bob.athena-*.md`, 1,642 `cash.athena-*.md`,
  and about 1,659 `_conflicts/.bob/stats/review/*.jsonl`.
- `.git/MERGE_HEAD` exists, and `git status` shows `UU bob.md` / `UU cash.md`.

\## Likely fix direction

Conflict copies have to be addable, whatever the vault's allowlist says. Two candidates:
use `git add -f` for paths this code generates under `_conflicts/`, or flatten or escape
dot-directories in `conflict_copy_path`. Separately, append-only per-host journals under
`.bob/stats/**` probably should not take the quarantine path at all. A `merge=union`
gitattribute, or keeping the remote copy and re-appending local lines, avoids the conflict.
Add a regression test that runs a conflicted `.bob/stats/...jsonl` through `resolve_conflicts`
against an allowlist-style `.gitignore`.

Cleanup of the accumulated `_conflicts/` copies and the stuck athena merge is a separate,
user-gated operational step. Do not bulk-delete the quarantined copies without Bryan.

---

\## Bug

- **Location:** `src/native/vault_sync.rs resolve_conflicts / conflict_copy_path / git_add_path; vault .gitignore root-anchored !/.bob/stats/**/*.jsonl`

On athena: bob vault-sync status --json shows last_error 'paths are ignored by one of your .gitignore files: _conflicts/.bob/stats/review/...jsonl'; journalctl --user -u bob-vault-sync.service shows it every ~20s since 2026-10-15 05:39; git check-ignore -v _conflicts/.bob/stats/review/x.jsonl matches .gitignore:3:*

athena's vault sync is wedged mid-merge (UU bob.md, cash.md) and quarantines bob.md/cash.md copies every cycle (~3,300 files in _conflicts/ in 10 hours); athena-side edits (bob nightly, task archive) cannot sync

## Notes

[2026-10-21T16:42:45Z · 12v] 2026-10-21 backlog audit at bob-cli 2f0751d4: source/history review verifies scoped force-add of quarantine paths, recovery of an interrupted fast-forward before staging or committing, bounded lock retries, foreground Git maintenance in ob::git_command, and a halt after a second interrupted merge of the same SHA. The broken run_notify calls are removed; cross-host alerts remain the distinct feature bob-cli-9x. tests/cli/vault_sync.rs includes ignored-journal conflict, HEAD.lock recovery/retry, and repeated-merge halt regressions; ob.rs covers maintenance argv. Reviewed tests rather than claiming a new suite run. Historical quarantine cleanup remains explicitly user-gated and is not part of these code fixes.

## +1 Evidence

> **+1** by `121` · 2026-10-19 12:41:07 EDT
> **Observed since:** 2026-10-19 12:29:30 EDT
>
> Independent recurrence on athena, 2026-10-19 12:06:47–12:27:18 EDT: 60 cycles, each conflicting on .bob/stats/review/2026-10.kellys-mbp.jsonl and sase.md and failing with the same 'paths are ignored' error on _conflicts/.bob/stats/review/...jsonl. It left 60 identical sase.md copies (all equal to Mac commit 18c22602) and ended only when someone made a merge commit by hand at 12:27:18. The Oct 15 loop ran ~1,822 cycles (05:39–16:23) until a manual reset to origin/master. Tested on today's exact case: merge=union on .bob/stats/**/*.jsonl merges local 'A B' against remote 'A B C' cleanly to 'A B C'. Also suggest a circuit breaker: stop and notify once when the same origin SHA forces a second interrupted-merge abort. The trigger (half-applied fast-forward caused by git 2.47's detached auto-gc holding HEAD.lock) is filed separately as bob-cli-9w.
>
> **References:** file:explicit:054c95c808843ddb7b8497fb

## References

- file:explicit:054c95c808843ddb7b8497fb

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-81: vault-sync loops forever when a conflicted .bob/stats journal's _conflicts/ copy is gitignored [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:121][1] | Check whether the athena vault-sync conflict loop is already tracked and what it covers | 1 |
| read-by | [agent:research.4k.final][2] | Confirm the athena vault-sync bug cited as a precondition for the sase_blog merge | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.121/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4k.final/README.md

<!-- sase:referenced-by:end -->
