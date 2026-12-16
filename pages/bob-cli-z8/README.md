# Bead: bob-cli-z8 — Bob Mac Capture shows a requirement's birth minute as a + label from req.created\_at

[Bead Pages](../README.md) / bob-cli-z8

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) · **Size:** medium
**Created:** 2026-12-15 21:41:10 EST

## Description

Proposed by bob-cli-z1.3 (note #2) and bob-cli-z1.7 (note #2), triaged by the bob-cli-z1 land agent.

---

\## Feature proposal

Repo: bob-mac-capture (linked). Show a requirement's birth minute in Bob Mac Capture as a quiet `+ {label}` beside req text. Decode the additive optional `req.created_at` (`YYYY-MM-DDTHH:MM`) that bob-cli-z1.3 (1ca8a2f5) added to:
- ReqLineJson on capture preview block lines and idle-agenda req rows;
- close-card and successor req rows (`pull_in` req rows);
- split `candidates[].req`.

Use the date-mark label grammar (`+ 12:24` today, `+ yesterday`, `+ Dec 12`), as the human CLI cards already do (`req_instants::req_birth_label`). Block-line `text` stays raw verbatim bytes by design (bob-cli-z1.5 note #3). The badge should also hide the raw `[created_at:: …]` field on those req rows. Mac Capture is a thin client (decisions:mac-capture-is-a-thin-client), so the label must come from the JSON field, never from parsing Markdown. If the Mac should not format the label itself, add an optional Rust-computed label alongside it. Coordinate any contract change across both repos. Watch the exact-SHA macOS CI run to green.


The bob-cli-z1 epic (plan:202612/req_birth_minutes.md, settled default OQ7) deliberately left the Mac badge out of scope. It made the Mac clean on day one by stripping the field from every Rust JSON text surface and adding optional `created_at`. The badge is listed in the plan's Follow-ups and was proposed by bob-cli-z1.3 note #2 and bob-cli-z1.7 note #2.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z8: Bob Mac Capture shows a requirement's birth minute as a + label from req.created_at [open]"]
```
