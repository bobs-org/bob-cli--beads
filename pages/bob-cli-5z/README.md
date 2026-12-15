# Bead: bob-cli-5z — \`==\` Pomodoro override: restart the running session or swap another in

[Bead Pages](../README.md) / bob-cli-5z

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.61.w1.w0` · **Assignee:** `bob-cli-5z.land`
**Created:** 2026-10-09 13:24:48 EDT · **Closed:** 2026-10-09 15:38:49 EDT
**Plan:** [202610/pomodoro\_override.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/pomodoro_override.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/pomodoro_override.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202610/pomodoro_override.md

<!-- sase:links:end -->

## Description

`bob capture` and Bob Mac Capture accept `==`, the override twin of every whole-item `=` start: `==<X>` restarts the running Pomodoro with fresh `se<X>` timing, and `==[<X>]#name` swaps a different Pomodoro in as the running one (taking over the running session ledger unless a timing is given) while the old one returns, intact, to first future. Every path is atomic, dry-run exact, byte-preserving, and explained in both the CLI and the Mac preview.

## Notes

[2026-10-09T19:04:20Z · bryanbugyi34@gmail.com] The bob-mac-capture app is no longer building on my macbook (bob-cli-5z.5 caused this I think). See 🔒 bob\_mac\_capture\_install\_error.txt for context.

[2026-10-09T19:38:49Z · bob-cli-5z.land] Land verified. Read all 6 phases + notes and the 6 epic commits (bob-cli 90214f1, 1a7914b, 36df8b8, 999816c; bob-mac-capture 6fc7b00, 0cebe63); idle_fallback=yes honored. Smoke-ran every worked-example row (==, ==3, ==-2, ==~2, ==#bugs, ==3#bugs, ==#plan, ==#capture refusal, ==3#capture, ==#bugs +2) plus idle fallback, prose protection, ==x and ==#bugs=3 teaching errors, and chains (=x ==, =x ==#bugs, ==#bugs --1, +2 ==#bugs) with BOB_NOW=2026-10-09 09:32:00: all match the plan byte-for-byte. Integration: 02029a7 (successor links in closes) composes with =x == chains; 9041927/e9a0ee1 and Mac f4a36e3/aa47c1f don't overlap. LANDING FIXES: (1) Bryan's note: Mac app build broken by 5z.5 (CapturePanelView.swift:2449, statement switch in @ViewBuilder startPreviewItem; every Mac CI run 6fc7b00..aa47c1f failed at Build). Moved the icon choice into a plain startIconName(for:) helper. Verified on the MacBook (Swift 6.3.2): app build clean; using an XCTest stand-in harness (CLT has no XCTest) compiled and ran every test target: CaptureCore 801/801, RefsCore 148/148, BobMacCapture 752 pass + 7 render skips + 1 failure (CaptureCloseTaskCommaTests.testKeyDrivenAssistParseServesCommaEdit, also failing in CI at f4a36e3, from bob-cli-60.1). This is the first compile/run of the 5z.5/5z.6 Swift tests; all pass. (2) Unnamed still-running teaching hint printed a literal ==<X>; it now spells the typed suffix (= -> ==, =3 -> ==3), with a new assertion in override_swap_teaching_errors. just check: fmt+clippy clean (no new warnings); only failures are the 9 highlights_ref::return_links tests (bob-cli-5t) and ref_library::tasks::doctor_reports_ref_tasks_and_parents_rows (fixture missing lib/xlib), neither touched by 5z. FOLLOW-UPS: return_links proposal from 5z.1/5z.2/5z.3/5z.4 is a duplicate of bob-cli-5t -> +1 with independent repro; doctor test -> DISCOVERED ISSUE note on active epic bob-cli-5y (from 5y.5, commit 9041927); Mac comma-assist test -> DISCOVERED ISSUE note on active epic bob-cli-60 (60.2 is driving that CI green; told it the build failure masked its runs). No epic-symbol entries.

## Attachments

- 🔒 bob\_mac\_capture\_install\_error.txt · text/plain · 8.25293 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-5z.1](bob-cli-5z.1.md) | Lex, parse, and describe the \`==\` token family | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5z.2](bob-cli-5z.2.md) | Execute restarts and the idle fallback, with the override JSON contract | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5z.3](bob-cli-5z.3.md) | Execute swaps with ledger takeover and first-future demotion | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5z.4](bob-cli-5z.4.md) | Give the \`==#\` name picker its override context | ✓ closed | small | 2026-10-09 | 1 | 1 |
| [bob-cli-5z.5](bob-cli-5z.5.md) | Bob Mac Capture restart and swap preview, footer, and notifications | ✓ closed | medium | 2026-10-09 | 1 | 1 |
| [bob-cli-5z.6](bob-cli-5z.6.md) | Bob Mac Capture \`==#\` picker status and row hints | ✓ closed | small | 2026-10-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5z: `==` Pomodoro override: restart the running session or swap another in [closed]"]
    n1["bob-cli-5z.1: Lex, parse, and describe the `==` token family [closed]"]
    n2["bob-cli-5z.2: Execute restarts and the idle fallback, with the override JSON contract [closed]"]
    n3["bob-cli-5z.3: Execute swaps with ledger takeover and first-future demotion [closed]"]
    n4["bob-cli-5z.4: Give the `==#` name picker its override context [closed]"]
    n5["bob-cli-5z.5: Bob Mac Capture restart and swap preview, footer, and notifications [closed]"]
    n6["bob-cli-5z.6: Bob Mac Capture `==#` picker status and row hints [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-5z.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.1/README.md) | [bob-cli-5z.1](bob-cli-5z.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.2/README.md) | [bob-cli-5z.2](bob-cli-5z.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.3/README.md) | [bob-cli-5z.3](bob-cli-5z.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.4/README.md) | [bob-cli-5z.4](bob-cli-5z.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.5/README.md) | [bob-cli-5z.5](bob-cli-5z.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.6/README.md) | [bob-cli-5z.6](bob-cli-5z.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-5z.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-5z.land/README.md) | [bob-cli-5z](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`90214f1`](https://github.com/bobs-org/bob-cli/commit/90214f13815ee31ec5f5e8418b1ef06373e3553d) | feat(capture): lex, parse, and describe the == Pomodoro override token family | [bob-cli-5z.1](bob-cli-5z.1.md) | 2026-10-09 13:51:27 EDT |
| bob-cli | [`1a7914b`](https://github.com/bobs-org/bob-cli/commit/1a7914b9d5ca31d842195f2b2a56d7d1252a2370) | feat(complete): give the ==# name picker its override context | [bob-cli-5z.4](bob-cli-5z.4.md) | 2026-10-09 14:07:08 EDT |
| bob-cli | [`36df8b8`](https://github.com/bobs-org/bob-cli/commit/36df8b8afed540db39962472d83a153e5c3dbfb9) | feat(capture): execute == restarts with idle fallback and override JSON contract | [bob-cli-5z.2](bob-cli-5z.2.md) | 2026-10-09 14:15:02 EDT |
| bob-cli | [`999816c`](https://github.com/bobs-org/bob-cli/commit/999816cd77b1600fcefe961862cf3fccc878c9ce) | feat(capture): implement pomodoro swap execution with named override | [bob-cli-5z.3](bob-cli-5z.3.md) | 2026-10-09 14:43:16 EDT |
| bob-mac-capture | [`bob-mac-capture@6fc7b00`](https://github.com/bobs-org/bob-mac-capture/commit/6fc7b008ac842486e33096f9297372032922ca3e) | feat(capture): preview pomodoro override restart and swap as thin client | [bob-cli-5z.5](bob-cli-5z.5.md) | 2026-10-09 14:58:56 EDT |
| bob-mac-capture | [`bob-mac-capture@0cebe63`](https://github.com/bobs-org/bob-mac-capture/commit/0cebe63938b4c0af79a22b5bf58eab2e0fd0f21c) | feat(capture): surface pomodoro start override in ==# picker rows | [bob-cli-5z.6](bob-cli-5z.6.md) | 2026-10-09 15:11:25 EDT |
| bob-cli | [`4cc1281`](https://github.com/bobs-org/bob-cli/commit/4cc1281af196b39d8029fbaa85a17412450462fe) | fix(capture): spell the concrete == restart in the unnamed still-running hint | [bob-cli-5z](README.md) | 2026-10-09 15:39:52 EDT |
| bob-mac-capture | [`bob-mac-capture@ee19240`](https://github.com/bobs-org/bob-mac-capture/commit/ee19240cc7b123aae3e8b4ac9f7650ba01297f60) | fix(capture): unbreak the start card build for override variants | [bob-cli-5z](README.md) | 2026-10-09 15:40:41 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5z.2][1] | Need epic context for restart phase | 1 |
| read-by | [agent:bob-cli-5z.3][2] | epic scope decisions | 1 |
| read-by | [agent:bob-cli-5z.4][3] | epic status for phase ordering | 1 |
| read-by | [agent:bob-cli-5z.5][4] | Need epic DECISIONS and scope for phase 5z.5 | 1 |
| read-by | [agent:bob-cli-5z.6][5] | epic context | 1 |
| read-by | [agent:bob-cli-5z.land][6] | Need the epic scope, children, and linked plan file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.land/README.md

<!-- sase:referenced-by:end -->
