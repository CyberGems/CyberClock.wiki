**English** · [Español](Backup-es)

# Backup

CyberClock stores all settings and custom sounds locally, with no cloud sync, so a backup is the only way to move your setup to another PC or recover it after a reinstall. Everything happens in **Settings → Backup & Data**.

## Manual backup

| Action | Behavior |
|---|---|
| **Export backup** | Creates a downloadable `.zip` with all configuration, notes and your custom alarm sounds. Older JSON exports still import |
| **Import backup** | Restores settings, notes and custom sounds from a `.zip` or an older JSON file; it replaces your current settings |

## Automatic backups

| Setting | Options / Default |
|---|---|
| **Automatic Backups** | A rotating snapshot of your settings is taken on every launch (3 by default), and a safety snapshot before every import or restore. When you have custom alarm sounds it is a `.zip` that carries them; otherwise it stays a `.json` |
| **Keep** | How many automatic backups to keep: 3, 5 or 10; the oldest are pruned |
| **Destination folder** | Automatic backups live in the app data folder by default; pick any folder and reset back at any time |
| **Back up now** | Creates an automatic backup on demand |
| **Restore** | Replaces the current settings with a listed automatic backup; a safety snapshot is taken first, so a restore can be undone |

## Where the files live

**Application data folder** in Settings opens the folder holding the local settings files, backups and custom sound assets. The same tab also offers **Factory Reset**, which returns the app, theme and preferences to their defaults.

## Related

- [Settings](Settings) — the seven configuration tabs
- [Installation & Setup](Installation-and-Setup) — data location and what an uninstall removes
