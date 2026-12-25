**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberClock, building from source, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 (64-bit) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 1 GHz or equivalent |
| **Memory** | 2 GB |
| **Disk space** | ~100 MB |
| **Runtime** | WebView2 Evergreen Runtime (installer bootstraps it) |
| **Privileges** | Standard user |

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
- Shows a language selector on every run (English, Spanish, German, French, Italian or Brazilian Portuguese)
- Shows its own checkbox label in all six installer languages

### Portable Package
- Download the portable ZIP from the [latest release](https://github.com/CyberGems/CyberClock/releases/latest)
- Extract it to any folder and run `CyberClock.exe`
- Settings and imported alarm sounds are stored in the `data/` folder beside the executable
- Portable copies create no shortcuts, but Start with Windows works: the Run entry points at the portable executable. Update them by downloading the next portable ZIP.

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberClock installer; this is expected until Windows builds enough reputation for the file.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## First run

On the first launch, CyberClock opens the three-step quick setup:

1. **Welcome**: choose the interface language and accent tint
2. **Clock & display**: choose the 24-hour or 12-hour (AM/PM) time format and whether CyberClock opens as the full window or the compact Mini desktop widget
3. **Ready**: quick tips for showing or hiding the clock (`Alt+Shift+C`), pinning widgets and using the tray menu

Use **Skip** or `Esc` to close the quick setup early. Your choices save as you make them, and the quick setup does not appear automatically again. To reopen it, use **Settings → General → Quick setup → Show quick setup**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | Latest LTS |
| **Rust** | 1.90+ |
| **Tauri CLI** | Installed by `npm install` |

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
- **Settings** → General → **Start with Windows**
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
| **Settings** | `%APPDATA%\com.cybergems.cyberclock\` |
| **WebView2 cache** | `%LOCALAPPDATA%\com.cybergems.cyberclock\EBWebView\` |
| **Sounds** | `assets/sounds/` (bundled) |
| **Portable build** | `data/` beside `CyberClock.exe` |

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
- Settings (in `%APPDATA%\com.cybergems.cyberclock`)

The uninstaller offers a **Delete the application data** checkbox on its confirmation page. Check it to remove settings, alarm sounds and backups along with the app; silent runs accept `/DELETEAPPDATA`. It removes `%APPDATA%\com.cybergems.cyberclock` and `%LOCALAPPDATA%\com.cybergems.cyberclock`.

> ⚠️ If you skipped the checkbox, delete `%APPDATA%\com.cybergems.cyberclock` manually after uninstalling.
