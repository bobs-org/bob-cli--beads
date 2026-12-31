# Bead: bob-cli-1ar.1.1 — bob capture-split takes one item off a draft

[Bead Pages](../README.md) / [bob-cli-1ar.1](bob-cli-1ar.1.md) / bob-cli-1ar.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ar--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ar.md) · **Assignee:** `bob-cli-1ar.1.1` · **Size:** medium
**Created:** 2026-12-30 01:31:31 EST · **Closed:** 2026-12-30 11:32:01 EST
**Plan:** [202612/capture\_one\_item.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_one_item.md)

## Previously Closed

> ↺ Closed 2026-12-30T12:57:24Z · done
>
> (none)
>
> Reopened 2026-12-30T14:19:15Z by `sase bead open`

## Description

split-command: add the read-only bob capture-split command, which finds the item at a byte offset, returns that item and the remaining draft as two standalone drafts, and refuses when either would change meaning.

## Notes

[2026-12-30T12:57:05Z · bob-cli-1ar.1.1] PROPOSED FOLLOW-UP: capture_pomodoros_agenda::september_shaped_vault_finishes_fast (250 ms wall-clock limit) fails under the full 16-thread check — already tracked by bob-cli-gz. It took 273 ms in a full lib run here and failed that run; alone it passes 6/6, and all 11,736 lib tests pass at 8 threads. A release A/B of the agenda lane matches the base, so this phase did not slow it.

[2026-12-30T12:57:13Z · bob-cli-1ar.1.1] For the Mac phases: (1) split_order also refuses when an item above changes a task this one names, or when one pulls tasks from the note the other files into, not only for Pomodoro changes. (2) Usage errors exit 2 with only ok and error; refusals exit 1 with code and message. (3) With one item, rest is null and text/cursor are the whole input, but item.range is still the item alone. (4) Items sent in turn can sit in another order in a note than a whole-draft capture; their content was the same in the random vault comparisons, except one draft where finishing a task later in the same draft left an extra backlink and ID.

[2026-12-30T12:57:24Z · bob-cli-1ar.1.1] bob capture-split landed read-only with grammar 65 unchanged. Verified: fmt and clippy pass; every test target passes except the lib target, where the known load flake bob-cli-gz (september_shaped_vault, 250 ms limit) failed at 16 threads, so sase tool run check exited 101 twice; the same lib binary passes 11,736/11,736 at 8 threads. just docs-check passed; after a last wording edit to json-capture.md only docs lint was rerun, and it passes. Tests cover each table row and refusal, CRLF, Unicode, SASE fences, a property test, and first-item-then-rest against a whole capture in temp vaults. Extra random vault comparisons: about 1,130 splits, 1 difference (an extra backlink and ID when a later item finishes the same task). Keystroke lanes did not move against a control (largest p95 rise 10%, control the same); split p50 is 19-50 ms, recorded in capture-performance.md.

[2026-12-30T14:16:11Z · bob-cli-1ar.1.1] CLOSED-BEAD LAUNCH: agent bob-cli-1ar.1.1 launched against this closed bead; status left closed.
Launch submitted 2026-12-30T13:54:05.628028Z; run 20261230085409.
Prior close: 2026-12-30T12:57:24Z · done.

[2026-12-30T16:15:30Z · bob-cli-1ar.1.1] PROPOSED FOLLOW-UP: Reproduce the extra backlink and ID reported in note #3 when a later capture finishes the same task — the original random draft was not recorded. Fresh fixed-time comparisons with &work:ship, ~work:ship, *work:ship, a wikilink or a note followed by !work:ship agreed. The split compares parse intent, not final vault state.

[2026-12-30T16:32:01Z · bob-cli-1ar.1.1] Recovered the unlanded split-command work from 8ef85a579, kept grammar 66 and the shared parser policies, and verified typed parse comparisons, byte preservation, refusal cases, and first-then-rest behavior in temporary vaults. RUST_TEST_THREADS=8 sase tool run check passed (eb00a7544b517d39729c7d622a8a2583, 18,976 passed and 6 ignored). just docs-gen and just docs-check passed, including 450 docs tests. Ran ten benchmark lanes and timed the new split in isolated vaults. The performance guide distinguishes the previous release A/B from this debug build. Confirmed the overlapping upstream guide edits merge cleanly. No epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-1ar.1.2](bob-cli-1ar.1.2.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ar.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.1/README.md) | [bob-cli-1ar.1.1](bob-cli-1ar.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`18778a7`](https://github.com/bobs-org/bob-cli/commit/18778a709e5e5302ff134d30138d1001eee62411) | feat(capture): split the item at the caret from a bulk draft | [bob-cli-1ar.1.1](bob-cli-1ar.1.1.md) | 2026-12-30 11:33:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ar.1.1][1] | Check the reopened phase's verification criteria and previous evidence | 4 |
| read-by | [agent:bob-cli-1ar.1.5][2] | Check completed sibling phase notes and commits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ar.1.5/README.md

<!-- sase:referenced-by:end -->
