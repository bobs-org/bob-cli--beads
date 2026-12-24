# Bead: bob-cli-15n.3 — Paint both surfaces in Mac Capture and verify the experience

[Bead Pages](../README.md) / [bob-cli-15n](README.md) / bob-cli-15n.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-15e.w0--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15e.w0.md) · **Assignee:** `bob-cli-15n.3` · **Size:** medium
**Created:** 2026-12-23 22:33:21 EST · **Closed:** 2026-12-24 08:11:16 EST
**Plan:** [202612/capture\_live\_todo\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_live_todo_marks.md)

## Description

mac-paint: Consume both contracts in bob-mac-capture with shared styling, real Bob fixtures, hosted editing and layout tests, visual review, before/after Mac timings, and both monitored CI gates.

## Notes

[2026-12-24T11:49:42Z · bob-cli-15n.3] PAIRED MAC TIMINGS (2026-12-24, 8 GB M1 Mac, warm real vault read-only, private builds and caches). Base = app a9e58662 + bob 7209b3c03, before the epic. Candidate = this phase's app + bob a34896292. Release builds, both bob binaries cross-built with one toolchain. Base and candidate runs alternated. 20 or 40 settled edits per run, 0 missed, including corrections and the last key of bursts. About half the runs were launched over ssh and half through LaunchServices; all are pooled. ms, p50/p95.
APP preview-settled. New task: base 120/153 (n 247), candidate 122/186 (n 245), or 121/149 (n 220) without one 25 s burst when unrelated tmux status tools were starting on the Mac. The cleanest pair, last: base 119/140, candidate 124/145. Edit in a 45-line note: base 128/188, candidate 133/305 (n 84 each; p90 152 for both). 335-line note: base 155/307, candidate 157/358 (n 83, 85). 1014-line note: base 163/351, candidate 171/438 (n 42 each; 167/356 without a second such burst).
WHERE IT GOES. The tails are the bob preview process, which normally takes 13 ms (45 ms on the 1014-line note) and now and then 100-250 ms, in both builds. Without that process: new task base 107/130, candidate 109/136. Step by step the paint costs 2-3 ms: +1.4 ms between parse and preview request, +0.8 ms before the parse, +0.3 ms in it. apply-parse-ui base 0.5/0.5, candidate 0.6/0.7. keystroke-to-paint, new task, one LaunchServices set: base 52/62, candidate 52/85 with the burst in it; ssh set 52/65 and 53/63.
CLI bench_capture -w 2 -r 20, base -> candidate (bytes): parse-plain 7.7/8.9 -> 7.8/8.3 (178 both). parse-typed 30.7/31.6 -> 30.9/32.0 (338 both). parse-after-commit 7.7/8.1 -> 7.8/10.1, p95 +25%; repeated with 60 runs 7.5/8.8 -> 7.9/9.3, +5% (178 both, budget 25). dry-run-plain 10.9/11.9 -> 10.9/11.4 (993 both). dry-run-typed 33.6/36.1 -> 34.6/37.0 (1397 both). dry-run-routed 21.9/23.8 -> 21.8/24.6 (972 both). Example draft: parse 7.7/8.2 -> 7.9/8.9 (236 -> 300), dry-run 10.8/12.0 -> 10.9/11.5 (1080 -> 1177). 25-line draft: parse 8.5/11.5 -> 8.6/9.9 (3574 -> 4947), dry-run 11.6/14.4 -> 11.6/12.3 (5404 -> 7038). Edit in the 1014-line note: parse 7.7/8.6 -> 7.9/8.4 (358 -> 422), dry-run 42.6/43.0 -> 43.7/50.3 (2428 -> 2525).
VERDICT. New tasks meet the 150 ms p95 on a quiet Mac with almost no headroom, in either build. Edits to existing tasks do NOT meet it, and did not before this epic: at 335 lines and up even the median is over. The epic adds 2-3 ms to that.

[2026-12-24T11:49:49Z · bob-cli-15n.3] PROPOSED FOLLOW-UP: Note edits on existing tasks miss the 150 ms preview budget, with or without this epic. On the Mac, base p95 is 188 ms in a 45-line note, 307 ms at 335 lines and 351 ms at 1014 lines. Two causes. (1) capture --dry-run for a note edit grows with the size of the target's note: 12 ms under 100 lines, 33 ms at 335, 45-100 ms at 1000, while about 110 ms of the budget is already spent on the debounces and the parse. (2) Under the app the bob preview process now and then takes 100-250 ms for work that bench_capture times at 13-45 ms without such spikes; look at process priority and launch cost on the 8 GB Mac. The bench has no lane for a note edit in a large note, so nothing guards it.

[2026-12-24T13:06:47Z · bob-cli-15n.3--1] PROPOSED FOLLOW-UP: Check the task diff card in Increase Contrast — in the CI renders live-todo-{note,long,closed}-minimum-contrast-{light,dark}.png the list dashes, backticks and ** marks in the diff card almost vanish, while they read fine in standard contrast. They use NSColor.tertiaryLabelColor (BlockDiffCard.tokenColor), which this phase did not change. Not confirmed on a real screen: the tests force contrast through a private SwiftUI environment value, so first look at the card on a Mac with Increase Contrast on.

[2026-12-24T13:11:16Z · bob-cli-15n.3--2] Landed in bob-mac-capture as 97f43478e2aac65d7aef817a74580a1e5c34f82f, "feat(capture): paint task TODOs in the draft and its preview".
CI. Pre-landing macOS run 51579217889 was green on tree 55bbd97c2997f494348b865aa15802660f823d78, byte-identical to the committed working tree. Scripts/macos-ci-check --landed exited 0 for 97f43478 by matching that same tree to that run. It matched files only: the landed commit's bundle stamp is still checked by master CI run 51591436025, whose macos job was queued (scripts job green) when this bead closed.
TESTS. Portable tests: 4,040 run, 0 failures, 2 skipped. check-scripts and docs-check pass.
TIMINGS (note 1). New tasks p95 145 ms on a quiet Mac against 140 before (186 against 153 over all runs). 335-line notes 358 against 307, so edits to existing tasks miss 150 ms on the base too (PROPOSED FOLLOW-UP, note 2).
VISUAL REVIEW. All 42 live-todo renders from run 51579217889 were reviewed in light, dark and increased contrast beside the agenda renders. The square ticks on the warning pill ring in those renders are an artifact of the cacheDisplay snapshot; a CARenderer drawing on the Mac gives a clean ring. The faint dashes in the diff card under increased contrast are a second PROPOSED FOLLOW-UP (note 3), from color code this phase did not change and not confirmed on a real screen.

## Dependencies

- **Depends on:** [bob-cli-15n.1](bob-cli-15n.1.md) ✓ · ⧖ 2026-12-23
- **Depends on:** [bob-cli-15n.2](bob-cli-15n.2.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15n.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.3.md) | [bob-cli-15n.3](bob-cli-15n.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@97f4347`](https://github.com/bobs-org/bob-mac-capture/commit/97f43478e2aac65d7aef817a74580a1e5c34f82f) | feat(capture): paint task TODOs in the draft and its preview | [bob-cli-15n.3](bob-cli-15n.3.md) | 2026-12-24 08:07:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15n.3--1][1] | Resume the phase after macOS CI: confirm scope, notes and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-15n.3.md

<!-- sase:referenced-by:end -->
