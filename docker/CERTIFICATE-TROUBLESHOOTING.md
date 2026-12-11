# Zertifikat & HTTPS Troubleshooting

## Aktueller Status

✅ Let's Encrypt Zertifikat ist gültig und aktiv
✅ Nginx lädt HTTPS-Config erfolgreich
✅ Zertifikat-Issuer: Let's Encrypt (CN=YE2)
✅ Zertifikat gültig bis: Jan 16 2027

## Zugriff

### Von außen (über externe IP)
```bash
curl -k https://xxx.xxx.xxx.xxx/
openssl s_client -connect xxx.xxx.xxx.xxx:443 -servername xxx.ddns.xxx
```

### Lokal im LAN (mit korrektem DNS)
```bash
# Entweder: /etc/hosts eintragen
echo "xxx.xxx.xxx.xxx xxx.ddns.xxx" | sudo tee -a /etc/hosts

# Dann:
curl -k https://xxx.ddns.xxx/
```

## Bekannte Issue

**Symptom:** SSL certificate problem: self signed certificate (lokal im Netz)

**Ursache:** Lokale DNS-Auflösung zeigt auf IPv6-Adresse statt externe IPv4

**Lösung:** 
1. Nutze externe IP direkt: `xxx.xxx.xxx.xxx`
2. Oder trage in `/etc/hosts` ein

## Zertifikat-Permissions (WICHTIG)

**Problem:** Nginx konnte privkey.pem nicht lesen (600 permissions)

**Lösung:** Certbot-Container muss nach Zertifikat-Generierung ausführen:
```bash
docker compose exec certbot chmod 644 /etc/letsencrypt/archive/xxx.ddns.xxx/privkey1.pem
```

**Automation:** Im Certbot-Container als Hook konfigurieren:
```bash
# In certbot renewal hook
chmod 644 /etc/letsencrypt/archive/*/privkey*.pem
```

## Automatische Erneuerung

> Zur Konfiguration des Proxys, der die Erneuerung über Port 80 bedient: [NGINX-PROXY.md](NGINX-PROXY.md).

Certbot läuft täglich und erneuert Zertifikate automatisch. Nach Erneuerung:
```bash
# Nginx neu laden (kein vollständiger Restart)
docker compose exec libretranslate-proxy nginx -s reload
```

## Zertifikat Details prüfen

```bash
# Mit curl
curl -k -v https://xxx.ddns.xxx/ 2>&1 | grep -E "subject|issuer|date"

# Mit openssl
openssl s_client -connect xxx.xxx.xxx.xxx:443 \
  -servername xxx.ddns.xxx </dev/null 2>&1 | \
  grep -E "subject=|issuer=|Verify"

# Oder direkt vom Host
openssl x509 -in /Users/xxx/VBoxes/Docker/letsencrypt/live/xxx.ddns.xxx/fullchain.pem \
  -text -noout | grep -E "Subject:|Issuer:|Not After"
```

## Schnelle Checks

```bash
# 1. Nginx läuft?
docker compose ps | grep proxy

# 2. Zertifikat existiert?
ls -la /Users/xxx/VBoxes/Docker/letsencrypt/live/xxx.ddns.xxx/

# 3. Nginx hat Fehler?
docker compose logs libretranslate-proxy | grep -i "ssl\|error"

# 4. HTTP → HTTPS Redirect funktioniert?
curl -I http://xxx.ddns.xxx/ 2>&1 | head -5

# 5. HTTPS antwortet?
curl -k https://xxx.xxx.xxx.xxx/ 2>&1 | head -10
```
