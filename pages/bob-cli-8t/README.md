# Bead: bob-cli-8t — Sandbox plexmediaserver with a systemd hardening drop-in on athena

[Bead Pages](../README.md) / bob-cli-8t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8f.f0` · **Size:** large
**Created:** 2026-10-17 10:05:26 EDT · **Closed:** 2026-10-18 10:24:41 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8u][1] | Same athena hardening pass: 8t sandboxes the Plex service; 8u removes a root supervisor control channel any service account could reach |
| related | [bead:bob-cli-98][2] | Optional authenticated follow-up retains N/A coverage after the approved sandbox acceptance |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8u/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-98/README.md

<!-- sase:links:end -->

## Description

Sandbox plexmediaserver on athena with a systemd drop-in so a future Plex RCE cannot read Bryan's home or persist outside Plex's data dir:

`ProtectHome=yes` (would have hidden the plaintext sudo password and API keys the 2026-10-17 attacker could read), `ProtectSystem=strict` + `ReadWritePaths=/var/lib/plexmediaserver /mnt/hercules/plex`, `PrivateTmp=yes`, `NoNewPrivileges=yes`, `NoExecPaths=/tmp /var/tmp /dev/shm`, `RestrictSUIDSGID=yes`, `ProtectKernelModules=yes`, `ProtectKernelTunables=yes`, `LockPersonality=yes`, and `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK`. Must be validated against hardware transcoding (`/dev/dri`, render/video groups), DLNA, library scans of /mnt/hercules, and Plex's own updater/codec downloads; check `systemd-analyze security plexmediaserver` before/after.

Evidence: research:202610/athena_plex_compromise_incident_report.md ("Preventing a repeat" #3).

---

\## Feature proposal

systemd hardening drop-in for plexmediaserver (ProtectHome, ProtectSystem=strict, PrivateTmp, NoExecPaths, ...)

Needs testing against hardware transcoding and library scans, which the approved incident plan did not scope.

## Notes

[2026-10-18T14:24:41Z · bob-cli-8v.land] Landing verification under approved plan plan:202610/athena_plex_autoupdate_and_sandbox.md: tailnet d95f153 committed the exact hardening.conf and recovered probes; all source SHA-256 values match the recovery report, sources compile, and the installed readable drop-in matches byte-for-byte. Live 2026-10-18 systemctl confirms disabled/inactive/dead/MainPID=0 (as_found), ProtectHome=yes, ProtectSystem=strict, intended writable paths, noexec on tmp/shm and explicit media bind, empty capabilities, RestrictNamespaces=yes, ProtectProc=invisible, DevicePolicy=auto with no DeviceAllow; exposure is 3.3 versus 9.2 baseline. No bead-listed option dropped; GPU/device allowlists, W+X denial, ProcSubset=pid, SystemCallFilter and IPAddressDeny are deliberately excluded for documented GPU/JIT, proc, syscall and network compatibility. Read final completed probe/client/restore gate transcripts: all namespace checks PASS, counts 7275/835 unchanged, zero zz codecs, no UPnP mapping, zero sandbox log matches, successful lower-quality tailnet playback answer, then successful state restoration. Authenticated refresh/scan, server-side 720p/NVENC attribution and updater are N/A because local token absent; codec download not demonstrated; DLNA disabled. These satisfy the approved explicit N/A acceptance clause, not a claim of unexercised feature success. Optional fuller coverage from 8v.2 notes #1/#2 is consolidated in bob-cli-98; its missing client-details subproposal is not required to repeat the already successful fallback. The epic remains open for unrelated-to-sandbox apt collector landing repairs.

## References

- research:202610/athena\_plex\_compromise\_incident\_report.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8t: Sandbox plexmediaserver with a systemd hardening drop-in on athena [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8v.land--1][1] | Closeout recheck of status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md

<!-- sase:referenced-by:end -->
