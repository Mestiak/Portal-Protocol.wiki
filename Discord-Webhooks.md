# Discord Webhooks

Portal Protocol can send formatted Discord notifications for every log upload (success or failure).

![Webhook Example 1](screenshots/webhook_1.png)

![Webhook Example 2](screenshots/webhook_2.png)

## Setup

### 1. Create a Discord Webhook

1. Open your Discord server settings
2. Go to **Integrations** → **Webhooks** → **New Webhook**
3. Choose a channel and name (e.g., "Raid Logs")
4. Copy the webhook URL

### 2. Add to Portal Protocol

1. Open Portal Protocol → **Settings** → **Discord**
2. Click **Add Webhook**
3. Paste the webhook URL
4. Configure filters and options (see below)
5. Click **Test** to send a sample embed

## Webhook Options

### Targeting

| Option | Description |
|--------|-------------|
| **Thread ID** | Send to a Discord thread instead of the main channel |
| **No Link** | Don't include a link to dps.report in the embed |

### Filters

| Filter | Options |
|--------|---------|
| **Type** | Raids, Strikes, Fractals, CMs |
| **Outcome** | Kill, Wipe |
| **Mode** | Normal, CM, LCM, Quick Play |
| **Boss** | Specific boss names |

### Role Pings

Add Discord roles to ping when a matching log is uploaded:
- `@everyone` / `@here`
- Custom named roles (e.g., `@RaidLead`, `@Healer`)

Roles are configured per-webhook.

## Embed Format

```
[Raid] Twin Largos CM — Kill ⏱ 5:23
Players: 10 | Mode: CM | LCM: No
Squad: 2位 3水 2燃 1预告 1德鲁伊 1客服
[View on dps.report](https://dps.report/...)
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Webhook returned 404" | Check the webhook URL is correct and not deleted |
| "Webhook returned 401" | The webhook may be invalidated — create a new one |
| Message not in thread | Verify the Thread ID is correct |
| Roles not pinging | Ensure roles exist and the bot has permission to ping them |
