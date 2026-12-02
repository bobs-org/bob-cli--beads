# Bead: bob-cli-t1.11.1.4 — Prepare completion and picker presentations away from the main actor

[Bead Pages](../README.md) / [bob-cli-t1.11.1](bob-cli-t1.11.1.md) / bob-cli-t1.11.1.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.4` · **Size:** medium
**Created:** 2026-12-02 14:06:08 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

## Description

presentation_worker: extract pure response shaping and picker index preparation into a bounded worker, apply finished values under analysis and picker-session revision guards, and verify stale-work rejection, row parity, and the final observation boundaries.

## Dependencies

- **Depends on:** [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md) | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`781e826`](https://github.com/bobs-org/bob-cli/commit/781e8266736a17b371ab458fa21c3bbd0aac7dd7) | docs(capture): add presentation worker runbook guard | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:19:55 EST |
| bob-mac-capture | [`bob-mac-capture@45bbf53`](https://github.com/bobs-org/bob-mac-capture/commit/45bbf5325a5eb7c8387717f6e132009f9ee2d517) | feat(capture): prepare picker presentations off main actor | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 17:20:32 EST |
| bob-mac-capture | [`bob-mac-capture@fc7a993`](https://github.com/bobs-org/bob-mac-capture/commit/fc7a993abf8f57cad2e319056c5a90bba5be3d97) | fix(capture): repair picker worker Swift build | [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) | 2026-12-02 18:39:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need child phases status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md

<!-- sase:referenced-by:end -->
