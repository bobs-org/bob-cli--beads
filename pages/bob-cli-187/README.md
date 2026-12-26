# Bead: bob-cli-187 — Read two mornings of review landing times on the Mac and compare them with the 0.5 s target

[Bead Pages](../README.md) / bob-cli-187

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-17p.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 15:29:51 EST

## Description

Required by `plan:202612/review_walk_landing_speed_1.md`, section "Landing this epic",
with reviewer decision `overnight_followup = yes`.

Read how fast real review landings were on the Mac, once from a freshly started Obsidian
and once from one left open overnight. This only reads. Do not restart Obsidian, switch
its tabs, or answer rows.

\```bash
ssh mac "zsh -lc 'obsidian eval code=\"JSON.stringify(app.plugins.plugins[\\\"bob-navigation-hotkeys\\\"].api.reviewWalk.timings())\"'"
ssh mac 'ps -axo lstart,comm | grep "MacOS/Obsidian$"'
\```

The second command says when Obsidian started. The rows are the last 50 landings since
then. They hold no note names. If Obsidian restarted during the two mornings, or a morning
had no walk, snooze this bead again.

1. Use rows with `noteChanged: true` and a number in `answerMs`. Those are answers.
   `paintMs - answerMs` is close to the time from the notice to the next note.
2. Compare the median and the worst with the target in
   `decisions:walk-landings-take-half-a-second`: under 0.5 s and under 1 s, with five tabs.
3. Report how long `answerMs` is. In the recording, about 1.2 s between the key and the
   write was never explained.
4. If only the overnight session misses the target, open a memory investigation through
   `/sase_new_task`. Start from the 8 GB Mac's swap use and Obsidian's 2.4 GB renderer.

First look, 2026-12-26 15:23 EST, Obsidian open since 13:59, navigation 2.139.0: eight
landings, only one of them an answer. It had five tabs open, `answerMs` 245, `openMs` 1082
and `paintMs` 1273, so about 1.03 s from the notice to the next note. One row proves
nothing, but it is over the target.

---

\## Feature proposal

Read reviewWalk.timings() on the Mac from a fresh session and from one left open overnight, and compare both with the speed target.

The epic measured athena. The Mac numbers need two real mornings, so they cannot be ready when the epic closes.

## References

- file:explicit:945592abaeeb2013faa8fbf8

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-187: Read two mornings of review landing times on the Mac and compare them with the 0.5 s target [open]"]
```
