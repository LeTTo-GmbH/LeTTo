# Schnellstart: das erste Plugin

Der schnellste Weg ist, das Demo-Plugin zu kopieren, umzubenennen und lokal zu testen. Danach folgt die Veröffentlichung, siehe [Veröffentlichen](../veroeffentlichen/index.md).

## 1. Vorlage wählen

| Sprache | Vorlage | Anleitung |
|---|---|---|
| Java (Spring Boot) | [plugin-demo-java](https://github.com/LeTTo-GmbH/plugin-demo-java) | [Eigenes Plugin erstellen](../../referenz-plugin-java/eigenes-plugin/index.md) |
| Python (FastAPI) | [plugin-demo-python](https://github.com/LeTTo-GmbH/plugin-demo-python) | [Eigenes Plugin in Python erstellen](../../referenz-plugin-python/eigenes-plugin/index.md) |

Beide Vorlagen enthalten das Beispiel-Plugin „Uhr“. Zum Start das Repository klonen oder auf GitHub mit **Fork** eine eigene Kopie anlegen.

## 2. Namen festlegen

Die **Plugin-Kennung** (`id`) ist der Pfad am Server (`https://servername/<id>/`), der Name des Containers (`letto-<id>`) und der Name im Katalog. Erlaubt sind Kleinbuchstaben, Ziffern und `-`, sie beginnt mit einem Buchstaben und hat höchstens 63 Zeichen. Namen, die LeTTo selbst belegt (zB. `login`, `question`, `export`, `main`, `edit`, `app`, `setup`, `proxy`, `mysql`, `mongo`, `redis`, `lti`, `data`, `image`), sind gesperrt. Im Katalog gilt: wer eine Kennung zuerst veröffentlicht, behält sie.

## 3. Plugin lokal bauen und testen

* Das Plugin-Verhalten wird in der Plugin-Klasse implementiert, siehe [Plugin-API](../../referenz-plugin-java/plugin-api/index.md).
* Zum Testen am eigenen LeTTo-Server den **Plugintester** über das Setup-Service installieren und das Plugin mit `docker compose` am Entwicklungsrechner starten. Das Plugin registriert sich beim Start selbst am Setup-Service, siehe [Build und Deployment](../../referenz-plugin-java/build-deployment/index.md#registrierung-am-letto-server).
* Läuft das Plugin als Container im Netz `nw-letto`, antwortet der Proxy unter `https://servername/<id>/`.

## 4. Paket vorbereiten

Für den Katalog braucht es drei Dateien, siehe [Plugin-Paket](../plugin-paket/index.md):

```text
plugin.json
docker-service-<id>.yml
<id>.conf
```

Die `yml` und die `conf` des Demoprojekts (Verzeichnisse `yml/` und `proxy/`) sind der Ausgangspunkt. Für den Katalog gelten dabei strengere Regeln als für Plugins, die ein Administrator von Hand einrichtet.

## 5. Veröffentlichen

1. Entwickler-Konto beim LeTTo-Team anfragen und anmelden.
2. Docker-Image in den eigenen Namensraum `registry.letto.at/plugins/<kennung>/<plugin>` pushen und den Digest notieren.
3. Paket am Portal hochladen, prüfen lassen und einreichen.

Die Schritte stehen ausführlich unter [Veröffentlichen](../veroeffentlichen/index.md).
