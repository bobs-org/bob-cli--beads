# Bead: bob-cli-s8.2 — bob-cli: settled off-clock events occupy their buffered span

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.2` · **Size:** small
**Created:** 2026-11-30 04:07:06 EST · **Closed:** 2026-11-30 04:33:21 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

settle-buffers: make reconcile settle ended off-clock Event Tasks on the [buffer::] span instead of the bare meeting span, so travel and prep stop leaving phantom gaps.

## Notes

[2026-11-30T09:33:21Z · bob-cli-s8.2] plan_settle now settles ended off-clock Event Tasks on the buffered span via EventSpan::buffered (same helper as the MEET run/agenda); ended means buffered end <= now; midnight-crossing skip, on-clock trimming, 5m pieces, idempotence, and meeting-clock completion unchanged; event rows keep the meeting span. Verified: 12/12 tests/cli/task_status_hooks::settle (4 new: before-only, after-only incl. stays-open-while-buffer-runs, both-sides, trimmed-by-worked-session), 196/196 task_status_hooks CLI, 161/161 lib task_status_hooks, docs_reference golden, just docs-check, fmt+clippy clean. New tests live in tests/cli/task_status_hooks/settle.rs (the event-settle suite) rather than the two files named in the plan, whose actual contents are composition parity and writer acceptance. Docs updated: task-status-hooks.md settled-events section, gcal.md off-clock events.

## Dependencies

- **Blocks:** [bob-cli-s8.12](bob-cli-s8.12.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-s8.2/README.md) | [bob-cli-s8.2](bob-cli-s8.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b84f940`](https://github.com/bobs-org/bob-cli/commit/b84f9404ac709fa8074a0a5409e98c08ca123351) | feat(settle): settle events on buffered span via EventSpan::buffered | [bob-cli-s8.2](bob-cli-s8.2.md) | 2026-11-30 04:34:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-s8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
