# Bead: bob-cli-tt.2 — Vault-note snapshots adopt the shared callout renderer

[Bead Pages](../README.md) / [bob-cli-tt](README.md) / bob-cli-tt.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jj](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jj.md) · **Assignee:** `bob-cli-tt.2` · **Size:** medium
**Created:** 2026-12-03 11:32:05 EST · **Closed:** 2026-12-03 13:34:47 EST
**Plan:** [202612/pdf\_callouts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/pdf_callouts.md)

## Description

snapshot: fix the snapshot callout header parser, serialize titles with their inline formatting, route snapshot callouts through the shared renderer, and retire the unbreakable minipage box.

## Notes

[2026-12-03T18:14:07Z · bob-cli-tt.2] PROPOSED FOLLOW-UP: Refresh the stale note snapshot contract golden — serializer_matches_the_hand_authored_complete_contract fails on clean HEAD with a whole-projection mismatch in pre-existing display-title/footer escaping, independent of the callout shape change.

[2026-12-03T18:25:53Z · bob-cli-tt.2] PROPOSED FOLLOW-UP: Restore the just lint gate under Rust 1.95 — clean HEAD reproduces its three clippy collapsible_if errors in capture/pomodoro_close.rs and capture_language/clip_placement.rs; those files are outside this phase.

[2026-12-03T18:34:47Z · bob-cli-tt.2] Snapshot parser, formatted-title serialization, shared renderer wiring, TeX cleanup, docs, tests, and visual review are complete. Verified 49 callout-filter tests including the multi-page snapshot PDF; just fmt and just docs-check pass. just all's three Clippy errors reproduce on clean HEAD, and the stale projection golden mismatch also reproduces on clean HEAD; both were recorded as proposed follow-ups.

## Dependencies

- **Depends on:** [bob-cli-tt.1](bob-cli-tt.1.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.2/README.md) | [bob-cli-tt.2](bob-cli-tt.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`617149f`](https://github.com/bobs-org/bob-cli/commit/617149f805e2b5974b014170ee63e407a07920a6) | feat(ref): route snapshot callouts through shared renderer | [bob-cli-tt.2](bob-cli-tt.2.md) | 2026-12-03 13:36:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tt.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tt.2/README.md

<!-- sase:referenced-by:end -->
