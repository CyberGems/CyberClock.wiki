**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberClock, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Runtime** | None (Tauri bundles all dependencies) |
| **Disk space** | ~100 MB |
| **RAM** | 2 GB |

---

## Installation Methods

### Installer (Recommended)
1. Download the latest installer from [Releases](https://github.com/CyberGems/CyberClock/releases/latest)
2. Run the `.exe` installer
3. Follow the setup wizard
4. Launch CyberClock

### What the Installer Does
- Installs the application
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Offers to start with Windows (last screen of the wizard, next to the Desktop shortcut and Run options)
- Follows the system language (English, Spanish, German, French, Italian or Brazilian Portuguese)
- Shows its own checkbox label in all six installer languages; German, French, Italian and Brazilian Portuguese have no native reviewer yet, so their wording is unverified

### Portable Package
- Download the portable ZIP from the [latest release](https://github.com/CyberGems/CyberClock/releases/latest)
- Extract it to any folder and run `CyberClock.exe`
- Settings and imported alarm sounds are stored in the `data/` folder beside the executable
- Portable copies do not create shortcuts or auto-start entries; update them by downloading the next portable ZIP

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberClock installer; this is expected until Windows builds enough reputation for the file.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | Latest LTS |
| **Rust** | 1.77+ |
| **Tauri CLI** | Latest |

### Setup

```powershell
# Clone the repository
git clone https://github.com/CyberGems/CyberClock.git
cd CyberClock

# Install dependencies
npm install

# Run in development mode
npm run dev
```

### Build for Production

```powershell
# Build Tauri app with installer
npm run build
```

The built installer will be in:
```
src-tauri/target/release/bundle/nsis/
```

---

## Auto-Start

CyberClock can launch automatically when you sign in:

### Enable/Disable
- **Settings** → General → **Auto-start with Windows**
- Or: Windows Settings → Apps → Startup → Toggle CyberClock

### Start in Mini Mode
- **Settings** → General → **Start in Mini Mode**
- App starts straight into the compact clock instead of the full window

---

## Update Notifications

### How It Works

When **Update notifications** is enabled, CyberClock checks GitHub Releases at startup. In **Mini Mode**, select **Open update notice** in the reminder to open the notice in **Full Mode**. The notice previews the release notes in all three steps.

1. In the available update notice, choose **View on GitHub**, **Skip version**, **Later**, or **Update now**. The portable edition offers **Download portable ZIP**.
2. Watch the progress, choose **Download in background**, or select **Cancel download**.
3. When the download is ready, choose **Later** or **Restart to update**.

### Manual Update

1. Open **About CyberClock** and choose **Check Now**, or select **Check for Update...** in the tray menu. About shows the result and opens the notice when an update is available.
2. You can also download an installer from [GitHub Releases](https://github.com/CyberGems/CyberClock/releases/latest).

---

## System Tray

See [System Tray](System-Tray) for the tray icon behaviour, the full menu and each of its submenus.

---

## Data Location

### Default Locations
| Data | Location |
|---|---|
| **Settings** | `%APPDATA%\CyberClock\` |
| **Sounds** | `assets/sounds/` (bundled) |

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberClock → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- Auto-start entry
- The remembered install folder (kept in the registry to restore on reinstall)

### What Is Kept
- Settings (in `%APPDATA%\CyberClock`)

> ⚠️ To remove all data, manually delete `%APPDATA%\CyberClock` after uninstalling.
