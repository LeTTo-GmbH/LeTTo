# Eigene Domain einer Schule

Eine Schule auf einem LeTTo-Server mit mehreren Schulen ist normalerweise über den Servernamen erreichbar, zB.
`https://s1.letto.at/app/pages/login/mint`. Zusätzlich kann jede Schule eine **eigene Domain** bekommen, zB.
`https://mint.letto.at`. Beide Wege funktionieren nebeneinander:

| Aufruf | Verhalten |
|---|---|
| `https://mint.letto.at/` | leitet auf die Login-Seite der Schule in der App (`/app/pages/login/mint`) |
| `https://mint.letto.at/app` bzw. `/main` | Login **ohne Schulauswahl** – über die Domain ist die Schule festgelegt |
| `https://s1.letto.at/app` bzw. `/main` | Login **mit Schulauswahl** aller aktiven Schulen des Servers |
| `https://mint.letto.at/lettomint` | alter LeTTo-Server der Schule (solange er nicht abgeschaltet ist) |

Alle Weiterleitungen innerhalb von LeTTo bleiben auf der Domain, über die der Benutzer gekommen ist: Login, Wechsel
zwischen App, Bibliothek (`/main`) und altem LeTTo-Server, Rücksprung zur App, Logout, Anmeldung mit Google/SSO.
Wer über `mint.letto.at` kommt, bleibt dort; wer über `s1.letto.at` kommt, bleibt auf dem Servernamen.

Verfügbar ab Version 1.3 (Setup rev7116, App rev7125, Login/Main rev7110, LeTTo-Server rev6903).

## Voraussetzungen

* Ein **A-Eintrag** für die Domain beim DNS-Anbieter, der auf dieselbe IP-Adresse zeigt wie der Servername
  (`SERVER_NAME` in der `.env`). Der Eintrag muss bereits aufgelöst werden, bevor die Domain im Setup eingerichtet wird.
* Der Server erstellt seine Zertifikate mit Let's Encrypt (siehe [Https-Zertifikat](../Https-Zertifikat/index.md)),
  d.h. das Hauptzertifikat wurde bereits einmal über das Setup erstellt und der Proxy läuft. Auf `localhost`-Installationen
  und bei eigenen Zertifikaten (`CERT_EXTERN=1`) steht die Funktion nicht zur Verfügung.
* Der Name der Domain ist frei wählbar und muss nicht dem Schulkürzel entsprechen.

## Einrichten

1. Beim DNS-Anbieter den A-Eintrag anlegen und warten, bis er aufgelöst wird (zB. mit `nslookup mint.letto.at`).
2. Im [Setup-Service](../Setup-Service/index.md), Tab [Schulen](../Setup-Service/Schulen/index.md), bei der Schule auf
   **Domain** klicken, die Domain eintragen (zB. `mint.letto.at`) und mit **OK** bestätigen.
3. Das Setup führt die folgenden Schritte aus und zeigt sie in der [Befehlsausgabe](../Setup-Service/Befehlsausgabe/index.md):

| Schritt | Was passiert |
|---|---|
| Prüfung | Domain gültig, nicht der Servername, nicht schon einer anderen Schule zugeordnet |
| A-Eintrag | die IPv4-Adressen der Domain müssen Adressen von `SERVER_NAME` sein – sonst Abbruch ohne Änderung |
| Zertifikat | eigenes Let's-Encrypt-Zertifikat für die Domain (`certbot --cert-name <domain>`); ein vorhandenes wird nur erneuert, wenn es bald abläuft |
| Proxy | Server-Block `/opt/letto/docker/proxy/servers/<domain>.conf` aus der Vorlage `schuldomain.conf`; ältere Blöcke mit derselben Domain (zB. eine frühere Weiterleitung auf `/letto<schule>`) werden in `<datei>.deaktiviert-<datum>` umbenannt; `nginx -t`, bei einem Fehler wird alles zurückgenommen |
| `.env` | `LETTO_<n>_DOMAIN=<domain>` und `LETTO_DOMAINS` (alle Schul-Domains des Servers) |
| Services | App, Login und Main sowie der LeTTo-Server der Schule werden neu erzeugt (kurze Unterbrechung von etwa einer halben Minute je Service) |

Am Ende steht „Die Schule … ist jetzt über https://&lt;domain&gt;/app/pages/login/&lt;schule&gt; erreichbar.“ In der
Schulliste erscheint die Domain als Abzeichen neben dem Kürzel, und der Link der Schule zeigt auf die Login-Seite über
die eigene Domain.

## Entfernen

Im Tab Schulen bei der Schule auf **Domain** klicken, das Feld leeren und mit **OK** bestätigen. Das Setup benennt den
Server-Block um (`.deaktiviert-<datum>`), entfernt `LETTO_<n>_DOMAIN`, passt `LETTO_DOMAINS` an, erzeugt die Services neu
und **löscht das Zertifikat** der Domain – sonst würde die nächtliche Erneuerung es weiter versuchen und, sobald der
A-Eintrag nicht mehr auf den Server zeigt, jede Nacht scheitern. Die Schule bleibt über den Servernamen erreichbar.

## Zertifikate

* Jede Schul-Domain hat ein **eigenes Zertifikat**, sie wird nicht in `DOMAIN_ALTERNATIV` eingetragen. Zeigt eine Domain
  einmal nicht mehr auf den Server, scheitert nur die Erneuerung dieses einen Zertifikats, nicht die des Hauptzertifikats.
* Die **nächtliche Erneuerung** (Datensicherung mit „aktualisiert das LetsEncrypt Zertifikat“, siehe
  [Https-Zertifikat](../Https-Zertifikat/index.md)) erneuert mit `certbot renew` alle Zertifikate, auch die der Schul-Domains.
* **Zertifikat erstellen** im Setup und das Skript `/opt/letto/docker/compose/letto/createcert.sh` erstellen das
  Hauptzertifikat (`SERVER_NAME` und `DOMAIN_ALTERNATIV`) neu und holen danach je Schul-Domain aus `LETTO_DOMAINS` ein
  eigenes Zertifikat (vorhandene nur, wenn sie bald ablaufen). Dabei wird nur noch das Hauptzertifikat gelöscht und neu
  erstellt (`removecert.sh` im Proxy, seit letto-proxy rev7105) – die Zertifikate der Schul-Domains bleiben erhalten.
* Übersicht der Zertifikate am Host:

```bash
docker run --rm -v certs:/etc/letsencrypt certbot/certbot certificates
```

## Umstellung eines Servers mit Weiterleitungen über DOMAIN_ALTERNATIV

Ältere Server leiten Schul-Domains über eigene Dateien in `/opt/letto/docker/proxy/servers/` (zB. `bglil.conf`) auf
`https://<servername>/letto<schule>` weiter; die Domains stehen dafür in `DOMAIN_ALTERNATIV`. Umstellung:

1. Setup, App, Login, Main, Proxy und die LeTTo-Server der Schulen auf einen Stand mit dieser Funktion aktualisieren.
2. Je Schule die Domain wie oben einrichten – die alte Weiterleitungsdatei wird dabei automatisch deaktiviert.
3. Danach die eingerichteten Domains aus `DOMAIN_ALTERNATIV` entfernen. Namen, die weiter über das Hauptzertifikat laufen
   (andere Server-Blöcke in `servers/` oder Namen ohne eigenen Block), müssen drin bleiben.
4. Das Hauptzertifikat mit der kürzeren Liste neu ausstellen. Am sichersten ersetzt man es unter seinem Namen, ohne es
   vorher zu löschen – zuerst als Probelauf mit `--dry-run`, dann ohne:

```bash
cd /opt/letto/docker/compose/letto
docker compose -f docker-compose-proxy.yml up -d     # Proxy übernimmt die neue DOMAIN_ALTERNATIV
D="-d $(grep '^SERVER_NAME=' .env | cut -d= -f2)"
for d in $(grep '^DOMAIN_ALTERNATIV=' .env | cut -d= -f2-); do D="$D -d $d"; done
docker run --rm -v certs:/etc/letsencrypt -v certs-data:/data/letsencrypt certbot/certbot certonly \
       --webroot --webroot-path=/data/letsencrypt --non-interactive --agree-tos -m admin@meine-schule.at \
       --cert-name $(grep '^SERVER_NAME=' .env | cut -d= -f2) $D --dry-run
# wenn erfolgreich: denselben Befehl ohne --dry-run, dann
docker exec letto-proxy nginx -t && docker exec letto-proxy nginx -s reload
```

## Verhalten der Pfade /letto…

Die Pfade `/letto<schule>` des alten LeTTo-Servers verhalten sich je nach
Betriebszustand der Schule (Tab Schulen: **Server deaktivieren** / **Inaktiv schalten** / **aktiv schalten**):

| Zustand | `/letto<schule>` | App und Main |
|---|---|---|
| aktiv | alter LeTTo-Server der Schule | Schule auswählbar |
| ohne Server | Weiterleitung auf die Login-Seite der Schule in der App, über die aufgerufene Domain | Schule auswählbar |
| inaktiv | Wartungsseite „Der LeTTo-Server dieser Schule wurde deaktiviert“ | Schule erscheint in keiner Schulauswahl |

Unbekannte Pfade, die mit `/letto` beginnen (zB. ein Tippfehler im Schulkürzel oder eine gelöschte Schule), leiten auf
`/app/` der aufgerufenen Domain weiter (`/opt/letto/docker/proxy/letto-unbekannt.conf`). Über eine Schul-Domain landet man
dabei direkt auf dem Login dieser Schule.

Diese Proxy-Einträge legt das Setup bei jedem Start selbst an bzw. bringt sie auf den aktuellen Stand – nach einem
Update des Setup-Service sind bestehende Installationen also ohne weiteres Zutun umgestellt.

## Konfiguration in der .env

| Variable | Bedeutung |
|---|---|
| `LETTO_<n>_DOMAIN` | eigene Domain der Schule n, zB. `mint.letto.at`; leer bzw. fehlt: nur über den Servernamen erreichbar |
| `LETTO_DOMAINS` | alle Schul-Domains des Servers, durch Leerzeichen getrennt – wird vom Setup aus `LETTO_<n>_DOMAIN` erzeugt, nicht von Hand ändern |
| `LETTO_<n>_BETRIEB` | Betriebszustand der Schule: fehlt = aktiv, `ohneserver`, `inaktiv` |

App, Login, Main und die LeTTo-Server bekommen `LETTO_DOMAINS` über ihre Compose-Dateien. Weiterleitungen gehen nur auf
den Servernamen oder eine dieser Domains, jeder andere Host in der Anfrage wird durch den Servernamen ersetzt.

## Fehlersuche

| Meldung / Beobachtung | Ursache und Abhilfe |
|---|---|
| „Für … gibt es keinen A-Eintrag“ | DNS-Eintrag fehlt oder ist noch nicht verteilt – anlegen bzw. etwas warten |
| „Der A-Eintrag von … zeigt nicht auf diesen Server“ | der Eintrag zeigt auf eine andere IP-Adresse – beim DNS-Anbieter korrigieren |
| „Für diese Installation kann kein Let's-Encrypt-Zertifikat erstellt werden“ | Server ist `localhost`, es wurde noch nie ein Zertifikat über das Setup erstellt oder der Proxy läuft nicht |
| „Das Zertifikat für … wurde nicht erstellt“ | certbot konnte die Domain nicht prüfen, Details stehen in der Ausgabe darüber; meist ist Port 80 der Domain nicht erreichbar |
| Domain zeigt die Seite des Servernamens oder ein falsches Zertifikat | der Server-Block fehlt oder wurde vom Proxy als fehlerhaft umbenannt (`servers/<domain>.conf.fehler`, siehe [Proxy-Konfiguration](../Setup-Service/Proxy-Konfiguration/index.md)) – Domain im Setup erneut einrichten |
| nach dem Login landet man auf dem Servernamen | die Services wurden nach dem Einrichten noch nicht neu erzeugt oder sind älter als die oben genannten Revisionen |

## siehe auch

* [Setup-Service: Tab Schulen](../Setup-Service/Schulen/index.md)
* [Https-Zertifikat](../Https-Zertifikat/index.md)
* [LeTTo Environment-Variablen](../Docker/LeTToEnvironment/index.md)

Zurück zur Übersicht: [Administration](../index.md)
