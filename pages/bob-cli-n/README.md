# Bead: bob-cli-n — Obsidian-aware completion and highlighting for Bob Mac Capture

[Bead Pages](../README.md) / bob-cli-n

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.00w.f0.f0.w0.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.00w.f0.f0.w0.w0.md) · **Assignee:** `bob-cli-n.land`
**Created:** 2026-08-14 11:05:26 EDT · **Closed:** 2026-08-14 12:48:08 EDT
**Plan:** [202608/obsidian\_link\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/obsidian_link_completion.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/obsidian_link_completion.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/obsidian_link_completion.md

<!-- sase:links:end -->

## Description

Typing an Obsidian wikilink in the Bob Mac Capture popup produces fast, accurate, keyboard-first suggestions and polished semantic highlighting without moving capture grammar or vault authority into Swift.

## Notes

[2026-08-14T16:12:21Z · bob-cli-m.land] DISCOVERED ISSUE: During bob-cli-m land verification, bob-mac-capture macOS CI run 31817794155 failed at commit 727b05d0be377490fd27b47d29a72613e449f4f9 before executing tests: Tests/BobMacCaptureTests/BobMacCaptureTests.swift:211-212 uses untyped .greatestFiniteMagnitude in NSSize, which is ambiguous between CGFloat and Double under the macOS 26 toolchain. git blame traces the defect to pre-epic autosizing commit a20055e96eea268ef0c52ee02cfad1e2fff14d16, not bob-cli-m. This directly blocks bob-cli-n.3's macOS release gate; qualify the values as CGFloat.greatestFiniteMagnitude, then rerun the full workflow.

[2026-08-14T16:35:32Z · bob-cli-m.land] DISCOVERED ISSUE: With the compile break fixed by 1d859d9, bob-mac-capture macOS CI now builds but master's test job is still red, so bob-cli-n.3's release gate is not met. Run 31819844188 (commit 3d99000, current master) fails 4 XCTest cases: (1) BobMacCaptureTests.testReceiveContentMetricsGrowsAndKeepsTopEdge — 307.0 vs expected 223.0; (2) BobMacCaptureTests.testMetricsReceivedBeforePanelCreationAreCachedForReplay — 124.0 vs expected 280.0 (both pre-epic autosizing metrics, same family as a20055e); (3) CaptureCoreTests.testAttributedStringUtf8OffsetRoundTripsCollapsedCaret — XCTUnwrap of Range<Index> is nil, introduced by bob-cli-n.2 commit 3f9b70c and reproducible off-CI (it also fails in a CaptureCore-only SwiftPM sandbox on Linux, so it is a real logic defect, not a macOS-only artifact); (4) a varying CapturePanelModelTests completion case — run 31819672366 failed testEditorAnalysisUsesRealCaretForWikilinkCompletion while run 31819844188 failed testAcceptedCompletionStaysDismissedUntilNextUserEdit, so that pair looks order- or timing-dependent. All four reproduce on master without bob-cli-m's changes; bob-cli-m's own 11 new/changed tests pass in the same run.

[2026-08-14T16:48:08Z · bob-cli-n.land] Landed bob-cli-n after all children closed and release gate passed. Reviewed bob-cli-n.1 (bob-cli authoritative scanner/index, capture-parse spans, capture-complete wikilink_note/heading/block metadata, cursor_after, warnings, docs/tests), bob-cli-n.2 (bob-mac-capture additive decoding, real AttributedTextSelection caret, cursor_after acceptance, stale range/cursor rejection, selection-preserving highlighting), and bob-cli-n.3 (semantic row palette/content/accessibility presentation and README/tests). Integration audit covered bob-cli commit d5eaf97 plus post-epic 7fa0658 clip.entries JSON contract, and bob-mac-capture commits 727b05d native bullet/hierarchical preview, 60ac163 tolerant omitted JSON collections, 3f9b70c caret wikilink integration, 2d98f19 row polish, plus intervening 3d99000 full capture-block preview. Cleared the macOS gate with landing commits 1d859d9 (qualify NSSize CGFloat.greatestFiniteMagnitude), 38b56dc/55687af/912cbc4 (macOS runner-stable tests for autosizing, UTF-8 caret, fake-bob recording), and bb7218f (log show --signpost for OSSignposter launch smoke). Verified bob-cli focused suites: cargo test wikilink, cargo test capture_complete, cargo test capture_parse, cargo test capture_clip_failures_leave_vault_untouched; broader bob-cli just fmt, just lint (passes with existing clippy warnings in plugins.rs/projects.rs), just test, just install-smoke, git diff --check. Verified bob-mac-capture current head bb7218f via GitHub Actions run 31820726873 on macOS 26: format lint, build, test, bundle, plist/signature verification, launch smoke, install/reinstall all passed. Local linked-repo just format-lint/build/test/bundle remain unexecutable on this host because xcode-select has no Apple developer tools selected (exit 69), so macOS CI is the AppKit authority. Follow-ups: bob-cli-n.1 ETXTBSY capture_clip_failures_leave_vault_untouched report corroborated existing ready task bob-cli-o with +1; no new task. bob-cli-n.2 Mac validation proposal resolved by the successful macOS 26 workflow, not a separate task. Remaining manual-only observations are appearance/VoiceOver/IME quality checks beyond what CI can assert.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-n.1](bob-cli-n.1.md) | Authoritative Obsidian link protocol in bob-cli | ✓ closed | medium | 2026-08-14 | 1 | 1 |
| [bob-cli-n.2](bob-cli-n.2.md) | Caret-correct link intelligence in Bob Mac Capture | ✓ closed | medium | 2026-08-14 | 1 | 1 |
| [bob-cli-n.3](bob-cli-n.3.md) | Beautiful, accessible completion presentation and release gate | ✓ closed | medium | 2026-08-14 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-n: Obsidian-aware completion and highlighting for Bob Mac Capture [closed]"]
    n1["bob-cli-n.1: Authoritative Obsidian link protocol in bob-cli [closed]"]
    n2["bob-cli-n.2: Caret-correct link intelligence in Bob Mac Capture [closed]"]
    n3["bob-cli-n.3: Beautiful, accessible completion presentation and release gate [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-n.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n.1/README.md) | [bob-cli-n.1](bob-cli-n.1.md) | 1 |
| [bbugyi200.athena.bob-cli-n.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n.2/README.md) | [bob-cli-n.2](bob-cli-n.2.md) | 1 |
| [bbugyi200.athena.bob-cli-n.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n.3/README.md) | [bob-cli-n.3](bob-cli-n.3.md) | 1 |
| [bbugyi200.athena.bob-cli-n.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n.land.md) | [bob-cli-n](README.md) | 5 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d5eaf97`](https://github.com/bobs-org/bob-cli/commit/d5eaf976403f6ef5eb5afe6f788303c530fba4a2) | feat(capture): add Obsidian wikilink editor protocol | [bob-cli-n.1](bob-cli-n.1.md) | 2026-08-14 11:35:50 EDT |
| bob-mac-capture | [`bob-mac-capture@3f9b70c`](https://github.com/bobs-org/bob-mac-capture/commit/3f9b70c7c9d8fa6d51a38bd309eab1ad9b23d8c5) | feat: support caret-aware wikilink completions | [bob-cli-n.2](bob-cli-n.2.md) | 2026-08-14 12:00:40 EDT |
| bob-mac-capture | [`bob-mac-capture@2d98f19`](https://github.com/bobs-org/bob-mac-capture/commit/2d98f191a5402e00eef32dc2b3a27cf5e0c66021) | feat(capture): polish wikilink completion rows with adaptive palette | [bob-cli-n.3](bob-cli-n.3.md) | 2026-08-14 12:22:44 EDT |
| bob-mac-capture | [`bob-mac-capture@1d859d9`](https://github.com/bobs-org/bob-mac-capture/commit/1d859d909571010c90ff16e487c08bb32272328c) | fix(capture): qualify panel test size scalars | [bob-cli-n](README.md) | 2026-08-14 12:30:37 EDT |
| bob-mac-capture | [`bob-mac-capture@38b56dc`](https://github.com/bobs-org/bob-mac-capture/commit/38b56dcd7aac89d2bc19e0f83acdbba3a904e440) | test(capture): harden macOS release gate assumptions | [bob-cli-n](README.md) | 2026-08-14 12:34:43 EDT |
| bob-mac-capture | [`bob-mac-capture@55687af`](https://github.com/bobs-org/bob-mac-capture/commit/55687af0595f1e4f8e9467cf97f19090327149ed) | test(capture): mirror screen fallback in metrics replay test | [bob-cli-n](README.md) | 2026-08-14 12:36:55 EDT |
| bob-mac-capture | [`bob-mac-capture@912cbc4`](https://github.com/bobs-org/bob-mac-capture/commit/912cbc444dc39cc8227385a49cbf1df027e694b8) | test(capture): assert cached metrics replay from applied height | [bob-cli-n](README.md) | 2026-08-14 12:39:07 EDT |
| bob-mac-capture | [`bob-mac-capture@bb7218f`](https://github.com/bobs-org/bob-mac-capture/commit/bb7218f68feabe0e0e2ee9e844c0f26e067209b4) | ci(capture): include signposts in launch smoke log query | [bob-cli-n](README.md) | 2026-08-14 12:44:03 EDT |
