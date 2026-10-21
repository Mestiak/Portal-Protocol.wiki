# Portal Protocol 0.7.0 — Patch Notes

*September 20, 2026*

## ✨ New Features

### Public GitHub Repository
Portal Protocol is now open-source on GitHub. Full source code available at https://github.com/Mestiak/Portal-Protocol under MIT License.

### GitHub Actions CI/CD
Automatic builds for Windows, macOS, and Linux on every tag push. Draft releases created with signed installers for all platforms.

### Wiki Documentation
Comprehensive documentation published to the GitHub Wiki, covering installation, features, settings, and troubleshooting.

### Auto-Updater via GitHub Releases
The Tauri auto-updater now queries GitHub Releases directly. Updates delivered natively through GitHub's infrastructure.

## 📝 Notes Feature

### Notes Reactivity Fixed
Notes added or deleted in Feed, History, Folders, and Subfolders now update the UI instantly without needing to close/reopen.

### Notes Count Badge
Notes button displays a badge with the number of notes on a log.

### Notes Button Highlight
Notes button visually highlights (accent color) when a log has notes.

### Keyboard Shortcut
Press Enter in the notes input field to quickly add a note.

### Has Notes Filter
New filter option in the Filter Bar to show only logs with notes attached.

## 📦 Dependencies

### Elite Insights Updated to v3.30
Bundled EI parser updated from v3.29 to v3.30. Adds support for Nexus of Eternity raid and convergence, FlyTo events, new buffs, and more.

## 🐞 Bug Fixes

### Notes State Sync
Fixed notes created in one view not appearing in other views until switching tabs. All source arrays now update together.