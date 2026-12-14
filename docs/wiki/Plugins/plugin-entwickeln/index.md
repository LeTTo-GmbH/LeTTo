# Plugin entwickeln und veröffentlichen

Diese Seiten richten sich an Entwickler, die ein eigenes Plugin für LeTTo schreiben und über den **Plugin-Katalog** auf [plugin.letto.at](https://plugin.letto.at/) anderen LeTTo-Servern zur Verfügung stellen wollen. Administratoren installieren Plugins aus dem Katalog im [Setup-Service](../../Administration/Setup-Service/Plugins/index.md), ohne Dateien von Hand zu kopieren.

Plugins, die Lehrer in Fragen verwenden (Plot, Graph, Wsr, …), sind unter [Plugins](../index.md) beschrieben.

## Der Weg vom Code in den Katalog

```text
 Plugin schreiben          Image bauen und              Paket schreiben               Hochladen und
 (Java oder Python)  --->  nach registry.letto.at  --->  plugin.json                --->  einreichen
 Referenz-Plugin als       pushen (Token)                docker-service-<id>.yml         Prüfung durch Portal,
 Vorlage                   Digest merken                 <id>.conf                       Freigabe durch LeTTo-Team
                                                                                              |
                                              Admin installiert im Setup-Service  <-----------+
                                              (Signatur und Regeln werden erneut geprüft)
```

| Schritt | Seite |
|---|---|
| Ein erstes Plugin in kurzer Zeit zum Laufen bringen | [Schnellstart](schnellstart/index.md) |
| Aufbau des Plugin-Pakets: `plugin.json`, `.yml`, `.conf` und ihre Regeln | [Plugin-Paket](plugin-paket/index.md) |
| Entwickler-Konto, Token, Image hochladen, Paket einreichen, neue Versionen | [Veröffentlichen](veroeffentlichen/index.md) |
| Was ein Plugin darf und was nicht, Rückruf zurückgezogener Plugins | [Sicherheitsregeln](sicherheitsregeln/index.md) |
| Demo-Plugins als Vorlage | [Beispiele](beispiele/index.md) |

## Schnittstelle des Plugins

Wie LeTTo mit einem Plugin spricht (REST-Schnittstelle, DTOs, `BasePlugin`, JavaScript im Browser), steht in der Referenzdokumentation der Demo-Plugins:

* [Referenz-Plugin (Java)](../referenz-plugin-java/index.md): [Eigenes Plugin erstellen](../referenz-plugin-java/eigenes-plugin/index.md), [Architektur](../referenz-plugin-java/architektur/index.md), [Plugin-API](../referenz-plugin-java/plugin-api/index.md), [REST-Schnittstelle](../referenz-plugin-java/rest-schnittstelle/index.md), [DTOs](../referenz-plugin-java/dtos/index.md)
* [Referenz-Plugin (Python)](../referenz-plugin-python/index.md): dieselbe Schnittstelle in Python (FastAPI)
* [JavaScript-Schnittstelle](../JavaScript-Schnittstelle/index.md): Aufruf des Plugin-JavaScripts im Browser (`window.LeTTo`)

## Was der Katalog verlangt

* Das Plugin läuft als **eigener Docker-Container** im Netz `nw-letto` des LeTTo-Servers; es wird über den Proxy unter `https://servername/<id>/` erreichbar.
* Das **Image** liegt auf `registry.letto.at` im eigenen Namensraum `plugins/<kennung>/<plugin>` (oder als Ausnahme im Docker Hub des Entwicklers) und wird im Katalog über seinen **Digest** (`sha256:…`) festgenagelt. Der Katalog liefert genau dieses Image aus, ein später überschriebenes Tag ändert nichts.
* Jede veröffentlichte Version wird vom LeTTo-Team **geprüft und freigegeben** und vom Plugin-Server **mit Ed25519 signiert**. Der Setup-Service prüft die Signatur und die Regeln noch einmal, bevor er etwas auf dem Server anlegt.
* Zunächst sind nur **kostenlose** Plugins vorgesehen; das Manifest enthält eine Lizenzangabe (SPDX-Kennung).

## Entwickler werden

Der Zugang ist **nur auf Einladung** möglich. Wer ein Plugin veröffentlichen will, schreibt an das LeTTo-Team (office@letto.at) und nennt Name und E-Mail-Adresse. Das Team lädt ein und legt die **Kennung** fest, das ist dein Namensraum in der Registry. Vor der ersten Nutzung des Portals stimmst du den [Nutzungsbedingungen](https://plugin.letto.at/pluginserver/nutzungsbedingungen) zu. Wie es danach weitergeht, steht unter [Veröffentlichen](veroeffentlichen/index.md).
