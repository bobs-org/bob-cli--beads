# Bead: bob-cli-q1 — Meeting notes layer-2 enrichment: context packer plus configured command or SASE skill with logged corrections

[Bead Pages](../README.md) / bob-cli-q1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pw.land` · **Size:** large
**Created:** 2026-11-25 08:15:41 EST

## Description

\## Feature proposal

Add an optional "layer-2" enrichment pass for filed meeting notes. A context packer would gather the Event Task, its root note, and related tasks, then run a configured command or SASE skill. That pass proposes corrections, such as misheard names or product terms, and logs every correction it applies. The layer-1 normalizer stays structure-only and never rewrites a word. Enrichment would be a separate, explicitly invoked layer with its own provenance.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw), whose requirement 6 says AI enrichment is a later, separate layer.

---

\## Feature proposal

\## Feature proposal

Add an optional "layer-2" enrichment pass for filed meeting notes. A context packer would gather the Event Task, its root note, and related tasks, then run a configured command or SASE skill. That pass proposes corrections, such as misheard names or product terms, and logs every correction it applies. The layer-1 normalizer stays structure-only and never rewrites a word. Enrichment would be a separate, explicitly invoked layer with its own provenance.

Source: the "Deferred" section of plan:202611/meeting_notes_event_refs.md (epic bob-cli-pw), whose requirement 6 says AI enrichment is a later, separate layer.


Epic bob-cli-pw requires that filing makes no network or model call and that words are never rewritten; enrichment was explicitly deferred to a separate later layer.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-q1: Meeting notes layer-2 enrichment: context packer plus configured command or SASE skill with logged corrections [ready]"]
```
