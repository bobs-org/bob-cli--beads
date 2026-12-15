# Bead: bob-cli-mp — bob-emoji suggestForLabel ranks noisy prefix matches first in the Emoji Slot

[Bead Pages](../README.md) / bob-cli-mp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1da.f0--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1da.f0.md) · **Size:** large
**Created:** 2026-11-17 08:35:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-mf][1] | improves the suggestForLabel ranking behind the Emoji Slot panel that bob-cli-mf shipped |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mf/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `plugins/bob-emoji/src/050-plugin.js` (`suggestForLabel`, bob-plugins repo)

The Emoji Slot picker's first "For "<label>"" row surfaces noisy prefix matches
once the well is discoverable (see plan `202611/emoji_well_visible.md`: now that
people can find the panel they will see its noisy first row more often). Measured
with the vendored catalog:

- "How I use SASE" → 👤 👥 😐 😒 🤢 😵‍💫
- "foo" → 🦶 👣 🏈 😋 🦵 🥭
- "Dining out" → ↘️ ⬇️ ↙️ 😵 📤 ☺️
- "Draft", "Groceries", and "Conclusion" → nothing
- Good matches: "Coffee" → ☕, "Memory" → 🧠

Relates to the closed epic bob-cli-mf, where api v1 and the CLDR keywords landed.
No code change was made here; this bead tracks the ranking improvement.

Repro: open any Emoji Slot (album Schema Card choice-add, Bank setup category, or
Category card new category) with an empty query and a label such as "foo" or
"Dining out"; the first section shows the noisy picks above.

Impact: every empty-query picker open leads with irrelevant suggestions, which
undermines the newly discoverable well.

---

\## Bug

- **Location:** `plugins/bob-emoji/src/050-plugin.js suggestForLabel`

Open any Emoji Slot with an empty query and label 'foo' or 'Dining out'; the first section shows noisy prefix picks (foot/face rows, arrows) instead of related emoji

Every empty-query picker open leads with irrelevant suggestions, undermining the newly discoverable well

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-mp: bob-emoji suggestForLabel ranks noisy prefix matches first in the Emoji Slot [ready]"]
```
