# Bead: bob-cli-s9.10.1.7 — Reuse note facts in capture targets and interactive capture readers

[Bead Pages](../README.md) / [bob-cli-s9.10.1](bob-cli-s9.10.1.md) / bob-cli-s9.10.1.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.md) · **Assignee:** `bob-cli-s9.10.1.7` · **Size:** medium
**Created:** 2026-11-30 18:30:00 EST
**Plan:** [202611/remaining\_note\_caches.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/remaining_note_caches.md)

## Description

capture-facts: migrate capture target discovery and remaining measured capture readers to shared facts, preserving record-registry failure and notebook policies; measure capture-pomodoros, completion, and the related-lane budget.

## Dependencies

- **Depends on:** [bob-cli-s9.10.1.3](bob-cli-s9.10.1.3.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.10.1.4](bob-cli-s9.10.1.4.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10.1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.7.md) | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e7d91c1`](https://github.com/bobs-org/bob-cli/commit/e7d91c19fa7f9f2017906f727e604fbfeb1fac1f) | feat(capture): reuse cached snapshot facts for targets | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 00:52:15 EST |
| bob-cli | [`ac7ebee`](https://github.com/bobs-org/bob-cli/commit/ac7ebee994f5cea6c60356ee2c663a230af06dd2) | test(capture): fix notebook policy test arguments | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 01:15:06 EST |
| bob-cli | [`0594490`](https://github.com/bobs-org/bob-cli/commit/059449053911a6788875a5e9e5bd9657ff1fceab) | fix(capture): skip non-task routes in related calibration | [bob-cli-s9.10.1.7](bob-cli-s9.10.1.7.md) | 2026-12-01 02:41:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.8--7][1] | Assess whether the reconcile clock-boundary test flake is causally part of the capture-target cache phase | 1 |
| read-by | [agent:bob-cli-s9.10.1.7--2][2] | Review phase progress notes before appending verification and closing after regression work | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.8.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.10.1.7.md

<!-- sase:referenced-by:end -->
