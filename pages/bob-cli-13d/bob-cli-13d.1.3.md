# Bead: bob-cli-13d.1.3 — Bob Mac Capture paints the GMAIL mark

[Bead Pages](../README.md) / [bob-cli-13d.1](bob-cli-13d.1.md) / bob-cli-13d.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.md) · **Assignee:** `bob-cli-13d.1.3` · **Size:** small
**Created:** 2026-12-22 14:21:39 EST · **Closed:** 2026-12-23 02:46:19 EST
**Plan:** [202612/gmail\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gmail_review_group.md)

## Description

mac: give the gmail tier the NEW red in the idle agenda walk marks, with tests and a verified macOS CI run.

## Notes

[2026-12-22T21:01:45Z · bob-cli-13d.1.3] Edits done in bob-mac-capture, not landed yet: gmail maps to the NEW red (light and dark) in WalkAttentionTone, with tone tests, one GMAIL-first presentation test, and the hue line in docs/idle-agenda.md. portable-check on athena: 3774 tests, 0 failures, 2 skipped. just docs-check passed. Remaining: Scripts/macos-ci-check, commit, Scripts/macos-ci-check --landed, close.

[2026-12-22T21:08:51Z · bob-cli-13d.1.3--1] First macos-ci-check exited 2 before pushing anything: the shared GitHub API quota was spent, which the script reports as "gh is not authenticated". Login is fine. macOS runners are also hours behind, past the 90-minute default. Rerunning with an 8 h limit, 60 s polls, and a temporary gh wrapper (/tmp/bob-cli-13d.1.3/bin/gh) that waits out a spent quota. Edits unchanged and still uncommitted.

[2026-12-23T04:20:30Z · bob-cli-13d.1.3--2] Second macos-ci-check (run 51170586046, 6h47m) exited 2 with no test failure: GitHub cancelled jobs that no Mac runner picked up, in all three attempts. In the last attempt test (1/2) passed; package and test (2/2) never started a step.
Moved the uncommitted edits onto origin/master 562830e3 (clean autostash, same change). It has the fixed macos-ci-check (waits out a spent quota, separate queue and run limits, four reruns) and the one-Mac CI job, so the /tmp gh wrapper is no longer used.
Checked on apollo: gate and shard script tests pass. just docs-check passes lint, generated drift and the strict build for docs/idle-agenda.md against bob-cli 78ffda25f, then fails on 7 URLs in other pages (question-tasks, task-todo-marks, plugin-apis) that need newer bob-cli docs. No Swift on apollo, so the moved edits are not compiled yet; macOS CI does that.
PROPOSED FOLLOW-UP: bob-cli master b1fe365 fails docs-check lint: docs/reference/configuration.md is 6007 words against a 6000 cap. Not caused by this phase.

[2026-12-23T06:00:14Z · bob-cli-13d.1.3--3] macos-ci-check passed on the third try (run 51246133384, 1h27m): build, both test shards, format lint, bundle, launch smoke test and install, on base 562830e3.
Moved the same edits onto f271eb54, which also touched docs/idle-agenda.md; no conflict, and the change is identical. There just docs-check, just docs-test and the gate and shard script tests pass on apollo. The 7 broken URLs and the configuration.md word-cap failure from note 3 no longer occur, so that proposed follow-up is obsolete.
Asked the host to commit and push. Remaining: macos-ci-check --landed (staged monitor y932pg), then close.

[2026-12-23T06:40:02Z · bob-cli-13d.1.3--4] Landed on bob-mac-capture master as 790c7073. Not closable yet: macos-ci-check --landed exited 2. Its master run (https://github.com/bobs-org/bob-mac-capture/actions/runs/51261584803) had its macos job cancelled after 31 min with no step run, because no hosted Mac picked it up. The script would not restart it since master had moved to 35aa318b, then 300d4f81. No test failure.
Restarted that job by hand (attempt 2, queued). Staged monitor c67k9j follows 790c7073 and restarts the job up to 4 more times, only on a confirmed missed Mac. The child commit 35aa318b leaves the four changed files as they are; its run 51262110328 had passed Build and was in the tests at 01:40 EST. Remaining: a green --landed for 790c7073, then close.

[2026-12-23T07:46:19Z · bob-cli-13d.1.3--5] Verified and done. bob-mac-capture 790c7073eb64421ae5047163ba84d3c4ab69b911 (feat(agenda): paint the GMAIL review group in the NEW red) is on origin/master, now two commits back from 300d4f81.
Scripts/macos-ci-check --landed 790c7073 exited 0 on its own master run, attempt 2: https://github.com/bobs-org/bob-mac-capture/actions/runs/51261584803. Passed: build, both test shards, shard compare, Swift format lint, bundle, plist and signature, launch smoke test, install and reinstall, and the scripts job. Attempt 1 was cancelled before any step because no Mac picked it up; attempt 2 was requested by hand and needed no further restart.
The same change also passed macos-ci-check before landing (run 51246133384, on base 562830e3). No epic symbols are recorded for this phase.

## Dependencies

- **Depends on:** [bob-cli-13d.1.1](bob-cli-13d.1.1.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-13d.1.5](bob-cli-13d.1.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13d.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.1.3.md) | [bob-cli-13d.1.3](bob-cli-13d.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@790c707`](https://github.com/bobs-org/bob-mac-capture/commit/790c7073eb64421ae5047163ba84d3c4ab69b911) | feat(agenda): paint the GMAIL review group in the NEW red | [bob-cli-13d.1.3](bob-cli-13d.1.3.md) | 2026-12-23 01:01:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.land--4][1] | Check the GMAIL rollout order before deploying ledger-tools from master | 1 |
| read-by | [agent:bob-cli-13d.1.3--3][2] | Confirm phase scope and notes before landing | 1 |
| read-by | [agent:bob-cli-13d.1.4][3] | Learn walker phase state | 1 |
| read-by | [agent:bob-cli-13d.1.5][4] | Learn what earlier phases landed and any follow-ups | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-129.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13d.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13d.1.5/README.md

<!-- sase:referenced-by:end -->
