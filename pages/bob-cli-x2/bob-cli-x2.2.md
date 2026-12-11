# Bead: bob-cli-x2.2 — Mac Capture previews render signed leads

[Bead Pages](../README.md) / [bob-cli-x2](README.md) / bob-cli-x2.2

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.91.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.91.plan.md) · **Assignee:** `bob-cli-x2.2` · **Size:** small
**Created:** 2026-12-11 11:58:27 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

## Description

mac-reader: in bob-mac-capture, have RecordNoteStampLead return an optional actor, show it as a quieter run inside the muted lead, give VoiceOver "stamp, agent NAME, body", and test both forms. Gated by exact-SHA macOS CI.

## Notes

[2026-12-11T18:15:23Z · bob-cli-x2.2--3] Completed after exact-SHA Mac Capture CI passed: snapshot SHA 5fa9b21d0cb4fe1c6f131f5928e1552a989d1783 (GitHub Actions run 48838448284). Required macOS checks passed, including Build, Test, Bundle, signature verification, launch smoke test, and install/reinstall. sase bead epic-symbols bob-cli-x2.2 reported no remaining epic symbols.

## Dependencies

- **Blocks:** [bob-cli-x2.5](bob-cli-x2.5.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x2.2.md) | [bob-cli-x2.2](bob-cli-x2.2.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@25def3e`](https://github.com/bobs-org/bob-mac-capture/commit/25def3e797e61eb084f707dcaeb6c2bf6bf7e87c) | feat(capture): render signed record note leads | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:09:39 EST |
| bob-mac-capture | [`bob-mac-capture@0602b3e`](https://github.com/bobs-org/bob-mac-capture/commit/0602b3e62a0b0c240e4ffb486efc8801862a6945) | fix(capture): build signed record note previews | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:25:28 EST |
| bob-mac-capture | [`bob-mac-capture@b2e9b35`](https://github.com/bobs-org/bob-mac-capture/commit/b2e9b35e9f5fdb543bd23d7d0ce1bdc462d2feed) | fix(capture): use shape style for actor lead | [bob-cli-x2.2](bob-cli-x2.2.md) | 2026-12-11 12:37:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x0.land][1] | Check whether the bead that broke RecordNotePreviewView is still being worked, before fixing its compile error | 1 |
| read-by | [agent:bob-cli-x2.2--1][2] | Need the assigned phase scope, design, and current notes after macOS CI failed | 2 |
| read-by | [agent:bob-cli-x2.2--2][2] | Check scope, status, and completion notes before the final exact-SHA CI verification | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x0.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x2.2.md

<!-- sase:referenced-by:end -->
