# Bead: bob-cli-5h — JSON output for bob ref create reporting the typed ingest outcome

[Bead Pages](../README.md) / bob-cli-5h

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** large
**Created:** 2026-10-07 12:15:53 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4a][1] | bob-cli-4a decides the JSON-output flag spelling |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4a/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Give `bob ref create` a machine-readable JSON output that reports the typed ingest outcome (created with pdf, ref_type, title, and route; already in library; already queued; or a typed error kind with a retryable flag), so agents and Bob Mac Capture can call create directly. `-f` already means `--force` on create, so the option needs another spelling, chosen under the JSON-option convention that bob-cli-4a is settling. The human output and exit codes must stay byte-identical.


bob-cli-52 put `ref create` JSON output out of scope (plan:202610/url_capture_ref_routing.md, Out of scope). It needs a flag-naming decision that belongs to bob-cli-4a's JSON-option policy. Proposed by bob-cli-52.9 note #6.

## Notes

[2026-10-07T16:16:07Z · bob-cli-52.land] RELATED: bob-cli-4a (unify Bob JSON-output option conventions) decides the flag spelling this needs. Typed artifact links are currently rejected by artifact-link event-store corruption.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5h: JSON output for bob ref create reporting the typed ingest outcome [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
