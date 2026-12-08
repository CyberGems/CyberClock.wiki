**English** · [Español](Mini-Mode-es)

# Mini Mode

CyberClock includes a compact Mini Mode, an always-on-top clock bar with 20 unique skins.

---

## Overview

Mini Mode provides:
- Compact clock bar that grows to fit the time and date faces
- Slim (1 Row) or Compact (2 Rows). Compact (2 Rows) is unavailable while Show Date is off
- Always-on-top visibility
- 20 unique visual skins
- Visual skin gallery picker with signature styling and dual 1-row / 2-row preview modes
- Native popover window displaying calendar notes and active alarms, with inline note creation, editing, and deletion
- Clock format (12H/24H), **Show Seconds** and **Enable Animations**. Seconds and animations are on by default. The LED marks the seconds and the skins do less work at idle
- Individual per-widget zoom controls (75%, 100%, 125%, 150%, 200%)
- Multi-monitor fullscreen auto-hide during games or immersive apps
- Transparency controls
- Optional Day Progress line on the bottom edge. Hover shows the percentage of the day that has passed
- Position lock and multi-monitor edge clamping

---

## Memory use

Mini Mode opens the calendar and alarm popover, context menu, system tray menu, and About window when needed. Their memory is released after dismissal. The hidden Full Mode window can also be released when idle. It loads in the background for scheduled Relax sessions or while the Relax widget needs it. Alarms and spoken time announcements continue in Mini Mode.

---

## Activating Mini Mode

### Methods
| Method | Description |
|---|---|
| **Tray icon** | Right-click → Mini Mode |
| **Mini clock menu** | Right-click the mini clock → Full Mode toggle |
| **Settings** | Enable Mini Mode on startup |

---

## Skins

### Available Skins
Mini Mode offers 20 unique skins:
| Skin | Style |
|---|---|
| **Deep Space** | Cosmic glass and deep starlight (Default) |
| **Holo Display** | Holographic cyan and violet display |
| **Digital Matrix** | Matrix-inspired digital treatment |
| **Glass Orb** | Light frosted-glass panel with orb accents |
| **Neon Circuit** | Dark panel with circuit details |
| **Zen Minimal** | Quiet, reduced visual treatment |
| **Sunset Pulse** | Warm dusk gradient |
| **Frost Crystal** | Cool crystalline glass treatment |
| **Neo Tokyo** | Neon city-inspired contrast |
| **Obsidian** | Deep monochrome finish |
| **Synthwave** | Retro-futuristic synthwave styling |
| **Quantum** | High-tech luminous treatment |
| **Cyber Deck** | High-contrast industrial amber telemetry |
| **Apex Aero** | Modern aerodynamic cyan and graphite |
| **Abyssal Bio** | Deep teal bioluminescent cyber interface |
| **Titanium Mech** | Compact neon utility bar |
| **Deep Nebula** | Violet and magenta galactic aura |
| **Emerald Terminal** | Retro phosphorus green CRT terminal |
| **Cyber Ruby** | Intense crimson laser cyber interface |
| **Copper Dial** | Copper-toned dial treatment |

---

## Floating Desktop Widgets Suite

Mini Mode also provides access to standalone desktop widgets from its context menu:

- **New Timer**, **New Stopwatch**, **New Calendar**, and **New Analog Clock**: each opens its own desktop window.
- **New Alarm**: opens the alarm designer in Full Mode. The same item is on every widget menu.
- **Open Relax widget** opens the shared session controls.
- **Floating Controls**: Quick ⋮ More button with on-screen ticker tips and contextual action panels. The ticker can be turned off in Settings → General → Behavior.
- **Independent Position Locking**: Lock or unlock positions individually for any open widget without locking others.
- **Persistence Across Restarts**: Open floating widgets are remembered and accurately restored to their exact screen positions across reboots.
- **Cross-Widget Launching**: Any active widget's right-click context menu lets you launch other widgets on demand.

---

## Transparency Controls

### Background Opacity
| Setting | Range | Description |
|---|---|---|
| **Background** | 0–100% | Background panel opacity |

### Content Opacity
| Setting | Range | Description |
|---|---|---|
| **Content** | 0–100% | Clock text opacity |

---

## Position Lock & Clamping

### Independent Locking
- Contextual position lock per widget: toggle it for the Mini Clock, Timers, Stopwatches, Analog Clock, or Calendar independently
- Unlock anytime from the widget's context menu to reposition
- Remembers position and locked state across sessions

### Auto-Fade (Inactivity Dimming)
- Optional idle dimming that starts 5 or 10 seconds after the last interaction
- Preset fading targets: **70%**, **50%** and **30%** opacity after 5 or 10 seconds, or **20%** after 5 seconds
- Restores full 100% brightness instantly when hovering over the widget

### Multi-Monitor & Clamping
- Real-time screen boundary clamping prevents windows from being dragged off-screen
- Accurate physical-to-logical coordinate restoration across multi-display DPI scales
- Position persistence per monitor

---

## Context Menu

### Mini Mode Menu
Right-click the mini clock. The menu opens with **Mini Mode · CyberClock**:
| Action | Description |
|---|---|
| **Full Mode** | Return to the full window |
| **New Timer** | Open a floating timer |
| **New Stopwatch** | Open a floating stopwatch |
| **New Calendar** | Open a floating calendar |
| **New Analog Clock** | Open a floating analog clock |
| **Open Relax widget** | Opens the widget when it is closed |
| **New Alarm** | Open the alarm designer in Full Mode |
| **Settings** | Open settings |
| **About...** | Open the About window |
| **Exit** | Close CyberClock |

Layout, the skin gallery, zoom, Show Date, and Day Progress live on the Customize tab. Switches there leave the menu open. Compact (2 Rows) is locked while Show Date is off. With Show Date off, the bar shortens and the date returns on hover.
