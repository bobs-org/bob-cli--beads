# Bead: bob-cli-xz — Single-record bob records update returns inverse\_ops that bob then refuses, so Undo fails

[Bead Pages](../README.md) / bob-cli-xz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xs.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md) · **Size:** medium
**Created:** 2026-12-14 09:42:14 EST

## Description

Proposed by bob-cli-xs.2 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-xs land agent, which reproduced it on bob 0.9.0+18.g9caf42b.

A single-record `bob records update` returns `inverse_ops` that bob itself then refuses, so Undo fails. Two earlier values trigger it:

- an empty string (`claim: ""`): the replay refuses `envelope_empty_value`;
- a choice the schema no longer accepts (`mood: sad` with only `happy` declared): the replay refuses with "expected one of happy".

The batch form (`expect_records`, added by bob-cli-xs) does not have this problem: its `inverse` carries a bob-written `restore` block when plain ops can't rebuild the original bytes. The single form was left alone because that phase pinned its request and response bytes.

Clients that still use the single form and offer Undo: the Record Card editor's ordinary field edits, the Beats cabinet, and one-record gestures in the Beats sheet.

Two ways to fix it: let single-form `inverse_ops` carry the same restore data (an additive contract change), or move those clients to one-record `expect_records` envelopes and replay `inverse`.

---

\## Bug

- **Location:** `src/native/records/cli.rs (single-record execute_update_envelope) and src/native/records/plan.rs inverse ops`

In a scratch vault, give album `z` a Choices field `mood: {values: {happy: Happy}}` and a text field `claim`, and a record `z/a.md` with `claim: ""` and `mood: sad`.

1. `bob records show z a -f json` and copy `fingerprint`.
2. `bob records update z a -i e.json -f json` with ops `field.set mood=happy` and `field.set claim=x`. It returns `inverse_ops` `[{"field":"claim","op":"field.set","value":""},{"field":"mood","op":"field.set","value":"sad"}]`.
3. Replay either op with the returned `fingerprint_after` as `expect`.

Result: `op 0 [envelope_empty_value]: field "claim" has an empty string value; use field.unset to clear it`, and for the other `expected one of happy`.


Undo fails on records whose earlier value was empty or no longer valid. The edit itself is safe and nothing is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-xz: Single-record bob records update returns inverse_ops that bob then refuses, so Undo fails [ready]"]
```
