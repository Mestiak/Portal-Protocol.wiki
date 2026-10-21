# Troubleshooting

## Common Issues

### App Won't Start

**Windows**: 
- Ensure WebView2 Runtime is installed (download from Microsoft)
- Check Windows Event Viewer for crash details

**macOS**: 
- If "App is damaged" appears, run: `sudo xattr -rd com.apple.quarantine /Applications/Portal\ Protocol.app`
- Requires macOS 11 (Big Sur) or later

**Linux**:
- Install dependencies: `sudo apt install libwebkit2gtk-4.0-dev libayatana-appindicator3-dev libssl-dev`
- If AppImage won't run: `chmod +x Portal-Protocol.AppImage`

### Uploads Not Working

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Logs not appearing | Wrong ArcDPS folder path | Check Settings → Logs → ArcDPS path |
| "dps.report returned 403" | Invalid API key | Check Settings → dps.report token |
| Uploads stuck at "Uploading" | Network/Firewall issue | Check firewall allows outbound to `dps.report` |
| "EI parse failed" | Corrupt EVTC file | Check if the EVTC file is valid |

### Discord Webhooks

| Error | Solution |
|-------|----------|
| "Webhook returned 404" | Verify URL is correct, webhook wasn't deleted |
| "Webhook returned 401" | Create new webhook, old one invalidated |
| Message not in thread | Check Thread ID format |
| Roles not pinging | Verify role names are exact (case-sensitive) |

### Analytics Not Loading
- No logs uploaded yet — analytics require at least one log
- Try refreshing the page
- Check if logs are in the current date range filter

## Auto-Update Issues

| Symptom | Possible Cause | Solution |
|---------|---------------|----------|
| Download starts but install prompt never appears | Empty or invalid signature in `latest.json` | Update to the latest release — this was fixed in v0.7.2 |
| "Update available" but download fails | Network/firewall blocking GitHub | Ensure `github.com` and `objects.githubusercontent.com` are reachable |
| App says it's up to date but a newer version exists | `latest.json` not yet published for the tag | Wait a few minutes — GitHub releases can take time to propagate |
| Update downloads but app doesn't restart | Installer running but app didn't close | Close Portal Protocol completely, then run the downloaded installer manually |

### How Auto-Update Works

Portal Protocol uses Tauri's built-in updater. On startup, the app fetches `latest.json` from the
GitHub Releases download URL. This file contains:
- Platform-specific installer URLs
- Minisign signatures for each installer

The app downloads the installer, verifies its signature, then shows an install prompt.

### Verifying latest.json Signatures

If auto-update isn't working, you can check if the `latest.json` has valid signatures:

```bash
curl -sSL https://github.com/Mestiak/Portal-Protocol/releases/download/v0.7.2/latest.json | python3 -m json.tool
```

All platform entries should have non-empty `signature` fields. An empty signature (`sig_len=0`)
means the release workflow failed to find the `.sig` file — typically due to a glob pattern
mismatch on the Linux CI runner (case-sensitive filesystem).

### Manual Update

If auto-update fails:
1. Visit [Releases](https://github.com/Mestiak/Portal-Protocol/releases/latest)
2. Download the appropriate installer for your OS
3. Run the installer (it will update your existing installation)

## Log Locations

### Portal Protocol Logs

| OS | Path |
|----|------|
| Windows | `%APPDATA%\com.usuario.gw2-log-uploader\` |
| macOS | `~/Library/Application Support/com.usuario.gw2-log-uploader/` |
| Linux | `~/.config/com.usuario.gw2-log-uploader/` |

### ArcDPS Logs

| OS | Default Path |
|----|--------------|
| Windows | `Documents/GW2/addons/arcdps/arcdps.cbtlogs/` |
| macOS | `~/Documents/GW2/addons/arcdps/arcdps.cbtlogs/` |
| Linux | `~/Documents/GW2/addons/arcdps/arcdps.cbtlogs/` |

## Reset Configuration

If you're experiencing persistent issues:

1. Close Portal Protocol
2. Delete the config directory (see paths above)
3. Restart Portal Protocol
4. Reconfigure from scratch

## Getting Help

- Open an [Issue](https://github.com/Mestiak/Portal-Protocol/issues) with:
  - OS version
  - App version (Help → About)
  - Log file from the config directory
  - Steps to reproduce
