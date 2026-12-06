# Bead: bob-cli-us — Ship bob-cli's next release: green master, a race-proof train, and the report

[Bead Pages](../README.md) / bob-cli-us

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.land`
**Created:** 2026-12-06 06:49:49 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ship_bob_cli_release_train.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md

<!-- sase:links:end -->

## Description

bob-cli's next version (release-plz expects 0.7.0) ships through release.yml from a green exact SHA, with tag, GitHub Release, and binaries verified. The train no longer drops a green release when master moves during CI. A research report in the research sidecar explains, with data-driven figures, why the train stalled and what fixed it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-us.1](bob-cli-us.1.md) | Make an exact master SHA pass the train's full gate | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-us.2](bob-cli-us.2.md) | Stop a moving master from dropping a green release | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-us.3](bob-cli-us.3.md) | Dispatch, shepherd, and verify the release | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-us.4](bob-cli-us.4.md) | Research report with figures | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-us: Ship bob-cli's next release: green master, a race-proof train, and the report [in_progress]"]
    n1["bob-cli-us.1: Make an exact master SHA pass the train's full gate [closed]"]
    n2["bob-cli-us.2: Stop a moving master from dropping a green release [closed]"]
    n3["bob-cli-us.3: Dispatch, shepherd, and verify the release [closed]"]
    n4["bob-cli-us.4: Research report with figures [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md) | [bob-cli-us.1](bob-cli-us.1.md) | 2 |
| [bbugyi200.athena.bob-cli-us.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md) | [bob-cli-us.2](bob-cli-us.2.md) | 1 |
| [bbugyi200.athena.bob-cli-us.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.3.md) | [bob-cli-us.3](bob-cli-us.3.md) | 0 |
| [bbugyi200.athena.bob-cli-us.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md) | [bob-cli-us.4](bob-cli-us.4.md) | 1 |
| [bbugyi200.athena.bob-cli-us.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md) | [bob-cli-us](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`14d02c1`](https://github.com/bobs-org/bob-cli/commit/14d02c199cd1609e7a83c442c70f70a1ebef71b9) | feat(release): merge the version bump back into a moved master | [bob-cli-us.2](bob-cli-us.2.md) | 2026-12-06 07:20:34 EST |
| bob-cli | [`ba96181`](https://github.com/bobs-org/bob-cli/commit/ba9618177464faab3f1026a2136bd3fb590d5e5b) | test(ob): drive lock-wait diagnostics with a fake clock | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 09:39:27 EST |
| bob-cli | [`f0e1dbc`](https://github.com/bobs-org/bob-cli/commit/f0e1dbca6fb79998ce99b8050123520d8cf5b9e2) | fix(vault-sync): never enable Git fsmonitor | [bob-cli-us.1](bob-cli-us.1.md) | 2026-12-06 10:17:27 EST |
| bob-cli--research | [`bob-cli--research@8e96132`](https://github.com/bobs-org/bob-cli--research/commit/8e96132d2f31a8d4f78f4751b92f9a81ca35081b) | docs(research): add bob-cli release train recovery report | [bob-cli-us.4](bob-cli-us.4.md) | 2026-12-06 13:28:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.1--2][1] | Need parent epic scope and decision context before continuing phase work | 1 |
| read-by | [agent:bob-cli-us.2][2] | need epic scope for phase us.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md

<!-- sase:referenced-by:end -->
