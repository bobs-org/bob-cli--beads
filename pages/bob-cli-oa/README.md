# Bead: bob-cli-oa — Catalog TTY metadata so interactive bob commands refuse up front in Command Mode and command chips

[Bead Pages](../README.md) / bob-cli-oa

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-nu.land` · **Size:** large
**Created:** 2026-11-20 13:49:17 EST

## Description

\## Feature proposal

Add catalog TTY metadata, so that interactive bob commands refuse up front in Command Mode and in command chips.

Today bob __catalog's `gcal-ack` entry has effect `writes`, policy `preview-first`, `hosts: []`, and no TTY marker. So Command Mode's `resolve` returns `ready` for `run: bob gcal ack -n 7` (verified 2026-11-20 by bob-cli-nu.8 with bob-command-mode 0.4.0's resolver on bob 0.5.0's catalog). A command chip, or the sheet's Ctrl+Enter, would then start the explicit ack walk with no terminal.

Proposal:
- add a catalog field (for example `tty: "required"`) for interactive walks (`gcal ack` without `--dry-run`, and any other prompt-driven command), and bump the catalog protocol as its rules require;
- have bob-command-mode's `resolve` and the sheet refuse those steps with a reason like "needs a terminal". A chip then shows ⊘, and the sheet refuses or offers Copy.

Until then, the gtd_daily Ack row stays a copy chip: run `copy: bob gcal ack -n 7` in a terminal.


The command-chip epic (bob-cli-nu) ruled out any bob CLI or catalog change. Its adopt phase listed catalog TTY metadata as a planned follow-up (plan step 9, bob-cli-nu.8 note #2), and the reviewer's gtd_ack_copy_chip decision kept the Ack row a copy chip in the meantime.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-oa: Catalog TTY metadata so interactive bob commands refuse up front in Command Mode and command chips [ready]"]
```
