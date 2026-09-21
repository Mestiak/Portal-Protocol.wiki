# Features

## Log Management

### Auto-Upload
Portal Protocol watches your ArcDPS logs folder and automatically uploads new logs to dps.report. No manual intervention needed — just raid as usual.

### Log Feed
Browse all uploads with:
- Boss icons and encounter type badges
- CM/QP/LCM mode indicators
- Kill/Wipe status with duration
- Squad composition breakdown
- Clickable links to dps.report

### Sessions & Folders
- **Sessions** — Group logs by raid night, week, or any custom period
- **Folders** — Organize logs into custom folders with drag-and-drop
- **Search** — Find logs by boss, mode, outcome, or date

### Notes
Attach notes to individual logs — useful for tracking strategy discussions, loot drops, or personal reminders. Notes persist across app restarts.

## Discord Integration

### Rich Embeds
Send formatted kill/wipe notifications to Discord channels with:
- Boss name, duration, success/failure
- CM/LCM/QP badges
- Squad composition
- Link to full log on dps.report

### Webhook Configuration
- **Multiple webhooks** — Route different encounters to different channels
- **Filters** — Only notify for specific encounter types (Raids, Strikes, Fractals, CMs)
- **Outcome filters** — Only notify for kills, only for wipes, or both
- **Boss filters** — Only notify for specific bosses

### Role Pings
Configure named Discord roles to ping when a matching log is uploaded. Supports:
- @everyone / @here
- Custom named roles (e.g., @RaidLead, @Healer)
- Per-webhook role configurations

### Thread Targeting
Send webhook messages to Discord threads instead of the main channel. Useful for organizing logs by boss or week.

### Test Button
Send a sample embed to verify your webhook configuration before relying on it for real uploads.

## Analytics

### Encounter Statistics
- Clear counts by encounter type (Raids, Strikes, Fractals)
- Boss-specific breakdowns
- Mode splits (Normal, CM, LCM, Quick Play)
- Success rate tracking

### Personal Records
- Fastest kills per boss
- Best pull percentages
- CM completion times
- Historical trends

### Squad Planner
Plan raid compositions with role assignments. Track subgroup assignments and share with your static.

## Quality of Life

### Auto-Update
Built-in Tauri updater checks for new releases on startup. Downloads and installs updates automatically.

### Export
Copy formatted log summaries for Discord or forums. Supports multiple formatting options.

### Search & Filter
Find logs quickly by:
- Boss name
- Mode (CM, LCM, QP, Normal)
- Outcome (Kill, Wipe)
- Date range
- Has notes

### Customizable UI
- Dark theme (default)
- Configurable log card density
- Collapsible sidebar
