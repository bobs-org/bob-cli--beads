# Bead: bob-cli-xr — Name the exact bob and Mac Capture build in the capture panel

[Bead Pages](../README.md) / bob-cli-xr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.97.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.97.plan.md) · **Assignee:** `bob-cli-xr.land`
**Created:** 2026-12-13 15:54:41 EST · **Closed:** 2026-12-14 01:34:26 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/version_identity.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-xw][2] | Epic that added the build stamp and listed this as a follow-up. |
| related | [bead:bob-cli-xx][3] | Epic that added the build stamp and listed this as a follow-up. |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xw/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-xx/README.md

<!-- sase:links:end -->

## Description

The capture panel shows the bullet-b glyph plus the exact bob-cli and bob-mac-capture builds that are running, and every clean installed build of either program has a version string that names its commit, without touching release-train version numbers.

## Notes

[2026-12-14T06:34:26Z · bob-cli-xr.land] LAND VERIFICATION (bob-cli-xr.land, 2026-12-14). All 5 phases closed; every note read; commits and source read; DECISIONS honoured (CLI/APP labels, amber for every build that is not one clean commit, 7-character SHA, no `!`, no decision record or other memory edit; no agent edited a Cargo.toml version or CHANGELOG.md).

bob-cli 290939f0, 82520925. bob-mac-capture f4145d4c, ba705327, 7ff32d6f, 407f6af2, 11002d82, 7e832b39, e74193d1, 41d71db8.

Checked live, not only in tests:
- Release v0.9.0 was the first built with the stamp job: both targets passed "Stamp the release version" and "Check the built bob --version", and the downloaded Linux archive prints exactly `bob 0.9.0`.
- Installed bob on athena, apollo and mac names its commit (0.9.0+8.g5d6469e, 0.9.0+11.g6f7fe21). bob-host-currency --commit 82520925 says current on all three; --commit 4a2d5944 says behind on all three, naming the commit.
- Looked at the CI renders of the same Mac tree: all 9 title states at 620 pt in light and dark, and the Settings rows known/pending/copied in light and dark. Glyph plus both versions, no BOB, honest states.
- Offline: host-currency 11, bob build-version 20, binaries contract 6, Mac check-scripts, all passing.

Mac CI on the final SHA 41d71db8: run 49219209413 attempt 1 was killed by the 20-minute test watchdog with 6,097 tests passed and none failed; attempt 2 is green through bundle, plist and signature, launch and reinstall. Not caused by this epic, which adds about 14 s to a 930-1110 s suite.

Integration: listed every bob-cli commit after 290939f0 and the bob-plugins commits since the epic began, and searched the bob-cli diffs and the bob-plugins and chezmoi trees for uses of the version string; chezmoi and bob-mac-capture had no commits from outside the epic. Nothing conflicts with or duplicates the stamp, and bob-plugins perf provenance reads it unchanged. One epic miss fixed here: docs/start/install.md still showed `bob 0.2.0` after `just install`; it now shows a stamped version and links to Check your version. just docs-check and just check pass on that tree.

No --epic-symbol entries. This repository has no symvision recipe. No parent bead.

Proposed follow-ups:
- xr.1 #1 install_ui live PTY test: duplicate, +1 on bob-cli-rf.
- xr.4 #1 unnamed portable-check failure: declined. One failure in 8 runs with no test name cannot be acted on; known CaptureCore flakes are bob-cli-qk and bob-cli-v4.
- xr.4 #3 sase_artifact skill documents -n: duplicate, +1 on bob-cli-36. The `create -b` hang was declined: seen once, and its link was recorded.
- xr.5 #1 .cargo_vcs_info.json for registry installs: bob-cli-xw.
- xr.5 #2 bob version --format json: declined, nothing needs it. The Mac app and bob-host-currency both parse the one-line form.
- xr.5 #3 Command Mode sheet version: bob-cli-xx.
- xr.5 #4 v* tags for bob-mac-capture: declined until it has releases. Scripts/build-version already switches to tag distance when a tag exists.
- xr.5 #5 testIDPromptEscapeReturnsToTheCompletedRows: bob-cli-xv.
- Found while landing, the CI test watchdog limit: bob-cli-xu.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xr.1](bob-cli-xr.1.md) | Teach bob-host-currency to read commit-stamped versions | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xr.2](bob-cli-xr.2.md) | Stamp bob --version with the built commit | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xr.3](bob-cli-xr.3.md) | Stamp the Mac app bundle with its commit | ✓ closed | small | 2026-12-13 | 1 | 1 |
| [bob-cli-xr.4](bob-cli-xr.4.md) | Redesign the capture-panel title | ✓ closed | medium | 2026-12-13 | 1 | 6 |
| [bob-cli-xr.5](bob-cli-xr.5.md) | Show and copy both versions in Settings | ✓ closed | small | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xr: Name the exact bob and Mac Capture build in the capture panel [closed]"]
    n1["bob-cli-xr.1: Teach bob-host-currency to read commit-stamped versions [closed]"]
    n2["bob-cli-xr.2: Stamp bob --version with the built commit [closed]"]
    n3["bob-cli-xr.3: Stamp the Mac app bundle with its commit [closed]"]
    n4["bob-cli-xr.4: Redesign the capture-panel title [closed]"]
    n5["bob-cli-xr.5: Show and copy both versions in Settings [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.1/README.md) | [bob-cli-xr.1](bob-cli-xr.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.2.md) | [bob-cli-xr.2](bob-cli-xr.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.3.md) | [bob-cli-xr.3](bob-cli-xr.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-xr.4.md) | [bob-cli-xr.4](bob-cli-xr.4.md) | 6 |
| [bbugyi200.apollo.bob-cli-xr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.5/README.md) | [bob-cli-xr.5](bob-cli-xr.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-xr.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.land/README.md) | [bob-cli-xr](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`290939f`](https://github.com/bobs-org/bob-cli/commit/290939f0f71f1a2cfdbb53dd3c73e86a6881962d) | feat(dev): add bob-host-currency with commit-ancestry version checks | [bob-cli-xr.1](bob-cli-xr.1.md) | 2026-12-13 16:10:31 EST |
| bob-mac-capture | [`bob-mac-capture@f4145d4`](https://github.com/bobs-org/bob-mac-capture/commit/f4145d4c2bbbbb3a4f2d5faf3db63e3e77274a49) | feat(mac): stamp the app bundle with its commit | [bob-cli-xr.3](bob-cli-xr.3.md) | 2026-12-13 16:22:36 EST |
| bob-cli | [`8252092`](https://github.com/bobs-org/bob-cli/commit/82520925f3a2f3b582f840575833a8adc3063a9f) | feat(cli): name the built commit in bob --version | [bob-cli-xr.2](bob-cli-xr.2.md) | 2026-12-13 17:32:36 EST |
| bob-mac-capture | [`bob-mac-capture@ba70532`](https://github.com/bobs-org/bob-mac-capture/commit/ba705327185c6ef2f3851cc1a754ac01826ed3a0) | feat(capture): show both build versions in the panel title | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 17:33:41 EST |
| bob-mac-capture | [`bob-mac-capture@7ff32d6`](https://github.com/bobs-org/bob-mac-capture/commit/7ff32d6feaf743a3560498bab2a64ac0ef11023a) | fix(capture): qualify the title-half factories in the version store | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 17:42:12 EST |
| bob-mac-capture | [`bob-mac-capture@407f6af`](https://github.com/bobs-org/bob-mac-capture/commit/407f6af27f4a48afda5b0dc142270b2464a12bdb) | fix(capture): wait for the CLI read in the app-highlight test | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 18:14:17 EST |
| bob-mac-capture | [`bob-mac-capture@11002d8`](https://github.com/bobs-org/bob-mac-capture/commit/11002d8273cedf5cdf3ab61b1115b9cc03fd9665) | fix(capture): hide the title anchor in design renders | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 19:00:20 EST |
| bob-mac-capture | [`bob-mac-capture@7e832b3`](https://github.com/bobs-org/bob-mac-capture/commit/7e832b39398d639266e8e4bbe89c05fe3139f439) | fix(capture): show a newly found bob as pending in the title | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 21:06:44 EST |
| bob-mac-capture | [`bob-mac-capture@e74193d`](https://github.com/bobs-org/bob-mac-capture/commit/e74193d197669eb300d6a880758f3e645cc20faf) | test(capture): wait for the failed version read before asserting | [bob-cli-xr.4](bob-cli-xr.4.md) | 2026-12-13 22:17:24 EST |
| bob-mac-capture | [`bob-mac-capture@41d71db`](https://github.com/bobs-org/bob-mac-capture/commit/41d71db89dcaab7cad7ff61723b2049334d77d85) | feat(settings): show and copy both build versions | [bob-cli-xr.5](bob-cli-xr.5.md) | 2026-12-14 00:24:48 EST |
| bob-cli | [`5ce4289`](https://github.com/bobs-org/bob-cli/commit/5ce4289e3389a623264509b1beee48e3c5d9122b) | docs(install): show the stamped bob --version after just install | [bob-cli-xr](README.md) | 2026-12-14 01:35:35 EST |
| bob-cli--plans | [`bob-cli--plans@48bbb45`](https://github.com/bobs-org/bob-cli--plans/commit/48bbb45bd8960dc826cc9c9c001d0a648c608b9b) | chore(plans): mark version\_identity done | [bob-cli-xr](README.md) | 2026-12-14 01:36:09 EST |
