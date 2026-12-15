# Bead: bob-cli-ba — Highlights quotes lose hard-wrapped lines that start with '# ' and render the rest of the quote as a Comment

[Bead Pages](../README.md) / bob-cli-ba

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.2d.cld` · **Size:** medium
**Created:** 2026-10-24 06:44:00 EDT · **Closed:** 2026-10-24 08:34:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-9o][1] | Both touch highlight ^h- identity; fixing the quote boundary changes the quote text and so re-mints the two affected IDs |
| related | [bead:bob-cli-bf][2] | Same quote-continuation defect class; ba fixed linked-page sidecars only (is_quote_continuation_line), bf is the color-grouped shape |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-9o/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bf/README.md

<!-- sase:links:end -->

## Description

\## What is wrong

In linked-page Highlights sidecars, a highlight's hard-wrapped quote can contain a
physical line that starts with `# ` (a shell or code comment in the highlighted text),
written without a leading `>`. `is_quote_continuation_line`
(`src/native/highlights_ref/sidecar_render.rs`) rejects any `is_markdown_heading` line,
so the quote ends early at that line. `parse_sidecar_chunk`
(`src/native/highlights_ref/sidecar.rs`) then sends the rest of the quote to the comment
side and filters the heading-shaped line out entirely. Result: highlighted words are
silently dropped and the remainder of the quote is rendered as a `[!note] Comment`.

\## Reproduction (real vault data, read-only)

1. `~/bob/lib/docs/gastown_readme.textbundle/text.markdown` lines 150-157: quote lines
   `> # Set custom agent command` ... `> --thinking low"` are followed by the bare line
   `# Set default agent`, then `gt config default-agent`, then `> claude-glm`.
   `~/bob/ref/docs/gastown_readme.md` lines 79-83 render the quote without
   "Set default agent" and show `Comment gt config default-agent > claude-glm`.
2. `~/bob/lib/chat/sase_listen_antennapod_setup.md` line 63: bare `# should start with <?xml`
   inside a quote. `~/bob/ref/chat/sase_listen_antennapod_setup.md` lines 51-55 drop that
   line and render `Comment > … <rss`.

A read-only awk scan of all 178 sidecars under `~/bob/lib` found exactly these two
cases of a `#`-led line directly after a `>` line. Real user comments are always
separated from their quote by a blank line (161 of 161 comments after a blank line;
0 list-style comments directly after a quote line).

\## Likely fix

In linked style, treat a heading-shaped line that immediately follows a quote line
(no blank line between) as quote continuation text unless it is a page heading or an
annotation-date header. Keep the comment side starting only after a blank line.
Expect a one-time `^h-` re-mint (and tombstone) for the two affected highlights, since
their quote text changes; decide whether to accept that or add a reuse rule.

\## Why it matters now

The planned section-annotation feature (`# <name>` declarations in Highlights notes)
must not read these quote lines as section declarations; the same boundary rule fixes
both.

---

\## Bug

- **Location:** `src/native/highlights_ref/sidecar_render.rs::is_quote_continuation_line; src/native/highlights_ref/sidecar.rs::parse_sidecar_chunk`

Compare ~/bob/lib/docs/gastown_readme.textbundle/text.markdown lines 150-157 with ~/bob/ref/docs/gastown_readme.md lines 79-83, and ~/bob/lib/chat/sase_listen_antennapod_setup.md line 63 with ~/bob/ref/chat/sase_listen_antennapod_setup.md lines 51-55: the bare `# ...` quote line is missing from the rendered quote and the rest of the quote appears as a Comment callout.


Highlighted words vanish from two ref notes (gastown_readme p.8, sase_listen_antennapod_setup p.4) and quote text is shown as a user Comment in Obsidian, bob ref show, and the Mac Refs inspector.

## Notes

[2026-10-24T12:03:38Z · bob-cli-an.6.6.6.5.1] Phase bob-cli-an.6.6.6.5.1 implemented the quote/heading boundary: linked-style `# ` wrap after a `>` line is continuation (except page headings and annotation-date headers). highlight_id_on_quote_fix=remint. Live sidecars now parse with the `# ` line inside the quote and no Comment remainder. Live ref notes still show the old truncated quotes until the next highlights sync, which will remint/tombstone the two ^h- ids. Leave this task open for the lander.

[2026-10-24T12:34:35Z · bob-cli-bd.1] Absorbed by bob-cli-bd.1 gates: linked-style hard-wrapped '# ' quote lines now stay quote text (except ##### date headers) via is_quote_continuation_line; verified by 2 new fixture tests mirroring the gastown/antennapod sidecars plus full highlights_ref suite (631 passed), fmt clean, clippy gate clean, dry-run vault scan byte-identical. No commit; change lives uncommitted in bd.1 workspace.

[2026-10-24T13:28:08Z · bob-cli-an.6.6.6.5.land] Lander bob-cli-an.6.6.6.5 recheck (2026-10-24): already closed by bob-cli-bd.1. The implementation on master is bob-cli-an.6.6.6.5.1's 215d93c7 (is_quote_continuation_line accepts heading-shaped wrap lines; page headings and ##### date headers still bound the quote). bd.1's later 6ec2f16a rebased onto it, added only level-aware page headings plus fixture tests, and left no duplicate logic. Live vault recovered at vault commit deae6fd9 (kellys-mbp 08:30): ref/docs/gastown_readme.md:79 and ref/chat/sase_listen_antennapod_setup.md:51 keep '# Set default agent' / '# should start with <?xml' inside the quote, with no Comment. highlight_id_on_quote_fix=remint honored: new ids h-f390132f0287 and h-b3126bcac3cf, old h-93e1d7136bfa and h-43e982a8c300 kept as tombstones. The lander removed 215d93c7's non-hermetic test live_vault_heading_shaped_quotes_stay_in_quote_when_present (it read /home/bryan/bob); hermetic fixture coverage stays. Color-grouped sidecars have the same symptom from a different gate (linked_page_style); filed as bob-cli-bf.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ba: Highlights quotes lose hard-wrapped lines that start with '# ' and render the rest of the quote as a Comment [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.1][1] | Need task evidence and remaining work for highlight-quote-heading phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.land][2] | Lander of bob-cli-an.6.6.6.5 rechecking evidence before closing this task | 1 |
| read-by | [agent:bob-cli-bd.1][3] | gates phase absorbs this bead | 2 |
| read-by | [agent:research.2d.final][4] | Verify cld-filed quote/heading parser bug that gates section declarations | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-bd.1/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2d.final/README.md

<!-- sase:referenced-by:end -->
