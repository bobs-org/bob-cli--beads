# Bead: bob-cli-xr.5 — Show and copy both versions in Settings

[Bead Pages](../README.md) / [bob-cli-xr](README.md) / bob-cli-xr.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.97.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.97.plan.md) · **Assignee:** `bob-cli-xr.5` · **Size:** small
**Created:** 2026-12-13 15:54:42 EST · **Closed:** 2026-12-14 00:23:53 EST
**Plan:** [202612/version\_identity.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/version_identity.md)

## Description

mac-settings: add two selectable version rows and a Copy Versions button, then update the settings docs.

## Notes

[2026-12-14T05:23:08Z · bob-cli-xr.5] PROPOSED FOLLOW-UP: Before the first live crates.io publish, add a build.rs that reads only .cargo_vcs_info.json and never runs git, so registry installs print a commit instead of +unstamped.

[2026-12-14T05:23:18Z · bob-cli-xr.5] PROPOSED FOLLOW-UP: bob version --format json for tools that want structured version fields.

[2026-12-14T05:23:24Z · bob-cli-xr.5] PROPOSED FOLLOW-UP: Show the display version in Obsidian's Command Mode sheet, which prints the catalog bob_version and so has the same stale number.

[2026-12-14T05:23:30Z · bob-cli-xr.5] PROPOSED FOLLOW-UP: v* tags for bob-mac-capture if it ever gets a release rhythm.

[2026-12-14T05:23:37Z · bob-cli-xr.5] PROPOSED FOLLOW-UP: CaptureWikilinkTaskPanelTests.testIDPromptEscapeReturnsToTheCompletedRows timed out once on macos-ci-check run 49211402870 (waitForScope closed:false, 5.4s); clean master e74193d was green and rerun 49214821935 passed. Unrelated flake, not a Settings regression.

[2026-12-14T05:23:53Z · bob-cli-xr.5] Settings › Bob now has selectable Bob CLI and Bob Mac Capture rows plus Copy Versions from the shared title store (SHA 7, Checking…/Unknown/Not resolved, no bob prefix, omit bob: when unresolved). Linux CaptureSettingsVersionsTests, athena portable-check, Mac scratch typecheck, docs-check, and macos-ci-check 49214821935 (snapshot eadf49d) are green. Reviewed settings-bob known/pending/copied light+dark; first snapshot 49211402870 failed on unrelated wikilink waitForScope flake that passed on rerun.

## Dependencies

- **Depends on:** [bob-cli-xr.4](bob-cli-xr.4.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-xr.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.5/README.md) | [bob-cli-xr.5](bob-cli-xr.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@41d71db`](https://github.com/bobs-org/bob-mac-capture/commit/41d71db89dcaab7cad7ff61723b2049334d77d85) | feat(settings): show and copy both build versions | [bob-cli-xr.5](bob-cli-xr.5.md) | 2026-12-14 00:24:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xr.5][1] | Need full notes, remaining work, and design file path | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-xr.5/README.md

<!-- sase:referenced-by:end -->
