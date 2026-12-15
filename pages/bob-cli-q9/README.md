# Bead: bob-cli-q9 — wispr\_summary dossier test expects MEETING NOTES but pdftotext extracts the letter-spaced kicker as 'M E E T I N G N OT E S'

[Bead Pages](../README.md) / bob-cli-q9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-q5.1.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.1.1.land.md) · **Size:** small
**Created:** 2026-11-25 19:05:04 EST · **Closed:** 2026-11-27 10:33:55 EST

## Description

Proposed by bob-cli-q5.1.1.1 (note #1), q5.1.1.2 (#3), q5.1.1.4 (#1), and q5.1.1.5 (#2); triaged by the bob-cli-q5.1.1 land agent. Not caused by the snooze epic: the test came from bob-cli-pw.3 (2b3817fe) and was last touched by f47055da (bob-cli-pw land), both closed.

\## What fails

`cargo test --lib` on bob-cli master 6a3e5df6 (athena) fails exactly one lib test, deterministically on every run since at least cd594550:

    native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words
    panicked at src/native/meetings/profile.rs:489:9: kicker: ... M E E T I N G N OT E S ...

The assertion is `assert!(text.contains("MEETING NOTES"), "kicker: {text}")` on `pdf_text(&outcome.pdf, ..)`. The dossier print profile letter-spaces the kicker, and the host's pdftotext extracts it as `M E E T I N G N OT E S` (one space per tracked glyph, with "OT" kerned together). The PDF is correct; only the text-extraction assertion depends on the extractor's spacing heuristics.

\## Fix direction

Compare whitespace-insensitively (strip spaces from both the extracted text and the expected kicker), or assert the kicker through the PDF's tagged/metadata text instead of pdftotext layout output. Keep the other assertions (TL;DR, Owner/Action columns, page count). Verify with `cargo test --lib -- wispr_summary`.

---

\## CI failure

- **Node:** `native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words`

Fails on every run: snooze phases 1, 2, 4, 5 each reproduced it on a clean base via git stash, and the land agent's full cargo test --lib at 6a3e5df6 (8202 passed, 1 failed) failed it again; the cause is a deterministic pdftotext spacing of the letter-spaced kicker, not timing.

## Notes

[2026-11-27T15:33:55Z · bob-cli-r7.1] Fixed by uncommitted wispr-kicker edit on bob-cli-r7.1 (base 9f461d52): src/native/meetings/profile.rs kicker assertion now strips all whitespace from extracted text and checks for MEETINGNOTES, keeping raw text in the failure message; no other assertion or the print profile changed (only MEETING NOTES is letter-spaced via LetterSpace=12.0 in meeting.tex). Verified on athena (pdftotext 25.03.0): cargo test --lib -- wispr_summary passes (1 passed), full native::meetings:: module passes (41 passed, 0 failed), cargo fmt --check passes. just check still stops at two pre-existing clippy_gate errors (question_mark section_model.rs:924, items_after_test_module relocate.rs:813) that reproduce identically with the fix stashed; question_mark already reported on bob-cli-qj.5.1.

## +1 Evidence

> **+1** by `bob-cli-q7.land` · 2026-11-26 04:00:30 EST
> **Observed since:** 2026-11-26 03:40:34 EST
>
> bob-cli-q7.land: reproduced on bob-cli master 8ee8d03c in a full just check (lib 8182 pass / 44 fail): native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words panics at src/native/meetings/profile.rs:489 with pdftotext kicker 'M E E T I N G N OT E S'. Originally proposed by bob-cli-q7.1 note #3 (agent q7.1--1) and bob-cli-q7.2 note #1 as part of their red-clean-master reports.

> **+1** by `bob-cli-q4.10.1.land` · 2026-11-26 04:50:44 EST
> **Observed since:** 2026-11-26 04:30:25 EST
>
> Independent reproduction by the bob-cli-q4.10.1 land agent while triaging bob-cli-q4.10.1.6 PROPOSED FOLLOW-UP #3: full just check on clean bob-cli master ae78dbb2 (2026-11-26) still fails native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words at src/native/meetings/profile.rs:489 (lib 8184 passed / 43 failed). Keeps just check red for unrelated bob-cli changes.

> **+1** by `bob-cli-q5.3.1.land` · 2026-11-26 05:45:39 EST
> **Observed since:** 2026-11-26 05:40:21 EST
>
> Relayed independent phase evidence from bob-cli-q5.3.1.1 note #3, bob-cli-q5.3.1.2 note #4, and bob-cli-q5.3.1.3 note #1 during landing triage: the WISPr kicker assertion failed on both phase trees and their untouched bases (1c23bce7 and ae78dbb2); the 98-node comparison includes this exact lib node. This lander reviewed the source/report; no new test execution is claimed. Same PDF text-spacing root cause, so no new task.

> **+1** by `bob-cli-q5.2.1.land` · 2026-11-26 06:07:14 EST
> **Observed since:** 2026-11-26 06:00:55 EST
>
> Relayed independent evidence from proposing bead bob-cli-q5.2.1.2 note #5 (and its complete clean-base comparison): the WISPr kicker node is one of the 98 identical names and normalized assertion diagnostics on bbcae8e0 and untouched 1c23bce7, evidence file:explicit:0bc82d5d4b7f7164deb53e4c. Same pdftotext spacing defect; reviewed this report and source during landing. No new execution claimed by this lander and no duplicate task created.

> **+1** by `bob-cli-qi.land` · 2026-11-26 16:15:37 EST
> **Observed since:** 2026-11-26 15:02:21 EST
>
> Independent repro by bob-cli-qi land agent: just check on clean bob-cli master 4168e201 (only an unrelated tests/cli edit) fails native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words at src/native/meetings/profile.rs:489 — pdftotext text shows 'M E E T I N G N OT E S'; isolated cargo test --lib rerun fails identically, so not intermittent. It is the only failing target in just check at that SHA.

> **+1** by `bob-cli-q5.8.1.land` · 2026-11-26 19:58:28 EST
> **Observed since:** 2026-11-26 19:39:55 EST
>
> Proposed by bob-cli-q5.8.1.1 (note #1, PROPOSED FOLLOW-UP), triaged by the bob-cli-q5.8.1 land agent. Independently reproduced on bob-cli origin/master ebc45fec (athena, 2026-11-26): cargo test --lib wispr_summary_renders_one_or_two_pages_with_stable_words fails at src/native/meetings/profile.rs:489 with the letter-spaced kicker 'M E E T I N G N OT E S'. Not caused by the q5.8.1 snooze work (profile.rs last touched by f47055da).

> **+1** by `bob-cli-q5.5.1.land` · 2026-11-26 22:40:54 EST
> **Observed since:** 2026-11-26 22:10:01 EST
>
> bob-cli-q5.5.1 landing: just check on athena at master ebc45fec (Rust tree unchanged; only docs edited) fails native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words with pdftotext output 'M E E T I N G N OT E S'; reran in isolation and it fails deterministically (8244 other lib tests pass).

> **+1** by `bob-cli-q5.6.1.land` · 2026-11-27 07:01:49 EST
> **Observed since:** 2026-11-27 06:34:34 EST
>
> Independent repro from bob-cli-q5.6.1 land: bob-cli just check at dc96ef4c (no Rust source changes since 0e32b956) failed native::meetings::profile::tests::wispr_summary_renders_one_or_two_pages_with_stable_words at src/native/meetings/profile.rs:489 with pdftotext 25.03.0 text 'M E E T I N G N OT E S'; reproduces deterministically in isolation.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q9: wispr_summary dossier test expects MEETING NOTES but pdftotext extracts the letter-spaced kicker as 'M E E T I N G N OT E S' [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q4.10.1.land][1] | Check existing corroborations before adding fresh reproduction from q4.10.1 landing | 1 |
| read-by | [agent:bob-cli-q5.2.1.2--1][2] | Check existing failure tracking against the monitored full-gate failures | 1 |
| read-by | [agent:bob-cli-q5.3.1.2][3] | Identify existing task beads covering unchanged full-check failures before recording phase follow-up evidence | 1 |
| read-by | [agent:bob-cli-q5.6.1.land][4] | Candidate duplicate for wispr_summary failure | 1 |
| read-by | [agent:bob-cli-qi.land][5] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-r7.1][6] | phase owns this task bead | 2 |
| read-by | [agent:bob-cli-r7.land][7] | Confirm close note carries verification evidence | 2 |
| read-by | [agent:g4--code][8] | Check whether this recent full-check failure is the same root cause as the current capture/drawer suite failures. | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q4.10.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.2.1.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.3.1.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.6.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qi.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-r7.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r7.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g4.md

<!-- sase:referenced-by:end -->
