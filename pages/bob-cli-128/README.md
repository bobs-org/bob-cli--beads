# Bead: bob-cli-128 — Empty section selectors @p#"" and @p#^tag silently turn routed notes into inbox tasks

[Bead Pages](../README.md) / bob-cli-128

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-124--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-124.md) · **Size:** medium
**Created:** 2026-12-21 20:37:29 EST

## Description

For ordinary routes, align editor and execution handling of explicitly empty section names and missing sections before ^id. Preserve the intentionally valid bare @p# and existing notebook rules. Check leading and trailing markers and atomic refusal, including a draft with an earlier valid item. The writer change on bob-cli-124 cannot handle a token parsed as task prose.

---

\## Bug

- **Location:** `src/native/capture_language/tokens.rs (parse_hash_section_and_id, parse_route_token, parse_terminal_route_token)`

With BOB_DIR pointing at a temporary vault with p.md containing ## Tasks, compare bob capture-parse -f json and bob capture --dry-run -f json on the single argument jot @p#"" (include both literal quotes), then jot @p#^tag. On installed bob 3a27186 parse reports a bullet on p for the first and an incomplete section on p for the second. Both dry runs return ok:true, kind:task, route:null, relative_target:mac_inbox.md. The same token handling remains at e94d406e. parse_route_token returns None for incomplete_section but terminal refusal only checks unterminated quotes or incomplete IDs.

Submitting a draft can file a task in the wrong note with the destination marker in its text.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-128: Empty section selectors @p#\"\" and @p#^tag silently turn routed notes into inbox tasks [open]"]
```
