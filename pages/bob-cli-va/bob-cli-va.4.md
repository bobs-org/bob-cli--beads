# Bead: bob-cli-va.4 — Give track section numbers prose's muted hanging look

[Bead Pages](../README.md) / [bob-cli-va](README.md) / bob-cli-va.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.86.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.86.plan.md) · **Assignee:** `bob-cli-va.4` · **Size:** medium
**Created:** 2026-12-06 16:18:37 EST · **Closed:** 2026-12-06 22:04:51 EST
**Plan:** [202612/track\_section\_numbering.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_section_numbering.md)

## Description

plugin-secno-look: in bob-plugins, wrap the number token in Reading view and Live Preview, style it muted and hanging like prose, add the cabinet number column, and verify the look with screenshot e2e.

## Notes

[2026-12-07T03:04:29Z · bob-cli-va.4--1] PROPOSED FOLLOW-UP: bob-plugins full gates have pre-existing failures reproduced identically on clean base 5b22721e (HEAD~1 worktree, same node_modules): (1) test-ledger-tools-choice-pickers.cjs Parent/p-key label shows Parent with key hint vs bare Parent (see bob-cli-v3.4 notes); (2) test-ledger-tools-property-editor-write-safety.cjs dead Done button not removed; (3) test-prose-field-roles.cjs 241yh text-control role lint (see bob-cli-qu, bob-cli-q5.6.1); (4) test-editor-update-cpu-performance.cjs cursor+scroll 36.73 ms/op over 34.5 budget, base run 35.48 (see open bug bob-cli-um); (5) npm run docs:check reference/plugins/bob-ledger-tools.md 6002 words over 6000 cap, identical on base (see bob-cli-t6.8.1.2, bob-cli-t1.11.1.2, bob-cli-t2.8/2.10). None touched by this phase.

[2026-12-07T03:04:38Z · bob-cli-va.4--1] PROPOSED FOLLOW-UP: look screenshot e2e unrunnable on apollo (no xvfb-run, no Obsidian binary on disk or PATH, no passwordless sudo to install xvfb); npm run test:e2e:track-card-look fails at spawnSync xvfb-run ENOENT before any check. Offline coverage is green here: runner --self-test complete, look fixture/classifier unit tests pass, build exit 0 with new look code in the bundle. Needs a host with Obsidian+xvfb for the real light/dark screenshot matrix; did NOT run bob plugins sync pending that.

[2026-12-07T03:04:51Z · bob-cli-va.4--1] Look styling implemented (Reading wrap + Live Preview mark via classifier, muted tabular style with wide hanging gutter, Records cabinet number column, look screenshot suite added). Verified: preflight/build-check/docs-inventory green; 103 targeted track tests pass; full unit run 11556/11566 with only 3 failures that reproduce identically on clean base 5b22721e (choice-pickers, write-safety, prose-field-roles); perf cpu overage also reproduces on base (see bob-cli-um); docs:check 6002-word overage identical on base; build exit 0 with new code in bundle. Real look screenshots blocked on apollo (no xvfb/Obsidian); offline self-test green. Follow-ups recorded; no plugin sync run.

[2026-12-07T03:13:29Z · bob-cli-va.4--2] PROPOSED FOLLOW-UP: 2026-12-07 verification rerun confirms the known clean-base blockers remain: npm test has the three previously recorded unit failures and expanded editor cursor+scroll at 39.08 ms/op vs 34.5 (same benchmark previously reproduced on clean base at 35.48); docs:check remains 6002 words vs 6000. npm run build completes with generated bundles unchanged. The real screenshot suite stops at spawnSync xvfb-run ENOENT, matching the documented apollo environment block. epic-symbols is clear. Full required gates are therefore not green; bob plugins sync was not run.

## Dependencies

- **Depends on:** [bob-cli-va.3](bob-cli-va.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-va.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-va.4.md) | [bob-cli-va.4](bob-cli-va.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e36818b`](https://github.com/bobs-org/bob-plugins/commit/e36818b27774c452000f5764032ce25f3a2c9f89) | feat(track-card): style numbered track headings | [bob-cli-va.4](bob-cli-va.4.md) | 2026-12-06 21:36:39 EST |
