# Bead: bob-cli-ia — bob gmail draft plain Reply ignores the Reply-To header

[Bead Pages](../README.md) / bob-cli-ia

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.ct.f0.f0.f1--1` · **Size:** small
**Created:** 2026-11-07 05:29:59 EST · **Closed:** 2026-11-18 01:41:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-k4][1] | adjacent Gmail compose defect in the same reply_recipients / draft.rs path; Reply-To is a different root cause than retargeting a stale Reply |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-k4/README.md

<!-- sase:links:end -->

## Description

A plain `## Reply` drafted with `bob gmail draft` addresses the selected message's `From` header and never reads its `Reply-To` header. gog (and Gmail) reply to `Reply-To` when present (`buildReplyRecipients` in gogcli `internal/cmd/gmail_recipients.go`: `replyTarget := parseMailboxHeader(info.ReplyToAddr)`, falling back to `From`).

Root cause: `compose_request` in `src/native/gmail/compose/draft.rs` builds plain-reply recipients from `target_message.first_header(HeaderKind::From)` and passes them to gog as an explicit `--to`, which overrides gog's own Reply-To handling. `grep -rn -i 'reply-to' src/native/gmail` finds no Reply-To reader.

Found while fixing self-sent reply recipients (same function; `reply_recipients` now answers a message you sent with its To recipients). The fix should honor `Reply-To` first (excluding the account's own address), keep the self-sent fallback, add a fake-gog test with a Reply-To header in `tests/gmail_draft.rs`, and update the reply sentence in docs/gmail.md "Gmail drafts".

---

\## Bug

- **Location:** `src/native/gmail/compose/draft.rs compose_request / reply_recipients`

Save a thread whose last message carries `Reply-To: list@example.com` and `From: person@example.com`, run `bob gmail reply NOTE`, add text, then `bob gmail draft NOTE -f json`: the preview's `to` is the From address, while replying in Gmail (or `gog gmail drafts create --reply-to-message-id ID` without `--to`) addresses the Reply-To address.


Plain Replies to messages with a Reply-To header reach the wrong mailbox (or a no-reply From address); Reply all is unaffected because gog resolves it.

## Notes

[2026-11-18T06:41:16Z · bob-cli-n5.land] Fixed by bob-cli-n5.4 (bob-cli f1d98b7f): draft.rs reply_recipients now uses every usable Reply-To mailbox (account address filtered) for a plain Reply before From, keeps the self-sent To fallback, falls back on missing/empty/self-only Reply-To, and fails validation (reply_target_invalid with hint) on a malformed header before any gog call; reply-all stays on gog's path. docs/gmail.md updated. Lander verified cargo test --test gmail_draft 13/13 (fake-gog asserts preview to and exact --to argv), sase tool run check succeeded, just docs-check passed. No real Gmail action.

## +1 Evidence

> **+1** by `1b5--code` · 2026-11-11 06:11:54 EST
> **Observed since:** 2026-11-11 06:05:05 EST
>
> Independent reproduction 2026-11-11 while drafting recruiter replies: LinkedIn InMail notifications are From inmail-hit-reply@linkedin.com with a per-conversation Reply-To. bob gmail reply / draft would address From (compose_request / reply_recipients), so Jack C.'s ConsultNet InMail was filed as LinkedIn message text instead of a Gmail draft. Plan: plan:202611/recruiter_email_reply_drafts.md.
>
> **References:** [plan:202611/recruiter\_email\_reply\_drafts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/recruiter_email_reply_drafts.md)

## References

- [plan:202611/recruiter\_email\_reply\_drafts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/recruiter_email_reply_drafts.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ia: bob gmail draft plain Reply ignores the Reply-To header [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-my.land][1] | Re-triage wrong-recipient candidate and all prior notes for next five-task epic | 1 |
| read-by | [agent:bob-cli-n5.4][2] | Need the original task scope, narrowing notes, and corroboration before implementation | 1 |
| read-by | [agent:bob-cli-n5.5][3] | Check whether prior phase closed its task as precedent | 1 |
| read-by | [agent:bob-cli-n5.land][4] | Need task scope and notes to verify the epic resolved it | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-my.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-n5.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md

<!-- sase:referenced-by:end -->
