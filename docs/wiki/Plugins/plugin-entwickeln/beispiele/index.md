# Beispiele und Vorlagen

| Beispiel | Sprache | Quellcode | Doku |
|---|---|---|---|
| Referenz-Plugin „Uhr“ | Java (Spring Boot) | [plugin-demo-java](https://github.com/LeTTo-GmbH/plugin-demo-java) | [Referenz-Plugin (Java)](../../referenz-plugin-java/index.md) |
| Referenz-Plugin „UhrPy“ | Python (FastAPI) | [plugin-demo-python](https://github.com/LeTTo-GmbH/plugin-demo-python) | [Referenz-Plugin (Python)](../../referenz-plugin-python/index.md) |

Beide Repositories dienen als **Vorlage**: auf GitHub **Use this template** wählen, den Namen mit dem mitgelieferten Skript ändern und das Plugin umbauen. Die Docker-Images der Demo-Plugins liegen im Docker Hub unter `lettohub/`.

## Wo die Beispieldateien liegen

* `yml/docker-service-plugin.yml` und `proxy/<endpoint>.conf` im Demoprojekt sind Vorlagen für `docker-service-<id>.yml` und `<id>.conf` des [Plugin-Pakets](../plugin-paket/index.md). Für den Katalog müssen sie die dort beschriebenen Regeln einhalten (genau ein Dienst, Speicherlimit, Image mit Digest, nur erlaubte Variablen).
* Plugins aus dem Katalog installiert ein Administrator im Setup-Service unter **Plugins**, siehe [Plugins im Setup-Service](../../../Administration/Setup-Service/Plugins/index.md).

## Weiterführend

* [Plugin-API](../../referenz-plugin-java/plugin-api/index.md): Methoden, die ein Plugin überschreibt
* [REST-Schnittstelle](../../referenz-plugin-java/rest-schnittstelle/index.md): alle Endpunkte
* [JavaScript-Schnittstelle](../../JavaScript-Schnittstelle/index.md): Plugin im Browser
* [Plugins im Setup-Service](../../../Administration/Setup-Service/Plugins/index.md): Installation durch Administratoren
