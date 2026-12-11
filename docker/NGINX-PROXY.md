# Nginx Reverse Proxy (libretranslate-proxy)

Dieses Dokument beschreibt den Nginx-Container `libretranslate-proxy`: was er tut, wie er konfiguriert ist und welche Dienste er tatsächlich über HTTPS erreichbar macht.

## Überblick

Der Proxy ist der einzige Container, der TLS (HTTPS) terminiert. Er übernimmt:

- HTTP → HTTPS-Weiterleitung (Port 80)
- TLS mit Let's-Encrypt-Zertifikat (Port 443)
- Routing von `xxx.ddns.xxx` zu LibreTranslate und zum Webhook-Container

**Wichtig:** Nicht alle Dienste laufen über den Proxy. Die Tabelle unten zeigt den tatsächlichen Stand.

## Routing-Übersicht

| Erreichbar unter | Ziel | Protokoll | Über Proxy |
|:---|:---|:---|:---|
| `https://xxx.ddns.xxx/` | `libretranslate:5000` | HTTPS | ✅ ja |
| `https://xxx.ddns.xxx/swimtime-webhook` | `swimtime-webhook:9000/webhook` | HTTPS | ✅ ja |
| `http://xxx.ddns.xxx:8000` | `swimtime` (direkt) | HTTP | ❌ nein |
| `http://xxx.ddns.xxx:8001` | `greenstock` (direkt) | HTTP | ❌ nein |
| `http://xxx.ddns.xxx:4000` / `:4711` | `KillerMinionMate` (direkt) | HTTP | ❌ nein |
| `http://xxx.ddns.xxx:9000/webhook` | `swimtime-webhook` (direkt) | HTTP | ❌ nein |

Die Webhook-Endpunkte laufen für GitHub bewusst direkt auf Port 9000, siehe unten.

## Konfiguration

Die Konfiguration liegt in `nginx.conf` im Docker-Ordner. Sie wird read-only in den Container gemountet:

```yaml
libretranslate-proxy:
  image: nginx:alpine
  ports:
    - "80:80"
    - "443:443"
  volumes:
    - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    - ./letsencrypt:/etc/letsencrypt:ro
    - ./certbot-webroot:/var/www/certbot:ro
```

### Server-Block Port 80

- Beantwortet die ACME-Challenge für Let's Encrypt unter `/.well-known/acme-challenge/` aus `certbot-webroot`.
- Alle anderen Anfragen werden mit `301` auf HTTPS umgeleitet.

### Server-Block Port 443

- Verwendet das Zertifikat aus `letsencrypt/live/xxx.ddns.xxx/`.
- Setzt Sicherheits-Header: HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`, `Referrer-Policy`.
- Protokolle: nur TLS 1.2 und 1.3.

## Zertifikat-Erneuerung

Der Container `certbot` erneuert das Zertifikat automatisch alle 12 Stunden. Die Erneuerung läuft über den Webroot des Proxys, daher muss Port 80 aus dem Internet erreichbar sein.

Ein Trockenlauf bestätigt die Erneuerung:

```bash
docker compose exec certbot certbot renew --dry-run
```

Das Zertifikat ist bis 16.01.2027 gültig. Die Erneuerung beginnt rund 30 Tage vorher.

## Fehlerbehebung

```bash
# Läuft der Proxy?
docker compose ps libretranslate-proxy

# Konfiguration prüfen
docker compose exec libretranslate-proxy nginx -t

# Konfiguration neu laden (ohne Neustart)
docker compose exec libretranslate-proxy nginx -s reload

# Logs
docker compose logs --tail 50 libretranslate-proxy
```

Wenn `https://xxx.ddns.xxx/` die Seite eines anderen Dienstes zeigt, prüfe zuerst, ob ein Prozess auf dem Host den Port belegt (`lsof -nP -iTCP:443 -sTCP:LISTEN`). Dieses Problem trat schon einmal auf Port 8000 auf.

## Bekannte Einschränkungen

- Der Proxy ist kein allgemeiner Reverse Proxy für alle Dienste. Jeder weitere Dienst müsste bei Bedarf einen eigenen `location`-Block bekommen.
- Die Ports 8000, 8001 und 4000/4711 laufen unverschlüsselt über HTTP.
- Die Webhook-Endpunkte für GitHub laufen direkt auf Port 9000, da GitHub-Webhooks mit HTTP-Signatur arbeiten und unabhängig von TLS geprüft werden.

## Verwandte Dokumente

- [LETSENCRYPT.md](LETSENCRYPT.md) – Zertifikatserstellung und Erneuerung
- [CERTIFICATE-TROUBLESHOOTING.md](CERTIFICATE-TROUBLESHOOTING.md) – Zertifikatsprobleme beheben
- [SETUP.md](SETUP.md) – Ersteinrichtung des Gesamtsystems
- [INDEX.md](INDEX.md) – Übersicht aller Dokumente
