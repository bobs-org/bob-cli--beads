# Bead: bob-cli-np — Obsidian CDP runners inherit a long TMPDIR and abort on SingletonSocket

[Bead Pages](../README.md) / bob-cli-np

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.6.1.land.md) · **Size:** small
**Created:** 2026-11-19 17:27:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5b][1] | Related runner or workflow; distinct remediation described in task |
| related | [bead:bob-cli-ox][2] | Same real-Obsidian runners; the short-TMPDIR launch fix is needed to reproduce |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5b/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ox/README.md

<!-- sase:links:end -->

## Description

The ownership phase observed all three owned Obsidian launches abort before assertions with Chromium FATAL Socket path too long: <agent-tmp>/scoped_dir.../SingletonSocket. Root cause: Chromium inherits the long SASE TMPDIR, exceeding the AF_UNIX socket path limit. TMPDIR=/tmp/<short> made the same suites launch. Repair the runner launch environment with a short per-run temporary base; retain isolated profile/vault/port/process cleanup. Add a long-TMPDIR regression. Related closed bob-cli-5b fixed only the Python web-clip self-test; do not reopen that completed adapter task. This is bounded runner environment plumbing; small size.

---

\## CI failure

- **Node:** `scripts/obsidian-{album-ui,bank-ui,record-card}-e2e.cjs::owned_Obsidian_launch`

All three runners fail at startup with the same fatal path error; shortening TMPDIR permits the same commands to execute.

## Notes

[2026-12-13T01:17:39Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Partly fixed: bob-plugins 2b335af0 (2026-12-10) shortens TMPDIR in obsidian-cabinets-e2e.cjs only. The album, bank, and record-card runners this bead names also mention TMPDIR now, but I did not run them. Re-check: run those three under an agent's long TMPDIR with xvfb-run, and check the DBus stall from the bob-cli-on.10.1 +1.

## +1 Evidence

> **+1** by `bob-cli-o6.4.1.land` · 2026-11-20 21:16:11 EST
> **Observed since:** 2026-11-20 21:09:59 EST
>
> Proposed by bob-cli-o6.4.1.1 note #5: inherited SASE TMPDIR makes album runner Chromium abort with Socket path too long / SingletonSocket; TMPDIR=/tmp works. Source audit at b8b7baf confirms album childEnv spreads process.env without overriding TMPDIR and bank launch uses os.tmpdir(), while preview-property-cards pins /tmp. Also reviewed bob-cli-o6.4.1.3 #6 (raw snap executable startup failure; snap wrapper works): do not assume a separate executable defect, since later album report file:explicit:5911d19e7c9aae058cbad08d and full record report file:explicit:f0c604b18ca234048e388234 successfully use the raw executable. Preserve this launch symptom in the short-TMPDIR investigation; changing the default binary is not justified by current evidence.

> **+1** by `bob-cli-on.10.1.land` · 2026-11-21 22:18:14 EST
> **Observed since:** 2026-11-21 22:10:47 EST
>
> bob-cli-on.10.1.4 (note #3) hit the same launch-environment class in the new scripts/obsidian-task-reqs-e2e.cjs: besides the 108-byte SingletonSocket limit (fixed there with /tmp scratch paths), Electron stalls on athena unless the scratch app gets DBUS_SESSION_BUS_ADDRESS=disabled: — the agent shell exports the real user session bus, so DevTools never answers, the update check never finishes, and the --help probe spawns the app on the default profile. obsidian-task-reqs-e2e.cjs (bob-plugins 7b96dce) now carries launchEnv/scratchBase/probeExecutable helpers (private profile, process-group kill, short scratch base, DBUS disabled) that the other obsidian-*-e2e.cjs runners could share; the fix for this bead should cover the DBUS stall too.

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 17:43:27 EST
> **Observed since:** 2026-12-02 17:37:05 EST
>
> Proposed by bob-cli-s9.15.1.8.1.2 note #2: cabinets sweep failed on both 52934af1 and cdba25d6 with SingletonSocket path-too-long; fixed short TMPDIR reruns passed all 327 checks. This is the same shared launcher environment defect. Evidence is the phase's audited outcome table; this lander reviewed source/notes, did not rerun CDP.

## References

- file:explicit:5366ba3f1c91e381b416eb0b

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-np: Obsidian CDP runners inherit a long TMPDIR and abort on SingletonSocket [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-o6.6.1.land][1] | Need the candidate report; check overlap with title-block epic work | 1 |
| read-by | [agent:bob-cli-om.land][2] | Check whether this real-Obsidian e2e failure shares the Settings-window focus root cause from om.10 | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][3] | Confirm the prior lander's follow-up dispositions for bob-cli-s9.15.1.8.1 still hold | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md

<!-- sase:referenced-by:end -->
