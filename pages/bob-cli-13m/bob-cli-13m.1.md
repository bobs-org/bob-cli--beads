# Bead: bob-cli-13m.1 — Capture clip modifiers: \`%c!\` files the clip, \`%c\*\` expands it now

[Bead Pages](../README.md) / [bob-cli-13m](README.md) / bob-cli-13m.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13m--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13m.md) · **Assignee:** `bob-cli-13m.1.land`
**Created:** 2026-12-22 14:48:43 EST · **Closed:** 2026-12-23 10:10:53 EST
**Plan:** [202612/capture\_clip\_modifiers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_clip_modifiers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_modifiers.md

<!-- sase:links:end -->

## Description

In a capture draft, `%c!` saves clipboard text as a linked file. Typing `%c*` puts the clip in the draft at once, so copying again leaves earlier items intact.

## Notes

[2026-12-23T12:40:19Z · bob-cli-13b.land] DISCOVERED ISSUE, repaired in the bob-cli-13b landing edits. The 8e0b92f7 clip additions immediately after 20db131b brought docs/keyboard.md to 6,001 words and docs/protocol.md to 6,002 on merged master. I tightened the Peek and Go To wording and verified the combined docs-check passes all gates on these files. Keep both feature changes. No separate fix requested.

[2026-12-23T15:10:46Z · bob-cli-13m.1.land] LAND TRIAGE. Filed: bob-cli-14o (bench_capture vault check; 13m.1.1 note 2 and 13m.1.3 note 2 share one fix), bob-cli-14p (capture-perf-report async spans; 13m.1.6 note 1, reproduced on a synthetic log), bob-cli-14q (install_ui ETA test; 13m.1.4 note 1, narrowed: it fails only when CARGO_TARGET_DIR holds a local-install build, not whenever it is set), bob-cli-14r (flaky copy-sequence test; 13m.1.6 note 2). Noted on active epic bob-cli-8b instead of filing: capture-templates save accepts a live %c (13m.1.1 note 3, 13m.1.5 note 1), because 8b.2 added the check that misses it. Declined as already resolved, docs-check passes at e56547d7a: capture-syntax.md word cap (13m.1.1 note 1), /task-todos links (13m.1.4 note 2), configuration.md word cap (13m.1.5 note 2).

[2026-12-23T15:10:53Z · bob-cli-13m.1.land] Verified all seven phases against the plan and its decisions (fenced file bodies, decision recorded, old record superseded in part) by reading the source, the commits, and every child note; the 13m.1.3 handoff items are done. No NO COMMIT notes and no epic symbols.

Land test on a release build, scratch vault, scripted clipboard: text expanded to bullets, a screenshot became a saved clip, and %c! filed command output; one capture kept all three. Replacing the screenshot refused with clip_pin_unavailable and wrote nothing. An unexpanded star refused without reading the clipboard.

Integration fix, in this landing's commit: grammar 58 (answered questions, 9425a709c) landed after %c*. In a draft that also answers a question, %c* saved short text as a clip instead of writing bullets, and inside an answer it gave a different reason than %c. Both now match; two tests in tests/cli/question_drafts.rs cover it. Keystroke lanes are level with the installed 2152ba174 build over 100 runs: rewrite-clip-now p50/p95 18.8/21.1 ms, % menu 11.7/13.8 ms. Other later commits (TODO confirmation, draft task links, the Mac recipe menu and snippet card) needed no change.

Checks on the final tree: fmt, clippy, 5,708 cli, 11,079 lib and 989 other tests, doctests, docs-check. check-scripts passed at 82b9cd186 with CARGO_TARGET_DIR unset; no script changed since. bob-mac-capture is unchanged by this landing; CI run 51338484205 passed on 816e2bfd, which contains both Mac phases. Follow-up triage is in the note above.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13m.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md) | [bob-cli-13m.1](bob-cli-13m.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ac4fb25`](https://github.com/bobs-org/bob-cli/commit/ac4fb25e2e14e89260ce2ac796e767caf50454fa) | fix(capture): expand \`%c\*\` as usual in a draft that answers a question | [bob-cli-13m.1](bob-cli-13m.1.md) | 2026-12-23 10:12:10 EST |
| bob-cli--plans | [`bob-cli--plans@7b1ebf9`](https://github.com/bobs-org/bob-cli--plans/commit/7b1ebf9ad5e771940193c4abbbb9eba33d182f22) | docs(plans): mark the capture clip modifiers plan done | [bob-cli-13m.1](bob-cli-13m.1.md) | 2026-12-23 10:12:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13b.land][1] | Verify whether combined 8e0b92f7 and 20db131b page budget failures have an owner | 1 |
| read-by | [agent:bob-cli-13m.1.1][2] | epic context | 1 |
| read-by | [agent:bob-cli-13m.1.7][3] | Epic status and notes of prior phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.7/README.md

<!-- sase:referenced-by:end -->
