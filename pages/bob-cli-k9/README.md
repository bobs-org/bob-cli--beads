# Bead: bob-cli-k9 — @@notebook with a bullet-led item writes a '- \[ \] #task - a' checkbox into the notebook

[Bead Pages](../README.md) / bob-cli-k9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.45.final` · **Size:** medium
**Created:** 2026-11-11 08:39:06 EST · **Closed:** 2026-11-17 19:42:15 EST

## Description

Found while consolidating the notebook section capture research
(research:202611/notebook_section_groups/notebook_section_groups__final.md, §3 bug 4).

\## Reproduction (bob 0.5.0 built 2026-11-11 11:09 UTC, synthetic scratch vault)

Notebook `dev_tools.md` (`type: "[[notebook]]"`, parent `[[dev]]`). Real capture into a throwaway copy:

\```text
@@dev_tools

- a
- b
\```

writes into `dev_tools.md`:

\```text
- [ ] #task - a [created::2026-11-11]
	- b
\```

That is a checkbox task in a notebook. It breaks the notebook invariant in
`decisions:notebook-routes-write-notes` ("A notebook holds only note bullets and never a
checkbox"). Contrast:

- `@@dev_tools` / `A note` / `- detail` → a correct notebook note with detail.
- `@@dev_tools` / `* a` → a notebook note `- * a` (no checkbox, but the bullet marker leaks
  into the text).
- `@@dev` (an area) / `- a` / `- b` → `- [ ] #task - a` with the same leaked `- ` text.

\## Probable root cause

`capture_language/notebook.rs::classify_item` skips the global notebook claim when
`item_has_explicit_operation(item)` is true. Its first-token check
`super::item::is_session_chain_token(first)` likely treats a bare leading `-` (a Pomodoro
session operator token) as a session chain. The bullet-led item therefore stays on the task
path. The `*` contrast above supports this: `*` is not a session operator, so the notebook
claims the item.

\## Fix to decide

At minimum, a bullet-led item under a global notebook route must never reach the task
writer. Either:

- refuse it with teaching copy ("start the item with `@dev_tools` to file a list into a
  notebook"); or
- treat it as an implicit `@nb` list. That is a new `@@` meaning and needs a decision; see
  the research report's §6, "Do `@@nb` items support groups?".

Separately, consider whether `- a` as an item's first line should ever become task text
`- a` under `@@area`.

---

\## Bug

- **Location:** `src/native/capture_language/notebook.rs::classify_item / item_has_explicit_operation (is_session_chain_token on a leading '-')`

bob capture -- $'@@dev_tools\n\n- a\n- b' against a vault where dev_tools.md is a notebook writes '- [ ] #task - a [created::…]' with child '- b' into dev_tools.md

Any @@notebook draft whose item starts with '- ' silently writes a checkbox task into a notebook, breaking decisions:notebook-routes-write-notes; notebook checks and the no-task contract are violated without warning.

## Notes

[2026-11-18T00:42:15Z · bob-cli-my.1] Fixed global @notebook bullet ambiguity at shared classification; 37 notebook parser tests and 23 notebook capture CLI tests pass. Exact draft refuses consistently in capture-parse, dry-run, and write mode; a mixed batch leaves every vault file unchanged, while explicit lists, prose children, and -2 session parsing pass.

## References

- file:explicit:261bcc2c5e44304e7d71fd18

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-k9: @@notebook with a bullet-led item writes a '- [ ] #task - a' checkbox into the notebook [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mr.land--2][1] | Need T2 candidate scope and triage notes | 3 |
| read-by | [agent:bob-cli-my.land][2] | Verify original defect and every task note against phase completion | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-mr.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md

<!-- sase:referenced-by:end -->
