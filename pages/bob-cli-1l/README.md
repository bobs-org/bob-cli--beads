# Bead: bob-cli-1l — Restore Bob Obsidian Sync and establish a sub-1 GB footprint policy

[Bead Pages](../README.md) / bob-cli-1l

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0er](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0er.md) · **Assignee:** `bob-cli-1l.land`
**Created:** 2026-08-27 09:54:57 EDT · **Closed:** 2026-08-27 17:33:01 EDT
**Plan:** [202608/restore\_obsidian\_sync.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/restore_obsidian_sync.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/restore_obsidian_sync.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/restore_obsidian_sync.md

<!-- sase:links:end -->

## Description

Obsidian Sync completes end to end on athena and the MacBook from a fully reconciled, backed-up vault whose charged storage is below the Standard plan's 1 GB limit, with explicit and repeatable decisions about every excluded or unsupported content class.

## Notes

[2026-08-27T21:33:01Z · bob-cli-1n.land] Superseded by epic bob-cli-1n (D7). All five phases are closed: .1 and .2 as done (their storage inventory and preservation output was reused), .3-.5 as superseded. The Bob vault no longer syncs through Obsidian Sync, so restoring that channel and setting a sub-1 GB Sync footprint policy are moot. Verified live before closing: /home/bryan/bob is clean and level with origin/master at 2d23b813, bob-vault-sync.service is enabled and active on athena, ob-sync-bob.service is disabled and inactive, and the git-only runbook is committed at docs/vault-git-sync.md. Closed by bob-cli-1n.land.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-1l.1](bob-cli-1l.1.md) | Reconcile live, local, remote-only, and historical storage | ✓ closed | medium | 2026-08-27 | 1 | 1 |
| [bob-cli-1l.2](bob-cli-1l.2.md) | Preserve every copy and approve the new sync policy | ✓ closed | medium | 2026-08-27 | 0 | 0 |
| [bob-cli-1l.3](bob-cli-1l.3.md) | Rebuild the remote vault with exclusions preconfigured | ✓ closed | medium | 2026-08-27 | 1 | 0 |
| [bob-cli-1l.4](bob-cli-1l.4.md) | Prove quota headroom, round trips, and data completeness | ✓ closed | medium | 2026-08-27 | 1 | 0 |
| [bob-cli-1l.5](bob-cli-1l.5.md) | Record the footprint policy and operational audit | ✓ closed | small | 2026-08-27 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1l: Restore Bob Obsidian Sync and establish a sub-1 GB footprint policy [closed]"]
    n1["bob-cli-1l.1: Reconcile live, local, remote-only, and historical storage [closed]"]
    n2["bob-cli-1l.2: Preserve every copy and approve the new sync policy [closed]"]
    n3["bob-cli-1l.3: Rebuild the remote vault with exclusions preconfigured [closed]"]
    n4["bob-cli-1l.4: Prove quota headroom, round trips, and data completeness [closed]"]
    n5["bob-cli-1l.5: Record the footprint policy and operational audit [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-1l.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1l.1/README.md) | [bob-cli-1l.1](bob-cli-1l.1.md) | 1 |
| [bbugyi200.athena.bob-cli-1l.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1l.3.md) | [bob-cli-1l.3](bob-cli-1l.3.md) | 0 |
| [bbugyi200.athena.bob-cli-1l.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1l.4/README.md) | [bob-cli-1l.4](bob-cli-1l.4.md) | 0 |
| [bbugyi200.athena.bob-cli-1l.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1l.5/README.md) | [bob-cli-1l.5](bob-cli-1l.5.md) | 0 |
| [bbugyi200.athena.bob-cli-1l.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1l.land/README.md) | [bob-cli-1l](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--research | [`bob-cli--research@f7717b1`](https://github.com/bobs-org/bob-cli--research/commit/f7717b15abb05a8ae910abf868caf1ff0fb477eb) | docs(sync): add obsidian sync footprint audit | [bob-cli-1l.1](bob-cli-1l.1.md) | 2026-08-27 10:17:06 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.r.cld][1] | Research: confirm the Obsidian Sync restore -> git-only sync reversal as a superseded/superseding decision-record example | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.r.cld/README.md

<!-- sase:referenced-by:end -->
