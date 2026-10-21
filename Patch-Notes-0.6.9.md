# Portal Protocol 0.6.9 — Patch Notes

## ✨ New Features

### Parallel Parsing & Upload
ArcDPS log parsing (Elite Insights) and dps.report upload now run concurrently instead of sequentially. Uploads start faster and the stepper shows both stages active simultaneously with independent animations.

### Nexus of Eternity in Weekly Clears Tab
Nexus of Eternity is now tracked in the Weekly Clears tab alongside other raid bosses.

### Updated Elite Insights to v3.29
Bundled EI parser updated from v3.27 to v3.29, adding Solitary Throne fractal support and various encounter detection improvements.

### Auto-Updater
Tauri v2 built-in updater checks for new releases on startup. New versions download and install automatically — no manual updates needed.

## 🎨 UI Enhancements

### Sticky Pagination Bar
Pagination bar sticks to the bottom of the History tab with a 16px offset for easy navigation.

### Settings Buttons Restyled
- `cache-clear-btn` (red) for destructive actions
- `cache-export-btn` (indigo) for data exports
- Reset window position button uses indigo style

### Settings Scroll Performance
Improved scroll performance in the Settings tab.

### Visual Refinements
Various visual polish throughout the app.

## 🐞 Bug Fixes

### Boss HP Display Fixed
- Twin Largos: case-insensitive substring matching for target names
- Old Lion's Court: substring matching instead of exact comparison
- Eyes of Fate: fixed British spelling "judgement" vs American "judgment"

### Autosave Optimization
`JSON.stringify(discord_webhooks)` in autosave effect now skipped when webhooks unchanged. Added `lastWebhooksHash` tracking to avoid unnecessary serialization.

---

*September 16, 2026*
