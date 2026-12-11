# Docker Setup - KillerMinionMate & LibreTranslate
## Finales Setup - Oktober 2026

---

## 📂 Repository-Struktur

```
/Users/xxx/VBoxes/Docker/
├── 📄 README.md                          Hauptdokumentation
├── 📄 SETUP.md                           ⭐ START HIER - Setup-Anleitung
├── 📄 LETSENCRYPT.md                     Let's Encrypt Details
├── 📄 WEBUI.md                           Web-UI Dokumentation
│
├── 🐳 docker-compose.yml                 Service-Konfiguration
├── ⚙️  nginx.conf                         Nginx HTTPS Proxy
├── 🔐 setup-letsencrypt.sh              Setup-Script (CLI)
│
├── 🐍 app.py                             Flask Web-UI Backend
├── 🌐 templates/index.html              Web-UI Frontend
│
├── 📚 Dockerfile                         Optional - für Image-Build
├── .gitignore                            Git-Ausschlüsse
│
├── 💾 leapmotor-data/                    KillerMinionMate Datenbank (persistent)
├── 🔒 letsencrypt/                       Let's Encrypt Zertifikate (persistent)
├── 🌐 certbot-webroot/                   ACME-Challenge Verzeichnis (persistent)
└── 🛡️  libretranslate-certs/             Nicht mehr verwendet (veraltet)
```

---

## 🚀 Quickstart

```bash
cd /Users/xxx/VBoxes/Docker

# 1. Alle Container starten
docker compose up -d

# 2. Web-UI öffnen (im Browser)
# http://xxx.xxx.xxx.xxx:8000

# 3. Auf "Start Let's Encrypt Setup" klicken
# 4. Fertig!
```

---

## 📊 Services

| Service | Port | Status | Beschreibung |
|---------|------|--------|-------------|
| **KillerMinionMate** | 4000 | ✅ | Fahrzeug-Tracking |
| **LibreTranslate** | 5000 | ✅ | Übersetzungs-Engine |
| **Nginx Proxy** | 80/443 | ✅ | HTTPS Reverse Proxy |
| **Certbot** | - | ✅ | Let's Encrypt Auto-Renew |
| **Web-UI** | 8000 | ✅ | Setup & Management (LAN) |

---

## 🌐 Zugriff

| Service | Lokal | Internet | Status |
|---------|-------|----------|--------|
| KillerMinionMate | localhost:4000 | xxx.ddns.xxx:4711 | HTTP |
| LibreTranslate | localhost:5000 | xxx.ddns.xxx (HTTPS) | HTTPS |
| **Web-UI** | **localhost:8000** | **192.168.178.x:8000** | **LAN** |

---

## 📖 Dokumentation

- [NGINX-PROXY.md](NGINX-PROXY.md) – Reverse Proxy (libretranslate-proxy), Routing und HTTPS

### 🎯 Für neue User
→ **[SETUP.md](SETUP.md)** - Schritt-für-Schritt Anleitung

### 🔐 Für Let's Encrypt
→ **[LETSENCRYPT.md](LETSENCRYPT.md)** - Technische Details

### 🌐 Für Web-UI
→ **[WEBUI.md](WEBUI.md)** - UI Bedienung

### 📚 Für alles andere
→ **[README.md](README.md)** - Umfassende Doku

---

## ⚙️ Häufige Kommands

```bash
# Status
docker compose ps

# Logs
docker compose logs -f

# Restart
docker compose restart

# Alle Container neu starten
docker compose down && docker compose up -d

# Spezifischen Container updaten
docker compose pull libretranslate
docker compose up -d libretranslate

# Web-UI öffnen
open http://xxx.xxx.xxx.xxx:8000

# Zertifikat-Status
docker exec certbot certbot certificates

# HTTPS testen
curl https://xxx.ddns.xxx
```

---

## 🔄 Automatische Prozesse

```
✅ Certbot erneuert Zertifikate täglich
   (automatisch 30 Tage vor Ablauf)

✅ Nginx wird nach Erneuerung neu gestartet
   (automatisch)

✅ Alle Services starten automatisch
   (restart: unless-stopped)

✅ Web-UI ist immer verfügbar
   (im lokalen Netz auf Port 8000)
```

---

## 📋 Checkliste für Betrieb

- [ ] Alle Container laufen (`docker compose ps`)
- [ ] Web-UI erreichbar (http://xxx.xxx.xxx.xxx:8000)
- [ ] Let's Encrypt Setup durchgeführt
- [ ] HTTPS funktioniert (curl https://...)
- [ ] KillerMinionMate erreichbar
- [ ] LibreTranslate erreichbar
- [ ] Nginx lädt Zertifikat (keine Errors in Logs)

---

## 🆘 Troubleshooting

```bash
# Allgemeiner Status
docker compose ps

# Logs aller Services
docker compose logs

# Spezifischer Service
docker compose logs libretranslate-proxy
docker logs certbot

# Netzwerk prüfen
docker network inspect docker_docker_network

# Port-Konflikte
lsof -i :80
lsof -i :443
lsof -i :8000
```

---

## 📝 Wichtige Datei-Pfade

```
Zertifikate:        /Users/xxx/VBoxes/Docker/letsencrypt/
Datenbank:          /Users/xxx/VBoxes/Docker/leapmotor-data/
Logs (Setup):       /Users/xxx/VBoxes/Docker/letsencrypt-setup.log
Docker Compose:     /Users/xxx/VBoxes/Docker/docker-compose.yml
```

---

## 🔗 Externe Links

- **GitHub**: https://github.com/synb10se/Docker
- **KillerMinionMate**: https://github.com/protossblaster/leapmotor-mate
- **LibreTranslate**: https://github.com/LibreTranslate/LibreTranslate
- **Let's Encrypt**: https://letsencrypt.org/
- **Certbot**: https://certbot.eff.org/

---

## 📄 Versionsinfo

- **Setup-Datum**: Oktober 2026
- **Docker Compose**: 2.0+
- **Docker Engine**: 20.10+
- **Git**: Versioniert auf https://github.com/synb10se/Docker
- **Status**: ✅ Produktiv

---

## 🎯 Nächste Schritte

1. **Wenn neu**: Lese [SETUP.md](SETUP.md)
2. **Wenn Problem**: Lese [README.md](README.md) Troubleshooting
3. **Wenn Let's Encrypt Frage**: Lese [LETSENCRYPT.md](LETSENCRYPT.md)
4. **Wenn Web-UI Frage**: Lese [WEBUI.md](WEBUI.md)

---

**Viel Spaß mit deiner Docker-Umgebung! 🚀**
