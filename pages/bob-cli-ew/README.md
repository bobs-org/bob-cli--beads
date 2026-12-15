# Bead: bob-cli-ew — chezmoi gcal config comment pins writer to kellys-macbook-pro, which no host label matches; the Mac's label also drifts

[Bead Pages](../README.md) / bob-cli-ew

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.16l](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.16l/README.md) · **Size:** small
**Created:** 2026-10-31 10:57:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-if][1] | The Mac's drifting hostname (Kellys-MBP vs enrolled Kellys-MacBook-Pro) makes the crontab hook render empty, so the local apply in step 1 silently skips the Mac until bob-cli-ew is fixed or both names are enrolled |
| related | [bead:bob-cli-jq][2] | bob-cli-ew tracks Mac hostname drift that also breaks cronctl identity; HostName pin is part of the mail-relay repair |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-if/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jq/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `chezmoi home/dot_config/bob/config.yml (commented gcal: block, writer key)`

The chezmoi-managed `~/.config/bob/config.yml` (source `home/dot_config/bob/config.yml`, added in chezmoi 13744456) ships a commented `gcal:` block with `writer: kellys-macbook-pro`. That is the Mac's Tailscale name, not a label bob computes. bob takes the host label from `$HOSTNAME`, else `hostname`, slugged (`vault_sync::hostname_slug`, src/native/vault_sync.rs:2051).

On the Mac (2026-10-31): `hostname` → `Kellys-MacBook-Pro.local`, so `bob gcal doctor` reports `writer kellys-macbook-pro-local`. Uncommenting the block as written makes `bob gcal sync` exit 2 on every host (`this host is kellys-macbook-pro-local; gcal.writer is kellys-macbook-pro`, src/native/gcal/sync.rs:106-114).

Second part: `scutil --get HostName` is `not set` on the Mac, so macOS derives the kernel hostname from the network. Vault-sync commit subjects alternate almost daily between `vault(kellys-mbp)` and `vault(kellys-macbook-pro-local)` (10-28 06:17→12:30 kellys-mbp, 10-28 13:37→10-29 20:29 -local, 10-29 20:41→10-30 14:30 kellys-mbp, 10-30 15:09→10-31 10:46 -local). Neither the vault-sync LaunchAgent nor the shell profiles set HOSTNAME. Any `gcal.writer` pin therefore fails on alternate days until the Mac's HostName is fixed (`sudo scutil --set HostName Kellys-MacBook-Pro.local`).

Fix: change the comment to `writer: kellys-macbook-pro-local` and add a note that the Mac's HostName must be set first (or that `bob gcal doctor` prints the label to use). Optionally document the HostName requirement in bob-cli docs/gcal.md § Where it runs. Full research: research:202610/mac_bob_gcal_sync_setup.md.


Following the config comment to make the Mac the single gcal writer (as decision bob-gcal-is-read-only-and-proposes-once requires) would block every sync. Even with the right label, the drifting macOS hostname would make Obsidian's sync on note creation fail with exit 2, visible only in the developer console, on about half the days.

## +1 Evidence

> **+1** by `research.3m.final` · 2026-11-07 16:06:49 EST
> **Observed since:** 2026-11-07 15:42:59 EST
>
> Independent repro 2026-11-07 during gmail sync research: ssh mac shows scutil --get HostName still 'not set', hostname=Kellys-MacBook-Pro.local; vault commits keep alternating (kellys-mbp on 11-02/11-04/11-06, kellys-macbook-pro-local on 11-06/11-07); ~/bob/.bob/gmail/ now has two host journals (kellys-macbook-pro-local.jsonl, kellys-mbp.jsonl). New impact: gmail.writer pins break the same way, blocking the planned 15-minute bob gmail sync cron job on the Mac; three gmail research reports proposed writer: kellys-macbook-pro, which matches neither slug. The chezmoi cron machines map (mac: [Kellys-MacBook-Pro]) may also miss the Mac on kellys-mbp days (unverified).
>
> **References:** file:explicit:943523b95fd36cb5fe2068e0

> **+1** by `bob-cli-ib.land` · 2026-11-07 17:11:57 EST
> **Observed since:** 2026-11-07 16:55:57 EST
>
> Independent repro 2026-11-07 ~17:15 EST while verifying cronctl (tale for epic bob-cli-ib): ssh mac shows hostname=Kellys-MBP, hostname -s=Kellys-MBP, chezmoi execute-template '{{ .chezmoi.hostname }}'=Kellys-MBP, scutil LocalHostName=Kellys-MacBook-Pro, HostName still not set. New impact: the cron: data enrolls the Mac only as mac: [Kellys-MacBook-Pro] (chezmoi truncates Kellys-MacBook-Pro.local at the dot, so it matches only on the -local days). On Kellys-MBP days, cronctl status --all reports mac identity_mismatch ('the host answering for mac (Kellys-MBP) is not enrolled in its own cron: data'), and the cron-machine partial resolves nothing, so the run_onchange crontab hook renders empty and a local chezmoi update -a leaves the Mac crontab unmanaged. That silently defeats bob-cli-if's local-apply step. Fixing the HostName (sudo scutil --set HostName Kellys-MacBook-Pro.local) or enrolling both names in cron.machines.mac (the partial already accepts a list) would converge it.

> **+1** by `bob-cli-nb.land` · 2026-11-18 18:57:07 EST
> **Observed since:** 2026-11-18 18:32:05 EST
>
> Independent impact 2026-11-18 from the bob-cli-nb (bob tick) landing: bob tick adds tick.writer, which falls back to gcal.writer and refuses with exit 2 on a host-label mismatch (so cron mails). chezmoi home/dot_config/bob/config.yml now ships the tick: block with writer commented out pending this fix. Live check today: ssh mac 'bob tick -d' labels the host kellys-macbook-pro-local. Once fixed, set tick.writer (and gcal.writer) to the stable label so the Mac is the pinned writer for both. Proposed by bob-cli-nb.5 note #2.

## References

- file:explicit:0d8c2ee471a26e5c35824492
- file:explicit:943523b95fd36cb5fe2068e0

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ew: chezmoi gcal config comment pins writer to kellys-macbook-pro, which no host label matches; the Mac's label also drifts [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nb.land][1] | Need status of host-label fix that gates tick.writer follow-up | 2 |
| read-by | [agent:bob-cli-x2.land][2] | Check the Mac host-label pinning task since agent signatures now use vault-sync's hostname slug | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3m.final][4] | Check whether the existing Mac hostname drift bead matches my gmail sync finding | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nb.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3m.final/README.md

<!-- sase:referenced-by:end -->
