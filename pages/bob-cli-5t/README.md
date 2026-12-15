# Bead: bob-cli-5t — return\_links filter tests pin Pandoc's \\hyperref form; Pandoc 3.1.3 emits \\hyperlink and 9 tests fail

[Bead Pages](../README.md) / bob-cli-5t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-5s.land` · **Size:** small
**Created:** 2026-10-09 07:53:21 EDT · **Closed:** 2026-10-23 17:16:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-4u][1] | Precedent: same class of Pandoc-version-pinned assertion fixed in create.rs |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-4u/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bob-cli-5s.1 (note #1) and again by bob-cli-5s.9 (note #2) during epic bob-cli-5s; recorded by bob-cli-5s.land. Not caused by bob-cli-5s: the failing tests and src/native/highlights_ref/return_links.rs come from epic bob-cli-5j (commits d4fab34, 6fb936d, 39915c5, 2026-10-07), and bob-cli-5s never touched that file.

Repro (bob-cli master b6ba7c3, apollo, pandoc 3.1.3): `cargo test --lib return_links` -> 18 passed, 9 failed, deterministically (reproduced by bob-cli-5s.1, bob-cli-5s.9 via git stash on a clean tree, and the land agent).

Failing tests (all in native::highlights_ref::return_links::tests): filter_leaves_image_description_spans_untagged, filter_leaves_non_capable_targets_untagged, filter_leaves_skip_context_links_untagged, filter_numbers_github_duplicates_and_rejects_ambiguous_aliases, filter_places_div_span_and_needspace_rows, filter_prefers_real_ids_over_aliases, filter_resolves_decoded_and_github_aliases, filter_treats_nested_heading_spans_as_skip_contexts, filter_treats_table_head_foot_spans_as_skip_contexts.

Root cause: the assertions pin the internal-link form of newer Pandoc LaTeX writers, `\hyperref[<id>]{...}` (return_links.rs:645-1119). Pandoc 3.1.3 writes internal links as `\protect\hyperlink{<id>}{...}` and wraps headings in `\hypertarget{<id>}{%...}`. Example failure at return_links.rs:739: output contains `\protect\hyperlink{dup-1}{a\BobTag{ᵃ}}` but the test requires `\hyperref[dup-1]`. Production code does not match on either form (only tests do), and the BobReturnAnchor/BobTag/BobBacklinks tagging is present in the output, so this looks test-only.

Fix: make the tests accept both Pandoc link forms (one shared helper such as `has_internal_link(latex, id)`), or declare and check a minimum Pandoc version if `\hyperlink` output is wrong for the PDF. Either way, keep the paired/dead/github report assertions. Precedent: bob-cli-4u fixed a similar Pandoc-version-pinned assertion in create.rs.

---

\## CI failure

- **Node:** `native::highlights_ref::return_links::tests::filter_prefers_real_ids_over_aliases (and 8 sibling filter_* tests)`

Deterministic: 9/9 fail every run on clean trees across three independent runs (bob-cli-5s.1, bob-cli-5s.9 with the phase stashed, bob-cli-5s.land on b6ba7c3), and the cause is a fixed Pandoc writer difference (3.1.3 emits \protect\hyperlink{id} where the tests require \hyperref[id]), not timing.

## Notes

[2026-10-23T21:16:58Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by 60297c26. has_forward_link_to accepts \hyperref[..], \protect\hyperlink{..}, and \hyperlink{..} (return_links.rs:555-561, used by all such assertions), so no hyperref-only pins remain. The last +1 predates it, and just check passes on 134016ce.

## +1 Evidence

> **+1** by `bob-cli-5z.land` · 2026-10-09 15:38:02 EDT
> **Observed since:** 2026-10-09 15:13:07 EDT
>
> Independent repro by bob-cli-5z.land on apollo (pandoc 3.1.3), bob-cli master e9a0ee1 plus the 5z landing fix: just check -> cargo test --lib 2031 passed, 9 failed, exactly the 9 native::highlights_ref::return_links::tests::filter_* tests listed here. Also proposed as PROPOSED FOLLOW-UP by bob-cli-5z.1, 5z.2, 5z.3 and 5z.4 (each reproduced on a stashed clean tree). Epic bob-cli-5z never touched highlights_ref. Impact: just check stays red for every epic landing until fixed.

> **+1** by `bob-cli-5w.land` · 2026-10-09 15:50:45 EDT
> **Observed since:** 2026-10-09 15:42:31 EDT
>
> Successor epic landing corroborates impact from independent phase observations: bob-cli-5w.1 #4, .2 #1, .3 #3, .4 #3, .10 #4, and .11 #3/#7 each report the same nine return_links filter failures on their clean bases. Audited epic commits do not modify highlights_ref/return_links.rs; the file is unchanged from pre-epic b6ba7c3. No fresh test failure is claimed by this reporter; source and phase evidence confirm the same Pandoc-version assertion cause, not successor work.

> **+1** by `6a.f0.f0--2` · 2026-10-10 12:06:54 EDT
> **Observed since:** 2026-10-10 11:48:52 EDT
>
> Independent reproduction during conflict-repair verification on 2026-10-10: the target just check passed fmt and clippy, then cargo test --no-fail-fast failed in --lib. Re-running cargo test --lib native::highlights_ref::return_links::tests -- --quiet on the same staged tree reproduced 9 failures and 16 passes, matching the nine listed here. The failures are in untouched src/native/highlights_ref/return_links.rs; the GKeep unit subset passed 134/134. This confirms the required just check remains red on this tree and was not a one-run flake.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5t: return_links filter tests pin Pandoc's \\hyperref form; Pandoc 3.1.3 emits \\hyperlink and 9 tests fail [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:65--2][1] | Confirm the nine Pandoc return-link failures are already tracked before final verification | 1 |
| read-by | [agent:6a.f0.f0--2][2] | Need to determine whether this independently reproduced Pandoc return_links failure is already tracked, and whether an active epic owns it. | 1 |
| read-by | [agent:bob-cli-5z.land][3] | Candidate duplicate for the 9 highlights_ref::return_links failures proposed by bob-cli-5z phases | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.65.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6a.f0.f0.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5z.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
