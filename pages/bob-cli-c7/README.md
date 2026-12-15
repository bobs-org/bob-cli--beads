# Bead: bob-cli-c7 — ledger-tools FakeNode suites OOM instead of reporting when a strict assert comparing two nodes fails

[Bead Pages](../README.md) / bob-cli-c7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-c5.land.md) · **Size:** small
**Created:** 2026-10-25 12:30:22 EDT · **Closed:** 2026-10-26 10:21:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-c5][1] | Proposed by phase bob-cli-c5.3, whose plan-host tests use boolean identity asserts to dodge this OOM |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-c5/README.md

<!-- sase:links:end -->

## Description

Proposed by epic phase bead bob-cli-c5.3 (PROPOSED FOLLOW-UP), triaged by the bob-cli-c5 land agent.

Every bob-plugins ledger-tools DOM suite defines its own `FakeNode` (`parentNode`, `children`, `ownerDocument`, `inserted`/`removed` arrays, listener maps), so any node graph is cyclic. When an `assert.equal` / `assert.deepEqual` from `node:assert/strict` that compares two live FakeNodes FAILS, Node builds the AssertionError diff from the whole reachable graph and never finishes: the process grows to the heap limit and aborts with `FATAL ERROR: Reached heap limit ... JavaScript heap out of memory` instead of printing the failure.

Independent reproduction (land agent, 2026-10-25): copy `class FakeNode` from `scripts/test-ledger-tools-day-strip-plan-host.cjs` into a scratch file, build an 85-node tree (depth 3, fan-out 4, one click listener per node), then run `assert.equal(root.children[0], root.children[1])` under `node --max-old-space-size=1024`: it aborts with a heap OOM after ~10 s (exit 134). The same assert on a 6-node tree reports normally in ~50 ms, so the trap only springs once a test holds a realistically painted tree (a plan block plus Day strip).

c5.3 hit it as a ~33 s hang then a 4 GB abort and worked around it in the plan-host suite with boolean identity asserts (`assert.ok(planChildren(el)[1] === container, ...)`), but any future failing node-identity or node-deepEqual assert in these suites will OOM instead of reporting.

Likely fix: give each FakeNode a short `[require("node:util").inspect.custom]()` descriptor (tag, class, child count) or move the suites onto one shared FakeNode helper that has it, then convert the workaround `assert.ok(a === b)` identity checks back to `assert.equal` so failures name both nodes.

---

\## Bug

- **Location:** `bob-plugins scripts/test-ledger-tools-*.cjs FakeNode classes (e.g. test-ledger-tools-day-strip-plan-host.cjs:22) under node:assert/strict`

Copy class FakeNode from scripts/test-ledger-tools-day-strip-plan-host.cjs, build an 85-node tree (depth 3, fan-out 4), run assert.equal(root.children[0], root.children[1]) under node --max-old-space-size=1024: heap OOM abort after ~10 s (exit 134) instead of an AssertionError.

Any future failing FakeNode identity/deepEqual assert in the ledger-tools DOM suites (day-strip, plan-host, hosts, stats-block, stats-panels, stats-charts, reading-board) aborts the run with a heap OOM after a long hang, hiding which assertion failed.

## Notes

[2026-10-26T13:57:01Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.land] BATCH-12 LANDER (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.land), 2026-10-26: NOT yet resolved. Phase .3 (bob-plugins 0ccb3ac) added util.inspect.custom descriptors and kept the plan-host identity asserts in assert.ok(===) + nodeNote form, but the reported defect still reproduces: Node v22.14 AssertionError diffs use customInspect:false, so assert.equal/deepEqual on two live FakeNodes still OOMs, and the new regression only exercises the === form. Root cause measured by the lander: inspect of one 42-node plan-host FakeNode subtree is 14,771 lines / 417 KB because enumerable bookkeeping fields duplicate the graph (inserted/removed re-list children, so output doubles per level; parentNode/ownerDocument walk back up), and Node's line diff of two such dumps exhausts a 1 GB heap. Probe (/tmp scratch copy of the verbatim plan-host FakeNode class, 85-node tree): defining ownerDocument, parentNode, _closest, inserted and removed as non-enumerable own properties (writable, configurable) drops the dump to 1,976 lines, and assert.equal / assert.deepEqual on the two subtrees then throw AssertionError in 256 ms / 514 ms under --max-old-space-size=1024 with a readable diff (_text 'alpha' vs 'beta'). Without it: heap OOM, exit 134, ~8.5 s. Remaining work is planned as a tale under the batch-12 epic.

[2026-10-26T14:21:29Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.land] Root cause was enumerable FakeNode back-references and inserted/removed logs, which made Node 22.14's assert diff exhaust the heap. Hid cyclic and duplicate fields across all listed fakes, restored plan-host assert.equal/notEqual checks, and added capped equal/deepEqual regressions plus an inventory/runtime guard. With fields enumerable the regression aborted (exit 134) after 7,964 ms; hidden fields made assert.equal/deepEqual report both alpha and beta in 68/65 ms. A deliberately broken plan-host assert reported its diff in 469 ms under --max-old-space-size=1024 --test. Touched suites 201/201 pass; npm test 3,693/3,693 pass; npm run validate passes; docs:check 447 pass, 1 skipped.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c7: ledger-tools FakeNode suites OOM instead of reporting when a strict assert comparing two nodes fails [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.3][1] | need task scope for fakenode-inspect phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Batch-12 candidate ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md

<!-- sase:referenced-by:end -->
