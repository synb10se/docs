# Web-UI als macOS Service

Die Let's Encrypt Web-UI läuft jetzt als **macOS LaunchAgent Service** (nicht als Docker Container).

## Automatischer Start

Die Web-UI startet automatisch:
- ✅ Beim Mac-Neustart
- ✅ Falls Prozess beendet wird (KeepAlive: true)
- ✅ Im Hintergrund auf Port 8000

## Service verwalten

### Service starten
```bash
launchctl load ~/Library/LaunchAgents/com.docker.letsencrypt-ui.plist
```

### Service stoppen
```bash
launchctl unload ~/Library/LaunchAgents/com.docker.letsencrypt-ui.plist
```

### Status prüfen
```bash
launchctl list | grep letsencrypt-ui
```

### Logs anschauen
```bash
tail -f /Users/xxx/VBoxes/Docker/letsencrypt-ui.log
tail -f /Users/xxx/VBoxes/Docker/letsencrypt-ui-error.log
```

### Service manuell starten (Debugging)
```bash
cd /Users/xxx/VBoxes/Docker
source venv/bin/activate
python3 app.py
```

## Zugriff

- **Lokal**: http://localhost:8000
- **LAN**: http://xxx.xxx.xxx.xxx:8000
- **Anderer Rechner**: http://<deine-mac-ip>:8000

## LaunchAgent Konfiguration

**Datei**: `~/Library/LaunchAgents/com.docker.letsencrypt-ui.plist`

**Features**:
- Automatischer Start bei Systemstart (RunAtLoad)
- Auto-Restart bei Fehler (KeepAlive)
- Logging zu Dateien
- Environment Variables korrekt gesetzt
- PATH enthält docker/docker-compose

## Docker Compose Integration

Die Docker Container (`KillerMinionMate`, `LibreTranslate`, `Certbot`, `Nginx`) laufen weiterhin:
- ✅ Als Docker Container
- ✅ Mit `docker compose up -d`
- ✅ Die Web-UI steuert sie von macOS aus

## Vorteil dieser Lösung

- ✅ Web-UI läuft direkt auf macOS (schneller, zuverlässiger)
- ✅ Hat Zugriff auf `docker compose` Befehle
- ✅ Automatischer Restart
- ✅ Kein zusätzlicher Docker Container nötig
- ✅ Logs lokal verfügbar
