# Bead: bob-cli-89 — Bob Mac Capture preserves BOB\_CONFIG, but bob reads BOB\_CONFIG\_FILE, so config overrides never reach app-launched bob

[Bead Pages](../README.md) / bob-cli-89

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.1n.final` · **Size:** small
**Created:** 2026-10-16 07:41:52 EDT · **Closed:** 2026-10-16 12:00:13 EDT

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/BobEnvironment.swift:56-65 (preservedOverrideKeys)`

`BobEnvironment.preservedOverrideKeys` (bob-mac-capture `Sources/CaptureCore/BobEnvironment.swift:56-65`, added in the app foundation commit 9030832) lists `"BOB_CONFIG"`. No bob-cli code reads `BOB_CONFIG`; bob resolves its config file from `BOB_CONFIG_FILE` (bob-cli `src/native/config/mod.rs:25`), and every bob help text documents `BOB_CONFIG_FILE`.

Repro (source-level):
1. `grep -rn '"BOB_CONFIG"' bob-cli/src` → no matches; `grep -rn BOB_CONFIG_FILE bob-cli/src/native/config/mod.rs` → the only config override.
2. `grep -n BOB_CONFIG bob-mac-capture/Sources/CaptureCore/BobEnvironment.swift` → only `"BOB_CONFIG"` in `preservedOverrideKeys`.
3. Launch Bob Mac Capture with `BOB_CONFIG_FILE=/some/other/config.yml` in its environment: the scrubbed environment handed to `bob` drops it, so `bob` falls back to `~/.config/bob/config.yml` (or `$XDG_CONFIG_HOME`, which is also not preserved).

Fix: replace (or add alongside, for safety) `"BOB_CONFIG_FILE"` in `preservedOverrideKeys`, and add a `BobEnvironment` unit test that pins the key set against bob's documented environment variables.


Low today: the default `~/.config/bob/config.yml` is resolved through `HOME`, which is passed. It bites whenever the app is launched with a non-default `BOB_CONFIG_FILE` (debugging, test fixtures, or a relocated config): capture routing (`url_routing`), plan budgets, and any future capture config such as the proposed saved-templates cap (research:202610/capture_template_shelf/capture_template_shelf__final.md) would silently read a different config from the one the terminal `bob` uses.

## Notes

[2026-10-16T16:00:13Z · bob-cli-8b.land] bob-cli-8b.land: bob-mac-capture cb4c01e (bob-cli-8b.3, saved-templates mac-core step 5) replaced BOB_CONFIG with BOB_CONFIG_FILE in BobEnvironment.preservedOverrideKeys (Sources/CaptureCore/BobEnvironment.swift:59) and also preserves BOB_CAPTURE_TEMPLATES_FILE and XDG_STATE_HOME; Tests/CaptureCoreTests/BobEnvironmentTests.swift:26-43 pin BOB_CONFIG_FILE present and BOB_CONFIG absent. CaptureCoreTests passed on macOS CI run 38915109255 and athena portable-check.

## References

- research:202610/capture\_template\_shelf/capture\_template\_shelf\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-89: Bob Mac Capture preserves BOB_CONFIG, but bob reads BOB_CONFIG_FILE, so config overrides never reach app-launched bob [closed]"]
```
