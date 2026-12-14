# Bead: bob-cli-xt — Prose Snapshots: keep the text first, then print a reading copy

[Bead Pages](../README.md) / bob-cli-xt

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6m.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6m.plan.md) · **Assignee:** `bob-cli-xt.land`
**Created:** 2026-12-13 20:24:13 EST · **Closed:** 2026-12-14 13:21:02 EST
**Plan:** [202612/prose\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/prose_snapshots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/prose_snapshots.md

<!-- sase:links:end -->

## Description

One gesture on a prose note keeps its exact text as a version that can never change, then prints a Highlights PDF from that text and files a reading task. Keeping only the text is an equally visible second choice. Every version, including the three Bryan already made by hand, is listed, readable and comparable from a Snapshots cabinet on the Prose Card, and bob never writes a byte into the note.

## Notes

[2026-12-14T13:44:23Z · ir--code] DISCOVERED ISSUE: bob-plugins `npm test` fails on master d61306de (reproduced on an untouched worktree, then walked over the last 45 commits; every file below passes at 7f879b37). Three tests fail from a8e1ae05 (xt.7, typed Prose property editor): test-ledger-tools-ref-reparent.cjs 'one lifecycle catalog probe confirms reparent beside both contracts' and 'a pre-reparent binary re-probes only to the bound...' now get 'probing' where they expect 'confirmed', and test-navigation-notebook-gestures.cjs 'parentRuleKindOf mirrors bob's note classification' gets 'prose' where it expects 'other'. One fails from 00fe1dd7 (Changes since / Changes in): test-plugin-bundle-budgets.cjs reports bob-articles 134465 bytes over its 118172 ceiling and bob-project-tasks 9760 over 9074. test-prose-field-roles.cjs also fails at d61306de on bob-ledger-tools/src/241ts-plugin-snapshot-sheet.js:149, a text control with no bob-text role. Impact: the test gate is red for every bob-plugins change. Found while implementing plan:202612/successor_cancel_reason_layout.md; not caused by it.

[2026-12-14T16:27:15Z · bob-cli-xt.land] LANDING MISTAKE by bob-cli-xt.land, 2026-12-14 11:24-11:26 EST. While timing previews I ran
`bob ref create sase_blog_contents -f -n` seven times on the LIVE vault, taking `-n` for dry run.
It is `--no-audio`; dry run is `-d`. Every run wrote. Exactly what it made, all pushed and synced
to every host (15 commits, vault ae895f50a..62c7b0d23; parent 0e9e07e9e):
- prose version v5 `2026-12-14_1124--c2e5f9a402d0` of sase_blog_contents (mode reading). The plan
  left the first new version of the post for Bryan to make.
- seven reading copies of that same text: ref/notes/sase_blog_contents_261214.md and __v2..__v7.md,
  their lib/notes PDFs, and their .bob/ref-sources/notes entries (all end in --06a482ce6baa).
- seven open reading tasks in sase_blog.md, ^ref-sase-blog-contents-261214 and -v2..-v7.
The post's own bytes did not change, and the diff from the parent commit holds nothing else.
Nothing is cleaned up yet: removing synced vault files is Bryan's call, and the lander's tale asks.

[2026-12-14T16:33:18Z · bob-cli-xt.land] LANDING REVIEW (bob-cli-xt.land, 2026-12-14). Not complete yet. Two parts of the approved plan don't
hold and one required test is missing, so a lander tale finishes them and closes this epic.

REMAINING
- Two processes can file two reading tasks for one version without -a. finish_reading_copy checks
  for an existing copy before it takes the per-version lock and never after. Reproduced on a scratch
  vault: post_261214 and post_261214__v2 were both filed. The plan promises at most one, and the
  only two-process test covers -m.
- The Snapshot sheet's numbers miss their 300 ms budget on a real library. With changed text, the
  default preview takes a median of 1291 ms on a clone of the live vault (1383 ms on the live vault
  itself). One full library index, about 550 ms, only finds the sticky parent. A second, about
  500 ms, only names a copy the preview never reports. The e2e's 73 ms comes from a near-empty vault.
- No test covers a store read-back that doesn't match.
- The live vault needs Bryan's answer on my mistake, described in the previous note.

VERIFIED
- All 11 phases and their notes, the 8 bob-cli commits and the bob-plugins commits, read against the
  plan. The two authorized glossary edits and two new memory records are in, with generated docs.
- Note #1 is fixed: bob-plugins `npm test` passes on 0e7a99df, 12,151 unit and 48 perf tests.
- scripts/obsidian-prose-snapshots-e2e.cjs passes 33/33 on that head, after the later Beats and
  freshness work. bob-cli `just docs-check` passes.
- Later commits in both repos need no change for snapshots.
- v1 to v4 of the post are on athena, apollo and the Mac, and v1 to v3 name the planned git commits.
- A default snapshot is about 75 ms slower than `bob ref create` in a small scratch vault. That is
  not yet shown on a vault-sized library.
- No --epic-symbol entries.

FOLLOW-UP TRIAGE
- xt.4 #1, json-outputs.md at its word cap: duplicate of bob-cli-s2. Added a +1; it is at 5994/6000.
- xt.10 #1, cover Tab through the version views in the e2e: declined, already done by 42810051.
- xt.11 #2, settled reads for other single-note commands: filed as bob-cli-y4.
- xt.11 #3, a second same-day print replaces a queued PDF: filed as bob-cli-y5. The plan pins naming
  to `bob ref create -f`, so a change is a new design choice.

[2026-12-14T18:21:02Z · bob-cli-xt.land] FINISHED by plan:202612/finish_prose_snapshots.md, 2026-12-14.

TESTS
- bob-cli `just check` passes (9,699 lib and 5,004 CLI tests) and `just docs-check` passes.
- bob-plugins `npm test` passes (12,151 unit and 48 perf) and `npm run docs:check` passes.
- scripts/obsidian-prose-snapshots-e2e.cjs passes 33/33 live against the new bob, now in a vault seeded with 1,500 references: numbers in 80 ms. The old bob fails that same check at 396 ms.

FIXED
- One reading task per version. `bob prose snapshot -w` reads the history again once it holds the per-version lock. Two new CLI tests cover it, and the race test fails without the fix. Six real processes at once on a vault clone filed one copy, three rounds out of three.
- The preview builds no reference index and a write builds at most one, held by a debug-only counter. A same-day copy is now named from the note's own reading copies, because filing a `__vN` copy already builds one index of its own.
- A saved version that doesn't read back correctly is never published. That now has a test.
- Found on the way: a missing image or an uncovered glyph made the preview print a line before its JSON, so the Snapshot sheet couldn't read it. Those lines are now in the report's `warnings`.

MEASURED on an isolated clone of the live vault at 0e9e07e9e, with the post edited
- Preview as the sheet runs it: median 217 ms, p95 230 ms (n=60). It was 1,294 ms. With -m: 24 ms.
- Default -w: median 6,544 ms, against 7,451 ms for `bob ref create -f` (n=10 each), so it is faster, not slower.
- At 0e9e07e9e the preview still names sase_blog_v1_draft.md, and its JSON is identical to the old one.

CLEANUP = leave. Nothing in the live vault was changed. Version v5, the seven reading copies and their seven open tasks in sase_blog.md are still there, unedited since 62c7b0d23. Bryan can still ask to undo them.

FOLLOW-UPS already on this bead: bob-cli-s2 got a +1, bob-cli-y4 and bob-cli-y5 were filed, and the xt.10 proposal was declined as already done.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-xt.1](bob-cli-xt.1.md) | Print prose notes as prose, footnotes included | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.10](bob-cli-xt.10.md) | What changed, inside the version sheet | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.11](bob-cli-xt.11.md) | Accept it on the real post, then settle memory | ✓ closed | medium | 2026-12-13 | 1 | 3 |
| [bob-cli-xt.2](bob-cli-xt.2.md) | The write-once store, one history, and the card's data | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.3](bob-cli-xt.3.md) | Typed settings for prose notes | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.4](bob-cli-xt.4.md) | \`bob prose snapshot\`, keeping the text | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.5](bob-cli-xt.5.md) | Reading copies printed from the kept text | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.6](bob-cli-xt.6.md) | Compare versions, and recover old ones from git | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.7](bob-cli-xt.7.md) | The \`=\` editor on prose notes | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.8](bob-cli-xt.8.md) | The Snapshots cabinet and the version sheet | ✓ closed | medium | 2026-12-13 | 1 | 1 |
| [bob-cli-xt.9](bob-cli-xt.9.md) | The Snapshot sheet and every door to it | ✓ closed | medium | 2026-12-13 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xt: Prose Snapshots: keep the text first, then print a reading copy [closed]"]
    n1["bob-cli-xt.1: Print prose notes as prose, footnotes included [closed]"]
    n2["bob-cli-xt.10: What changed, inside the version sheet [closed]"]
    n3["bob-cli-xt.11: Accept it on the real post, then settle memory [closed]"]
    n4["bob-cli-xt.2: The write-once store, one history, and the card's data [closed]"]
    n5["bob-cli-xt.3: Typed settings for prose notes [closed]"]
    n6["bob-cli-xt.4: `bob prose snapshot`, keeping the text [closed]"]
    n7["bob-cli-xt.5: Reading copies printed from the kept text [closed]"]
    n8["bob-cli-xt.6: Compare versions, and recover old ones from git [closed]"]
    n9["bob-cli-xt.7: The `=` editor on prose notes [closed]"]
    n10["bob-cli-xt.8: The Snapshots cabinet and the version sheet [closed]"]
    n11["bob-cli-xt.9: The Snapshot sheet and every door to it [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n3
    n2 -.-> n3
    n4 -.-> n6
    n4 -.-> n10
    n5 -.-> n9
    n6 -.-> n7
    n6 -.-> n8
    n7 -.-> n11
    n8 -.-> n2
    n9 -.-> n11
    n10 -.-> n2
    n10 -.-> n11
    n11 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xt.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.1.md) | [bob-cli-xt.1](bob-cli-xt.1.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md) | [bob-cli-xt.10](bob-cli-xt.10.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.11.md) | [bob-cli-xt.11](bob-cli-xt.11.md) | 3 |
| [bbugyi200.athena.bob-cli-xt.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.2/README.md) | [bob-cli-xt.2](bob-cli-xt.2.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.3/README.md) | [bob-cli-xt.3](bob-cli-xt.3.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md) | [bob-cli-xt.4](bob-cli-xt.4.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.5/README.md) | [bob-cli-xt.5](bob-cli-xt.5.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.6/README.md) | [bob-cli-xt.6](bob-cli-xt.6.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.7/README.md) | [bob-cli-xt.7](bob-cli-xt.7.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.8.md) | [bob-cli-xt.8](bob-cli-xt.8.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.9/README.md) | [bob-cli-xt.9](bob-cli-xt.9.md) | 1 |
| [bbugyi200.athena.bob-cli-xt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.land.md) | [bob-cli-xt](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5d6469e`](https://github.com/bobs-org/bob-cli/commit/5d6469ee6d14275fe2018d8ab0710c0a8c9a211f) | feat(props): add prose settings contract with prose-aware parents | [bob-cli-xt.3](bob-cli-xt.3.md) | 2026-12-13 21:46:44 EST |
| bob-cli | [`8c4c8e0`](https://github.com/bobs-org/bob-cli/commit/8c4c8e0b41b652d90aa5927c6800006b052f4c53) | feat(highlights): print prose notes with PROSE masthead and real footnotes | [bob-cli-xt.1](bob-cli-xt.1.md) | 2026-12-13 22:30:05 EST |
| bob-plugins | [`bob-plugins@a8e1ae0`](https://github.com/bobs-org/bob-plugins/commit/a8e1ae05fba7c393a2385924e3c74a2ef39918c3) | feat(prose): add typed Prose property editor | [bob-cli-xt.7](bob-cli-xt.7.md) | 2026-12-13 22:33:14 EST |
| bob-cli | [`6f7fe21`](https://github.com/bobs-org/bob-cli/commit/6f7fe21300bf45802b5ec3439f012670b4084497) | feat(prose): add verified snapshot history | [bob-cli-xt.2](bob-cli-xt.2.md) | 2026-12-13 23:04:06 EST |
| bob-plugins | [`bob-plugins@27b268c`](https://github.com/bobs-org/bob-plugins/commit/27b268c5a4c845d3b11e97b06171879a3725561e) | feat(snapshots): add Prose snapshots cabinet | [bob-cli-xt.8](bob-cli-xt.8.md) | 2026-12-13 23:45:38 EST |
| bob-cli | [`2d8f27e`](https://github.com/bobs-org/bob-cli/commit/2d8f27eb1241b0492172412ba844b635a8921f6b) | feat(prose): keep a prose note's text with \`bob prose snapshot\` | [bob-cli-xt.4](bob-cli-xt.4.md) | 2026-12-14 01:57:05 EST |
| bob-cli | [`2fc8f18`](https://github.com/bobs-org/bob-cli/commit/2fc8f182c32d68ad01eaa45f70df2a59f891eec8) | feat(prose): compare versions and recover unread copies from git | [bob-cli-xt.6](bob-cli-xt.6.md) | 2026-12-14 02:47:04 EST |
| bob-cli | [`f3f35b3`](https://github.com/bobs-org/bob-cli/commit/f3f35b3ebe7fadf3484a7a3473f0e5fe2ae9f5a8) | feat(prose): print reading copies from kept snapshots | [bob-cli-xt.5](bob-cli-xt.5.md) | 2026-12-14 04:29:27 EST |
| bob-plugins | [`bob-plugins@00fe1dd`](https://github.com/bobs-org/bob-plugins/commit/00fe1dd7f48ee2df6c309ed2f096600de59edf57) | feat(snapshots): add Changes since and Changes in to the version sheet | [bob-cli-xt.10](bob-cli-xt.10.md) | 2026-12-14 06:36:08 EST |
| bob-plugins | [`bob-plugins@d61306d`](https://github.com/bobs-org/bob-plugins/commit/d61306de7716f61788863816bdfecc5ed4991b0c) | feat(snapshots): add Snapshot sheet with five entry doors and prose reroute | [bob-cli-xt.9](bob-cli-xt.9.md) | 2026-12-14 06:50:38 EST |
| bob-cli | [`2b25178`](https://github.com/bobs-org/bob-cli/commit/2b25178d641f14505ac3ea4076e31665032b63cd) | fix(prose): settle prose snapshots and record them in memory | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:21:02 EST |
| bob-plugins | [`bob-plugins@4281005`](https://github.com/bobs-org/bob-plugins/commit/428100515076fa7cd1388f918fac3c5edd0bf711) | fix(snapshots): make the Snapshot sheet work end to end | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 10:23:04 EST |
| bob-cli | [`725e292`](https://github.com/bobs-org/bob-cli/commit/725e2926c9fd7dd53f0c87547e9bbd4a4b9e162c) | fix(prose): archive before \`bob ref create\` prints in a symlinked vault | [bob-cli-xt.11](bob-cli-xt.11.md) | 2026-12-14 11:09:30 EST |
| bob-cli | [`2f5437d`](https://github.com/bobs-org/bob-cli/commit/2f5437d2fa51433c25cc7135e6a34cecea8f7f19) | fix(prose): file one reading task per version and speed up the preview | [bob-cli-xt](README.md) | 2026-12-14 13:22:16 EST |
| bob-plugins | [`bob-plugins@22e43ec`](https://github.com/bobs-org/bob-plugins/commit/22e43ec87696003f3328d43f1856f16899df8beb) | test(snapshots): time the Snapshot sheet against a full-size library | [bob-cli-xt](README.md) | 2026-12-14 13:23:04 EST |
| bob-cli--plans | [`bob-cli--plans@5c78bee`](https://github.com/bobs-org/bob-cli--plans/commit/5c78beef0cd68d5544989430a6df38a05fd11d52) | docs(plans): mark the prose snapshots epic plan done | [bob-cli-xt](README.md) | 2026-12-14 13:23:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Check whether the active epic caused the bob-plugins unit failures I found | 1 |
| read-by | [agent:bob-cli-xs.land][2] | Sibling epic that landed work in parallel; need its state and notes | 1 |
| read-by | [agent:bob-cli-xt.10][3] | Need parent epic scope and which phases already landed | 1 |
| read-by | [agent:bob-cli-xt.4][4] | Need epic-level context, notes, and sibling phase status | 1 |
| read-by | [agent:ir--code][5] | Check whether the snapshot epic already records the bob-plugins test failures | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.10/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xt.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.ir.md

<!-- sase:referenced-by:end -->
