**English** · [Español](Settings-es)

# Settings

CyberClock's settings live in a modal organized into seven tabs: **General**, **Time**, **Voice**, **Alarms**, **Full Mode**, **Mini Mode** and **Backup & Data**. Changes save automatically.

---

## General

| Setting | Description |
|---|---|
| **Language** | English, Spanish or system default |
| **Accent Tint** | 10 presets (Ice, Cyan, Azure, Mint, Sage, Gold, Amber, Coral, Rose, Violet) applied live across every window |
| **Your name** | Optional name used in the time-aware welcome greeting beside the CyberClock brand in Full Mode |
| **On window close** | What happens when closing: Minimize to tray, Switch to Mini Mode, Exit, or Ask every time |
| **Start with Windows** | Launch at sign-in (kept in sync with the real registry entry) |
| **Start in Mini Mode** | Launch straight into the compact clock |
| **Show / Hide Clock** | Global hotkey that toggles the clock (default Alt+Shift+C); click the field to record your own, clear it to disable |
| **Mute all sounds** | Silence alarms, chimes and relax audio |

---

## Time

### Clock Synchronization
| Setting | Description |
|---|---|
| **Date and Time** | Opens the classic Windows date and time dialog |
| **Clock accuracy** | Compares the system clock against NTP time servers and warns if it drifts by more than a minute; includes a "Check now" button |

### Hourly Chimes
| Setting | Description |
|---|---|
| **Chimes Volume** | Dedicated volume slider for hourly chimes with live test preview |
| **Play sound from … to … only** | Restrict chimes to a time window with start and end times (toggle to enable) |
| **Top of the hour / Half hour / Quarter hour** | Individual enable switches, built-in or custom sounds, Test and Custom… file buttons for :00, :30, and :15 |

---

## Voice

### Hourly announcements
| Setting | Description |
|---|---|
| **Enable Voice Announcement** | Speaks the time at :00, :30, or :15 using Windows speech synthesis voices |
| **Interval** | Every hour (:00), every 30 minutes, or every 15 minutes |
| **Soft chime before speaking** | Plays a gentle chime right before each announcement |
| **Silence during this schedule** | Suspend voice announcements inside a custom time window |

### Alarm voices
| Setting | Description |
|---|---|
| **Read alarms aloud** | Speaks the alarm name and message when it rings (off by default). Each alarm can override it from its editor; **Settings → Alarms** keeps a mirror of this switch |

### Voice
| Setting | Description |
|---|---|
| **Voice**, **Announcement Style**, **Voice Volume** and **Test** | Pick installed voices, announcement style (Natural, Military / 24h, Concise), volume and a live test; shared by hourly announcements and alarms |
| **Add voices…** | Direct shortcut to Windows Speech Settings to download Spanish, English, or other language voice packs |

---

## Alarms

| Setting | Description |
|---|---|
| **Alarm Volume** | Main volume slider for scheduled alarms |
| **Read alarms aloud** | Mirror of the same switch as **Voice → Alarm voices**, surfaced here for quick access |
| **Alarms view** | Create and edit alarms in the Alarms view. This settings page only keeps a shortcut there |

---

## Full Mode

| Setting | Description |
|---|---|
| **Text Size** | Scales interface text in Full Mode, Settings included (Small, Normal, Large); clock digits stay fixed |
| **Digital Clock Format** | Time format (12H/24H) and seconds for the full window's digital display; the expanded clock always shows seconds |
| **Dial Style** | Choose among 10 analog clock designs, including the multicolor Gem Crown dial |
| **Brand Text** | Brand wordmark on the analog face |
| **Hide Analog Clock** | Full mode shows the calendar dashboard only |
| **Hide Calendar** | Full mode shows the clock only; both cannot be hidden at once |
| **Automatic Monitor** | Full mode opens on the monitor where the mouse is (CyberLauncher style) |
| **Display Cards** | With automatic mode off, click any display card to move the full clock there; the active one is highlighted |

Full mode fills the selected display's work area and stays locked there: taskbars docked on any edge are respected, and dragging or double-click maximize/restore are disabled (only minimize is allowed).

---

## Mini Mode

| Setting | Description |
|---|---|
| **Clock Format** | Time format (12H/24H) and seconds for the mini bar, independent of the full window's digital clock |
| **Design Mode** | 20 unique skins |
| **Layout** | Slim (1 Row) or Compact (2 Rows). The bar grows to fit the time and date |
| **Floating Tools** | New Timer, New Stopwatch, New Calendar, New Analog Clock, and the Relax widget inherit the selected skin, tint, language, and zoom |
| **Zoom** | 0.5x to 4x |
| **Transparency** | Background and content opacity |
| **Always on Top** | Float above other windows |
| **Lock Position** | Prevent dragging |
| **Show Date** | On by default. Off hides the date and shortens the bar; both return on hover. Compact (2 Rows) is unavailable while this is off |
| **Day Progress** | Optional line on the bottom edge of the mini bar. Hover shows the percentage of the day that has passed |
| **Click-through** | Mouse events pass through the mini clock and floating widgets |
| **Disable Animations** | Stop all mini-mode motion |

---

## Backup & Data

| Setting | Description |
|---|---|
| **Backups** | Export or restore all alarms, notes, timers and preferences in standard JSON format |
| **Export backup** | Create a downloadable JSON file with all current configuration and notes |
| **Import backup** | Restore settings and notes from a previous JSON backup file (replaces your current settings) |
| **Automatic Backups** | A rotating snapshot of your settings is taken on every launch (3 by default), and a safety snapshot before every import or restore |
| **Keep** | How many automatic backups to keep: 3, 5 or 10 (oldest are pruned) |
| **Destination folder** | Automatic backups live in the app data folder by default; pick any folder and reset back anytime |
| **Back up now** | Create an automatic backup on demand |
| **Restore** | Replace the current settings with a listed automatic backup; a safety snapshot is taken first, so a restore can be undone |
| **Local Storage** | CyberClock stores all settings and custom sounds locally on your computer with no cloud syncing |
| **Application data folder** | Open folder shortcut to local settings files, backups, and custom sound assets |
| **Factory Reset** | Restore all application settings, theme and preferences to default factory values |
