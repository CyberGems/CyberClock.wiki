**English** · [Español](Clock-es)

# Clock

CyberClock provides both analog and digital time display with smooth animations, plus a customizable clock name.

---

## Analog Clock

### Dial Designs
- Choose from 10 analog dial designs: Segments, Minimal, Classic, HUD, Quantum, Chrono, Hex Matrix, Reactor Core, Circuit PCB, and Gem Crown.
- **Gem Crown** adds a faceted bezel lit with the selected accent tint, gemstone hour markers, and an animated sparkle sweep.

### Rendering
- Canvas-rendered for smooth animation
- Neon accent colors for hands and markers, following the active theme
- Smooth second hand movement (not tick-based)

### Clock Elements
| Element | Description |
|---|---|
| **Hour hand** | Short, thick hand |
| **Minute hand** | Long, medium hand |
| **Second hand** | Long, thin hand with neon glow |
| **Hour markers** | 12 major markers |
| **Minute markers** | 60 minor markers |
| **Center dot** | Decorative center cap |

### Hiding the Analog Clock
The analog clock can be hidden in full mode (**Settings → Full Mode**): the calendar dashboard then takes the full width of the Home view.

- The same toggles live in the titlebar **More menu** under *Expand digital clock / Hide analog clock / Hide calendar*, next to the side grips on the Home view edges.
- The analog clock and the calendar cannot be hidden at the same time: hiding one while the other is hidden brings it back.
- This affects the full-mode Home view only.

---

## Digital Display

### Features
- **Font:** Space Grotesk with fixed-width digit cells for stable alignment

### Time Formats
| Format | Example |
|---|---|
| **12-hour** | `11:45:30 PM` |
| **24-hour** | `23:45:30` |

---

## Expanded Clock

Click the titlebar clock or date in full mode to fill the whole screen with the digital clock:

- **Greeting** with the optional name set under **Settings → General → Welcome**
- **Seconds progress bar** sweeping once per minute; seconds are always shown here, independent of the **Show Seconds** toggle
- **Next alarm line** when an upcoming alarm is configured
- **Brand text** with the same letter glow sweep as the analog dial; click it to edit the name in **Settings → Full Mode**, just like the analog clock

Return to the panel with **Esc**, the corner back-arrow button, or a click on the background; clicking the clock itself keeps it open.

- A **Mini Mode button** sits next to it, so you can shrink to mini without leaving the clock, and the expanded clock is still open when you come back.
- The state is remembered across restarts: if you close CyberClock with the clock expanded, full mode opens back on it.
- It follows the active time format, theme accent, and language.

---

## Welcome Greeting

Full Mode can show a time-aware welcome message beside the CyberClock brand when it opens. Add an optional name under **Settings → General → Welcome** to personalize it, for example **Good morning, Carlos** or its Spanish equivalent.

---

## Brand Text

A custom wordmark replaces the default **CYBERGEMS** text next to the clock:
- Edit it in **Settings → Full Mode → Brand Text**
- An inline **reset icon** restores the default wordmark 
- Shown in full mode and in the mini mode skins that display it

---

## Display Settings

| Setting | Where | Description |
|---|---|---|
| **Time format** | Settings → Full Mode | 12H / 24H for the digital display |
| **Show seconds** | Settings → Full Mode | Toggle seconds on the digital display (the expanded clock always shows seconds) |
| **Brand text** | Settings → Full Mode | Custom wordmark with inline reset |
| **Hide analog clock** | Settings → Full Mode | Give the calendar the full width (full mode) |

> 💡 Esc or Enter closes the Settings overlay from anywhere.
