# Settings

CyberClock provides extensive configuration options organized into tabs.

---

## Settings Tabs

### General
| Setting | Description |
|---|---|
| **Language** | English / Spanish |
| **Time format** | 12H / 24H |
| **Show seconds** | Toggle seconds display |
| **Auto-start with Windows** | Launch at sign-in |
| **Start minimized** | Start in system tray |

---

### Display
| Setting | Description |
|---|---|
| **Theme** | Arctic Ice, Cyber Blue, Neon Green, Plasma Purple, Solar Orange |
| **CRT scanlines** | Retro overlay effect |
| **Background opacity** | Window transparency |
| **Content opacity** | UI element transparency |

---

### Alarms
| Setting | Description |
|---|---|
| **Chime interval** | Quarter, half, or full hour |
| **Chime sound** | Bell, Chime, Gong, Cuckoo, Digital, Melody |
| **Custom chime** | Custom audio file |
| **Schedule start** | Hour to begin chimes |
| **Schedule end** | Hour to end chimes |
| **Alarm 1-3** | Custom alarm configuration |

---

### Mini Mode
| Setting | Description |
|---|---|
| **Skin** | 12 unique skins |
| **Background opacity** | Panel transparency |
| **Content opacity** | Text transparency |
| **Lock position** | Prevent accidental moves |
| **CRT scanlines** | Retro overlay |

---

### Relaxation
| Setting | Description |
|---|---|
| **Default soundscape** | Default ambient sound |
| **Breathing pattern** | Box 4-4-4-4 or 4-7-8 |
| **Session duration** | Default session length |
| **Auto-stop** | Stop after duration |

---

## Configuration File

### Location
Settings stored in Tauri app data:
```
%APPDATA%\CyberClock\
```

### Multi-Window Architecture
CyberClock uses 4 independent Tauri windows:
| Window | Purpose | Size |
|---|---|---|
| **main** | Clock, calendar, timer, stopwatch | 1024×768 |
| **mini** | Compact clock bar | 260×48 |
| **menu** | Mini mode context menu | 270×500 |
| **tray_menu** | System tray popup | 290×380 |
