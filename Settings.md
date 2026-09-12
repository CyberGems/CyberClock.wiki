# Settings

CyberClock provides extensive configuration options, organized into six tabs: **Appearance, Alarms, General, Display, Mini Mode and About**.

---

## Appearance

| Setting | Description |
|---|---|
| **Theme** | Arctic Ice, Cyber Blue, Forest Mist, Twilight Haze, Warm Ember |
| **Time format** | 12H / 24H |
| **Show seconds** | Toggle seconds display |
| **Clock name** | Custom wordmark (with inline reset icon) |
| **Clock display** | Hide the analog clock in full mode |

---

## General

| Setting | Description |
|---|---|
| **Language** | English / Spanish (auto-detect by default) |
| **Start with Windows** | Register/unregister the HKCU Run startup entry |
| **Start in Mini Mode** | Launch compact instead of the full window |
| **Launch compact / behavior** | Window behavior on launch |
| **Relax volume** | Default relaxation volume |

> 💡 The Start-with-Windows toggle reconciles with the real registry entry at every boot: if the installer, msconfig or any system tool changed the actual startup state, the toggle updates to match it.

---

## Alarms

| Setting | Description |
|---|---|
| **Full / Half / Quarter-hour chimes** | Independent enable, sound, custom audio and volume per interval |
| **Schedule window** | Restrict chimes to a start/end time window |
| **Custom alarms 1-3** | Time, sound, day-of-week repeat, enable |
| **Relax scheduler** | Schedule automatic relax playback (time, repeat, track, duration) |

---

## Display

| Setting | Description |
|---|---|
| **Multi-monitor** | Choose which display CyberClock appears on |
| **Always on top** | Keep windows above others |
| **Scanlines** | CRT retro overlay (mini mode) |
| **Click-through** | Mouse events pass through the mini clock |
| **Disable animations** | Zero all mini-mode motion |

---

## Mini Mode

| Setting | Description |
|---|---|
| **Design Mode** | Pick any of the 12 skins |
| **Zoom** | 0.5× / 1× / 2× / 4× |
| **Background opacity** | Clock bar transparency |
| **Content opacity** | Text transparency |
| **Lock position** | Prevent accidental dragging |
| **Position behavior** | Position persistence |

---

## About

| Action | Description |
|---|---|
| **Check for updates** | Manual update check (also automatic on launch) |
| **Auto-update** | Toggle automatic update checks |
| **Links** | Website, FAQ, changelog, donate |

The About window is a dedicated, accessible window (redesigned to the suite standard) with version info, update controls and maintenance actions.

---

## Configuration File

Settings are stored as JSON with atomic writes (temp file + rename) and a `.bak` copy of the last known good state, so a crash mid-write can never destroy user data.

### Location
```
%APPDATA%\com.cybergems.cyberclock\cyberclock-settings.json
```
(That is `C:\Users\<user>\AppData\Roaming\com.cybergems.cyberclock\`.)

---

## Multi-Window Architecture

CyberClock uses 5 independent Tauri windows:

| Window | Purpose | Size |
|---|---|---|
| **main** | Clock, calendar, timer, stopwatch, relax | 1024×768 |
| **mini** | Compact clock bar | per skin (e.g. 260×48) |
| **menu** | Mini mode context menu | 270×560 |
| **tray_menu** | System tray popup | 290×510 |
| **about** | About window | 740×590 |
