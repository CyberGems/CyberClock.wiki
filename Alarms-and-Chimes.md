**English** · [Español](Alarms-and-Chimes-es)

# Alarms & Chimes

CyberClock includes hourly chimes and an Alarm tab for as many alarms as you need: once, hourly, daily, weekdays, monthly, or yearly.

---

## Chimes

### Chime Intervals
Each interval is independent and has its own enabled flag, sound selector, and instant test button. Overall chime loudness is controlled by a dedicated Chimes Volume slider on the **Alarm** tab (Hourly Chimes), preserving your alarm volume:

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
Limit when chimes play (Alarm tab, Hourly Chimes):

| Setting | Description |
|---|---|
| **Play sound from … to … only** | Chimes only play inside this window; enable the row with its toggle |

> 💡 Useful for silencing chimes at night.

---

## Alarms

The **Alarm** tab (full mode) is the list. Each alarm can be:

| Property | Description |
|---|---|
| **Schedule** | Once, hourly, daily, weekdays, monthly, or yearly |
| **Time / date** | Clock time, plus a date when the schedule needs one |
| **Message** | Text shown when it rings |
| **Sound** | Built-in sound or your own audio file |
| **Repeat** | A set number of times, or until you dismiss the notice |
| **Pause** | Seconds between repeats |
| **Volume** | Its own level, or the general alarm volume |
| **Delete after** | Remove the alarm after it rings |

A one-time alarm turns itself off after it rings.

### Custom Audio
Use your own sound file:
1. Open the **Alarm** tab
2. Select the alarm and pick **Custom…**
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
