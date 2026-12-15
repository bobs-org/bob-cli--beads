# Bead: bob-cli-j3 — docs/capture.md says %n after a project-note seal opens Pomodoro-name completion; it is # (and %n there is refused)

[Bead Pages](../README.md) / bob-cli-j3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.3x.cld` · **Size:** small
**Created:** 2026-11-09 10:48:26 EST · **Closed:** 2026-11-17 11:07:37 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/q4_weekly_reviews_v2_redraft.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/q4_weekly_reviews_v2_redraft.md

<!-- sase:links:end -->

## Description

In the capture-parse modes paragraph, docs/capture.md:8327 reads '... `@:<id>@` needs a route, a `%n` after the seal opens Pomodoro-name completion, and a completed seal offers no picker.' The parser behaves differently: a `#` after the seal opens Pomodoro-name completion, and `%n` after the seal is a pomodoro_note_conflict. Root cause (high confidence): a stale remnant of the trailing-`#` → `%n` Pomodoro-note rename (the `%n` reference heading still uses anchor {#trailing-hash}). Fix: change `%n` back to `#` in that sentence and grep capture.md / reference/capture-syntax.md for other over-eager `#`→`%n` substitutions near project-note seals.

---

\## Bug

- **Location:** `docs/capture.md:8327 (capture-parse modes paragraph, project-note seal pickers)`

With BOB_DIR set to an empty scratch vault, run: bob capture-parse -f json -- 'Ship it @work:intake@#' → mode pomodoro_project_note, needs [pomodoro_name]. Then: bob capture-parse -f json -- 'Ship it @work:intake@ %n' → diagnostics [pomodoro_note_conflict]; and glued 'Ship it @work:intake@%n' → invalid_project_note_marker. Observed with bob 0.5.0 on 2026-11-09.

Low: misleading contract docs for capture-parse consumers (Mac Capture authors, agents). It also confuses the pending notebook design, which proposes giving %n a new meaning after the ^ seal.

## Notes

[2026-11-10T05:19:06Z · bob-cli-j8.4] Fixed in bob-cli-j8.4 without closing this bead. The capture-parse modes paragraph in docs/capture.md no longer claims that `%n` after a project-note seal opens Pomodoro-name completion. It now says a completed seal offers no picker; a `%n` after a complete `@parent^id@` caret seal creates a notebook; and a `%n` after a colon seal, an incomplete caret, or a `#name` suffix is `pomodoro_note_conflict`.

[2026-11-17T16:07:37Z · 1dh] Obsolete: ab021e2d (bob-cli-j8.4) removed the wrong "%n after the seal opens Pomodoro-name completion" sentence; docs/capture.md now documents pomodoro_note_conflict. Verified during 2026-11-17 bead triage.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-j3: docs/capture.md says %n after a project-note seal opens Pomodoro-name completion; it is # (and %n there is refused) [closed]"]
```
