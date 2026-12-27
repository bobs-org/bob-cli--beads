# Bead: bob-cli-18x — bob-plugins task-tags fallback still has the old #agent description, so its parity test fails

[Bead Pages](../README.md) / bob-cli-18x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-18v--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-18v.md) · **Size:** small
**Created:** 2026-12-27 12:54:48 EST

## Description

`scripts/test-ledger-tools-task-tags.cjs:180` in bob-plugins compares the checked-in
fallback fixture with `bob tags -f json` from the current bob-cli. They differ in one
field, the `agent` tag's description:

- bob-cli (`src/native/task_tags.rs:79`, since `d536b97c1`):
  `Hand to a SASE agent · links it into today`
- bob-plugins fixture and fallback: `Ask Bob to hand this task to a SASE agent`

Found while testing bob-cli-18v (bob-plugins `327dfce3`, bob-cli `d03fa4029`), whose
change does not touch task tags. On apollo the test usually dies first on its 300 s cargo
timeout (bob-cli-10f), which hides this failure. With bob already built it fails in
0.3 s.

Fix: copy the new text into the generated fixture, the shipped fallback in
`plugins/bob-ledger-tools/src/279c-plugin-task-tags-api.js:265`, and the copy in
`scripts/test-navigation-task-card-tags-stage.cjs:28`. Then rebuild `main.js`.

---

\## CI failure

- **Node:** `scripts/test-ledger-tools-task-tags.cjs::the fallback fixture matches bob-cli output for the three-reserved config`

Both strings are constants in the two repositories. With bob already built, the test fails the same way each time (2 of 2 runs on athena).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18x: bob-plugins task-tags fallback still has the old #agent description, so its parity test fails [open]"]
```
