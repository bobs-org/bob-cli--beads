# Bead: bob-cli-iv — Fetch Gmail thread metadata without message bodies through Discovery threads.get format=metadata

[Bead Pages](../README.md) / bob-cli-iv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ii.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ii.land.md) · **Size:** medium
**Created:** 2026-11-08 19:32:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ic][1] | bob gmail list -r reads saved threads through the same thread_metadata call |
| related | [bead:bob-cli-ii][2] | Watch loop of this epic polls every watched thread through thread_metadata every 15 minutes |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ic/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ii/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Make `Gog::thread_metadata` (`src/native/gmail/gog.rs:241`) fetch message metadata only, not full bodies.

Today it runs plain `gog gmail thread get <id>`. gog v0.44.0 through v0.48 has no `--format` flag on that command and always calls `Threads.Get(...).Format("full")`, so it downloads every message body (bob-cli-ii.2 note #1 records the gog source check). Bob throws the bodies away. The callers are `bob gmail search`, `peek`, `list -r`, send recovery, and since bob-cli-ii the `bob gmail sync` watch loop, which fetches every watched thread every 15 minutes on the Mac.

Suggested remedy, with no upstream change needed: commit 063f9c23 already moved sync discovery to Gmail's own Discovery method (`gog api call gmail v1 gmail.users.threads.list --params … --scope …gmail.readonly --no-cache` with `--enable-commands api.call,api.gmail.users.threads.list`). Call `gmail.users.threads.get` the same way, with `"format":"metadata"` and `metadataHeaders` for From, To, Cc, Bcc, Subject, Date, Message-ID, Auto-Submitted, X-Autoreply, X-Autorespond, Precedence, and Content-Type, which are the headers `src/native/gmail/turn.rs` classifies on.

Work items:
- Map the raw API thread shape into `GmailThread` (or add a raw-shape parser).
- Add the threads.get handler and its policy check to `tests/gmail_support/fake_gog.py`.
- Keep the `tests/gmail_turns.rs` header-contract test green.
- Confirm the payload `Content-Type` that marks a `multipart/report` bounce survives `format=metadata`.

Alternative: propose `--format metadata --headers …` on `gmail thread get` to openclaw/gogcli, then switch to it behind a version check.


The bob-cli-ii phases met the plan's correctness contract with the full-format read: the classifier sees every header it needs. Cutting bandwidth and keeping bodies off the wire is an efficiency and privacy improvement to a shared Gmail read that bob-cli-hg introduced, and it changes the transport for five callers. The bob-cli-ii.2 worker recorded it as a PROPOSED FOLLOW-UP rather than in-scope work, and the bob-cli-ii land agent agreed it is distinct from the epic's remaining defects.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-iv: Fetch Gmail thread metadata without message bodies through Discovery threads.get format=metadata [ready]"]
```
