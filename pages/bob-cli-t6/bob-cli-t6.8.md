# Bead: bob-cli-t6.8 — Plan the Areas re-root for Bryan's approval

[Bead Pages](../README.md) / [bob-cli-t6](README.md) / bob-cli-t6.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j9.md) · **Assignee:** `bob-cli-t6.8` · **Size:** xlarge
**Created:** 2026-12-02 17:06:37 EST · **Closed:** 2026-12-03 07:10:02 EST
**Plan:** [202612/vault\_root\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/vault_root_card.md)

## Description

reroot: author and propose a plan that re-parents the six top-level areas to root.md and moves the Areas catalog onto the Root Card; implement only what Bryan approves.

## Notes

[2026-12-03T01:19:08Z · bob-cli-t6.8] While exploring, `bob capture complete --help` captured a stray task "complete --help" into mac_inbox.md (vault commit 09d66e070). Reverted byte-for-byte to the prior blob; vault-sync published the revert as 33b63e7ea. No other vault file was touched. Planner then authored and proposed the re-root epic plan (cli-sentinel, plugins-reroot, vault-reroot).

[2026-12-03T12:11:06Z · bob-cli-t6.8.1.land--1] Verified the approved Areas re-root through completed child epic bob-cli-t6.8.1: all three child implementation phases are closed; the six top-level areas now hang from root.md; host currency passed on athena, apollo, and Mac; vault migration and catalog sync are committed and verified; baseline parity and the live Areas catalog are clean. The final CLI fixture repair passes all 16 focused CLI tests and 18 Areas unit tests, and cargo test --workspace --no-fail-fast exits 0 with all Areas cases passing. The navigation reference is below its cap; plugin build check and bob plugins sync passed (no copies). Docs checks passed generation, lint, strict build, and URL checks; the one slash-picker test failure is recorded on bob-cli-tk. just check still reports the three unchanged clippy errors tracked by bob-cli-tf. No epic symbols or just symvision recipe are present. The approved plan plan:202612/areas_reroot.md is done. The containing epic bob-cli-t6 remains open for its land agent.

## Dependencies

- **Depends on:** [bob-cli-t6.7](bob-cli-t6.7.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.md) | [bob-cli-t6.8](bob-cli-t6.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t6.8.1.land--1][1] | Verify the parent phase closure and the appended implementation verification note | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t6.8.1.land.md

<!-- sase:referenced-by:end -->
