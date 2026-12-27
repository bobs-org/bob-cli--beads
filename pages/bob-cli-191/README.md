# Bead: bob-cli-191 — Gmail sync reopens a closed alert task when the alert's Resolved email arrives

[Bead Pages](../README.md) / bob-cli-191

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18z](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-18z/README.md) · **Size:** small
**Created:** 2026-12-27 17:41:02 EST

## Description

`bob gmail sync` reopens a closed Gmail Task when a counted message arrives after the close. Machine-alert mail puts the firing and "Resolved" messages in one thread under one subject, and carries no `Auto-Submitted` header. `classify` in `src/native/gmail/turn.rs` therefore counts a "Resolved" message as the other side's move, and the task reopens because the problem went away.

Seen in the vault on 2026-12-27: three closed alert tasks hold 11 REOPEN LOG entries, and 7 of the 11 triggering emails are "Resolved" messages. One disk alert was reopened 8 times.

Likely smallest fix, outside bob-cli: have the alert mailer send `Auto-Submitted: auto-generated` when the alert is resolved and `Auto-Submitted: no` when it fires. `is_automated` already keeps automated messages from deciding the turn. Confirm the header survives the mail relay. A new firing message should still reopen the task.

---

\## Bug

- **Location:** `src/native/gmail/turn.rs classify / is_automated, and the machine-alert mailer's headers`

Close a Gmail Task whose thread is a machine alert, let the alert resolve so its Resolved email arrives, then run bob gmail sync: the task reopens with a REOPEN LOG entry pointing at the Resolved message.

Closed alert tasks come back as open work after the problem has cleared: 7 of 11 observed reopens.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-191: Gmail sync reopens a closed alert task when the alert's Resolved email arrives [open]"]
```
