# Bead: bob-cli-aw — Decide and enforce the access boundary for rfserver's token-authed function port 23401 on athena

[Bead Pages](../README.md) / bob-cli-aw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.land.md) · **Size:** large
**Created:** 2026-10-23 12:27:04 EDT · **Closed:** 2026-10-23 17:14:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-97][1] | bob-cli-97 restricted rfserver's metrics port 9101 and the monitoring listeners; the function port 23401 was intentionally left for this task |
| related | [bead:bob-cli-av][2] | Both are remaining 0.0.0.0 control listeners on athena found while landing bob-cli-an; firewall work could be coordinated |
| related | [bead:bob-cli-b3][3] | aw bound 23401 to loopback; this hardens the token suspension behind it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-97/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-av/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-b3/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `athena:rfserver function port 0.0.0.0:23401 (~/db/bin/main/rfuncs/server.py, RFSERVER_HOSTNAME=bbugyi.ddns.net)`

On athena, 2026-10-23:

\```bash
ss -ltn | grep ':23401'                                    # 0.0.0.0:23401 LISTEN
ssh apollo 'timeout 4 bash -c "</dev/tcp/100.87.31.114/23401" && echo open'   # open
\```

rfserver (Bryan's user Supervisor program `tools:rfserver`, source `~/db/bin/main/rfuncs/server.py`) serves its function port 23401 on every interface, including a token-authenticated `/sendmail` endpoint. `RFSERVER_HOSTNAME=bbugyi.ddns.net` (public DDNS) suggests clients reach it by that public name, so a blind loopback rebind could break local pymail callers or other clients. Phase bob-cli-an.3 rebound only rfserver's `/metrics` listener (9101) to loopback and left 23401 alone on purpose. Its nftables table `inet athena_monitoring` covers only ports 9090/9091/9100/9101/9102.

Needed: inventory 23401 clients (local pymail, other hosts, anything resolving bbugyi.ddns.net) and check router port-forwarding and public reachability. Then choose loopback, tailnet-only plus firewall, or an authenticated proxy, apply it through a reviewed sudo gate if firewall changes are needed, and verify both allowed and denied probes. Proposed by bob-cli-an.3 (PROPOSED FOLLOW-UP #3). Size large because the client set and public exposure are unknown.


A mail-sending endpoint protected only by a static token is reachable from LAN and tailnet, and possibly the public internet through DDNS. A leaked token or a token-check weakness turns athena into a mail relay.

## Notes

[2026-10-23T21:14:36Z · bob-cli-an.6.land] Verified by bob-cli-an.6 lander 2026-10-23: rfserver binds 127.0.0.1:23401 only (ss), and /etc/environment RFSERVER_HOSTNAME=127.0.0.1 is applied via a reviewed sudo gate. Loopback bad-token POST returns 401. From apollo, tailnet 100.87.31.114:23401 is refused and WAN 72.76.171.141:23401 is filtered. Client matrix: local pymail/send2en only, with no remote callers. The boundary regression (~/db/bin/tests/test_rfserver.py) passes. ~/db/bin is an uncommitted local checkout SASE cannot open, so the lander added the durable record in tailnet 05c6a5b (hosts/athena/rfserver: README, client matrix, server-loopback.patch, test copy, apply/verify/rollback). Residual XFF suspension bypass filed as bob-cli-b3.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-aw: Decide and enforce the access boundary for rfserver's token-authed function port 23401 on athena [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander recheck of task scope before closing for bob-cli-an.6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
