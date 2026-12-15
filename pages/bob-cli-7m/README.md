# Bead: bob-cli-7m — Leading @route stops the & dependency leading run, so '@cash &foo:bar Buy milk' captures literal text

[Bead Pages](../README.md) / bob-cli-7m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.4g.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.cld/README.md) · **Size:** small
**Created:** 2026-10-14 10:27:27 EDT · **Closed:** 2026-10-14 15:18:18 EDT

## Description

\## Bug

- **Location:** `src/native/capture_language/dependencies.rs extract_line_dependencies leading run`

`bob capture-parse -f json -- '@cash &foo:bar Buy milk'` returns body `"&foo:bar Buy milk"`, mode `task`, and no dependency spans. `bob capture` would create a task whose text literally contains `&foo:bar`, with no prerequisite.

`&foo:bar @cash Buy milk` and `Buy milk @cash &foo:bar` both parse the dependency correctly.

`docs/capture.md` ("Adding prerequisites with '&'") says modifiers "sit at the leading or trailing marker positions of the parent line, interleaving with destination, schedule, priority, and clipboard markers in either order".

Root cause: in `extract_line_dependencies` (`src/native/capture_language/dependencies.rs`, the "Leading run (parent line only)" loop after :531), the leading run breaks at the first token that is not a modifier. Unlike the trailing run, it never skips the `is_trailing_transparent` shapes (`@…` destination, etc.), so a leading `@route` stops it.


- The prerequisite is silently dropped and the task text is polluted with the literal `&note:id`. Nothing errors, and the Mac live preview shows no dependency spans.
- A new `*` reverse-dependency sigil that reuses this lexer would inherit the same bug.

## Notes

[2026-10-14T19:18:18Z · bob-cli-7n.land] Fixed by epic bob-cli-7n phase parse (commit 8774e89, 'feat(capture): parse blocked task capture links'). The phase never closed this bead, so the bob-cli-7n land agent verified and closed it. Verified: the extract_line_dependencies leading run now skips is_trailing_transparent tokens (src/native/capture_language/dependencies.rs:666-675), so bob capture-parse -- '@cash &foo:bar Buy milk' parses the &foo:bar dependency. parse_dependency.rs has the leading-@route regression test, and the same fix covers the new * sigil.

## References

- file:explicit:ce5acc5d8f2ace3e7221e4c9
- file:explicit:42c32b47aa19f70256512305

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7m: Leading @route stops the & dependency leading run, so '@cash &foo:bar Buy milk' captures literal text [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4g.final][1] | Confirm pre-existing issues and related epic cited by the capture * research reports | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4g.final/README.md

<!-- sase:referenced-by:end -->
