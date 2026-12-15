# Bead: bob-cli-fo — docs-check capture token coverage fails: four capture-syntax token rows lack search\_smoke.yml literal queries

[Bead Pages](../README.md) / bob-cli-fo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fk.land` · **Size:** small
**Created:** 2026-11-02 00:40:00 EST

## Previously Closed

> ↺ Closed 2026-11-17T16:06:12Z · done
>
> Verified obsolete during 2026-11-17 task-bead triage
>
> Reopened 2026-12-03T13:46:46Z by a +1 from @1jf--code

## Description

Proposed by bob-cli-fk.5 (note #4) during the bob-cli-fk landing; not caused by epic bob-cli-fk.

`just docs-check` on bob-cli master 37e68c09 (with only the bob-cli-fk landing's agenda `buffer_part` compile fix applied) fails one documentation unit test:

\```
FAILED tools/docs/tests/test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading
AssertionError: capture token spellings without a literal search query at their heading:
'=/[base][#type…]' at #equals-split, '=*[source]#destination[#destination…]' at #equals-merge,
'@route+block-id#drawer' at #plus-child-section, '- #drawer with nested notes' at #drawer-bullets
\```

Root cause: commit 42dd9453 ("docs: refresh capture syntax and JSON contracts") added four token-index rows to `docs/reference/capture-syntax.md` without matching literal-query cases in `docs/_meta/search_smoke.yml`. Both 42dd9453 and 8c0dce81 recorded the same failure in their commit messages (docs-only scope left test data untouched). Every other docs-check stage passes.

Fix: add one search_smoke.yml case per missing spelling whose query is the literal token and whose expected anchor is the heading listed above, then rerun `just docs-check`.

---

\## CI failure

- **Node:** `tools/docs/tests/test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading`

Deterministic static check: the test reads docs/reference/capture-syntax.md and docs/_meta/search_smoke.yml and reports the same four missing spellings on every run (reproduced by 42dd9453, 8c0dce81, bob-cli-fk.5, and the bob-cli-fk landing).

## Notes

[2026-11-02T09:55:18Z · bob-cli-fn.land] Landing triage of bob-cli-fn.1 note #2 and fn.2 note #4: the exact missing-query issue is already fixed by 8a9ec685 (adds all four search_smoke.yml literals). On current bob-cli HEAD 35c46693, uv run --project tools/docs python -m pytest tools/docs/tests/test_capture_token_coverage.py -q passes both tests. No current reproduction and no duplicate task created; this records resolution evidence for the existing task.

[2026-11-16T14:46:39Z · bob-cli-ly.land] Resolution evidence from the bob-cli-ly land agent: just docs-check on bob-cli master 122c7fcf passes every gate, including tools/docs/tests/test_capture_token_coverage.py::test_every_capture_token_has_a_literal_query_at_its_heading (448 docs unit tests passed). The '//<query>' row that bob-cli-ly's landing note corroborated here was fixed by 122c7fcf (search_smoke.yml // entry), and the four spellings this task names no longer fail. Left open for its owner to close.

[2026-11-17T16:06:12Z · 1dh] Obsolete: 8a9ec685 added the four missing search_smoke.yml literal queries and 122c7fcf (2026-11-16, after the last +1) added the `//` entry; test_capture_token_coverage.py passes at f6924787. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-go.10.1.land` · 2026-11-04 08:35:33 EST
> **Observed since:** 2026-11-04 08:08:01 EST
>
> Recurrence proposed by bob-cli-go.10.1.5 note #1, reproduced by the bob-cli-go.10.1 landing on master d25080e1 and on pre-epic 3741ce2e: uv run --project tools/docs pytest tools/docs/tests/test_capture_token_coverage.py fails test_every_capture_token_has_a_literal_query_at_its_heading with "'@route+id @route+id' at #plus-child-target-run". The row came from target-run docs (66828cfd era); search_smoke.yml only has the prose query '@route+id @route+id applies to several tasks', not the literal spelling. Same remediation: add a literal-token search_smoke.yml case at /reference/capture-syntax/#plus-child-target-run. Not caused by bob-cli-go.10.1; transfer rows added by that epic pass.

> **+1** by `bob-cli-lt.land` · 2026-11-16 00:56:15 EST
> **Observed since:** 2026-11-15 23:23:31 EST
>
> bob-cli-lt.land docs-check: test_every_capture_token_has_a_literal_query_at_its_heading now misses '//<query>' at #double-slash-picker. Same static token-index vs search_smoke.yml gap. Caused by in-progress epic bob-cli-ly (Go To Notes), not by bob-cli-lt. Noted on bob-cli-ly.

> **+1** by `1jf--code` · 2026-12-03 08:46:46 EST
> **Observed since:** 2026-12-03 08:46:46 EST
>
> Reproduced after the 2026-11-17 close on bob-cli HEAD 1b566fd65944fc8fcb46f2116ebc337c38e04ccd: the same deterministic token-coverage node fails because the /query and //query headings lack literal search-smoke cases. The older four spellings were fixed before close; this recurrence comes from the active slash-picker grammar change.
>
> **References:** [plan:202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

> **+1** by `bob-cli-t1.15.land` · 2026-12-03 09:02:29 EST
> **Observed since:** 2026-12-03 08:54:44 EST
>
> Landing bob-cli-t1.15, proposal t1.15.3 note #4: independently reproduced test_every_capture_token_has_a_literal_query_at_its_heading on 8426786c (1 failed, 1 passed). Missing literal queries are backslash query and double-backslash query at slash-picker/double-slash-picker. Existing bob-cli-tk.1 owns reverting these grammar examples; no duplicate.

## References

- [plan:202612/slash\_goto\_dot\_hash\_alias.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/slash_goto_dot_hash_alias.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fo: docs-check capture token coverage fails: four capture-syntax token rows lack search_smoke.yml literal queries [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1jf--code][1] | Compare the existing capture token coverage failure report to this reproduction | 1 |
| read-by | [agent:bob-cli-go.10.1.land][2] | Need the candidate report for token-coverage duplicate check | 1 |
| read-by | [agent:bob-cli-ly.land][3] | Check status of task corroborated by bob-cli-ly follow-ups | 1 |
| read-by | [agent:bob-cli-q8.3][4] | Check whether the search-smoke failure is already tracked by a task bead | 1 |
| read-by | [agent:bob-cli-sg.land][5] | Compare the new search-smoke failure with earlier token-coverage follow-up | 1 |
| read-by | [agent:bob-cli-t2.land][6] | Need the candidate report | 1 |
| read-by | [agent:research.3b.mus][7] | research top beads needs final ranking details | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jf.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-go.10.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ly.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q8.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sg.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.mus/README.md

<!-- sase:referenced-by:end -->
