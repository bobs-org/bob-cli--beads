# Bead: bob-cli-s9.19.7.4 — Route card-host and Branches refreshes through relevance filters and burst lanes

[Bead Pages](../README.md) / [bob-cli-s9.19.7](bob-cli-s9.19.7.md) / bob-cli-s9.19.7.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1k4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1k4.md) · **Assignee:** `bob-cli-s9.19.7.4` · **Size:** medium
**Created:** 2026-12-05 06:25:32 EST · **Closed:** 2026-12-07 08:38:30 EST
**Plan:** [202612/s9\_closeout.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/s9_closeout.md)

## Description

card-refresh: in bob-plugins bob-ledger-tools, carry out bob-cli-s9.19.4: filter the Track Card, Root Card, and Branches cabinet listeners to relevant paths, drop unfiltered resolved listeners, schedule the shared property-card host and cabinet rebuilds through burst lanes, test, deploy, measure, and close bob-cli-s9.19.4.

## Notes

[2026-12-07T13:37:43Z · bob-cli-s9.19.7.4] PROPOSED FOLLOW-UP: property-editor write-safety test "rename and delete close the open modal and clear dead Done buttons" fails identically on HEAD (scripts/test-ledger-tools-property-editor-write-safety.cjs:620) because propertyCleanupStalePropsExcursion clears albumYamlExcursions asynchronously while the test asserts synchronously.

[2026-12-07T13:37:50Z · bob-cli-s9.19.7.4] PROPOSED FOLLOW-UP: Track Card still schedules via apiAlbumSubscribe when albumVaultGeneration bumps on unrelated notes (live 103→42 schedules); vault/changed filters and unit tests are in place.

[2026-12-07T13:38:23Z · bob-cli-s9.19.7.4] Close of bob-cli-s9.19.4 refused by assigned-bead guard (this run is bob-cli-s9.19.7.4). Card-refresh work is complete; land agent should close bob-cli-s9.19.4. Evidence: file:explicit:6a3801a08d516d4a814c175c

[2026-12-07T13:38:30Z · bob-cli-s9.19.7.4] Filtered Track/Root/Branches listeners, dropped unfiltered resolved, burst-laned property-card host and shared cabinet-tree-rebuild in bob-ledger-tools. test-ledger-tools-card-refresh.cjs 5/5; related units green. Real-Obsidian 20-note unrelated burst: Root editor refreshes 2→0, Track 3→2, new card lanes attributed 0 Long Tasks. Artifact file:explicit:6a3801a08d516d4a814c175c. Deployed bob plugins sync --no-pull -p bob-ledger-tools (never -F). HEAD write-safety test failure recorded as PROPOSED FOLLOW-UP. Close of sibling bob-cli-s9.19.4 refused by assigned-bead guard.

## Dependencies

- **Depends on:** [bob-cli-s9.19.7.3](bob-cli-s9.19.7.3.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-s9.19.7.5](bob-cli-s9.19.7.5.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.4/README.md) | [bob-cli-s9.19.7.4](bob-cli-s9.19.7.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@0fd09b5`](https://github.com/bobs-org/bob-plugins/commit/0fd09b571dca385612b66b75bd7a30b8a0e85254) | fix(ledger-tools): filter card and cabinet refreshes onto burst lanes | [bob-cli-s9.19.7.4](bob-cli-s9.19.7.4.md) | 2026-12-07 08:48:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.19.7.4][1] | Need notes and remaining work from earlier agents if any | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.7.4/README.md

<!-- sase:referenced-by:end -->
