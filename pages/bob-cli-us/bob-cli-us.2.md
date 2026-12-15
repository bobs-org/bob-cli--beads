# Bead: bob-cli-us.2 — Stop a moving master from dropping a green release

[Bead Pages](../README.md) / [bob-cli-us](README.md) / bob-cli-us.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.2` · **Size:** medium
**Created:** 2026-12-06 06:49:49 EST · **Closed:** 2026-12-06 07:18:07 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

## Description

train-race: per race_fix, add a tested merge-back integration step to release.yml (or document quiet-window shipping), update release docs, and record the decision.

## Notes

[2026-12-06T12:17:32Z · bob-cli-us.2] Rehearsal transcript (pinned release-plz 0.3.173 in /tmp/relplz03173, scratch bare origin in /tmp/rehearse, full log /tmp/rehearse.log): tagged v0.1.0, added feat alpha/beta, planned S=6bb07e7, release-plz update (0.1.0->0.1.1), committed B=bd48e77, landed 2 raced feats on origin, ran integrate_bump.py for real -> mode=merge raced_commits=2 merge_sha=027ed54, remote tip=M, HEAD left detached at B. Graph: M first-parent tip (602c5b1), second-parent B; subject "chore(release): merge chore(release): v0.2.0 into master". Tagged B v0.2.0 by hand, added feat third on merged master, ran release-plz update again: new section lists exactly raced-one, raced-two, third (grep counts 1/1/1), pre-tag alpha/beta appear once each in the old section only, no duplicates. /tmp/relplz03173/release-plz is 0.3.173; ~/.cargo/bin/release-plz (0.5.0) untouched.

[2026-12-06T12:17:40Z · bob-cli-us.2] PROPOSED FOLLOW-UP: check-scripts has 1 pre-existing failure unrelated to the train: install_ui.tests.test_live.RunnerPtyTests.test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter (StopIteration on "compiling dependencies 87/235" frame). Reproduces identically on clean base HEAD 53da7f25 via an isolated worktree; no bead tracks it yet. Verify: just check-scripts passes 151/152 here; just check-release-tools 122/122 OK; actionlint clean; just docs-check passed.

[2026-12-06T12:17:45Z · bob-cli-us.2] Live-path note: no ci/release/* scratch branch was pushed (pushing would need commits on this workspace; the train-race deliverable stays as working-tree changes for the land agent). actionlint parses the edited release.yml clean. The ship phase (bob-cli-us.3) dry run will exercise the preview integration-plan line on the real train once this lands, which is the same proof the plan asked of a scratch branch.

[2026-12-06T12:18:07Z · bob-cli-us.2] train-race (race_fix=merge_back) done and verified: tools/release/integrate_bump.py + 11-test test_integrate_bump.py (ff, 1+3 raced, re-race retry, exhausted, conflict, rewritten-history, dry-runs, HEAD-at-B, workflow wiring); release.yml bump step integrates via script and preview reports plan with --dry-run after the diff; docs updated (how-the-release-train-works, reference incl. 2-19h schedule-delay note, recover-a-failed-release with conflict/exhausted/macOS-capacity/infra-rerun rules) and docs-check passed; decisions:release-bumps-merge-back added, daily-train marked superseded-in-part with back-link, memory init + docs-gen clean. Evidence: check-release-tools 122/122 OK, actionlint clean, pinned-0.3.173 scratch rehearsal proved the merge lineage and exact-once changelog (note on bead). check-scripts 151/152 with the 1 failure reproduced identically on clean base HEAD 53da7f25 (recorded as PROPOSED FOLLOW-UP). No ci/release/* push made; ship-phase dry run covers the live preview proof. No epic-symbol entries.

## Dependencies

- **Blocks:** [bob-cli-us.3](bob-cli-us.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md) | [bob-cli-us.2](bob-cli-us.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`14d02c1`](https://github.com/bobs-org/bob-cli/commit/14d02c199cd1609e7a83c442c70f70a1ebef71b9) | feat(release): merge the version bump back into a moved master | [bob-cli-us.2](bob-cli-us.2.md) | 2026-12-06 07:20:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-us.4][2] | Need prior phase evidence for the report | 1 |
| read-by | [agent:bob-cli-us.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md

<!-- sase:referenced-by:end -->
