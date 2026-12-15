# Bead: bob-cli-cu — bob plugins sync silently overwrites another agent's not-yet-committed plugin deploy

[Bead Pages](../README.md) / bob-cli-cu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md) · **Size:** large
**Created:** 2026-10-26 15:42:36 EDT · **Closed:** 2026-10-27 02:57:11 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a6][1] | a6 adds rollout verification to the same deploy flow |
| related | [bead:bob-cli-ch][2] | ch adds vault-ignore checks to the same plugins sync/list surface; a deploy stamp must stay git-ignored |
| related | [bead:bob-cli-e4][3] | cu added the sync protection that refuses to overwrite another checkout's dirty deploy; that protection is why these two plugins stay stale |
| related | [bead:bob-cli-fy][4] | Introduced the protection whose provenance check this task must refine without weakening |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a6/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ch/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e4/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-fy/README.md

<!-- sase:links:end -->

## Description

\## Bug

`bob plugins sync` silently overwrites a vault plugin build that another agent deployed
but has not yet committed, so a landed fix can vanish from the vault with no drift
warning until the next lander happens to re-sync.

Reproduced twice in consecutive backlog batches:

- Batch 13 (bob-cli-cb): concurrent agent 14l deployed a pre-rebase bob-ledger-tools
  1.74.0 build at 12:23 that lacked bob-cli-cb's popout mark gates. The batch-13 lander
  found and redeployed it.
- Batch 14 (bob-cli-cf): phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.1 deployed
  bob-ledger-tools with the Pomodoro-ledger freshness guard at ~14:08 from an uncommitted
  tree (its commit 0bf8920 landed only at 14:42, after its turn). The Day-strip agent
  then rebased onto origin/master (which lacked the guard), built cc5d045, and synced
  bob-ledger-tools at ~14:33, erasing the guard from the vault. The batch-14 lander's
  `bob plugins sync --no-pull --dry-run` from master 35bda67 showed
  `bob-ledger-tools would copy main.js +63 -0`: exactly the missing
  `freshnessIsPomodoroLedgerLine` guard. `bob plugins list` reported drift only because
  master had moved on.

Root cause: deploys come from local, often uncommitted builds, and SASE agents commit
only after their turn. "Rebase onto origin/master before sync" (the batch-14 deploy rule)
cannot help, because the victim's change is not on origin yet. Nothing records what
the vault copy was built from, so a sync cannot tell "older than mine" from "newer
than master".

Fix direction (design needed): have `bob plugins sync` record a deploy stamp beside
each deployed plugin, for example `.bob-deploy.json` with the source repo, HEAD SHA, a
dirty-tree flag, a content digest, host, and time (keep it out of vault Git per
bob-cli-ch). Then refuse, or require `--force` for, an overwrite when the current
stamp came from a dirty or unpushed tree whose SHA is not an ancestor of the
deploying tree, and print who deployed it. `bob plugins list` should report "deployed
from uncommitted build" so landers can see it. Update docs/plugins sync docs and the
bob-plugins deployment page.

Found by the batch-14 lander (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land).

---

\## Bug

- **Location:** `src/native/plugins sync (bob plugins sync/list) and the bob-plugins deploy flow`

Agent A builds a plugin from an uncommitted tree and runs bob plugins sync -p P; before A's commit lands, agent B rebases onto origin/master, builds P, and syncs it; A's change is gone from ~/bob/.obsidian/plugins/P/main.js and nothing warns.

Landed fixes silently disappear from the live vault (batch 14 lost the Pomodoro-ledger freshness guard; batch 13 lost the popout mark gates) until someone re-syncs from master.

## Notes

[2026-10-27T06:57:11Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land] Fixed by batch-15 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.3, bob-cli 115a3610 (feat(plugins)!), with docs in bob-plugins 0b02193. Decision deploy_guard=refuse honored: deploy.rs evaluate_guard refuses to overwrite a dirty deploy from another checkout or host, a clean revision that is not an ancestor of the incoming HEAD, or unknown or pending provenance unless -F/--force is given. Every real sync writes .bob-deploy.json (source root, HEAD, dirty state, host, UTC time, asset SHA-256s). In Git vaults the stamp must be ignored and untracked, and --force does not bypass that. bob plugins list reports 'deployed from uncommitted build'. LANDER FIX: deployed_at labelled Bob's day-zone wall clock with a Z suffix (02:42Z written at 06:42 UTC); 2f004d77 converts it to real UTC and adds a regression test. Just check passed (6171). LANDER RE-SYNC: bob-plugins master 0b02193 (npm run build:check current), stamp-aware workspace bob, --repo <linked checkout> --no-pull. Dry run: 0 to copy, 22 unchanged. Real sync wrote stamps for all 8 plugins, then a forced re-stamp with the fixed binary (0 copied) recorded clean 0b02193 at 2026-10-27T06:55:06Z. The vault .gitignore ignores every stamp, the vault git tree stays clean, and bob plugins list reports 8 synced, 0 drift.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cu: bob plugins sync silently overwrites another agent's not-yet-committed plugin deploy [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land][1] | Confirm target task closed | 1 |
| read-by | [agent:research.53.gem][2] | Understand original deploy-protection guard design | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.53.gem/README.md

<!-- sase:referenced-by:end -->
