# Features Overview

## Uploads Feed Tab

The **Uploads Feed** is the main view you see when you open Portal Protocol. It shows all your uploaded logs in a card-based layout.

### What You See

Each log card displays:
- **Boss portrait** — Icon for the encounter (Ura, Twin Largos, etc.)
- **Boss name** — Canonical name from EI or dps.report
- **Mode badges** — CM (Challenge Mode), LCM (Legendary CM), QP (Quick Play)
- **Outcome** — Kill (green) or Wipe (red) with duration
- **Squad composition** — Professions and elite specs of your group
- **Boss HP** — Remaining HP at wipe (or "Killed" on clears)
- **Notes indicator** — Shows if you attached notes to this log

### Card Features

| Feature | Description |
|---------|-------------|
| **Expand/Collapse** | Click a card to see full details: players, DPS, squad subgroups |
| **Notes** | Click the notes button to add/edit inline notes |
| **Copy URL** | Copy dps.report link to clipboard |
| **Delete** | Remove log from history |
| **Drag & Drop** | Drag cards to folders or sessions |

### Filters

Filter your feed by:
- **Boss** — Specific encounter
- **Mode** — Normal, CM, LCM, QP
- **Outcome** — Kill, Wipe
- **Date** — Time range
- **Has notes** — Only logs with notes

### Upload Queue

The bottom bar shows:
- **Queued** — Logs waiting to upload
- **Active** — Currently uploading
- **Done** — Completed uploads
- **Skipped** — Already uploaded (deduped)

---

## Folders Tab

**Folders** let you organize your logs into custom groups.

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

### Weekly Raid Clears

Shows a checklist of all raid bosses with:
- **Boss portrait** and name
- **Daily/Weekly badge** — Marks if it's a daily or weekly clear
- **CM indicator** — If you have a CM clear this week
- **Status** — Cleared (green) or Not yet (gray)

### Supported Content

| Type | Bosses Tracked |
|------|----------------|
| **Raids** | All encounters from Spirit Vale to Hall of Chains |
| **Strikes** | Icebrood Construct, Fraenir of Jormag, etc. |
| **Fractals** | Some fractal bosses (configurable) |
| **Convergences** | Decima, Greer, Ura |

### How It Works

- **Auto-detection** — Uploaded logs automatically mark bosses as cleared
- **Weekly reset** — Resets on Tuesday (GW2 weekly reset)
- **CM tracking** — Separate column for Challenge Mode clears

### Daily Raid Badge

A special badge appears for the **Daily Raid** boss. This rotates daily according to GW2's daily raid rotation.

---

## Analytics Tab

The **Analytics Tab** provides detailed statistics for your raid, strike, and fractal encounters.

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

### Combat Stats Modal

Click any log to open detailed combat stats:
- **Boon Uptime** — Per-player boon keeping (color-coded)
- **Player Performance** — DPS, cleave, max DPS
- **Squad Mechanics** — Rage hits, orb efficiency, etc.

---

## Summary

| Tab | Purpose |
|-----|---------|
| **Feed** | Browse, filter, and manage all your logs |
| **Folders** | Organize logs into custom groups |
| **Clears** | Track weekly raid/strike clear progress |
| **Analytics** | View statistics, records, and trends |
