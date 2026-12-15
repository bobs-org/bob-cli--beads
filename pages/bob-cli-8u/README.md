# Bead: bob-cli-8u — athena root supervisord serves unauthenticated multivisor-rpc on 0.0.0.0:8051 and a world-readable XML-RPC password

[Bead Pages](../README.md) / bob-cli-8u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8f.f0--1` · **Size:** small
**Created:** 2026-10-17 10:52:20 EDT · **Closed:** 2026-10-23 12:30:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8t][1] | Same athena hardening pass: 8t sandboxes the Plex service; 8u removes a root supervisor control channel any service account could reach |
| related | [bead:bob-cli-96][2] | Both remove pre-existing bryan-to-root execution paths; cron entrypoint ownership is separate from supervisor RPC and venv ownership |
| related | [bead:bob-cli-97][3] | Adjacent pre-existing network exposures on Athena, with separate services and fixes |
| related | [bead:bob-cli-av][4] | bob-cli-8u moved the root supervisord bridge to an access-controlled IPC socket; this is the same unauthenticated bridge on Bryan's user supervisord, outside 8u's root scope |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8t/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-96/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-97/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-av/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `athena:/etc/supervisor/supervisord.conf [eventlistener:multivisor-rpc]`

On athena (no root needed):

1. `ss -ltn | grep 8051` shows `0.0.0.0:8051` LISTEN. `ps -o user,args -p $(pgrep -f multivisor-rpc)` shows it running **as root**, under root supervisord (`[eventlistener:multivisor-rpc]`), from bryan's pipx venv (`/home/bryan/.local/pipx/venvs/multivisor`, `command=/home/bryan/.local/bin/multivisor-rpc --bind *:8051`).
2. `multivisor/rpc.py` serves `MultivisorNamespaceRPCInterface(SupervisorNamespaceRPCInterface)` over zerorpc with no authentication. Any local user (including service accounts like `plex`) and any LAN/tailnet host can call the full supervisor API: stop/start/signal programs, read logs, shutdown/restart supervisord.
3. `ls -l /etc/supervisor/supervisord.conf` shows `-rw-r--r-- root root`. The file holds the `[inet_http_server]` (127.0.0.1:8001) `username`/`password`, so any local user can read the XML-RPC password.
4. The site-packages under that venv are group-writable (bryan) and owned by bryan, so code executed as root lives in a user-writable tree (bryan → root without sudo).

Found while triaging the 2026-10-17 Plex compromise (`research:202610/athena_plex_compromise_incident_report.md`). Stock supervisor has no arbitrary-exec RPC, and the root supervisord log has no entries in the breach window, so there's no evidence it was used.

Fix (one reviewed sudo batch on athena):
- Bind multivisor-rpc to `127.0.0.1:8051` (or the tailscale IP), or remove the eventlistener if multivisor's web UI is no longer used.
- `chmod 600 /etc/supervisor/supervisord.conf` and rotate the inet_http_server password (update any multivisor/supervisorctl client config that uses it).
- Run multivisor-rpc from a root-owned venv (e.g. `/opt/multivisor`) instead of `/home/bryan`, or run it as a non-root user if it only needs read access.
- Verify: `ss -ltn` shows no `0.0.0.0:8051`; `sudo -u nobody cat /etc/supervisor/supervisord.conf` fails; supervisorctl and multivisor still work.


Any compromised service account on athena (as `plex` was on 2026-10-17) or any compromised LAN/tailnet device can stop, restart, or shut down every supervisor-managed program, including bryan's nested user supervisord. Root also executes code from a bryan-writable tree, which turns any bryan-level compromise into root without the sudo password. Medium severity: it's not a direct root shell, but it's a free privilege boundary violation on a box that was just breached.

## Notes

[2026-10-21T22:15:59Z · bob-cli-an.1--3] Baseline: the tracked 2026-10-17 audit reported unauthenticated multivisor-rpc on 0.0.0.0:8051 running as root from Bryan-owned pipx code, plus a world-readable root config containing HTTP credentials. Fix deployed on Athena through reviewed SASE sudo gates: retire TCP 8051; run multivisor-rpc as bryan over IPC; retain root Supervisor administration on /tmp/supervisor.sock (root:bryan, 0770); bind authenticated HTTP control to 127.0.0.1:8001 with rotated credentials; protect /etc/supervisor/supervisord.conf as root:root 0600 and local Multivisor configs as bryan:bryan 0600. The IPC bridge socket is bryan:bryan 0700. Verification: final installer and service restart commands passed; the credential-safe verifier rerun passed (exit 0, output suppressed), covering unauthorized HTTP rejection, nobody denial, authenticated Multivisor login, root@athena status, and supervised health. As bryan, supervisorctl over the Unix socket listed multivisor-rpc and supervisor:bryan@athena RUNNING; ss showed only 127.0.0.1:8001 and no 8051 listener; process output showed multivisor-rpc running as bryan; stat confirmed all config and socket modes above. Remaining constraints: Bryan intentionally retains root control through the protected group socket; authenticated HTTP remains loopback-only; the Bryan-owned venv remains in use only by the unprivileged RPC process. Earlier installer and verifier attempts exited nonzero; later approved install/restart and verifier rerun succeeded, and suppressed output does not establish the earlier failure causes. No credential values recorded.

[2026-10-23T16:30:56Z · bob-cli-an.land] Lander bob-cli-an.land verified live on athena 2026-10-23: ss shows no 8051 listener, and the authenticated inet_http_server listens only on 127.0.0.1:8001. /etc/supervisor/supervisord.conf is root:root 0600, and /tmp/supervisor.sock is root:bryan 0770. The root bridge multivisor-rpc runs as bryan on ipc:///tmp/supervisor-root-multivisor.sock, a bryan:bryan 0700 socket. Install, verify, and rollback source is committed in tailnet 6af6375 hosts/athena/supervisor. Phase bob-cli-an.1 recorded gated install, restart, and verifier passes, including nobody denial. Out of scope and pre-existing: Bryan's user supervisord still serves unauthenticated multivisor-rpc on 0.0.0.0:8052 (reachable from apollo) and Multivisor web on 0.0.0.0:8100, now tracked as bob-cli-av.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8u: athena root supervisord serves unauthenticated multivisor-rpc on 0.0.0.0:8051 and a world-readable XML-RPC password [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.1--3][1] | Need existing baseline/fix evidence and context for recording the live verification | 2 |
| read-by | [agent:bob-cli-an.land][2] | Confirm close applied | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.land.md

<!-- sase:referenced-by:end -->
