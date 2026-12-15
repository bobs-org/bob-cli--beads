# Bead: bob-cli-o8 — copyChipSerialize picks a bob-copy fence marker that an indented \`\`\` body line closes early

[Bead Pages](../README.md) / bob-cli-o8

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-nu.land` · **Size:** small
**Created:** 2026-11-20 13:48:28 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-chips/src/020-grammar.js copyChipSerialize (fence marker choice)`

In bob-plugins (master ee941a1+):

\```bash
node -e 'const { helpers } = require("./scripts/copy-chips-test-helpers.cjs");
console.log(JSON.stringify(helpers.copyChipSerialize({ label: null, text: "a\n  ```\nb" })));'
\```

Output: `{"ok":true,"form":"block","markdown":"```bob-copy\na\n  ```\nb\n```"}`. The body line "  ```" (indented up to 3 spaces) is a valid CommonMark closer, so the fence closes early and the payload truncates to "a".

Root cause: copyChipSerialize in `plugins/bob-chips/src/020-grammar.js` counts backtick runs only at column 0 when choosing the fence marker. runChipSerialize already avoids this with its closer-aware marker choice (bob-cli-nu.3). Fix: count runs after leading whitespace (as runChipSerialize does) and update the copy vectors deliberately. scripts/test-command-chips-grammar.cjs pins COPY_VECTORS_SHA256, so re-pin it in the same change. This is an intentional copy-chip behavior change, so record it in docs/bob-chips.md.


Mod+Shift+Y (Make or edit chip) can write a bob-copy fence whose copied payload silently loses everything after an indented ``` line. The note text is not lost, but the chip copies the wrong bytes. It is rare: the text must contain an indented triple-backtick line.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-o8: copyChipSerialize picks a bob-copy fence marker that an indented ``` body line closes early [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify remaining small/medium product-bug candidates | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
