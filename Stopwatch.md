**English** · [Español](Stopwatch-es)

# Stopwatch

CyberClock includes a precision stopwatch with lap tracking, statistics, and clipboard export.

---

## Display

### Features
| Feature | Description |
|---|---|
| **Large display** | Easy-to-read count-up |
| **Milliseconds** | Precision timing |
| **Resting digits** | All-zero digits rest dimmed until the count starts |

### Display Format
```
HH:MM:SS.mmm
```

---

## Floating Stopwatch

Choose **New Stopwatch** from the system tray menu or the Mini Mode context menu to open an independent stopwatch window. It runs its own clock, so it can remain visible while the main CyberClock window is minimized or another app has focus.

The floating stopwatch inherits the active Mini Mode skin, accent tint, language, and zoom. It provides start, pause, reset, minimize, and close controls.

---

## Controls

| Control | Action |
|---|---|
| **Start** | Begin the stopwatch |
| **Pause** | Pause (same button resumes) |
| **Lap** | Record a lap |
| **Reset** | Reset to zero |
| **Clear** | Clear the lap table |
| **Copy** | Copy the lap table to the clipboard |

---

## Lap Tracking

### Lap Table
Each recorded lap shows:

| Column | Description |
|---|---|
| **Lap #** | Lap number |
| **Lap time** | Duration of this lap |
| **Total** | Elapsed time at lap record |

### Statistics
| Statistic | Description |
|---|---|
| **Best lap** | Fastest lap (highlighted) |
| **Worst lap** | Slowest lap (highlighted) |
| **Average** | Mean lap time |
| **Delta vs average** | Per-lap difference from the average |

### Export
Click **Copy** to copy the lap table as text and paste it into any other app.
