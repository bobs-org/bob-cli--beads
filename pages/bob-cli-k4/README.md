# Bead: bob-cli-k4 — A Gmail Reply draft cannot be retargeted or discarded once the thread has newer messages

[Bead Pages](../README.md) / bob-cli-k4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1b5--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1b5.md) · **Size:** large
**Created:** 2026-11-11 06:11:55 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ia][1] | adjacent Gmail compose defect in the same reply_recipients / draft.rs path; Reply-To is a different root cause than retargeting a stale Reply |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ia/README.md

<!-- sase:links:end -->

## Description

A saved Gmail note's Reply section cannot be retargeted or discarded once the thread has newer messages than the draft was built against.

- `bob gmail draft` fails `draft_reply_mismatch` (readback check in `src/native/gmail/compose/draft.rs`).
- `bob gmail reply` refuses while a Reply section exists (`ExistingReply`).
- After the Reply section is gone, leftover `gmail_draft_account` / `gmail_draft_remote_fingerprint` frontmatter fails `ConflictingDraftMarkers` (`validate_draft_metadata` in `source.rs`).

The only recovery is hand-editing managed frontmatter and the Reply section, which orphans the live Gmail draft. Agents never delete Gmail drafts, so the orphan stays until Bryan deletes it.

Reproduced on `mail/2026/261030_product_engineer.md`: the note still held a Nov 7 Reply (Gmail draft `1a1b57174c2c4da0`, marker `r-1329233658097418133`) whose `In-Reply-To` was Bryan's own Nov 6 message, while Bob's reply target is always the newest saved card (Dan's Nov 10 message `1a1c6d01cb332a28`). The To of that stale draft was Bryan himself. Resetting the note by deleting the two `gmail_draft_*` frontmatter lines and everything from `## Reply` onward was required before `bob gmail reply` returned `reply_added` against the Nov 10 message.

---

\## Bug

- **Location:** `src/native/gmail/compose/draft.rs (draft_reply_mismatch); ExistingReply; ConflictingDraftMarkers in source.rs`

On a saved Gmail note whose newest card is newer than an existing Reply draft: run `bob gmail draft NOTE -f json` (expect `draft_reply_mismatch`); run `bob gmail reply NOTE -f json` (expect `ExistingReply`). Delete the Reply section but leave `gmail_draft_*` frontmatter, then `bob gmail reply` again (expect `ConflictingDraftMarkers`). Reproduction note: `mail/2026/261030_product_engineer.md` (do not quote message bodies).


Stale Reply drafts stay pointed at older messages (sometimes To the account itself); recovery requires hand-editing managed frontmatter and orphans the Gmail draft because agents never delete drafts.

## References

- [plan:202611/recruiter\_email\_reply\_drafts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/recruiter_email_reply_drafts.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-k4: A Gmail Reply draft cannot be retargeted or discarded once the thread has newer messages [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Independently verify high-impact task-bead bug candidates | 1 |
| read-by | [agent:research.6i.grk][2] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
