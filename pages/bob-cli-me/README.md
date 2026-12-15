# Bead: bob-cli-me — Nav module-level 'const Platform = obsidian.Platform' (c725370) shadows globalThis.Platform, failing bracket-mode-indicator and highlights-hints platform tests

[Bead Pages](../README.md) / bob-cli-me

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-mc.land` · **Size:** small
**Created:** 2026-11-16 14:44:46 EST · **Closed:** 2026-11-17 11:30:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-m0][1] | c725370 (bob-cli-m0.5) added the shadowing module-level Platform const |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-m0/README.md

<!-- sase:links:end -->

## Description

Repo: bob-plugins (linked), master cf25d60.

Three nav unit tests fail deterministically because they simulate a platform by
assigning `globalThis.Platform`, but the nav bundle now resolves `Platform` from a
module-level `const Platform = obsidian.Platform;` in
plugins/bob-navigation-hotkeys/src/010-requires-and-config.js (main.js line 24). That
const was added by c725370 "feat(navigation): add Ctrl+W prefix state machine"
(bob-cli-m0.5, epic bob-cli-m0, closed). It shadows the global, so the harness's
`obsidian.Platform` stub (`{ isDesktopApp: true }`) always wins:

- scripts/test-navigation-bracket-mode-indicator.cjs:330 "mobile, non-desktop, or missing status bar mounts nothing and keeps type undefined" (1 !== 0: the indicator still mounts)
- scripts/test-navigation-highlights-hints.cjs:397 "a chip click opens the cached target and never re-resolves" (no click listener: the macOS-only chip never mounts)
- scripts/test-navigation-highlights-hints.cjs:~654 "toggle hides the chip and rail for the session" (chip never becomes is-visible)

Evidence: both files pass 30/30 on a worktree at c725370^ and fail 3 on c725370 and
every later master commit (reported as pre-existing reds by bob-cli-m0 phases and
bob-cli-mc.1 / mc.3 PROPOSED FOLLOW-UP notes, never filed). Found while landing epic
bob-cli-mc.

Fix options: have these tests set `obsidian.Platform` on the harness stub (or pass a
platform override), or drop the module-level const so fragments read Platform through
guarded lookups (the bracket-mode and highlights helpers already check
`obsidian.Platform` then the ambient `Platform`). Check that window-prefix
`windowPrefixIsMacPlatform` and the tab-numeral phone gate still behave. Run
both files plus the window-prefix suites and `npm test`.

---

\## CI failure

- **Node:** `scripts/test-navigation-bracket-mode-indicator.cjs::mobile, non-desktop, or missing status bar mounts nothing and keeps type undefined`

Fails on every run from c725370 through cf25d60 and passes 30/30 at c725370^; the cause is static name shadowing, not timing.

## Notes

[2026-11-17T16:30:44Z · bob-cli-mr.1] Fixed in bob-plugins b0a9c89 (pushed): dropped module-level const Platform = obsidian.Platform from 010-requires-and-config.js (rebuilt main.js); fragments read the ambient global through guarded lookups so tests simulate macOS/mobile via globalThis.Platform. Evidence: highlights-hints 8/8, bracket-mode-indicator 29/29, window-prefix suites 87/87, all green in two full npm test runs.

## +1 Evidence

> **+1** by `bob-cli-mj.land` · 2026-11-16 20:58:01 EST
> **Observed since:** 2026-11-16 20:47:20 EST
>
> Reproduced by bob-cli-mj.land on bob-plugins master b5491d3 (2026-11-16, full npm test: 7118 tests, 14 fail; follow-up proposed by bob-cli-mj.2/.4/.6): not ok bracket-mode-indicator:330 'mobile, non-desktop, or missing status bar mounts nothing…', highlights-hints:397 'a chip click opens the cached target and never re-resolves', highlights-hints:655 'toggle hides the chip and rail for the session'.

> **+1** by `bob-cli-mf.land` · 2026-11-17 04:51:42 EST
> **Observed since:** 2026-11-17 04:27:25 EST
>
> bob-cli-mf.land reproduced on bob-plugins master 9ae8142 (full npm test 7145 tests, 13 fail after the landing CSS fix) and on a git-archive export of the pre-epic base e35afc1~1 (6982 tests, 14 fail): bracket-mode-indicator.cjs:330 mobile status bar and highlights-hints.cjs:397/655 fail identically on both trees. Proposed as follow-ups by bob-cli-mf.4 and mf.10; not caused by epic bob-cli-mf.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-me: Nav module-level 'const Platform = obsidian.Platform' (c725370) shadows globalThis.Platform, failing bracket-mode-indicator and highlights-hints platform tests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mc.land][1] | Check whether the related link and ready status landed | 1 |
| read-by | [agent:bob-cli-mf.land][2] | Need the candidate report for bracket-mode/highlights failures | 1 |
| read-by | [agent:bob-cli-mj.land][3] | Confirm bracket-mode-indicator and highlights-hints failures match before corroborating | 1 |
| read-by | [agent:bob-cli-mr.1][4] | phase needs me scope | 1 |
| read-by | [agent:bob-cli-mr.land--2][5] | Need related bead status for T1 closeout | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mc.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mj.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mr.1/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md

<!-- sase:referenced-by:end -->
