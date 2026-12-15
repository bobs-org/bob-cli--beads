# Bead: bob-cli-mv — Deploy guard wedges the vault when a rebased landing leaves no byte-identical commit

[Bead Pages](../README.md) / bob-cli-mv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.eo.f0--code` · **Size:** large
**Created:** 2026-11-17 17:21:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/daily_headline.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-fy][2] | prior closed instance of the same dirty-deploy refusal; this task carries the ancestry-based landed check direction |
| related | [bead:bob-cli-or][3] | Adjacent deploy-guard refusal (dirty stamp after rebase, no byte-identical commit); same evaluate_guard function, distinct branch and remedy |
| related | [bead:bob-cli-pb][4] | Adjacent deploy-guard refusal (rebased dirty stamp with no byte-identical commit); distinct branch and remedy |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/daily_headline.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fy/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-or/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pb/README.md

<!-- sase:links:end -->

## Description

\## Bug - **Location:** src/native/plugins/deploy.rs evaluate_guard Problem: evaluate_guard in src/native/plugins/deploy.rs accepts another checkout's dirty deploy only through a byte-identical commit. A phase that rebases over parallel work never produces one, so the guard refuses and agents leave the vault stale. Observed 2026-11-17: bob-cli_15 dirty b0a9c89 deploy of bob-ledger-tools (v1.129.0) refused every later sync even after ms.3 landed as rebased 60b5602 (ancestor of master f80d0dd); ms.4, mu.1, mu.2 each recorded the refusal; vault stayed stale until this plan's authorized -F. Same wedge as bob-cli-lm note #2 (lj.4). Direction for planner: treat a stamped checkout that is now clean, whose HEAD is an ancestor of the incoming HEAD and has moved past source_head, as landed. Print the proving checkout, rely on sync backups, and keep refusing truly unlanded work. Size large: changes deploy-safety semantics and needs a design pass.

---

\## Bug

- **Location:** `src/native/plugins/deploy.rs evaluate_guard`

1. Dirty deploy from checkout A stamps source_head b0a9c89. 2. Land rebased commit 60b5602 on master. 3. From clean updated checkout run bob plugins sync --repo PWD --no-pull --dry-run -p bob-ledger-tools: refuses, no single commit holds the stamped bundle byte for byte.

Every remaining phase of both epics hits the refusal; agents leave the vault stale with landed work not live; only hand-proved -F clears it.

## Notes

[2026-12-13T01:17:44Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Probably fixed: dbdc7d24 (2026-11-27) runs the deploy inclusion proof in both stamp arms and added tests. Re-check: replay this bead's steps (dirty deploy, rebase and land, then sync from a clean checkout) and confirm sync accepts the landed build and still refuses unlanded work.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mv: Deploy guard wedges the vault when a rebased landing leaves no byte-identical commit [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-o6.6.1.land][1] | Need the candidate report | 2 |
| read-by | [agent:bob-cli-r8.land][2] | Need all deploy wedge evidence for next-plan design | 2 |
| read-by | [agent:eo.f0--code][3] | Need new task ID for report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-o6.6.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.eo.f0.md

<!-- sase:referenced-by:end -->
