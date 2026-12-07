**English** · [Español](Timer-es)

# Timer

CyberClock includes a full-mode countdown timer with a large display, presets, and progress visualization. You can also open an independent floating timer from the tray or Mini Mode menu.

---

## Countdown Display

### Features
| Feature | Description |
|---|---|
| **Large display** | Easy-to-read countdown |
| **Milliseconds** | Precision timing |
| **Progress bar** | Visual time remaining |
| **Warning state** | Display turns red for the last 10 seconds |
| **Resting digits** | Untouched all-zero digits rest dimmed (no glow) until a time is armed or the count starts — they read as placeholder, not information |

### Display Format
```
HH:MM:SS.mmm
```

---

## Timer Presets

One-tap preset buttons:

| Preset | Duration |
|---|---|
| **1m** | 1 minute |
| **5m** | 5 minutes |
| **10m** | 10 minutes |
| **15m** | 15 minutes |
| **25m** | Pomodoro |
| **30m** | 30 minutes |
| **45m** | 45 minutes |
| **1h** | 1 hour |
| **2h** | 2 hours |

### Custom Timer
Set any duration manually with the hours/minutes/seconds inputs below the presets.

---

## Floating Timer

The floating timer is a compact, independent window for keeping a countdown visible while working in another app.

### Opening It

Choose **New Timer** from the system tray menu or the Mini Mode context menu. The window inherits the active Mini Mode skin, accent tint, language, and zoom.

### Quick-Add Presets

Selecting a preset adds that amount to the current armed total. It does not start the countdown automatically.

| Preset | Added time |
|---|---|
| **30s** | 30 seconds |
| **1m** | 1 minute |
| **5m** | 5 minutes |
| **10m** | 10 minutes |
| **15m** | 15 minutes |

The floating timer has its own start, pause, reset, minimize, and close controls. Its progress bar and completion alert stay local to that window.

---

## Timer Controls

| Control | Action |
|---|---|
| **Start** | Begin countdown |
| **Pause** | Pause countdown (same button resumes) |
| **Reset** | Reset to the armed duration |

---

## Completion

When the timer reaches zero:
- The **Time's up** overlay appears
- An audible alert plays
- **Dismiss** closes the overlay
