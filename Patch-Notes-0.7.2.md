# Portal Protocol 0.7.2 — Patch Notes

*October 12, 2026*

## 🐞 Bug Fixes

### Quick Play Badge Detection Fixed
Quick Play logs were incorrectly displaying as "Normal Mode" instead of "Quick Play" on the log card. Three root causes were identified and fixed:

1. **Local EVTC Parser** (`evtc_parser.rs` — `parse_is_quick_play`): the function only checked `isBuff == 1`, the old arcDPS format. New arcDPS builds (>= 20260501) encode buff applications as state change events (statechange 18 = BuffInitial, 69 = BuffApply, 70 = BuffChange) without setting `isBuff == 1`. The parser now recognizes all three state change values in addition to the legacy `isBuff == 1` check.

2. **Boss Name Allowlist** (`uploader.rs` — `QUICK_PLAY_BOSS_NAMES`): two typos — `"prototypvermilion"` and `"prototyparsenite"` (missing 'e' in "prototype") — caused Old Lion's Court Prototype variant logs to fail the allowlist match, silently discarding the local parse result. Fixed to correct names.

3. **EI Runner Allowlist** (`ei_runner.rs` — `qp_allowed_bosses`): the EI enrichment path's allowlist was missing all four Prototype variant boss names (`prototypevermilion`, `prototypearsenite`, `prototypeindigo`, `prototypegold`). All added for consistency.

**Fallback**: added a `fightMode`-based fallback that checks `metadata.fightMode` (when set to "Quickplay Normal Mode" or "fm-quickplay") to mark the log as Quick Play when local detection is indeterminate (`is_quick_play` is `None`). The fallback never overwrites a local `Some(false)` result.

**ApiTracker Clears**: Quick Play logs are now excluded from weekly clears tracking and staleness checks.

**Tests**: 6 unit tests added covering new-format state change detection (18/69/70), old-format detection (`isBuff == 1`), non-QP skill ID rejection, and non-player target rejection.

### Convergence VL Rank Leakage Fixed
Janthir CM Convergences (e.g. Decima CM Convergence) were incorrectly receiving raid boss Void Lounge ranks (e.g., "The Stormsinger" for Decima) because convergences share boss names with raid bosses.

Fix: `vl_ranks.rs` added `is_convergence: bool` parameter to `auto_rank_for()` and `auto_petrified_for()` — both return `None`/`false` early when `is_convergence` is true, preventing raid-boss VL ranks from being auto-awarded on convergence logs. `uploader.rs` updated all 4 call sites to pass `record.is_convergence == Some(true)`. `+page.svelte` added early return to `vlCurrentRanks()` for convergence logs.

### Auto-Update Signature Fix
Fixed the v0.7.2 release's `latest.json` having an empty Windows signature (`sig_len=0`). The glob pattern `*Setup.exe.sig` (capital S) failed to match `x64-setup.exe.sig` (lowercase s) on Linux CI runners (case-sensitive filesystem). Changed to `*.exe.sig` for a correct match. With an empty signature, Tauri's auto-updater would download the installer but never show the install prompt.

## 🚀 Improvements

### Slower Watcher Polling (5s, Configurable)
The folder watcher that detects new `.evtc`/`.zevtc` files when auto-upload is enabled now polls every 5 seconds instead of every 1 second, reducing background network spikes. Configurable via `AppConfig.watch_poll_interval_ms` in config; floor of 100ms enforced; existing configs without this setting automatically default to 5000ms.

### In-Memory History Dedup
Previously, every time the watcher detected a file, the app loaded the entire `history.json` from disk (2,100+ records) just to check if the file was already uploaded. Now, at app startup, all already-uploaded file paths are loaded once into an in-memory `HashSet`. New detections do a fast hash-table lookup, eliminating repeated disk reads.

### Path Normalization for Dedup Check
The already-uploaded check normalizes file paths before comparing. `C:\logs\file.EvTC`, `c:/logs/FILE.evtc`, and `C:\Logs\File.evtc` are all treated as the same file, preventing duplicate uploads from path casing or separator differences.

### Cache Invalidation on History Changes
The in-memory history cache is now rebuilt from disk every time history is modified — whether clearing all history, deleting a single log from history, or bulk-deleting logs. The cache never gets stale.

### Version Alignment
Bumped `Cargo.toml` from 0.7.0 to 0.7.1 to align with `package.json` and `tauri.conf.json`.

### Elite Insights CLI Update (v3.30.0 → v3.30.2)
Re-extracted the bundled EI from the correct CLI-only package instead of the full GUI package, fixing a long-standing issue where local EI parsing would silently fall back to dps.report-only mode. Version bump: GW2EIParserCommons 0.330.0 → 0.330.2, GW2EIEvtcParser 0.88.0 → 0.88.2. New files: `runtimes/win/lib/net8.0/` folder (native .NET 8 DLLs).

### Vloxx (Nexus of Eternity) CM Support
Vloxx was incorrectly treated as "Normal mode only" — now correctly detects as CM when the boss has 70M+ HP (per EI's health-based detection). CM status now comes from the bundled Elite Insights parser instead of dps.report, preventing overwrites from the fallback path. Ura AHR (After Health Regeneration) badge detection fixed for edge cases where EI uses different phase names.

## 🏆 New Void Lounge Ranks

### Crustacean Corraler (Kela CM)
Auto-awarded on successful Kela CM kill. Badge: bg `#33272e`, text `#b64955`.

### True Visionary (Vloxx CM)
Auto-awarded on successful Vloxx CM kill; players must be alive in the 10% phase. Badge: bg `#1f2b43`, text `#5793df`.

## 🙏 Credits & Thanks

### Quick Play Detection Research
Thanks to the Void Lounge Council for assistance with arcDPS state change format verification.

---

## Release Assets

14 assets in the v0.7.2 release:

| Asset | Size |
|-------|------|
| `latest.json` | 5.7 KB |
| `Portal.Protocol_0.7.2_x64-setup.exe` | 50.9 MB |
| `Portal.Protocol_0.7.2_x64-setup.exe.sig` | 448 B |
| `Portal.Protocol_0.7.2_x64_en-US.msi` | 52.8 MB |
| `Portal.Protocol_0.7.2_x64_en-US.msi.sig` | 448 B |
| `Portal.Protocol_0.7.2_aarch64.dmg` | 57.9 MB |
| `Portal.Protocol.app.tar.gz` | 55.5 MB |
| `Portal.Protocol.app.tar.gz.sig` | 436 B |
| `Portal.Protocol_0.7.2_amd64.AppImage` | 134.8 MB |
| `Portal.Protocol_0.7.2_amd64.AppImage.sig` | 448 B |
| `Portal.Protocol_0.7.2_amd64.deb` | 54.9 MB |
| `Portal.Protocol_0.7.2_amd64.deb.sig` | 440 B |
| `Portal.Protocol-0.7.2-1.x86_64.rpm` | 54.9 MB |
| `Portal.Protocol-0.7.2-1.x86_64.rpm.sig` | 444 B |

Note: DMG has no signature file — Apple Silicon app auto-updates use `app.tar.gz`, not the DMG.