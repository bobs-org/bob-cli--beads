# Bead: bob-cli-b5 — bob-cli CI lint fails: coordination acceptance self-test pre-sync commit has no git identity on the runner

[Bead Pages](../README.md) / bob-cli-b5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md) · **Size:** small
**Created:** 2026-10-23 17:10:04 EDT · **Closed:** 2026-10-24 06:41:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-at][1] | introduced by bob-cli-at.7 commit 134016ce; 7e3bdb2e fixed only the pandoc dependency |
| related | [bead:bob-cli-v][2] | remaining clippy warnings in the lint log are bob-cli-v, not this failure |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-at/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just check-scripts: scripts/dev/highlights_coordination_acceptance --self-test`

bob-cli master CI run 40022536991 (7e3bdb2e) fails the lint job at `just check-scripts`, the
same node that failed run 40018189915 (134016ce). CI has failed on two consecutive commits.
The self-test's scratch vault pre-sync runs `git commit`, and the GitHub runner has no git
identity:

\```
highlights-coordination-acceptance: FAIL: intake drain failed
... xlib/chat/seed.pdf (pre-sync failed: git commit failed: Author identity unknown
fatal: empty ident name (for <runner@...>) not allowed)
recipe `check-scripts` failed on line 44 with exit code 1
\```

Locally `just check` passes because athena has a global git identity. 7e3bdb2e (bob-cli-at
landing) fixed the earlier pandoc dependency of the same self-test, but not the identity.
Root cause: the script's own git calls pass identity with
`-c user.email=acceptance@example.com -c user.name="Acceptance Kit"` (lines ~133-153), but
`bob`'s internal vault-sync pre-sync commit inside the scratch vault reads only repo, global,
or system config. The CI runner has none, and its passwd entry has an empty GECOS name.
Athena's GECOS name supplies a fallback, so the failure does not reproduce there even with
`GIT_CONFIG_GLOBAL=/dev/null` (verified 2026-10-23: exit 0). Fix: after `git init`, persist
the scratch identity in the vault (`git -C "$vault" config user.name "Acceptance Kit"` and
`user.email`). Confirm on CI.

The other lint warnings in that job are bob-cli-v's preexisting clippy warnings, not the
failure. The ubuntu, macos, and package jobs passed. Introduced by epic bob-cli-at (closed)
phase .7 commit 134016ce; found by the bob-cli-an.6 lander.

## Notes

[2026-10-24T10:41:28Z · bob-cli-an.6.6.6.land] Lander verified 30f10f15 persists user.name and user.email in the scratch vault before any bob pre-sync commit. GitHub CI run 40084439229 on that landed SHA is fully green (lint, both OS tests, package); integrated 0afeb2f3 lint job 120848942441 in run 40085996699 also passed, including check-scripts. No post-start non-epic drift touches this script.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-b5: bob-cli CI lint fails: coordination acceptance self-test pre-sync commit has no git identity on the runner [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.land][1] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md

<!-- sase:referenced-by:end -->
