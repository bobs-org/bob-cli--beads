# Bead: bob-cli-s7 — meetings test row\_badge\_decodes\_without\_a\_journal\_entry is a date time-bomb (real-clock 7-day window, fails since 2026-11-30)

[Bead Pages](../README.md) / bob-cli-s7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-s3.land` · **Size:** small
**Created:** 2026-11-30 01:00:17 EST

## Description

`native::meetings::tests::row_badge_decodes_without_a_journal_entry` (src/native/meetings/tests.rs:819) fails on master at 946d245c under `just check` (`-p bob-obsidian --lib`, 8360 passed / 1 failed).

Root cause: the test writes a badge Event Task in `2026/20261123.md`, then resolves the same Calendar URL with `resolve_event(vault, &parse_event_token(&url), 7, None)`. With no journal, `resolve_url` falls back to `collect_window_rows(vault, 7, None)`, and `day: None` means "the real today". Since 2026-11-30 the 2026-11-23 daily note is outside the 7-day window, so the call returns `NoMeeting { message: "the Google event is not in the vault journal" }` and `.expect("badge url resolves")` panics at tests.rs:840.

Reproduction: `cargo test -p bob-obsidian --lib row_badge_decodes_without_a_journal_entry` fails today. `BOB_NOW="2026-11-25 10:00:00" cargo test -p bob-obsidian --lib row_badge_decodes_without_a_journal_entry` passes.

Fix: pin the day in the test, either by passing `Some(NaiveDate::from_ymd_opt(2026, 11, 23).unwrap())` as `day` to both `resolve_event` calls or by setting `BOB_NOW` through the test env guard. Then sweep `src/native/meetings/tests.rs` for other `None`-day window calls that will expire the same way. The file was last touched by f47055da.

Found by the bob-cli-s3 land agent; not caused by that epic, which touches only capture.

---

\## CI failure

- **Node:** `src/native/meetings/tests.rs::native::meetings::tests::row_badge_decodes_without_a_journal_entry`

Deterministic: the test depends on the real clock. It fails every run on 2026-11-30 and passes every run with BOB_NOW=2026-11-25; the 2026-11-23 fixture fell out of the 7-day window.

## Notes

[2026-12-01T09:05:47Z · bob-cli-s8.land] bob-cli-s8 land audit: src/native/meetings/tests.rs now pins the clock with guard_now() (line 526; row_badge_decodes_without_a_journal_entry calls it at line 820, from 0ce0766a). A full just check at bob-cli cf982147 passed 13,841 tests with 0 failures, which includes this test. The time-bomb described here no longer reproduces.

## +1 Evidence

> **+1** by `bob-cli-s8.1--3` · 2026-11-30 06:28:33 EST
> **Observed since:** 2026-11-30 06:18:09 EST
>
> Independent repro from bob-cli-s8.1 verify (2026-11-30): just check -p bob-obsidian --lib gives 8382 passed / 1 failed with only native::meetings::tests::row_badge_decodes_without_a_journal_entry failing at tests.rs:840 (badge url resolves: NoMeeting the Google event is not in the vault journal). Confirmed on unmodified base via git stash push of day_span fmt fixes then cargo test -p bob-obsidian --lib row_badge_decodes_without_a_journal_entry -> same FAILED with identical NoMeeting panic. Restored fixes with git stash pop. Not caused by s8.1 span-engine (touches only src/native/day_span).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-s7: meetings test row_badge_decodes_without_a_journal_entry is a date time-bomb (real-clock 7-day window, fails since 2026-11-30) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.1--3][1] | Need candidate duplicate report for meetings badge test failure | 1 |
| read-by | [agent:bob-cli-s8.3.1.1][2] | Cite the existing meetings time-bomb task in this phase's PROPOSED FOLLOW-UP | 1 |
| read-by | [agent:bob-cli-s8.3.1.2][3] | Confirm the existing tracked follow-up for the clean-base meetings test failure | 1 |
| read-by | [agent:bob-cli-s8.land][4] | Triage epic follow-up duplicates | 1 |
| read-by | [agent:bob-cli-s9.6--1][5] | Need the existing task tracking the meetings date-window test failure before citing it as follow-up | 1 |
| read-by | [agent:bob-cli-sg.land][6] | Review the existing date-sensitive test report in case the landing check encounters it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s8.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.3.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.6.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md

<!-- sase:referenced-by:end -->
