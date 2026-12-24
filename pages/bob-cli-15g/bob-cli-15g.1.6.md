# Bead: bob-cli-15g.1.6 — Show the agent and its start time in the note's title

[Bead Pages](../README.md) / [bob-cli-15g.1](bob-cli-15g.1.md) / bob-cli-15g.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.6` · **Size:** medium
**Created:** 2026-12-23 21:07:33 EST · **Closed:** 2026-12-24 04:34:45 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

## Description

marks: add the guarded title edit, the mark grammar, and the one function that says how far a handed-over note has got.

## Notes

[2026-12-24T09:34:34Z · bob-cli-15g.1.6] For the pull phase (.1.7): stage::Stages::read is the one function for how far a note has got; sync uses it, and pull, list, status and doctor should call it instead of reading receipts themselves. Titles arrive without marks (KeepNote::without_mark in AdapterClient::snapshot); note.mark() has the mark and live_title() the raw title for guards. sync holds a note that has a ⏳/🤖/"Not launched" mark and no receipt; pull, list and status do not yet, so a pull on a machine whose vault is behind still files such a note as new. That classification is left to .1.7 with its other new states.

[2026-12-24T09:34:45Z · bob-cli-15g.1.6] Added the guarded retitle op (refuses changed, shared, trashed; body edits do not matter), marks.rs (grammar with a strip-gives-the-title-back property test), stage.rs (one function for how far a note has got, queued claims included), titles.rs (each mark once, a removed mark stays removed, 🤖 is final) and gkeep.marks: off. Every fingerprint uses the title without its mark. Verified: sase tool run check, just docs-check, just check-adapter (retitle against the real gkeepapi, offline), 37 gkeep_sync tests and 2 note-queue tests. Only fake adapters and synthetic notes were used; no live Keep.

## Dependencies

- **Depends on:** [bob-cli-15g.1.5](bob-cli-15g.1.5.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-15g.1.7](bob-cli-15g.1.7.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.6/README.md) | [bob-cli-15g.1.6](bob-cli-15g.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8866205`](https://github.com/bobs-org/bob-cli/commit/886620596c1d40372a407e224568918308aa6948) | feat(gkeep)!: show on each Keep title how far its note has got | [bob-cli-15g.1.6](bob-cli-15g.1.6.md) | 2026-12-24 04:35:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.6][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-15g.1.7][2] | Need earlier phases' notes and follow-ups | 1 |
| read-by | [agent:bob-cli-15g.1.8][3] | Need earlier phase notes for the drill | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.8/README.md

<!-- sase:referenced-by:end -->
