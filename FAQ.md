# Frequently Asked Questions

## General

### Is Portal Protocol free?
Yes. Portal Protocol is open-source (MIT License) and free to use. No subscriptions, no premium tiers.

### Does it work on my operating system?
- **Windows**: Windows 10 or later (64-bit)
- **macOS**: macOS 11 (Big Sur) or later
- **Linux**: Ubuntu 20.04+, Fedora 34+, Arch Linux, or similar

### Is Portal Protocol safe to use?
Yes. It's open-source, uses official APIs (dps.report, Discord), and doesn't modify game files. ArcDPS itself is permitted by ArenaNet for personal use.

### Does it work with my ArcDPS logs?
Yes. Portal Protocol reads standard ArcDPS EVTC files from the default logs folder.

## Discord Webhooks

### How do I create a Discord webhook?
1. Server Settings → Integrations → Webhooks → New Webhook
2. Choose channel and name
3. Copy the webhook URL

### Can I use multiple webhooks?
Yes. Portal Protocol supports multiple webhooks with different filters and configurations.

### How do I ping roles?
In the webhook settings, add role names (e.g., `@RaidLead`). The bot will ping matching roles when a log matches the webhook's filters.

### Can I send logs to a Discord thread?
Yes. Enter the Thread ID in the webhook settings. Find the Thread ID in Discord's URL or by enabling Developer Mode.

### Why isn't my webhook sending messages?
- Check the webhook URL is correct
- Verify the webhook wasn't deleted in Discord
- Check filters aren't blocking your logs
- Use the Test button to verify configuration

## Uploads

### Where do logs get uploaded?
Logs are uploaded to [dps.report](https://dps.report). You can view them there by clicking the link in Portal Protocol.

### Can I upload logs manually?
Yes. Drag and drop EVTC files onto the Portal Protocol window, or use the Upload button.

### Why are uploads stuck?
- Check your internet connection
- Verify your dps.report API key is valid
- Check if your firewall is blocking Portal Protocol

### What is EI parsing?
Portal Protocol uses Elite Insights to extract boss HP, phases, and player data from your logs. This data is shown in the log cards and analytics.

## Configuration

### Where is my config stored?
See [Troubleshooting](Troubleshooting.md) for platform-specific paths.

### How do I reset my config?
1. Close the app
2. Delete the config directory
3. Restart and reconfigure

### Can I backup my config?
Yes. Copy the `config.json` file from your config directory. Webhook URLs and notes are stored there.

## Contributing

### How can I contribute?
See [Contributing Guide](https://github.com/Mestiak/Portal-Protocol/blob/main/CONTRIBUTING.md).

### I found a bug. How do I report it?
Open an [Issue](https://github.com/Mestiak/Portal-Protocol/issues) with:
- OS and app version
- Steps to reproduce
- Screenshots if applicable
- Log files from your config directory
