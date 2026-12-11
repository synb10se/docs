# Docker Container Setup: KillerMinionMate & LibreTranslate

Zentrale Verwaltung von **KillerMinionMate** (Fahrzeug-Tracking) und **LibreTranslate** (Übersetzungs-Engine) unter macOS mit Docker Compose und **Let's Encrypt HTTPS**-Reverse-Proxy.

⚠️ **WICHTIG**: Dieses Setup verwendet **Let's Encrypt Zertifikate** (kostenlos & automatisch erneuert). Siehe [LETSENCRYPT.md](LETSENCRYPT.md) für die Einrichtung.

---

## 📁 Verzeichnisstruktur

```
/Users/xxx/VBoxes/Docker/
├── docker-compose.yml                    # Container-Konfiguration (mit Certbot)
├── nginx.conf                            # Nginx Reverse Proxy (Let's Encrypt)
├── setup-letsencrypt.sh                 # Einmalige Let's Encrypt Einrichtung
├── LETSENCRYPT.md                       # Let's Encrypt Dokumentation
├── .gitignore                            # Git-Ausschlüsse
├── README.md                             # Diese Dokumentation
├── network-architecture-lan.svg          # 📊 LAN-Architektur Diagramm
├── dyndns-communication.svg              # 📊 DynDNS Kommunikation Diagramm
├── container-lifecycle-persistence.svg   # 📊 Container-Lifecycle Diagramm
├── https-certificate-management.svg      # 📊 Zertifikat-Management Diagramm
├── letsencrypt/                          # Let's Encrypt Zertifikate (persistent)
│   └── live/xxx.ddns.xxx/
│       ├── fullchain.pem
│       └── privkey.pem
├── certbot-webroot/                      # ACME Challenge Verzeichnis
│   └── .well-known/acme-challenge/
├── leapmotor-data/                       # KillerMinionMate Datenbank (persistent)
│   └── leapmotor_mate.db
└── libretranslate-certs/                 # (veraltet - wird nicht mehr verwendet)
```

---

## 🐳 Container-Übersicht

### 1. **KillerMinionMate** (leapmotor-mate)
Fahrzeug-Tracking und Steuerung für Leapmotor-Fahrzeuge.

| Eigenschaft | Wert |
|:---|:---|
| **Image** | `ghcr.io/protossblaster/leapmotor-mate:latest` |
| **Interner Port** | 4000 |
| **Lokaler Zugriff** | http://localhost:4000 |
| **Datenbank** | `leapmotor_mate.db` (persistent) |
| **Volumen** | `leapmotor-data:/data` (Bind-Mount) |
| **Status** | ✅ Container: Running |

### 2. **LibreTranslate** (libretranslate)
Open-Source Übersetzungs-Engine mit API.

| Eigenschaft | Wert |
|:---|:---|
| **Image** | `libretranslate/libretranslate:latest` |
| **Interner Port** | 5000 |
| **Lokaler Zugriff** | http://localhost:5000 |
| **Sprachen** | EN, DE, FR, ES, IT |
| **Volumen** | `libretranslate_models`, `libretranslate_api_keys` |
| **Healthcheck** | ✅ Aktiv (10s Intervall) |
| **API-Keys** | ✅ Aktiviert |

### 3. **Nginx Reverse Proxy** (libretranslate-proxy)
HTTPS-Proxy für sichere externe Kommunikation mit LibreTranslate.

> Ausführliche Beschreibung, Routing und Fehlerbehebung: [NGINX-PROXY.md](NGINX-PROXY.md)

| Eigenschaft | Wert |
|:---|:---|
| **Image** | `nginx:alpine` |
| **HTTP Port** | 80 (→ HTTPS Redirect) |
| **HTTPS Port** | 443 |
| **Zertifikate** | `libretranslate-certs/` (selbstsigniert) |
| **Backend** | `libretranslate:5000` |
| **Konfiguration** | `nginx.conf` |

---

## 🌐 Netzwerk-Architektur

### 📊 Lokale Netzwerk-Struktur (LAN)

![LAN Architektur](network-architecture-lan.svg)

**Komponenten:**
- **Docker Desktop**: Alle Container laufen unter macOS
- **docker_network**: Bridge-Netzwerk für Container-Kommunikation
- **KillerMinionMate**: Port 4000 mit persistenter Datenbank
- **LibreTranslate**: Port 5000 mit Sprachmodellen & API-Keys
- **Nginx Reverse Proxy**: HTTPS-Verschlüsselung für externe Zugriffe
- **Fritz!Box**: Port-Forwarding zu Docker Host (xxx.xxx.xxx.xxx)

---

## 🌐 Zugriff & Internet-Verbindung

### 📊 DynDNS-Kommunikationsfluss

![DynDNS Kommunikation](dyndns-communication.svg)

**Ablauf:**
1. User öffnet Browser → https://xxx.ddns.xxx:443
2. DNS-Anfrage an DynDNS Service
3. DynDNS antwortet mit aktueller öffentlicher IP (xxx.xxx.xxx.xxx)
4. Verbindung wird zu Fritz!Box weitergeleitet
5. Fritz!Box leitet Port 443/4711 an Docker Host weiter
6. Antwort kommt über HTTPS zurück

### Lokale Zugriffe
```
KillerMinionMate:     http://localhost:4000
LibreTranslate:       http://localhost:5000
LibreTranslate HTTPS: https://localhost:443
```

### Externe Zugriffe (Internet)

⚠️ **WICHTIG**: Aufgrund der dynamischen öffentlichen IP der Fritz!Box sind die Ports im Internet **nur über DynDNS zuverlässig erreichbar** (IPv4).

| Zugriff | Adresse | Zuverlässigkeit |
|:---|:---|:---|
| **🟢 DynDNS (empfohlen)** | http://xxx.ddns.xxx:4711 | ✅ **Zuverlässig** |
| **🟢 DynDNS HTTPS** | https://xxx.ddns.xxx:443 | ✅ **Zuverlässig** |
| **🔴 Statische IP** | http://xxx.xxx.xxx.xxx:4711 | ❌ Veraltet (IP wechselt) |
| **🔴 Alfahosting DNS** | http://xxx.xxx.xxx | ❌ Nicht aktualisiert |

### Netzwerk-Konfiguration

**Fritz!Box Port-Forwarding:**
```
Local (intern):       External (öffentlich):
Port 4000        →    Port 4711
Port 80/443      →    Port 80/443
Target: xxx.xxx.xxx.xxx/.67
```

**DynDNS (automatisch):**
```
Service:     Berlin Fritz!Box DynDNS
Hostname:    xxx.ddns.xxx
Status:      ✅ Automatische Aktualisierung aktiviert
Update-Zeit: ~2 Minuten nach IP-Wechsel
```

**Docker Network:**
```
Bridge-Netzwerk: docker_network
Service-Discovery: libretranslate:5000 (intern)
```

---

## 🔒 HTTPS & Let's Encrypt Zertifikatsverwaltung

### 📊 Zertifikat-Management

![Zertifikat Management](https-certificate-management.svg)

**Status**: Let's Encrypt (kostenloses, automatisches Zertifikat)

**Zertifikat-Informationen:**
```
Domain:           xxx.ddns.xxx
Provider:         Let's Encrypt
Algorithmus:      RSA 2048
Gültigkeitsdauer: 90 Tage
Erneuerung:       Automatisch 30 Tage vor Ablauf
Speicherort:      letsencrypt/live/xxx.ddns.xxx/
```

**Dateien:**
- `fullchain.pem`: Zertifikat mit Kette (✓ in Nginx verwendet)
- `privkey.pem`: Privater Schlüssel (⚠️ NICHT in Git versionieren)

### 🚀 Einmalige Einrichtung

**Wichtig**: Port 80 muss in der Fritz!Box offen sein (für Let's Encrypt Validierung)!

```bash
cd /Users/xxx/VBoxes/Docker
./setup-letsencrypt.sh
```

Das Script:
1. Startet den Certbot-Container
2. Generiert das erste Let's Encrypt Zertifikat
3. Konfiguriert Nginx automatisch
4. Überprüft die Installation

### ✅ Automatische Erneuerung

Der Certbot-Container erneuert das Zertifikat **automatisch**:
- **Häufigkeit**: Täglich (auch wenn noch nicht nötig)
- **Erneuerung**: 30 Tage vor Ablauf
- **Keine manuelle Aktion erforderlich**

**Erneuerungsstatus überprüfen:**
```bash
docker exec certbot certbot certificates
docker exec certbot certbot renew --dry-run
```

### Zertifikat-Struktur (Docker-Container)

```
Certbot Container
├── letsencrypt/
│   ├── live/xxx.ddns.xxx/
│   │   ├── fullchain.pem        (Zertifikat + Chain)
│   │   ├── privkey.pem          (Privater Schlüssel)
│   │   ├── cert.pem             (Nur Zertifikat)
│   │   └── chain.pem            (Zertifikatskette)
│   │
│   └── archive/
│       └── (alte Versionen)
│
└── certbot-webroot/
    └── .well-known/acme-challenge/  (Let's Encrypt Validierung)

Nginx nutzt: /etc/letsencrypt/live/.../fullchain.pem
```

### 📋 Häufige Aufgaben

**Zertifikat-Info anzeigen:**
```bash
docker exec certbot certbot certificates
```

**Manuelle Erneuerung erzwingen:**
```bash
docker exec certbot certbot renew --force-renewal
docker compose restart libretranslate-proxy
```

**Zertifikat mit OpenSSL prüfen:**
```bash
openssl x509 -in letsencrypt/live/xxx.ddns.xxx/fullchain.pem -text -noout
```

### Weitere Dokumentation

Siehe [LETSENCRYPT.md](LETSENCRYPT.md) für detaillierte Setup-, Troubleshooting- und Administrations-Anleitungen.

---

## 📊 Container-Lifecycle & Persistenz

![Container Lifecycle](container-lifecycle-persistence.svg)

**Daten-Persistierung über:**
- ✅ Container-Restarts
- ✅ Image-Updates
- ✅ `docker compose down/up`

### Persistente Volumen

**KillerMinionMate Datenbank:**
```
Host-Pfad:     /Users/xxx/VBoxes/Docker/leapmotor-data/
Container-Pfad: /data
Typ:           Bind-Mount
Datei:         leapmotor_mate.db
Git:           ❌ NICHT versioniert
```

**LibreTranslate Volumen:**
```
libretranslate_models   → Übersetzungsmodelle
libretranslate_api_keys → API-Schlüssel
Typ:                    Named Volumes
Git:                    ❌ NICHT versioniert
```

**SSL/TLS Zertifikate:**
```
libretranslate-certs/  → fullchain.pem, privkey.pem
Typ:                   Bind-Mount
Git:                   ❌ NICHT versioniert (in .gitignore)
```

### Volumen verwalten
```bash
docker volume ls
docker volume inspect docker_libretranslate_models
docker volume inspect docker_libretranslate_api_keys
```

---

## ⚙️ Restart-Verhalten

```
Richtlinie: restart: unless-stopped

┌─────────────────────────────────────┐
│ • Docker Desktop startet           │
│   → Container starten automatisch  │
├─────────────────────────────────────┤
│ • Container crasht (Fehler)        │
│   → Container startet automatisch  │
├─────────────────────────────────────┤
│ • Manuelle docker compose down     │
│   → Bleibt gestoppt (respektiert)  │
└─────────────────────────────────────┘
```

---

## 🚀 Container-Management

### Starten
```bash
cd /Users/xxx/VBoxes/Docker
docker compose up -d --pull always
```

### Status prüfen
```bash
docker compose ps
```

### Logs überwachen
```bash
# Alle Container
docker compose logs -f

# Spezifischer Container
docker compose logs -f KillerMinionMate
docker compose logs -f libretranslate
docker compose logs -f libretranslate-proxy
```

### Container neu starten
```bash
docker compose restart KillerMinionMate
docker compose restart libretranslate
docker compose restart libretranslate-proxy
```

### Stoppen
```bash
docker compose down
```

---

## 🔄 Updates

### Automatisch
```bash
docker compose pull              # Neueste Versionen
docker compose up -d             # Neu starten
```

### Einzeln
```bash
docker pull ghcr.io/protossblaster/leapmotor-mate:latest
docker compose up -d KillerMinionMate
```

**→ Alle Daten bleiben erhalten!**

---

## 🔍 Troubleshooting

### Container starten nicht
```bash
docker compose logs KillerMinionMate
docker compose logs libretranslate
docker compose logs libretranslate-proxy
```

### Port bereits belegt
```bash
lsof -i :4000
lsof -i :5000
lsof -i :80
lsof -i :443
```

### Datenbank-Problem
```bash
# Backup
cp leapmotor-data/leapmotor_mate.db \
   leapmotor-data/leapmotor_mate.db.backup

# Zurücksetzen (neue DB wird erstellt)
rm leapmotor-data/leapmotor_mate.db
docker compose restart KillerMinionMate
```

### Externe Erreichbarkeit fehlt
```bash
# DynDNS überprüfen
nslookup xxx.ddns.xxx 8.8.8.8

# Port-Forwarding testen
telnet xxx.ddns.xxx 4711

# Fritz!Box: http://xxx.xxx.xxx.xxx
# → Internetverbindung → Portfreigaben prüfen
```

### HTTPS funktioniert nicht
```bash
# Zertifikat überprüfen
openssl x509 -in libretranslate-certs/fullchain.pem -text -noout

# Nginx-Logs
docker logs libretranslate-proxy

# Zertifikat neu generieren
/Users/xxx/VBoxes/Docker/renew-libretranslate-cert.sh
docker compose restart libretranslate-proxy
```

---

## 🛡️ Sicherheit & Git

### Versioniert ✅
```
✓ docker-compose.yml
✓ nginx.conf
✓ renew-libretranslate-cert.sh
✓ .gitignore
✓ README.md
✓ Diagramme (*.svg)
```

### NICHT versioniert ❌
```
✗ leapmotor-data/          (Datenbank)
✗ libretranslate-certs/    (private Keys!)
✗ .env                     (Secrets)
✗ *.log                    (Logs)
```

**Repository**: https://github.com/synb10se/Docker

```bash
git push origin main
```

---

## 📋 Schnellreferenz

```bash
# Starten
cd ~/VBoxes/Docker && docker compose up -d --pull always

# Stoppen
docker compose down

# Status
docker compose ps

# Live-Logs
docker logs -f KillerMinionMate

# Volumen
docker volume ls

# Speicherplatz
docker system df

# Update
docker compose pull && docker compose up -d

# Zertifikat erneuern
/Users/xxx/VBoxes/Docker/renew-libretranslate-cert.sh

# Backup Datenbank
cp leapmotor-data/leapmotor_mate.db \
   leapmotor-data/leapmotor_mate.db.backup
```

---

## 📞 Quick Links

| Lokaler Zugriff | Internet (DynDNS) |
|:---|:---|
| http://localhost:4000 | http://xxx.ddns.xxx:4711 |
| http://localhost:5000 | https://xxx.ddns.xxx:443 |
| https://localhost:443 | (Port 4711 = KillerMinionMate) |

---

## ⚠️ SVG-Diagramme auf GitHub

Die Diagramme in dieser Dokumentation sind als SVG-Dateien (Scalable Vector Graphics) optimiert. Falls die Diagramme auf GitHub nicht angezeigt werden:

**Lösungen:**
1. **Direkte Links**: Öffne die SVG-Dateien einzeln im Browser:
   - [Lokale Netzwerk-Architektur](network-architecture-lan.svg)
   - [DynDNS Kommunikation](dyndns-communication.svg)
   - [Container-Lifecycle & Persistenz](container-lifecycle-persistence.svg)
   - [HTTPS & Zertifikat-Management](https-certificate-management.svg)

2. **Raw View**: Ersetze `blob` durch `raw` in der GitHub URL
   - `https://github.com/synb10se/Docker/raw/main/network-architecture-lan.svg`

3. **Lokal betrachten**: Diagramme mit lokalem SVG-Viewer öffnen
   ```bash
   open network-architecture-lan.svg
   ```

---

**Status**: ✅ Produktiv  
**Letzte Aktualisierung**: Oktober 2026  
**Docker Compose**: 2.0+  
**Docker Engine**: 20.10+  
**System**: macOS + Docker Desktop

---

## 📌 SVG-Diagramme auf GitHub

Die Diagramme sind als SVG-Dateien optimiert für GitHub-Rendering. Falls die Diagramme nicht angezeigt werden, können Sie diese auch direkt öffnen:

- **Raw-Links** (direkte Anzeige im Browser):
  - [network-architecture-lan.svg](https://raw.githubusercontent.com/synb10se/Docker/main/network-architecture-lan.svg)
  - [dyndns-communication.svg](https://raw.githubusercontent.com/synb10se/Docker/main/dyndns-communication.svg)
  - [container-lifecycle-persistence.svg](https://raw.githubusercontent.com/synb10se/Docker/main/container-lifecycle-persistence.svg)
  - [https-certificate-management.svg](https://raw.githubusercontent.com/synb10se/Docker/main/https-certificate-management.svg)

- **Lokale Anzeige**:
  ```bash
  # SVG im Standard-Browser öffnen
  open network-architecture-lan.svg
  open dyndns-communication.svg
  open container-lifecycle-persistence.svg
  open https-certificate-management.svg
  ```

Die SVG-Dateien sind vollständig GitHub-kompatibel und enthalten keine externen Scripts oder Links.
