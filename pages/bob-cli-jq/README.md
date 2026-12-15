# Bead: bob-cli-jq — cronctl status should warn when an enrolled machine has no Postfix relayhost

[Bead Pages](../README.md) / bob-cli-jq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1au.w0--3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1au.w0.md) · **Size:** medium
**Created:** 2026-11-10 09:36:45 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-30][1] | bob-cli-30 first documented macOS TCC blocking crontab/Postfix writes over SSH; the same FDA gate is required to repair a missing relayhost remotely |
| related | [bead:bob-cli-ew][2] | bob-cli-ew tracks Mac hostname drift that also breaks cronctl identity; HostName pin is part of the mail-relay repair |
| related | [bead:bob-cli-if][3] | bob-cli-if converged the Mac crontab; this bead watches Postfix relayhost drift that crontab sync cannot see |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-30/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ew/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-if/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

`cronctl status` should warn when an enrolled machine's Postfix has no `relayhost`.

On 2026-11-10 the Mac's `/etc/postfix/main.cf` had no relay, so cron failure mail went straight to Gmail from `bbugyi@Kellys-MBP.localdomain`. Gmail rejected it with `550 5.7.26` (no SPF/DKIM). Bounces landed only in `/var/mail/bbugyi` on the Mac; `cronctl status mac` stayed silent. macOS upgrades can reset `/etc/postfix/main.cf`, so this can recur without a crontab diff.

Probe `postconf -n` for `relayhost` on each reachable enrolled machine (athena, apollo, mac). When it is empty, report a warning on that machine's status row (and in `--json`). Do not mail, do not mutate Postfix, and do not fail the status command solely for a missing relay.

\## Why this is out of scope

The approved tale `plan:202611/finish_mac_cron_mail_relay.md` only restores the Mac's relay through athena, pins `HostName`, and documents the FDA reapply steps. Teaching `cronctl status` to notice a missing relay is a new cronctl feature in chezmoi `home/bin/executable_cronctl`, not part of that tale.

---

\## Feature proposal

cronctl status should warn when an enrolled machine's Postfix has no relayhost (postconf -n), because macOS upgrades can wipe /etc/postfix/main.cf and the resulting Gmail 550 5.7.26 bounces only reach the machine's local mailbox.


The finish_mac_cron_mail_relay tale only restores the Mac relay, pins HostName, and documents FDA reapply steps. A cronctl status warning is a new tool feature in chezmoi home/bin/executable_cronctl.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-jq: cronctl status should warn when an enrolled machine has no Postfix relayhost [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1au.w0--3][1] | Confirm the new relayhost warning bead after create and related links | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1au.w0.md

<!-- sase:referenced-by:end -->
