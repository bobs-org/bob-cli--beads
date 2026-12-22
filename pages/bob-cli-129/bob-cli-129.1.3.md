# Bead: bob-cli-129.1.3 — Show the excess beside t in the Mac idle agenda

[Bead Pages](../README.md) / [bob-cli-129.1](bob-cli-129.1.md) / bob-cli-129.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.3` · **Size:** medium
**Created:** 2026-12-21 21:58:32 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

## Description

capture: Render Bob's saved Today mark in selector order in bob-mac-capture. Prove badge and mark change together, preserve other refreshes, update docs and pass macOS checks.

## Notes

[2026-12-22T04:52:57Z · bob-cli-129.1.3] PROPOSED FOLLOW-UP: bob-mac-capture CI test step is close to its 1200 s watchdog — green runs 50960960780 and 50968898270 spent 1084 s and 1164 s in xctest, so ordinary runner variance can turn master red; raise the watchdog or split the suite.

[2026-12-22T04:53:12Z · bob-cli-129.1.3] PROPOSED FOLLOW-UP: likely flaky bob-mac-capture test SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix — it threw timedOut("sase menu") on master cc531abc (run 50970567794, 1 of 6886) before any bob-cli-129.1.3 change landed; not yet reproduced as a pass on the same tree.

[2026-12-22T06:51:56Z · bob-cli-129.1.3--3] PROPOSED FOLLOW-UP: Scripts/macos-ci-check (byte-identical copies in bob-cli and bob-mac-capture) reports an exhausted GitHub REST quota as "gh is not authenticated" and exits 2 at once. AUTH_MARKERS matches any "http 403", so "API rate limit exceeded" is never retried, and the same error blocks cancelling the run. Seen 2026-12-22 06:48 UTC on run 50989214950, whose macOS job was still running. Suggested fix: classify "rate limit exceeded" before auth and wait for the reset within the deadline; a poll slower than 10 s would also use less of the shared 5000/hour.

## Dependencies

- **Depends on:** [bob-cli-129.1.1](bob-cli-129.1.1.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-129.1.4](bob-cli-129.1.4.md) ◐ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-12d.1.4](../bob-cli-12d/bob-cli-12d.1.4.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.3.md) | [bob-cli-129.1.3](bob-cli-129.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@64eb0e1`](https://github.com/bobs-org/bob-mac-capture/commit/64eb0e172eb612e2c911260389f69e19adda5ac0) | feat(capture): show the Today link excess beside t in the idle agenda | [bob-cli-129.1.3](bob-cli-129.1.3.md) | 2026-12-22 04:46:12 EST |
