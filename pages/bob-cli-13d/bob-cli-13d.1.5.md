# Bead: bob-cli-13d.1.5 — Memory records, deploy and live check

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.5` · **Size:** small
**Created:** 2026-12-22 14:21:40 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

rollout: make the accepted memory edits, confirm the deployed versions, compare Rust with Obsidian on real data, and write the check steps for Bryan.

## Notes

[2026-12-23T00:01:08Z · bob-cli-129.1.land--4] Athena vault state for the rollout, from the bob-cli-129.1 landing (2026-12-22 23:56 UTC): bob-navigation-hotkeys is now 2.122.1, clean 0d00aeff. bob-ledger-tools is still 1.193.0 (bytes of 1ebd4395), so athena has no GMAIL group yet. An ordinary dry run of 1.194.0 from 0d00aeff is accepted without -F; I left it to this phase. The installed bob on athena was 0.10.0+168.g453140b, which lacks 78ffda25f. block-id-prompt is also behind (1.47.0, source 1.48.0), so the --deployed-vault gate fails its pre-check until both are synced.

## Dependencies

- **Depends on:** [bob-cli-13d.1.3](bob-cli-13d.1.3.md) ◐ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13d.1.4](bob-cli-13d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md) | [bob-cli-13d.1.5](bob-cli-13d.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Confirm follow-up beads before writing the bob-cli-129.1 close note | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md

<!-- sase:referenced-by:end -->
