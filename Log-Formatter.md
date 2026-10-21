# Log Formatter

The **Log Formatter** generates formatted Markdown reports from your filtered logs, ready to paste into Discord or forums.

## Accessing the Formatter

1. Go to the **Uploads Feed** or **History** tab
2. Select logs using checkboxes (single or multi-select)
3. The formatter panel appears on the right side

## Formatter Options

| Option | Description |
|--------|-------------|
| **Include Results** | Show Kill/Wipe status for each log |
| **Include Convergence Time** | Show total time for convergence wings |
| **Include Boss Time** | Show individual boss encounter duration |
| **Include Dates** | Show when each log was uploaded |
| **Include Specs** | Show squad composition (professions/elite specs) |
| **Include Best Pull** | Show best pull percentage for wipes |

## Character Limit

The formatter shows a character counter: `X / 2000 chars`

- **Green**: Under limit — safe to paste
- **Red**: Over limit — Discord will truncate your message

Toggle options to reduce the character count.

## Copy to Clipboard

Click **📋 Copy** to copy the formatted report to your clipboard. A brief "Copied!" confirmation appears.

## Report Format

### Example Output

![Log Formatter](screenshots/log_formatter.png)

```markdown
**Raid Wing 1 - Spirit Vale**
─────────────────────────────
✓ Gorseval — Kill ⏱ 4:32 | 👥 10 Players
✗ Cairn — Wipe 75.3% HP Left ⏱ 3:15 | 👥 10 Players
  └ Matthias — Wipe 45.2% HP Left
─────────────────────────────
Best Pull: Matthias 12.5% HP Left
```

### Supported Content

The formatter automatically organizes logs by their content type and displays:

| Content Type | Example |
|--------------|---------|
| **Raids** | Wing-by-wing breakdown with boss names |
| **Strikes** | Mission name + boss results |
| **Fractals** | Boss segments |
| **Convergences** | Multi-boss instances |

### Raid Wing Formatting

For raids, the formatter groups logs by wing and includes:

```
**Raid Wing 1 - Spirit Vale**
─────────────────────────────
Boss 1 Name — Result
Boss 2 Name — Result
─────────────────────────────
```

### Strike Mission Formatting

For strikes, the formatter shows the mission name:

```
**Voice and Claw of the Fallen**
─────────────────────────────
Voice — Kill
Claw — Kill
─────────────────────────────
```

### Tips

- **Filter first**, then format — the report only includes visible (filtered) logs
- **Multi-select** to include multiple wings in one report
- **Toggle options** to fit Discord's 2000 character limit
- **Use Best Pull** for wipe analysis discussions

---

## Technical Details

The formatter uses the shared `format.ts` library for consistent output. It's located in the sidebar panel for quick access while browsing logs.

| File | Purpose |
|------|---------|
| `src/routes/+page.svelte` | Formatter UI + logic |
| `src/lib/format.ts` | Core formatting functions |
