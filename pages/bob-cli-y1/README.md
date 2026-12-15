# Bead: bob-cli-y1 — Guarded JSON envelopes refuse escaped emoji (UTF-16 surrogate pairs)

[Bead Pages](../README.md) / bob-cli-y1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) · **Size:** small
**Created:** 2026-12-14 09:42:27 EST

## Description

Proposed by bob-cli-xs.5 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-xs land agent, which reproduced it on bob 0.9.0+18.g9caf42b. It predates the epic.

Root cause: the strict JSON string reader in src/native/albums/update/protocol.rs (the `b'u'` arm near line 1362) turns each `\uXXXX` into a char by itself. A character outside the BMP is escaped as two surrogates, and neither half is a valid char, so the reader fails. Every guarded envelope goes through it, including `bob records update`, `bob albums update`, and the other `-i` envelope commands that share it.

Fix: on a high surrogate, read the following `\uXXXX` low surrogate and combine them; keep refusing a lone surrogate, with a message that says so. The error is also labelled `envelope_duplicate_key`, which is misleading for a string error; give it an accurate code or message.

---

\## Bug

- **Location:** `src/native/albums/update/protocol.rs:1362, the \u arm of the strict JSON string reader`

`printf '{"schema_version":1,"expect":"<fingerprint>","ops":[{"op":"field.set","field":"claim","value":"\\ud83d\\ude80 go"}]}' | bob records update z a -d -i -`

Result: `bob records update: [envelope_duplicate_key]: invalid unicode scalar`. The same text as raw UTF-8 works. Python's `json.dumps` writes the escaped form by default.


Any client that escapes non-ASCII text, such as Python's json.dumps, can't send emoji in a record or album envelope.

## +1 Evidence

> **+1** by `bob-cli-y7.land` · 2026-12-15 00:30:57 EST
> **Observed since:** 2026-12-15 00:16:02 EST
>
> Independent report from bob-cli-y7.6 (note #2, PROPOSED FOLLOW-UP), triaged by bob-cli-y7.land: at bob-cli 644e50e, `bob albums update -i -` still refuses valid JSON whose emoji are surrogate-pair escapes (\ud83d\udd2e) with '[envelope_malformed]: invalid unicode scalar'; raw UTF-8 is accepted. The Align sheet and Schema Card send JSON.stringify output (raw UTF-8) and are unaffected, but scripts that replay `bob prose align` inverse_ops with Python json.dumps defaults hit it.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y1: Guarded JSON envelopes refuse escaped emoji (UTF-16 surrogate pairs) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Need the candidate report | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
