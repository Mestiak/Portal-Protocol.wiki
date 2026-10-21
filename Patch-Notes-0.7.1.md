# Portal Protocol 0.7.1 — Patch Notes

*September 22, 2026*

## ✨ New Features

### Void Lounge Ranks
You can now mark your logs with their respective Void Lounge rank to keep track of your log progress. Ranks are shown as color-coded badges on log cards and can be assigned or removed via the VL Rank button on each log.

Available for:
- **Cerus** (Temple of Febe) — CM and LCM
- **Harvest Temple** (The Dragonvoid) — CM and LCM
- **Greer, the Blightbringer** — CM and LCM
- **Decima, the Stormsinger** — CM and LCM
- **Ura, the Steamshrieker** — CM and LCM

### Favorite Logs
You can now mark logs as favorites with a star button on each log card. Favorites get a dedicated filter in the Filter Bar so you can quickly pull up your important logs across Feed, History, and Folders. Starred logs are persisted across app restarts.

### Boss Collapse/Expand in Logs
Click boss name headers (e.g., DECIMA, URA, GREER) in Uploads Feed, History Log, Folders, and Subfolders to collapse and expand individual boss log groups. Chevron indicator on the left shows state. All sections expanded by default.

## 🙏 Credits & Thanks

### Void Lounge Council
Thanks to the Void Lounge Council for granting permission to use their authorized rank icons in this app. Their icons give the VL Rank badges their authentic look and feel. Icons provided by the Void Lounge Discord server.

## 🎨 UI Enhancements

### Version Row in Settings
The Settings screen now shows the installed Portal Protocol version and the bundled Elite Insights version in a dedicated version row, so you can see at a glance which app and parser versions you're running.

### Sticky Toolbar Fix
Fixed the copy/paste toolbar on log cards not staying visible when scrolling through long log lists. The toolbar now sticks to the top of the viewport as you scroll.

## 📦 Dependencies

### Elite Insights Updated to v3.30
Bundled EI parser updated from v3.29 to v3.30. Adds support for Nexus of Eternity raid and convergence, FlyTo events, new buffs, and more.

## 🐞 Bug Fixes

### Cookie Vulnerability Fixed (GHSA-pxg6-pf52-xh8x)
Fixed a Dependabot-flagged vulnerability in the cookie package by applying an npm override to a patched version. No functional changes to the app.

### Notes State Sync
Fixed an issue where notes created in one view (e.g., Feed) didn't appear in other views (e.g., Folders) until switching tabs. All source arrays are now updated together.

### Auto-Updater Fixed
Fixed auto-updater not finding new releases. Now correctly queries GitHub Releases for updates.