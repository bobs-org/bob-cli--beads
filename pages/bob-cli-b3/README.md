# Bead: bob-cli-b3 — rfserver trusts X-Forwarded-For for its auth-suspension bucket, so token guesses are never suspended

[Bead Pages](../README.md) / bob-cli-b3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** small
**Created:** 2026-10-23 17:09:45 EDT · **Closed:** 2026-10-24 04:43:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-aw][1] | aw bound 23401 to loopback; this hardens the token suspension behind it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-aw/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `athena ~/db/bin/main/rfuncs/path_dispatcher.py _get_client_address`

`/home/bryan/db/bin/main/rfuncs/path_dispatcher.py` `_get_client_address` (line ~64) returns
`environ["HTTP_X_FORWARDED_FOR"].split(",")[-1]` whenever that header is present, and falls
back to `REMOTE_ADDR` otherwise. `Authenticator.check` keys its suspension bucket (more than 10
failed attempts in 10 minutes means SUSPENDED) on that address.

Any client can send a fresh `X-Forwarded-For` value on each request. Its token guesses then
never reach the suspension limit, and it can also exhaust another address's bucket. No proxy
fronts rfserver: since bob-cli-aw (epic bob-cli-an.6, phase 6.4) it binds `127.0.0.1:23401`
only, and the router does not forward 23401.

Fix: ignore `X-Forwarded-For` and use `REMOTE_ADDR` only. Add a regression next to
`~/db/bin/tests/test_rfserver.py`. Source constraint: `~/db/bin` is a long-dirty local
checkout of `bbugyi200/scripts` that SASE cannot open, so the bob-cli-aw edit was applied in
place. Its durable copy is tailnet `hosts/athena/rfserver/` (`server-loopback.patch`,
`tests/test_rfserver_boundary.py`, README). Add this change to that record the same way,
then restart only `tools:rfserver`. Proposed by phase bob-cli-an.6.4 (PROPOSED FOLLOW-UP).


Brute-force protection for the static `/sendmail` token works only per spoofable header
value. After the loopback bind, only local accounts can reach it. Athena was compromised
through a service account on 2026-10-17, and a local foothold could guess the token without
limit and use Athena as a mail relay.

## Notes

[2026-10-24T08:43:28Z · bob-cli-an.6.6.land] Verified by lander bob-cli-an.6.6 on athena 2026-10-24 ~04:05 EDT: ~/db/bin/main/rfuncs/path_dispatcher.py _get_client_address returns environ['REMOTE_ADDR'] only (X-Forwarded-For branch deleted, phase bob-cli-an.6.6.1). Tailnet 724837f hosts/athena/rfserver/server-suspension.patch and server-loopback.patch both reverse-apply cleanly against the live checkout; tests/test_rfserver_boundary.py is byte-identical (cmp) to ~/db/bin/tests/test_rfserver.py, and its 3 tests pass on the live source (loopback bind plus two header-blind suspension regressions: varying XFF shares one bucket and hits SUSPENDED). The listener is 127.0.0.1:23401 only (ss -ltnH), and the rfserver process started 17:32:29, after the 17:31:51 source edit. The phase's single loopback bad-token form POST returned 401. No token was printed or recorded.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b3: rfserver trusts X-Forwarded-For for its auth-suspension bucket, so token guesses are never suspended [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.1][1] | Need rfserver suspension defect details | 1 |
| read-by | [agent:bob-cli-an.6.6.land][2] | Lander bob-cli-an.6.6: confirm acceptance before closing the task | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md

<!-- sase:referenced-by:end -->
