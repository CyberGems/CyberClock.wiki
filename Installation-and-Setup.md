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
2. Run `CyberClock_<version>_x64-setup.exe`
3. Follow the setup wizard
4. Launch CyberClock

### What the Installer Does
- Installs the application (the executable is `CyberClock.exe`)
- Creates Start Menu shortcuts
- Creates Desktop shortcut (optional)
- Offers a **Start with Windows** option (pre-checked) — it writes the same registry entry the app's own Settings toggle uses, so both manage a single startup entry
- The uninstaller always removes the startup entry, leaving nothing behind

Silent and passive installs skip the startup option page and register startup by default (the app default).

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberClock installer — this is expected until Windows builds enough reputation for the file.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

---

## Building from Source

### Prerequisites
| Tool | Version |
|---|---|
| **Node.js** | Latest LTS |
| **Rust** | 1.77.2+ |
| **Tauri CLI** | Latest (via `npm install`) |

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

The built executable is `CyberClock.exe` and the NSIS installer lands in:
```
src-tauri/target/release/bundle/nsis/
```

---

## Auto-Start

CyberClock can launch automatically when you sign in:

### Enable/Disable
- **Settings** → General → **Start with Windows**
- Or: the installer's startup option
- Or: Windows Settings → Apps → Startup → Toggle CyberClock

All three manage the **same** registry entry (`HKCU\...\Run\CyberClock`), and the app reconciles the saved preference with the real registry state at every boot, so the toggle always reflects reality.

### Start in Mini Mode
- **Settings** → General → **Start in Mini Mode**
- Launches straight into the compact clock bar

---

## Auto-Update

### How It Works
1. CyberClock checks GitHub Releases on startup (can be disabled)
2. When an update is available, a notification appears
3. Download with progress indicator
4. The installer launches when complete (passive mode)

### Manual Update
1. Open the About window (tray menu → **About**) → **Check for Update**
2. Or: download the latest installer from releases

---

## System Tray

Left-click the tray icon for the popup menu:

| Action | Description |
|---|---|
| **Show/Hide clock** | Toggle the clock windows |
| **Switch to Full/Mini Mode** | Change window mode |
| **Timer / Stopwatch / Relax** | Jump to a module |
| **Pause relax** | Pause/resume a playing relax session (contextual) |
| **Settings...** | Open the settings overlay |
| **Zoom** | Scale the mini clock |
| **Click-through** | Toggle mouse pass-through on the mini clock |
| **Sound** | Master audio mute toggle with live feedback |
| **Help** (expandable) | Pin icon to taskbar, FAQ, Changelog, Website, Donate, About, Check for Update |
| **Exit** | Close CyberClock |

The menu anchors flush to the tray icon, supports vertical (left-edge) taskbars and stays fully inside the work area on every screen — like native menus.

---

## Data Location

| Data | Location |
|---|---|
| **Settings** | `%APPDATA%\com.cybergems.cyberclock\cyberclock-settings.json` |
| **Custom alarm sounds** | `%APPDATA%\com.cybergems.cyberclock\alarm-sounds\` |
| **Bundled sounds** | Inside the app install directory |

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberClock → Click **Uninstall**

### What Gets Removed
- Program files
- Start Menu shortcuts
- The auto-start registry entry (always)

### What Is Kept
- Settings (in `%APPDATA%\com.cybergems.cyberclock`)

> ⚠️ To remove all data, manually delete `%APPDATA%\com.cybergems.cyberclock` after uninstalling.
