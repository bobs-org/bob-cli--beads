# Bead: bob-cli-sr.11 — The clip you previewed is the clip you capture

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.11` · **Size:** small
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 02:54:57 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

clip-expectation: capture JSON reports `clip_sha256` over the clipboard values a run selected. `bob capture` accepts an expected digest and refuses with `clip_changed`, writing and staging nothing, when the clipboard changed since the preview. Mirrors the meeting-notes `--expect-sha256` precedent.

## Notes

[2026-12-02T07:54:57Z · bob-cli-sr.11] Implemented ordered selected-clipboard digest reporting and the --expect-clip-sha256 stale-preview guard; mismatch returns clip_changed before commit. Documented the contract. Verified cargo check --all-targets, cargo fmt --all -- --check, docs reference regeneration, and just docs-check.

## Dependencies

- **Blocks:** [bob-cli-sr.13](bob-cli-sr.13.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.5](bob-cli-sr.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.11/README.md) | [bob-cli-sr.11](bob-cli-sr.11.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a218a17`](https://github.com/bobs-org/bob-cli/commit/a218a17710f44e4de1ee033f091e81f144e55fcd) | feat(capture): guard clipboard captures against stale previews | [bob-cli-sr.11](bob-cli-sr.11.md) | 2026-12-02 02:56:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.11][1] | Review this phase bead's recorded notes before coding | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.11/README.md

<!-- sase:referenced-by:end -->
