# Settings

Portal Protocol's settings are organized into categories. Access them by clicking the **Settings** tab in the main navigation.

---

## General

| Setting | Description |
|---------|-------------|
| **Logs Folder** | Path to your ArcDPS logs folder (usually `Documents/GW2/addons/arcdps/arcdps.cbtlogs/`) |
| **Auto-Upload** | When enabled, new logs are uploaded automatically when detected |
| **Autostart** | Launch Portal Protocol when Windows starts |
| **Hide on Startup** | Start minimized to system tray |

---

## Appearance

| Setting | Description |
|---------|-------------|
| **Accent Color** | Choose from presets or pick a custom color. Changes the entire app's theme instantly |
| **Font Family** | Select from Inter, Outfit, or system fonts |
| **Compact Mode** | Reduce spacing for denser log cards |
| **Reduce Motion** | Disable animations for accessibility |
| **Sidebar** | Collapse or expand the left sidebar |

---

## Upload

| Setting | Description |
|---------|-------------|
| **Max Concurrent Uploads** | How many logs upload simultaneously (default: 2) |
| **Watch Stability Delay** | Wait time before uploading a new file (ms) — prevents partial file uploads |
| **Max Upload Retries** | Number of retry attempts for failed uploads |
| **Min Log Seconds** | Skip logs shorter than this (0 = upload all) |
| **Use Backup dps.report** | Fall back to alternative dps.report endpoint if primary is slow |

---

## Integrations

### dps.report

| Setting | Description |
|---------|-------------|
| **API Token** | Your dps.report API key (optional, for private logs) |

### GW2 Wingman

| Setting | Description |
|---------|-------------|
| **Enable Uploads to GW2 Wingman** | Send logs to Wingman for stat tracking |
| **Wingman Account** | Your Wingman account name |

### WvW

| Setting | Description |
|---------|-------------|
| **Enable WvW Mode** | When on, WvW logs appear as a separate group and are excluded from Wingman uploads |

---

## Discord Webhooks

Configure multiple Discord webhooks with independent filters. See [Discord Webhooks](Discord-Webhooks) for full documentation.

---

## Storage & Cache Maintenance

| Setting | Description |
|---------|-------------|
| **Max Cached Logs to Keep** | Number of parsed logs kept on disk (0–200, default 50). 0 = unlimited |
| **Log Cache Size** | Current disk usage by cached logs |
| **Clear Cache** | Delete all cached parsed logs |
| **History Cache Size** | Current disk usage by upload history |
| **Clear History** | Delete all upload history |

---

## Backup & Restore

| Action | Description |
|--------|-------------|
| **Export Settings** | Download your config as a JSON file |
| **Import Settings** | Restore config from a JSON file |
| **Open Settings Folder** | Open the config directory in file explorer |
| **Save Settings** | Force-save current config to disk |
| **Reset Window Size/Position** | Restore default window dimensions |

---

## Updates

| Action | Description |
|--------|-------------|
| **Check for Updates** | Manually check for new releases |
| **Current Version** | Shows installed version (from tauri.conf.json) |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open logs folder |
| `Ctrl+U` | Upload logs |
| `Ctrl+R` | Refresh feed |
| `Ctrl+,` | Open settings |
| `Ctrl+Q` | Quit app |
