# Portal Protocol — Complete User Guide (Wiki Audit Draft)

> Draft for review. Source of truth: app v0.7.9. Images referenced as `screenshots/<name>.png` are placeholders — capture them from the live app and drop into `screenshots/`.

## Table of Contents
1. Overview
2. Getting Started
3. Uploads Feed
4. History Tab
5. Folders Tab
6. Clears Tab
7. Analytics Tab
8. Squad Planner
9. Log Formatter
10. Discord Webhooks
11. Settings
12. VL Ranks
13. Wingman Integration
14. Troubleshooting
15. FAQ
16. Wiki Audit — Coverage & Missing Images

---

## 1. Overview
Portal Protocol is a Guild Wars 2 combat-log uploader and log manager. It watches your ArcDPS logs folder, uploads to dps.report, tracks clears, sends Discord webhooks, and provides analytics — all from one desktop app.

**Key features:** Auto-upload, Discord webhooks (rich embeds, role pings, threads), Analytics, Notes on logs, Favorites, Folders/Sessions, Auto-update, VL Ranks, Wingman integration, Database maintenance.

**Screenshot needed:** `screenshots/overview_main.png` — main window with sidebar + Feed tab.

---

## 2. Getting Started
### System Requirements
- Windows 10+ (64-bit), macOS 11+, or Linux (Ubuntu 20.04+/Fedora 34+/Arch)
- ~200 MB disk space
- WebView2 (Windows 10), or webkit2gtk (Linux)

### Installation
Download from GitHub Releases. Run installer (.exe/.msi/.dmg/.AppImage/.deb).

### First Launch
1. Set ArcDPS log folder (usually `Documents/GW2/addons/arcdps/arcdps.cbtlogs/`).
2. (Optional) Configure Discord webhooks.
3. (Optional) Set dps.report token.

**Screenshot needed:** `screenshots/first_launch_settings.png`.

---

## 3. Uploads Feed
Real-time dashboard. New ArcDPS logs appear automatically; drag-and-drop `.evtc`/`.zevtc` to queue.

### Feed vs History
| Tab | Purpose | Persistence |
|-----|---------|-------------|
| Uploads Feed | Real-time uploads | Temporary |
| History | Complete archive | Permanent |

Deleting from Feed only removes from view; History retains it.

### Log Card
Header: boss portrait, name, CM/QP/Failed badges, HP%, duration, players, date. Body: stepper (Queued→Resolved), sub-boss HP (Twin Largos, CA arms, etc.), squad composition.

**Screenshot needed:** `screenshots/log_card.png`, `screenshots/log_card_expanded.png`.

### Upload Queue (bottom bar)
Shows queued/active/completed/skipped (dedup). Per-row cancel, clear-finished, pause/resume, persisted pause, live concurrency, progress bar.

**Screenshot needed:** `screenshots/upload_queue.png`.

---

## 4. History Tab
Paginated archive (default 25/page). Server-side filtering (boss, type, rank, profession, date/time, search). Delete with smooth animation. Favorites (star), Notes. Context menu: Delete, Copy Link, Add to Folder, Notes, VL Rank.

**Screenshot needed:** `screenshots/history_tab.png`, `screenshots/history_filter.png`, `screenshots/history_context_menu.png`.

### Database Maintenance (Settings → Storage)
- Optimize DB (VACUUM)
- Rebuild Index (REINDEX)
- Check Integrity (PRAGMA integrity_check)
- Backup DB (timestamped copy, keeps 7)

---

## 5. Folders Tab
Organize logs into sessions/subfolders. Drag logs in. Create/rename/delete folders.

**Screenshot needed:** `screenshots/folders_tab.png`.

---

## 6. Clears Tab
Track raid/strike/fractal clears per account. API key integration (ArenaNet). Refresh clears.

**Screenshot needed:** `screenshots/clears_tab.png`.

---

## 7. Analytics Tab
Clear counts, personal records, squad composition, trends. Filters: profession, boss, date range.

**Screenshot needed:** `screenshots/analytics_tab.png`.

---

## 8. Squad Planner
Plan squad compositions. Persisted to config.

---

## 9. Log Formatter
Generates Markdown reports from selected logs. Options: include results, convergence time, boss time, dates, specs, best pull. Character counter (2000 limit). Copy to clipboard.

**Screenshot needed:** `screenshots/log_formatter.png`.

---

## 10. Discord Webhooks
Rich embeds, role pings, thread targeting, filters (type/outcome/mode/boss). Multiple webhooks. Test button.

**Screenshot needed:** `screenshots/webhook_settings.png`, `screenshots/webhook_example.png`.

---

## 11. Settings
Categories: General, Appearance, Upload, Discord, Storage & Cache, Wingman, VL Ranks, Database Maintenance.

---

## 12. VL Ranks
Void Lounge ranks (Temple of Febe, Cerus, Vloxx CM/LCM). Auto-awarded on successful clears. Manual assignment via context menu.

**Screenshot needed:** `screenshots/vl_ranks.png`.

---

## 13. Wingman Integration
Imports logs to gw2wingman. Retry panel, offline handling, skip for convergences/story/WvW.

---

## 14. Troubleshooting
- App won't start (WebView2, macOS quarantine, Linux deps)
- Uploads not working (folder path, 403, stuck, EI parse failed)
- Discord webhooks (404/401, thread, roles)
- Analytics not loading
- DB size swings (WAL/free pages) — use Optimize DB

---

## 15. FAQ
- Free/open-source (MIT)
- OS support
- Safety
- ArcDPS logs support
- Multiple webhooks
- Role pings, threads

---

## 16. Wiki Audit — Coverage & Missing Images

### Coverage gaps vs app
- No dedicated page for: Favorites, Notes, Folders/Sessions management, Squad Planner, Clears tab detail, VL Ranks, Wingman, Database Maintenance, History delete animation, Favorites filter.
- Getting-Started lacks dps.report token steps detail.
- Settings page lacks Storage & Cache Maintenance section detail.
- Troubleshooting lacks DB integrity recovery ladder.

### Missing images (capture from app)
1. `screenshots/overview_main.png` — main window
2. `screenshots/log_card.png` — log card (exists? verify)
3. `screenshots/log_card_expanded.png` — expanded card
4. `screenshots/upload_queue.png` — bottom upload bar
5. `screenshots/history_tab.png`
6. `screenshots/history_filter.png`
7. `screenshots/history_context_menu.png`
8. `screenshots/folders_tab.png`
9. `screenshots/clears_tab.png`
10. `screenshots/analytics_tab.png`
11. `screenshots/log_formatter.png`
12. `screenshots/webhook_settings.png`
13. `screenshots/webhook_example.png` (exists? verify)
14. `screenshots/vl_ranks.png`
15. `screenshots/first_launch_settings.png`
16. `screenshots/settings_storage.png`
17. `screenshots/favorites_star.png`
18. `screenshots/notes_panel.png`

### Proposed wiki structure additions
- New pages: `Favorites.md`, `Notes.md`, `Folders.md`, `Clears.md`, `Squad-Planner.md`, `VL-Ranks.md`, `Wingman.md`, `Database-Maintenance.md`
- Update `_Sidebar.md` to link them.
- Add screenshot gallery per page.

---

*Draft — review and adjust.*