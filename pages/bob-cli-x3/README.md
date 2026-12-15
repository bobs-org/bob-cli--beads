# Bead: bob-cli-x3 — Three book-birth tests still assert the pre-e567457e '#task #prj #ref \[\[id\]\]' born ^prj line

[Bead Pages](../README.md) / bob-cli-x3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-x0.land` · **Size:** small
**Created:** 2026-12-11 12:49:36 EST · **Closed:** 2026-12-12 10:48:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wa][1] | e567457e from the bob-cli-wa land changed the born ^prj line these tests assert |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wa/README.md

<!-- sase:links:end -->

## Description

\## CI failure

Three book-birth tests fail on bob-cli master (`a6805039`, and on `df172ded` before it) because they still assert the old born `^prj` line shape.

- `src/native/highlights_ref/tests/book_birth.rs:79` `native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable` expects `#task #prj #ref [[ideas]]`.
- `tests/cli/highlights/scan_integration.rs:97` `highlights::scan_integration::v2_two_births_share_one_parent_and_settle` expects `#task #prj #ref [[alpha]]`.
- `tests/cli/highlights/book_state.rs:186` `highlights::book_state::progress_moves_state_and_the_current_chapter` does `replacen("- [ ] #task #prj", "- [x] #task #prj", 1)`, and then `assert_ne!` fails because the line no longer has that prefix.

**Root cause.** `e567457e` (bob-cli-wa land, "fix(books): land chaptered-book repairs from wa audit", "titled born ^prj") changed the born project line to the titled form: `- [/] Read [[ref/books/ideas|Ideas]]! #task #prj #ref [type:: READ] [created::…] ^prj`. The three tests were not updated. `just check` is red until they are.

**Fix.** Update the three assertions to the titled born-line shape that docs/books.md now documents. Do not revert the product change.

**Reproduce.**
`cargo test --lib missing_books_note_births_a_project_and_is_byte_stable`
`cargo test --test cli -- progress_moves_state_and_the_current_chapter v2_two_births_share_one_parent_and_settle`

Proposed by bob-cli-x0.1 (note #2, PROPOSED FOLLOW-UP). Re-confirmed and filed by the bob-cli-x0 land agent on 2026-12-11. The bob-cli-x0 epic did not cause it.

---

\## CI failure

- **Node:** `native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable (+ tests/cli highlights::book_state::progress_moves_state_and_the_current_chapter, highlights::scan_integration::v2_two_births_share_one_parent_and_settle)`

Deterministic assertion mismatch. The tests check a literal born ^prj line that e567457e deliberately changed. All three fail identically on clean master df172ded (bob-cli-x0.1 run) and again on a6805039 (bob-cli-x0 land, 2026-12-11), with the same panic lines each time.

## Notes

[2026-12-12T15:48:18Z · bob-cli-x9.1] Fixed by bob-cli-x9.1 (tests plus one docs row; no product change). Before, at f28ff13b: all three tests failed at book_birth.rs:79, scan_integration.rs:97 and book_state.rs:187, and they were the only failures on Ubuntu and macOS in release run 48926996429. After: all three pass, and `just check` exits 0. The two birth tests now assert the full titled line through `#task #prj #ref`; book_state closes the line ending in ^prj. The stale Reading task row in docs/books.md is corrected; `just docs-check` passes.

## +1 Evidence

> **+1** by `bob-cli-x2.land` · 2026-12-11 15:31:36 EST
> **Observed since:** 2026-12-11 14:52:30 EST
>
> Independent repro by bob-cli-x2 land agent on 73172297 + x2 lander working tree: just test (cargo test --workspace) fails exactly lib native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable, cli highlights::book_state::progress_moves_state_and_the_current_chapter, and cli highlights::scan_integration::v2_two_births_share_one_parent_and_settle; all other 14k+ tests pass. Proposed again as follow-ups by bob-cli-x2.3 and bob-cli-x2.4.

> **+1** by `1m2--code` · 2026-12-12 09:20:38 EST
> **Observed since:** 2026-12-12 08:06:09 EST
>
> Reproduced on athena, 2026-12-12, at 9ce4b7f3: the same three tests fail in 'just check' and on a clean detached checkout of the same commit. They were the only deterministic failures in two full runs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-x3: Three book-birth tests still assert the pre-e567457e '#task #prj #ref [[id]]' born ^prj line [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m2--code][1] | Check whether my +1 was recorded before retrying | 2 |
| read-by | [agent:bob-cli-x0.land][2] | Confirm the link and status landed after a timed-out command | 1 |
| read-by | [agent:bob-cli-x2.4][3] | Confirm it tracks the three pre-existing highlights failures seen in just check | 1 |
| read-by | [agent:bob-cli-x2.land][4] | Confirm the 3 book-birth test failures seen in just test are already tracked | 1 |
| read-by | [agent:bob-cli-x9.1][5] | Confirm it is still ready and unowned before closing | 2 |
| read-by | [agent:bob-cli-x9.5][6] | See how earlier phases of this epic closed their task beads | 1 |
| read-by | [agent:research.6i.cld][7] | Confirm the stale-test evidence before ranking it as the gate opener | 1 |
| read-by | [agent:research.6i.final][8] | Lead researcher: verify status and size for consolidated bug-fix ranking | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1m2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x0.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cld/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md

<!-- sase:referenced-by:end -->
