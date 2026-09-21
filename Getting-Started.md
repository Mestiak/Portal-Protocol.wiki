# Getting Started

## System Requirements

| OS | Minimum Version | Disk Space |
|----|-----------------|------------|
| Windows | 10 (64-bit) | ~200 MB |
| macOS | 11 (Big Sur) | ~200 MB |
| Linux | Ubuntu 20.04 / Fedora 34+ | ~200 MB |

### Windows Prerequisites
- **WebView2 Runtime** — Usually pre-installed on Windows 11. If the app won't start on Windows 10, download it from [Microsoft](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

### Linux Prerequisites
Install these packages before running Portal Protocol:

**Ubuntu/Debian:**
```bash
sudo apt install libwebkit2gtk-4.0-dev libayatana-appindicator3-dev libssl-dev
```

**Fedora:**
```bash
sudo dnf install webkit2gtk4.0-devel libayatana-appindicator3-devel openssl-devel
```

**Arch Linux:**
```bash
sudo pacman -S webkit2gtk-4 libayatana-appindicator openssl
```

## Installation

1. Download the latest installer from the [Releases](https://github.com/Mestiak/Portal-Protocol/releases) page
2. Run the installer:
   - **Windows**: `.exe` or `.msi`
   - **macOS**: `.dmg`
   - **Linux**: `.AppImage` or `.deb`

## First Launch

When Portal Protocol starts for the first time:

1. **Set ArcDPS log folder** — Usually `Documents/GW2/addons/arcdps/arcdps.cbtlogs/`
2. **(Optional) Configure Discord webhooks** — Go to Settings → Discord → Add Webhook
3. **(Optional) Set dps.report token** — Go to Settings → Enter your dps.report API key (only needed for uploading)

## Configuration Location

| OS | Path |
|----|------|
| Windows | `%APPDATA%\com.usuario.gw2-log-uploader\` |
| macOS | `~/Library/Application Support/com.usuario.gw2-log-uploader/` |
| Linux | `~/.config/com.usuario.gw2-log-uploader/` |

Configuration is stored in `config.json` in these directories.
