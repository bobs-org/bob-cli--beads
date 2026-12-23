# Bead: bob-cli-13o.6 — Edit an existing snippet, create from the picker, docs, and acceptance

[Bead Pages](../README.md) / [bob-cli-13o](README.md) / bob-cli-13o.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.6` · **Size:** medium
**Created:** 2026-12-22 15:37:34 EST · **Closed:** 2026-12-23 15:22:16 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

## Description

mac-edit-and-picker: in bob-mac-capture, add Command-E editing, the picker's create row and Command-N, the Settings publish row, docs and images, and the Mac latency and acceptance checks.

## Notes

[2026-12-23T15:05:03Z · bob-cli-13o.6] ACCEPTANCE AND LATENCY (before landing):
(1) All four acceptance steps passed on the Mac with the real card, snipstop, chezmoi and git, in a throwaway home with a local bare remote. No test snippet touched the real dotfiles. Offline save: the trigger worked at once, the receipt offered Retry, and the next save pushed both. Editing q kept direct_tab and description. Every commit held only snippets.yml while another edited file stayed uncommitted.
(2) Latency, old tree (3373c733) against this phase, release builds, offscreen panel, copy of the real 223-snippet catalog, three alternating runs each. Budgets held: key to keyboard in the card p95 54-78 ms (budget 100, goal 16 not met); typing in the card p95 8-11 ms (budget 16); picker span p95 under 0.5 ms, key to filter p95 67-116 ms, old tree 71-82 ms. No regression: snippet-catalog-refresh p50 26.6 vs 26.5 ms; keystroke-to-paint p50 60-162 vs 102-151 ms, which follows the Mac's load. snippet-card-check p50 35 ms, snippet-card-save p50 about 130 ms, snippet-publish p50 about 0.5 s to a local remote.
(3) FIXED ON THE WAY: capture-perf-report paired begin and end rows by thread, so async spans (check, publish, parse) were mispaired, up to a false 22 s. Each interval now has its own signpost ID and the report pairs by it.
OWED: the same spans from Bryan's running app. It is still 816e2bfd, which has no card. Before numbers from it, 2026-12-23 from 09:01: keystroke-to-paint n=256, p50 30.55, p95 73.61 ms; no samples of snippet-picker-open or snippet-catalog-refresh. After installing: Scripts/capture-perf-report --last 4h snippet-card-open snippet-card-check snippet-card-save snippet-publish snippet-picker-open snippet-catalog-refresh keystroke-to-paint

[2026-12-23T15:05:10Z · bob-cli-13o.6] PROPOSED FOLLOW-UP: Re-import the New snippet docs image at 2x — docs/images/new-snippet-card*.png in bob-mac-capture came from a CI run whose hosted renders used the runner's 1x display (560x238). This phase makes writeHosted draw at scale 2, so once its master CI run passes, just docs-media brings in the sharp 1120x476 image.

[2026-12-23T17:23:35Z · bob-cli-13o.6] RESUMED: the earlier run of this phase ended before its pre-landing macOS CI check ever ran, so nothing had landed. Its finished work now sits on master 14f946e8 with no conflicts, uncommitted in the bob-mac-capture checkout of this run. Rechecked there: 3994 Linux tests with 0 failures and 2 environment skips, script tests, lint, docs-check (keyboard.md trimmed to stay under its 6000-word cap), and on the Mac the release bundle and the type-check of all four test targets. Acceptance and latency from note 1 were measured on base 3373c733 and not repeated. Remaining: macos-ci-check, a look at its images, the commit, macos-ci-check --landed, close.

[2026-12-23T19:16:59Z · bob-cli-13o.6--1] PRE-LANDING CHECK 1 PASSED, ONE MORE NEEDED: macos-ci-check passed on base 14f946e8 (run 51393817826). Its images were reviewed: the card is 1120x476 in every state, and the picker New snippet row, receipts, and Settings row are aligned with no bad clipping. Master then moved to 76b4b681 (Gmail pills); the work rebased onto it with no conflicts and the gate accepted that exact rebase. The two word additions together put protocol.md at 6001 words (cap 6000), so protocol.md and keyboard.md were trimmed; neither now adds words over master. That edit makes a normal check necessary (docs/develop/ci.md, Keeping a pass after a rebase). On the rebased code: 4007 Linux tests, 0 failures, 2 environment skips; script tests, lint, and the full docs-check pass. Still uncommitted. Remaining: macos-ci-check on the final files, commit, --landed, close.

[2026-12-23T20:11:11Z · bob-cli-13o.6--2] PRE-LANDING CHECK 2 PASSED: macos-ci-check passed on the final files (run 51416988615, base 76b4b681, every required job and step ok), and origin/master had not moved when they were declared for commit. Remaining: macos-ci-check --landed on the pushed commit, then close. Timings from Bryan's running app are still owed (note 1).

[2026-12-23T20:22:16Z · bob-cli-13o.6--3] LANDED: bob-mac-capture bf20e51b is on origin/master (feat(capture): edit snippets and create them from the picker). macos-ci-check --landed passed on that commit because its exact files (tree 53aea288) already passed the full macOS check in run 51416988615. That match does not cover the landed commit's bundle stamp; master's own run 51428952096 checks it, and its macos job was still queued at close. Acceptance, latency and the image review are in notes 1 and 4 and were not repeated.
STILL OWED: timings from Bryan's running app, after a build with the snippet card is installed (command in note 1).
FOLLOW-UP: note 2 stands. The sharp New snippet docs image needs a green master run, then just docs-media.

## Dependencies

- **Depends on:** [bob-cli-13o.3](bob-cli-13o.3.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13o.5](bob-cli-13o.5.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.6.md) | [bob-cli-13o.6](bob-cli-13o.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@bf20e51`](https://github.com/bobs-org/bob-mac-capture/commit/bf20e51b0c3fbeaf2ff21431b762aea47c5013ea) | feat(capture): edit snippets and create them from the picker | [bob-cli-13o.6](bob-cli-13o.6.md) | 2026-12-23 15:18:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13o.6--2][1] | Finish landing the snippet edit and picker phase; need notes and acceptance | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.6.md

<!-- sase:referenced-by:end -->
