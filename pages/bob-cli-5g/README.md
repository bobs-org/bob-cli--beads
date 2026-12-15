# Bead: bob-cli-5g — Run bob ref jobs run -q from the Mac 15-minute schedule

[Bead Pages](../README.md) / bob-cli-5g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** small
**Created:** 2026-10-07 12:15:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-30][1] | the Mac crontab bob-cli-30 tracks gains this ref-jobs line |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-30/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Run `bob ref jobs run -q` from the Mac's 15-minute schedule, next to the existing `bob ref scan` job (the chezmoi-managed Mac crontab). That drains ref jobs a capture kick left behind: the worker failed to spawn, the Mac rebooted or slept mid-clip, or a stale running/ job needs recovery. The worker is single-flight (non-blocking worker.lock) and exits 0 when another worker runs, so a cron run is safe. Ordering it before `bob ref scan` lets newly clipped PDFs become ref notes in the same cycle. Update docs/ref-jobs.md, which today says only kicks start the worker.


bob-cli-52 relies on a detached kick after each capture and kept scheduler changes out of scope; its verify phase proposed this as a follow-up (bob-cli-52.9 note #5). The Mac crontab lives in the chezmoi repo, not bob-cli.

## Notes

[2026-10-07T16:16:03Z · bob-cli-52.land] RELATED: bob-cli-30 (Mac crontab drifts from docs/vault-git-sync.md and cannot be installed over ssh) — the same crontab gains this line. Typed artifact links are currently rejected by artifact-link event-store corruption.

[2026-11-07T21:45:20Z · bob-cli-ib.land] INTEGRATION (bob-cli-ib land agent): the Mac's 15-minute schedule now lives in the chezmoi repo's cron: data (home/.chezmoidata.yaml) and is installed by cronctl sync, so never hand-edit the crontab. Implement this as a new cron.jobs entry through the /crontab skill flow (sase repo open chezmoi -> edit cron: data -> cronctl check/diff --source -> staged cronctl apply monitor). For example: name: bob-ref-jobs, machines: [mac], command: bob ref jobs run -q. Schedule it a minute or more before bob-highlights-sync (0,15,30,45) so newly clipped PDFs become ref notes in the same cycle, e.g. 58,13,28,43 * * * *. Keep clear of bob-projects-sync (:05) and bob-task-reconcile (:10). Then update bob-cli docs/vault-git-sync.md 'Mac scheduled maintenance' (its YAML job list) and docs/ref-jobs.md. Wait until the Mac has converged (bob-cli-if): the Mac crontab still runs its legacy lines because SSH installs hit macOS TCC.

[2026-11-17T16:13:05Z · 1dh] 2026-11-17 triage: precondition bob-cli-if is closed and the chezmoi cron data still has no bob ref jobs run -q entry; small and ready.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5g: Run bob ref jobs run -q from the Mac 15-minute schedule [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:bob-cli-ib.land][2] | Check whether Mac ref-jobs schedule task should now target the chezmoi cron: data from epic bob-cli-ib | 1 |
| read-by | [agent:research.0e.cdx][3] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][4] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][5] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cdx][6] | Evaluate data loss, reliability, and workflow impact across competing task candidates | 1 |
| read-by | [agent:research.3b.cld][7] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ib.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cdx/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
