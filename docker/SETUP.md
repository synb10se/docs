# 🚀 Komplettes Setup für KillerMinionMate mit Let's Encrypt

Schritt-für-Schritt Anleitung zur Inbetriebnahme der kompletten Docker-Umgebung mit automatischen HTTPS-Zertifikaten.

## 📋 Voraussetzungen

### Hardware/Netzwerk
- ✅ Fritz!Box mit offenen Ports 80 und 443
- ✅ Domain `xxx.ddns.xxx` (DynDNS konfiguriert)
- ✅ macOS mit Docker Desktop installiert

### Konfiguration
- ✅ Port 80 in Fritz!Box offen (für ACME-Challenge)
- ✅ Port 443 in Fritz!Box offen (für HTTPS)
- ✅ Port 4711 in Fritz!Box offen (für KillerMinionMate)

## 🔧 Schritt 1: Vorbereitung

```bash
cd /Users/xxx/VBoxes/Docker

# Stelle sicher, dass docker-compose.yml aktuell ist
git pull

# Prüfe den Status
git status
```

## 🐳 Schritt 2: Container starten

```bash
cd /Users/xxx/VBoxes/Docker

# Starte alle Services (inklusive Web-UI)
docker compose up -d

# Prüfe den Status
docker compose ps
```

Expected Output:
```
NAME                   IMAGE                          STATUS
KillerMinionMate       leapmotor-mate:latest         Up (healthy)
libretranslate         libretranslate:latest         Up (healthy)
libretranslate-proxy   nginx:alpine                  Up
certbot                certbot/certbot:latest        Up
letsencrypt-ui         python:3.11-slim              Up
```

⚠️ **Nginx wird CRASHEN** bis das Zertifikat vorhanden ist - das ist normal!

## 🌐 Schritt 3: Web-UI öffnen

Öffne einen Browser und navigiere zu:

```
http://xxx.xxx.xxx.xxx:8000
```

Oder von einem anderen Rechner im Netz:
```
http://xxx.xxx.xxx.xxx   (dein Rechner)
```

## 🔐 Schritt 4: Let's Encrypt Zertifikat generieren

> Zum Proxy, der das Zertifikat nutzt, siehe [NGINX-PROXY.md](NGINX-PROXY.md).

1. **Web-UI öffnen**: http://xxx.xxx.xxx.xxx:8000

2. **Status überprüfen**:
   - Nginx: ❌ (erwartet - kein Zertifikat)
   - Certbot: ✅ Running
   - Zertifikat: ❌ Fehlt

3. **Setup starten**:
   - Klicke auf Button "Start Let's Encrypt Setup"
   - Warte auf Abschluss (2-5 Minuten)
   - Logs werden live angezeigt

4. **Nach Setup**:
   - Nginx: ✅ Running
   - Zertifikat: ✅ Vorhanden
   - HTTPS funktioniert!

## ✅ Schritt 5: Verifikation

### HTTPS testen

```bash
# Lokal testen
curl https://xxx.ddns.xxx

# Zertifikat prüfen
docker exec certbot certbot certificates

# Nginx Status
docker logs libretranslate-proxy
```

### KillerMinionMate testen

```bash
# Lokal
curl http://localhost:4000

# Extern
curl http://xxx.ddns.xxx:4711
```

### LibreTranslate testen

```bash
# Lokal
curl http://localhost:5000

# Über HTTPS
curl https://xxx.ddns.xxx
```

## 🔄 Schritt 6: Automatische Erneuerung

Das System läuft jetzt im Produktivbetrieb:

```
✅ Certbot erneuert Zertifikat automatisch
   (täglich, 30 Tage vor Ablauf)

✅ Nginx wird nach Erneuerung neu gestartet

✅ Keine manuelle Intervention erforderlich

✅ Web-UI ist immer im Netz erreichbar
   (Port 8000 im internen Netz)
```

## 📊 Daily Operations

### Container neu starten

```bash
cd /Users/xxx/VBoxes/Docker

# Alle Container
docker compose restart

# Spezifischen Container
docker compose restart libretranslate-proxy
```

### Updates einspielen

```bash
# Neue Images herunterladen
docker compose pull

# Mit neuen Images starten
docker compose up -d

# Container werden mit `restart: unless-stopped` neu gestartet
```

### Logs anschauen

```bash
# Alle Services
docker compose logs -f

# Spezifischer Service
docker compose logs -f libretranslate-proxy
docker compose logs -f certbot
docker compose logs -f letsencrypt-ui
```

### Web-UI-Status

Öffne jederzeit: http://xxx.xxx.xxx.xxx:8000

Zeigt:
- Status aller Container
- Zertifikat-Informationen
- Service-Logs
- Setup-Optionen

## 🐛 Troubleshooting

### Nginx startet nicht

```bash
# Prüfe, ob Zertifikat vorhanden ist
ls -la letsencrypt/live/xxx.ddns.xxx/

# Falls nicht: Web-UI nutzen
# http://xxx.xxx.xxx.xxx:8000 → Start Let's Encrypt Setup

# Nginx Logs prüfen
docker logs libretranslate-proxy
```

### Zertifikat-Erneuerung fehlgeschlagen

```bash
# Status prüfen
docker exec certbot certbot certificates

# Manuelle Erneuerung
docker exec certbot certbot renew --verbose

# Web-UI
# http://xxx.xxx.xxx.xxx:8000 → Setup-Logs laden
```

### Port-Konflikte

```bash
# Prüfe, ob Ports gebunden sind
lsof -i :80
lsof -i :443
lsof -i :4000
lsof -i :5000
lsof -i :8000
```

### Container crashen

```bash
# Logs anschauen
docker compose logs

# Container neustarten
docker compose restart

# Oder komplett neu
docker compose down
docker compose up -d
```

## 📚 Dokumentation

Weitere Details in:

- **README.md** - Komplette Dokumentation
- **LETSENCRYPT.md** - Let's Encrypt technische Details
- **WEBUI.md** - Web-UI Anleitung
- **docker-compose.yml** - Service-Konfiguration
- **nginx.conf** - Nginx Konfiguration

## 🎯 Was ist wo erreichbar?

| Service | Lokal | Internet | Status |
|---------|-------|----------|--------|
| KillerMinionMate | http://localhost:4000 | http://xxx.ddns.xxx:4711 | ✅ HTTP |
| LibreTranslate | http://localhost:5000 | https://xxx.ddns.xxx | ✅ HTTPS |
| Web-UI | http://localhost:8000 | http://192.168.178.x:8000 (LAN nur) | ✅ Local/LAN |
| Nginx | http://localhost:80 | https://xxx.ddns.xxx | ✅ HTTPS |

## 💾 Backup & Wiederherstellung

### Backup erstellen

```bash
# Zertifikate
cp -r letsencrypt/ /backup/letsencrypt/

# KillerMinionMate Datenbank
cp -r leapmotor-data/ /backup/leapmotor-data/

# Docker Volumes
docker run --rm -v docker_libretranslate_models:/data -v /backup:/backup alpine tar czf /backup/libretranslate_models.tar.gz -C /data .
```

### Wiederherstellung

```bash
# Zertifikate
cp -r /backup/letsencrypt/ .

# Datenbank
cp -r /backup/leapmotor-data/ .

# Docker Volumes (falls nötig)
docker volume rm docker_libretranslate_models
docker volume create docker_libretranslate_models
docker run --rm -v docker_libretranslate_models:/data -v /backup:/backup alpine tar xzf /backup/libretranslate_models.tar.gz -C /data
```

## ✨ Zusätzliche Tipps

### SSH-Zugang vereinfachen

```bash
# Alias für häufige Kommands
echo 'alias docker-logs="cd /Users/xxx/VBoxes/Docker && docker compose logs -f"' >> ~/.zshrc
echo 'alias docker-ui="open http://xxx.xxx.xxx.xxx:8000"' >> ~/.zshrc
source ~/.zshrc

# Jetzt:
docker-logs      # → Zeige Logs
docker-ui        # → Öffne Web-UI
```

### Automatische Backups

```bash
# Erstelle cron-Job für täglich Backups
crontab -e

# Füge hinzu:
0 2 * * * cp -r /Users/xxx/VBoxes/Docker/letsencrypt /backup/letsencrypt-$(date +%Y%m%d)
```

---

**Status**: ✅ Produktiv  
**Letzte Aktualisierung**: Oktober 2026  
**Datum Setup-Guide**: $(date)
