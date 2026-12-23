# Features Overview

## Uploads Feed Tab

The **Uploads Feed** is the main view you see when you open Portal Protocol. It's your real-time dashboard for all log activity.

### How It Works

| Source | What Happens |
|--------|-------------|
| **New logs** | When ArcDPS creates a new `.evtc` file in your watched folder, it appears here automatically |
| **Dragged logs** | Drag and drop `.evtc` or `.zevtc` files anywhere on the app to queue them for upload |
| **Upload Queue** | Bottom bar shows queued, active, completed, and skipped (deduplicated) uploads |
| **Auto-Upload** | Enabled by default — the app watches your ArcDPS folder and uploads without manual intervention |

### Feed vs History

| Tab | Purpose | Persistence |
|-----|---------|-------------|
| **Uploads Feed** | Real-time view of uploads in progress and recently completed | Temporary — logs move to History after completion |
| **History** | Complete archive of all uploaded logs | Permanent — logs stay until manually deleted |

> **Important:** Deleting a log from the Uploads Feed **only removes it from this view**. The log remains in your History. To permanently delete, remove it from the History tab.

### Log Card Layout

Each log card displays key information at a glance:

![Log Card](screenshots/log_card.png)

#### Card Header

| Element | Description |
|---------|-------------|
| **Boss portrait** | Icon for the encounter (Ura, Twin Largos, Cerus, etc.) |
| **Boss name** | Canonical name from EI or dps.report (e.g., "Twin Largos CM") |
| **Mode badges** | CM (Challenge Mode), LCM (Legendary CM), QP (Quick Play), AHR (After Health Regen) |
| **Duration** | Fight length (e.g., "5:23") |
| **Player count** | Number of players in the squad |
| **Boss HP** | Remaining HP at wipe or "Killed" on successful clears |
| **Timestamp** | When the log was uploaded |

#### Card Buttons

##### Primary Actions (Always Visible)

| Button | Icon | Function |
|--------|------|----------|
| **Stats** | 📊 | Opens the [Stats Modal](Stats-Modal) with boon uptime, player DPS, defense/support summaries, and encounter mechanics |
| **Open Log** | 🔗 | Opens the full log report in your browser |
| **Copy Link** | 📋 | Copies the dps.report URL to clipboard |
| **2D Replay** | 🎮 | Opens an interactive 2D visualization of the fight |
| **View Report** | 📄 | Opens the locally generated Elite Insights HTML report in your browser |

##### Secondary Actions (Visible on Hover/Expand)

| Button | Icon | Function |
|--------|------|----------|
| **Notes** | 📝 | Add, view, or delete notes attached to this log. Badge shows note count |
| **VL Rank** | 🏅 | View Void Lounge ranks awarded to this log |
| **Move** | 📂 | Move log to a different subfolder within the same session |
| **Save** | 💾 | Save log to a session/folder (appears when log isn't in a session) |
| **Send to Wingman** | ✈️ | Manually trigger Wingman import for this log |
| **Troubleshoot** | ❓ | Show diagnostic information (appears for failed uploads) |

##### Overflow Menu (⋯)

Additional actions accessible via the three-dot menu:

| Action | Description |
|--------|-------------|
| **Retry Upload** | Re-attempt upload (for failed logs) |
| **Open in Explorer** | Open the `.evtc` file location in file explorer |
| **Copy Diagnostics** | Copy error details for troubleshooting |
| **Save Diagnostics** | Save diagnostic report to a text file |
| **Remove from Feed** | Delete this log from the Uploads Feed view (stays in History) |

### Wingman Badges

When Wingman uploads are enabled, each log card shows a Wingman status badge:

| Badge | Color | Spinner | When |
|---|---|---|---|
| Imported | emerald | no | Already in Wingman's database |
| Verifying… | light blue | yes | Re-checking Wingman's database (2-min cooldown) |
| Uploading… | purple | yes | Elite Insights running + bundle sending |
| Pending | amber | no | Started, waiting for Wingman; click to re-check |
| Completed | green | no | Fresh import succeeded |
| Send to Wingman | red | no | Import failed (Wingman unreachable); click to retry |
| Wingman offline | slate | no | Wingman service down; retries when it recovers |
| Retrying in Xs | slate | no | Failed retry waiting for next attempt (backoff) |
| Paused | slate | no | Uploads paused, log queued |

### Upload Stepper

When a log is being processed, a stage stepper shows real-time progress:

![Active Upload Stepper](screenshots/active_upload.png)

| Stage | Description |
|-------|-------------|
| **Queued** | Log is waiting in the upload queue |
| **Reading** | Reading the `.evtc` file from disk |
| **Parsing** | Extracting data via Elite Insights (boss, HP, players, success) |
| **Uploading** | Sending the file to dps.report |
| **Resolved** | Upload complete — log now has a permalink |

> **Parallel Processing:** Parsing and Uploading happen simultaneously. The card updates in real-time as each stage completes.

### Upload Queue Bar

The bottom bar shows upload progress at a glance:

| State | Color | Description |
|-------|-------|-------------|
| **Queued** | ⬜ Gray | Logs waiting to be processed |
| **Active** | 🟡 Yellow | Currently uploading (with spinner) |
| **Done** | 🟢 Green | Successfully uploaded |
| **Skipped** | 🟠 Amber | Duplicate (already in history) |

Click the bar to expand the full queue drawer with per-log status.

### Filters

Filter your feed by:

![Filters](screenshots/filters.png)

- **Boss** — Specific encounter
- **Mode** — Normal, CM, LCM, QP
- **Outcome** — Kill, Wipe
- **Date** — Time range (Today, 7 days, 30 days, This month, Custom)
- **Professions** — Filter by profession (core → elite spec)
- **Has Notes** — Only show logs with notes attached

![Professions Step 1](screenshots/professions_1.png)

![Professions Step 2](screenshots/professions_2.png)

### Capture Sessions

Capture Sessions let you automatically collect new logs into a folder:

1. **Start Capture** — New logs are tagged with the session name
2. **Pause/Resume** — Temporarily stop collecting
3. **End Capture** — File collected logs into a subfolder

This is useful for organizing logs by raid night without manual sorting.

---

## Folders Tab

**Folders** let you organize your logs into custom groups.

![Folders](screenshots/folders.png)

### Use Cases

- Group logs by **static** (e.g., "Team Madness", "Datard Strats")
- Group by **week** (e.g., "Week 34", "September Clears")
- Group by **content** (e.g., "Raid Practice", "Fractal Runs")
- Personal organization (e.g., "Best Pulls", "Learning Logs")

### How It Works

| Action | How |
|--------|-----|
| **Create folder** | Click "+" in the Folders panel |
| **Add logs** | Drag cards from Feed to folder |
| **Remove logs** | Drag out of folder or use card menu |
| **Rename folder** | Double-click folder name |
| **Delete folder** | Hover → click X (logs return to Feed) |
| **Color folder** | Pick a color for visual organization |

### Sessions

Sessions are **time-based containers** for folders:
- Each session represents a raid night or time period
- Folders inside a session group logs from that period
- Great for tracking progression over weeks

### Example Structure

```
📂 Datard Strats (Session)
  ├── 📁 Week 1 (Folder)
  │   ├── Twin Largos — Wipe 45%
  │   ├── Twin Largos — Wipe 12%
  │   └── Twin Largos — Kill 5:23
  └── 📁 Week 2 (Folder)
      ├── Twin Largos — Kill 4:58
      └── Ura — Wipe 30%
```

---

## Clears Tab

The **Clears Tab** tracks your weekly raid and strike clears.

![Clears Tab 1](screenshots/clears_1.png)

![Clears Tab 2](screenshots/clears_2.png)

### Weekly Raid Clears

Shows a checklist of all raid bosses with:
- **Boss Name** — The encounter name
- **Daily/Weekly badge** — Marks if it's a daily or weekly clear
- **CM indicator** — If you have a CM clear this week
- **Status** — Cleared (green) or Not yet (gray)

### Supported Content

| Type | Bosses Tracked |
|------|----------------|
| **Raids** | All encounters from Spirit Vale to Mount Balrior |
| **Strikes** | Icebrood Construct, Fraenir of Jormag, etc. |

### How It Works

- **Auto-detection** — Uploaded logs automatically mark bosses as cleared
- **Weekly reset** — Resets on Tuesday (GW2 weekly reset)
- **CM tracking** — Separate column for Challenge Mode clears

### Reset Countdowns

The tab displays time remaining until:
- **Daily Reset** — Countdown to next daily raid rotation
- **Weekly Reset** — Countdown to next weekly clear reset (Tuesday)

### Daily Raid Badge

A special badge appears for the **Daily Raid** boss. This rotates daily according to GW2's daily raid rotation.

---

## Analytics Tab

The **Analytics Tab** provides detailed statistics for your raid, strike, and fractal encounters.

![Analytics Overview](screenshots/analytics_1.png)

![Analytics Charts](screenshots/analytics_2.png)

### Overview Dashboard

| Metric | Description |
|--------|-------------|
| **Total Encounters** | All logs tracked |
| **Clears** | Successful kills |
| **Wipes** | Failed attempts |
| **Success Rate** | Percentage of clears |

### Boss Breakdown

View statistics per boss:
- Clear count
- Fastest kill
- Average duration
- Success rate

### Mode Distribution

See how your logs split across modes:
- **Normal Mode** — Standard encounters
- **Challenge Mode (CM)** — CM encounters
- **Legendary CM (LCM)** — LCM encounters
- **Quick Play (QP)** — Quick Play mode

### Personal Records

Track your best performances:
- **Fastest Kills** — Quickest clear per boss
- **Best Pulls** — Highest HP burned on wipe
- **CM Times** — Completion times for challenge modes

### Trends

View historical data:
- Clears over time (daily/weekly/monthly)
- Success rate trends
- Most-played encounters

### Filters

Narrow down your analytics by:

![Analytics Filters 1](screenshots/analytics_3_v2.png)

![Analytics Filters 2](screenshots/analytics_4.png)

- Date range
- Encounter type (Raids/Strikes/Fractals)
- Mode (Normal/CM/LCM/QP)
- Specific bosses
- Profession (core → elite spec)

### Cerus Leaderboard

Filter to a Cerus fight and a **Leaderboard** appears with a Load button. Click it to aggregate every matching log into per-player rankings:
- Orbs collected
- Cry of Rage hits
- Envy Wall strips
- Malice damage
- Avg DPS

### Stats Modal

The **Stats** button opens the combat analysis modal. It includes Boon Uptime, Defense, Support, phase controls, and encounter-specific tabs for Cerus (Shadows, Orbs, Empowered), Harvest Temple (Revealed), Vale Guardian (Teleports), Deimos (Oils), Dhuum CM (Pick Ups), Statues of Darkness (Stun Overrides), Ura (Shards), and Aetherblade Hideout CM (Exposed).

See the [Stats Modal](Stats-Modal) page for the full feature breakdown, data sources, and limitations.

---

## Summary

| Tab | Purpose |
|-----|---------|
| **Uploads Feed** | Real-time view of uploads in progress and recently completed |
| **History** | Complete archive of all uploaded logs |
| **Folders** | Organize logs into custom groups and sessions |
| **Clears** | Track weekly raid/strike clear progress |
| **Analytics** | View statistics, records, and trends |
| **Stats** | Combat analysis modal with boon uptime, defense/support summaries, and encounter mechanics |
