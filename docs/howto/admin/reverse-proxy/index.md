# LeTTo hinter einem vorgeschalteten Reverse Proxy (z.B. HAProxy) betreiben

## Ausgangslage
* Ein LeTTo-Server besteht aus mehreren Docker-Containern (Ubuntu oder Debian als Host).
* **Einziger Eintrittspunkt von außen ist der Container `letto-proxy` (nginx)**, er hört auf den Ports 80 und 443
  und leitet je Pfad (`/login/`, `/main/`, `/edit/`, `/lti/`, `/config/`, ...) an die internen Services im Docker-Netz `nw-letto` weiter.
* Ein weiterer Reverse Proxy (HAProxy, Apache, Traefik, ...) wird daher **nicht** direkt vor die einzelnen Services gesetzt,
  sondern **vor den `letto-proxy`**. Die Pfad-Weiterleitung auf die Services bleibt beim `letto-proxy`.
  So muss bei Updates von LeTTo nichts am vorgeschalteten Proxy angepasst werden.

```
Browser ──https──> HAProxy ──https──> letto-proxy (nginx) ──http──> LeTTo-Services
```

## Voraussetzungen
* Der vorgeschaltete Proxy muss **alle Pfade** unter dem Servernamen unverändert weiterleiten (kein Umschreiben von Pfaden, keine Pfad-Filter).
* Er muss den **Host-Header unverändert** durchreichen (`Host: letto.schule.at`), denn LeTTo erzeugt Links und Weiterleitungen aus dem Host.
* Er muss die Client-IP im Header **`X-Forwarded-For`** mitgeben (für Logs, Anmeldeschutz und Lizenzprüfung).
* Die Client-IP erscheint im Log des `letto-proxy` als erster Eintrag von `X-Forwarded-For`; der `letto-proxy` vertraut diesem Header.
  **Der HAProxy muss daher den vom Client mitgeschickten `X-Forwarded-For` verwerfen bzw. nur anhängen (`option forwardfor`), und der `letto-proxy` darf nicht direkt aus dem Internet erreichbar sein**, sonst kann die Client-IP gefälscht werden.
* Zeitlimit für Antworten mindestens 90 Sekunden (Export, Druck, Import dauern länger), Upload-Größe nicht begrenzen (LeTTo erlaubt bis 8 GB).
* Der Servername (`SERVER_NAME` im Setup) muss der Name sein, unter dem die Benutzer den Server erreichen.

## Empfohlene Variante: HAProxy verschlüsselt erneut zum letto-proxy (https → https)
Diese Variante braucht **keine Änderung an LeTTo**. Der `letto-proxy` behält sein (auch selbstsigniertes) Zertifikat auf Port 443, 
sieht dadurch das Schema `https` und gibt es korrekt an die Services weiter. Das Zertifikat der Außenseite (Let's Encrypt o.ä.) verwaltet HAProxy.

### 1. Ports des letto-proxy
Laufen LeTTo und HAProxy auf demselben Host, kann der `letto-proxy` auf andere Host-Ports gelegt werden.
In der `.env` des LeTTo-Setups (`/opt/letto/docker/compose/letto/.env`):
```
PROXY_HTTP_PORT=8080
PROXY_HTTPS_PORT=8443
```
Danach den Proxy-Container neu erzeugen (Setup-Update bzw. `docker compose up -d` im Compose-Verzeichnis).
Läuft HAProxy auf einem anderen Rechner, bleiben 80/443 und die Firewall erlaubt nur den HAProxy-Host.

### 2. Zertifikat
* Self-signed-Zertifikat des `letto-proxy` beibehalten (`SELF_SIGNED=1`), HAProxy prüft es nicht (`verify none`)
  oder man hinterlegt ein eigenes Zertifikat (`CERT_EXTERN=1`, Dateien `cert.crt`/`cert.key` in `/opt/letto/docker/cert`).
* Das Zertifikat für die Benutzer liegt im HAProxy (`crt` mit fullchain + key in einer PEM-Datei).
* Let's Encrypt im `letto-proxy` (`certbot`) ist hinter einem Reverse Proxy meist nicht nötig: dann `EMAIL` leer lassen bzw. das Zertifikat nur im HAProxy erneuern.

### 3. HAProxy-Konfiguration (Beispiel)
```
frontend https_in
    bind :443 ssl crt /etc/haproxy/certs/letto.schule.at.pem
    bind :80
    http-request redirect scheme https unless { ssl_fc }
    option forwardfor                       # setzt X-Forwarded-For
    http-request set-header X-Forwarded-Proto https
    use_backend letto if { hdr(host) -i letto.schule.at }

backend letto
    mode http
    timeout server 300s
    timeout tunnel 1h                       # für lange Verbindungen / WebSocket
    server letto1 192.168.1.20:8443 ssl verify none check-ssl sni req.hdr(host)
```
Wichtig: `sni req.hdr(host)` bzw. der unveränderte Host-Header, damit der `letto-proxy` den richtigen Server (`server_name`) wählt.

### Getestet
Die Konfiguration wurde mit HAProxy 3.4 gegen einen LeTTo-Server (Version 1.3) getestet: `/`, `/login/`, `/main/`, `/config/` liefern
dieselben Antworten wie direkt am `letto-proxy`, Weiterleitungen bleiben auf `https://`, die Mathe-API ist weiterhin gesperrt (404),
http wird vom HAProxy auf https umgeleitet und in den Logs des `letto-proxy` steht die echte Client-IP.
Nicht getestet wurden Datei-Upload großer Dateien, LTI und WebSocket über den HAProxy.

## Alternative: HAProxy spricht http mit dem letto-proxy
* Variable `USE_HTTP=1` beim `letto-proxy` setzen. Damit leitet er Anfragen auf Port 80 nicht mehr automatisch auf https um
  (sonst entsteht eine Endlosschleife, weil HAProxy immer http schickt).
* Backend: `server letto1 192.168.1.20:8080 check` (kein `ssl`).
* Ohne `USE_HTTP=1` antwortet der `letto-proxy` auf http mit `301` auf https (so getestet).
* **Nachteil:** der `letto-proxy` setzt `X-Forwarded-Proto` selbst auf das Schema der eigenen Verbindung (also `http`).
  Die Services erzeugen dann unter Umständen Links mit `http://`. Diese Variante nur verwenden, wenn die Variante oben nicht möglich ist,
  und nach der Einrichtung Login, LTI und Download prüfen.

## Nicht empfohlen: HAProxy direkt vor die einzelnen Services
* Die Services (Ports 8090-8200) sind nur im Docker-Netz erreichbar und gehören nicht ins Netz freigegeben.
* Die Pfadzuordnung (`/login/` → Port 8095 usw.) ändert sich mit Updates, die Vorlagen liegen im `letto-proxy`
  (`/opt/letto/docker/proxy/*.conf`). Bei dieser Variante müsste jede Änderung im HAProxy nachgezogen werden, und der Schutz einzelner
  Pfade (z.B. Sperre der Mathe-API oder der Keycloak-Admin-Konsole) wäre nicht mehr gegeben.

## Prüfung nach der Einrichtung
* `https://letto.schule.at/` leitet zur Startseite weiter, kein Redirect auf `http://` und keine Schleife.
* Anmeldung, Fragen bearbeiten, Export/Druck eines PDFs und Dateiupload funktionieren.
* Im Setup (`/config/`) wird als Client-IP die echte Adresse des Rechners angezeigt, nicht die des HAProxy.
* LTI-Anbindung (falls verwendet): Die Start-URL muss mit `https://` und dem Servernamen aufgerufen werden.

## siehe auch
* [https-Zertifikat konfigurieren](../../../wiki/Administration/Https-Zertifikat/index.md)
* [Container lettohub/letto-proxy](../../../wiki/Administration/Docker/Lettohub_letto-proxy/index.md)
