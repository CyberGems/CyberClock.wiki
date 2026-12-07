**English** · [Español](System-Tray-es)

# System Tray

CyberClock keeps working from the notification area. The tray icon opens a custom popup menu built with the suite's own styling, in the app theme and language, and it is the fastest way to show the clock, switch modes, or open a floating timer.

---

## Tray Icon

- **Left click** brings the clock forward. It never hides it, so clicking again does not send the app back to the tray.
- **Right click** opens the tray menu.
- An unlocked Mini Mode clock that lives on another monitor moves next to the icon when you bring it forward.

The menu header shows the CyberClock logo, the app name and the installed version. Clicking the header opens **About CyberClock**. When an update is pending, click the small LED beside the version to open the floating notice in **Full Mode**.

---

## Status and Mode

| Item | Action |
|---|---|
| **Status row** | Shows the live state: `Visible · Full Mode`, `Visible · Mini Mode`, `Minimized · …` or `Hidden`. |
| **Full Mode** | Switches the clock to the full window. The current mode is marked with a check. |
| **Mini Mode** | Switches to the Mini Mode clock. The current mode is marked with a check. |
| **Show / Hide / Restore** | Shows the window, hides it to the tray, or restores it when minimized. The configured show/hide hotkey is shown next to it. |

The two mode rows stay visible at all times; only the mark moves.

---

## New…

| Item | Action |
|---|---|
| **New Timer** | Opens an independent floating timer window. |
| **New Stopwatch** | Opens an independent floating stopwatch window. |
| **New Calendar** | Opens a floating calendar. |
| **New Analog Clock** | Opens a floating analog clock. |
| **Open Relax widget** | Opens the Relax widget. The row reads **Relax widget open** and is disabled while the widget is already on screen. |
| **New Alarm** | Opens the alarm editor. |

Every floating window keeps its own state, so a timer can stay visible while the main window is hidden.

---

## Quick Toggles

- **Relax play/pause**: the row appears only while a Relax track is loaded. It shows **Play relax**, **Pause relax** or **Resume relax** with the track name, and mirrors the live playback state.
- **Click-through**: opens a submenu with one toggle per open window (clock, timer, stopwatch, calendar, analog clock, Relax widget) plus **Enable all** and **Disable all**. Rows for window kinds with no open instance are disabled.
- **Sound on / Sound off**: mutes or restores app sounds without opening Settings.

---

## Settings and Help

| Item | Action |
|---|---|
| **Settings...** | Opens CyberClock settings. |
| **Help** | Opens the help submenu described below. |
| **More from CyberGems** | Lists the other apps of the suite and links to their pages. Hidden when suite recommendations are turned off in Settings. |
| **Exit** | Closes CyberClock, floating windows included. |

### Help submenu

| Item | Action |
|---|---|
| **Center widgets on screen** | Moves the open clock and widgets to the active screen. |
| **Pin icon to taskbar...** | Opens the tray pin tip with a shortcut to the Windows taskbar-icon settings. |
| **Date and time properties...** | Opens the Windows date and time settings. |
| **Online Documentation** | Opens the CyberClock wiki. |
| **FAQ** | Opens the CyberClock wiki FAQ page. |
| **Changelog** | Opens the release list. |
| **Website** | Opens cybergems.org. |
| **Donate** | Opens the donation section of the repository. |
| **About...** | Opens About CyberClock. |
| **Check for Update...** | Looks for a new release on demand. |

---

## Keeping the Icon Visible

Windows hides new tray icons behind the overflow (`^`). CyberClock shows the **Keep CyberClock visible in the tray** tip as a flyout of the same menu, with **Got it** and **Open Windows Settings**; the same action is always available from **Help → Pin icon to taskbar...**.

---

## Related Settings

- **On window close**: minimize to tray, switch to Mini Mode, exit, or ask every time. See [Settings](Settings).
- **Start with Windows**: launches CyberClock at sign-in.
- The show/hide hotkey works system-wide, even while the clock is hidden to the tray. See [Keyboard Shortcuts](Keyboard-Shortcuts).
