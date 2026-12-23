# Bead: bob-cli-13o — Save a new Snipstop snippet from the capture panel

[Bead Pages](../README.md) / bob-cli-13o

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-13n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-13n.plan.md) · **Assignee:** `bob-cli-13o.land`
**Created:** 2026-12-22 15:37:31 EST · **Closed:** 2026-12-23 17:48:28 EST
**Plan:** [202612/capture\_new\_snippet\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_new_snippet_card.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-15d][2] | The epic that added the card and its docs image |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_new_snippet_card.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15d/README.md

<!-- sase:links:end -->

## Description

In Bob Mac Capture, selecting a phrase and pressing Control-G, T, a trigger, and Return saves it as a Snipstop snippet that works on the next Tab. The chezmoi source is applied, committed, and pushed automatically, and nothing the card did not show is ever published.

## Notes

[2026-12-23T20:33:00Z · bob-cli-13o.land] LANDING REVIEW (land agent, 2026-12-23). All six phases checked against the code in snipstop d9871b0 and bob-mac-capture bf20e51b. snipstop CI is green on d9871b0. The tree of bf20e51b (53aea288) is the one macOS run 51416988615 passed. 146 snippet tests pass on Linux at bf20e51b. NO COMMIT on phase 3 is right: it only installed. No epic symbols.
FOLLOW-UPS: (1) 13o.1 note 1, a missing #[name] target stops Obsidian's catalog: confirmed, caused by this epic, goes into the closing tale. (2) 13o.2 note 2, neighbouring snippets hold as rebase_conflict: filed as bob-cli-15b. (3) 13o.4 note 2, macos-ci-check deadline: declined, fixed by ce274e64 and 800664b4. (4) 13o.4 note 3, copy-sequence flake: already bob-cli-14r, which has this evidence. (5) 13o.5 note 2, protocol.md word cap: declined, fixed upstream (13o.5 note 4). (6) 13o.5 note 3, MeetingNotes flake: +1 on bob-cli-qk. (7) 13o.6 note 2, docs image at 2x: in the closing tale. Also noted on bob-cli-14p that bf20e51b fixed it.
FOUND WHILE INTEGRATING, in the closing tale: Control-F does nothing in the card although 14f946e8 gave it back to the caret, and the footer's one-key fix can edit the draft behind the card.

[2026-12-23T21:16:43Z · bob-cli-13o.land--code] CLOSING TALE, BEFORE THE MACOS CHECK (plan:202612/finish_new_snippet_card.md). The code is
finished but uncommitted in bob-mac-capture, on base bf20e51b.
(1) Control-F moves the caret in both card fields. Control-Shift-F is still swallowed.
testCaptureShortcutsDoNothingBehindTheCard also pressed Control-F, which the plan did not
list; it now presses Control-Shift-F.
(2) applyDiagnosticRewrite refuses while the card or the picker is up, with a test for both.
The recipe-menu test that phase 5 said was missing is added.
(3) A missing #[name] target now says that Obsidian stops updating (SASE: Obsidian recipes).
The status line has 472 points; the two sentences measure 395 and 434 on the Mac. In SASE
scope a missing name of about 10 or more letters is cut at the end; the tooltip and
VoiceOver have all of it.
(4) The docs image was not re-imported. The newest green master run was 76b4b681, because
the run of bf20e51b found no Mac runner. Filed as bob-cli-15d.
PASSED: portable-check (4007 tests, 0 failures, 2 environment skips), check-scripts,
docs-check; on the Mac, the type-check of all four test targets, the release bundle, and the
new key, rewrite, and recipe tests, run there with a small stand-in for XCTest.
REMAINING: Scripts/macos-ci-check on these files, a look at its card images, the commit, and
the close.

[2026-12-23T22:48:28Z · bob-cli-13o.land--1] CLOSED BY plan:202612/finish_new_snippet_card.md, on base bf20e51b of bob-mac-capture.
CHANGED: (1) Control-F moves the caret in both card fields; Control-Shift-F is still swallowed. (2) The footer's one-key fix can no longer edit the draft behind the card or the snippet picker. The missing test that Escape gives a recipe back is added. (3) A #[name] with no target still saves, and the card now says that Obsidian (SASE scope: Obsidian recipes) stops updating until that snippet exists. docs/new-snippets.md says the same.
VERIFIED: Scripts/macos-ci-check passed on the final files, run https://github.com/bobs-org/bob-mac-capture/actions/runs/51440811949 (jobs macos and scripts). In that run's images of the missing-target card, Global and SASE, light, dark, and increased contrast, the sentence is not cut off. On Linux: portable-check (4007 tests, 0 failures, 2 skips), check-scripts, docs-check. The Mac was online; its scratch type-check and release bundle passed.
KNOWN LIMIT: in SASE scope a missing name of about 10 or more letters is cut at the end of the line. The tooltip and VoiceOver have all of it.
FOLLOW-UPS: triaged in landing review note 1 (bob-cli-15b filed, bob-cli-qk corroborated, bob-cli-14p noted as fixed).
DOCS IMAGE: not re-imported, because no master run from bf20e51b or newer was green. Filed as bob-cli-15d.
STILL OWED: (1) timings from Bryan's running app, once a build with the card is installed: Scripts/capture-perf-report --last 4h snippet-card-open snippet-card-check snippet-card-save snippet-publish snippet-picker-open snippet-catalog-refresh keystroke-to-paint. (2) The first real push to GitHub, which is Bryan's own first save by design.
No epic symbols. Neither repo has a just symvision recipe.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-13o.1](bob-cli-13o.1.md) | Make snipstop add and edit safe for a GUI caller | ✓ closed | medium | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.2](bob-cli-13o.2.md) | Add the guarded snipstop publish command | ✓ closed | medium | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.3](bob-cli-13o.3.md) | Install the new snipstop on athena, apollo, and the Mac | ✓ closed | small | 2026-12-22 | 1 | 0 |
| [bob-cli-13o.4](bob-cli-13o.4.md) | Capture-side snipstop client, card state, and verified refresh | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13o.5](bob-cli-13o.5.md) | The New snippet card, Control-G T, receipts, and publishing | ✓ closed | medium | 2026-12-22 | 1 | 1 |
| [bob-cli-13o.6](bob-cli-13o.6.md) | Edit an existing snippet, create from the picker, docs, and acceptance | ✓ closed | medium | 2026-12-22 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-13o: Save a new Snipstop snippet from the capture panel [closed]"]
    n1["bob-cli-13o.1: Make snipstop add and edit safe for a GUI caller [closed]"]
    n2["bob-cli-13o.2: Add the guarded snipstop publish command [closed]"]
    n3["bob-cli-13o.3: Install the new snipstop on athena, apollo, and the Mac [closed]"]
    n4["bob-cli-13o.4: Capture-side snipstop client, card state, and verified refresh [closed]"]
    n5["bob-cli-13o.5: The New snippet card, Control-G T, receipts, and publishing [closed]"]
    n6["bob-cli-13o.6: Edit an existing snippet, create from the picker, docs, and acceptance [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n6
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-13o.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.1.md) | [bob-cli-13o.1](bob-cli-13o.1.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.2.md) | [bob-cli-13o.2](bob-cli-13o.2.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13o.3/README.md) | [bob-cli-13o.3](bob-cli-13o.3.md) | 0 |
| [bbugyi200.athena.bob-cli-13o.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.4.md) | [bob-cli-13o.4](bob-cli-13o.4.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.5.md) | [bob-cli-13o.5](bob-cli-13o.5.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.6.md) | [bob-cli-13o.6](bob-cli-13o.6.md) | 1 |
| [bbugyi200.athena.bob-cli-13o.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.land.md) | [bob-cli-13o](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@16adfdc`](https://github.com/bobs-org/bob-mac-capture/commit/16adfdce994c1dde6098d93aa49d33ed4587eff3) | feat(snippets): add the client and card state for saving snippets | [bob-cli-13o.4](bob-cli-13o.4.md) | 2026-12-23 03:59:41 EST |
| bob-mac-capture | [`bob-mac-capture@3373c73`](https://github.com/bobs-org/bob-mac-capture/commit/3373c733d9f30c1eb081ce301362923820740f51) | feat(capture): save a new snippet from the capture panel | [bob-cli-13o.5](bob-cli-13o.5.md) | 2026-12-23 09:04:30 EST |
| bob-mac-capture | [`bob-mac-capture@bf20e51`](https://github.com/bobs-org/bob-mac-capture/commit/bf20e51b0c3fbeaf2ff21431b762aea47c5013ea) | feat(capture): edit snippets and create them from the picker | [bob-cli-13o.6](bob-cli-13o.6.md) | 2026-12-23 15:18:15 EST |
| bob-mac-capture | [`bob-mac-capture@ac3dff8`](https://github.com/bobs-org/bob-mac-capture/commit/ac3dff8e5b7825785589262dce348f7d07976eee) | fix(capture): finish the New snippet card | [bob-cli-13o](README.md) | 2026-12-23 17:49:40 EST |
| bob-cli--plans | [`bob-cli--plans@faeb718`](https://github.com/bobs-org/bob-cli--plans/commit/faeb718a3a3392cc709721e95c5fb5e66ddfcd4a) | chore(plans): mark the New snippet card epic plan done | [bob-cli-13o](README.md) | 2026-12-23 17:50:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-13m.1.land][1] | Check whether this epic already owns the flaky copy-sequence test | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13m.1.land/README.md

<!-- sase:referenced-by:end -->
