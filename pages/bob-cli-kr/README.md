# Bead: bob-cli-kr — Album record schema: render in the header, edit through bob

[Bead Pages](../README.md) / bob-cli-kr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.4b.linker.w0` · **Assignee:** `bob-cli-kr.land`
**Created:** 2026-11-12 07:00:44 EST · **Closed:** 2026-11-15 20:45:32 EST
**Plan:** [202611/album\_schema\_render\_and\_edit.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/album_schema_render_and_edit.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/album_schema_render_and_edit.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:361cedef117c1675a7c1c260 | attached via sase artifact create --bead |
| related | file:explicit:94da8129c6552270cd4f0fc7 | attached via sase artifact create --bead |
| related | file:explicit:c15ba4d0447c2a518ed86e25 | attached via sase artifact create --bead |
| related | file:explicit:c1efc6a4fd08e0642211f364 | attached via sase artifact create --bead |
| related | file:explicit:faa6e177223bda39ec6f2ba9 | attached via sase artifact create --bead |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/album_schema_render_and_edit.md

<!-- sase:links:end -->

## Description

The record frontmatter mapping on album notes renders as beautiful, honest header chrome instead of a truncated JSON row, and every common schema edit becomes one safe, previewed, revertable gesture through bob, with YAML editing kept first-class.

## Notes

[2026-11-12T14:56:38Z · bryanbugyi34@gmail.com] The epic lander agent should make sure this works better than shown in the 🔒 20261112\_095308.png screenshot before landing.

[2026-11-12T18:54:15Z · bob-cli-k3.land] DISCOVERED ISSUE: (from bob-cli-k3.land) In bob-plugins, plugins/bob-ledger-tools/src/241w-plugin-album-schema-model.js albumHeaderRecordCountPhrase (added by kr.3 in f714fee) uses the raw schema noun id as the singular, so an album with exactly one record whose noun is an identifier such as tv_show reads '1 tv_show' rather than '1 TV show'. The bob-cli-k3 landing tale is adding an additive display 'singular' field (the label with the same lowercasing rule as plural) to bob albums list -f json and fixing the k3-owned [!records] tally and owner [!albums] card counts. Once that lands, the album header phrase should use singular (falling back to plural or noun for older bob). k3's tale deliberately leaves 241w untouched to avoid colliding with the active kr.4.1 Schema Card worker.

[2026-11-12T20:04:52Z · do] DISCOVERED ISSUE: root causes behind the header problems in note #1's screenshot (and 🔒 20261112\_144853.png from today). (1) The 'Some owner ancestry could not be resolved' warning fires on EVERY album: bob-plugins 241u-plugin-album-header-model.js albumHeaderOwnerChain marks the chain broken when an ancestor's pomodoroHomeType is not area/project, but the vault convention (glossary Area Note) is that top-level areas carry parent: [[area]] pointing at the type-definition note area.md, which has no type: frontmatter - so every chain tops out 'broken'. pomodoroHomeResolve walks through non-home notes without flagging. (2) In Live Preview the header card also paints 3x inside the [!records] callout: 241v renderAlbumHeaderInReading paints per post-processed element; Obsidian renders callout content on detached elements, so the closest('.cm-editor') guard and notebookHeaderReadingSurface both miss, and each detached chunk becomes its own surface. 241f's coalesce-per-sourcePath + attached-surface chooser is the shipped pattern that avoids this. A tale plan (sase_plan_album_header_warning_and_dupes.md) is being proposed to fix both in 241u/241v, so the lander should not double-fix them; what remains for note #1 is the album_child_reparent lint bullets rendering as identical anonymous duplicates - the bob-cli finding carries the child note's path (src/native/albums/registry.rs:765) but albumHeaderIssueModel drops it and the bullet shows only message, so two outside children read as two identical lines naming neither.

[2026-11-13T15:08:44Z · ds--code] Album header and Schema Card stats now consume the report singular for a one-record noun (`0/1/many` rendering); when an older Bob JSON report omits singular, the client falls back to the noun. The Athena 85-check report is file:explicit:ccb2587cde62473912a636dd, with provenance at file:explicit:a9f7eb39ce6a5ea29a97c747. The local implementation is complete; its guarded deploy awaits a decision about the existing uncommitted Apollo plugin builds recorded on bob-cli-kr.4.1.

[2026-11-16T00:57:46Z · 1cv] Closeout audit: the previous Apollo deployment conflict has cleared on Athena (11 configured plugins, all synced, clean provenance cd14e675). The remaining anonymous album_child_reparent lint bullets were still present in current bob-plugins; this turn preserves issue.path, renders filenames in header/Card diagnostics, and gives each issue a distinct focus/selection key. Focused plugin tests pass 82/82; offline real-Bob harness tests pass 6/6. Also replaced two unconditional Properties visibility passes and added native-summary/record-byte round-trip plus disable-restoration acceptance. Fresh full/real-Obsidian verification and guarded deployment are pending. Deferred v2 field.rename/choice.merge work is tracked separately as bob-cli-lz after duplicate, recent-task, and active-epic triage. No memory changes. Symbols are empty for kr, kr.4, and kr.4.1.

[2026-11-16T01:45:32Z · 1cv--1] Final closeout verified on bob-cli 7729a962 and bob-plugins 1caabb8 plus the saved album patch. This supersedes earlier blocked deployment and unavailable-evidence notes.

Fixed the remaining anonymous child warnings by preserving filenames and distinct safe keyboard/focus keys. Real screenshot review also found and repaired inherited H1 typography in Live Preview and the Schema Card helper dropping its shared target CSS class, so the card now wraps without horizontal overflow at a true 375px viewport.

Acceptance: real Obsidian 1.15.1 passes 90/90 checks, including guarded Apply and one-commit Undo, delayed two-pane stale-save refusal without writer retry, YAML Done diagnostics/return, label/token and byte-preservation checks, actual Properties record-row hide/show, native summary VALUE edit with exact record-block bytes preserved, and disable restoring the native record row. All 13 final screenshots inspected. Focused album tests 106/106; offline real-Bob harness 5/5; npm build/docs:gen/validate pass. Primary canonical check ToolRun 513e111f062ee175eb0f95a3d52c3077 passes fmt/clippy and 11,680 tests (4 ignored).

Full npm test is nonzero only for unrelated timing nodes io, ki, f8. io/ki reproduce on clean 1caabb8; the same edited-tree timing control passes 36/36. f8's previously described cold scheduled-chunk node measured 17.7 ms > 16 once in the serial perf stage, then passed unchanged; five clean focused runs and clean full-suite perf pass. No block-id source/test/support bytes changed. This is not the unmeasured basename tail kn. Docs lint is the identical clean-base 6146 > 6000 Bank documentation failure on il/lt. Original monitor ju and dependency-growth m1 timing misses pass clean controls and do not recur in final full suite. Corroboration and evidence are on the owning trackers; no budgets weakened. Deferred v2 field.rename/choice.merge is separately ready on lz.

Deployment: proved protected dirty deployment bytes matched landed clean 1caabb8, performed guarded clean sync, restored our changes byte-identically, then guarded no-force sync copied only main.js/styles.css. Final list 11/11 synced, 0 drift. Mandatory post-deploy real Obsidian smoke passes all 11 plugins and 4 editor probes, 0 exceptions/rejections/crashes, 538 ms layout-ready,43 MiB peak; exact deployed managed bytes checked. Fixture smoke does not claim validation of every third-party plugin in Bryan's vault.

All descendant implementation notes reviewed and phase follow-ups triaged. epic-symbols empty for kr, kr.4, kr.4.1; no symvision recipe. No memory changes. Authoritative real GUI report: file:explicit:95dc021a9db91b4ff58e0711. Complete report/provenance, 13 screenshots, full logs, clean controls, deployment proof and post-smoke: file:explicit:c15ba4d0447c2a518ed86e25. Product and harness file hashes still match the verified provenance. Close normally, descendant first; finalizer declares all changed repos for commit.

Outer epic disposition: writer/report/emitter phases 1-2 and their writer children are complete; read-only header phase 3 complete; editable Schema Card phase 4 and child epic complete. Bryan explicitly requested this outer closeout, so earlier child-worker-only close restrictions do not apply. Original header screenshot, singular noun, ancestry/duplicate header and named warning feedback are all resolved. All remaining scope and required proof complete; mark the outer/editor/landing plans done after normal closure.

Standalone audit: file:explicit:c1efc6a4fd08e0642211f364. Source/screenshot provenance: file:explicit:13993295d87053bcf23111f8. Named-child warning screenshot: file:explicit:94da8129c6552270cd4f0fc7. All remaining screenshots and logs are in file:explicit:c15ba4d0447c2a518ed86e25.

## Attachments

- 🔒 20261112\_095308.png · image/png · 2858×1728 · 358.144 KiB (private attachment)
- 🔒 20261112\_144853.png · image/png · 2858×1728 · 389.297 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-kr.1](bob-cli-kr.1.md) | Complete album schema JSON and the Obsidian-style emitter | ✓ closed | medium | 2026-11-12 | 1 | 1 |
| [bob-cli-kr.2](bob-cli-kr.2.md) | The bob albums update writer | ✓ closed | large | 2026-11-12 | 0 | 0 |
| [bob-cli-kr.3](bob-cli-kr.3.md) | Collapsed schema summary, chip view, and read-only Schema Card | ✓ closed | medium | 2026-11-12 | 1 | 1 |
| [bob-cli-kr.4](bob-cli-kr.4.md) | Editable Schema Card gestures with consequences and Undo | ✓ closed | large | 2026-11-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kr: Album record schema: render in the header, edit through bob [closed]"]
    n1["bob-cli-kr.1: Complete album schema JSON and the Obsidian-style emitter [closed]"]
    n2["bob-cli-kr.2: The bob albums update writer [closed]"]
    n3["bob-cli-kr.2.1: Guarded album schema update writer [closed]"]
    n4["bob-cli-kr.2.1.1: Validate ordered schema operations and their consequences [closed]"]
    n5["bob-cli-kr.2.1.2: Preserve schema spans and compose a reversible index edit [closed]"]
    n6["bob-cli-kr.2.1.3: Ship the guarded albums update command and its contract [closed]"]
    n7["bob-cli-kr.3: Collapsed schema summary, chip view, and read-only Schema Card [closed]"]
    n8["bob-cli-kr.4: Editable Schema Card gestures with consequences and Undo [closed]"]
    n9["bob-cli-kr.4.1: Editable album Schema Card [closed]"]
    n10["bob-cli-kr.4.1.1: Guarded schema update service and edit session [closed]"]
    n11["bob-cli-kr.4.1.2: Schema Card gesture stages and consequence UI [closed]"]
    n12["bob-cli-kr.4.1.3: Album and record entry points and YAML return [closed]"]
    n13["bob-cli-kr.4.1.4: Schema editor integration and real Obsidian acceptance [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n0 --> n7
    n0 --> n8
    n8 --> n9
    n9 --> n10
    n9 --> n11
    n9 --> n12
    n9 --> n13
    n1 -.-> n2
    n1 -.-> n7
    n2 -.-> n8
    n4 -.-> n5
    n5 -.-> n6
    n7 -.-> n8
    n10 -.-> n11
    n11 -.-> n12
    n12 -.-> n13
```

## Dependencies

- **Blocks:** [bob-cli-lt.7](../bob-cli-lt/bob-cli-lt.7.md) ✓ · ⧖ 2026-11-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-kr.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-kr.1.md) | [bob-cli-kr.1](bob-cli-kr.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.2.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.2.1.1/README.md) | [bob-cli-kr.2.1.1](bob-cli-kr.2.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.2.1.2/README.md) | [bob-cli-kr.2.1.2](bob-cli-kr.2.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.2.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.2.1.3/README.md) | [bob-cli-kr.2.1.3](bob-cli-kr.2.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.2.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-kr.2.1.land.md) | [bob-cli-kr.2.1](bob-cli-kr.2.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-kr.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-kr.3.md) | [bob-cli-kr.3](bob-cli-kr.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.4.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.4.1.1/README.md) | [bob-cli-kr.4.1.1](bob-cli-kr.4.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.4.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.4.1.3/README.md) | [bob-cli-kr.4.1.3](bob-cli-kr.4.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.4.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.4.1.4/README.md) | [bob-cli-kr.4.1.4](bob-cli-kr.4.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-kr.4.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-kr.4.1.land/README.md) | [bob-cli-kr.4.1](bob-cli-kr.4.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1174a17`](https://github.com/bobs-org/bob-cli/commit/1174a17b7cf18bf6d9b3e98968657e313b7aa5b6) | feat(albums): report schema metadata and emit canonical YAML records | [bob-cli-kr.1](bob-cli-kr.1.md) | 2026-11-12 07:45:21 EST |
| bob-cli | [`de5c0e5`](https://github.com/bobs-org/bob-cli/commit/de5c0e56d041af61aa0a4dd3d433a228754e66af) | feat(albums): validate ordered schema operations and consequences | [bob-cli-kr.2.1.1](bob-cli-kr.2.1.1.md) | 2026-11-12 09:11:26 EST |
| bob-cli | [`a7b5efe`](https://github.com/bobs-org/bob-cli/commit/a7b5efed64aac470c6f3ea578519e355bdf1b85f) | feat(albums): preserve schema spans and plan reversible updates | [bob-cli-kr.2.1.2](bob-cli-kr.2.1.2.md) | 2026-11-12 10:27:13 EST |
| bob-cli | [`859c157`](https://github.com/bobs-org/bob-cli/commit/859c157119f63ff2b6d1a2106c27d1cfb2b2ff7c) | feat(albums): ship guarded albums update command and its contract | [bob-cli-kr.2.1.3](bob-cli-kr.2.1.3.md) | 2026-11-12 11:33:14 EST |
| bob-plugins | [`bob-plugins@f714fee`](https://github.com/bobs-org/bob-plugins/commit/f714fee11fefd5f4ac868e6a61ac8504ac377e7d) | feat(albums): reshape schema header into summary, chips, and Schema Card | [bob-cli-kr.3](bob-cli-kr.3.md) | 2026-11-12 11:47:51 EST |
| bob-cli | [`27dd275`](https://github.com/bobs-org/bob-cli/commit/27dd275664eb928df33f88cc952604b1dc18f106) | feat(albums): repair guarded writer landing | [bob-cli-kr.2.1](bob-cli-kr.2.1.md) | 2026-11-12 13:38:15 EST |
| bob-cli--plans | [`bob-cli--plans@024b5f6`](https://github.com/bobs-org/bob-cli--plans/commit/024b5f665debdf9896c08f0e31ca2b24e0547368) | docs(plans): mark album\_schema\_writer done | [bob-cli-kr.2.1](bob-cli-kr.2.1.md) | 2026-11-12 13:39:28 EST |
| bob-plugins | [`bob-plugins@da5cdda`](https://github.com/bobs-org/bob-plugins/commit/da5cdda67a5bda235b9607e02b3669baa8e5537b) | feat(ledger-tools): guarded album schema update service and edit session | [bob-cli-kr.4.1.1](bob-cli-kr.4.1.1.md) | 2026-11-12 14:26:47 EST |
| bob-plugins | [`bob-plugins@6050124`](https://github.com/bobs-org/bob-plugins/commit/60501241910be77c9cccadbbf584cd219088010c) | feat(albums): add schema entry points and YAML return | [bob-cli-kr.4.1.3](bob-cli-kr.4.1.3.md) | 2026-11-12 15:56:42 EST |
| bob-plugins | [`bob-plugins@a572162`](https://github.com/bobs-org/bob-plugins/commit/a57216288b376e363fc81f990e32008965a947ec) | feat(albums): schema editor integration and real Obsidian acceptance | [bob-cli-kr.4.1.4](bob-cli-kr.4.1.4.md) | 2026-11-12 17:45:09 EST |
| bob-plugins | [`bob-plugins@7636ecb`](https://github.com/bobs-org/bob-plugins/commit/7636ecb147a5666fd45c683ef41773679008dcea) | fix(albums): restore Schema Card landing repairs lost in a workspace reset \[bob-cli-kr.4.1\] | [bob-cli-kr.4.1](bob-cli-kr.4.1.md) | 2026-11-13 06:24:02 EST |
| bob-cli | [`f508aa4`](https://github.com/bobs-org/bob-cli/commit/f508aa46eda604217b3fa15ef32a27ea4f4c8515) | test(album-schema): add escape-path verification evidence | [bob-cli-kr.4.1](bob-cli-kr.4.1.md) | 2026-11-13 06:54:28 EST |
| bob-plugins | [`bob-plugins@01ff42d`](https://github.com/bobs-org/bob-plugins/commit/01ff42dcbff51eab06bf7269218bb8c283bf7034) | fix(ledger-tools): single-dispatch Escape in album schema card | [bob-cli-kr.4.1](bob-cli-kr.4.1.md) | 2026-11-13 06:55:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cv--1][1] | Confirm normal closure after final acceptance and deployment | 3 |
| read-by | [agent:bob-cli-kr.4.1.land][2] | Check whether the singular-label integration note for kr.4.1 was recorded on the outer epic | 1 |
| read-by | [agent:bob-cli-lt.6][3] | Album-code gate: confirm bob-cli-kr is closed before touching album fragments | 1 |
| read-by | [agent:research.4r.cld][4] | Check album schema epic status for bank writer reuse sequencing | 1 |
| read-by | [agent:research.4r.final][5] | Need album schema epic status (kr.4 editable Schema Card) to adjudicate sequencing of bank config writer reuse | 1 |
| read-by | [agent:research.4w.cld][6] | Check whether the album schema epic's scope covers index_by subgroup rendering for choices fields | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cv.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-lt.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4r.cld/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4r.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4w.cld/README.md

<!-- sase:referenced-by:end -->
