# Bead: bob-cli-li — Apply the committed plugins.sync allowlist on apollo and restore local plugin deployment

[Bead Pages](../README.md) / bob-cli-li

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-lh.land` · **Size:** small
**Created:** 2026-11-14 08:55:16 EST · **Closed:** 2026-11-17 11:08:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-lg][1] | Both unblock bank plugin rollout, but li is apollo configuration convergence and lg is Mac deployment after SSH recovery |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lg/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-lh.3, PROPOSED FOLLOW-UP note 2. On apollo 2026-11-14, bob plugins sync --dry-run from bob-plugins 6a1778b exits 2: ~/.config/bob/config.yml has no plugins.sync list. The source-of-truth chezmoi home/dot_config/bob/config.yml already has the complete explicit plugin list, including bob-ledger-tools, in c4e38c8a (2026-11-13). Root cause is unapplied host configuration, not missing code or an absent source list. The managed Bob config diff also contains unrelated changes (111 lines at observation), so review it and preserve intentional host edits before converging it. Open chezmoi through sase repo; use its managed apply workflow, never replace the whole home tree blindly. Then run bob plugins sync from the intended opened bob-plugins checkout and verify normal deployment, following protected-deploy rules without -F. No new plugin selection or allowlist implementation is needed. Distinct from bob-cli-lg, which is a Mac rollout blocked by SSH, and from protected-dirty-deploy bugs. All-status searches, recent-task sweep, and active-epic causal review found no duplicate.

---

\## Feature proposal

Converge the already-committed plugins.sync list onto apollo, then verify local bob plugins sync can deploy normally.

The allowlist requirement and chezmoi source change predate bob-cli-lh; local config rollout blocks all plugin work and does not require Bank Badge implementation changes.

## Notes

[2026-11-17T16:08:09Z · 1dh] Obsolete: apollo ~/.config/bob/config.yml:212-215 has the plugins.sync allowlist; `bob plugins list -n` on apollo shows 9 synced with today's deploy stamps. The 2 drift rows are dirty workspace builds, already tracked by bob-cli-e4. Verified over SSH during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-li: Apply the committed plugins.sync allowlist on apollo and restore local plugin deployment [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nh.7.1.4][1] | Check whether plugins.sync allowlist task covers the bob-copy-chips rename | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nh.7.1.4/README.md

<!-- sase:referenced-by:end -->
