# Timer

CyberClock includes a countdown timer with a large display, presets, and progress visualization.

---

## Countdown Display

### Features
| Feature | Description |
|---|---|
| **Large display** | Easy-to-read countdown |
| **Milliseconds** | Precision timing |
| **Progress bar** | Visual time remaining |
| **Warning state** | Display turns amber as time runs low |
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
