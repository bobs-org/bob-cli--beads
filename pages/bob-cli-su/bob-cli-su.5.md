# Bead: bob-cli-su.5 — Mac armed-expansion keys and accelerator underlines

[Bead Pages](../README.md) / [bob-cli-su](README.md) / bob-cli-su.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1io](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1io.md) · **Assignee:** `bob-cli-su.5` · **Size:** medium
**Created:** 2026-12-01 14:58:17 EST · **Closed:** 2026-12-01 22:36:06 EST
**Plan:** [202612/capture\_type\_unique\_prefix\_expansion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_type_unique_prefix_expansion.md)

## Description

mac-arm-keys: in bob-mac-capture, add keys to the armed expansion. Tab inserts the type lead or is consumed. A Return grace window applies. Remaining name letters are absorbed on `=`/`x=` only, and one redundant Space on `#`. Underline each menu row's accelerator, update the docs, and gate on exact-SHA macOS CI.

## Notes

[2026-12-02T02:26:14Z · bob-cli-su.5] Portable CaptureCore tests passed (3002, 0 failures). bob-cli docs-check passed. epic-symbols empty. Mac host was offline so AppKit typecheck-tests is unverified. Remaining: Scripts/macos-ci-check on the Mac tree, then close this phase.

[2026-12-02T02:53:02Z · bob-cli-su.5--1] macos-ci-check Test crashed in testReturnAfterGraceSubmitsTheExpandedDraft (run 46795360348): Return fired before the expanded parse/grammar stamp so submit dropped, then writes[0] fatal-indexed an empty array and killed xctest. Test now waits for the expanded parse, restamps grammar, and uses writes.first.

[2026-12-02T03:36:06Z · bob-cli-su.5--2] Tab/lead, 350ms Return grace including held Return, =/x= overtype, # one Space, accelerator underlines; portable CaptureCore tests passed; docs-check passed; macos-ci-check exact-SHA green after after-grace Return test wait-for-parse fix

## Dependencies

- **Depends on:** [bob-cli-su.4](bob-cli-su.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-su.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.5.md) | [bob-cli-su.5](bob-cli-su.5.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d641186`](https://github.com/bobs-org/bob-cli/commit/d641186526a095207556ef695a94c5bf729ec2f8) | docs(capture): complete unique-prefix expansion Mac apply decision | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:28:01 EST |
| bob-mac-capture | [`bob-mac-capture@79ab6a1`](https://github.com/bobs-org/bob-mac-capture/commit/79ab6a1539decea1a44ffdb725af70863f3f14e7) | feat(capture): add armed-expansion keys and accelerator underlines | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:28:24 EST |
| bob-mac-capture | [`bob-mac-capture@d851150`](https://github.com/bobs-org/bob-mac-capture/commit/d851150b2534d4419bef69ab4be5dee0198a1f25) | test(capture): wait for expanded parse before after-grace Return | [bob-cli-su.5](bob-cli-su.5.md) | 2026-12-01 21:54:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-su.5--1][1] | Need the phase scope, design file, notes, and whether earlier work landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-su.5.md

<!-- sase:referenced-by:end -->
