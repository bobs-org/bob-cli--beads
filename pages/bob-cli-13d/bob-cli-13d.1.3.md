# Bead: bob-cli-13d.1.3 — Bob Mac Capture paints the GMAIL mark

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.3` · **Size:** small
**Created:** 2026-12-22 14:21:39 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

mac: give the gmail tier the NEW red in the idle agenda walk marks, with tests and a verified macOS CI run.

## Notes

[2026-12-22T21:01:45Z · bob-cli-13d.1.3] Edits done in bob-mac-capture, not landed yet: gmail maps to the NEW red (light and dark) in WalkAttentionTone, with tone tests, one GMAIL-first presentation test, and the hue line in docs/idle-agenda.md. portable-check on athena: 3774 tests, 0 failures, 2 skipped. just docs-check passed. Remaining: Scripts/macos-ci-check, commit, Scripts/macos-ci-check --landed, close.

[2026-12-22T21:08:51Z · bob-cli-13d.1.3--1] First macos-ci-check exited 2 before pushing anything: the shared GitHub API quota was spent, which the script reports as "gh is not authenticated". Login is fine. macOS runners are also hours behind, past the 90-minute default. Rerunning with an 8 h limit, 60 s polls, and a temporary gh wrapper (/tmp/bob-cli-13d.1.3/bin/gh) that waits out a spent quota. Edits unchanged and still uncommitted.

## Dependencies

- **Depends on:** [bob-cli-13d.1.1](bob-cli-13d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.5](bob-cli-13d.1.5.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.1.3.md) | [bob-cli-13d.1.3](bob-cli-13d.1.3.md) | 0 |
