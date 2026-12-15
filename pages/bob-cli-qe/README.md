# Bead: bob-cli-qe — Research spike: a WASM bob-core that lets plugins call Rust settle/layout/req logic and retires the JS twins

[Bead Pages](../README.md) / bob-cli-qe

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-q4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q4.land.md) · **Size:** large
**Created:** 2026-11-26 05:57:02 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-q4.5][1] | Found and fixed the JS BLOCKS-before-Depends-On twin divergence cited as evidence |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-q4/bob-cli-q4.5.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Filed by the bob-cli-q4 land agent under the epic's accepted decision wasm_spike=yes (plan:202611/better_o_gesture_settle.md, "Land agent" section).

Research spike: could a WASM build of a `bob-core` crate let the Obsidian plugins (bob-plugins) call the Rust settle, task-block layout, and requirement logic directly, retiring the vector-pinned JS twins?

Evidence for the cost of twins today:
- Rust-owned vector fixtures copied byte-for-byte into plugin twins include at least task_settle (bob-cli-q4.3/q4.8.1, taskSettle v1 in bob-ledger-tools), task_split (nav 256/257), task_reqs layout/recognizer (cycler 194/196/197), task_drawers, task_status_groups, relation_successor, relation_complete, req_close, offer_close, task_cancel, freshness_stages, tasks_parity, plain_link_ties: the research for bob-cli-q4 counted about nine live twins.
- Twins already drifted: bob-cli-q4.5 found and fixed the nav JS writer inserting BLOCKS above an existing Depends-On, contrary to Rust and task-dependencies contract §14.5; bob-cli-q4.1/q4.2/q4.5 notes record task_reqs layout.json and nav split vectors drifting (NOTES vs **Notes**) during the true-case drawer cutover.
- Every rule change pays twice (Rust then JS) plus copy-parity tests; the settle work alone added a ledger-tools port, editor adapter, and three consumer integrations.

The spike should answer: crate boundary (which pure modules compile to wasm32 without fs/clock: task_settle, task_status_groups, task_block_layout, task_reqs); bundle size and load time inside Obsidian (desktop and mobile); sync call latency for per-keystroke gestures vs the current JS; build/deploy integration with `bob plugins sync` and the bob-plugins build:check; version-skew handling across hosts; and a migration order that retires one twin first (taskSettle is the natural pilot). Deliver a research report with a go/no-go recommendation and, if go, an epic plan outline.


bob-cli-q4 delivered settle through a vector-pinned JS twin by design; replacing the twin architecture is a cross-repo platform change well beyond that epic's scope, which its reviewer chose to file as a separate research task (decision wasm_spike=yes).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qe: Research spike: a WASM bob-core that lets plugins call Rust settle/layout/req logic and retires the JS twins [ready]"]
```
