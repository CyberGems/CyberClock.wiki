# Alarms & Chimes

CyberClock includes hourly chimes, a schedule window, and up to 3 custom alarms with day-of-week repetition.

---

## Chimes

### Chime Intervals
Each interval is independent and has its own enabled flag, sound and volume:

| Interval | Fires at |
|---|---|
| **Full-hour** | :00 |
| **Half-hour** | :00, :30 |
| **Quarter-hour** | :00, :15, :30, :45 |

### Built-in Sounds
| Sound | Description |
|---|---|
| **Crystal Bell** | Traditional bell chime |
| **Soft Chime** | Gentle digital chime (default for full-hour) |
| **Neon Arp** | Electronic arpeggio |
| **Zen Gong** | Deep gong |
| **Aurora** | Soft ambient tone |
| **Music Box** | Short music-box melody |

A chime never fires twice for the same minute (deduplicated), and custom audio files are supported per interval.

### Schedule Window
Limit when chimes play (**Settings → Alarms**):

| Setting | Description |
|---|---|
| **Schedule enabled** | Restrict chimes to a time window |
| **Start / End time** | Chimes only play inside this window |

> 💡 Useful for silencing chimes at night. The window applies to chimes and alarms.

---

## Custom Alarms

Up to **3 custom alarms**:

| Property | Description |
|---|---|
| **Time** | Alarm time (HH:MM) |
| **Sound** | Built-in or custom audio file |
| **Repeat days** | Day-of-week selection (one-time alarms supported) |
| **Enabled** | Active/inactive |

### Custom Audio
Use your own sound file:
1. Go to **Settings → Alarms**
2. Select a custom alarm and pick **Custom sound**
3. Choose an audio file — it is copied into the app data folder so it survives reinstallations
