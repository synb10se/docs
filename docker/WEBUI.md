# Let's Encrypt Web-UI

Webbasierte Benutzeroberfläche zur Einrichtung und Verwaltung von Let's Encrypt Zertifikaten für KillerMinionMate.

## 🚀 Schnellstart (empfohlen)

### Starte die Web-UI DIREKT auf dem Host (macOS)

Dies ist die **einfachste Lösung** für LAN-Zugriff:

```bash
cd /Users/xxx/VBoxes/Docker
./start-webui.sh
```

Die App läuft dann auf:
- **Lokal**: http://localhost:8000
- **Netzwerk**: http://xxx.xxx.xxx.xxx:8000 ✅ (funktioniert auch von xxx.xxx.xxx.xxx!)
- **Anderer Rechner im LAN**: http://<deine-mac-ip>:8000

Für immer erreichbar (auch nach macOS Neustart):

```bash
# Im Hintergrund als LaunchAgent
cp com.docker.letsencrypt-ui.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.docker.letsencrypt-ui.plist
```

## Alternative: Docker Container (für Linux/Server)

Falls du auf Linux arbeitest oder Docker bevorzugst:

```bash
# Web-UI Container starten
docker compose up -d letsencrypt-ui

# Zugriff
http://localhost:8000
```

⚠️ **Warnung**: Mit Docker Desktop auf macOS funktioniert das LAN-Zugriff möglicherweise nicht (bekanntes Problem mit Network Bridge).

## 🌐 Zugriff

### Von anderen Rechnern im LAN

```bash
# Finde die IP-Adresse des Docker-Hosts
ifconfig | grep "inet 192"

# Öffne im Browser
http://xxx.xxx.xxx.xxx:8000
```

### Ports

- **Web-UI**: Port 8000 (lokal/LAN)
- **HTTPS**: Port 443 (öffentlich, über DynDNS)
- **HTTP**: Port 80 (öffentlich, für ACME-Challenge)

## 📊 Funktionen

### Status
- ✅ Nginx Status (Running/Stopped)
- ✅ Certbot Status (Running/Stopped)
- ✅ Zertifikat Status (Vorhanden/Fehlt)
- ✅ Zertifikat-Informationen anzeigen

### Setup
- 🚀 One-Click Let's Encrypt Setup
- 📋 Live Logging
- 🔄 Auto-Refresh Status

### Logs
- Setup-Logs
- Nginx-Logs
- Certbot-Logs

## 🔒 Sicherheit

### Host-basierte Lösung
- ✅ Läuft nur lokal/LAN
- ✅ Port 8000 nicht öffentlich
- ✅ Keine Docker Security Issues
- ✅ Direkte Docker.sock Zugriffe (nur auf Host)

### Docker-basierte Lösung (wenn nötig)
- Docker Socket wird als Read-Only gemountet
- Nur für Abfragen, keine kritischen Operationen

## 🐛 Troubleshooting

### Web-UI nicht erreichbar von anderem Rechner?

**Option 1: Host-basierte App verwenden (empfohlen)**
```bash
cd /Users/xxx/VBoxes/Docker
./start-webui.sh
```

**Option 2: Firewall-Prüfung**
```bash
# Prüfe, ob Port offen ist
netstat -an | grep 8000
# Output sollte: *.8000 enthalten

# Firewall überprüfen
# System Preferences → Security & Privacy → Firewall
# Falls aktiv: Firewall Options → Add Docker (falls verfügbar)
```

**Option 3: Netzwerk-Debug**
```bash
cd /Users/xxx/VBoxes/Docker
./debug-network.sh
```

### Setup schlägt fehl?

```bash
# Prüfe Port 80
lsof -i :80

# Prüfe DNS
nslookup xxx.ddns.xxx

# Docker Logs
docker logs certbot
docker logs libretranslate-proxy
```

### Zertifikat wird nicht erkannt?

```bash
# Prüfe, ob Zertifikat existiert
ls -la letsencrypt/live/xxx.ddns.xxx/

# Manuelle Certbot-Prüfung
docker exec certbot certbot certificates
```

## 📝 API-Endpoints

Die Web-UI nutzt folgende API-Endpoints:

```
GET  /api/status              # Status aller Komponenten
GET  /api/logs                # Setup-Logs
GET  /api/docker-logs/<svc>   # Docker-Logs
POST /api/setup-letsencrypt   # Starte Setup
GET  /api/test-https          # Teste HTTPS
```

## 🔄 Auto-Refresh

- Status wird alle 5 Sekunden aktualisiert
- Zertifikat-Info wird automatisch angezeigt
- Keine manuelle Aktualisierung nötig

## 💡 Tipps

### Setup von anderem Rechner starten

1. Öffne http://xxx.xxx.xxx.xxx:8000 (oder start-webui.sh)
2. Prüfe Status
3. Klicke "Start Let's Encrypt Setup"
4. Warte auf Abschluss
5. Prüfe HTTPS mit Browser

### Nach dem Setup testen

```bash
# HTTPS testen
curl https://xxx.ddns.xxx

# Zertifikat prüfen
docker exec certbot certbot certificates

# Nginx testen
curl -k https://localhost
```

## 📚 Weitere Ressourcen

- [LETSENCRYPT.md](LETSENCRYPT.md) - Technische Details
- [docker-compose.yml](docker-compose.yml) - Konfiguration
- [setup-letsencrypt.sh](setup-letsencrypt.sh) - CLI-Version
- [debug-network.sh](debug-network.sh) - Netzwerk-Debugging
