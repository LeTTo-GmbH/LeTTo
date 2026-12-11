# Plugin-Paket

Ein Paket besteht aus **drei Textdateien**. Der Plugin-Server prüft sie beim Hochladen, der Setup-Service auf jedem LeTTo-Server prüft sie vor jeder Installation und Aktualisierung noch einmal. Die Dateien müssen UTF-8-Text sein.

| Datei | Zweck |
|---|---|
| `plugin.json` | Manifest: Name, Version, Entwickler, Lizenz, Image mit Digest, Port |
| `docker-service-<id>.yml` | Docker-Compose-Datei mit genau einem Dienst |
| `<id>.conf` | Proxy-Konfiguration: genau eine `location /<id>/` |

## plugin.json

```json
{
  "id": "meinplugin",
  "name": { "de": "Mein Plugin", "en": "My plugin" },
  "description": { "de": "Kurze Beschreibung.", "en": "Short description." },
  "version": "1.0.0",
  "developer": "Vorname Nachname",
  "license": "MIT",
  "minLettoVersion": "1.3",
  "port": 8080,
  "memoryMb": 500,
  "types": ["meinplugin"],
  "docUrl": "https://example.org/doku",
  "sourceUrl": "https://github.com/ich/meinplugin",
  "image": {
    "source": "registry.letto.at",
    "repository": "plugins/meinkennung/meinplugin",
    "tag": "1.0.0",
    "digest": "sha256:0123…(64 Hexzeichen)"
  }
}
```

| Feld | Pflicht | Regel |
|---|---|---|
| `id` | ja | `a-z`, `0-9`, `-`, beginnt mit einem Buchstaben, höchstens 63 Zeichen; nicht von LeTTo reserviert |
| `name`, `description` | ja | Texte in **de und en** |
| `version` | ja | Format `1.2.3` (bis zu vier Zahlen), optional mit Zusatz wie `-beta1` |
| `developer` | ja | Dein Anzeigename; muss mit dem Namen in deinem Entwickler-Konto übereinstimmen |
| `license` | ja | SPDX-Kennung, zB. `MIT` oder `Apache-2.0` |
| `minLettoVersion` | ja | Mindestversion von LeTTo, zB. `1.3` |
| `port` | ja | interner Port des Containers (1 bis 65535); die `conf` leitet dorthin |
| `memoryMb` | nein | Speicherbedarf als Hinweis, 16 bis 16384 (das Limit selbst steht in der `yml`) |
| `types` | nein | Plugin- bzw. Fragetypen |
| `docUrl`, `sourceUrl` | nein | nur `https`-Adressen |
| `image.source` | ja | `registry.letto.at` (Standard) oder `docker.io` (Ausnahme, Docker Hub des Entwicklers) |
| `image.repository` | ja | `plugins/<kennung>/<plugin>` bei `registry.letto.at`, `<konto>/<image>` bei `docker.io` |
| `image.tag` | ja | Tag zur Orientierung |
| `image.digest` | ja | `sha256:` und 64 Hexzeichen; das Image wird **nur über den Digest** gezogen |

Unbekannte Felder werden ignoriert, damit künftige Versionen des Formats ältere Setups nicht brechen.

Den Digest zeigt `docker push` am Ende an; später lässt er sich mit `docker buildx imagetools inspect registry.letto.at/plugins/<kennung>/<plugin>:<tag>` nachlesen.

## docker-service-&lt;id&gt;.yml

Für die `yml` gilt eine **Positivliste**: erlaubt ist nur, was unten steht, alles andere lehnt die Prüfung ab.

{% raw %}
```yaml
networks:
  nw-letto:
    external: true

name: letto-plugin-meinplugin

services:
  meinplugin:
    image: registry.letto.at/plugins/meinkennung/meinplugin@sha256:0123…
    restart: always
    networks:
      - nw-letto
    hostname: letto-meinplugin
    container_name: letto-meinplugin
    deploy:
      resources:
        limits:
          memory: "${MEINPLUGIN_MEMORY_LIMIT:-500m}"
    volumes:
      - ${VOLUME_LOG:-${DOCKER_BASE:-/opt/letto/docker}/storage/log}/meinplugin:/log
    environment:
      TZ: ${TIMEZONE:-Europe/Berlin}
      SERVICEPATH: "/meinplugin"
      servername: ${SERVER_NAME}
      letto_setup_uri: ${LETTO_SETUP_URI:-http://letto-setup.nw-letto:8096}
      letto_plugin_uri_intern: http://letto-meinplugin.nw-letto:8080
      letto_plugin_uri_extern: https://${SERVER_NAME}
```
{% endraw %}

Die Regeln im Einzelnen:

* **Aufbau:** nur die obersten Schlüssel `services`, `networks`, `name`, `volumes`; **genau ein Dienst**, er heißt wie die `id`.
* **Namen:** `container_name` ist `letto-<id>`, ein `hostname` ebenfalls.
* **Netz:** nur `nw-letto`, als `external: true`.
* **Image:** ohne Variablen, mit Digest (`…@sha256:…`), und es muss dem Image im Manifest entsprechen.
* **Speicherlimit:** `deploy.resources.limits.memory` ist Pflicht.
* **Ports:** wenn überhaupt, nur an `127.0.0.1` gebunden (Docker umgeht sonst die Firewall).
* **Volumes:** nur die Kurzschreibweise `<Quelle>:<Ziel>[:ro|rw]`. Erlaubte Quellen: das Log-Verzeichnis `storage/log/<id>`, `storage/images`, `storage/plugins` (jeweils über die Variablen `VOLUME_LOG`, `VOLUME_IMAGES`, `VOLUME_PLUGINS`) und **benannte Volumes**, die im Abschnitt `volumes` der Datei deklariert sind. Keine Host-Pfade, nie `docker.sock`.
* **Umgebungsvariablen:** erlaubt sind `PLUGIN_*`, Variablen mit dem Präfix der Kennung (`MEINPLUGIN_*` für `meinplugin`) und diese Variablen des Servers: `TIMEZONE`, `LOCALE`, `SERVER_NAME`, `DOCKER_BASE`, `VOLUME_LOG`, `VOLUME_IMAGES`, `VOLUME_PLUGINS`, `LETTO_SCHULEN`, `LETTO_SETUP_URI`, `LETTO_LOGIN_URI`, `SERVICE_USER_PASSWORD`, `SERVICE_GAST_PASSWORD`, `DEBUG`, `DEBUG_BIND`, `UNHEALTHY_RETRIES`, `PLUGIN_UNHEALTHY_RETRIES`, `LOG_PLUGIN`, `DEBUG_PLUGINS`, `JAVA_OPTS_PLUGIN`. Passwörter und Schlüssel des Servers (Datenbanken, `JWT_SECRET`, …) bekommt ein Plugin nie.
* **Erlaubte Schlüssel im Dienst:** `image`, `restart`, `networks`, `hostname`, `container_name`, `deploy`, `logging`, `volumes`, `environment`, `ports`, `expose`, `healthcheck`, `command`, `entrypoint`, `working_dir`, `user`, `labels`, `init`, `stop_grace_period`, `stop_signal`, `read_only`, `tmpfs`, `depends_on`, `pull_policy`.
* **Verboten** sind unter anderem `privileged`, `network_mode`, `pid`, `ipc`, `cap_add`, `devices`, `security_opt`, `build`, `env_file`, `extends`, `secrets`, `extra_hosts`, `dns`. Die Datei darf höchstens 256 KB groß sein.

## &lt;id&gt;.conf

Die Proxy-Datei enthält **genau eine** `location /<id>/` und sonst nichts:

```nginx
location /meinplugin/ {
    resolver 127.0.0.11 valid=5s ipv6=off;
    set $meinpluginpath letto-meinplugin.nw-letto:8080;
    proxy_set_header   Host $host;
    proxy_set_header   X-Real-IP $remote_addr;
    proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_pass         http://$meinpluginpath;
    proxy_read_timeout 90;
}
```

* `set` setzt genau eine Variable auf `letto-<id>.nw-letto:<port>`, `proxy_pass` verwendet sie als `http://$variable`.
* `resolver` nur mit `127.0.0.11` (Docker-DNS).
* `proxy_set_header` nur für `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host`, `Upgrade`, `Connection` mit den Standardwerten (`$host`, `$remote_addr`, `$proxy_add_x_forwarded_for`, `$scheme`, `$http_upgrade`, `upgrade`, `$http_host`).
* Zusätzlich erlaubt: `proxy_read_timeout`, `proxy_send_timeout`, `proxy_connect_timeout` (höchstens 600 Sekunden), `proxy_http_version` (1.0 oder 1.1), `proxy_buffering`, `proxy_request_buffering` (on/off) und `client_max_body_size` (höchstens 100m).
* Alles andere (`include`, `root`, `alias`, `rewrite`, `return`, `add_header`, weitere `location`- oder `server`-Blöcke, …) ist verboten. Die Datei darf höchstens 16 KB groß sein.

## Prüfen vor dem Hochladen

Das Portal zeigt beim Hochladen jeden Verstoß mit dem Namen des Schlüssels an (zB. `privileged: nicht erlaubt (gefährlich)`). Dieselben Regeln prüft der Setup-Service, sie sind in den Klassen `ComposeRules`, `ConfRules` und `PluginManifest` im Modul `pluginsclient` umgesetzt.
