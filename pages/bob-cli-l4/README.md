# Bead: bob-cli-l4 — v2 ack display surfaces: Ledger Tools unacked pill, MEET link-time dot, and a Mac Capture Ack action

[Bead Pages](../README.md) / bob-cli-l4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1c2.md) · **Size:** large
**Created:** 2026-11-12 16:34:04 EST

## Description

\## Feature proposal

Once bob gcal ack ships: render an amber unacked pill in bob-plugins Ledger Tools and a MEET link-time dot from the additive ack object ({state, scope, via, at, ack_stale}) that bob gcal list/sync -f json rows carry, and add an Ack action to Bob Mac Capture's Command-E picker driven entirely by bob gcal ack -i <id> -f json (thin client: the app renders what bob returns and never re-derives queue membership). Consolidated design: research:202611/gcal_external_event_ack/gcal_external_event_ack.md (Other surfaces + Implementation plan phase 6).

The ack epic is bob-cli-only by design: the research recommends shipping display surfaces as separate cross-repo work after the CLI is real, since bob-plugins and bob-mac-capture consume the released JSON contract additively (decodeIfPresent on an installed bob) and the Mac work is gated by macOS CI. Bundling them would couple three repos' releases to one epic.

## Notes

[2026-11-17T16:11:50Z · 1dh] 2026-11-17 triage: unblocked; the ack CLI shipped in 1863b39b, but there is no ack UI in bob-plugins or bob-mac-capture yet.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l4: v2 ack display surfaces: Ledger Tools unacked pill, MEET link-time dot, and a Mac Capture Ack action [ready]"]
```
