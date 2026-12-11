# Automatic Backup System

## Überblick

Das System sichert automatisch alle kritischen Daten täglich um 03:00 Uhr nachts:
- ✅ KillerMinionMate Datenbank (`leapmotor_mate.db`)
- ✅ Geheimnisse & API-Keys (`secret.key`)
- ✅ Let's Encrypt Zertifikate (`letsencrypt/live/`)
- ✅ Docker-Konfigurationen (`docker-compose.yml`, `nginx.conf`)
- ✅ Web-UI Code (`app.py`, `templates/`)

## Backup-Ort

Alle Backups werden komprimiert in diesem Verzeichnis gespeichert:
```
/Users/xxx/BackUp/
├── xxx-backup-2026-10-18_15-16-57.tar.gz
├── xxx-backup-2026-10-19_03-00-00.tar.gz
└── ... (letzte 30 Tage)
```

## Backup-Dateigröße

~420 KB pro Backup (hochkomprimiert)

## Verwaltung

### Backup manuell ausführen

```bash
/Users/xxx/VBoxes/Docker/backup.sh
```

### Backup-Status prüfen

```bash
ls -lh /Users/xxx/BackUp/
tail -f /Users/xxx/VBoxes/Docker/backup.log
```

### LaunchAgent verwalten

```bash
# Status prüfen
launchctl list | grep xxx.backup

# Deaktivieren
launchctl unload ~/Library/LaunchAgents/com.docker.xxx.backup.plist

# Aktivieren
launchctl load ~/Library/LaunchAgents/com.docker.xxx.backup.plist
```

## Backup wiederherstellen

```bash
cd /Users/xxx/VBoxes/Docker
tar -xzf /Users/xxx/BackUp/xxx-backup-YYYY-MM-DD_HH-MM-SS.tar.gz
docker compose restart KillerMinionMate
```

## Automatisches Cleanup

Backups älter als 30 Tage werden automatisch gelöscht.

## Important: Data Protection Policy

**BEFORE ANY CHANGES TO DOCKER SETUP:**
1. ✅ Backup script runs automatically daily
2. ✅ Manual backup anytime with: `/Users/xxx/VBoxes/Docker/backup.sh`
3. ✅ Time Machine enabled (additional safety)
4. ✅ Keep external/cloud backups too

**Daten sind geschützt vor:**
- Unerwartete Container-Neustarts
- Accidental deletion
- Configuration mistakes
- Let's Encrypt certificate loss

**Nicht geschützt vor:**
- Hardware-Fehler (nutze Time Machine oder externe Backups)
- Ransomware (regelmäßige externe Backups nötig)
