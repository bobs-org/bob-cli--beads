# Bead: bob-cli-ya — heading\_words drops underscores inside an unaliased wikilink ("See \[\[a\_note\]\]" → "see anote")

[Bead Pages](../README.md) / bob-cli-ya

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) · **Size:** small
**Created:** 2026-12-15 00:32:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y7][1] | Follow-up triaged from epic bob-cli-y7's phase notes |
| related | [bead:bob-cli-yb][2] | Both edit tests/fixtures/prose/heading_words.json and its bob-plugins copy; land one before re-copying the other |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y7/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yb/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y7.1 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-y7
land agent. It predates the epic. bob-cli-y7.1 recorded the current behavior as-is in
the shared fixture tests/fixtures/prose/heading_words.json, so bob-plugins'
`beatsHeadingWords` (241tl, byte-parity since bob-cli-y7.3) copies it exactly.

Root cause: `strip_inline_markup` in src/native/prose/sections.rs (line ~87), which
`heading_words` calls, runs `replace_wikilinks` first and then strips emphasis. By then
the wikilink's target is plain text, so a single `_` inside it reads as emphasis and is
dropped:
"See [[a_note]]" → "see anote" instead of "see a note" (or "see a_note").

The fix changes heading words, so it changes matching for any album label/heading pair
that relies on today's output. Update all of these together:
1. The Rust function.
2. The fixture case.
3. The fixture copy in bob-plugins scripts/fixtures/prose/heading_words.json.
4. The plugin's `beatsHeadingWords` mirror. Test with `npm test` and `bob plugins sync`.

Check every other `strip_inline_markup` caller before changing the function itself,
because a fix may belong in `replace_wikilinks` instead (for example, emitting the
target with its `_` protected). Before switching, check the live albums for a choice label or `prose.sections` entry
whose words would change, with `bob albums report -f json` on every prose-bound album.

---

\## Bug

- **Location:** `src/native/prose/sections.rs strip_inline_markup / replace_wikilinks (heading_words), plus the bob-plugins beatsHeadingWords mirror and both fixture copies`

`cargo test heading_words` shows the fixture case: input `See [[a_note]]` expects
`see anote`. Add a heading `## See [[a_note]]` to a bound prose note: its words are
`see anote`, so a choice labelled "See a note" does not match it.


A heading that links an underscore-named note fails to match the album choice a reader would expect, so Align proposes a spurious add/rename and the merged Outline shows the section as not in album.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ya: heading_words drops underscores inside an unaliased wikilink (\"See [[a_note]]\" → \"see anote\") [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Confirm triage links and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
