# Bead: bob-cli-tu.4 — Italic stamps in Mac Capture record previews

[Bead Pages](../README.md) / [bob-cli-tu](README.md) / bob-cli-tu.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jo](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jo.md) · **Assignee:** `bob-cli-tu.4` · **Size:** small
**Created:** 2026-12-03 13:32:03 EST · **Closed:** 2026-12-03 17:18:22 EST
**Plan:** [202612/stamped\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/stamped_record_notes.md)

## Description

mac-stamp-preview: render the canonical stamp lead as an italic, secondary-tone stamp in the record-note preview body and update diff lines of bob-mac-capture instead of literal asterisks.

## Notes

[2026-12-03T20:21:20Z · bob-cli-tu.4] PROPOSED FOLLOW-UP: bob-cli docs/develop/plugins/validation.md is over its 8000-word develop/ budget (9275 words) and trips docs-check lint as a warning in every repo assembling the shared docs context (seen via bob-mac-capture just docs-check); belongs to whoever owns bob-cli docs budgets.

[2026-12-03T20:32:03Z · bob-cli-tu.4] Status 15:27 EST: portable-check green (3068 tests, 0 failures), docs-check green (only pre-existing validation.md budget warning), mac scratch typecheck-tests green (unchanged since), epic-symbols clear. macOS precommit gate staged as monitor psm3pg; in-progress run 47192567881 is a different tree (agenda changes), not this phase. Next: gate green, commit feat(records), push, exact-SHA watch, close.

[2026-12-03T20:48:04Z · bob-cli-tu.4] Status 15:47 EST: rebased onto origin/master 518f9faa (agenda commit, no file overlap); portable-check green (3071 tests, 0 failures), docs-check green. Precommit gate NOT yet run: staged monitor psm3pg never adopted across turns; resume dispatched member bob-cli-tu.4--1 but no gate process/branch observed. Tree ready: same 4 files. Next: run Scripts/macos-ci-check on this tree, commit feat(records), push, exact-SHA watch, epic-symbols, close.

[2026-12-03T22:18:22Z · bob-cli-tu.4] Verified earlier work already landed on bob-mac-capture origin/master as 30b7f2f0eed13a6fbdc78ec39ac7c5fc207552e3 (clean checkout; remote master SHA matches). Reviewed canonical stamp parser and seven portable tests, italic/secondary/monospaced-digit stamps in new record bodies and update diffs, accessibility labels, raw Markdown preservation, and capture-previews docs. Exact-SHA push CI https://github.com/bobs-org/bob-mac-capture/actions/runs/47206674868 completed success: macOS 26 SwiftPM formatting, Build, Test, Bundle, plist/signature verification, Launch smoke test, and Install and reinstall all passed. Earlier phase notes record portable-check, docs-check, and scratch Mac typecheck passing. sase bead epic-symbols bob-cli-tu.4 reports no entries. No implementation changes needed; closed this phase only.

## Dependencies

- **Depends on:** [bob-cli-tu.1](bob-cli-tu.1.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tu.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.4/README.md) | [bob-cli-tu.4](bob-cli-tu.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@30b7f2f`](https://github.com/bobs-org/bob-mac-capture/commit/30b7f2f0eed13a6fbdc78ec39ac7c5fc207552e3) | feat(records): italic stamps in record note previews | [bob-cli-tu.4](bob-cli-tu.4.md) | 2026-12-03 16:26:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tu.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tu.land/README.md

<!-- sase:referenced-by:end -->
