**English** · [Español](Alarms-and-Chimes-es)

# Alarms & Chimes

CyberClock includes hourly chimes and an Alarms view for as many alarms as you need: once, every day, weekdays, weekends, or selected days.

---

## Chimes

### Chime Intervals
One interval is active at a time. Choosing Top of the hour, Half hour or Quarter hour switches the others off, and each interval keeps its own sound selector, instant test button and custom file. Overall chime loudness is controlled by a dedicated Chimes Volume slider in **Settings → Time → Hourly Chimes**, preserving your alarm volume:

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
Limit when chimes play (**Settings → Time → Hourly Chimes**):

| Setting | Description |
|---|---|
| **Limit chimes to this schedule** | Chimes only play inside this window; enable the row with its toggle |

> 💡 Useful for silencing chimes at night.

---

## Alarms

The **Alarms** view (full mode) is the list. Open an alarm to edit its name in the large title. Each alarm can have:

| Property | Description |
|---|---|
| **Icon** | 24-icon catalog picker to visually tag the alarm on cards, notices, and the mini popover tip |
| **Schedule** | Once, every day, weekdays, weekends, or selected days |
| **Time / date** | Clock time, with the date beside it when the alarm runs once |
| **Message** | Text shown when it rings |
| **Sound** | No sound, one of fourteen synthesized alarms, or your own MP3, WAV, OGG, M4A, FLAC or AAC file |
| **Repeat** | A single row with cyber LED radio indicators (once, count, or continuous) |
| **Pause** | Themed pause presets dropdown (0s, 1s, 2s…30s) between repeats |
| **Snooze** | 3 min to 12 h: 3, 5, 10, 15, 20, 30 and 45 min, then 1, 2, 3, 4, 6, 8 and 12 h. Pick the delay in the dropdown next to the button |
| **Delete after the alarm** | Removes the alarm when you dismiss the notice. Snooze keeps it |

A one-time alarm turns itself off after it rings. While it is ringing, full mode is taken over by the notice, and Mini Mode shows its own. Snooze keeps the alarm enabled and the next-alarm card counts down to that time. Dismissing on either window closes the notice on both.

**Duplicate** is in the alarm card menu, and in the designer only while you are editing an existing alarm. The copy is saved and highlighted in the list.

**Templates** save a setup without scheduling it. **Save as template** confirms in the designer. The same name replaces the previous template. **TEMPLATES** appears on the Alarms view only when you have at least one. Choose one to start a new alarm, or remove it with the ×.

### Your own sound
1. Open the alarm in the **Alarms** view
2. Choose **Use your own sound** and pick an MP3, WAV, OGG, M4A, FLAC or AAC file
3. The file is copied into the app data folder and plays instead of the tone list. **Test** plays that file only

---

## Voice Time Announcer (Talking Clock)

CyberClock speaks the current time once through your speakers or headphones, using Windows speech (**Settings → Time → Hourly announcements**).

### Features & Options
| Setting | Description |
|---|---|
| **Enable Voice Announcement** | Turns on spoken announcements and switches off hourly chimes |
| **Interval** | Every hour (:00), Every 30 minutes (:00, :30), or Every 15 minutes (:00, :15, :30, :45) |
| **Voice** | Choose System Default, Female Voice, Male Voice, or pick any specific installed Windows voice |
| **Add voices…** | Direct shortcut to Windows Speech Settings to download Spanish, English, or other language voice packs |
| **Refresh voices** | Re-scans installed Windows voices without restarting the app |
| **Announcement Style** | **Natural** (*"It's 10:15"* / *"Son las 10:15"*), **Military / 24h** (*"Current time: 23 15 hours"* / *"Hora actual: 23 15 horas"*), or **Concise** (*"10:15"*) |
| **Soft chime before speaking** | Plays a short cue at 70% of the voice volume, then gives it a brief pause before speech |
| **Silence during this schedule** | Set a custom silence window where voice announcements are suspended (e.g. 22:00 to 07:00) |
| **Read alarms aloud** | Speaks the alarm name and message when it rings (**Settings → Alarms → Alarm voices**, off by default); each alarm can override it from its editor |
| **Voice Volume** and **Test** | In **Voice**, choose the voice and style, adjust voice volume and test the announcer |
