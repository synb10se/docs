# Let's Encrypt Setup mit Docker & Certbot

Diese Dokumentation beschreibt die Let's Encrypt Integration für automatische HTTPS-Zertifikate.

## Voraussetzungen

- Domain `xxx.ddns.xxx` muss **öffentlich erreichbar** sein
- Port 80 muss in der Fritz!Box freigegeben sein (für ACME-Challenges)
- Certbot läuft als Container und erneuert automatisch

## Einmalige Einrichtung

### 1. Setup-Script ausführen

```bash
cd /Users/xxx/VBoxes/Docker
./setup-letsencrypt.sh
```

Das Script:
1. Erstellt das Certbot-Webroot-Verzeichnis
2. Startet die Container
3. Generiert das erste Let's Encrypt Zertifikat
4. Stellt sicher, dass Nginx das Zertifikat lädt

### 2. Nach dem Setup

Überprüfe, dass HTTPS funktioniert:

```bash
# Zertifikat-Info anzeigen
docker exec certbot certbot certificates

# HTTPS testen
curl https://xxx.ddns.xxx

# Nginx-Status prüfen
docker logs libretranslate-proxy
```

## Automatische Erneuerung

Der Certbot-Container erneuert das Zertifikat **automatisch**:
- **Häufigkeit**: Täglich (auch wenn noch nicht nötig)
- **Erneuerung**: 30 Tage vor Ablauf
- **Keine Aktion erforderlich**

### Erneuerungsstatus überprüfen

```bash
# Zertifikat-Information
docker exec certbot certbot certificates

# Erneuerungslog prüfen
docker exec certbot certbot renew --dry-run
```

## Verzeichnisstruktur

```
/Users/xxx/VBoxes/Docker/
├── letsencrypt/                    # Let's Encrypt Zertifikate
│   └── live/xxx.ddns.xxx/
│       ├── fullchain.pem          # Zertifikat (mit Chain)
│       ├── privkey.pem            # Privater Schlüssel
│       ├── cert.pem               # Nur Zertifikat
│       └── chain.pem              # Zertifikatskette
│
├── certbot-webroot/                # ACME Challenge Verzeichnis
│   └── .well-known/acme-challenge/ # Let's Encrypt Validierung
│
├── docker-compose.yml              # Certbot Service
├── nginx.conf                      # HTTPS Konfiguration
└── setup-letsencrypt.sh           # Einmalige Einrichtung
```

## Nginx Konfiguration

> Das vollständige Routing des Proxys steht in [NGINX-PROXY.md](NGINX-PROXY.md).

Die `nginx.conf` ist bereits für Let's Encrypt konfiguriert:

```nginx
# Port 80: ACME-Challenge + HTTP → HTTPS Redirect
server {
    listen 80;
    location /.well-known/acme-challenge/ {
        root /var/www/certbot;  # Certbot prüft hier
    }
    location / {
        return 301 https://...;  # Alle HTTP → HTTPS
    }
}

# Port 443: HTTPS mit Let's Encrypt Zertifikaten
server {
    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/xxx.ddns.xxx/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/xxx.ddns.xxx/privkey.pem;
    ...
}
```

## Sicherheit & Git

### Was wird versioniert?
```
✓ docker-compose.yml
✓ nginx.conf
✓ setup-letsencrypt.sh
```

### Was wird NICHT versioniert?
```
✗ letsencrypt/              (Live-Zertifikate!)
✗ certbot-webroot/          (Transient)
```

Diese sind in `.gitignore` geschützt.

## Troubleshooting

### Zertifikat nicht generiert?

```bash
# Port 80 erreichbar?
telnet xxx.ddns.xxx 80

# Nginx läuft?
docker logs libretranslate-proxy

# Certbot Logs
docker logs certbot

# Manuelle Erneuerung mit Debugging
docker exec certbot certbot renew --verbose
```

### Zertifikat abgelaufen?

```bash
# Manuelle Erneuerung erzwingen
docker exec certbot certbot renew --force-renewal

# Container neu starten
docker compose restart libretranslate-proxy
```

### "Domain nicht erreichbar" Fehler?

1. Stelle sicher, dass Port 80 in der Fritz!Box offen ist
2. Teste lokal: `curl http://xxx.ddns.xxx/.well-known/acme-challenge/test`
3. Prüfe DynDNS: `nslookup xxx.ddns.xxx`

## Zertifikat-Informationen

```bash
# Alle Zertifikate anzeigen
docker exec certbot certbot certificates

# Zertifikat Details
docker exec certbot certbot show

# Nächstes Erneuerungsdatum
docker exec certbot certbot certificates | grep "Expiry Date"
```

## Automatische Erneurung deaktivieren?

Falls nötig (nicht empfohlen):

```bash
# Certbot Container stoppen
docker compose stop certbot

# Später wieder starten
docker compose start certbot
```

## Zertifikat wechseln (z.B. andere Domain)?

```bash
# Alte Zertifikate löschen
rm -rf ./letsencrypt/live/*
rm -rf ./letsencrypt/archive/*

# Setup-Script erneut ausführen
./setup-letsencrypt.sh
```

## Weitere Ressourcen

- [Let's Encrypt Docs](https://letsencrypt.org/docs/)
- [Certbot Docs](https://certbot.eff.org/docs/)
- [Certbot Docker](https://hub.docker.com/r/certbot/certbot/)
