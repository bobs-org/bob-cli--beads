# Bead: bob-cli-10s — Link hints (f / F) and background Chrome tabs for Highlights

[Bead Pages](../README.md) / bob-cli-10s

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9o.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9o.plan.md) · **Assignee:** `bob-cli-10s.land`
**Created:** 2026-12-18 07:58:15 EST · **Closed:** 2026-12-18 16:46:14 EST
**Plan:** [202612/highlights\_link\_hints.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/highlights_link_hints.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-10w][2] | Replaces the osascript Shift+F Chrome transport shipped in bob-cli-10s if Bryan reopens the transport decision for MV3 native messaging |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/highlights_link_hints.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-10w/README.md

<!-- sase:links:end -->

## Description

Pressing f or F while reading a PDF in Highlights displays high-contrast dark keycap link hints over visible PDFKit link annotations without interfering with Hammerspoon or text input, opens chosen targets via foreground/GoTo/inactive Chrome tab transports, and confirms background tabs with a silent Liquid Glass toast.

## Notes

[2026-12-18T21:46:14Z · bob-cli-10s.land] Verified epic bob-cli-10s across all 5 closed phases (bob-cli-10s.1 through bob-cli-10s.5), their notes (zero NO COMMIT notes), all commits in bob-mac-capture (8ba15de4 through 8670935d; zero bob-cli changes required), and full source/test/doc review. Confirmed all 5 reviewer DECISIONS (target_scope=mode_aware, single_link=show_badge, chrome_active_tab=preserve_tab, chrome_cold_behavior=open_non_activating, goto_transport=hammerspoon_fallback) and all 4 governing architecture decisions (mac-capture-is-a-thin-client, q-and-ctrl-bracket-mirror-esc, open-pdf-writes-are-coordinated, code-copy-reads-render-time-catalog). Independently verified Highlights' live macOS 26.5 AX tree (AXScrollArea/AXSharedDocumentContainer, kAXVisibleChildrenAttribute, AXPageIndex, vertical AXScrollBar) matches HighlightsLinkHintsReader, re-ran bob-mac-capture `just check-scripts` (80/80 PASS), and verified master CI run 50384722959 on exact HEAD 8670935d passes all HighlightsLinkHints*, RefsCopyComponentsTests, SettingsWindowControllerTests, and CaptureAliasTipPanelTests suites (failing only the 4 pre-existing dev-q.4.1 snippet tests reproducing identically on clean base 9c13d653 run 50382004303). Audited post-start commits (dev-q.4.1.* snippet commits 637e35e9..9c13d653 in bob-mac-capture; cc3a8b07 and 1766b7f7 in bob-cli): CaptureSnippetPickerView lives inside CapturePanelController (covered by isAnyBobPanelVisible), Edit > Insert Snippet has no chord conflict, and 8670935d preserved all snippet docs; no integration edits required. Follow-up triage (/sase_new_task, no proposals declined): (1) bob-cli-10s.2 Note #5 + bob-cli-10s.4 Note #1 -> filed bob-cli-10w (task(feature), large, ready) for a true non-activating Chrome MV3 native-messaging Shift+F transport; (2) bob-cli-10s.5 Note #2 -> filed bob-cli-10x (task(ci), large, ready) for the 4 pre-existing BobMacCaptureTests snippet CI failures on bob-mac-capture master. Confirmed `sase bead epic-symbols bob-cli-10s` has no entries (no symvision recipe in repo). Interactive GUI checks requiring Bryan's signed installed bundle (`just install`) remain for manual verification as recorded on bob-cli-10s.5.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-10s.1](bob-cli-10s.1.md) | Build portable RefsCore link-hints engine and Linux test suite | ✓ closed | medium | 2026-12-18 | 1 | 6 |
| [bob-cli-10s.2](bob-cli-10s.2.md) | Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass toast primitives | ✓ closed | small | 2026-12-18 | 1 | 2 |
| [bob-cli-10s.3](bob-cli-10s.3.md) | Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [bob-cli-10s.4](bob-cli-10s.4.md) | Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and AppDelegate wiring | ✓ closed | medium | 2026-12-18 | 1 | 1 |
| [bob-cli-10s.5](bob-cli-10s.5.md) | Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance verification | ✓ closed | small | 2026-12-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10s: Link hints (f / F) and background Chrome tabs for Highlights [closed]"]
    n1["bob-cli-10s.1: Build portable RefsCore link-hints engine and Linux test suite [closed]"]
    n2["bob-cli-10s.2: Run Mac coexistence/Chrome spike, add Apple Events entitlements, and extend glass toast primitives [closed]"]
    n3["bob-cli-10s.3: Implement Highlights AX/PDFKit viewport reader and tail-append CGEventTap monitor [closed]"]
    n4["bob-cli-10s.4: Build link-hints keycap overlay, multi-transport dispatcher, Settings toggle, and AppDelegate wiring [closed]"]
    n5["bob-cli-10s.5: Update Mac Capture reference docs and run final docs, CI, and live Mac acceptance verification [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10s.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.1.md) | [bob-cli-10s.1](bob-cli-10s.1.md) | 6 |
| [bbugyi200.apollo.bob-cli-10s.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.2/README.md) | [bob-cli-10s.2](bob-cli-10s.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-10s.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.3.md) | [bob-cli-10s.3](bob-cli-10s.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-10s.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.4.md) | [bob-cli-10s.4](bob-cli-10s.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-10s.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.5.md) | [bob-cli-10s.5](bob-cli-10s.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-10s.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10s.land/README.md) | [bob-cli-10s](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@8ba15de`](https://github.com/bobs-org/bob-mac-capture/commit/8ba15de4e2ea361d7a6362baef9f4cc4d2c11ae8) | feat(refs): add background tab toast and Apple Events packaging | [bob-cli-10s.2](bob-cli-10s.2.md) | 2026-12-18 08:04:07 EST |
| bob-mac-capture | [`bob-mac-capture@c51f289`](https://github.com/bobs-org/bob-mac-capture/commit/c51f2893ff783d9e0b85d29a13e4907e05faf528) | feat(refs): add portable Highlights link hints engine | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:15:07 EST |
| bob-mac-capture | [`bob-mac-capture@1ef17c8`](https://github.com/bobs-org/bob-mac-capture/commit/1ef17c823cc66ddc92cfc6b432d82c246e9f6c64) | test(refs): correct Highlights link hint expectations | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:26:45 EST |
| bob-mac-capture | [`bob-mac-capture@5d659a7`](https://github.com/bobs-org/bob-mac-capture/commit/5d659a7b48088e73f22d7dc40d29bdc8df8640da) | test(refs): correct reset-mode hint count | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:35:40 EST |
| bob-mac-capture | [`bob-mac-capture@5b15439`](https://github.com/bobs-org/bob-mac-capture/commit/5b154396f2b939c34273796d7820bb1c8e5da1f7) | fix(refs): keep toast helper within internal API | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 08:54:05 EST |
| bob-mac-capture | [`bob-mac-capture@d9d8b0e`](https://github.com/bobs-org/bob-mac-capture/commit/d9d8b0e065d8aca2ab020a04b3dbe907a9c44f2f) | test: retire capture alias tip on submit | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 09:35:17 EST |
| bob-mac-capture | [`bob-mac-capture@5f10a25`](https://github.com/bobs-org/bob-mac-capture/commit/5f10a25b12e6a3edba3db188ea30c167d70465fb) | fix(refs): repair bottom-center toast primitives, entitlements check, and add unit tests | [bob-cli-10s.2](bob-cli-10s.2.md) | 2026-12-18 09:59:36 EST |
| bob-mac-capture | [`bob-mac-capture@a9551d7`](https://github.com/bobs-org/bob-mac-capture/commit/a9551d7d712a8d550fd749df5a138c79002d3c74) | test: stabilize item-start alias tip ordering | [bob-cli-10s.1](bob-cli-10s.1.md) | 2026-12-18 10:15:03 EST |
| bob-mac-capture | [`bob-mac-capture@d0f46d7`](https://github.com/bobs-org/bob-mac-capture/commit/d0f46d7269c7857da8edb9b55c2f40a2e1dac7a8) | feat(refs): add Highlights AX/PDFKit reader and link-hints key monitor | [bob-cli-10s.3](bob-cli-10s.3.md) | 2026-12-18 11:52:43 EST |
| bob-mac-capture | [`bob-mac-capture@2551fef`](https://github.com/bobs-org/bob-mac-capture/commit/2551fef0798e7239d04b31d56177cfa7e3533b37) | feat(refs): add Highlights link-hints overlay, dispatcher, and Settings toggle | [bob-cli-10s.4](bob-cli-10s.4.md) | 2026-12-18 15:18:47 EST |
| bob-mac-capture | [`bob-mac-capture@8670935`](https://github.com/bobs-org/bob-mac-capture/commit/8670935d3f28588d7207b1566333220efe7723e9) | docs(refs): document Highlights link hints in Mac Capture | [bob-cli-10s.5](bob-cli-10s.5.md) | 2026-12-18 15:44:30 EST |
| bob-cli--plans | [`bob-cli--plans@a4b49b3`](https://github.com/bobs-org/bob-cli--plans/commit/a4b49b3fb96ca5725c2a4e9597226cfb80b7dc1b) | chore(plans): mark highlights\_link\_hints epic plan done | [bob-cli-10s](README.md) | 2026-12-18 16:47:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10s.1--1][1] | Check governing epic decisions, phase notes, and close requirements | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10s.1.md

<!-- sase:referenced-by:end -->
