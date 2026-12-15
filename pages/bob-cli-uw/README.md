# Bead: bob-cli-uw — Track Card acceptance e2e: chapter H2/H3 scroll finds no targets

[Bead Pages](../README.md) / bob-cli-uw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uk.land` · **Size:** large
**Created:** 2026-12-06 08:45:43 EST

## Description

\## Bug

- **Location:** `bob-plugins scripts/obsidian-track-ui-e2e-acceptance.cjs acceptance-chapter-scroll-h2-h3-light`

Repro: on athena, with bob-plugins 5ef736e7 and a current bob binary, run BOB_BIN=/tmp/bob-uk xvfb-run -a node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --theme light (or --suite acceptance --theme light). The check reports targets=[] (plus fatal duplicate); expected H2:Branch chapter then H3:Deep section scroll targets.

Impact: the acceptance suite stays red on master (249 checks, 6 failed in the full run); nested chapter outline scroll-to-heading is unverified.

---

\## Bug

- **Location:** `bob-plugins scripts/obsidian-track-ui-e2e-acceptance.cjs acceptance-chapter-scroll-h2-h3-light`

BOB_BIN=<current bob> xvfb-run -a node --experimental-websocket scripts/obsidian-track-ui-e2e.cjs --suite acceptance --theme light -e /snap/obsidian/current/app/obsidian -r /tmp/uk-accept.json -o /tmp/uk-accept-shots; check reports targets=[]

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uw: Track Card acceptance e2e: chapter H2/H3 scroll finds no targets [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.land][1] | Confirm tracked status of pre-existing failures seen during bob-cli-ur acceptance | 1 |
| read-by | [agent:bob-cli-va.land--1][2] | Check whether acceptance scroll e2e reds cover the chapter scroll h2-h3 check | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-va.land.md

<!-- sase:referenced-by:end -->
