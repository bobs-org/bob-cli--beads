# Bead: bob-cli-5f — Retry retryable ref-job clips with backoff before falling back

[Bead Pages](../README.md) / bob-cli-5f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** large
**Created:** 2026-10-07 12:15:45 EDT

## Description

\## Feature proposal

Retry retryable capture clips before falling back (ref jobs v2). Today the bob ref jobs worker (src/native/ref_jobs/worker.rs) makes one attempt per job. Any IngestError, including retryable kinds (network, timeout, dependency, browser, and http_status 408/429/5xx), immediately writes the ⚠️ inbox-task fallback. A v2 would requeue retryable failures with bounded backoff, for example 3 attempts over a few hours, before falling back. It needs a design for the attempts/next_attempt_at fields in the job schema (additive, schema_version 1), how `bob ref jobs` and the doctor row show waiting retries, what triggers a later run (a kick, the Mac cron, or the next capture), and whether a fallback should still happen eventually.


bob-cli-52 deliberately shipped one attempt in v1 (plan:202610/url_capture_ref_routing.md, design decision 12.7 and the Out of scope list). Its verify phase proposed this as a follow-up (bob-cli-52.9 note #4).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5f: Retry retryable ref-job clips with backoff before falling back [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][4] | Need compact status of the ten highest-impact candidates before ranking | 1 |
| read-by | [agent:research.0e.mus][5] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][6] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
