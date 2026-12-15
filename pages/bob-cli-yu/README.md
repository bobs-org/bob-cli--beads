# Bead: bob-cli-yu — Promote a bob-cli-owned shared close-minute fixture that the Rust and JS close-field helpers both run

[Bead Pages](../README.md) / bob-cli-yu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** medium
**Created:** 2026-12-15 09:07:05 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yl][1] | A Cancel-clears-completion decision changes the per-family expectations the shared close fixture must encode |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yl/README.md

<!-- sase:links:end -->

## Description

Recorded on bob-cli-y6 as DISCOVERED ISSUE #1 and #7 (proposed by bob-cli-y6.11.1.2 note #1), triaged by the bob-cli-y6 land agent.

---

\## Feature proposal

A bob-cli-owned shared close-minute fixture (e.g. tests/fixtures/task_close_fields/vectors.json, copied byte for byte into bob-plugins) that both the Rust close-field pair helper (`src/native/task_close_fields.rs`) and the JS twin (task-status-cycler `src/022-task-close-fields-twin.js`, nav `016`) run. Today the minute cases live only in bob-plugins (`plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json` `minute_cases`/`minute_clears`), and `src/native/task_close_fields/tests.rs` copies the 15 cases whose family bytes agree verbatim. The fixture needs a per-family or per-engine discriminator because the families differ on purpose: JS Done re-append removes `[cancelled::]` while Rust Done keeps it, and JS has a re-append Cancel while Rust Cancel only upserts in place.


Raised by bob-cli-y6.11.1.2 (note #1) and recorded on bob-cli-y6 as DISCOVERED ISSUE #1 and #7; plan:202612/rust_close_writers.md (§Where the code refines, item 4) deliberately deferred it because the Rust and JS close families differ, and asked the land agent to record it. The Rust/JS strip-on-every-set parity half was resolved in-epic by 5d567bb9; only the shared fixture remains, and it is test infrastructure rather than missing epic behavior.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yu: Promote a bob-cli-owned shared close-minute fixture that the Rust and JS close-field helpers both run [ready]"]
```
