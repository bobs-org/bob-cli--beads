# Bead: bob-cli-98 — Complete optional authenticated Plex sandbox checks when local API access is available

[Bead Pages](../README.md) / bob-cli-98

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-8v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md) · **Size:** large
**Created:** 2026-10-18 10:23:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-8t][1] | Optional authenticated follow-up retains N/A coverage after the approved sandbox acceptance |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8t/README.md

<!-- sase:links:end -->

## Description

Evidence: bob-cli-8v.2 notes #1-#4; final probe sudo-8c36b7d1-7f7b-4c80-a0a2-fc9f427eba39 and client answer gate 3d9d9a55-415a-44b3-9085-9c4d5bdf75a5. The user answered Played successfully to forced lower-quality tailnet playback, so that fallback itself is complete; do not reopen it merely for absent client details. No claim that this proved NVENC or codec download. Tailnet commit d95f153 preserves the probe and accurate N/A table. Do not enable DLNA, change hardware preferences, provision tokens, start Plex, or override as_found without appropriate authorization. Size large because acceptable authentication provisioning/access and timing for another live validation need planning. This optional validation scope is distinct from landing the accepted sandbox in bob-cli-8t.

---

\## Feature proposal

When authorized authenticated local Plex API access is available, run the existing sandbox validation procedure to exercise library refresh/scan, server-side forced lower-quality transcode with explicit NVENC attribution when supported, codec download and updater status. Record client, selected resolution and hardware evidence; restore the captured run state. Reuse the committed tailnet probes and validation report.

The approved bob-cli-8v plan explicitly accepts checks documented as N/A with reasons. The missing .LocalAdminToken and disabled DLNA predate this sandbox work. Completed gates prove namespace isolation, unchanged library counts and successful client playback; absent credentials do not demonstrate a sandbox defect. New credential provisioning or preference changes require a separate decision.

## References

- file:explicit:e3e34178de2975395e88b160

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-98: Complete optional authenticated Plex sandbox checks when local API access is available [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-8v.land--1][1] | Closeout recheck of status and notes | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-8v.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
