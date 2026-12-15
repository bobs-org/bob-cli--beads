# Bead: bob-cli-if — Converge the Mac crontab, then delete the temporary cron.retire migration aid

[Bead Pages](../README.md) / bob-cli-if

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ib.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ib.land.md) · **Size:** small
**Created:** 2026-11-07 16:42:09 EST · **Closed:** 2026-11-09 12:07:04 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-30][1] | bob-cli-30 first documented that macOS TCC blocks crontab installs over SSH; the same denial left the Mac unconverged here |
| related | [bead:bob-cli-ew][2] | The Mac's drifting hostname (Kellys-MBP vs enrolled Kellys-MacBook-Pro) makes the crontab hook render empty, so the local apply in step 1 silently skips the Mac until bob-cli-ew is fixed or both names are enrolled |
| related | [bead:bob-cli-ig][3] | both edit the cron: data in home/.chezmoidata.yaml; land the retire deletion before or with the data move |
| related | [bead:bob-cli-jq][4] | bob-cli-if converged the Mac crontab; this bead watches Postfix relayhost drift that crontab sync cannot see |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-30/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ew/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ig/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jq/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Delete the temporary `cron.retire:` migration aid from the chezmoi repo's
`home/.chezmoidata.yaml` once every enrolled machine has converged. It holds 12 legacy
athena lines and 3 legacy Mac lines. Use the `/crontab` skill flow.

Current state, verified by the bob-cli-ib land agent on 2026-11-07 with
`cronctl status --all`:

- athena and apollo are `in_sync`, and athena has no retire lines left.
- mac is `unmanaged`: no managed block yet, and its 3 legacy `*/15` lines are still live.
  The post-commit `cronctl apply mac` (monitor n7hy5x) failed with
  `crontab: tmp/tmp.10253: Operation not permitted`, because macOS TCC blocks crontab
  installs over SSH unless Remote Login has Full Disk Access.

Steps:

1. Bryan converges the Mac. Either run `chezmoi update -a` in a Mac Terminal, which fires
   the `run_onchange_after_sync_crontab` hook and then `cronctl sync`, or grant Full Disk
   Access to remote users (System Settings > General > Sharing > Remote Login) and run
   `cronctl apply mac` from any machine.
2. Run `cronctl status --all` and confirm it prints `cron.retire can be deleted`.
3. Delete the whole `retire:` key and its comment. Run `cronctl check --source <checkout>`
   and `cronctl diff <m> --source <checkout>` for athena and mac. The diff must show no
   block change.
4. Commit, then converge with the staged `cronctl apply` monitor the skill describes.


The bob-cli-ib epic designed `cron.retire` as a temporary aid and asked for this cleanup to
be recorded as a follow-up. It cannot finish inside the epic: the Mac has to apply the
managed block first, and only Bryan can do that, from a local Terminal or by granting Full
Disk Access.

## Notes

[2026-11-09T17:07:04Z · 1ak--1] Verified cron.retire is gone: cronctl status --all JSON reports retire.lines=0 and retire_present=[] on apollo, athena, and mac; cronctl check --source reports 0 retire lines on all three. The live Mac crontab is still drifted (disabled 15-minute bob-gmail-sync vs desired hourly 7 * * * *); cronctl apply mac failed with crontab Operation not permitted (macOS TCC over SSH). Athena is in_sync. Did not retry the SSH crontab install.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-if: Converge the Mac crontab, then delete the temporary cron.retire migration aid [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ak--code][1] | Need bead status so the apply follow-up can close it after retire cleanup is verified | 1 |
| read-by | [agent:1au.w0--3][2] | Check whether Mac crontab converge bead already covers Postfix relayhost warnings | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ak.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1au.w0.md

<!-- sase:referenced-by:end -->
