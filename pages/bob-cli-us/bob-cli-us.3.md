# Bead: bob-cli-us.3 — Dispatch, shepherd, and verify the release

[Bead Pages](../README.md) / [bob-cli-us](README.md) / bob-cli-us.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kb.md) · **Assignee:** `bob-cli-us.3` · **Size:** medium
**Created:** 2026-12-06 06:49:49 EST · **Closed:** 2026-12-06 12:49:56 EST
**Plan:** [202612/ship\_bob\_cli\_release\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ship_bob_cli_release_train.md)

## Description

ship: dry-run then dispatch release.yml, fix or rerun by failure class until it ships, then verify tag, Release, archives, and master ancestry.

## Notes

[2026-12-06T16:23:38Z · bob-cli-us.3] CYCLE 1 (2026-12-06 16:23Z): preconditions met (us.1 and us.2 closed; gh release list latest is bob-obsidian-v0.6.0 2026-11-22, so nothing shipped today NY). Preview: reused green-master acceptance dry run https://github.com/bobs-org/bob-cli/actions/runs/47666049423 (finished 16:15Z, 8 min before dispatch) instead of a second hour-long dry run; its preview resolved bob-obsidian 0.6.0 -> 0.7.0, bob-obsidian-assets 0.1.0 unchanged (no release_commits match), and integrate_bump --dry-run merged the bump over exactly the 2 commits that are now the master tip (aa488a1cc, 73676be1d) with no conflict. Tip 73676be1d push CI: lint/ubuntu/package green, macOS in progress. Dispatched the real release: https://github.com/bobs-org/bob-cli/actions/runs/47672725238 (workflow_dispatch, no inputs, head 73676be1d); watching it via sase monitor.

[2026-12-06T17:49:29Z · bob-cli-us.3--1] SHIPPED + REPORT DATA (cycle 1 of 1, no failures, no reruns): run https://github.com/bobs-org/bob-cli/actions/runs/47672725238 (workflow_dispatch, planned SHA 73676be1d) conclusion=success. Wall clock: dispatch 16:23:19Z -> GitHub Release published 17:24:45Z (1h01m26s) -> run done 17:43:30Z (1h20m11s). Per-job: plan 13s; ci/package 3m12s; ci/lint 8m02s; ci/test ubuntu 14m49s; ci/test macos 59m33s (critical path of the gate); preview skipped (non-dry-run); release 1m33s (release-plz update 17:23:31-17:24:40, integrate 17:24:40-17:24:43); binaries linux 8m34s; binaries macos 18m39s; binaries-retry skipped. INTEGRATION: mode=merge (merge_back), raced_commits=1, first attempt: e2e9705a "feat(projects)!: cancel a project's open work with it" landed on master 16:23:38Z, 19s after dispatch, touching only src/ and tests/ (no Cargo.toml/Cargo.lock/CHANGELOG.md), so there was no conflict. Log: "merge-back: pushed 3d82320a7 over 1 raced commits". Merge 3d82320a7 has parents e2e9705a (tip) and ce758da75 (bump). Master has since moved to 55c2f49f.

[2026-12-06T17:49:34Z · bob-cli-us.3--1] VERIFIED v0.7.0: tag v0.7.0 -> ce758da75 "chore(release): v0.7.0" whose parent is exactly the CI-tested 73676be1d. Its diff touches only Cargo.toml version 0.6.0->0.7.0, the Cargo.lock bob-obsidian version line, and CHANGELOG.md (+308). `git merge-base --is-ancestor v0.7.0 origin/master` OK. The GitHub Release body (305 lines, Added/Breaking/Fixed/Performance) matches the CHANGELOG [0.7.0] section byte for byte after trimming blank lines (cmp). Release assets: bob-x86_64-unknown-linux-gnu.tar.gz (143 MB) and bob-aarch64-apple-darwin.tar.gz (135 MB). Downloaded the Linux archive into a new empty mktemp dir: ./bob --version prints "bob 0.7.0" and ./bob --help exits 0. train_guard.py --explain (schedule, master, --paused-value from repo var RELEASES_PAUSED=false) reports "skip: already released 2026-12-06 (New York)". Assets crate not bumped: bob-obsidian-assets stays 0.1.0 (no release_commits match), so no new assets tag, which is correct. Added release notes to bob-cli-tj (ad296c2ba in v0.7.0) and bob-cli-tm (496add7b in v0.7.0).

[2026-12-06T17:49:44Z · bob-cli-us.3--1] PROPOSED FOLLOW-UP: merge-back commit subject repeats the conventional prefix (nit) — integrate_bump.py:233 builds f"chore(release): merge {subject} into {branch}" from the bump subject, which already is "chore(release): v0.7.0", so master got 3d82320a7 "chore(release): merge chore(release): v0.7.0 into master". Cosmetic only: release_commits never matches it and test_integrate_bump.py only asserts the prefix and "into master". Fix: strip the leading "chore(release): " from the bump subject (giving "chore(release): merge v0.7.0 into master") and tighten the test assertion.

[2026-12-06T17:49:56Z · bob-cli-us.3--1] bob-cli v0.7.0 shipped on the first dispatch (run 47672725238, success, no reruns). Checked: the tag commit ce758da75 has the CI-tested 73676be1d as its parent and only changes versions and CHANGELOG; v0.7.0 is an ancestor of origin/master; the Release body matches the CHANGELOG [0.7.0] section; both binary archives are attached; the Linux ./bob --version prints bob 0.7.0 and --help exits 0; train_guard --explain reports today released; the assets crate did not bump (correct). Merge-back integrated over 1 raced commit (e2e9705a) without conflict. bob-cli-tj and bob-cli-tm noted that their gates are met. Report data is in the notes.

## Dependencies

- **Depends on:** [bob-cli-us.1](bob-cli-us.1.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-us.2](bob-cli-us.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-us.4](bob-cli-us.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-us.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-us.3.md) | [bob-cli-us.3](bob-cli-us.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-us.4][1] | Need prior phase evidence for the report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.4/README.md

<!-- sase:referenced-by:end -->
