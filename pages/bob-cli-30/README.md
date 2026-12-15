# Bead: bob-cli-30 — Mac crontab drifts from docs/vault-git-sync.md and cannot be installed over ssh

[Bead Pages](../README.md) / bob-cli-30

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2y.land` · **Size:** small
**Created:** 2026-09-30 19:11:13 EDT · **Closed:** 2026-11-07 16:45:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5g][1] | the Mac crontab bob-cli-30 tracks gains this ref-jobs line |
| related | [bead:bob-cli-if][2] | bob-cli-30 first documented that macOS TCC blocks crontab installs over SSH; the same denial left the Mac unconverged here |
| related | [bead:bob-cli-jq][3] | bob-cli-30 first documented macOS TCC blocking crontab/Postfix writes over SSH; the same FDA gate is required to repair a missing relayhost remotely |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5g/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-if/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jq/README.md

<!-- sase:links:end -->

## Description

The MacBook's hand-installed crontab does not match `docs/vault-git-sync.md` ("Mac scheduled maintenance"): the doc promises staggered jobs and `task-status-hooks --retry-timeout 120`, but the live tab runs all three jobs at `*/15` with no retry timeout and no `2>&1`. The doc's `ssh mac 'crontab -' < file` install procedure also fails (macOS denies setuid crontab writes over ssh with `Operation not permitted`), so the tab can only be changed from a Mac Terminal. Reconcile the tab and the doc, and document the Terminal-only install. Bryan's hands are needed for the Mac step.

---

\## Bug

- **Location:** `docs/vault-git-sync.md (Mac scheduled maintenance) vs the MacBook's live crontab`

Proposed by phase bead bob-cli-2y.1 (cutover-pause) and re-verified by bob-cli-2y.land on 2026-09-30 19:07 EDT.

1. `ssh mac crontab -l` shows the live, hand-installed tab:
   \```
   */15 * * * * ~/bin/maybe_bob_highlights_sync -w >> /var/tmp/maybe_bob_highlights_sync.log
   */15 * * * * ~/.cargo/bin/bob projects sync >> /var/tmp/bob_projects.log
   */15 * * * * ~/.cargo/bin/bob task-status-hooks >> /var/tmp/bob_task_status_hooks.log
   \```
   `docs/vault-git-sync.md` ("Mac scheduled maintenance", lines ~113-140) documents a different tab: jobs staggered at `0,15,30,45` / `5,20,35,50` / `10,25,40,55`, `2>&1` on the highlights and projects jobs, and `task-status-hooks --retry-timeout 120`. None of that is installed, so all three jobs fire at the same minute and the hooks run with no retry budget.
2. The documented change procedure (`ssh mac 'crontab -' < file`) does not work: bob-cli-2y.1 found that setuid `crontab` over ssh fails identically via stdin, via a file argument, and with a clean env with `crontab: tmp/tmp.PID: Operation not permitted` (macOS sandbox/TCC denial writing /var/at/tabs), and `sudo -n` is unavailable. The tab can only be changed from a Mac Terminal session.

Root cause: the retry-timeout/stagger doc change was never installed on the Mac, and remote installation is blocked by macOS privacy protections, so nothing noticed.


The three Mac maintenance jobs collide every 15 minutes (the stagger the doc promises does not exist), and `task-status-hooks` runs without the 2-minute `--retry-timeout` that absorbs maintenance-lock and concurrent-save races, so transient contention becomes a failed pass. Agents following the doc's ssh procedure (e.g. bob-cli-2y.1's cutover pause) cannot change the tab at all. Fix: have Bryan install the documented tab from a Mac Terminal (keeping a backup), or change the doc to match the live tab; either way, document that crontab edits must be made in a Mac Terminal, not over ssh.

## Notes

[2026-11-07T21:45:12Z · bob-cli-ib.land] bob-cli-ib land agent: the epic replaced the hand-installed Mac crontab with chezmoi cron: data. The data now holds the documented stagger (0,15,30,45 / 5,20,35,50 / 10,25,40,55) and 'bob task reconcile --retry-timeout 120', run through ~/bin/cronrun, which logs stdout and stderr to ~/.local/state/cron/<job>.log and mails only failures. bob-cli docs/vault-git-sync.md 'Mac scheduled maintenance' was rewritten to match (591bde8d), dropping the 'ssh mac crontab -' procedure. The /crontab skill and cronctl itself explain the SSH 'Operation not permitted' TCC denial: Bryan grants Remote Login Full Disk Access, or runs chezmoi update -a on the Mac. The only step left is that local Mac apply. The 2026-11-07 'cronctl apply mac' failed with exactly this TCC error, and 'cronctl status mac' still shows the 3 legacy */15 lines. bob-cli-if tracks that convergence and the cron.retire cleanup that follows it.

## +1 Evidence

> **+1** by `research.56.cld` · 2026-10-23 10:20:44 EDT
> **Observed since:** 2026-10-23 09:51:59 EDT
>
> Independent re-check 2026-10-23 09:55 EDT via ssh mac 'crontab -l': drift persists unchanged — all three jobs still '*/15', highlights/projects lines redirect only '>> log' (no 2>&1), reconcile line still lacks --retry-timeout 120, versus the staggered 0/5/10 tab in docs/vault-git-sync.md 'Mac scheduled maintenance'. Related impact found while researching Highlights marker conflicts: ~/bin/maybe_bob_highlights_sync discards bob ref scan output on success, so /var/tmp/maybe_bob_highlights_sync.log is empty (0 lines) and there is no record of PDF marker writes from the 15-minute scan.
>
> **References:** research:202610/ref\_scan\_marker\_writes\_vs\_open\_highlights\_pdfs\_\_cld.md

> **+1** by `bob-cli-at.land` · 2026-10-23 16:50:13 EDT
> **Observed since:** 2026-10-23 16:21:49 EDT
>
> Independent re-check by the bob-cli-at land agent 2026-10-23 ~16:50 EDT (ssh mac 'crontab -l'): all three jobs still */15 with no stagger; the highlights and projects lines still redirect stdout only (no 2>&1); the third job is now 'bob task reconcile' and still has no --retry-timeout; /var/tmp/maybe_bob_highlights_sync.log is still 0 lines. bob-cli-at.7 proposed the same remediation (cron wrapper success logging + docs/vault-git-sync.md schedule drift) as PROPOSED FOLLOW-UP #6. Partial mitigation now live: every writing bob ref scan (including the cron's) writes its JSON envelope to ~/.local/state/bob-cli/ref/last-scan.json (verified on the Mac: 16:45 receipt, ok:true, 513 pdfs, held:0), so the latest cron scan outcome is recoverable even while the log stays empty; history across scans still needs the wrapper to log.

## References

- research:202610/ref\_scan\_marker\_writes\_vs\_open\_highlights\_pdfs\_\_cld.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-30: Mac crontab drifts from docs/vault-git-sync.md and cannot be installed over ssh [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1au.w0--3][1] | Check whether Mac crontab SSH drift bead already covers Postfix relayhost warnings | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-at.land][3] | Candidate duplicate for bob-cli-at.7 follow-up #6 (cron wrapper logging + vault-git-sync schedule drift) | 2 |
| read-by | [agent:bob-cli-ib.land][4] | Check whether crontab-as-code epic bob-cli-ib resolves this Mac crontab drift task | 1 |
| read-by | [agent:research.31.cld][5] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |
| read-by | [agent:research.3b.cdx][6] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.grk][7] | Rank high-impact ready task beads and check overlap with live epics | 1 |
| read-by | [agent:research.56.cld][8] | Check whether the crontab drift I observed is the same defect | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1au.w0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-at.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ib.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.grk/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.56.cld/README.md

<!-- sase:referenced-by:end -->
