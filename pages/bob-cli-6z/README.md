# Bead: bob-cli-6z — PRE-tier review notice when bob task reconcile has not run since midnight

[Bead Pages](../README.md) / bob-cli-6z

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6u.land` · **Size:** large
**Created:** 2026-10-12 18:02:32 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jj][1] | both concern unattended bob task reconcile: 6z warns when it has not run, this bead asks whether its existing failure exits should mail |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jj/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Record reconcile's last successful run time (it records none today), and surface a PRE-tier notice in the morning ]s review walk when reconcile has not run since local midnight. Without that run, [unblocked::] fields, #prj_is_blocked tags and Blocked statuses may be stale.

Out of scope for epic bob-cli-6u (plan:202610/prj_line_project_blocking.md lists it under Deliberately not doing / publish follow-ups); proposed by bob-cli-6u.17. Needs a new persisted state file and a ledger/nav surface.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6z: PRE-tier review notice when bob task reconcile has not run since midnight [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ar--code][1] | Need related bead scope before linking the reconcile-noise follow-up | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][3] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ar.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
