**English** · [Español](Alarms-and-Chimes-es)

# Alarms & Chimes

CyberClock includes hourly chimes, a schedule window, and up to 3 custom alarms with day-of-week repetition.

---

## Chimes

### Chime Intervals
Each interval is independent and has its own enabled flag, sound selector, and instant test button. Overall chime loudness is controlled by a dedicated Chimes Volume slider (**Settings → Time**), preserving your alarm volume:

| Interval | Fires at |
|---|---|
| **Top of the hour** | :00 |
| **Half hour** | :00, :30 |
| **Quarter hour** | :00, :15, :30, :45 |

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
Limit when chimes play (**Settings → Time**):

| Setting | Description |
|---|---|
| **Play sound from … to … only** | Chimes only play inside this window; enable the row with its toggle |

> 💡 Useful for silencing chimes at night.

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
2. Select a custom alarm and pick **Custom…**
3. Choose an audio file — it is copied into the app data folder so it survives reinstallations

---

## Voice Time Announcer (Talking Clock)

CyberClock can verbally announce the current time through your speakers or headphones using Windows speech synthesis voices (**Settings → Time → Voice Time Announcer**).

### Features & Options
| Setting | Description |
|---|---|
| **Enable Voice Announcement** | Turns on speech time announcements (intelligently deconflicts with standard hourly chimes) |
| **Interval** | Every hour (:00), Every 30 minutes (:00, :30), or Every 15 minutes (:00, :15, :30, :45) |
| **Voice** | Choose System Default, Female Voice, Male Voice, or pick any specific installed Windows voice |
| **Add voices…** | Direct shortcut to Windows Speech Settings to download Spanish, English, or other language voice packs |
| **Refresh List** | Re-scans and updates the voices dropdown immediately without restarting the app |
| **Announcement Style** | **Natural** (*"It's 10:15"* / *"Son las 10:15"*), **Military / 24h** (*"Current time: 23 15 hours"* / *"Hora actual: 23 15 horas"*), or **Concise** (*"10:15"*) |
| **Soft chime before speaking** | Plays a gentle chime right before speaking for a pleasant station or sci-fi broadcast cue |
| **Silence during this schedule** | Set a custom silence window where voice announcements are suspended (e.g. 22:00 to 07:00) |
| **Voice Volume** and **Test** | Adjust voice volume independently and test the configured announcer in real time |
