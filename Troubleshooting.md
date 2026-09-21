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
