# Bead: bob-cli-w7 — Capture offers and auto-applies task types on record-note # that commit then refuses

[Bead Pages](../README.md) / bob-cli-w7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6b.cld](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6b.cld/README.md) · **Size:** small
**Created:** 2026-12-09 10:08:51 EST · **Closed:** 2026-12-09 19:19:13 EST

## Description

On a record item in capture, `#` opens the task-type completion menu, and bob proposes an `auto_apply` type expansion (`#fi` → `#fix`). Commit then refuses that same marker with `record_marker_unsupported`. Completion and commit disagree.

Suggested fix (small): on record items, never open `task_type` and never emit `auto_apply` for a `#` marker. Return an empty success, or offer only the `#hide` row while the query is a prefix of `hide`, until record refs land (see the research report). Add capture-complete tests on `@album/stem` bullets and update-parent text.

---

\## Bug

- **Location:** `src/native/capture_language/completion.rs (record-item # → CompletionContext::TaskType, ~line 2435)`

On athena (bob `grammar: 43`, 2026-12-09), against the live vault, all read-only:

\```bash
cd ~/bob
t=$'@eat/toast\n- better than #fi'; bob capture-complete --cursor ${#t} -f json "$t"
\# -> "context":"task_type", "auto_apply":{"index":0,...} proposing "#fix"
t=$'@eat/toast\n- better than #h'; bob capture-complete --cursor ${#t} -f json "$t"
\# -> task_type rows #arch, #chore, and a refused typed #h (while typing #hide)
printf '@eat/toast\n- better than #fix\n' | bob capture --dry-run
\# -> refused: `#fix` is a task marker, and record notes take none outside field values
\```

Root cause: `src/native/capture_language/completion.rs` (around line 2435) sends every `#` marker on a record item to `CompletionContext::TaskType`. The only exception is an exact `#hide` (`is_record_hide_tag_candidate`). Meanwhile `refuse_record_markers` in `src/native/capture_language/record.rs` refuses complete configured-type markers on record note lines. So completion offers, and bob proposes auto-applying, a type that commit then refuses.

Related: any non-type `#word` on a record bullet (`#first_watch`, `#foo`) is written literally and becomes an accidental Obsidian tag. The vault's zettel notes already carry `#research_swarm`, `#fork`, and `#ref` this way. Whether those words should refuse or resolve to sibling records is a design question in the research report (ref attached). This bug is only about the menu and auto-apply contradicting the commit refusal.


Bob Mac Capture users writing record notes (create or `@album/stem` update) get a wrong task-type menu on every `#` and on every `/` typed after a space, since the `/` alias fires because bob reports a `#` menu there. Per decisions:capture-type-expansion-types-the-lead, the Mac applies bob's unique-prefix lead (`#fi` → `#fix`), so typing a word that starts with a type prefix can turn into a marker that then refuses at submit. Typing `#hide` walks through a task-type menu of refused rows. Low data risk, since commit refuses, but it is a confusing trap in a common flow.

## Notes

[2026-12-10T00:19:13Z · bob-cli-wc.land] Fixed by bob-cli-wc phase record-ref-completion (21d00ce3, grammar 45): record note '#' claims record_tag, never task_type or auto_apply. Verified by bob-cli-wc.land on master e14edbf7 with the bead's repro drafts: '@eat/toast\n- better than #fi' -> record_tag, no auto_apply, no rows; '#h' -> one #hide row; '#fix' -> record_tag, no rows. Commit still refuses typed task markers (record_marker_unsupported), so completion and commit agree. Accidental #word tag cleanup remains a separate idea (plan follow-up 6).

## References

- file:explicit:78e3da70c8de8bbd8d08bb6f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w7: Capture offers and auto-applies task types on record-note # that commit then refuses [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
