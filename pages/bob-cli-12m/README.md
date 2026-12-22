# Bead: bob-cli-12m — Mac Capture sends Bob decomposed text, so byte offsets are wrong after an accented letter

[Bead Pages](../README.md) / bob-cli-12m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.land/README.md) · **Size:** medium
**Created:** 2026-12-22 06:29:32 EST

## Description

Bob Mac Capture starts `bob` through Foundation's `Process`, which decomposes its
arguments on macOS. A draft with `é` (bytes `c3 a9`) reaches Bob as `e` plus U+0301
(`65 cc 81`).

Effects:

- Every byte offset Bob returns after an accented letter is one too high per letter, so
  spans, picker replacement ranges, and rewrites miss their place.
- Captured text is likely stored decomposed in the vault. This part was not checked.
- Pickers show no **In this capture** rows for such drafts. bob-mac-capture 5fbaf5fe
  withholds `--draft-candidates` for them through
  `BobProcessClient.argumentKeepsItsBytes`
  (`Sources/CaptureCore/BobProcessClient.swift:464`), because an edit at a wrong offset
  would damage the draft.

The defect is older than that commit. The gate only avoids one symptom.

Fix: hand the draft to Bob without `Process` rewriting it, either with `posix_spawn` or
through standard input or a file. Then remove `argumentKeepsItsBytes` and the sentence
about accented letters in `docs/relationship-pickers.md` ("In this capture").

Proposed by bob-cli-11x.7 (note #7). Triaged by the bob-cli-11x land agent, who read the
gate at bob-mac-capture 64eb0e17 but did not rerun the Swift program.

---

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/BobProcessClient.swift (argumentKeepsItsBytes and every Process launch of bob)`

On a Mac, pass a string holding é (c3 a9) as a Process argument and print the bytes the child receives: 65 cc 81. In Mac Capture, type a draft with é and then open a picker after it.

Drafts with accented letters get misplaced highlights and picker edits, and no In this capture rows.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12m: Mac Capture sends Bob decomposed text, so byte offsets are wrong after an accented letter [open]"]
```
