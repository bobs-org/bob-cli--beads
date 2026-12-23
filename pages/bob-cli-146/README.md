# Bead: bob-cli-146 — Capture's email-close guard goes quiet when a merged task sits below the Gmail Task

[Bead Pages](../README.md) / bob-cli-146

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-13p.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-13p.land/README.md) · **Size:** small
**Created:** 2026-12-23 04:19:36 EST

## Description

Proposed by `bob-cli-13p.2` (note #1), confirmed in the code by the `bob-cli-13p` land agent.

The guard that asks before a capture closes a Gmail Task (`mail_close`) stays silent when a
merged task sits below that Gmail Task in the same note. The email is then archived without the
question.

Root cause: `block_has_wikilink` and `is_merge_retirement` in `src/native/capture/mail_close.rs`
(lines 91 and 101) use `NoteTask.block_end` as a line index. It is a byte offset
(`note_tasks.rs` slices `&contents[..block_end]`), so nearly every task block runs to the end of
the note, and a lower task's `merged into` line makes the Gmail Task look like a merge
retirement. `capture/agent_todos.rs::block_tasks` shows the right conversion.

It predates epic `bob-cli-13p`: the phase reproduced it on the clean base.

---

\## Bug

- **Location:** `src/native/capture/mail_close.rs (block_has_wikilink, is_merge_retirement)`

In job.md, put an open Gmail Task ^yogi above a cancelled task that has `- **LINKS:** merged into [[job#^yogi]]`. `bob capture -d -- "!job:yogi"` reports no mail_close. Remove the lower task and it does.

Closing the task archives the email without the question that protects it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-146: Capture's email-close guard goes quiet when a merged task sits below the Gmail Task [open]"]
```
