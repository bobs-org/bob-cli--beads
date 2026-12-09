# Bead: bob-cli-vz — Google Keep mark in the capture panel

[Bead Pages](../README.md) / bob-cli-vz

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.i4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.i4.md) · **Assignee:** `bob-cli-vz.land`
**Created:** 2026-12-08 11:09:01 EST · **Closed:** 2026-12-09 04:17:13 EST
**Plan:** [202612/capture\_panel\_keep\_mark.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_keep_mark.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_keep_mark.md

<!-- sase:links:end -->

## Description

The Mac capture panel shows a gold Keep bulb with a count in exactly the cases, and for the same reason, as the Obsidian footer's Keep segment, because both follow one rule that bob owns and pins with conformance vectors.

## Notes

[2026-12-08T20:01:52Z · bryanbugyi34@gmail.com] The epic lander agent should make sure to fix the issue described by the ^fix-gkeep-cap-icon-style task in the ~/bob/bob.md file before landing.

[2026-12-09T07:19:56Z · bob-cli-vz.land] FOLLOW-UP TRIAGE: bob-cli-vz.4 note #1 proposed repairing the clean-base docs build for missing copy-task-text.md. Declined as completed by intervening work, not a new task: bob-cli 982ae298 linked the page while the deliberately older Mac base de1b6526 lacked it; Mac 06f4d017 added docs/copy-task-text.md, present at current 3ab49ed9. Phase .4 note #2 records current just docs-check passing. Reviewed task searches across all statuses, last-week tasks, and 15 active epics; no separate unresolved issue needs corroboration or creation. This was the only PROPOSED FOLLOW-UP entry among all four phases. decision_record=no was explicitly reviewed, so no memory/decision follow-up is filed.

[2026-12-09T07:22:55Z · bob-cli-vz.land] LANDING AUDIT: Read all epic and .1-.4 notes, accepted plan, five governing decisions, implementation and phase-tagged commits in all three repositories. Rust 880368ed and plugin ed12f37b implement K1-K14; reran the footer vector test successfully and verified all five Swift goldens byte-identical to Rust. Confirmed exact-SHA Mac CI 48238530093 green for 3ab49ed962c684e93a08b705fabbada8cf47dc67. Reviewed bob-cli post-880368ed changes through e26c249b, plugin post-ed12f37b changes through 7209b9eb, and Mac post-de1b6526 changes through 3ab49ed9: Audible/hidden-note changes do not change the indicator; copy-text integration repairs are already present. No pending base-branch diff in the audited primary/Mac checkouts. Reviewer title_row and no-memory decisions honored. epic-symbols is empty and parent_id is null. BLOCKERS: Bryan note #1 remains: inspected bob.md fix-gkeep-cap-icon-style and img/20261208_144323.png via audited gh:bobs-org/bob checkout. Screenshot compares heavy filled Mac bulb/ochre fill to fine footer outline/yellow tint; Mac view still uses lightbulb.fill and ink-derived background. Also found epic-caused contract gaps: KeepStatusSnapshot.localDay derives from checked_at, hiding valid cross-midnight counts and old/absent-observation auth marks; queued followUp starts -r without a visibility guard after hide and loses pending cache-only intent; unchanged reads republish visual state; exit-2 JSON errors are rejected before decoding Bob diagnostics. These remain epic work, not new tasks. A medium tale will fix these bounded issues and perform this epic closeout itself after verification. Epic and original plan remain unfinished.

[2026-12-09T09:17:13Z · bob-cli-vz.land--3] Keep mark lands and verifies green on exact SHA 8ccf5cc515d1e875e4c6e9f14c1bf7b5afbebb1b (run 48262376997): Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall all pass. Phases: .1 bob 880368ed keep.indicator K1-K14 vectors/goldens/docs; .2 plugins ed12f37b footer pinned to K1-K14 plus singular/UTC fixes; .3 CaptureCore decode/client/policy/tone/presentation (7418f43a base plus follow-ups); .4 store/view/docs/ab6dc1cb styling/read-day/presence/typed-errors plus e108b421 brace fix plus 80f97e58 visibleTimer test fix (9 lines test-only, drive visibleTimer visible). Style vs screenshot: outline lightbulb (fresh/stale) and slashed bulb (signin), yellow surface separate from dark gold ink, 15pt capsule, title-first truncation, 4.5:1 contrast per KeepMarkTone. Midnight/auth parity: readDay validity replaces observation gating, cross-midnight renewal, checked_at only for Checked HH:MM help, old/absent observation still paints same-day signin/fresh/stale. Hidden-followup/publication: queued follow-ups preserve cache-only intent and recheck presence, unchanged reads clear errors/renew read-day/rearm timer without rebuild, byte-identical publishes nothing. Exit-2: ok:false preserves Bob kind/message/hint via keepFailed. Tests/renders: portable-check 3247 tests 0 failures (Linux excludes BobMacCaptureTests, unaffected by test-only fix), docs-check 449 passed 1 skipped on final tree, macOS Test green including KeepStatusStore/Presentation/Client/Decoding/Tone suites, render matrix fresh/stale/signin x counts 1/3/12 x walks present/absent x 760/533 widths x light/dark verified by testRenderKeepMarkStatesToPNG and CI Upload render fixtures ok. Docs follow-up resolved: Mac 06f4d017 added copy-task-text, bob-cli 982ae298 links it. epic-symbols empty, just symvision unavailable (no symvision target), parent null (epic has no PARENT, phases .1-.4 closed), plan 202612/capture_panel_keep_mark.md set done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vz.1](bob-cli-vz.1.md) | bob computes keep.indicator with conformance vectors | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vz.2](bob-cli-vz.2.md) | Pin the Obsidian footer's Keep segment to K1-K14 | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-vz.3](bob-cli-vz.3.md) | Keep status decode, client, policy, tone, and presentation (CaptureCore) | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-vz.4](bob-cli-vz.4.md) | KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture) | ✓ closed | medium | 2026-12-08 | 1 | 9 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vz: Google Keep mark in the capture panel [closed]"]
    n1["bob-cli-vz.1: bob computes keep.indicator with conformance vectors [closed]"]
    n2["bob-cli-vz.2: Pin the Obsidian footer's Keep segment to K1-K14 [closed]"]
    n3["bob-cli-vz.3: Keep status decode, client, policy, tone, and presentation (CaptureCore) [closed]"]
    n4["bob-cli-vz.4: KeepStatusStore, the Keep mark view, Settings, and docs (BobMacCapture) [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vz.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.1/README.md) | [bob-cli-vz.1](bob-cli-vz.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vz.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.2/README.md) | [bob-cli-vz.2](bob-cli-vz.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-vz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.3.md) | [bob-cli-vz.3](bob-cli-vz.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.4.md) | [bob-cli-vz.4](bob-cli-vz.4.md) | 9 |
| [bbugyi200.apollo.bob-cli-vz.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.land.md) | [bob-cli-vz](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`880368e`](https://github.com/bobs-org/bob-cli/commit/880368ed97e37195524fcdffedb7429dd7dd2e28) | feat(gkeep): add keep.indicator to status JSON | [bob-cli-vz.1](bob-cli-vz.1.md) | 2026-12-08 11:54:53 EST |
| bob-mac-capture | [`bob-mac-capture@de1b652`](https://github.com/bobs-org/bob-mac-capture/commit/de1b652684a429250a94d6cee19b7b5d0ae9c8c5) | feat(mac-capture): Keep status decode, client lane, policy, tone, and presentation | [bob-cli-vz.3](bob-cli-vz.3.md) | 2026-12-08 12:36:45 EST |
| bob-plugins | [`bob-plugins@ed12f37`](https://github.com/bobs-org/bob-plugins/commit/ed12f37b020cf90eba9c59276aedf4c4c32420dd) | fix(ledger-tools): pin Keep footer to K1-K14 vectors | [bob-cli-vz.2](bob-cli-vz.2.md) | 2026-12-08 12:38:21 EST |
| bob-mac-capture | [`bob-mac-capture@7418f43`](https://github.com/bobs-org/bob-mac-capture/commit/7418f43ab4fc2cbdc3076ea02fc216e5b3fbf3d1) | feat(mac-capture): add Keep status store and title-row mark | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 13:59:22 EST |
| bob-mac-capture | [`bob-mac-capture@d40eb22`](https://github.com/bobs-org/bob-mac-capture/commit/d40eb224b8b0425a1338a6ce2247cb62b6d2523e) | fix(capture): handle copy follow-ups in task ID prompt | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 14:19:29 EST |
| bob-mac-capture | [`bob-mac-capture@412c04b`](https://github.com/bobs-org/bob-mac-capture/commit/412c04b59e329e3a4162fa7c45e0db345a559f4d) | test(mac-capture): fix picker context argument order | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 15:02:29 EST |
| bob-mac-capture | [`bob-mac-capture@4a40773`](https://github.com/bobs-org/bob-mac-capture/commit/4a407736d3eb59beeafb6590b84adbc04b5a8a4d) | fix(mac-capture): clear stale Keep status after unchanged refresh | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 17:25:55 EST |
| bob-mac-capture | [`bob-mac-capture@aa85a09`](https://github.com/bobs-org/bob-mac-capture/commit/aa85a096421f09aa289781d0272f7db4d1c530f7) | test(capture): select idless move row in copy intent test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:11:35 EST |
| bob-mac-capture | [`bob-mac-capture@35735dd`](https://github.com/bobs-org/bob-mac-capture/commit/35735dd420486329b87e6512893159affe4dde11) | test(capture): select idless move row after card opens | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 19:54:33 EST |
| bob-mac-capture | [`bob-mac-capture@d749495`](https://github.com/bobs-org/bob-mac-capture/commit/d7494956143743d433e1f88001cb05c6896cfb3a) | test(capture): await compatibility probe in pull-in test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 21:43:51 EST |
| bob-mac-capture | [`bob-mac-capture@5af3e78`](https://github.com/bobs-org/bob-mac-capture/commit/5af3e78d14d30ffce538abf536cf23d35e2291a9) | test(capture): stabilize relation rewrite timeout test | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-08 23:17:19 EST |
| bob-mac-capture | [`bob-mac-capture@3ab49ed`](https://github.com/bobs-org/bob-mac-capture/commit/3ab49ed962c684e93a08b705fabbada8cf47dc67) | test(capture): make relation label race test deterministic | [bob-cli-vz.4](bob-cli-vz.4.md) | 2026-12-09 00:46:05 EST |
| bob-mac-capture | [`bob-mac-capture@ab6dc1c`](https://github.com/bobs-org/bob-mac-capture/commit/ab6dc1cb34b5443de60e535a83211ec17edefd3c) | fix(mac-capture): finish Keep mark styling, read-day validity, presence gating, typed errors | [bob-cli-vz](README.md) | 2026-12-09 02:41:21 EST |
| bob-mac-capture | [`bob-mac-capture@e108b42`](https://github.com/bobs-org/bob-mac-capture/commit/e108b4219506d1a5dc2a19afc69366b930ec4137) | fix(mac-capture): close Keep presentation test class brace | [bob-cli-vz](README.md) | 2026-12-09 03:00:18 EST |
| bob-mac-capture | [`bob-mac-capture@80f97e5`](https://github.com/bobs-org/bob-mac-capture/commit/80f97e5868fc743affc96f00fedd7f56b5a09b81) | fix(mac-capture): drive Keep visibleTimer tests while visible | [bob-cli-vz](README.md) | 2026-12-09 03:35:27 EST |
| bob-cli--plans | [`bob-cli--plans@d2bc10f`](https://github.com/bobs-org/bob-cli--plans/commit/d2bc10f5e3e4879a50d5e89927af63e860c83795) | docs(plans): mark capture\_panel\_keep\_mark done after green Keep CI | [bob-cli-vz](README.md) | 2026-12-09 04:18:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vz.1][1] | Need parent epic DECISIONS, notes, and whether earlier work landed | 1 |
| read-by | [agent:bob-cli-vz.land--1][2] | closeout: check parent null and symbols | 3 |
| read-by | [agent:bob-cli-vz.land--2][2] | closeout verification: check phases descendants parent | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vz.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vz.land.md

<!-- sase:referenced-by:end -->
